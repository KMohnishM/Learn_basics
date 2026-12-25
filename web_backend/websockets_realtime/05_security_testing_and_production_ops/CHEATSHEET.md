# Security, Testing & Production Ops — Cheatsheet

## 1. WebSocket Authentication Patterns Comparison

| Pattern | Mechanism | Token in Logs? | CSWSH Risk | Extra RTT | Unauth `101` Open? | Recommendation |
| --- | --- | --- | --- | --- | --- | --- |
| Query String JWT | `wss://.../ws?token=<jwt>` | Yes (high risk) | No | None | No | Avoid in production |
| Single-Use Ticket | `POST /api/ws-ticket` -> Redis `EX 30` -> `GETDEL` | Opaque 30s only | No (+ Origin) | 1 HTTPS POST | No | Best default for JWT/SPA |
| `HttpOnly` Cookie | Browser sends `Cookie` automatically on Upgrade | No | **Yes** w/o Origin | None | No | Great for same-site sessions |
| First-Message Auth | Accept, 5s timer, first frame `{"type":"auth"}` | No | No | 1 WS frame | Yes (for 5s) | Good for multi-client SDKs |

## 2. CSWSH & DoS Hardening Checklist

| Control | Defense / Target Setting | Failure Mode Prevented |
| --- | --- | --- |
| Transport TLS | Mandatory `wss://` on port 443 | Mixed-content block, corporate proxy drop, MITM |
| `Origin` Allowlist | Exact `scheme://host[:port]` set match; reject `null` | Cross-Site WebSocket Hijacking (CSWSH) |
| Cookie Attributes | `HttpOnly; Secure; SameSite=Lax` (never sole CSWSH fix) | XSS cookie theft, ambient leakage |
| Auth Replay Guard | Redis atomic `GETDEL` (or Lua on Redis < 6.2) | Ticket replay race condition |
| Mid-Conn Expiry | Check `token_exp`, refresh frame, Redis `auth:revoked` (`4401`) | Zombie sessions after logout/ban |
| Per-Message ACL | Verify room/tenant membership per frame (cached) | IDOR over open WebSockets |
| Max Payload | `maxPayload: 64 * 1024` (Node default is 100 MiB!), `--ws-max-size 65536` | Memory exhaustion OOM (`1009`) |
| Compression | Disable `perMessageDeflate` unless tuned | Zip-bomb CPU/RAM amplification |
| Rate Limit | Per-conn Token Bucket (msg + byte) + close `4429` | Message floods and fan-out abuse |
| Connection Caps | Nginx `limit_conn` per IP + Redis cap per `user_id` | Socket/FD exhaustion |
| Heartbeats | Server Ping every 25–30s; drop after 2 missed Pongs | 60s ALB/Nginx drop, half-open peers |
| Secret Redaction | Log `$uri` (not `$request_uri`); redact `token`/`ticket` | Credential leaks in logs/APM |

## 3. Custom Close Codes (RFC 6455)

| Code | Meaning | Usage |
| --- | --- | --- |
| `1000` / `1001` | Normal / Going Away | Clean close / K8s `SIGTERM` drain |
| `1006` | Abnormal Closure | Abrupt drop, LB kill, pod OOM (alert!) |
| `1008` / `1009` | Policy Violation / Too Big | Bad `Origin` / exceeded `maxPayload` |
| `4401` / `4403` | Unauthorized / Forbidden | Expired/invalid ticket or revoked ACL |
| `4408` / `4429` | Auth Timeout / Rate Limited | Missed first-message deadline / bucket flood |

## 4. Production Nginx WebSocket + SSE Proxy Snippet

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}
limit_conn_zone $binary_remote_addr zone=ws_per_ip:20m;
log_format ws_safe '$remote_addr "$request_method $uri $server_protocol" $status';

location /ws {
    limit_conn ws_per_ip 50;
    access_log /var/log/nginx/ws.log ws_safe;
    proxy_pass http://ws_backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade           $http_upgrade;
    proxy_set_header Connection        $connection_upgrade;
    proxy_set_header Host              $host;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout  3600s;
    proxy_send_timeout  3600s;
    proxy_buffering off;
}

location /events { # SSE
    proxy_pass http://ws_backend;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 3600s;
    add_header X-Accel-Buffering no always;
}
```

## 5. Kubernetes Draining Key Annotations & Spec

```yaml
# Ingress annotations (ingress-nginx)
nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
nginx.ingress.kubernetes.io/proxy-buffering: "off"
# Pod spec: preStop lets kube-proxy/Ingress propagate before jittered 1001 drain
terminationGracePeriodSeconds: 120
lifecycle: { preStop: { exec: { command: ["sh", "-c", "sleep 10"] } } }
```

## 6. k6 Load Test & Prometheus Quick Reference

```javascript
// k6/ws minimal smoke/load pattern
import ws from "k6/ws";
import { Trend } from "k6/metrics";
const rtt = new Trend("ws_echo_rtt_ms", true);
export const options = {
  stages: [{ duration: "30s", target: 200 }, { duration: "1m", target: 500 }],
  thresholds: { ws_echo_rtt_ms: ["p(95)<150"] },
};
export default () => {
  ws.connect("wss://staging.example.com/ws?ticket=" + __ENV.TICKET, (s) => {
    s.on("open", () => s.setInterval(() => s.send(JSON.stringify({ t: Date.now() })), 5000));
    s.on("message", (m) => rtt.add(Date.now() - JSON.parse(m).t));
  });
};
```

| Prometheus Metric | Type | Labels | Alert Signal |
| --- | --- | --- | --- |
| `ws_active_connections` | Gauge | — | `max(...) > 0.85 * tested_limit` |
| `ws_messages_received_total` | Counter | `type` | Sudden drop or flood spike |
| `ws_messages_sent_total` | Counter | `type` | Broadcast fan-out amplification |
| `ws_disconnects_total` | Counter | `code` | `rate({code="1006"}[5m]) > 5` |
| `ws_broadcast_duration_seconds` | Histogram | — | `p99 > 0.25s` |
| `ws_auth_failures_total` | Counter | `reason` | Attack or bad Origin deploy |

Note: Never attach `user_id`, `connection_id`, `room_id`, or IP to Prometheus labels; keep them in structured JSON logs with redacted tokens.
