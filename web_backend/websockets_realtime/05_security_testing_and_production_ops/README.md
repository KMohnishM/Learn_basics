# Security, Testing, and Production Operations for WebSockets

Moving a WebSocket service from a local prototype to internet-facing production changes the threat model and operational failure modes completely. Unlike stateless HTTP request-response APIs, WebSockets hold long-lived stateful TCP connections through browsers, corporate proxies, load balancers, reverse proxies, and Kubernetes pods. Every layer introduces distinct security risks and lifecycle constraints.

## Learning Objectives

By the end of this module, you will be able to:

1. Authenticate browser and non-browser WebSocket clients safely without exposing credentials in URLs or logs.
2. Explain and prevent Cross-Site WebSocket Hijacking (CSWSH) using strict server-side `Origin` allowlists and anti-forgery tokens.
3. Enforce per-message authorization, mid-connection token revocation, payload limits, connection quotas, and Token Bucket rate limiting.
4. Configure Nginx, AWS ALB, and Kubernetes Ingress/Deployments for long-lived WebSocket and SSE traffic with graceful connection draining.
5. Write automated integration tests in Python (`pytest` + FastAPI) and Node.js (`ws` + Vitest), and execute load tests with k6.
6. Instrument WebSocket servers with low-cardinality Prometheus metrics, safe structured JSON logs, and actionable alerts.

## Prerequisites

- Completion of Modules 1 through 4 (HTTP Upgrade handshake, FastAPI/Node servers, SSE, Redis Pub/Sub).
- Python 3.10+ (`fastapi`, `uvicorn`, `websockets`, `redis`, `pytest`, `httpx`, `prometheus-client`, `pyjwt`).
- Node.js 18+ (`ws`, `express`, `ioredis`, `prom-client`, `vitest`).
- Optional: Redis 6.2+ (for atomic `GETDEL`), `k6`, Docker, and `nginx` for local verification.

---

## 1. Authentication Patterns for WebSockets

### Why Browser `new WebSocket()` Cannot Send Custom `Authorization` Headers

The WHATWG WebSocket API in browsers defines only two constructor signatures:

```javascript
new WebSocket(url);
new WebSocket(url, protocols);
```

There is no `headers` option. Browsers intentionally restrict arbitrary headers on WebSocket upgrades so JavaScript cannot forge hop-by-hop headers or spoof browser-managed headers like `Origin`, `Host`, or `Cookie`. Consequently, the standard REST pattern:

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

is **unavailable** to browser JavaScript clients (though non-browser clients such as mobile apps, CLIs, and server-to-server workers using `websockets` or `ws` can still pass `Authorization` headers freely).

> **Warning on the `Sec-WebSocket-Protocol` workaround:** Some teams stuff a JWT into the subprotocol parameter (`new WebSocket(url, ["bearer", jwt])`). Avoid this pattern: subprotocol values are intended for application protocol negotiation, must obey strict RFC 7230 token syntax (base64url characters pass, arbitrary characters do not), require the server to echo a selected subprotocol, and frequently appear in debug telemetry or proxy diagnostics.

Below are the four established authentication patterns and their production trade-offs.

---

### Pattern A: Query String JWT (`?token=<jwt>`)

```javascript
// Client (discouraged for long-lived or sensitive tokens)
const ws = new WebSocket(`wss://api.example.com/ws?token=${encodeURIComponent(jwt)}`);
```

#### Why Query String Tokens Are Risky

Passing a bearer JWT in the query string violates confidentiality best practices across almost every layer of a modern web stack:

1. **Reverse proxy and load balancer access logs:** Nginx, Envoy, HAProxy, AWS ALB, and CloudFront log the full request URI including query parameters by default. Every connection writes a live credential to disk, CloudWatch, Datadog, or Splunk.
2. **Browser history and DevTools exports:** HAR files, crash reports, and extensions inspect full request URLs.
3. **Referrer leakage and APM traces:** Distributed tracing tools (OpenTelemetry spans, Sentry breadcrumbs) routinely record `http.target` or `url.full`, spreading tokens to observability SaaS vendors.
4. **Long blast radius:** Even if the JWT expires in 15 minutes, logs retained for 30-90 days expose credentials valid during that window—and refresh tokens or long-lived session JWTs become critical leaks.

Only consider query string tokens if the token is **opaque, extremely short-lived, and single-use**—which brings us to Pattern B.

---

### Pattern B: Short-Lived Single-Use Ticket (`POST /api/ws-ticket`) — Recommended for Token Auth

The single-use ticket pattern preserves the ergonomics of connecting via URL query parameter while eliminating the risk of leaking a bearer JWT.

```text
Browser                         API / WS Server                      Redis
  |                                    |                               |
  |-- POST /api/ws-ticket ------------>|                               |
  |   Authorization: Bearer <jwt>      |-- SET ws:ticket:<id> <json> ->|
  |                                    |       EX 30                   |
  |<-- 200 {"ticket": "<opaque>"} -----|                               |
  |                                    |                               |
  |-- GET /ws?ticket=<opaque> -------->|                               |
  |   Upgrade: websocket               |-- GETDEL ws:ticket:<id> ----->|
  |   Origin: https://app.example.com  |<-- <json> (deleted atomically)|
  |<-- 101 Switching Protocols --------|                               |
  |                                    |                               |
  |-- (replay same ticket) ----------->|-- GETDEL ws:ticket:<id> ----->|
  |<-- HTTP 401/403 (or close 4401) ---|<-- nil -----------------------|
```

Key security properties:

- **Zero JWT exposure in WS URLs:** Logs only see a random 256-bit opaque string that is already invalidated before the socket carries its first frame.
- **Atomic replay prevention:** Redis `GETDEL` (introduced in Redis 6.2) reads and deletes the key in one atomic operation. Two racing connections presenting the same ticket cannot both succeed.
- **Tight TTL (15–30 seconds):** Unused tickets expire automatically, keeping Redis memory bounded and limiting interception windows.
- **Standard CORS + `Authorization` on REST:** The ticket endpoint is a normal `POST` request, so existing auth middleware, RBAC checks, and rate limits apply unchanged.

#### Runnable FastAPI + Redis Implementation

```python
# auth_ticket.py
import json
import secrets
from typing import Optional
from fastapi import Depends, FastAPI, Header, HTTPException, WebSocket, status
import jwt
import redis.asyncio as redis

JWT_SECRET = "replace-with-env-secret-min-32-bytes"
JWT_ALGO = "HS256"
ALLOWED_ORIGINS = {"https://app.example.com"}
TICKET_TTL_SECONDS = 30

app = FastAPI()
rdb = redis.from_url("redis://localhost:6379/0", decode_responses=True)


def verify_jwt(token: str) -> dict:
    try:
        return jwt.decode(token, JWT_SECRET, algorithms=[JWT_ALGO])
    except jwt.PyJWTError as exc:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired token",
        ) from exc


def get_current_user(authorization: Optional[str] = Header(default=None)) -> dict:
    if not authorization or not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Missing Bearer token")
    return verify_jwt(authorization.removeprefix("Bearer ").strip())


@app.post("/api/ws-ticket")
async def issue_ws_ticket(user: dict = Depends(get_current_user)) -> dict:
    ticket = secrets.token_urlsafe(32)
    payload = {
        "user_id": user["sub"],
        "roles": user.get("roles", []),
        "token_exp": user["exp"],
        "jti": user.get("jti"),
    }
    await rdb.set(f"ws:ticket:{ticket}", json.dumps(payload), ex=TICKET_TTL_SECONDS)
    return {"ticket": ticket, "expires_in": TICKET_TTL_SECONDS}


@app.websocket("/ws")
async def websocket_endpoint(websocket: WebSocket):
    # 1. Validate Origin before accepting the handshake
    origin = websocket.headers.get("origin")
    if origin not in ALLOWED_ORIGINS:
        await websocket.close(code=1008, reason="Forbidden origin")
        return

    # 2. Extract and atomically consume the single-use ticket
    ticket = websocket.query_params.get("ticket")
    if not ticket:
        await websocket.close(code=4401, reason="Missing ticket")
        return

    raw = await rdb.getdel(f"ws:ticket:{ticket}")
    if raw is None:
        await websocket.close(code=4401, reason="Invalid or expired ticket")
        return

    session = json.loads(raw)
    await websocket.accept()
    await websocket.send_json({"type": "welcome", "user_id": session["user_id"]})

    try:
        while True:
            data = await websocket.receive_json()
            await websocket.send_json({"type": "echo", "data": data})
    except Exception:
        pass
```

> **Note on pre-accept close codes in FastAPI/Starlette:** Calling `await websocket.close(code=...)` before `await websocket.accept()` prevents completing the `101` handshake on real ASGI servers (Uvicorn rejects the upgrade with HTTP `403 Forbidden`), which protects server resources from unauthenticated sockets. In Starlette's in-process `TestClient`, the `WebSocketDisconnect` exception exposes the `code` argument passed to `close()`.

> **Note on Redis < 6.2:** If you run an older Redis instance without `GETDEL`, use a short Lua script (`local v = redis.call('GET', KEYS[1]); if v then redis.call('DEL', KEYS[1]) end; return v`) or a `MULTI`/`EXEC` transaction (`GET` + `DEL`) to preserve atomicity. Never run separate non-atomic `GET` then `DEL` calls from application code.

#### Runnable Node.js (`express` + `ws` + `ioredis`) Implementation

```javascript
// authTicketServer.js
import crypto from "node:crypto";
import http from "node:http";
import express from "express";
import Redis from "ioredis";
import { WebSocketServer } from "ws";

const ALLOWED_ORIGINS = new Set(["https://app.example.com"]);
const TICKET_TTL_SECONDS = 30;

const app = express();
const redis = new Redis(process.env.REDIS_URL ?? "redis://localhost:6379");

// Assume authenticateHttp middleware verifies the Bearer JWT and sets req.user
app.post("/api/ws-ticket", authenticateHttp, async (req, res) => {
  const ticket = crypto.randomBytes(32).toString("base64url");
  const session = {
    userId: req.user.sub,
    roles: req.user.roles ?? [],
    tokenExp: req.user.exp,
  };
  await redis.set(
    `ws:ticket:${ticket}`,
    JSON.stringify(session),
    "EX",
    TICKET_TTL_SECONDS
  );
  res.json({ ticket, expiresIn: TICKET_TTL_SECONDS });
});

const server = http.createServer(app);
const wss = new WebSocketServer({ noServer: true, maxPayload: 64 * 1024 });

server.on("upgrade", async (req, socket, head) => {
  const reject = (code, text) => {
    socket.write(`HTTP/1.1 ${code} ${text}\r\nConnection: close\r\n\r\n`);
    socket.destroy();
  };

  const url = new URL(req.url, `http://${req.headers.host}`);
  if (url.pathname !== "/ws") {
    return reject(404, "Not Found");
  }

  const origin = req.headers.origin;
  if (!origin || !ALLOWED_ORIGINS.has(origin)) {
    return reject(403, "Forbidden");
  }

  const ticket = url.searchParams.get("ticket");
  if (!ticket) {
    return reject(401, "Unauthorized");
  }

  try {
    const raw = await redis.getdel(`ws:ticket:${ticket}`);
    if (!raw) {
      return reject(401, "Unauthorized");
    }
    const session = JSON.parse(raw);
    wss.handleUpgrade(req, socket, head, (ws) => {
      ws.session = session;
      wss.emit("connection", ws, req);
    });
  } catch {
    return reject(500, "Internal Server Error");
  }
});

wss.on("connection", (ws) => {
  ws.send(JSON.stringify({ type: "welcome", userId: ws.session.userId }));
});

server.listen(8080);
```

Rejecting unauthorized upgrades during `server.on("upgrade")` with an HTTP `401`/`403` prevents allocating a `WebSocket` object or sending `101 Switching Protocols`. On reconnect, the browser client must request a fresh ticket from `POST /api/ws-ticket` before opening the next socket.

---

### Pattern C: `HttpOnly` Session Cookie

If your application already authenticates users with server-side session cookies, the browser automatically attaches matching cookies to the HTTP `Upgrade` request—even without any token handling in JavaScript:

```http
Set-Cookie: sid=<opaque-id>; HttpOnly; Secure; SameSite=Lax; Path=/
```

Advantages:
- XSS payloads cannot read the raw cookie via `document.cookie`.
- Zero extra HTTP round-trip before opening the WebSocket.
- Session revocation happens centrally in Redis/DB.

Critical caveat:
- Cookies are **ambient credentials**. Whenever any tab opens `new WebSocket("wss://api.example.com/ws")`, the browser attaches the cookie regardless of which website initiated the script. Therefore, **strict `Origin` validation during the HTTP Upgrade handshake is mandatory** to defeat CSWSH (covered in Section 2).

```javascript
// Cookie-based Upgrade verification in Node.js (cookie parsed via 'cookie' package)
import { parse } from "cookie";

async function authenticateCookieUpgrade(req) {
  const origin = req.headers.origin;
  if (!ALLOWED_ORIGINS.has(origin)) {
    return { ok: false, status: 403, reason: "Invalid origin" };
  }
  const cookies = parse(req.headers.cookie ?? "");
  const sid = cookies.sid;
  if (!sid) {
    return { ok: false, status: 401, reason: "Missing session cookie" };
  }
  const raw = await redis.get(`session:${sid}`);
  if (!raw) {
    return { ok: false, status: 401, reason: "Expired session" };
  }
  return { ok: true, session: JSON.parse(raw) };
}
```

---

### Pattern D: First-Message Auth Frame

With first-message authentication, the server accepts the `101 Switching Protocols` handshake unauthenticated, immediately starts a strict deadline timer (commonly 3–5 seconds), and requires the very first application frame to authenticate the connection:

```json
{"type": "auth", "token": "eyJhbGciOiJIUzI1NiIs..."}
```

#### Runnable FastAPI Implementation

```python
import asyncio
from fastapi import WebSocket

AUTH_TIMEOUT_SECONDS = 5.0

async def authenticate_first_message(websocket: WebSocket) -> dict | None:
    await websocket.accept()
    try:
        msg = await asyncio.wait_for(
            websocket.receive_json(),
            timeout=AUTH_TIMEOUT_SECONDS,
        )
    except asyncio.TimeoutError:
        await websocket.close(code=4408, reason="Auth timeout")
        return None
    except Exception:
        await websocket.close(code=1008, reason="Malformed auth frame")
        return None

    if msg.get("type") != "auth" or not isinstance(msg.get("token"), str):
        await websocket.close(code=4401, reason="Expected auth frame first")
        return None

    try:
        claims = verify_jwt(msg["token"])
    except Exception:
        await websocket.close(code=4401, reason="Invalid token")
        return None

    await websocket.send_json({"type": "auth_ok", "user_id": claims["sub"]})
    return claims
```

Trade-offs of First-Message Auth:
- **Pros:** No credentials in URL query strings, HTTP headers, or reverse proxy access logs; works identically for browsers and non-browsers; handles large JWTs without hitting proxy header/URI size limits.
- **Cons:** Unauthenticated actors can still open `101` connections and consume file descriptors/memory for up to 5 seconds (requires tight per-IP connection limits and TLS/ingress throttling); authentication logic cannot rely on HTTP-level middleware; clients must wait for `auth_ok` before sending business commands.

---

### Authentication Pattern Comparison

| Pattern | Token in Access Logs? | Vulnerable to CSWSH? | Extra Round-Trip? | Unauth Sockets Open? | Best Fit |
| --- | --- | --- | --- | --- | --- |
| Query String JWT | Yes (high risk) | No | No | No | Avoid in production |
| Single-Use Ticket (`GETDEL`) | Opaque 30s ticket only | No (with Origin check) | Yes (`POST /api/ws-ticket`) | No | SPAs and JWT/OAuth APIs |
| `HttpOnly` Session Cookie | No | **Yes** without Origin check | No | No | Same-site cookie-based web apps |
| First-Message Auth Frame | No | No | 1 WS frame RTT | Yes (for auth timeout) | Multi-client SDKs or large tokens |

---

## 2. Cross-Site WebSocket Hijacking (CSWSH) & Origin Validation

### How CSWSH Works

Cross-Site WebSocket Hijacking is the WebSocket equivalent of Cross-Site Request Forgery (CSRF)—except **worse**, because once hijacked, the attacker obtains a **full-duplex channel** to both send actions AND read private server responses.

```text
Victim Browser (logged into bank.example)      evil.example          bank.example/ws
  |                                                 |                      |
  |-- Visits malicious page ----------------------->|                      |
  |<-- JS: new WebSocket("wss://bank.example/ws") --|                      |
  |                                                 |                      |
  |-- GET /ws HTTP/1.1 --------------------------------------------------->|
  |   Upgrade: websocket                                                   |
  |   Origin: https://evil.example                                         |
  |   Cookie: session=VALID_VICTIM_COOKIE  (attached automatically!)       |
  |                                                                        |
  |<-- 101 Switching Protocols (if Origin is NOT checked!) ----------------|
  |                                                                        |
  |<== Private account events streamed to evil.example JS =================|
  |==> Unauthorized transfer commands executed as victim =================>|
```

### Why CORS Does NOT Protect WebSockets

Many engineers assume CORS policies block cross-origin WebSockets. They do not:

1. **No preflight request:** The browser never sends an `OPTIONS` preflight for `new WebSocket(...)`.
2. **Same-Origin Policy does not apply to WS upgrades:** Browsers happily open a WebSocket to any `ws://` or `wss://` origin and send cookies for that target domain.
3. **No browser-enforced response blocking:** Unlike `fetch()`, where the browser hides the response body if `Access-Control-Allow-Origin` is missing, once a server returns `101 Switching Protocols` to a WebSocket upgrade, the browser hands full read/write access on the socket to the initiating page's JavaScript.

Responsibility rests entirely on the **server** to inspect the `Origin` header during the HTTP Upgrade handshake.

### Common Origin Validation Bugs

Never write naive string checks:

```python
# VULNERABLE: substring match accepts https://app.example.com.evil.com
if "app.example.com" in origin:
    allow()

# VULNERABLE: suffix match accepts https://evil-app.example.com
if origin.endswith("app.example.com"):
    allow()

# VULNERABLE: unescaped regex dot matches https://appXexampleXcom
if re.match(r"https://app.example.com", origin):
    allow()

# VULNERABLE: allowing missing Origin blindly when cookies are used
if origin is None or origin in ALLOWED_ORIGINS:
    allow()
```

Note that browsers always send `Origin` on WebSocket upgrade requests (and send literal `"null"` from sandboxed iframes or `file://` pages). Reject `"null"` unconditionally for cookie-authenticated endpoints. Non-browser clients (Python scripts, Go services, mobile apps) may omit `Origin`; only allow missing `Origin` on endpoints authenticated strictly via non-ambient tokens (`Authorization` header or single-use ticket), never on cookie-only endpoints.

### Strict Server-Side Origin Allowlist

```python
# origin_guard.py
from urllib.parse import urlsplit
import os

def load_allowed_origins() -> frozenset[str]:
    raw = os.getenv("WS_ALLOWED_ORIGINS", "https://app.example.com")
    normalized = set()
    for entry in raw.split(","):
        entry = entry.strip()
        if not entry:
            continue
        parts = urlsplit(entry)
        if parts.scheme not in {"http", "https"} or not parts.netloc:
            raise ValueError(f"Invalid origin entry: {entry!r}")
        normalized.add(f"{parts.scheme}://{parts.netloc}".lower())
    return frozenset(normalized)

ALLOWED_ORIGINS = load_allowed_origins()

def is_origin_allowed(origin: str | None, *, allow_missing: bool = False) -> bool:
    if origin is None:
        return allow_missing
    if origin.lower() == "null":
        return False
    parts = urlsplit(origin)
    if parts.scheme not in {"http", "https"} or not parts.netloc or parts.path:
        return False
    canonical = f"{parts.scheme}://{parts.netloc}".lower()
    return canonical in ALLOWED_ORIGINS
```

Notice `parts.path` check and scheme+netloc canonicalization: an `Origin` header must contain only `scheme://host[:port]` with no trailing slash or path. Combine strict `Origin` checking with either:
- Single-use `ws-ticket` bound to the authenticated user (and optionally bound to the `Origin` that requested the ticket), OR
- A CSRF token for cookie-authenticated apps, OR
- `SameSite=Strict` cookies (note: `SameSite=Lax` allows top-level GET navigations, though browsers do not treat WS upgrades as top-level navigations—still never rely solely on `SameSite` because older browsers and same-site subdomain takeovers bypass it).

---

## 3. Authorization, Rate Limiting & DoS Prevention

Authentication answers *who* opened the socket; authorization and resource limits protect *what* they can touch and *how much* server capacity they can consume.

### Per-Message Authorization

Never trust a WebSocket message simply because the initial handshake succeeded. Clients can forge `room_id`, `tenant_id`, or `action` fields inside any JSON frame (Insecure Direct Object Reference / IDOR).

Enforce authorization on every sensitive command:

```python
async def handle_client_frame(ws: WebSocket, session: dict, msg: dict):
    action = msg.get("action")
    room_id = msg.get("room_id")

    if action == "send_message":
        # Check live membership/ACL rather than trusting client-supplied tenant/room
        if not await authz.is_room_member(user_id=session["user_id"], room_id=room_id):
            await ws.send_json({"type": "error", "code": "FORBIDDEN", "room_id": room_id})
            return
        await broadcast_to_room(room_id, session["user_id"], msg["text"])
```

Cache membership lookups in Redis or a short-TTL local LRU cache (5–30 seconds), invalidated on `member_removed` events, so per-message checks stay sub-millisecond without hitting Postgres on every chat message.

### Mid-Connection Token Expiration & Revocation

HTTP APIs re-verify JWTs on every request. A WebSocket opened at 09:00 with a 15-minute JWT stays open past 09:15 unless you explicitly enforce expiration and revocation:

1. **Track `token_exp` on connection state:** Before handling privileged actions (and in a periodic reaper task), verify `time.time() < session["token_exp"]`.
2. **In-band token refresh:** Before expiry, the client obtains a fresh JWT via HTTPS and sends `{"type": "auth_refresh", "token": "<new_jwt>"}`. The server validates the new JWT, verifies `new_claims["sub"] == session["user_id"]`, and updates `session["token_exp"]`.
3. **Active revocation via Redis Pub/Sub:** When a user logs out, resets their password, or is banned, publish `user_id` (or `jti`) to an `auth:revoked` channel. Every WS pod subscribes and immediately closes matching local sockets with custom application close code `4401` (Session Expired / Revoked).

```python
# Close code conventions (RFC 6455 reserves 4000-4999 for application use)
CLOSE_UNAUTHORIZED = 4401
CLOSE_FORBIDDEN = 4403
CLOSE_AUTH_TIMEOUT = 4408
CLOSE_RATE_LIMITED = 4429
```

### Max Payload Size (`maxPayload` / `max_size`)

Unbounded frame sizes are one of the easiest memory exhaustion DoS vectors: a single attacker sends a 500 MB JSON frame, forcing the server to buffer, decompress, and parse it until the process hits OOMKilled.

- **Node.js `ws`:** Default `maxPayload` is **100 MiB** (`104857600` bytes)—far too large for chat, notifications, or signaling! Set it explicitly (e.g., `64 * 1024` for 64 KiB):
  ```javascript
  const wss = new WebSocketServer({
    noServer: true,
    maxPayload: 64 * 1024, // Closes with 1009 (Message Too Big) when exceeded
    perMessageDeflate: false, // Prevents compression bomb ("zip bomb") CPU/RAM amplification
  });
  ```
- **Python `websockets` / Uvicorn (FastAPI):**
  ```python
  # Standalone websockets library
  async with websockets.serve(handler, "0.0.0.0", 8080, max_size=65_536, max_queue=32):
      ...
  ```
  ```bash
  # Uvicorn CLI for FastAPI
  uvicorn app:app --ws-max-size 65536 --ws-ping-interval 25 --ws-ping-timeout 15
  ```
- **Application-level validation:** Always parse frames into strict schemas (Pydantic in Python, Zod in TypeScript) with bounded string lengths, array sizes, and nesting depth. Note also that `perMessageDeflate` enables CRIME/BREACH-style risks when secrets mix with attacker input and amplifies decompression RAM; disable it unless bandwidth savings are proven necessary and tuned with `threshold` and `concurrencyLimit`.

### Per-Connection Token Bucket Rate Limiter

A **Token Bucket** allows short natural bursts (e.g., a user pasting two messages quickly or sending cursor updates) while strictly capping sustained message rates.

- Bucket starts with `capacity` tokens (e.g., `20`).
- Tokens refill continuously at `refill_rate` tokens/second (e.g., `5` tokens/s).
- Each message consumes `1` token (or `cost` proportional to payload bytes for bandwidth limiting).
- If `tokens < cost`, the message is throttled. After repeated violations (strike counter), close the socket with `1008` or `4429`.

#### Runnable Python Token Bucket

```python
import time
from dataclasses import dataclass, field


@dataclass
class TokenBucket:
    capacity: float
    refill_rate: float  # tokens per second
    tokens: float = field(init=False)
    last_refill: float = field(init=False)
    violations: int = 0

    def __post_init__(self) -> None:
        self.tokens = self.capacity
        self.last_refill = time.monotonic()

    def allow(self, cost: float = 1.0) -> bool:
        now = time.monotonic()
        elapsed = now - self.last_refill
        self.last_refill = now
        self.tokens = min(self.capacity, self.tokens + elapsed * self.refill_rate)
        if self.tokens >= cost:
            self.tokens -= cost
            return True
        self.violations += 1
        return False
```

#### Runnable Node.js Token Bucket

```javascript
export class TokenBucket {
  constructor(capacity, refillRatePerSec) {
    this.capacity = capacity;
    this.refillRate = refillRatePerSec;
    this.tokens = capacity;
    this.lastRefill = performance.now();
    this.violations = 0;
  }

  allow(cost = 1) {
    const now = performance.now();
    const elapsedSec = (now - this.lastRefill) / 1000;
    this.lastRefill = now;
    this.tokens = Math.min(this.capacity, this.tokens + elapsedSec * this.refillRate);
    if (this.tokens >= cost) {
      this.tokens -= cost;
      return true;
    }
    this.violations += 1;
    return false;
  }
}

// Usage inside wss.on("connection", (ws) => ...)
const msgBucket = new TokenBucket(20, 5);   // burst 20 msgs, 5 msgs/s sustained
const byteBucket = new TokenBucket(128 * 1024, 32 * 1024); // 128 KiB burst, 32 KiB/s

ws.on("message", (data, isBinary) => {
  const bytes = Buffer.isBuffer(data) ? data.length : Buffer.byteLength(data);
  if (!msgBucket.allow(1) || !byteBucket.allow(bytes)) {
    ws.send(JSON.stringify({ type: "error", code: "RATE_LIMITED" }));
    if (msgBucket.violations >= 10 || byteBucket.violations >= 10) {
      ws.close(4429, "Rate limit exceeded");
    }
    return;
  }
  handleMessage(ws, data, isBinary);
});
```

Use `time.monotonic()` / `performance.now()` instead of wall-clock time so NTP clock adjustments cannot freeze or overflow the bucket.

### Connection Limits, Idle Timeouts, and Mandatory `wss://`

- **Connection caps:** Limit concurrent sockets both **per IP** (e.g., Nginx `limit_conn` to stop connection floods, accounting generously for NAT offices/universities) and **per authenticated `user_id`** (e.g., max 10 tabs/devices tracked via Redis hash or counter with TTL).
- **Idle & handshake timeouts:** Enforce TLS/HTTP header timeouts (5–10s) to stop Slowloris attacks. Detect dead TCP peers with WebSocket `Ping`/`Pong` heartbeats every 25–30 seconds and disconnect peers missing two consecutive pongs.
- **Why `wss://` (TLS) is mandatory in production:**
  1. **Mixed content blocking:** Browsers forbid `ws://` connections initiated from `https://` pages.
  2. **Corporate proxy failures:** Transparent HTTP proxies, DPI firewalls, and legacy gateways often strip `Upgrade` headers or buffer/corrupt plaintext port 80 `ws://` frames. Over `wss://` on port 443, the client establishes an encrypted TLS tunnel via HTTP `CONNECT`, making WebSocket frames opaque and reliable through hostile intermediaries.
  3. **Confidentiality & integrity:** Plaintext `ws://` exposes tickets, session cookies, and message bodies to passive interception and MITM frame injection.

---

## 4. Reverse Proxies, Load Balancers & Kubernetes

### Production Nginx Config (WebSockets + SSE)

Two hop-by-hop headers—`Upgrade` and `Connection`—are **not** forwarded automatically by Nginx. You must also switch upstream connections to HTTP/1.1, raise read timeouts (default `60s`), and disable buffering for streaming responses.

```nginx
# /etc/nginx/conf.d/realtime.conf

# Preserve "upgrade" when client asks for WebSocket; otherwise close cleanly
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

# Connection cap zone (per client IP)
limit_conn_zone $binary_remote_addr zone=ws_conn_per_ip:20m;

# Redact query string (e.g. ?ticket=...) from access logs
log_format ws_safe '$remote_addr - [$time_local] "$request_method $uri $server_protocol" '
                   '$status $body_bytes_sent "$http_origin" "$http_user_agent"';

upstream realtime_backend {
    least_conn;
    server 10.0.1.10:8080 max_fails=3 fail_timeout=10s;
    server 10.0.1.11:8080 max_fails=3 fail_timeout=10s;
    keepalive 64;
}

server {
    listen 443 ssl;
    http2 on; # Nginx 1.25.1+; on older Nginx use: listen 443 ssl http2;
    server_name api.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;

    access_log /var/log/nginx/realtime_access.log ws_safe;

    # WebSocket endpoint
    location /ws {
        limit_conn ws_conn_per_ip 50;

        proxy_pass http://realtime_backend;
        proxy_http_version 1.1;

        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        $connection_upgrade;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Prevent 60s default idle disconnect (still send app heartbeats every 25-30s!)
        proxy_connect_timeout 10s;
        proxy_read_timeout    3600s;
        proxy_send_timeout    3600s;

        # Disable buffering for real-time low latency
        proxy_buffering off;
        proxy_request_buffering off;
    }

    # Server-Sent Events (SSE) endpoint
    location /events {
        proxy_pass http://realtime_backend;
        proxy_http_version 1.1;

        # Required so upstream keep-alive does not block SSE stream flushing
        proxy_set_header Connection        "";
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_buffering         off;
        proxy_cache             off;
        chunked_transfer_encoding on;
        proxy_read_timeout      3600s;
        add_header X-Accel-Buffering no always;
    }
}
```

### AWS Application Load Balancer (ALB)

- ALB natively supports WebSockets (`ws://` and `wss://`) and HTTP/1.1 Upgrade.
- **Default idle timeout is 60 seconds** (configurable from 1 to 4000 seconds). If neither client nor server sends a frame (including Ping/Pong) within 60 seconds, ALB closes the TCP connection abruptly.
- **Best practice:** Do **not** just crank idle timeout to 4000s—that masks genuinely dead mobile connections. Keep ALB idle timeout modest (e.g., 120s) and send server-side Ping frames every **25–30 seconds**.
- **Deregistration delay:** During deployments/autoscaling, ALB stops sending *new* connections and allows existing sockets up to `deregistration_delay.timeout_seconds` (default 300s) before forcibly terminating them. Set this slightly above your application's graceful drain period.
- **Stickiness:** Pure WebSockets do not require sticky sessions (the single TCP connection stays pinned to one target for its lifetime). Only enable ALB target group stickiness if you use Socket.IO HTTP long-polling fallback.

### Kubernetes Ingress, Graceful Shutdown & Connection Draining

When Kubernetes rolls a Deployment, it simultaneously removes the Pod from Service endpoints and sends `SIGTERM`. Because kube-proxy / Ingress controller rule updates are **asynchronous**, new WebSocket upgrades can still arrive for a few seconds after `SIGTERM`!

Use a `preStop` sleep hook + sufficient `terminationGracePeriodSeconds` + jittered `SIGTERM` draining:

```yaml
# k8s-realtime.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ws-gateway
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: ws-gateway
  template:
    metadata:
      labels:
        app: ws-gateway
    spec:
      # Must exceed preStop sleep + max drain time
      terminationGracePeriodSeconds: 120
      containers:
        - name: ws-gateway
          image: ghcr.io/example/ws-gateway:1.4.0
          ports:
            - containerPort: 8080
          lifecycle:
            preStop:
              exec:
                # Let Ingress/kube-proxy finish removing Pod IP before server stops accepting
                command: ["sh", "-c", "sleep 10"]
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 8080
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health/live
              port: 8080
            periodSeconds: 15
          resources:
            requests:
              cpu: "500m"
              memory: "512Mi"
            limits:
              memory: "2Gi"
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ws-ingress
  annotations:
    nginx.ingress.kubernetes.io/proxy-http-version: "1.1"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
    nginx.ingress.kubernetes.io/proxy-buffering: "off"
    nginx.ingress.kubernetes.io/upstream-hash-by: "$remote_addr"
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
    - hosts: ["api.example.com"]
      secretName: api-tls
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /ws
            pathType: Prefix
            backend:
              service:
                name: ws-gateway
                port:
                  number: 8080
```

In your application `SIGTERM` handler, avoid closing 20,000 sockets in the exact same millisecond—that triggers a **thundering herd** reconnect storm on the remaining pods. Drain in jittered batches with close code `1001` (`Going Away`):

```javascript
async function gracefulShutdown(wss, server) {
  isDraining = true; // /health/ready immediately returns 503
  const clients = Array.from(wss.clients);
  const batchSize = 200;

  for (let i = 0; i < clients.length; i += batchSize) {
    const batch = clients.slice(i, i + batchSize);
    for (const ws of batch) {
      ws.close(1001, "Server restarting");
    }
    await new Promise((r) => setTimeout(r, 250)); // spread reconnect wave
  }

  server.close(() => process.exit(0));
}

process.on("SIGTERM", () => {
  gracefulShutdown(wss, server);
});
```

---

## 5. Testing WebSockets

### Python Integration Tests (`pytest` + FastAPI `TestClient`)

FastAPI's `TestClient` exposes a synchronous `websocket_connect()` context manager backed by Starlette's ASGI test runner, letting you verify origin validation, single-use ticket consumption, replay rejection, and message flow with zero open TCP ports.

```python
# test_ws_security.py
import pytest
from fastapi.testclient import TestClient
from starlette.websockets import WebSocketDisconnect
import jwt
import time

from auth_ticket import app, rdb, JWT_SECRET, JWT_ALGO


def make_jwt(sub: str = "user-42", ttl: int = 300) -> str:
    payload = {"sub": sub, "roles": ["member"], "exp": int(time.time()) + ttl}
    return jwt.encode(payload, JWT_SECRET, algorithm=JWT_ALGO)


@pytest.fixture
def client(monkeypatch):
    # Lightweight in-memory Redis substitute for hermetic unit/integration tests
    store: dict[str, str] = {}

    async def fake_set(key, val, ex=None):
        store[key] = val

    async def fake_getdel(key):
        return store.pop(key, None)

    monkeypatch.setattr(rdb, "set", fake_set)
    monkeypatch.setattr(rdb, "getdel", fake_getdel)
    return TestClient(app)


def test_ws_ticket_happy_path(client):
    token = make_jwt("alice")
    resp = client.post("/api/ws-ticket", headers={"Authorization": f"Bearer {token}"})
    assert resp.status_code == 200
    ticket = resp.json()["ticket"]

    headers = {"origin": "https://app.example.com"}
    with client.websocket_connect(f"/ws?ticket={ticket}", headers=headers) as ws:
        welcome = ws.receive_json()
        assert welcome == {"type": "welcome", "user_id": "alice"}

        ws.send_json({"hello": "world"})
        echo = ws.receive_json()
        assert echo == {"type": "echo", "data": {"hello": "world"}}


def test_ws_ticket_cannot_be_replayed(client):
    token = make_jwt("bob")
    ticket = client.post(
        "/api/ws-ticket", headers={"Authorization": f"Bearer {token}"}
    ).json()["ticket"]
    headers = {"origin": "https://app.example.com"}

    with client.websocket_connect(f"/ws?ticket={ticket}", headers=headers) as ws:
        assert ws.receive_json()["user_id"] == "bob"

    # Second connection with the same ticket must fail
    with pytest.raises(WebSocketDisconnect) as exc_info:
        with client.websocket_connect(f"/ws?ticket={ticket}", headers=headers):
            pass
    assert exc_info.value.code == 4401


def test_ws_rejects_disallowed_origin(client):
    token = make_jwt("carol")
    ticket = client.post(
        "/api/ws-ticket", headers={"Authorization": f"Bearer {token}"}
    ).json()["ticket"]

    with pytest.raises(WebSocketDisconnect) as exc_info:
        with client.websocket_connect(
            f"/ws?ticket={ticket}", headers={"origin": "https://evil.example"}
        ):
            pass
    assert exc_info.value.code == 1008
```

Run with:

```bash
pytest -v test_ws_security.py
```

### Node.js Integration Tests (`ws` + Vitest / Jest)

For Node.js, spin up the real HTTP + `WebSocketServer` bound to ephemeral port `0` (`server.listen(0)`), read the assigned port, and test genuine network handshakes, close codes, and rate limits.

```javascript
// ws.integration.test.js (works with Vitest; swap imports for Jest)
import { afterEach, beforeEach, describe, expect, it } from "vitest";
import http from "node:http";
import WebSocket, { WebSocketServer } from "ws";
import { TokenBucket } from "./tokenBucket.js";

function createTestServer() {
  const allowedOrigins = new Set(["https://app.example.com"]);
  const server = http.createServer();
  const wss = new WebSocketServer({ noServer: true, maxPayload: 1024 });

  server.on("upgrade", (req, socket, head) => {
    if (!allowedOrigins.has(req.headers.origin)) {
      socket.write("HTTP/1.1 403 Forbidden\r\nConnection: close\r\n\r\n");
      socket.destroy();
      return;
    }
    wss.handleUpgrade(req, socket, head, (ws) => wss.emit("connection", ws));
  });

  wss.on("connection", (ws) => {
    const bucket = new TokenBucket(3, 1);
    ws.on("message", (data) => {
      if (!bucket.allow(1)) {
        ws.close(4429, "Rate limit exceeded");
        return;
      }
      ws.send(data.toString());
    });
  });

  return new Promise((resolve) => {
    server.listen(0, "127.0.0.1", () => {
      const { port } = server.address();
      resolve({ server, wss, url: `ws://127.0.0.1:${port}/ws` });
    });
  });
}

describe("WebSocket server security", () => {
  let ctx;

  beforeEach(async () => {
    ctx = await createTestServer();
  });

  afterEach(async () => {
    for (const client of ctx.wss.clients) client.terminate();
    await new Promise((resolve) => ctx.server.close(resolve));
  });

  it("rejects unauthorized Origin with 403", async () => {
    const statusCode = await new Promise((resolve) => {
      const ws = new WebSocket(ctx.url, { origin: "https://evil.example" });
      ws.on("unexpected-response", (_req, res) => resolve(res.statusCode));
    });
    expect(statusCode).toBe(403);
  });

  it("echoes messages within burst and closes with 4429 on flood", async () => {
    const closeCode = await new Promise((resolve) => {
      const ws = new WebSocket(ctx.url, { origin: "https://app.example.com" });
      ws.on("open", () => {
        for (let i = 0; i < 6; i++) ws.send(`msg-${i}`);
      });
      ws.on("close", (code) => resolve(code));
    });
    expect(closeCode).toBe(4429);
  });

  it("closes with 1009 when payload exceeds maxPayload", async () => {
    const closeCode = await new Promise((resolve) => {
      const ws = new WebSocket(ctx.url, { origin: "https://app.example.com" });
      ws.on("open", () => ws.send("x".repeat(2048)));
      ws.on("close", (code) => resolve(code));
    });
    expect(closeCode).toBe(1009);
  });
});
```

### Load Testing with k6 (`k6/ws`)

HTTP request-rate benchmarks miss the bottlenecks that break WebSocket systems: file descriptors, RAM per idle socket, broadcast fan-out latency, and ping/pong heartbeat stability under load. `k6` ships native `k6/ws` support.

```javascript
// loadtest_ws.js
import http from "k6/http";
import ws from "k6/ws";
import { check, sleep } from "k6";
import { Counter, Trend } from "k6/metrics";

const echoRttMs = new Trend("ws_echo_rtt_ms", true);
const wsErrors = new Counter("ws_errors_total");
const activeConns = new Counter("ws_sessions_started");

export const options = {
  stages: [
    { duration: "30s", target: 200 },  // ramp up
    { duration: "2m",  target: 500 },  // steady state: 500 concurrent sockets
    { duration: "30s", target: 0 },    // graceful ramp down
  ],
  thresholds: {
    ws_echo_rtt_ms: ["p(95)<150", "p(99)<300"],
    ws_errors_total: ["count<10"],
    checks: ["rate>0.99"],
  },
};

const API_BASE = __ENV.API_BASE || "https://staging.example.com";
const WS_URL = __ENV.WS_URL || "wss://staging.example.com/ws";
const TEST_JWT = __ENV.TEST_JWT;

export default function () {
  // 1. Exchange Bearer token for single-use WS ticket
  const ticketRes = http.post(`${API_BASE}/api/ws-ticket`, null, {
    headers: { Authorization: `Bearer ${TEST_JWT}` },
  });
  check(ticketRes, { "ticket status 200": (r) => r.status === 200 });
  if (ticketRes.status !== 200) {
    wsErrors.add(1);
    sleep(1);
    return;
  }

  const ticket = ticketRes.json("ticket");
  const pending = new Map();

  // 2. Connect WebSocket with Origin header
  const res = ws.connect(
    `${WS_URL}?ticket=${ticket}`,
    { headers: { Origin: "https://app.example.com" } },
    function (socket) {
      activeConns.add(1);

      socket.on("open", () => {
        // Application-level heartbeat + RTT probe every 5s
        socket.setInterval(() => {
          const id = `${__VU}-${Date.now()}`;
          pending.set(id, Date.now());
          socket.send(JSON.stringify({ type: "ping", id }));
        }, 5000);

        // Close cleanly after 60s to simulate user session churn
        socket.setTimeout(() => socket.close(1000, "done"), 60000);
      });

      socket.on("message", (raw) => {
        const msg = JSON.parse(raw);
        if (msg.type === "pong" && pending.has(msg.id)) {
          echoRttMs.add(Date.now() - pending.get(msg.id));
          pending.delete(msg.id);
        }
      });

      socket.on("error", () => wsErrors.add(1));
    }
  );

  check(res, { "ws upgraded (101)": (r) => r && r.status === 101 });
}
```

Run it with:

```bash
k6 run -e TEST_JWT="<staging-jwt>" loadtest_ws.js
```

> **OS limits before high-scale runs:** Raise file descriptors (`ulimit -n 65536`) on both load generator and server, and expand Linux ephemeral ports (`sysctl -w net.ipv4.ip_local_port_range="1024 65535"`). Remember a single source IP can only hold ~64k concurrent outbound sockets to one `dst_ip:dst_port` tuple; use multiple load-generator IPs or pods beyond ~50k connections.

---

## 6. Observability & Metrics

### Core Prometheus Metrics & Cardinality Rules

Never attach high-cardinality identifiers (`user_id`, `connection_id`, `room_id`, raw IP, or JWT claims) as Prometheus labels—each unique label combination creates a separate time series and quickly OOMs Prometheus. Keep label sets small and bounded (message `type`, close `code`, failure `reason`).

| Metric Name | Type | Labels | Purpose |
| --- | --- | --- | --- |
| `ws_active_connections` | Gauge | — | Current open sockets per pod (capacity & drain tracking) |
| `ws_messages_received_total` | Counter | `type` | Inbound message throughput by event type |
| `ws_messages_sent_total` | Counter | `type` | Outbound fan-out throughput |
| `ws_disconnects_total` | Counter | `code` | Close reason distribution (`1000`, `1001`, `1006`, `4401`, `4429`) |
| `ws_broadcast_duration_seconds` | Histogram | — | Latency of fanning a message out to subscribers |
| `ws_auth_failures_total` | Counter | `reason` | Brute-force, replay, or Origin misconfiguration spikes |
| `ws_rate_limited_total` | Counter | `bucket` | Token Bucket rejections (`msg` or `bytes`) |

#### Python (`prometheus_client`) Setup

```python
# metrics.py
import time
from prometheus_client import Counter, Gauge, Histogram, make_asgi_app

WS_ACTIVE_CONNECTIONS = Gauge(
    "ws_active_connections",
    "Number of currently open WebSocket connections",
)
WS_MESSAGES_RECEIVED = Counter(
    "ws_messages_received_total",
    "Total inbound WebSocket messages",
    ["type"],
)
WS_MESSAGES_SENT = Counter(
    "ws_messages_sent_total",
    "Total outbound WebSocket messages",
    ["type"],
)
WS_DISCONNECTS = Counter(
    "ws_disconnects_total",
    "Total WebSocket disconnections by RFC 6455 close code",
    ["code"],
)
WS_BROADCAST_DURATION = Histogram(
    "ws_broadcast_duration_seconds",
    "Time spent fanning out a broadcast message to connected clients",
    buckets=(0.001, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5),
)
WS_AUTH_FAILURES = Counter(
    "ws_auth_failures_total",
    "WebSocket authentication or Origin rejections",
    ["reason"],
)

# Mount inside FastAPI: app.mount("/metrics", make_asgi_app())

async def instrumented_broadcast(sockets, payload_type: str, payload: str):
    start = time.perf_counter()
    try:
        for sock in sockets:
            await sock.send_text(payload)
            WS_MESSAGES_SENT.labels(type=payload_type).inc()
    finally:
        WS_BROADCAST_DURATION.observe(time.perf_counter() - start)
```

#### Node.js (`prom-client`) Setup

```javascript
import client from "prom-client";

client.collectDefaultMetrics();

export const wsActiveConnections = new client.Gauge({
  name: "ws_active_connections",
  help: "Number of currently open WebSocket connections",
});

export const wsMessagesReceived = new client.Counter({
  name: "ws_messages_received_total",
  help: "Total inbound WebSocket messages",
  labelNames: ["type"],
});

export const wsMessagesSent = new client.Counter({
  name: "ws_messages_sent_total",
  help: "Total outbound WebSocket messages",
  labelNames: ["type"],
});

export const wsDisconnects = new client.Counter({
  name: "ws_disconnects_total",
  help: "Total WebSocket disconnections by close code",
  labelNames: ["code"],
});

export const wsBroadcastDuration = new client.Histogram({
  name: "ws_broadcast_duration_seconds",
  help: "Duration of room/global broadcast fan-out in seconds",
  buckets: [0.001, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5],
});

// Track lifecycle cleanly inside wss.on("connection")
wsActiveConnections.inc();
ws.on("close", (code) => {
  wsActiveConnections.dec();
  wsDisconnects.labels(String(code)).inc();
});
```

### Structured Logging Without Leaking Secrets

Use **structured JSON logs** correlated by a UUID `connection_id` and `user_id` so you can trace a single socket from upgrade through disconnect in Loki, CloudWatch, or Elasticsearch. **Never** log raw JWTs, session cookies, `Authorization` headers, or unconsumed tickets.

```python
import json
import logging
import re
import uuid

SECRET_QUERY_RE = re.compile(r"(token|ticket|access_token)=[^&\s]+", re.IGNORECASE)


def redact(text: str) -> str:
    return SECRET_QUERY_RE.sub(r"\1=[REDACTED]", text)


def log_ws_event(
    logger: logging.Logger,
    event: str,
    *,
    connection_id: str,
    user_id: str | None = None,
    origin: str | None = None,
    close_code: int | None = None,
    duration_ms: float | None = None,
    extra: dict | None = None,
) -> None:
    record = {
        "event": event,
        "connection_id": connection_id,
        "user_id": user_id,
        "origin": origin,
        "close_code": close_code,
        "duration_ms": round(duration_ms, 2) if duration_ms is not None else None,
    }
    if extra:
        for key, value in extra.items():
            if key.lower() in {"token", "ticket", "authorization", "cookie", "password"}:
                record[key] = "[REDACTED]"
            else:
                record[key] = redact(str(value)) if isinstance(value, str) else value
    logger.info(json.dumps({k: v for k, v in record.items() if v is not None}))

# Example emitted log line:
# {"event": "ws_connected", "connection_id": "c7a1d9e0-...", "user_id": "user-42", "origin": "https://app.example.com"}
```

### High-Value PromQL Alerts

```promql
# 1. Abnormal disconnect spike (1006 = abrupt TCP drop, proxy kill, or pod OOM)
sum(rate(ws_disconnects_total{code="1006"}[5m])) > 5

# 2. Broadcast fan-out P99 latency breach (> 250ms)
histogram_quantile(0.99, sum(rate(ws_broadcast_duration_seconds_bucket[5m])) by (le)) > 0.25

# 3. Sudden authentication failure storm (possible replay attack or bad deploy)
sum(rate(ws_auth_failures_total[5m])) by (reason) > 10

# 4. Active connection saturation per pod (> 85% of tested limit of 10,000)
max(ws_active_connections) > 8500
```

---

## Summary & Next Steps

Production WebSocket engineering requires defense at every boundary:

1. **Handshake:** Short-lived single-use tickets (`GETDEL`) or `HttpOnly` cookies paired with **exact** `Origin` allowlists and mandatory `wss://`.
2. **Runtime:** Per-message ACL checks, mid-connection JWT expiry/revocation (`4401`), tight `maxPayload`, Token Bucket rate limiting, and per-IP/user connection caps.
3. **Edge & Orchestration:** Nginx `Upgrade`/`Connection` map + `proxy_buffering off` + `proxy_read_timeout 3600s`, 25–30s Ping/Pong heartbeats ahead of ALB's 60s idle timeout, and Kubernetes `preStop` + jittered `SIGTERM` draining (`1001`).
4. **Verification & Operations:** Automated `pytest`/`Vitest` suites covering security close codes, `k6/ws` load tests, low-cardinality Prometheus metrics, and redacted structured JSON logs.

Continue with:
- [QnA.md](./QnA.md) — 15 interview-style deep dives with code and config answers.
- [CHEATSHEET.md](./CHEATSHEET.md) — rapid comparison tables, Nginx snippet, k6 and Prometheus quick reference.
