# Real-Time Protocols and WebSocket Internals

## Table of Contents

1. [Evolution of Real-Time Web Communication](#1-evolution-of-real-time-web-communication)
   - [Short Polling](#short-polling)
   - [Long Polling (Comet)](#long-polling-comet)
   - [Server-Sent Events (SSE)](#server-sent-events-sse)
   - [WebSockets (RFC 6455)](#websockets-rfc-6455)
   - [WebTransport (HTTP/3 and QUIC)](#webtransport-http3-and-quic)
   - [Comprehensive Protocol Comparison Matrix](#comprehensive-protocol-comparison-matrix)
   - [Cross-Language Minimal Protocol Illustrations](#cross-language-minimal-protocol-illustrations)
2. [The WebSocket Upgrade Handshake (RFC 6455)](#2-the-websocket-upgrade-handshake-rfc-6455)
   - [Complete HTTP/1.1 Upgrade Request and Response](#complete-http11-upgrade-request-and-response)
   - [Computing `Sec-WebSocket-Accept`](#computing-sec-websocket-accept)
   - [Key Handshake Headers and Security Semantics](#key-handshake-headers-and-security-semantics)
   - [Cross-Language `Sec-WebSocket-Accept` Implementations](#cross-language-sec-websocket-accept-implementations)
   - [Reverse Proxy Requirements (Nginx)](#reverse-proxy-requirements-nginx)
3. [RFC 6455 Binary Wire Framing](#3-rfc-6455-binary-wire-framing)
   - [Bit-by-Bit Frame Layout](#bit-by-bit-frame-layout)
   - [Opcodes and Control Frame Rules](#opcodes-and-control-frame-rules)
   - [Payload Length Encoding (7-bit, 16-bit, 64-bit)](#payload-length-encoding-7-bit-16-bit-64-bit)
   - [Client-to-Server Masking and Proxy Cache Poisoning](#client-to-server-masking-and-proxy-cache-poisoning)
   - [Message Fragmentation (`FIN=0`, `Opcode=0x0`)](#message-fragmentation-fin0-opcode0x0)
   - [Worked Byte-Level Frame Decoding Examples](#worked-byte-level-frame-decoding-examples)
4. [Control Frames, Heartbeats, and Connection Lifecycle](#4-control-frames-heartbeats-and-connection-lifecycle)
   - [Ping (`0x9`) and Pong (`0xA`) Keepalives](#ping-0x9-and-pong-0xa-keepalives)
   - [Detecting Half-Open TCP Connections](#detecting-half-open-tcp-connections)
   - [The Close Handshake (`0x8`)](#the-close-handshake-0x8)
   - [Standard WebSocket Close Status Codes](#standard-websocket-close-status-codes)
5. [Backpressure, Buffering, and Extensions](#5-backpressure-buffering-and-extensions)
   - [Client-Side Backpressure with `bufferedAmount`](#client-side-backpressure-with-bufferedamount)
   - [Server-Side Slow-Consumer Memory Exhaustion](#server-side-slow-consumer-memory-exhaustion)
   - [`permessage-deflate` (RFC 7692) Compression Trade-Offs](#permessage-deflate-rfc-7692-compression-trade-offs)
6. [Hands-On Lab: Raw TCP RFC 6455 Server and `websockets` Client](#6-hands-on-lab-raw-tcp-rfc-6455-server-and-websockets-client)
   - [Part A: Raw TCP Socket RFC 6455 Server (Python Stdlib)](#part-a-raw-tcp-socket-rfc-6455-server-python-stdlib)
   - [Part B: Runnable `websockets` Echo and Heartbeat Client](#part-b-runnable-websockets-echo-and-heartbeat-client)
   - [Part C: Browser Console and `curl` Verification](#part-c-browser-console-and-curl-verification)

---

## 1. Evolution of Real-Time Web Communication

Standard HTTP was designed as a stateless request-response protocol: the client initiates every exchange, the server produces one response, and the server cannot spontaneously send new data to an idle client. Real-time web systems -- collaborative editors, live order books, chat platforms, multiplayer games, telemetry dashboards -- invert that constraint and require server-initiated delivery with low latency and predictable overhead.

Over the past two decades, web protocols evolved through five distinct models to close this gap.

### Short Polling

In short polling, the client sends an ordinary HTTP request on a fixed timer (for example, every 1 or 5 seconds) asking whether new data exists.

```text
Client                                Server
  | --- GET /events?since=42 -------> |
  | <-- 200 OK [] (no new data) ----- |  (wasted request)
  |           ... wait T ...          |
  | --- GET /events?since=42 -------> |
  | <-- 200 OK [] (no new data) ----- |  (wasted request)
  |           ... wait T ...          |
  | --- GET /events?since=42 -------> |
  | <-- 200 OK [event 43] ----------- |  (latency = 0..T, avg T/2)
```

Characteristics and failure modes:
- **Wasted requests**: In low-activity systems (such as a notification badge updating once an hour), polling every 2 seconds generates 1,800 HTTP requests per tab per hour, of which 99.9% carry empty payloads.
- **Latency floor**: If the poll interval is `T`, the average delivery delay is `T / 2` and the worst-case delay is `T` (plus network RTT). Tightening `T` reduces latency only by multiplying server QPS and database load.
- **Header overhead**: Every poll transmits full HTTP headers (often 400-1,200 bytes for `Cookie`, `Authorization`, `User-Agent`, `Accept-*`) even when the response body is `[]`.
- **When it is still right**: Very low-frequency updates (dashboards refreshing every 30-60 seconds), strictly stateless serverless deployments, or environments with aggressive caching/CDNs in front of read-heavy endpoints.

### Long Polling (Comet)

Long polling keeps the HTTP request open on the server until either (a) new data arrives or (b) a server-side timeout expires (typically 20-30 seconds to stay under load-balancer idle timeouts). As soon as the client receives a response, it immediately issues the next request.

```text
Client                                Server
  | --- GET /events?cursor=42 ------> |  (server suspends response)
  |         ... server waits ...      |  (event 43 arrives at t=14s)
  | <-- 200 OK [event 43] ----------- |
  | --- GET /events?cursor=43 ------> |  (client re-opens immediately)
  |         ... server waits ...      |  (timeout at t=44s)
  | <-- 204 No Content -------------- |
  | --- GET /events?cursor=43 ------> |
```

Characteristics and failure modes:
- **Near-real-time delivery**: Events propagate immediately once available rather than waiting for the next client timer tick.
- **Persistent overhead per message**: Every single event forces a full HTTP response and a new HTTP request with full headers, middleware execution, authentication checks, and routing. Under message bursts, long polling degrades into rapid request-response storms.
- **Gap window and ordering**: Between receiving event 43 and opening the next `GET`, events 44 and 45 may arrive on the server. Without a durable cursor, sequence number, or short-term server buffer, messages are lost or delivered out of order.
- **Connection holding cost**: Traditional thread-per-request servers (blocking I/O) exhaust thread pools rapidly when holding tens of thousands of open requests. Non-blocking event-loop servers (Node.js, asyncio, Netty, Go goroutines) handle long polling far better.

### Server-Sent Events (SSE)

Server-Sent Events (`EventSource` in the HTML specification) standardize unidirectional server-to-client streaming over a single long-lived HTTP response with `Content-Type: text/event-stream`.

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream; charset=utf-8
Cache-Control: no-cache, no-transform
Connection: keep-alive

id: 43
event: price_tick
retry: 3000
data: {"symbol":"ACME","price":142.50}

id: 44
data: {"symbol":"ACME","price":142.75}

: heartbeat comment line (ignored by EventSource.onmessage)
```

Key properties:
- **Unidirectional**: Server pushes UTF-8 text frames (`data:`, `event:`, `id:`, `retry:`, and `:` comment lines separated by `\n\n`). Client-to-server traffic uses normal HTTP `POST`/`PUT` requests.
- **Built-in reconnection and resume**: If the connection drops, the browser's `EventSource` automatically reconnects after `retry` milliseconds and sends `Last-Event-ID: 44` so the server can replay missed events.
- **Standard HTTP infrastructure**: Works naturally with HTTP authentication, cookies, proxies, CDNs, gzip/brotli (though buffering proxies must disable response buffering via `X-Accel-Buffering: no` in Nginx).
- **HTTP/1.1 connection limit**: Browsers cap HTTP/1.1 connections at **6 per origin**. Opening 6 tabs with SSE starves normal `fetch()` calls across those tabs! Running SSE over **HTTP/2** eliminates this limit via stream multiplexing over a single TCP connection.
- **Text-only**: Arbitrary binary data must be Base64-encoded (+33% size overhead).

### WebSockets (RFC 6455)

WebSockets establish a full-duplex, bidirectional, framed message channel over a single TCP connection. The session begins with a standard HTTP/1.1 `Upgrade` handshake and then switches permanently from HTTP parsing to the compact RFC 6455 binary wire protocol.

```text
Client                                Server
  | --- HTTP/1.1 GET (Upgrade: ws) -> |
  | <-- HTTP/1.1 101 Switching ------ |
  | <=== RFC 6455 Binary Frame =====> |  (2-14 byte header, full-duplex)
  | <=== Server push any time ======> |  (no HTTP headers per message)
  | <=== Client send any time ======> |  (concurrent read & write)
  | --- Close Frame (0x8, 1000) ----> |
  | <-- Close Frame (0x8, 1000) ----- |
```

Key properties:
- **True full-duplex**: Client and server can transmit independently and simultaneously over the same TCP socket.
- **Minimal framing overhead**: 2 bytes for unmasked server-to-client frames (payload <= 125 bytes) and 6 bytes for masked client-to-server frames (2 header bytes + 4-byte masking key).
- **Text and binary**: Native support for both UTF-8 text (`0x1`) and raw binary (`0x2`) payloads.
- **Trade-offs**: Stateful connections complicate horizontal scaling (sticky sessions or pub/sub backplanes like Redis/NATS/Kafka), browsers do not auto-reconnect, there is no built-in `Last-Event-ID` resume, and corporate proxies sometimes inspect or drop idle upgrades unless served over `wss://` (TLS port 443).
- **Note on RFC 8441**: WebSockets can also run over HTTP/2 via extended `CONNECT` (`:protocol: websocket`), letting multiple WebSocket logical streams share one TCP/TLS connection where supported by browser and server.

### WebTransport (HTTP/3 and QUIC)

WebTransport is a modern web API and IETF protocol layered on **HTTP/3 over QUIC (UDP + TLS 1.3)**. It solves fundamental structural limitations of TCP-based WebSockets.

Key improvements over WebSockets:
- **Eliminates head-of-line (HoL) blocking**: WebSockets run over a single TCP byte stream. If packet #10 is dropped, the OS kernel stalls delivery of packets #11, #12, and #13 until packet #10 is retransmitted -- even if those later packets belong to unrelated messages or channels. WebTransport exposes multiple independent **unidirectional and bidirectional QUIC streams**, so packet loss on stream A does not stall stream B.
- **Unreliable datagrams**: WebTransport supports unordered, unreliable datagrams (similar to UDP, encrypted by TLS 1.3). Real-time games (player positions), live cursor updates, and telemetry can drop stale packets instead of delaying fresh state behind retransmissions.
- **Connection migration**: QUIC identifies connections by a Connection ID rather than the 4-tuple `(src_ip, src_port, dst_ip, dst_port)`, allowing sessions to survive Wi-Fi-to-cellular handoffs without dropping.
- **Operational constraints**: Requires HTTPS and HTTP/3 (UDP port 443). Some corporate firewalls still block or throttle UDP, requiring fallback to WebSockets or SSE. Browser and server library ecosystems are maturing compared to RFC 6455.

### Comprehensive Protocol Comparison Matrix

| Dimension | Short Polling | Long Polling | SSE (`EventSource`) | WebSockets (RFC 6455) | WebTransport (HTTP/3) |
|---|---|---|---|---|---|
| Direction | Client -> Server (request/response) | Client -> Server (held request) | Unidirectional (Server -> Client) | Full-duplex bidirectional | Full-duplex bidirectional |
| Transport | HTTP/1.1, H2, H3 (TCP/UDP) | HTTP/1.1, H2, H3 (TCP/UDP) | HTTP/1.1 or H2 (TCP) | Upgraded HTTP/1.1 TCP (or H2 RFC 8441) | QUIC over UDP + TLS 1.3 |
| Per-message overhead | Full HTTP headers every poll | Full HTTP headers every event | ~6-20 bytes (`data: ...\n\n`) | 2 bytes (S->C) or 6 bytes (C->S) | Minimal QUIC frame bytes |
| Typical latency | `T/2` avg, `T` max | Low (1/2 RTT when waiting) | Low (1/2 RTT server push) | Very low (1/2 RTT, no req) | Lowest (1/2 RTT, 0-RTT resume) |
| Payload formats | Text or binary | Text or binary | UTF-8 text only | UTF-8 text and binary | Streams (bytes) + datagrams |
| Built-in auto-reconnect | Manual timer | Manual loop | Yes (`retry:` + `Last-Event-ID`) | No (implement in app) | No (implement in app) |
| TCP HoL blocking | Per request (H1); shared (H2) | Per request (H1); shared (H2) | Shared on H2 stream | Yes (single TCP stream) | No (independent QUIC streams) |
| Unreliable datagrams | No | No | No | No | Yes |
| Browser H1 conn limit | Shares 6/origin | Consumes 1 of 6/origin | Consumes 1 of 6/origin (fixed by H2) | Not subject to H1 pool limit | Not applicable (QUIC) |
| Proxy / firewall support | Universal | Universal | Very good (disable buffering) | Good over `wss://:443` | Moderate (UDP sometimes blocked) |
| Ideal use cases | Infrequent checks, static CDNs | Legacy proxy fallback | LLM token streaming, live feeds, notifications | Chat, collaborative editing, trading, multiplayer | Low-latency gaming, live media, telemetry |

### Cross-Language Minimal Protocol Illustrations

Comparing SSE on the server side across Node.js, Python, and Java clarifies why SSE is often the simplest choice when only server-to-client delivery is needed:

**Node.js (Express / built-in `http`) SSE endpoint:**
```javascript
import http from "node:http";

http.createServer((req, res) => {
  if (req.url === "/events") {
    res.writeHead(200, {
      "Content-Type": "text/event-stream; charset=utf-8",
      "Cache-Control": "no-cache, no-transform",
      "Connection": "keep-alive",
      "X-Accel-Buffering": "no",
    });
    res.write("retry: 3000\n\n");

    let id = Number(req.headers["last-event-id"] || 0);
    const timer = setInterval(() => {
      id += 1;
      res.write(`id: ${id}\nevent: tick\ndata: {"ts":${Date.now()}}\n\n`);
    }, 1000);

    req.on("close", () => clearInterval(timer));
    return;
  }
  res.writeHead(404).end();
}).listen(3000);
```

**Python (FastAPI) SSE endpoint:**
```python
import asyncio
import json
import time
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse

app = FastAPI()

@app.get("/events")
async def events(request: Request):
    last_id = int(request.headers.get("last-event-id", "0"))

    async def event_generator():
        yield "retry: 3000\n\n"
        event_id = last_id
        while not await request.is_disconnected():
            event_id += 1
            payload = json.dumps({"ts": time.time()})
            yield f"id: {event_id}\nevent: tick\ndata: {payload}\n\n"
            await asyncio.sleep(1.0)

    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache", "X-Accel-Buffering": "no"},
    )
```

**Java (Spring Boot) SSE endpoint:**
```java
import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

import java.io.IOException;
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;

@RestController
public class EventStreamController {
    private final ScheduledExecutorService scheduler = Executors.newSingleThreadScheduledExecutor();

    @GetMapping(path = "/events", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter stream() {
        SseEmitter emitter = new SseEmitter(60_000L);
        var task = scheduler.scheduleAtFixedRate(() -> {
            try {
                emitter.send(SseEmitter.event()
                        .name("tick")
                        .data("{\"ts\":" + System.currentTimeMillis() + "}"));
            } catch (IOException ex) {
                emitter.completeWithError(ex);
            }
        }, 0, 1, TimeUnit.SECONDS);

        emitter.onCompletion(() -> task.cancel(true));
        emitter.onTimeout(() -> {
            task.cancel(true);
            emitter.complete();
        });
        return emitter;
    }
}
```

---

## 2. The WebSocket Upgrade Handshake (RFC 6455)

Every RFC 6455 WebSocket connection begins life as a valid **HTTP/1.1 `GET` request** carrying protocol upgrade headers. Reusing HTTP allows WebSockets to share ports 80 (`ws://`) and 443 (`wss://`), traverse existing firewalls, and leverage standard HTTP authentication cookies, query strings, TLS termination, and virtual hosting.

### Complete HTTP/1.1 Upgrade Request and Response

Client opening handshake (RFC 6455 Section 4.1):

```http
GET /ws/chat?room=architecture HTTP/1.1
Host: api.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Origin: https://app.example.com
Sec-WebSocket-Protocol: chat.v2, chat.v1
Sec-WebSocket-Extensions: permessage-deflate; client_max_window_bits
Cookie: session=opaque-session-token
```

Server handshake response (RFC 6455 Section 4.2):

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
Sec-WebSocket-Protocol: chat.v2
Sec-WebSocket-Extensions: permessage-deflate
```

Once the server writes the terminating `\r\n\r\n` of the `101 Switching Protocols` response and the client validates `Sec-WebSocket-Accept`, HTTP/1.1 framing ends permanently on that TCP socket. Both sides immediately begin reading and writing RFC 6455 binary frames over the same full-duplex byte stream.

### Computing `Sec-WebSocket-Accept`

The server proves it genuinely understands the WebSocket protocol by deriving `Sec-WebSocket-Accept` from the client's `Sec-WebSocket-Key` using a globally defined GUID from RFC 6455 Section 1.3:

```text
GUID = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"

Sec-WebSocket-Accept = Base64( SHA1_raw_bytes( trim(Sec-WebSocket-Key) + GUID ) )
```

Step-by-step verification using the official RFC 6455 test vector:
1. Client sends `Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==` (16 cryptographically random bytes, Base64-encoded).
2. Concatenate the literal GUID:
   `dGhlIHNhbXBsZSBub25jZQ==258EAFA5-E914-47DA-95CA-C5AB0DC85B11`
3. Compute the **raw 20-byte SHA-1 digest** (encoded as UTF-8/ASCII bytes; **do not** hex-encode before Base64!):
   `b3 7a 4f 2c c0 62 4f 16 90 f6 46 06 cf 38 59 45 b2 be c4 ea`
4. Base64-encode those 20 raw bytes:
   `s3pPLMBiTxaQ9kYGzzhZRbK+xOo=`

Common implementation bug: running `hashlib.sha1(...).hexdigest()` and then Base64-encoding the 40-character ASCII hex string produces a completely wrong 56-character `Sec-WebSocket-Accept`, causing browsers to immediately abort the handshake.

Why SHA-1 here? `Sec-WebSocket-Key` / `Sec-WebSocket-Accept` is **not** a cryptographic authentication or encryption mechanism. It exists purely so that:
- A naive HTTP server that blindly echoes requests or returns `200 OK` cannot accidentally trigger an upgrade.
- An intermediary HTTP cache cannot serve a stale `101` response to a subsequent WebSocket client, because every client picks a fresh random 16-byte nonce.

### Key Handshake Headers and Security Semantics

- **`Upgrade: websocket`** (case-insensitive): Declares the target protocol token.
- **`Connection: Upgrade`** (case-insensitive token list, e.g., `keep-alive, Upgrade` is valid): Marks `Upgrade` as a hop-by-hop header that applies only to the current connection link.
- **`Sec-WebSocket-Version: 13`**: Identifies RFC 6455 version 13. If the server does not support the requested version, it MUST respond with `426 Upgrade Required` and include `Sec-WebSocket-Version: 13` (or a comma-separated list of supported versions).
- **`Origin`**: Automatically set by browsers to the scheme, host, and port of the page initiating `new WebSocket(...)`. Unlike `fetch()` / XHR, browsers do **not** enforce CORS preflight or the Same-Origin Policy on WebSocket upgrades! If a server authenticates using cookies and forgets to validate `Origin` against an allowlist, any malicious site can open a WebSocket using the victim's cookies (**Cross-Site WebSocket Hijacking, CSWSH**).
- **`Sec-WebSocket-Protocol`**: Subprotocol negotiation. The client proposes an ordered list of application subprotocols (e.g., `graphql-transport-ws`, `v12.stomp`, `chat.v2`). The server picks at most one token from that list and echoes it in the `101` response (or omits the header if accepting none). If the server returns a protocol the client did not request, the client fails the handshake.
- **`Sec-WebSocket-Extensions`**: Negotiates wire-level extensions such as `permessage-deflate` along with parameters. Multiple extensions are ordered and comma-separated.
- **Note on `Sec-*` prefix**: Browsers forbid client-side JavaScript from manually setting headers starting with `Sec-`. That guarantees user scripts cannot spoof `Sec-WebSocket-Key` or `Sec-WebSocket-Version`. It also means browsers cannot pass `Authorization: Bearer ...` headers during `new WebSocket(url)` -- applications instead use short-lived single-use query tickets, cookies (`HttpOnly`, `Secure`, `SameSite`), or an initial in-band authentication frame.

### Cross-Language `Sec-WebSocket-Accept` Implementations

**Python:**
```python
import base64
import hashlib

WS_GUID = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"

def compute_accept(sec_ws_key: str) -> str:
    combined = (sec_ws_key.strip() + WS_GUID).encode("ascii")
    digest = hashlib.sha1(combined).digest()
    return base64.b64encode(digest).decode("ascii")

assert compute_accept("dGhlIHNhbXBsZSBub25jZQ==") == "s3pPLMBiTxaQ9kYGzzhZRbK+xOo="
```

**Node.js:**
```javascript
import crypto from "node:crypto";

const WS_GUID = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11";

function computeAccept(secWsKey) {
  return crypto
    .createHash("sha1")
    .update(secWsKey.trim() + WS_GUID, "ascii")
    .digest("base64");
}

console.assert(
  computeAccept("dGhlIHNhbXBsZSBub25jZQ==") === "s3pPLMBiTxaQ9kYGzzhZRbK+xOo="
);
```

**Java:**
```java
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.util.Base64;

public final class WebSocketHandshake {
    private static final String WS_GUID = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11";

    public static String computeAccept(String secWsKey) throws Exception {
        MessageDigest sha1 = MessageDigest.getInstance("SHA-1");
        byte[] hash = sha1.digest((secWsKey.trim() + WS_GUID).getBytes(StandardCharsets.US_ASCII));
        return Base64.getEncoder().encodeToString(hash);
    }
}
```

### Reverse Proxy Requirements (Nginx)

Because `Connection` and `Upgrade` are hop-by-hop headers, reverse proxies strip them by default unless configured to forward them explicitly:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 443 ssl http2;
    server_name api.example.com;

    location /ws/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_read_timeout 75s;   # exceed server heartbeat interval
        proxy_send_timeout 75s;
    }
}
```

Notice `proxy_http_version 1.1;` is mandatory when proxying to an upstream HTTP/1.1 WebSocket server because Nginx defaults to HTTP/1.0, which lacks `Upgrade`.

---

## 3. RFC 6455 Binary Wire Framing

After the `101 Switching Protocols` response, every piece of data -- application messages, heartbeats, and close notifications -- travels inside an RFC 6455 **frame**. A logical **message** may consist of one frame (`FIN=1`) or multiple fragmented frames (`FIN=0`, ..., `FIN=1`).

### Bit-by-Bit Frame Layout

```text
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |             (16/64)           |
|N|V|V|V|       |S|             |   (if payload len==126/127)   |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-------+-+-------------+ - - - - - - - - - - - - - - - +
|     Extended payload length continued, if payload len == 127  |
+ - - - - - - - - - - - - - - - +-------------------------------+
|                               |Masking-key, if MASK set to 1  |
+-------------------------------+-------------------------------+
| Masking-key (continued)       |          Payload Data         |
+-------------------------------- - - - - - - - - - - - - - - - +
:                     Payload Data continued ...                :
+ - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - +
|                     Payload Data continued ...                |
+---------------------------------------------------------------+
```

Field-by-field breakdown (all multi-byte integers are **big-endian / network byte order**):

- **`FIN` (1 bit, Byte 0 bit mask `0x80`)**: Set to `1` if this is the final fragment of a message. For single-frame messages (the common case), `FIN = 1`.
- **`RSV1`, `RSV2`, `RSV3` (1 bit each, masks `0x40`, `0x20`, `0x10`)**: Reserved for negotiated extensions. MUST be `0` unless an extension defines their meaning (for instance, `permessage-deflate` sets `RSV1 = 1` on the first frame of a compressed message). Receiving an unexpected nonzero RSV bit requires closing the connection with `1002 Protocol Error`.
- **`opcode` (4 bits, Byte 0 mask `0x0F`)**: Defines how to interpret Payload Data.
- **`MASK` (1 bit, Byte 1 mask `0x80`)**: Set to `1` if a 4-byte `Masking-key` follows the payload length fields and the payload is XOR-masked.
- **`Payload len` (7 bits, Byte 1 mask `0x7F`)**: Encodes payload length or signals a 16-bit (`126`) or 64-bit (`127`) extended length field.
- **`Masking-key` (0 or 4 bytes)**: Present if and only if `MASK == 1`. Must be drawn from a strong source of entropy for every client frame.
- **`Payload Data`**: Extension data (length 0 unless an extension defines it) followed by application data.

### Opcodes and Control Frame Rules

| Opcode | Name | Type | Description |
|---|---|---|---|
| `0x0` | Continuation | Data | Continues a fragmented message started by `0x1` or `0x2` |
| `0x1` | Text | Data | Payload MUST be valid UTF-8 (invalid UTF-8 triggers `1007`) |
| `0x2` | Binary | Data | Arbitrary opaque byte stream (Protobuf, MessagePack, media) |
| `0x3` - `0x7` | Reserved | Data | Reserved for future non-control frames |
| `0x8` | Close | Control | Initiates or acknowledges connection closure |
| `0x9` | Ping | Control | Liveness probe; peer must reply with Pong (`0xA`) |
| `0xA` | Pong | Control | Response to Ping (or unsolicited unidirectional heartbeat) |
| `0xB` - `0xF` | Reserved | Control | Reserved for future control frames |

RFC 6455 Section 5.5 enforces strict invariants on **control frames** (`opcode & 0x08 != 0`):
1. Payload length **MUST be <= 125 bytes** (never uses extended length `126` or `127`).
2. Control frames **MUST NOT be fragmented** (`FIN` MUST be `1`).
3. Control frames **MAY be injected in the middle** of a fragmented data message! This prevents a huge 50 MB file transfer from starving Ping/Pong heartbeats or Close signals.

### Payload Length Encoding (7-bit, 16-bit, 64-bit)

RFC 6455 uses variable-length encoding so small messages stay tiny while large payloads remain representable:

| Byte 1 lower 7 bits | Extended length bytes | Valid payload range | Header size (unmasked / masked) |
|---|---|---|---|
| `0` .. `125` | 0 bytes | 0 B .. 125 B | 2 B / 6 B |
| `126` | 2 bytes (uint16 BE) | 126 B .. 65,535 B | 4 B / 8 B |
| `127` | 8 bytes (uint64 BE, MSB = 0) | 65,536 B .. `2^63 - 1` B | 10 B / 14 B |

**Minimal-length encoding rule**: A sender MUST choose the shortest representation. Encoding a 50-byte message using `126` + `0x0032` or a 200-byte message using `127` is a protocol violation. For `127`, the most significant bit of the 64-bit integer MUST be `0` (signed non-negative 63-bit integer max `9,223,372,036,854,775,807`).

### Client-to-Server Masking and Proxy Cache Poisoning

RFC 6455 Section 5.3 mandates asymmetric masking:
- **Client -> Server**: `MASK` **MUST be `1`**. A server receiving an unmasked frame MUST immediately close the connection with status `1002 Protocol Error`.
- **Server -> Client**: `MASK` **MUST be `0`**. A client receiving a masked frame MUST immediately close the connection with status `1002 Protocol Error`.

**Unmasking formula** (identical for masking because XOR is its own inverse):

```text
original_octet[i] = masked_octet[i] XOR masking_key[i mod 4]
```

**Why does RFC 6455 mandate client masking?**
Before RFC 6455, researchers (Huang et al., 2010) demonstrated **proxy cache poisoning** against broken transparent HTTP intermediaries deployed by ISPs and enterprises. Some legacy proxies did not recognize `Upgrade: websocket` and continued parsing client bytes as HTTP requests on the TCP stream. A malicious webpage could open a WebSocket to an attacker-controlled server and send crafted bytes matching:

```http
GET /jquery.min.js HTTP/1.1
Host: cdn.example.com
```

If the attacker server echoed a spoofed `HTTP/1.1 200 OK` response containing malicious JavaScript, the confused intermediary cached the poisoned script under `cdn.example.com/jquery.min.js` for every user behind that proxy.

Requiring every client-to-server frame to be XOR-masked with a fresh unpredictable 32-bit key prevents attacker-controlled JavaScript from producing predictable HTTP request bytes on the wire. Server-to-client frames are unmasked because servers already control their own HTTP responses and avoiding per-client masking lets servers serialize a broadcast payload once and reuse the exact buffer across thousands of sockets.

### Message Fragmentation (`FIN=0`, `Opcode=0x0`)

When message size is unknown in advance (streaming output) or a sender wants to avoid monopolizing the socket with a multi-megabyte frame (allowing control frames or multiplexing between fragments), the sender splits one logical message across multiple frames:

```text
Frame 1: FIN=0, Opcode=0x1 (Text),         Payload="Hello, "
Frame 2: FIN=0, Opcode=0x0 (Continuation), Payload="real-time "
Frame 3: FIN=1, Opcode=0x0 (Continuation), Payload="world!"
```

Rules for fragmentation:
- The **first** fragment carries the real data opcode (`0x1` Text or `0x2` Binary) and `FIN=0`.
- All **middle** fragments carry `Opcode=0x0` (Continuation) and `FIN=0`.
- The **final** fragment carries `Opcode=0x0` (Continuation) and `FIN=1`.
- Receiving a new non-zero data opcode (`0x1` or `0x2`) while expecting a continuation frame is a protocol violation (`1002`).
- Receiving a continuation frame (`0x0`) when no fragmented message is open is a protocol violation (`1002`).
- Control frames (`0x8`, `0x9`, `0xA`) may arrive between Frame 1 and Frame 2 and MUST be processed immediately without disturbing the partial message buffer.
- Note on UTF-8 validation: A multi-byte UTF-8 character may legally be split across fragment boundaries! Therefore, streaming UTF-8 decoders must track partial code points or validate the reassembled message once `FIN=1` arrives.

### Worked Byte-Level Frame Decoding Examples

**Example 1: Unmasked server-to-client Text frame `"Hello"`**

Hex bytes: `81 05 48 65 6c 6c 6f`
- `0x81` = `1000 0001` -> `FIN=1`, `RSV1-3=000`, `opcode=0x1` (Text)
- `0x05` = `0000 0101` -> `MASK=0`, `payload_len=5`
- Payload bytes: `48 65 6c 6c 6f` = ASCII/UTF-8 `"Hello"`

**Example 2: Masked client-to-server Text frame `"Hello"`**

Hex bytes: `81 85 37 fa 21 3d 7f 9f 4d 51 58`
- `0x81` -> `FIN=1`, `RSV1-3=000`, `opcode=0x1` (Text)
- `0x85` = `1000 0101` -> `MASK=1`, `payload_len=5`
- Masking key (4 bytes): `[0x37, 0xFA, 0x21, 0x3D]`
- Unmask byte by byte:
  - `i=0`: `0x7F ^ 0x37 = 0x48` (`'H'`)
  - `i=1`: `0x9F ^ 0xFA = 0x65` (`'e'`)
  - `i=2`: `0x4D ^ 0x21 = 0x6C` (`'l'`)
  - `i=3`: `0x51 ^ 0x3D = 0x6C` (`'l'`)
  - `i=4`: `0x58 ^ 0x37 = 0x6F` (`'o'`) (key wraps via `i % 4 = 0`)

**Example 3: Unmasked server-to-client Binary frame of 300 bytes**

Hex header: `82 7E 01 2C ... (300 bytes)`
- `0x82` -> `FIN=1`, `opcode=0x2` (Binary)
- `0x7E` = `126` -> `MASK=0`, extended 16-bit length follows
- `0x012C` = `1 * 256 + 44 = 300` bytes

---

## 4. Control Frames, Heartbeats, and Connection Lifecycle

TCP guarantees reliable ordered delivery when packets are flowing, but an idle TCP connection transmits zero packets. That creates a classic distributed-systems hazard: **silent connection death**.

### Ping (`0x9`) and Pong (`0xA`) Keepalives

RFC 6455 defines two symmetric liveness control frames:
- **Ping (`0x9`)**: Any endpoint may send a Ping with optional application data (0 to 125 bytes).
- **Pong (`0xA`)**: Upon receiving a Ping (unless already closing), the peer MUST respond with a Pong containing the **exact same payload** as soon as practical. Unsolicited Pongs (no preceding Ping) are also valid as one-way heartbeats.

Important browser constraint: The browser `WebSocket` JavaScript API does **not** expose `ws.ping()` or `onping`/`onpong` callbacks. Browsers automatically respond with RFC 6455 Pong frames when the server sends Ping frames, so **server-driven Ping/Pong** works natively with every browser. If the client also needs to detect a dead server before TCP times out, the server sends periodic **application-level** heartbeats (e.g., `{"type":"ping"}`) or the client resets an idle timer on every incoming message.

### Detecting Half-Open TCP Connections

Why are OS TCP keepalives insufficient?
- On Linux, the default `net.ipv4.tcp_keepalive_time` is **7,200 seconds (2 hours)** before the first probe is even sent.
- Home routers, corporate firewalls, mobile carrier NAT gateways, and cloud load balancers (such as AWS ALB or Nginx) routinely drop idle TCP translation mappings after **60 to 350 seconds** without sending a TCP `RST` packet to either endpoint.
- If a laptop closes its lid or switches from Wi-Fi to LTE, the server socket remains `ESTABLISHED` indefinitely (a **half-open connection**), leaking file descriptors, RAM, and subscription entries while the server continues broadcasting into a black hole.

Application-level Ping/Pong heartbeats (typically every **20-30 seconds** with a **10-second timeout**) solve both problems simultaneously:
1. Traffic refreshes NAT and load-balancer idle timers before they expire.
2. Missing a Pong within the timeout confirms the peer is unreachable so the server can terminate the socket and reclaim resources within ~30-40 seconds instead of 2 hours.

```text
Server (interval=25s, timeout=10s)                Client
  | --- Ping (0x9, "hb-1") ---------------------> |
  | <-- Pong (0xA, "hb-1") ---------------------- |  (alive! mark isAlive=true)
  |           ... 25s later ...                   |
  | --- Ping (0x9, "hb-2") ---------------------> |  (client lost cellular signal)
  |           ... 10s timeout expires ...         |
  | [terminate TCP socket & remove from rooms]    |
```

### The Close Handshake (`0x8`)

A WebSocket connection should terminate cleanly through the RFC 6455 Close handshake rather than abruptly calling `FIN`/`RST`:

1. Initiator sends a Close frame (`0x8`, `FIN=1`) containing an optional **2-byte big-endian unsigned status code** followed by an optional **UTF-8 reason string** (max 123 bytes, because `2 + 123 = 125` bytes max control payload).
2. Initiator stops sending any further data frames.
3. Receiver reads the Close frame, stops sending data frames, echoes a Close frame back (typically with the same status code or `1000`), and closes the TCP socket.
4. Initiator receives the echoed Close frame and closes the TCP socket.

```text
Client                                Server
  | --- Close (0x8, 1000 "bye") ----> |  client state: CLOSING
  | <-- Close (0x8, 1000 "") -------- |  server closes TCP after send
  | [both close TCP; client sees      |
  |  event.code === 1000,             |
  |  event.wasClean === true]         |
```

When a graceful server restarts during deployment, it sends Close frame `1001 Going Away` (or `1012 Service Restart`) to every active socket, waits briefly for echoed Close frames (or a drain timeout of 5-10 seconds), and then shuts down cleanly. Clients treat `1001`/`1012` as signals to reconnect immediately with jittered backoff rather than reporting an error to the user.

### Standard WebSocket Close Status Codes

| Code | Name | Sent on Wire? | Meaning |
|---|---|---|---|
| `1000` | Normal Closure | Yes | Purpose for which connection was opened has been fulfilled |
| `1001` | Going Away | Yes | Server shutting down or browser tab navigating away |
| `1002` | Protocol Error | Yes | Malformed frame, unmasked client frame, bad RSV bits, fragmented control frame |
| `1003` | Unsupported Data | Yes | Received data type endpoint cannot accept (e.g., binary when only text supported) |
| `1004` | Reserved | No | Reserved for future definition |
| `1005` | No Status Rcvd | **No (pseudo)** | Synthesized locally when Close frame arrived with empty 0-byte payload |
| `1006` | Abnormal Closure | **No (pseudo)** | Synthesized locally when TCP dropped without a Close frame (crash, RST, network loss) |
| `1007` | Invalid Payload Data | Yes | Non-UTF-8 bytes in Text (`0x1`) frame or invalid message content |
| `1008` | Policy Violation | Yes | Generic policy failure (auth expired, rate limit exceeded, forbidden origin) |
| `1009` | Message Too Big | Yes | Message exceeds server/client maximum payload limit |
| `1010` | Mandatory Ext. | Yes | Client expected server to negotiate an extension that was omitted |
| `1011` | Internal Error | Yes | Unexpected server exception preventing fulfillment of request |
| `1012` | Service Restart | Yes | Server restarting (IANA registered) |
| `1013` | Try Again Later | Yes | Server overloaded or temporary condition (IANA registered) |
| `1014` | Bad Gateway | Yes | Proxy/gateway received invalid upstream response (IANA registered) |
| `1015` | TLS Handshake | **No (pseudo)** | Synthesized locally when TLS handshake failed (bad/expired cert) |
| `3000-3999` | Registered Library | Yes | Reserved for libraries/frameworks (registered with IANA) |
| `4000-4999` | Private Application | Yes | Application-specific codes (e.g., `4001` token expired, `4003` kicked) |

Codes `1005`, `1006`, and `1015` MUST **never** be placed inside a wire Close frame; doing so violates RFC 6455.

---

## 5. Backpressure, Buffering, and Extensions

High-throughput real-time systems fail more often from **unbounded memory growth** than from CPU saturation. When a producer generates bytes faster than a consumer or network link can drain them, buffers silently swell until the OS OOM killer terminates the process.

### Client-Side Backpressure with `bufferedAmount`

In browsers, `ws.send(data)` is **asynchronous and non-blocking**. It appends the frame to an internal send queue and returns immediately. If a browser streams a 100 MB file in a tight `while` loop without pacing, `ws.send()` queues all 100 MB in browser memory immediately.

The `WebSocket.bufferedAmount` property reports how many bytes of payload data have been queued via `send()` but not yet transmitted to the underlying socket (it excludes RFC 6455 framing overhead).

```javascript
const HIGH_WATER_MARK = 1024 * 1024; // 1 MiB

async function sendFileWithBackpressure(ws, file, chunkSize = 64 * 1024) {
  let offset = 0;
  while (offset < file.size) {
    if (ws.readyState !== WebSocket.OPEN) {
      throw new Error("Socket closed during upload");
    }

    if (ws.bufferedAmount > HIGH_WATER_MARK) {
      await new Promise((resolve) => setTimeout(resolve, 10));
      continue;
    }

    const slice = file.slice(offset, offset + chunkSize);
    const buffer = await slice.arrayBuffer();
    ws.send(buffer);
    offset += buffer.byteLength;
  }
}
```

### Server-Side Slow-Consumer Memory Exhaustion

Consider a trading server pushing 500 price updates/second to 10,000 clients. One client sits on a congested 2G train connection and reads only 5 updates/second:
1. The server calls `send()`. Bytes sit in the kernel TCP send buffer (`SO_SNDBUF`).
2. Once `SO_SNDBUF` fills, async libraries (Node `ws`, Python `websockets`, Netty, Go) either queue bytes in user-space RAM or block the write coroutine.
3. If a single fan-out loop `await`s each client sequentially, one slow client stalls delivery for all 9,999 healthy clients (**head-of-line fan-out blocking**).
4. If the server fires-and-forgets into unbounded per-client queues, the slow client's queue grows to hundreds of megabytes and crashes the entire node.

Standard production defenses:
1. **Bounded per-connection outbound queue**: Assign each connection an explicit queue size or byte cap (e.g., 256 messages or 1 MiB).
2. **Coalesce / conflate replaceable state**: For stock tickers, game positions, or dashboards, overwrite the stale queued snapshot for key `"AAPL"` instead of queuing 1,000 obsolete ticks.
3. **Disconnect slow consumers**: For lossless ordered streams (chat, logs), terminate a socket whose buffered bytes remain above the high-water mark beyond a grace timeout (close code `1008` or `1013` so the client reconnects and re-syncs from a snapshot).
4. **Never block broadcast fan-out**: Broadcast routines push into each client's non-blocking writer/queue; each client has an independent flush task.
5. **Application-level credit flow control**: For bulk binary streams, the receiver sends `{"ack": bytesProcessed}` credits so the sender never keeps more than `W` bytes in flight.

### `permessage-deflate` (RFC 7692) Compression Trade-Offs

`permessage-deflate` negotiates per-message DEFLATE (LZ77 + Huffman) compression over WebSockets using `RSV1=1` on the first frame of each compressed message.

Handshake negotiation:
```http
Client -> Sec-WebSocket-Extensions: permessage-deflate; client_max_window_bits
Server -> Sec-WebSocket-Extensions: permessage-deflate; server_no_context_takeover; client_no_context_takeover
```

Key configuration parameters:
- **Context takeover (default)**: Keeps the LZ77 sliding window dictionary alive across messages on the same connection. Achieves high compression ratios on repetitive JSON payloads (70-90% reduction), but consumes significant **per-connection RAM**!
  - Default 15-bit sliding window (`max_window_bits=15`): **~256 KB-320 KB per direction** (compressor + decompressor state in zlib), totaling **~500 KB+ per idle socket** on top of TCP/TLS buffers.
  - At **100,000 concurrent connections**, default context takeover burns **50+ GB of RAM** solely for zlib windows!
- **`server_no_context_takeover` / `client_no_context_takeover`**: Discards the dictionary after every message. Cuts per-connection memory to near zero (shared compressor pool), at the cost of lower compression ratio on tiny messages.
- **`server_max_window_bits` / `client_max_window_bits` (8..15)**: Shrinks the sliding window (`12` bits uses ~1/8 the RAM of `15`).
- **Thresholding**: Never compress payloads smaller than ~128-1,024 bytes (DEFLATE framing can expand tiny payloads) and never compress already-compressed binary payloads (JPEG, PNG, MP4, gzip, Zstd).
- **Broadcast CPU amplification**: Compressing the same 2 KB JSON event 10,000 times inside a pub/sub fan-out saturates CPU cores. Either disable `permessage-deflate` on broadcast channels, compress once using a shared frame with `no_context_takeover`, or use compact binary encodings (Protobuf/MessagePack).
- **Security note (CRIME/BREACH class attacks)**: Compressing messages that combine attacker-controlled plaintext with secret tokens (cookies, session keys, CSRF nonces) on the same context leaks secret bytes via ciphertext length side channels. Disable compression or use `no_context_takeover` when sensitive secrets share a connection with user input.

---

## 6. Hands-On Lab: Raw TCP RFC 6455 Server and `websockets` Client

Reading specs builds intuition; writing the wire parser from a raw TCP socket makes every bit of RFC 6455 concrete.

### Part A: Raw TCP Socket RFC 6455 Server (Python Stdlib)

Save the file below as `raw_ws_server.py`. It uses **only** Python standard library modules (`socket`, `hashlib`, `base64`, `struct`, `threading`) and implements:
- Exact buffered HTTP/1.1 Upgrade header parsing (preserving any pipelined frame bytes arriving in the same TCP segment)
- RFC 6455 validation (`GET`, `Upgrade: websocket`, `Connection: upgrade`, `Sec-WebSocket-Version: 13`, `Sec-WebSocket-Key`)
- SHA-1 + Base64 `Sec-WebSocket-Accept` computation
- Complete frame decoder supporting 7-bit, 16-bit (`126`), and 64-bit (`127`) lengths, minimal-length validation, `RSV` bit rejection, mandatory client mask verification (`1002`), XOR unmasking, message fragmentation reassembly (`FIN=0` / `0x0`), interleaved control frames, UTF-8 validation (`1007`), and `MAX_MESSAGE_SIZE` enforcement (`1009`)
- Control frame handling: `Ping (0x9)` -> `Pong (0xA)` echo, graceful `Close (0x8)` handshake
- Background heartbeat thread sending unsolicited/solicited `Ping` frames
- `--self-test` flag to verify `Sec-WebSocket-Accept` against the RFC 6455 vector

```python
"""
raw_ws_server.py - Minimal RFC 6455 WebSocket server using raw TCP sockets.
Standard library only. Educational implementation for protocol inspection.

Run server:
    python raw_ws_server.py

Run self-test against RFC 6455 Section 1.3 vector:
    python raw_ws_server.py --self-test
"""

from __future__ import annotations

import base64
import hashlib
import signal
import socket
import struct
import sys
import threading
import time
from typing import Optional

WS_GUID = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"

# RFC 6455 Opcodes
OP_CONT = 0x0
OP_TEXT = 0x1
OP_BINARY = 0x2
OP_CLOSE = 0x8
OP_PING = 0x9
OP_PONG = 0xA

# Close status codes
CLOSE_NORMAL = 1000
CLOSE_GOING_AWAY = 1001
CLOSE_PROTOCOL_ERROR = 1002
CLOSE_INVALID_DATA = 1007
CLOSE_TOO_BIG = 1009

MAX_MESSAGE_SIZE = 1 * 1024 * 1024  # 1 MiB safety limit
PING_INTERVAL_SEC = 20.0
ALLOWED_ORIGINS: Optional[set[str]] = None  # Set e.g. {"http://localhost:3000"} to enforce


def compute_accept_key(sec_ws_key: str) -> str:
    combined = (sec_ws_key.strip() + WS_GUID).encode("ascii")
    return base64.b64encode(hashlib.sha1(combined).digest()).decode("ascii")


def unmask_payload(payload: bytes, mask_key: bytes) -> bytes:
    """XOR-unmask payload bytes using the 4-byte RFC 6455 masking key."""
    return bytes(b ^ mask_key[i & 3] for i, b in enumerate(payload))


def encode_frame(opcode: int, payload: bytes = b"", fin: bool = True) -> bytes:
    """Encode an unmasked server-to-client RFC 6455 frame."""
    first_byte = (0x80 if fin else 0x00) | (opcode & 0x0F)
    length = len(payload)

    if length <= 125:
        header = struct.pack("!BB", first_byte, length)
    elif length <= 0xFFFF:
        header = struct.pack("!BBH", first_byte, 126, length)
    elif length <= 0x7FFF_FFFF_FFFF_FFFF:
        header = struct.pack("!BBQ", first_byte, 127, length)
    else:
        raise ValueError("Payload exceeds 63-bit RFC 6455 maximum")

    return header + payload


def encode_close_frame(code: int, reason: str = "") -> bytes:
    reason_bytes = reason.encode("utf-8")[:123]
    payload = struct.pack("!H", code) + reason_bytes
    return encode_frame(OP_CLOSE, payload)


class BufferedSocket:
    """Reads exact byte counts without losing bytes pipelined after HTTP headers."""

    def __init__(self, sock: socket.socket) -> None:
        self.sock = sock
        self._buf = bytearray()
        self.send_lock = threading.Lock()

    def recv_exact(self, n: int) -> bytes:
        while len(self._buf) < n:
            chunk = self.sock.recv(max(4096, n - len(self._buf)))
            if not chunk:
                raise ConnectionError("Unexpected EOF from peer")
            self._buf.extend(chunk)
        data = bytes(self._buf[:n])
        del self._buf[:n]
        return data

    def recv_until(self, delimiter: bytes, max_bytes: int = 16384) -> bytes:
        while True:
            idx = self._buf.find(delimiter)
            if idx != -1:
                end = idx + len(delimiter)
                data = bytes(self._buf[:end])
                del self._buf[:end]
                return data
            if len(self._buf) > max_bytes:
                raise ValueError("HTTP header exceeded maximum size")
            chunk = self.sock.recv(4096)
            if not chunk:
                raise ConnectionError("EOF before end of HTTP headers")
            self._buf.extend(chunk)

    def send_all(self, data: bytes) -> None:
        with self.send_lock:
            self.sock.sendall(data)


def parse_http_upgrade(raw_headers: bytes) -> tuple[bool, int, str]:
    """Validate RFC 6455 opening handshake and return (ok, http_code, response_or_path)."""
    try:
        text = raw_headers.decode("iso-8859-1")
    except UnicodeDecodeError:
        return False, 400, "Bad Request"

    lines = text.split("\r\n")
    if not lines or len(lines[0].split(" ")) < 3:
        return False, 400, "Malformed request line"

    method, path, version = lines[0].split(" ", 2)
    if method != "GET" or version != "HTTP/1.1":
        return False, 400, "Only GET HTTP/1.1 is supported"

    headers: dict[str, str] = {}
    for line in lines[1:]:
        if not line:
            continue
        if ":" not in line:
            return False, 400, "Malformed header"
        k, v = line.split(":", 1)
        headers[k.strip().lower()] = v.strip()

    if headers.get("upgrade", "").lower() != "websocket":
        return False, 400, "Missing Upgrade: websocket"

    conn_tokens = {tok.strip().lower() for tok in headers.get("connection", "").split(",")}
    if "upgrade" not in conn_tokens:
        return False, 400, "Missing Connection: Upgrade"

    if headers.get("sec-websocket-version") != "13":
        return False, 426, "Unsupported Sec-WebSocket-Version (require 13)"

    ws_key = headers.get("sec-websocket-key")
    if not ws_key:
        return False, 400, "Missing Sec-WebSocket-Key"

    try:
        if len(base64.b64decode(ws_key, validate=True)) != 16:
            return False, 400, "Sec-WebSocket-Key must decode to 16 bytes"
    except Exception:
        return False, 400, "Invalid base64 Sec-WebSocket-Key"

    if ALLOWED_ORIGINS is not None:
        origin = headers.get("origin", "")
        if origin not in ALLOWED_ORIGINS:
            return False, 403, "Forbidden Origin"

    accept = compute_accept_key(ws_key)
    response = (
        "HTTP/1.1 101 Switching Protocols\r\n"
        "Upgrade: websocket\r\n"
        "Connection: Upgrade\r\n"
        f"Sec-WebSocket-Accept: {accept}\r\n"
        "\r\n"
    )
    print(f"[handshake] path={path} accept={accept}")
    return True, 101, response


def read_frame(bsock: BufferedSocket) -> tuple[bool, int, bytes]:
    """Read and validate one masked client-to-server RFC 6455 frame."""
    b0, b1 = struct.unpack("!BB", bsock.recv_exact(2))

    fin = bool(b0 & 0x80)
    rsv = b0 & 0x70
    opcode = b0 & 0x0F
    masked = bool(b1 & 0x80)
    payload_len = b1 & 0x7F

    if rsv != 0:
        raise ProtocolError(CLOSE_PROTOCOL_ERROR, "Non-zero RSV bits without extension")

    if not masked:
        raise ProtocolError(CLOSE_PROTOCOL_ERROR, "Client frame must be masked")

    is_control = bool(opcode & 0x08)
    if is_control:
        if not fin:
            raise ProtocolError(CLOSE_PROTOCOL_ERROR, "Control frame must not be fragmented")
        if payload_len > 125:
            raise ProtocolError(CLOSE_PROTOCOL_ERROR, "Control frame payload exceeds 125 bytes")

    if payload_len == 126:
        (payload_len,) = struct.unpack("!H", bsock.recv_exact(2))
        if payload_len < 126:
            raise ProtocolError(CLOSE_PROTOCOL_ERROR, "Non-minimal 16-bit length encoding")
    elif payload_len == 127:
        (payload_len,) = struct.unpack("!Q", bsock.recv_exact(8))
        if payload_len & (1 << 63):
            raise ProtocolError(CLOSE_PROTOCOL_ERROR, "64-bit length MSB must be 0")
        if payload_len < 65536:
            raise ProtocolError(CLOSE_PROTOCOL_ERROR, "Non-minimal 64-bit length encoding")

    if payload_len > MAX_MESSAGE_SIZE:
        raise ProtocolError(CLOSE_TOO_BIG, f"Frame exceeds {MAX_MESSAGE_SIZE} bytes")

    mask_key = bsock.recv_exact(4)
    masked_data = bsock.recv_exact(payload_len)
    payload = unmask_payload(masked_data, mask_key)
    return fin, opcode, payload


class ProtocolError(Exception):
    def __init__(self, code: int, message: str) -> None:
        super().__init__(message)
        self.code = code
        self.message = message


def handle_client(conn: socket.socket, addr: tuple[str, int]) -> None:
    conn.setsockopt(socket.IPPROTO_TCP, socket.TCP_NODELAY, 1)
    conn.settimeout(60.0)
    bsock = BufferedSocket(conn)
    stop_event = threading.Event()
    pong_state = {"awaiting": False, "last_pong": time.monotonic()}
    close_sent = False

    def ping_loop() -> None:
        seq = 0
        while not stop_event.wait(PING_INTERVAL_SEC):
            if pong_state["awaiting"]:
                print(f"[heartbeat] {addr} missed pong -> closing")
                try:
                    conn.shutdown(socket.SHUT_RDWR)
                except OSError:
                    pass
                return
            seq += 1
            pong_state["awaiting"] = True
            try:
                bsock.send_all(encode_frame(OP_PING, f"hb-{seq}".encode("ascii")))
            except OSError:
                return

    try:
        raw_headers = bsock.recv_until(b"\r\n\r\n")
        ok, status, result = parse_http_upgrade(raw_headers)
        if not ok:
            extra = "Sec-WebSocket-Version: 13\r\n" if status == 426 else ""
            body = result.encode("utf-8")
            http_err = (
                f"HTTP/1.1 {status} {result}\r\n"
                f"{extra}"
                "Content-Type: text/plain\r\n"
                f"Content-Length: {len(body)}\r\n"
                "Connection: close\r\n\r\n"
            ).encode("ascii") + body
            bsock.send_all(http_err)
            return

        bsock.send_all(result.encode("ascii"))
        print(f"[connect] {addr} upgraded")

        pinger = threading.Thread(target=ping_loop, daemon=True)
        pinger.start()

        # Fragment reassembly state
        frag_opcode: Optional[int] = None
        frag_buffer = bytearray()

        while True:
            fin, opcode, payload = read_frame(bsock)

            if opcode == OP_CLOSE:
                code = CLOSE_NORMAL
                reason = ""
                if len(payload) == 1:
                    raise ProtocolError(CLOSE_PROTOCOL_ERROR, "Invalid 1-byte close payload")
                if len(payload) >= 2:
                    (code,) = struct.unpack("!H", payload[:2])
                    reason = payload[2:].decode("utf-8")
                print(f"[close] {addr} code={code} reason={reason!r}")
                if not close_sent:
                    bsock.send_all(encode_close_frame(code))
                    close_sent = True
                break

            if opcode == OP_PING:
                print(f"[ping] {addr} len={len(payload)} -> sending pong")
                bsock.send_all(encode_frame(OP_PONG, payload))
                continue

            if opcode == OP_PONG:
                pong_state["awaiting"] = False
                pong_state["last_pong"] = time.monotonic()
                print(f"[pong] {addr} payload={payload!r}")
                continue

            if opcode in (OP_TEXT, OP_BINARY):
                if frag_opcode is not None:
                    raise ProtocolError(CLOSE_PROTOCOL_ERROR, "New data frame during fragmentation")
                if fin:
                    message_opcode = opcode
                    message_bytes = payload
                else:
                    frag_opcode = opcode
                    frag_buffer = bytearray(payload)
                    continue
            elif opcode == OP_CONT:
                if frag_opcode is None:
                    raise ProtocolError(CLOSE_PROTOCOL_ERROR, "Unexpected continuation frame")
                if len(frag_buffer) + len(payload) > MAX_MESSAGE_SIZE:
                    raise ProtocolError(CLOSE_TOO_BIG, "Fragmented message too large")
                frag_buffer.extend(payload)
                if not fin:
                    continue
                message_opcode = frag_opcode
                message_bytes = bytes(frag_buffer)
                frag_opcode = None
                frag_buffer.clear()
            else:
                raise ProtocolError(CLOSE_PROTOCOL_ERROR, f"Unsupported opcode 0x{opcode:x}")

            if message_opcode == OP_TEXT:
                try:
                    text = message_bytes.decode("utf-8")
                except UnicodeDecodeError:
                    raise ProtocolError(CLOSE_INVALID_DATA, "Invalid UTF-8 in text frame")
                print(f"[text] {addr} ({len(message_bytes)} B): {text!r}")
                reply = f"echo: {text}".encode("utf-8")
                bsock.send_all(encode_frame(OP_TEXT, reply))
            else:
                print(f"[binary] {addr} ({len(message_bytes)} B)")
                bsock.send_all(encode_frame(OP_BINARY, message_bytes))

    except ProtocolError as exc:
        print(f"[protocol-error] {addr} {exc.code}: {exc.message}")
        if not close_sent:
            try:
                bsock.send_all(encode_close_frame(exc.code, exc.message))
            except OSError:
                pass
    except (ConnectionError, socket.timeout, OSError) as exc:
        print(f"[disconnect] {addr}: {exc}")
    finally:
        stop_event.set()
        conn.close()


def run_self_test() -> None:
    expected = "s3pPLMBiTxaQ9kYGzzhZRbK+xOo="
    actual = compute_accept_key("dGhlIHNhbXBsZSBub25jZQ==")
    assert actual == expected, f"Expected {expected}, got {actual}"

    # Verify RFC masking involution on "Hello"
    mask = bytes([0x37, 0xFA, 0x21, 0x3D])
    masked = bytes([0x7F, 0x9F, 0x4D, 0x51, 0x58])
    assert unmask_payload(masked, mask) == b"Hello"

    # Verify frame encoding lengths (7-bit, 16-bit, 64-bit)
    assert encode_frame(OP_TEXT, b"Hello") == b"\x81\x05Hello"
    assert encode_frame(OP_BINARY, b"x" * 300)[:4] == b"\x82\x7e\x01\x2c"
    assert encode_frame(OP_BINARY, b"x" * 70000)[:2] == b"\x82\x7f"
    assert struct.unpack("!Q", encode_frame(OP_BINARY, b"x" * 70000)[2:10])[0] == 70000
    print("Self-test passed: RFC 6455 accept key, XOR unmasking, and framing verified.")


def serve(host: str = "127.0.0.1", port: int = 8765) -> None:
    shutdown_flag = threading.Event()

    def handle_sigint(signum, frame) -> None:
        print("\n[server] shutting down...")
        shutdown_flag.set()

    signal.signal(signal.SIGINT, handle_sigint)

    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as srv:
        srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
        srv.bind((host, port))
        srv.listen(128)
        srv.settimeout(1.0)
        print(f"[server] listening on ws://{host}:{port}/ws")

        while not shutdown_flag.is_set():
            try:
                conn, addr = srv.accept()
            except socket.timeout:
                continue
            threading.Thread(target=handle_client, args=(conn, addr), daemon=True).start()


if __name__ == "__main__":
    if "--self-test" in sys.argv:
        run_self_test()
    else:
        serve()
```

### Part B: Runnable `websockets` Echo and Heartbeat Client

Install the maintained library (`pip install websockets`) and run `ws_client.py` against `raw_ws_server.py`. This client exercises UTF-8 text frames, binary frames, protocol-level Ping/Pong round-trip latency measurement, and graceful `1000` close handling.

```python
"""
ws_client.py - Runnable client using the Python `websockets` library.

Install:
    pip install websockets

Run (with raw_ws_server.py running on ws://127.0.0.1:8765/ws):
    python ws_client.py
"""

from __future__ import annotations

import asyncio
import os
import struct
import time

import websockets
from websockets.exceptions import ConnectionClosedError, ConnectionClosedOK


async def main(uri: str = "ws://127.0.0.1:8765/ws") -> None:
    try:
        async with websockets.connect(
            uri,
            ping_interval=20,
            ping_timeout=10,
            close_timeout=5,
            max_size=1 * 1024 * 1024,
        ) as ws:
            print(f"[connected] subprotocol={ws.subprotocol}")

            # 1. Text frame (opcode 0x1)
            await ws.send("hello from websockets client")
            reply = await ws.recv()
            print(f"[recv text] {reply!r}")

            # 2. Medium payload triggering 16-bit extended length (opcode 0x1, len=126)
            medium_msg = "A" * 500
            await ws.send(medium_msg)
            medium_reply = await ws.recv()
            print(f"[recv medium] length={len(medium_reply)}")

            # 3. Binary frame (opcode 0x2): packed timestamp + random bytes
            payload = struct.pack("!d", time.time()) + os.urandom(32)
            await ws.send(payload)
            echoed = await ws.recv()
            assert echoed == payload, "Binary echo mismatch"
            print(f"[recv binary] verified {len(echoed)} bytes")

            # 4. Explicit Ping/Pong RTT measurement (opcode 0x9 / 0xA)
            start = time.perf_counter()
            pong_waiter = await ws.ping(b"rtt-probe")
            await pong_waiter
            rtt_ms = (time.perf_counter() - start) * 1000
            print(f"[pong] rtt={rtt_ms:.2f} ms")

            # 5. Context manager sends Close frame (opcode 0x8, code 1000) on exit
    except ConnectionClosedOK as exc:
        print(f"[closed ok] code={exc.code} reason={exc.reason!r}")
    except ConnectionClosedError as exc:
        print(f"[closed error] code={exc.code} reason={exc.reason!r}")


if __name__ == "__main__":
    asyncio.run(main())
```

### Part C: Browser Console and `curl` Verification

Inspect the HTTP `101 Switching Protocols` response headers directly from a terminal (pass `--http1.1` so `curl` does not negotiate HTTP/2):

```bash
curl -i -N --http1.1 \
  -H "Connection: Upgrade" \
  -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  -H "Sec-WebSocket-Version: 13" \
  http://127.0.0.1:8765/ws
```

Expected response headers:
```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

Test from any browser DevTools console (with `raw_ws_server.py` running locally):

```javascript
const ws = new WebSocket("ws://127.0.0.1:8765/ws");
ws.onopen = () => {
  console.log("OPEN, readyState =", ws.readyState);
  ws.send("ping from browser");
};
ws.onmessage = (event) => console.log("MESSAGE:", event.data);
ws.onclose = (event) => console.log("CLOSE:", event.code, event.reason, event.wasClean);
// Later: ws.close(1000, "done testing");
```
