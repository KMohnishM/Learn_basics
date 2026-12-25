# Security, Testing, and Production Operations — Q&A

15 interview and architecture questions covering WebSocket authentication, CSWSH, rate limiting, reverse proxies, Kubernetes draining, testing, and observability.

---

### Q1. Why can't browser `new WebSocket()` set a custom `Authorization` header, and what is the safest way to authenticate?

The browser WHATWG WebSocket API intentionally limits the constructor to `new WebSocket(url, protocols)` and exposes no `headers` map. Allowing arbitrary JavaScript-defined headers during the HTTP Upgrade handshake could let scripts forge hop-by-hop headers or spoof browser-managed security headers such as `Origin`, `Host`, and `Cookie`. Non-browser clients (Python, Node.js, Go, native mobile apps) do not share this restriction and can send `Authorization: Bearer <jwt>` directly on the Upgrade request.

For browser apps using JWTs/OAuth, the safest pattern is the **short-lived single-use ticket** (`POST /api/ws-ticket`):

```javascript
// 1. Standard fetch sends Authorization header safely over HTTPS
const { ticket } = await fetch("https://api.example.com/api/ws-ticket", {
  method: "POST",
  headers: { Authorization: `Bearer ${accessToken}` },
}).then((r) => r.json());

// 2. WebSocket handshake carries only a 30s single-use opaque ticket
const ws = new WebSocket(`wss://api.example.com/ws?ticket=${ticket}`);
```

If the app already uses `HttpOnly; Secure; SameSite=Lax` session cookies, reusing the cookie is also safe—**provided** the server strictly enforces an exact `Origin` allowlist on the Upgrade request.

---

### Q2. Explain Cross-Site WebSocket Hijacking (CSWSH) and why CORS does NOT protect WebSockets.

CSWSH occurs when a victim is authenticated via ambient browser credentials (cookies or HTTP Basic/NTLM auth) and visits an attacker-controlled page (`https://evil.example`). That page executes `new WebSocket("wss://bank.example/ws")`. Because browsers automatically attach cookies for `bank.example`, the server receives a valid session cookie on the HTTP Upgrade request. If the server does not inspect the `Origin` header, it returns `101 Switching Protocols`—giving the attacker's JavaScript a full-duplex channel to read private messages and execute privileged actions as the victim.

CORS does **not** protect WebSockets for three reasons:
1. Browsers do **not** send an `OPTIONS` preflight before a WebSocket Upgrade.
2. The Same-Origin Policy permits cross-origin WebSocket connections to be initiated freely.
3. Unlike `fetch()`, browsers do not withhold WebSocket frame payloads when `Access-Control-Allow-Origin` is absent.

Defense requires an exact-match `Origin` allowlist check during the HTTP Upgrade handshake (rejecting `"null"` and missing origins for cookie auth):

```python
ALLOWED_ORIGINS = {"https://bank.example"}

origin = websocket.headers.get("origin")
if origin not in ALLOWED_ORIGINS:
    await websocket.close(code=1008, reason="Forbidden origin")
    return
```

Avoid substring or suffix checks like `"bank.example" in origin`, which accept `https://bank.example.evil.com`.

---

### Q3. How does the single-use `ws-ticket` pattern work with Redis (`GETDEL`)?

The ticket pattern separates authentication (normal HTTPS `POST`) from the WebSocket upgrade so bearer JWTs never touch URLs or access logs. The API endpoint verifies the user's JWT, generates a cryptographically random 256-bit opaque string, stores session metadata in Redis with a short TTL (15–30 seconds), and returns the ticket. When the client opens `wss://api.example.com/ws?ticket=...`, the server consumes it atomically with `GETDEL` (Redis 6.2+).

```python
# Issue ticket (REST POST /api/ws-ticket)
ticket = secrets.token_urlsafe(32)
await rdb.set(f"ws:ticket:{ticket}", json.dumps({"user_id": user_id, "exp": exp}), ex=30)

# Consume ticket atomically during WS Upgrade
raw = await rdb.getdel(f"ws:ticket:{ticket}")
if raw is None:
    await websocket.close(code=4401, reason="Invalid, expired, or reused ticket")
    return
session = json.loads(raw)
```

Atomicity is critical: if you ran separate `GET` and `DEL` commands, two concurrent Upgrade requests presenting the same ticket could both read it before either deletes it, enabling a replay race. On Redis versions older than 6.2, wrap `GET` + `DEL` inside a Lua script so Redis executes them as one indivisible step.

---

### Q4. Why is passing a JWT in the WebSocket URL query string (`?token=...`) discouraged in production?

A query string JWT turns a temporary handshake parameter into a widely replicated credential across logs and browser state:

1. **Reverse proxy / LB logs:** Nginx, ALB, Envoy, and API gateways record the full URI including query strings by default, writing live bearer tokens into disk logs, CloudWatch, Splunk, or Datadog with 30–90 day retention.
2. **Observability & APM:** OpenTelemetry HTTP spans and error reporters often capture `url.full` / `http.target`.
3. **Browser artifacts:** DevTools HAR exports, crash dumps, and extensions persist full request URLs.
4. **Long blast radius:** Unlike a 30-second single-use opaque ticket, a JWT remains valid for minutes or hours and can be replayed against *every* REST endpoint—not just the WebSocket route.

Even if you redact logs in Nginx (`$uri` instead of `$request_uri`), third-party CDNs, WAFs, and intermediate corporate proxies may still log query strings:

```nginx
# Logs path only (/ws), never query parameters (?ticket=...)
log_format ws_safe '$remote_addr "$request_method $uri $server_protocol" $status';
access_log /var/log/nginx/ws_access.log ws_safe;
```

Always prefer a single-use opaque ticket or `HttpOnly` cookie over a raw JWT in the URL.

---

### Q5. How do you handle JWT expiration on an already-open long-lived WebSocket connection?

Because WebSockets only run the HTTP Upgrade handshake once, a JWT validated at 09:00 does **not** automatically terminate the socket when `exp` passes at 09:15. You must enforce expiration and revocation actively during the connection lifecycle using three complementary mechanisms:

1. **Store `token_exp` and check periodically / per action:** Reject privileged actions once `time.time() >= session["token_exp"]` and close with custom code `4401`.
2. **In-band silent refresh:** Before expiry, the client fetches a new JWT over HTTPS and sends `{"type": "auth_refresh", "token": new_jwt}`. The server verifies signature, `exp`, and matching `sub`, then updates `session["token_exp"]`.
3. **Push-based revocation via Redis Pub/Sub:** On logout, password reset, or account ban, publish `jti` or `user_id` to `auth:revoked`; every WS node drops matching local connections immediately.

```python
async def handle_refresh(ws, session: dict, new_token: str):
    claims = verify_jwt(new_token)
    if claims["sub"] != session["user_id"]:
        await ws.close(code=4401, reason="Subject mismatch")
        return
    session["token_exp"] = claims["exp"]
    session["jti"] = claims.get("jti")
    await ws.send_json({"type": "auth_refreshed", "exp": session["token_exp"]})
```

For highly sensitive operations (e.g., billing or permission changes), also re-check live ACLs on every message rather than trusting stale claims captured at connect time.

---

### Q6. Explain the Nginx configuration directives required to proxy WebSockets (`Upgrade`, `Connection`, `proxy_read_timeout`).

Nginx defaults to HTTP/1.0 upstream connections, strips hop-by-hop headers (`Upgrade`, `Connection`), buffers responses, and closes idle upstream reads after 60 seconds. Each directive fixes a specific piece of that mismatch:

- `proxy_http_version 1.1;`: WebSocket `101 Switching Protocols` requires HTTP/1.1.
- `proxy_set_header Upgrade $http_upgrade;`: Forwards the client's `Upgrade: websocket` intent to the backend.
- `proxy_set_header Connection $connection_upgrade;`: Uses a `map` block so Nginx sends `upgrade` for WebSocket requests and `close` (not an empty/invalid upgrade) for regular HTTP traffic.
- `proxy_read_timeout 3600s;` and `proxy_send_timeout 3600s;`: Prevents Nginx from tearing down quiet connections at 60 seconds.
- `proxy_buffering off;`: Delivers real-time frames immediately without accumulating chunks.

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

location /ws {
    proxy_pass http://ws_backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade    $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_read_timeout          3600s;
    proxy_send_timeout          3600s;
    proxy_buffering             off;
}
```

For SSE routes alongside WebSockets, set `Connection ""`, `proxy_buffering off`, `proxy_cache off`, and `add_header X-Accel-Buffering no always`.

---

### Q7. Why do AWS ALB / Nginx drop idle WebSocket connections after 60 seconds, and how do you fix it?

Both AWS Application Load Balancer (`idle_timeout.timeout_seconds`) and Nginx (`proxy_read_timeout`) default to **60 seconds**. If no bytes flow in either direction within that window, the proxy reclaims the connection slot by sending TCP FIN/RST to prevent leaked sockets from exhausting memory or conntrack tables. Note that TCP keepalives operate below HTTP/application framing and may be disabled or configured to 2 hours on Linux, so proxies ignore them when computing idle timeout.

Fix it with **both** sides configured together—never rely solely on massive timeouts:
1. **Raise proxy timeout slightly** (e.g., ALB 120s, Nginx 3600s) so transient GC pauses or slow mobile switches do not kill healthy sockets.
2. **Send WebSocket `Ping`/`Pong` heartbeats every 25–30 seconds** (under half the shortest proxy timeout along the path):

```bash
# Uvicorn (FastAPI): Ping every 25s, drop if no Pong within 15s
uvicorn app:app --ws-ping-interval 25 --ws-ping-timeout 15
```

```javascript
// Node.js 'ws': heartbeat sweep
setInterval(() => {
  for (const ws of wss.clients) {
    if (ws.isAlive === false) { ws.terminate(); continue; }
    ws.isAlive = false;
    ws.ping();
  }
}, 25_000);
```

Heartbeats keep healthy sockets alive while actively reaping half-open dead peers (e.g., laptops closed or mobile radios lost).

---

### Q8. How do you implement per-connection rate limiting (Token Bucket) on WebSocket messages?

A Token Bucket allows short bursts while enforcing a strict long-term ceiling. Each socket tracks `tokens` (initialized to `capacity`) and `last_refill` (measured with a **monotonic** clock so NTP jumps cannot break math). On every inbound frame, compute elapsed seconds, add `elapsed * refill_rate` capped at `capacity`, and decrement `cost` if available.

```python
import time

class TokenBucket:
    def __init__(self, capacity: float, refill_rate: float) -> None:
        self.capacity = capacity
        self.refill_rate = refill_rate
        self.tokens = capacity
        self.last_refill = time.monotonic()
        self.violations = 0

    def allow(self, cost: float = 1.0) -> bool:
        now = time.monotonic()
        self.tokens = min(self.capacity, self.tokens + (now - self.last_refill) * self.refill_rate)
        self.last_refill = now
        if self.tokens >= cost:
            self.tokens -= cost
            return True
        self.violations += 1
        return False
```

In production, pair two buckets per connection—one for **message count** (e.g., burst 20, 5 msg/s) and one for **bytes** (e.g., burst 128 KiB, 32 KiB/s)—plus a strike counter that closes abusive clients with code `4429`. Also enforce per-IP and per-`user_id` limits so an attacker cannot bypass buckets simply by opening 50 parallel sockets.

---

### Q9. What is `max_size` / `maxPayload` and how does it protect against memory DoS attacks?

`max_size` (Python `websockets` / Uvicorn `--ws-max-size`) and `maxPayload` (Node.js `ws`) cap the maximum size in bytes of a single assembled WebSocket message across all continuation frames. Without a tight limit, an attacker can send a multi-hundred-megabyte message—or stream endless continuation fragments—forcing the server to buffer, concatenate, and JSON-parse the payload in RAM until the pod hits OOMKilled.

Alarmingly, the default `maxPayload` in Node.js `ws` is **100 MiB** (`104857600` bytes). Lower it to match your real domain limit (often 16–64 KiB for chat/signaling):

```javascript
const wss = new WebSocketServer({
  noServer: true,
  maxPayload: 64 * 1024,      // rejects larger messages with close code 1009
  perMessageDeflate: false,   // mitigates zip-bomb decompression amplification
});
```

```python
# Standalone Python websockets
async with websockets.serve(handler, "0.0.0.0", 8080, max_size=65_536, max_queue=32):
    ...
```

When a client exceeds `maxPayload`, the library immediately terminates the message and sends RFC 6455 close code `1009` (`Message Too Big`). Always pair this with schema validation (Pydantic/Zod) to guard against deeply nested tiny JSON payloads that blow CPU or recursion limits.

---

### Q10. How do you write automated integration tests for FastAPI or Node.js WebSocket endpoints?

For **FastAPI**, `TestClient.websocket_connect()` drives the ASGI app in-process with zero bound TCP ports, letting you assert normal flows, header checks (`origin`), ticket replay failures, and exact close codes:

```python
from fastapi.testclient import TestClient
from starlette.websockets import WebSocketDisconnect
import pytest

def test_origin_rejected(client: TestClient, ticket: str):
    with pytest.raises(WebSocketDisconnect) as exc:
        with client.websocket_connect(
            f"/ws?ticket={ticket}", headers={"origin": "https://evil.example"}
        ):
            pass
    assert exc.value.code == 1008
```

For **Node.js `ws`** (Vitest or Jest), bind your real `http.Server` + `WebSocketServer` to port `0` (`server.listen(0)`), read the ephemeral port from `server.address()`, connect real `WebSocket` clients, and tear down all sockets in `afterEach`:

```javascript
const status = await new Promise((resolve) => {
  const ws = new WebSocket(`ws://127.0.0.1:${port}/ws`, { origin: "https://evil.example" });
  ws.on("unexpected-response", (_req, res) => resolve(res.statusCode));
});
expect(status).toBe(403);
```

Always test security failure paths—missing token, replayed ticket, expired JWT, disallowed `Origin`, oversized frame (`1009`), and rate-limit flood (`4429`)—not just echo happy paths.

---

### Q11. How do you load-test WebSockets with k6 and what metrics matter most?

Unlike HTTP benchmarks focused on RPS, WebSocket load tests must hold thousands of **concurrent idle and active sockets** simultaneously while measuring message fan-out and ping/pong latency. `k6` provides `k6/ws` with native VUs, timers, and custom metrics:

```javascript
import ws from "k6/ws";
import { Trend, Counter } from "k6/metrics";

const rtt = new Trend("ws_echo_rtt_ms", true);
const errs = new Counter("ws_errors_total");

export const options = {
  stages: [{ duration: "30s", target: 500 }, { duration: "2m", target: 500 }],
  thresholds: { ws_echo_rtt_ms: ["p(95)<150", "p(99)<300"], ws_errors_total: ["count<5"] },
};

export default function () {
  ws.connect("wss://staging.example.com/ws?ticket=...", (socket) => {
    socket.on("open", () => {
      socket.setInterval(() => socket.send(JSON.stringify({ t: Date.now() })), 5000);
    });
    socket.on("message", (msg) => rtt.add(Date.now() - JSON.parse(msg).t));
    socket.on("error", () => errs.add(1));
  });
}
```

Key metrics to watch: upgrade success rate (`101`), P95/P99 message/echo RTT under broadcast load, abrupt disconnect count (`1006`), server RSS memory per connection (typically 10–100 KiB depending on stack), event-loop lag, and open file descriptors (`ulimit -n`).

---

### Q12. What happens during a Kubernetes rolling update (`SIGTERM`) to active WebSocket connections, and how do `preStop` hooks + `terminationGracePeriodSeconds` help?

During a rolling update, Kubernetes sends `SIGTERM` to the terminating Pod and concurrently removes the Pod IP from Endpoints. Because `kube-proxy` and Ingress controller updates propagate **asynchronously**, new WebSocket upgrades can still be routed to the dying Pod for several seconds after `SIGTERM`. Without draining, all active sockets snap shut abruptly with `1006`, triggering a thundering herd reconnect storm on sibling Pods.

Three settings coordinate a clean drain:
1. **`preStop` sleep hook** (e.g., `sleep 10`): Gives Ingress/kube-proxy time to stop routing new handshakes before your process stops accepting traffic.
2. **Jittered `SIGTERM` drain**: Mark readiness `503`, then close sockets in staggered batches using close code `1001` (`Going Away`) so clients reconnect smoothly across remaining pods with exponential backoff + jitter.
3. **`terminationGracePeriodSeconds`** (e.g., `120`): Must exceed `preStop` duration plus worst-case drain duration before Kubernetes sends uncatchable `SIGKILL`.

```yaml
spec:
  terminationGracePeriodSeconds: 120
  containers:
    - name: ws-gateway
      lifecycle:
        preStop:
          exec:
            command: ["sh", "-c", "sleep 10"]
```

Always pair this with a `PodDisruptionBudget` (`minAvailable` / `maxUnavailable: 1`) so voluntary node drains never drop all WebSocket pods at once.

---

### Q13. Why does `ws://` (unencrypted) often fail behind corporate proxies while `wss://` succeeds?

Corporate networks, public Wi-Fi hotspots, and enterprise gateways frequently deploy transparent HTTP proxies, antivirus scanners, and deep packet inspection (DPI) firewalls on port 80. Many older or strict HTTP proxies either:
- Strip hop-by-hop `Upgrade` and `Connection` headers on plaintext port 80, breaking the `101 Switching Protocols` handshake.
- Buffer entire responses waiting for `Content-Length` or connection close, stalling bidirectional WebSocket frames indefinitely.
- Enforce idle rules or rewrite payload bytes they do not recognize as standard HTTP.

With `wss://` over port 443, the client sends an HTTP `CONNECT` tunnel request (or connects directly over TLS). Once the TLS session is negotiated, intermediate proxies only observe encrypted opaque bytes—they cannot strip `Upgrade` headers or inspect/buffer individual WebSocket frames:

```http
CONNECT api.example.com:443 HTTP/1.1
Host: api.example.com:443

HTTP/1.1 200 Connection Established
(TLS handshake + WebSocket Upgrade proceed end-to-end inside the tunnel)
```

```text
ws://  (port 80)  -> Proxy parses HTTP, may strip Upgrade or buffer frames -> FAILS
wss:// (port 443) -> Proxy passes opaque TLS tunnel via CONNECT            -> SUCCEEDS
```

In addition, browsers enforce **mixed-content blocking**: any page served over `https://` is strictly forbidden from opening an insecure `ws://` socket. Therefore, `wss://` is mandatory in production.

---

### Q14. What Prometheus metrics should every production WebSocket service expose?

Track connection volume, throughput, close codes, latency, and security rejections—while keeping **low label cardinality** (never label by `user_id`, `connection_id`, `room_id`, or client IP):

- `ws_active_connections` (Gauge): current open sockets per pod for capacity planning and shutdown drain verification.
- `ws_messages_received_total{type}` (Counter): inbound message rate by event name.
- `ws_messages_sent_total{type}` (Counter): outbound fan-out rate (multiplies sharply during room broadcasts).
- `ws_disconnects_total{code}` (Counter): distribution of RFC 6455 close codes (`1000` clean, `1001` pod drain, `1006` abrupt drop, `1009` oversized frame, `4401` auth expired, `4429` rate limited).
- `ws_broadcast_duration_seconds` (Histogram): P50/P95/P99 fan-out duration.
- `ws_auth_failures_total{reason}` (Counter): detects Origin misconfigs, expired tickets, or credential stuffing.

```python
from prometheus_client import Counter, Gauge, Histogram

WS_ACTIVE = Gauge("ws_active_connections", "Open WebSocket connections")
WS_RX = Counter("ws_messages_received_total", "Inbound frames", ["type"])
WS_TX = Counter("ws_messages_sent_total", "Outbound frames", ["type"])
WS_DISCONNECTS = Counter("ws_disconnects_total", "Disconnects", ["code"])
WS_BROADCAST = Histogram(
    "ws_broadcast_duration_seconds",
    "Broadcast fan-out latency",
    buckets=(0.001, 0.005, 0.01, 0.05, 0.1, 0.25, 0.5, 1.0),
)
```

Alert first on `ws_disconnects_total{code="1006"}` spikes and `ws_broadcast_duration_seconds` P99 exceeding your SLA budget.

---

### Q15. Compare First-Message Auth vs Single-Use Ticket vs `HttpOnly` Cookie + Origin check.

Each pattern trades extra round-trips, proxy compatibility, and unauthenticated connection exposure differently:

| Dimension | Single-Use Ticket (`GETDEL`) | `HttpOnly` Cookie + Origin | First-Message Auth Frame |
| --- | --- | --- | --- |
| Extra RTT before WS? | Yes (`POST /api/ws-ticket`) | No (sent automatically) | 1 WS frame RTT after `101` |
| Credential in URL/logs? | Opaque 30s ticket only | No | No |
| CSWSH risk? | None (with Origin check) | **High** without strict Origin check | None (no ambient cookie) |
| Unauth `101` sockets? | No (rejected pre-upgrade) | No (rejected pre-upgrade) | Yes (up to 3–5s timeout) |
| Works with JWT/OAuth SPAs? | Yes (ideal fit) | Requires cookie session bridge | Yes |
| Handles huge JWTs? | Yes (stored in Redis) | Cookie limit ~4 KiB | Yes (frame payload limit) |

```text
Choose Single-Use Ticket   -> Default for SPAs using Bearer JWTs / OAuth2
Choose HttpOnly Cookie     -> Best for same-site web apps with server sessions (+ strict Origin check)
Choose First-Message Auth  -> Useful for shared browser/mobile/CLI SDKs when no REST pre-call is desired
```

Regardless of which pattern you choose, enforce `wss://`, strict `Origin` validation for browsers, mid-connection expiry/revocation, and redacted structured logs.
