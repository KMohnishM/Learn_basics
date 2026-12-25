# Real-Time Protocols and WebSocket Internals - Cheatsheet

## Real-Time Protocols Comparison

| Protocol | Direction | Transport | Overhead / Msg | Binary | Auto-Reconnect | HoL Blocking | Datagrams | Best Use Case |
|---|---|---|---|---|---|---|---|---|
| Short Polling | C -> S (timer) | HTTP/1.1, H2, H3 | Full HTTP headers | Yes | Manual timer | Per req (H1) | No | Low-freq checks (30s+), serverless |
| Long Polling | C -> S (held) | HTTP/1.1, H2, H3 | Full HTTP headers | Yes | Manual loop | Per req (H1) | No | Restrictive proxy fallback |
| SSE (`EventSource`) | S -> C only | HTTP/1.1 or H2 | ~6-20 B (`data:`) | No (UTF-8) | Yes (`Last-Event-ID`) | Shared (H2) | No | LLM streams, feeds, notifications |
| WebSocket (RFC 6455) | Full-duplex | Upgraded TCP (or H2) | 2 B (S->C), 6 B (C->S) | Yes | No (app code) | Yes (1 TCP) | No | Chat, collab, trading, interactive UI |
| WebTransport | Full-duplex | HTTP/3 QUIC (UDP) | Minimal QUIC frame | Yes | No (app code) | No (multi-stream) | Yes | Gaming, live media, telemetry |

> HTTP/1.1 browser limit: 6 connections/origin (SSE and Long Polling consume slots; HTTP/2 removes the cap).

---

## Opening Handshake and `Sec-WebSocket-Accept`

```http
GET /ws/chat HTTP/1.1                     HTTP/1.1 101 Switching Protocols
Host: api.example.com                     Upgrade: websocket
Upgrade: websocket                        Connection: Upgrade
Connection: Upgrade                       Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==  Sec-WebSocket-Protocol: chat.v1
Sec-WebSocket-Version: 13
Origin: https://app.example.com
Sec-WebSocket-Protocol: chat.v1, v0
```

```text
GUID   = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"
Accept = Base64( SHA1_raw_bytes( trim(Sec-WebSocket-Key) + GUID ) )
```

```python
import base64, hashlib
def ws_accept(key: str) -> str:
    return base64.b64encode(hashlib.sha1((key.strip() + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11").encode()).digest()).decode()
```

```javascript
// Node.js
crypto.createHash("sha1").update(key.trim() + "258EAFA5-E914-47DA-95CA-C5AB0DC85B11").digest("base64");
```

Security checks: validate `Sec-WebSocket-Version == 13` (else `426 Upgrade Required`) and `Origin` allowlist (prevents CSWSH).

---

## RFC 6455 Frame Header Layout

```text
Byte 0: [ FIN (1) | RSV1 (1) | RSV2 (1) | RSV3 (1) | Opcode (4) ]
Byte 1: [ MASK (1) | Payload len (7) ]
Opt 1 : Extended Payload Len -> 2B uint16 BE if len==126 | 8B uint63 BE (MSB=0) if len==127
Opt 2 : Masking-key          -> 4B if MASK==1 (Client->Server MUST=1; Server->Client MUST=0)
Body  : Payload Data         -> original[i] = masked[i] ^ mask_key[i % 4]
```

| Payload Len (7-bit) | Extended Field | Payload Range | Header Size (Unmasked / Masked) |
|---|---|---|---|
| `0..125` | 0 bytes | 0 .. 125 B | 2 B / 6 B |
| `126` | 2 bytes (`!H`) | 126 .. 65,535 B | 4 B / 8 B |
| `127` | 8 bytes (`!Q`, MSB=0) | 65,536 .. `2^63-1` B | 10 B / 14 B |

---

## RFC 6455 Opcodes

| Opcode | Frame Type | Category | Notes |
|---|---|---|---|
| `0x0` | Continuation | Data | Continues fragmented message (`FIN=0` -> `FIN=1`) |
| `0x1` | Text | Data | Must be valid UTF-8 (else close `1007`) |
| `0x2` | Binary | Data | Raw bytes (Protobuf, MessagePack, media) |
| `0x3-0x7` | Reserved | Data | Non-control reserved |
| `0x8` | Close | Control | Optional 2B code + <=123 B UTF-8 reason |
| `0x9` | Ping | Control | Peer replies `0xA` echoing exact payload |
| `0xA` | Pong | Control | Solicited echo or unsolicited heartbeat |
| `0xB-0xF` | Reserved | Control | Control reserved |

Control frame rules: `FIN` MUST be `1` (no fragmentation), payload MUST be `<= 125` bytes, MAY interleave inside fragmented data messages.

---

## Standard Close Status Codes

| Code | Name | Wire? | Meaning |
|---|---|---|---|
| `1000` | Normal Closure | Yes | Clean completion |
| `1001` | Going Away | Yes | Server shutdown / tab navigating away |
| `1002` | Protocol Error | Yes | Bad framing, unmasked client frame, bad RSV |
| `1003` | Unsupported Data | Yes | Rejected frame type (e.g., binary when text-only) |
| `1005` | No Status Rcvd | **No** | Pseudo: Close frame had empty payload |
| `1006` | Abnormal Closure | **No** | Pseudo: TCP dropped without Close frame |
| `1007` | Invalid Payload | Yes | Invalid UTF-8 in text frame |
| `1008` | Policy Violation | Yes | Auth failure, rate limit, bad Origin |
| `1009` | Message Too Big | Yes | Exceeds max message size limit |
| `1010` | Mandatory Ext. | Yes | Server missing required extension |
| `1011` | Internal Error | Yes | Unexpected server failure |
| `1012` | Service Restart | Yes | Server restarting (reconnect w/ jitter) |
| `1013` | Try Again Later | Yes | Overload / slow-consumer backpressure |
| `1015` | TLS Handshake | **No** | Pseudo: TLS verification failed |
| `4000-4999` | App-Specific | Yes | Custom application close codes |

---

## Backpressure, Compression, and Proxy Quick Ref

```nginx
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection $connection_upgrade;
proxy_read_timeout 75s; # > server ping interval (e.g. 20-30s)
```

- **Browser backpressure**: throttle sends when `ws.bufferedAmount > 1_048_576`.
- **`permessage-deflate` (RFC 7692)**: sets `RSV1=1`; default 15-bit window costs ~256 KB+ per direction per socket. Use `serverNoContextTakeover` / `clientNoContextTakeover` and `threshold: 1024` at scale.
- **Heartbeat rule of thumb**: Ping every `20-30s`, reap after `10s` timeout (TCP keepalive defaults to ~2 hours on Linux).
- **Inspect handshake**: `curl -i -N --http1.1 -H "Connection: Upgrade" -H "Upgrade: websocket" -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" -H "Sec-WebSocket-Version: 13" http://127.0.0.1:8765/ws`
