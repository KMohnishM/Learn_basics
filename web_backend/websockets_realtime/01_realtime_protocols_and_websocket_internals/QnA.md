# Real-Time Protocols and WebSocket Internals - Q&A

15 interview and architecture questions with protocol-level details and code examples.

---

### Q1. Compare Short Polling, Long Polling, SSE, and WebSockets -- when should you pick each?

Pick the simplest transport whose directionality, latency, and connection characteristics satisfy the workload:
- **Short Polling**: Client sends `GET /items?since=cursor` every `T` seconds. Average latency is `T/2`, worst case is `T`, and most responses are empty while paying full HTTP header overhead every cycle. Pick it for low-frequency updates (every 30-60s), strictly stateless serverless APIs, or CDN-cached endpoints.
- **Long Polling**: Server holds the `GET` open until an event arrives or a 20-30s timeout fires, then the client immediately re-issues `GET`. Latency drops dramatically, but each event still incurs a full HTTP round-trip, header parsing, auth middleware, and a reconnect gap window requiring sequence cursors. Pick it primarily as a compatibility fallback behind restrictive proxies.
- **Server-Sent Events (`EventSource`)**: Unidirectional server-to-client UTF-8 stream over HTTP (`text/event-stream`). Browsers auto-reconnect and send `Last-Event-ID`. Over HTTP/1.1 it uses 1 of the 6 per-origin browser connections, so pair it with HTTP/2 in multi-tab apps. Pick it for LLM token streaming, live dashboards, notifications, and audit logs.
- **WebSockets (RFC 6455)**: Full-duplex framed binary/text channel over one upgraded TCP socket (2 bytes S->C header, 6 bytes C->S header). Pick it whenever the client also sends frequent low-latency frames or needs raw binary streaming: chat, collaborative editing, multiplayer state, and interactive trading UIs.

```javascript
// Rule of thumb: unidirectional text stream -> EventSource (SSE)
const sse = new EventSource("/api/notifications");
sse.addEventListener("alert", (e) => console.log(e.lastEventId, e.data));

// Rule of thumb: bidirectional low-latency or binary -> WebSocket
const ws = new WebSocket("wss://api.example.com/ws/collab");
ws.binaryType = "arraybuffer";
```

---

### Q2. Walk through the exact HTTP Upgrade handshake and how `Sec-WebSocket-Accept` is calculated.

A WebSocket session begins as an HTTP/1.1 `GET` request carrying hop-by-hop upgrade headers so existing port 80/443 infrastructure, TLS termination, cookies, and virtual hosts remain usable:

```http
GET /ws/stream HTTP/1.1
Host: api.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Origin: https://app.example.com
```

The server validates the headers and computes `Sec-WebSocket-Accept` using the RFC 6455 Section 1.3 GUID `258EAFA5-E914-47DA-95CA-C5AB0DC85B11`:
1. Strip whitespace from `Sec-WebSocket-Key` (a Base64-encoded 16-byte random nonce).
2. Append the literal GUID string to produce `dGhlIHNhbXBsZSBub25jZQ==258EAFA5-E914-47DA-95CA-C5AB0DC85B11`.
3. Compute the **raw 20-byte SHA-1 digest** (never hex-encode first!).
4. Base64-encode those 20 bytes to get `s3pPLMBiTxaQ9kYGzzhZRbK+xOo=`.

```python
import base64, hashlib
GUID = "258EAFA5-E914-47DA-95CA-C5AB0DC85B11"
accept = base64.b64encode(hashlib.sha1(("dGhlIHNhbXBsZSBub25jZQ==" + GUID).encode("ascii")).digest()).decode("ascii")
assert accept == "s3pPLMBiTxaQ9kYGzzhZRbK+xOo="
```

The server replies with `HTTP/1.1 101 Switching Protocols`, echoing `Upgrade: websocket`, `Connection: Upgrade`, and `Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=`. Immediately after `\r\n\r\n`, HTTP parsing stops and both endpoints speak RFC 6455 binary frames. The handshake key is not encryption or auth; it prevents misconfigured HTTP servers and stale intermediary caches from accidentally completing an upgrade.

---

### Q3. Why does RFC 6455 require client-to-server frames to be masked with a 32-bit key?

Client-to-server masking prevents **HTTP proxy cache poisoning** through confused intermediaries. Prior to RFC 6455, security researchers showed that certain legacy transparent proxies failed to understand `Upgrade: websocket` and continued inspecting the upgraded TCP stream as pipelined HTTP/1.1 traffic.

If frames were unmasked, malicious JavaScript in a user's browser could open a WebSocket to an attacker's server and send payload text shaped exactly like a valid HTTP request:

```http
GET /app.js HTTP/1.1
Host: victim-cdn.example.com
```

The attacker's server would answer with a forged `HTTP/1.1 200 OK` carrying malicious JavaScript, tricking the transparent proxy into overwriting the shared cached entry for `/app.js` for every user behind that proxy.

RFC 6455 solves this by requiring every client frame to set `MASK=1`, include a fresh unpredictable 4-byte `Masking-key`, and XOR every payload byte with `mask_key[i % 4]`:

```python
def unmask(payload: bytes, mask_key: bytes) -> bytes:
    return bytes(b ^ mask_key[i & 3] for i, b in enumerate(payload))
```

Because the key changes per frame and cannot be predicted by attacker scripts, client bytes on the wire no longer resemble HTTP syntax. Server-to-client frames **must not** be masked (`MASK=0`), saving CPU and allowing servers to serialize one broadcast frame buffer for thousands of clients. If a server receives an unmasked client frame (or a client receives a masked server frame), it must close immediately with `1002 Protocol Error`.

---

### Q4. Explain the WebSocket frame header bits (`FIN`, `Opcode`, `MASK`, `Payload len`).

An RFC 6455 frame header begins with two mandatory bytes in network byte order (big-endian):

```text
Byte 0: [ FIN (1) | RSV1 (1) | RSV2 (1) | RSV3 (1) | Opcode (4) ]
Byte 1: [ MASK (1) | Payload len (7) ]
```

- **`FIN` (bit mask `0x80` on Byte 0)**: `1` means this frame completes a logical message (true for all single-frame messages and all control frames). `0` means more continuation frames follow.
- **`RSV1-3` (masks `0x40`, `0x20`, `0x10`)**: Reserved for negotiated extensions like `permessage-deflate` (which uses `RSV1=1` to mark compressed messages). Must be `0` if no extension defines them, else close with `1002`.
- **`Opcode` (mask `0x0F` on Byte 0)**: Identifies frame type -- `0x0` continuation, `0x1` UTF-8 text, `0x2` binary, `0x8` close, `0x9` ping, `0xA` pong. Any opcode with bit `0x08` set is a control frame.
- **`MASK` (mask `0x80` on Byte 1)**: `1` indicates a 4-byte masking key immediately precedes the payload (required client->server, forbidden server->client).
- **`Payload len` (mask `0x7F` on Byte 1)**: Values `0..125` give the exact byte length directly. Value `126` means the next 2 bytes hold an unsigned 16-bit big-endian length. Value `127` means the next 8 bytes hold a non-negative 64-bit big-endian length (MSB must be `0`).

```python
b0, b1 = frame[0], frame[1]
fin, rsv, opcode = bool(b0 & 0x80), (b0 & 0x70), (b0 & 0x0F)
masked, payload_len = bool(b1 & 0x80), (b1 & 0x7F)
```

---

### Q5. What is WebSocket message fragmentation (`FIN=0` and `Opcode=0x0`) and when is it used?

Fragmentation splits a single logical message across multiple sequential frames so the sender does not need to buffer the entire message upfront or block urgent control frames behind a giant transmission.

```text
Frame 1: FIN=0, Opcode=0x1 (Text),         Payload='{"chunk":1,'
Frame 2: FIN=0, Opcode=0x0 (Continuation), Payload='"chunk":2,'
Frame 3: FIN=1, Opcode=0x0 (Continuation), Payload='"done":true}'
```

Key protocol rules:
- Only the **first** fragment carries the data opcode (`0x1` text or `0x2` binary) with `FIN=0`.
- All **subsequent** fragments use `Opcode=0x0` (continuation), with `FIN=0` on middle fragments and `FIN=1` on the last fragment.
- **Control frames (`0x8`, `0x9`, `0xA`) may be interleaved** between fragments and must be processed immediately without resetting the partial reassembly buffer.
- Starting a second data opcode (`0x1`/`0x2`) before the first finishes with `FIN=1` is a `1002 Protocol Error`.
- Sending a `0x0` frame when no fragmented message is active is also a `1002 Protocol Error`.
- Control frames themselves can never be fragmented (`FIN` must always be `1`).

Typical uses include streaming output whose total byte length is unknown in advance (e.g., proxying an upstream stream or incremental JSON serialization) and allowing intermediaries to bound frame buffer sizes while interleaving Ping/Pong heartbeats. For text messages, a multi-byte UTF-8 sequence may split across fragment boundaries, so validate UTF-8 incrementally or after full reassembly.

---

### Q6. Why do WebSockets need application-level Ping/Pong heartbeats even though TCP has keepalives?

Idle TCP connections emit no packets, allowing **half-open connections** to linger undetected when a client laptop sleeps, switches networks, crashes without sending `RST`, or loses a NAT entry. Three factors make default OS TCP keepalives unsuitable for real-time apps:
1. **Default timers are far too long**: Linux defaults `net.ipv4.tcp_keepalive_time` to `7200` seconds (2 hours), plus 9 probes spaced 75 seconds apart. Waiting over 2 hours to reap a dead socket exhausts memory, file descriptors, and room subscriptions.
2. **Intermediary NAT and proxy timeouts**: Corporate firewalls, mobile NATs, and load balancers (AWS ALB, Nginx) silently drop idle mappings after 60-350 seconds, well before TCP keepalive fires.
3. **End-to-end liveness**: A TCP ACK only confirms the OS kernel (or an intermediate TCP terminator/proxy) is reachable, not that the application process and event loop are alive and reading frames.

Application-level Ping (`0x9`) / Pong (`0xA`) heartbeats sent every 20-30 seconds with a 10-second timeout both keep NAT mappings warm and confirm true peer liveness:

```python
async with websockets.connect(
    "wss://api.example.com/ws",
    ping_interval=20,  # send 0x9 every 20s idle
    ping_timeout=10,   # close abnormally if 0xA not received within 10s
) as ws:
    ...
```

Note that browser JavaScript cannot manually emit `0x9` Ping frames; browsers automatically reply with `0xA` Pong frames to server-initiated Pings. If clients must detect silent server hangs, send an application-level JSON heartbeat alongside server Pings.

---

### Q7. What does close code `1006` mean and why does the browser never receive it from the server's Close frame?

Close code `1006` (**Abnormal Closure**) is a **reserved pseudo-code** defined by RFC 6455 Section 7.4.1. It indicates the connection terminated without completing the RFC 6455 Close frame handshake -- for example, the server process crashed, a network cable was unplugged, a proxy sent a TCP `RST`, TLS broke mid-stream, or the browser blocked a failed upgrade handshake.

RFC 6455 explicitly **forbids sending `1006` on the wire** inside a `0x8` Close frame (just like `1005 No Status Rcvd` and `1015 TLS Handshake`). If an endpoint actually transmits status code `1006` in a wire Close frame, compliant peers treat it as a protocol error. Instead, the browser's `WebSocket` implementation synthesizes `event.code === 1006` and `event.wasClean === false` locally when the underlying TCP socket closes with no prior Close frame received.

```javascript
ws.onclose = (event) => {
  if (event.code === 1000) {
    console.log("Clean user-initiated close");
  } else if (event.code === 1006) {
    // Generated locally by browser -- never transmitted by server
    // Note: browsers intentionally hide exact failure reasons (e.g. 401/403 HTTP upgrade errors)
    console.warn("Abnormal drop (network loss, server crash, or blocked upgrade). Reconnecting...");
    scheduleReconnectWithJitter();
  }
};
```

Because browsers deliberately hide HTTP handshake status codes (like `401 Unauthorized` or `403 Forbidden`) from JS inside `onclose` (surfacing `1006` to prevent cross-origin probing), debugging unexpected `1006` events requires checking server logs and the browser DevTools Network tab.

---

### Q8. How does `permessage-deflate` work and when can enabling it hurt server scalability?

`permessage-deflate` (RFC 7692) is a WebSocket extension negotiated via `Sec-WebSocket-Extensions` during the upgrade handshake. When active, messages are compressed with DEFLATE (LZ77 sliding window + Huffman coding), and `RSV1=1` is set on the first frame of each compressed message.

It can reduce verbose repetitive JSON bandwidth by 70-90%, but it hurts scalability sharply in three scenarios:
1. **Per-connection RAM explosion**: With default **context takeover** and a 15-bit sliding window (`max_window_bits=15`), zlib allocates ~256 KB+ per direction (~500 KB+ per socket) to retain dictionary state across messages. At 100,000 idle sockets, that consumes ~50 GB of RAM before application state is even counted.
2. **CPU amplification on fan-out broadcasts**: If a chat or ticker room broadcasts a 2 KB message to 10,000 clients using per-socket compression contexts, the server executes DEFLATE 10,000 separate times instead of once.
3. **Tiny or pre-compressed payloads**: Payloads under ~128 bytes can actually grow after adding DEFLATE headers, and images/audio/Protobuf/gzip gain little while burning CPU.

```javascript
// Node.js `ws`: bound memory and CPU or disable for small/broadcast workloads
const wss = new WebSocketServer({
  port: 8080,
  perMessageDeflate: {
    serverNoContextTakeover: true, // drop dictionary after each message (saves RAM)
    clientNoContextTakeover: true,
    serverMaxWindowBits: 12,       // ~1/8th window memory vs 15 bits
    threshold: 1024,               // skip compression below 1 KiB
    concurrencyLimit: 10,          // prevent zlib threadpool saturation
  },
});
```

Also disable compression (or use `no_context_takeover`) when attacker-controlled text shares a message with secrets to avoid CRIME/BREACH-style length side channels.

---

### Q9. What is WebTransport and how does it improve upon WebSockets (head-of-line blocking, datagrams)?

WebTransport is a W3C/IETF transport built on **HTTP/3 over QUIC (UDP + TLS 1.3)** rather than TCP. It targets the two structural weaknesses that RFC 6455 cannot fix because they are baked into TCP:

1. **TCP head-of-line (HoL) blocking**: Over a single WebSocket TCP connection, every message shares one strictly ordered byte stream. If a single packet containing chat message #100 is lost on a mobile network, the kernel stalls delivery of unrelated cursor update #101 and notification #102 until packet #100 is retransmitted. WebTransport multiplexes **independent bidirectional and unidirectional QUIC streams**, so loss on stream A never stalls stream B.
2. **Unreliable, unordered datagrams**: Real-time games, live telemetry, and interactive audio care about freshness, not guaranteed retransmission of stale state. WebTransport provides encrypted unreliable datagrams alongside reliable streams, whereas WebSockets force all data through TCP retransmission.

```javascript
// Browser WebTransport API: streams + unreliable datagrams on one session
const transport = new WebTransport("https://realtime.example.com/wt");
await transport.ready;

// Reliable independent stream (no HoL blocking across streams)
const stream = await transport.createBidirectionalStream();
const writer = stream.writable.getWriter();
await writer.write(new TextEncoder().encode("order:buy:100"));

// Unreliable datagram for ephemeral position updates
const dgramWriter = transport.datagrams.writable.getWriter();
await dgramWriter.write(new Uint8Array([10, 24, 99, 1]));
```

WebTransport also supports QUIC connection migration across Wi-Fi/cellular switches and faster TLS 1.3 setup. Its main trade-offs today are corporate firewalls that block UDP/443 and smaller server ecosystem maturity compared to WebSockets, so production apps often keep WebSockets or SSE as a TCP fallback.

---

### Q10. How do you handle backpressure when a client cannot read messages as fast as the server sends them?

Unbounded writes to a slow consumer cause TCP send buffers to saturate and user-space outbound queues to grow until the server runs out of memory (OOM). Effective backpressure combines **bounded queues**, **non-blocking fan-out**, and an explicit **overflow policy**:

1. **Client-to-server (`bufferedAmount`)**: Before calling `ws.send(chunk)`, check `ws.bufferedAmount`. Pause when it exceeds a high-water mark (e.g., 1 MiB) and resume once it drains.
2. **Server-to-client bounded queue**: Never `await socket.send()` inside a shared broadcast loop where one slow client stalls everyone else. Enqueue per connection with a hard byte/message ceiling.
3. **Overflow strategy depends on domain semantics**:
   - *Replaceable state* (prices, coordinates, gauge metrics): **Conflate / overwrite** the oldest unsent value for each key so the client gets the freshest snapshot.
   - *Lossless ordered streams* (chat, commands): Disconnect the stalled consumer (`1008 Policy Violation` or `1013 Try Again Later`) so it reconnects and catches up from durable storage.
   - *Bulk streaming*: Use explicit app-level credit ACKs.

```javascript
// Node.js `ws`: inspect bufferedAmount per socket before fanning out
const MAX_BUFFERED_BYTES = 1 * 1024 * 1024; // 1 MiB cap per client

function safeBroadcast(clients, payload) {
  for (const client of clients) {
    if (client.readyState !== 1) continue;
    if (client.bufferedAmount > MAX_BUFFERED_BYTES) {
      // Slow consumer protection: terminate so healthy clients stay fast
      client.close(1013, "Client backpressure limit exceeded");
      continue;
    }
    client.send(payload);
  }
}
```

---

### Q11. What happens if a WebSocket server fails to validate `Sec-WebSocket-Version` or `Origin`?

Skipping either validation creates correctness bugs or severe security vulnerabilities:

- **Missing `Sec-WebSocket-Version` validation**: Legacy draft protocols (such as draft-hixie-76 or version 8) used completely different handshakes and framing/masking layouts. An RFC 6455 parser that blindly upgrades an incompatible version will misinterpret frame bytes, fail to decode lengths or masks, or trigger crashes and desynchronized parsing. RFC 6455 requires responding with `HTTP/1.1 426 Upgrade Required` and `Sec-WebSocket-Version: 13` whenever the header does not match a supported version.
- **Missing `Origin` validation (CSWSH)**: Unlike `fetch()`, browsers do **not** apply CORS or Same-Origin Policy restrictions to `new WebSocket("wss://bank.example/ws")`. Any malicious webpage opened by a logged-in user can initiate a cross-origin WebSocket handshake; the browser automatically attaches the victim's `session` cookie AND sets `Origin: https://evil.example`. Without an allowlist check, the server authenticates the attacker's JS session as the victim and leaks private data or executes state-changing commands.

```python
ALLOWED_ORIGINS = {"https://app.example.com", "https://admin.example.com"}

def validate_upgrade_headers(headers: dict[str, str]) -> tuple[int, str] | None:
    if headers.get("sec-websocket-version") != "13":
        return (426, "Sec-WebSocket-Version: 13 required")
    origin = headers.get("origin")
    if origin and origin not in ALLOWED_ORIGINS:
        return (403, "Origin not allowed")
    return None
```

Note that non-browser CLI/mobile clients may omit `Origin`, so combine `Origin` checks for browser flows with explicit token authentication (or CSRF-bound single-use WebSocket tickets).

---

### Q12. Explain the difference between `0x1` (Text) and `0x2` (Binary) opcodes -- when should you use binary (Protobuf/MessagePack)?

Both opcodes transport application payloads with identical RFC 6455 header framing, differing only in encoding guarantees and browser API exposure:
- **`0x1` (Text)**: Payload **must** be valid UTF-8. Receivers are required by RFC 6455 to validate UTF-8 and close with `1007 Invalid frame payload data` on illegal byte sequences. In browsers, `event.data` arrives as a JavaScript `string`. Great for JSON during prototyping, browser DevTools readability, and text chat.
- **`0x2` (Binary)**: Arbitrary opaque bytes with zero UTF-8 validation overhead. In browsers, setting `ws.binaryType = "arraybuffer"` delivers zero-copy `ArrayBuffer` objects (avoiding the async `Blob` default).

Use binary (`0x2`) with Protobuf, MessagePack, FlatBuffers, or custom packed structs when:
- Sending **high-frequency small updates** (games, market data, telemetry) where repeating JSON field names wastes 3-6x bandwidth.
- Embedding **raw binary blobs** (audio chunks, canvas deltas, images) -- Base64 inside JSON adds +33% size plus encode/decode CPU.
- **CPU matters**: skipping UTF-8 validation and `JSON.parse` allocation reduces GC pressure and tail latency dramatically.

```javascript
// Browser sending a compact 10-byte packed binary update vs ~48-byte JSON
ws.binaryType = "arraybuffer";
const buf = new ArrayBuffer(10);
const view = new DataView(buf);
view.setUint16(0, 1001);       // entityId
view.setFloat32(2, 12.5);      // x
view.setFloat32(6, -3.25);     // y
ws.send(buf);                  // frame opcode = 0x2
```

---

### Q13. How does a graceful WebSocket close handshake work (`1000` Normal Closure)?

Rather than abruptly dropping TCP (`FIN`/`RST`), RFC 6455 defines a symmetric two-way Close handshake using control opcode `0x8` so both sides know no in-flight data was truncated and agree on the reason:

1. **Initiator sends Close (`0x8`)**: Payload contains an optional 2-byte unsigned big-endian status code (`1000` = `0x03 0xE8`) followed by an optional UTF-8 reason string (at most 123 bytes so total payload <= 125 bytes). Initiator transitions to `CLOSING` and sends no further data frames.
2. **Receiver echoes Close (`0x8`)**: Upon receiving `0x8`, the peer finishes processing earlier frames, echoes a Close frame back (normally code `1000`), and closes its TCP socket.
3. **Initiator finishes**: Once the echoed Close frame arrives, the initiator closes its TCP socket. Both sides observe `wasClean === true` and `code === 1000`.
4. **Timeout guard**: If a half-open peer never echoes `0x8`, the initiator forces TCP teardown after a short deadline (e.g., 5 seconds) to avoid hanging sockets.

```python
import struct

def build_close_frame(code: int = 1000, reason: str = "shutdown") -> bytes:
    body = struct.pack("!H", code) + reason.encode("utf-8")[:123]
    # FIN=1, opcode=0x8 (0x88), MASK=0, payload_len=len(body)
    return struct.pack("!BB", 0x88, len(body)) + body

assert build_close_frame(1000, "") == b"\x88\x02\x03\xe8"
```

---

### Q14. Why can't HTTP/1.1 connection pooling reuse a WebSocket TCP connection for normal REST requests?

HTTP/1.1 keep-alive connection pooling assumes every request-response exchange strictly obeys HTTP syntax and framing boundaries (`Content-Length` or `Transfer-Encoding: chunked`) so the pool knows exactly where one response ends and the next idle request may begin.

When a server replies `HTTP/1.1 101 Switching Protocols`, that TCP connection **permanently leaves HTTP framing** and enters RFC 6455 binary framing:
- There are no longer HTTP status lines, headers, or request-response alternation guarantees.
- Either endpoint may emit unsolicited binary frames, Ping/Pong control frames, or fragmented messages at any microsecond.
- If an HTTP/1.1 client pool attempted to write `GET /api/profile HTTP/1.1\r\n...` onto that socket, the server's RFC 6455 parser would try to parse ASCII `'G'` (`0x47`: `FIN=0`, `RSV=100`, `opcode=0x7`) as a malformed frame and terminate the socket with `1002 Protocol Error`.

```text
Pooled HTTP/1.1 socket:  [GET /a][200 OK][GET /b][200 OK]  (reusable, half-duplex)
Upgraded WS socket:      [GET /ws][101] == [0x81..][0x82..][0x89..][0x8a..] (dedicated)
```

Furthermore, `Connection: Upgrade` is a **hop-by-hop** header that permanently binds the TCP socket to the application session state (authentication principal, room subscriptions, `permessage-deflate` sliding window, fragmentation buffer). Sharing that socket across unrelated REST calls would leak session state and destroy message ordering guarantees.

If you want normal REST requests and WebSocket streams to share one physical TCP connection, **HTTP/2 Extended CONNECT (RFC 8441)** solves this at the HTTP/2 multiplexing layer by assigning the WebSocket its own logical stream ID while REST calls run on separate stream IDs. Otherwise, HTTP REST calls and WebSockets always use separate sockets.

```http
# HTTP/2 Extended CONNECT (RFC 8441) keeps REST and WS on distinct streams
:method = CONNECT
:protocol = websocket
:scheme = https
:path = /ws/chat
```

---

### Q15. Explain the `126` and `127` extended payload length encoding in RFC 6455.

Because the primary payload length field in Byte 1 is only 7 bits wide, it can directly encode values `0` through `127`. RFC 6455 reserves the top two values (`126` and `127`) as sentinel markers indicating that an extended big-endian integer immediately follows Byte 1:

- **`0` .. `125`**: Actual length in bytes (0 extended bytes).
- **`126` (`0x7E`)**: Next **2 bytes** form an unsigned 16-bit big-endian integer (`!H`), covering `126` .. `65,535` bytes.
- **`127` (`0x7F`)**: Next **8 bytes** form a 64-bit big-endian unsigned integer (`!Q`) whose **most significant bit MUST be 0**, covering `65,536` .. `2^63 - 1` bytes.

RFC 6455 mandates **minimal encoding**: senders must use the smallest representation (e.g., encoding 100 bytes with `126` or encoding 500 bytes with `127` is a protocol violation).

```python
import struct

def pack_length(length: int) -> bytes:
    if length <= 125:
        return struct.pack("!B", length)          # 7-bit inline
    if length <= 65535:
        return struct.pack("!BH", 126, length)    # 126 + uint16 BE
    if length < (1 << 63):
        return struct.pack("!BQ", 127, length)    # 127 + uint63 BE (MSB=0)
    raise ValueError("Payload too large")

assert pack_length(5) == b"\x05"
assert pack_length(300) == b"\x7e\x01\x2c"
assert pack_length(70000) == b"\x7f\x00\x00\x00\x00\x00\x01\x11\x70"
```

Note that control frames (`0x8`, `0x9`, `0xA`) are never allowed to use `126` or `127` because RFC 6455 caps all control frame payloads at 125 bytes.
