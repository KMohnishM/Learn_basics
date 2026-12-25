# SSE and Streaming Patterns — Interview Q&A

---

### 1. Compare Server-Sent Events (SSE) vs WebSockets — when is SSE strictly better?

Server-Sent Events (SSE) is a unidirectional HTTP streaming standard (`text/event-stream`), while WebSockets (`RFC 6455`) upgrade HTTP into a full-duplex bidirectional binary framing protocol. Both keep a long-lived connection open so the server can push data with low latency, but they differ sharply in operational complexity and protocol semantics.

SSE is strictly better whenever **data flows mainly server -> client** and client actions are occasional mutations (live notifications, CI/CD logs, stock tickers, monitoring dashboards, LLM token streaming). You inherit standard HTTP/2 multiplexing, corporate proxy and CDN compatibility, browser-native automatic reconnection, and built-in `Last-Event-ID` resume without writing custom framing or heartbeat state machines.

| Feature | SSE | WebSockets |
| :--- | :--- | :--- |
| Direction | Server -> Client only | Bidirectional |
| Auto-reconnect + resume ID | Built-in (`EventSource`) | Manual |
| HTTP/2 multiplexing | Yes (many streams per TCP socket) | No (1 TCP socket per WS) |
| Binary frames | No (UTF-8 text only) | Yes |
| Firewall/Proxy traversal | Plain HTTP | Requires Upgrade support |

Example hybrid pattern for notifications or AI chat:
```text
GET  /api/events       -> SSE stream (server pushes updates, tokens, job logs)
POST /api/chat/prompt  -> Standard HTTP request (client submits input)
```
You only need WebSockets when the **client** must also stream high-frequency messages or raw binary frames over the same socket (collaborative canvases, multiplayer games, low-latency trading order entry).

---

### 2. Explain the `text/event-stream` wire format (`data:`, `event:`, `id:`, `retry:`, and `: comment`).

The `text/event-stream` format is a line-oriented UTF-8 text protocol where individual events are separated by a blank line (`\n\n`). Each line inside an event block follows `field: value`. If a single space immediately follows the colon, the parser strips exactly that one space and keeps any remaining spaces.

- **`data:`**: Carries the event payload. Multiple `data:` lines in a single event are concatenated with `\n`. If a block has no `data:` line, no DOM event is dispatched.
- **`event:`**: Names a custom event type (default is `"message"`). Clients listen with `es.addEventListener("trade", handler)` rather than `es.onmessage`.
- **`id:`**: Sets the client's `lastEventId`. Unlike `event:` and `data:`, the ID **persists** across subsequent events until replaced. Values containing a NUL byte (`\0`) are ignored.
- **`retry:`**: Sets the automatic reconnection delay in milliseconds. Must contain only ASCII digits (`0-9`); invalid values are ignored.
- **`: comment`**: Any line beginning with a colon is ignored by event listeners and is commonly used for `: keepalive\n\n` heartbeats.

```text
retry: 3000

: keepalive comment to keep proxies open

id: 105
event: build_log
data: Step 1: Compiling
data: Step 2: Tests passed

```
In the browser, `es.addEventListener("build_log", e => ...)` receives `e.lastEventId === "105"` and `e.data === "Step 1: Compiling\nStep 2: Tests passed"`. Any unknown field name is silently ignored for forward compatibility.

---

### 3. How does `Last-Event-ID` enable automatic gapless recovery on SSE reconnect?

When a server stamps events with monotonically increasing IDs (`id: 1`, `id: 2`, `id: 3`), the browser's `EventSource` stores the most recent valid ID internally as `lastEventId`. If the TCP connection drops because of a mobile handoff, load balancer timeout, or server restart, `EventSource` automatically transitions to `CONNECTING`, waits `retry` ms, reconnects to the exact same URL, and attaches the HTTP header `Last-Event-ID: 3`.

On the server, you read `Last-Event-ID`, replay every event after that cursor from a bounded store (an in-memory ring buffer, Redis Stream, or SQL table), and then transition seamlessly to live streaming:

```python
@app.get("/events")
async def events(request: Request):
    last_id = request.headers.get("last-event-id")

    async def generate():
        queue = bus.subscribe()          # 1. Subscribe FIRST to prevent race gaps
        sent = set()
        try:
            if last_id and last_id.isdigit():
                for ev in bus.replay_since(int(last_id)):
                    sent.add(ev["id"])
                    yield f"id: {ev['id']}\ndata: {json.dumps(ev['data'])}\n\n"
            while not await request.is_disconnected():
                ev = await queue.get()
                if ev["id"] in sent:     # 2. Deduplicate overlap between replay & live
                    continue
                yield f"id: {ev['id']}\ndata: {json.dumps(ev['data'])}\n\n"
        finally:
            bus.unsubscribe(queue)
```
Note two subtle rules: `Last-Event-ID` is only sent on automatic reconnects (not initial load), and if the client's ID is older than your retention window, send an `event: resync` telling the client to reload a fresh REST snapshot.

---

### 4. Why does opening multiple SSE tabs break an app on HTTP/1.1, and how does HTTP/2 fix it?

Under HTTP/1.1, browsers enforce a hard limit of **6 concurrent TCP connections per origin** (`scheme + host + port`), shared across **all open tabs** of that browser profile. Because an SSE stream keeps its HTTP response open indefinitely, every tab running `new EventSource("/events")` pins 1 of those 6 sockets permanently.

Once a user opens 6 tabs:
```text
HTTP/1.1 connection pool (origin: https://app.example.com)
  [1] Tab 1 GET /events  (OPEN FOREVER)
  [2] Tab 2 GET /events  (OPEN FOREVER)
  [3] Tab 3 GET /events  (OPEN FOREVER)
  [4] Tab 4 GET /events  (OPEN FOREVER)
  [5] Tab 5 GET /events  (OPEN FOREVER)
  [6] Tab 6 GET /events  (OPEN FOREVER)
  --> GET /api/profile   (QUEUED FOREVER - app appears frozen!)
```
Every REST call, image request, or 7th tab stalls until a tab closes. Legacy workarounds included sharding SSE to a dedicated subdomain (`events.example.com`) or sharing one `EventSource` across tabs via `SharedWorker` + `BroadcastChannel`.

**HTTP/2** fixes this with **stream multiplexing**: all requests and SSE streams share a **single TCP connection** as independent binary-framed streams. Servers advertise `SETTINGS_MAX_CONCURRENT_STREAMS` (typically 100–250+), so 20 open SSE tabs leave plenty of concurrent streams for REST API calls. Always verify `h2` is negotiated in production (and remember local plain-HTTP dev servers usually fall back to HTTP/1.1).

---

### 5. Why can't native browser `EventSource` send `Authorization: Bearer` headers or POST bodies, and how do you stream LLM responses with `fetch()` instead?

The W3C `EventSource` API was designed for simple `GET` subscriptions and only accepts two arguments: `new EventSource(url, { withCredentials })`. It has no API to set HTTP methods, request bodies, or arbitrary request headers such as `Authorization: Bearer <token>`. Putting long-lived JWTs into query strings (`?token=...`) leaks credentials into reverse-proxy logs, browser history, and `Referer` headers.

LLM endpoints require both a `POST` JSON body (prompt, model, temperature, messages array) and Bearer authentication. Instead of `EventSource`, you use `fetch()` with `response.body.pipeThrough(new TextDecoderStream())` and parse `\n\n`-delimited blocks manually (or use `@microsoft/fetch-event-source`):

```javascript
const res = await fetch("/v1/chat/stream", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Accept: "text/event-stream",
    Authorization: `Bearer ${token}`,
  },
  body: JSON.stringify({ prompt: "Explain SSE" }),
});
if (!res.ok) throw new Error(`HTTP ${res.status}`); // Also enables real status handling!

const reader = res.body.pipeThrough(new TextDecoderStream()).getReader();
let buffer = "";
while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  buffer += value.replace(/\r\n/g, "\n");
  const blocks = buffer.split("\n\n");
  buffer = blocks.pop() ?? "";
  for (const block of blocks) {
    const line = block.split("\n").find((l) => l.startsWith("data: "));
    if (line && line !== "data: [DONE]") console.log(JSON.parse(line.slice(6)));
  }
}
```
Bonus: `fetch()` also lets you inspect HTTP `401`/`429`/`503` status codes and `Retry-After` headers, which native `EventSource.onerror` hides.

---

### 6. What does `X-Accel-Buffering: no` do and why do SSE streams stall behind Nginx without it?

Nginx enables `proxy_buffering on` by default to free up slow upstream app workers quickly: it reads upstream responses into internal memory buffers (commonly 4 KB or 8 KB) and only forwards data to the client when a buffer fills or the upstream closes the response. That optimization is great for large JSON or HTML pages, and disastrous for SSE.

Because SSE messages are tiny (often 50–150 bytes each), an upstream server flushing tokens every 100 ms appears completely frozen in the browser for 10–60 seconds, then suddenly dumps dozens of events at once (or times out). Returning the response header `X-Accel-Buffering: no` tells Nginx to disable buffering for **that specific response** and flush every chunk immediately to the client without turning off buffering globally for normal REST APIs.

Pair the header with explicit Nginx location settings so timeouts and compression do not stall the stream either:
```nginx
location /events {
    proxy_pass http://backend;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_buffering off;
    proxy_cache off;
    gzip off;
    proxy_read_timeout 3600s;
}
```
Envoy, Cloudflare, and some API gateways have equivalent per-route buffering/compression toggles, so always test streaming end-to-end through your real ingress stack.

---

### 7. How do you detect when a client closes an SSE connection in FastAPI and Express to avoid leaking background tasks?

If you fail to clean up on disconnect, every refreshed browser tab leaves behind an orphaned queue, Redis subscription, database cursor, or `setInterval` timer until the server runs out of memory or file descriptors.

In **FastAPI**, combine `await request.is_disconnected()` inside your async loop with `try ... except asyncio.CancelledError ... finally` so cleanup runs both when polling catches a disconnect and when Starlette cancels the response generator mid-await:
```python
async def event_generator():
    queue = bus.subscribe()
    try:
        while True:
            if await request.is_disconnected():
                break
            try:
                event = await asyncio.wait_for(queue.get(), timeout=15)
                yield f"data: {json.dumps(event)}\n\n"
            except asyncio.TimeoutError:
                yield ": keepalive\n\n"
    except asyncio.CancelledError:
        pass
    finally:
        bus.unsubscribe(queue)  # Always runs
```
In **Express**, listen on `req.on("close", cleanup)` and `res.on("error", cleanup)` with an idempotent `cleaned` guard to clear the heartbeat interval and remove `res` from your subscriber `Set`:
```javascript
const heartbeat = setInterval(() => res.write(": keepalive\n\n"), 15_000);
let cleaned = false;
const cleanup = () => {
  if (cleaned) return;
  cleaned = true;
  clearInterval(heartbeat);
  clients.delete(res);
  if (!res.writableEnded) res.end();
};
req.on("close", cleanup);
res.on("error", cleanup);
```
Always remember that on TCP half-open drops (silent client crash with no FIN/RST), disconnect detection only fires once the server attempts a **write** — which is another reason periodic `: keepalive` heartbeats are critical.

---

### 8. Compare Spring MVC `SseEmitter` vs Spring WebFlux `Flux<ServerSentEvent<T>>`.

Both APIs emit `text/event-stream` responses, but they run on fundamentally different concurrency models:

- **Spring MVC `SseEmitter`**: Runs on Servlet async support (Tomcat/Jetty). You hold a collection of `SseEmitter` instances (typically `ConcurrentHashMap.newKeySet()`), push events imperatively via `emitter.send(...)`, and register `onCompletion`, `onTimeout`, and `onError` callbacks. A separate `ScheduledExecutorService` sends keepalive comments. Writing to a dropped socket throws `IOException`, which triggers removal. `SseEmitter` fits teams already on Spring MVC + JDBC and scales nicely when paired with Java 21 virtual threads.
- **Spring WebFlux `Flux<ServerSentEvent<T>>`**: Runs on Netty's non-blocking event loop using Project Reactor. Streams are declarative pipelines with built-in backpressure operators (`onBackpressureBuffer`, `onBackpressureDrop`), easy merging of heartbeats (`Flux.merge(events, Flux.interval(...))`), and automatic upstream teardown on `doOnCancel` / `doFinally` when a client disconnects.

```java
// WebFlux declarative stream with keepalive + backpressure
@GetMapping(path = "/events", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> stream() {
    Flux<ServerSentEvent<String>> ping = Flux.interval(Duration.ofSeconds(15))
            .map(i -> ServerSentEvent.<String>builder().comment("keepalive").build());
    return Flux.merge(sourceFlux.onBackpressureDrop(), ping)
            .doOnCancel(() -> log.info("Client disconnected"));
}
```
Choose `SseEmitter` for simpler imperative code inside existing MVC services; choose WebFlux when you expect tens of thousands of concurrent long-lived streams with strict memory budgets and reactive downstream clients (R2DBC, `WebClient`, reactive Redis).

---

### 9. Why should SSE servers emit periodic `: keepalive\n\n` comment lines?

SSE comment lines start with a colon (`:`) and are ignored by both native `EventSource` listeners and compliant `fetch()` SSE parsers, making them invisible to application logic while keeping active bytes flowing on the wire.

They solve three distinct production failures:
1. **Preventing proxy and load-balancer idle timeouts**: AWS ALB (default 60s), Nginx (`proxy_read_timeout 60s`), Cloudflare (100s), and corporate NAT firewalls silently tear down TCP connections that carry no traffic during an idle window. Sending `: keepalive\n\n` every 15–30 seconds resets those timers safely.
2. **Detecting zombie (half-open) clients**: If a mobile device enters a tunnel or crashes without sending a TCP `FIN`, the server never receives a disconnect notification until it writes to the socket and hits an `EPIPE` / `ConnectionResetError` / `IOException`. Periodic keepalives surface dead sockets quickly so timers and memory are reclaimed.
3. **Flushing stalled TCP/proxy states**: Confirming continuous liveness lets clients detect dead servers quickly if a custom watchdog monitors "time since last byte."

Example interval rule of thumb:
```text
heartbeat_interval = min(all_proxy_idle_timeouts) / 3
# e.g., AWS ALB 60s timeout -> emit ": keepalive\n\n" every 15s to 20s
```
Client-side liveness watchdog pattern (optional for `fetch()` SSE streams):
```javascript
let watchdog = setTimeout(() => controller.abort(), 45_000);
function resetWatchdog() {
  clearTimeout(watchdog);
  watchdog = setTimeout(() => controller.abort(), 45_000);
}
// Call resetWatchdog() on EVERY chunk read — including ": keepalive\n\n"!
```
Keep keepalive payloads minimal (`: \n\n` or `: keepalive\n\n`) so at 100k connections sending every 20 seconds you spend negligible bandwidth (~5k tiny writes/sec across the fleet). Avoid putting large JSON timestamps or sequence IDs in keepalives; they should never advance `Last-Event-ID`.

---

### 10. How do you parse multi-line JSON or text payloads safely in `fetch()` SSE streaming (chunk boundary splitting)?

`reader.read()` returns arbitrary TCP/OS chunks — **not** aligned to SSE event boundaries or UTF-8 code points. A single JSON event may arrive split across three reads, one read may contain four complete events plus half of a fifth, or a 4-byte UTF-8 character may split right across two chunks. Calling `JSON.parse()` directly on each read chunk immediately throws `SyntaxError`.

The safe algorithm has four steps:
1. Pipe the byte stream through `TextDecoderStream` (or use `decoder.decode(chunk, { stream: true })`) to buffer partial multibyte UTF-8 sequences.
2. Normalize line endings (`\r\n` and `\r` -> `\n`) and append to a persistent `buffer` string.
3. Split on `\n\n` and call `pop()` to **retain the trailing incomplete block** in `buffer` until more bytes arrive.
4. Within each complete event block, collect **all** `data:` lines (stripping at most one leading space after `:`) and join them with `\n` before parsing.

```javascript
let buffer = "";
while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  buffer += value.replace(/\r\n/g, "\n").replace(/\r/g, "\n");
  const events = buffer.split("\n\n");
  buffer = events.pop() ?? ""; // Incomplete tail stays buffered for next read

  for (const raw of events) {
    const dataLines = [];
    for (const line of raw.split("\n")) {
      if (line.startsWith(":")) continue;
      if (line.startsWith("data:")) {
        const val = line.slice(5);
        dataLines.push(val.startsWith(" ") ? val.slice(1) : val);
      }
    }
    if (dataLines.length > 0) handlePayload(dataLines.join("\n"));
  }
}
```
This handles split events, batched events, CRLF servers, multi-line payloads, comments, and multibyte characters cleanly.

---

### 11. How do you cancel an in-flight LLM SSE stream from the browser using `AbortController`?

Pass an `AbortController`'s `signal` directly into `fetch()`. When the user clicks "Stop Generating", submits a new prompt, or unmounts the React component, calling `controller.abort()` immediately cancels the HTTP response stream, closes/resets the underlying stream on HTTP/2 (sending an `RST_STREAM` frame without tearing down the shared TCP connection), and rejects the pending `reader.read()` with an `AbortError`.

```javascript
const controller = new AbortController();

async function runPrompt(prompt) {
  try {
    const res = await fetch("/v1/chat/stream", {
      method: "POST",
      headers: { "Content-Type": "application/json", Authorization: `Bearer ${token}` },
      body: JSON.stringify({ prompt }),
      signal: controller.signal,
    });
    const reader = res.body.pipeThrough(new TextDecoderStream()).getReader();
    while (true) {
      const { value, done } = await reader.read();
      if (done) break;
      renderChunk(value);
    }
  } catch (err) {
    if (err.name === "AbortError") return; // Expected cancellation, not a failure
    showError(err);
  }
}

stopButton.onclick = () => controller.abort();
```
On the backend, watch `request.is_disconnected()` (FastAPI) or `req.on("close")` (Express) and cancel the upstream OpenAI/Anthropic request immediately so you stop paying for unused tokens and release GPU capacity.

---

### 12. What happens if you forget `Cache-Control: no-cache` or use gzip compression with SSE?

Forgetting `Cache-Control: no-cache, no-transform` lets browsers, corporate proxies, or CDNs treat the response as cacheable or transformable. Depending on intermediary behavior, a client may serve stale cached chunks, coalesce multiple users' private streams, or buffer until a completion length is known before delivering bytes. In production CDNs, missing `no-transform` also allows the edge to re-apply automatic gzip or brotli compression even if your origin turned it off.

Turning on **gzip or brotli** compression for `text/event-stream` causes severe latency stalls: streaming compressors buffer input in an internal window (often 16–32 KB) to build Huffman trees and find repeated substrings. A stream sending 60-byte tokens every 100 ms gets stuck silently inside the compressor buffer until thousands of bytes accumulate or the stream ends.

Fix both explicitly:
```http
Content-Type: text/event-stream; charset=utf-8
Cache-Control: no-cache, no-transform
X-Accel-Buffering: no
```
And in Express / Nginx / Envoy, explicitly exclude `text/event-stream` from compression middleware:
```javascript
app.use(compression({
  filter: (req, res) =>
    !String(res.getHeader("Content-Type") || "").includes("text/event-stream")
    && compression.filter(req, res),
}));
```
Verify with `curl -N -i -H "Accept-Encoding: gzip"` and confirm there is no `Content-Encoding: gzip` header in the response.

---

### 13. How does `retry:` in an SSE stream control client reconnection behavior?

The `retry:` field tells `EventSource` how many milliseconds to wait before attempting to reconnect after a dropped connection. Most browsers default to roughly 3000 ms if the server never sends a `retry:` line.

Spec rules:
- The value must consist **strictly of ASCII digits (`0-9`)**. `retry: 3s`, `retry: 2.5`, or `retry: -1` are silently ignored.
- Once received, the value **persists** for the entire lifetime of that `EventSource` instance until another valid `retry:` line overrides it.
- You can send `retry:` by itself with no `data:` line; the browser updates its reconnect timer without dispatching a `message` event:
```text
retry: 5000

```
Dynamic control use case (de-synchronizing a fleet during maintenance or restart):
```python
import random

async def event_stream():
    # Randomize retry per connection so a restart doesn't cause a reconnect spike
    jitter_ms = random.randint(3000, 8000)
    yield f"retry: {jitter_ms}\n\n"
    # During planned maintenance, raise delay before draining:
    if draining:
        yield "retry: 30000\n\n"
        return
```
Note the limitation: `retry:` is a **fixed** interval (no built-in exponential backoff in native `EventSource`). If 100,000 clients all receive `retry: 3000` and the server restarts, they reconnect in a synchronized wave every 3 seconds. Randomizing `retry:` per client mitigates the first burst, while `fetch()` + exponential backoff with full jitter handles sustained outages far better.

---

### 14. Can SSE send binary data directly? What are the workarounds?

No. By W3C specification, `text/event-stream` streams **must** be valid UTF-8 text. Raw arbitrary binary bytes (PNG images, protobuf packets, audio frames, compressed arrays) contain byte sequences that are invalid UTF-8 and also accidentally include `0x0A` (`\n`) or `0x0D` (`\r`), which would corrupt SSE line framing.

Three practical workarounds exist:
1. **Base64 inside JSON or `data:`**: Encode binary payloads on the server and decode on the client. Simple and works everywhere, at the cost of **~33% bandwidth overhead** plus encode/decode CPU:
```text
event: thumbnail
data: {"id":"img_9","mime":"image/webp","b64":"UklGRh4AAABXRUJQ..."}

```
```javascript
es.addEventListener("thumbnail", (e) => {
  const { b64 } = JSON.parse(e.data);
  const bytes = Uint8Array.from(atob(b64), (c) => c.charCodeAt(0));
  renderImage(bytes);
});
```
2. **Send a signed URL / reference pointer**: Push small metadata over SSE (`{"asset_url":"/blobs/img_9.webp"}`) and let the client fetch the raw binary over normal HTTP/2 (gains CDN caching and zero base64 bloat).
3. **Switch transport**: If you stream high-frequency or large raw binary payloads continuously (audio, video, dense protobuf telemetry), use **WebSockets** (binary `ArrayBuffer` frames), **HTTP `fetch()` raw `ReadableStream`** (not `text/event-stream`), or **WebRTC** instead.

---

### 15. How do you handle backpressure in an SSE server when a client reads slowly?

Because SSE writes over TCP, a slow client (congested cellular link, suspended laptop tab, or stuck UI thread) stops sending TCP ACKs, fills its receive window, and causes the server's kernel socket send buffer to fill up. If the server keeps pushing events into an unbounded in-memory queue per client, memory balloons until the process crashes with OOM.

Apply three defenses in layers:
1. **Bounded per-client queues (async push)**: In Python/Java/Go, cap every subscriber queue (e.g., `asyncio.Queue(maxsize=100)`). When full, apply a domain-appropriate policy: **coalesce/overwrite latest** (ideal for stock prices or progress bars), **drop oldest**, or **disconnect** the slow client and let it catch up via `Last-Event-ID` on reconnect.
```python
if queue.full():
    try:
        queue.get_nowait()  # Drop oldest stale tick
    except asyncio.QueueEmpty:
        pass
queue.put_nowait(record)
```
2. **Respect write return value in Node.js**: When `res.write(chunk)` returns `false`, the internal stream buffer crossed `highWaterMark`. Stop feeding that client until `res.once("drain", ...)` fires, or disconnect if `res.writableLength` exceeds a hard cap (e.g., 1 MB).
3. **Reactive backpressure in WebFlux**: Use `onBackpressureLatest()` or `onBackpressureDrop()` for ephemeral telemetry streams, or bounded `onBackpressureBuffer(1024, BufferOverflowStrategy.DROP_OLDEST)`.

Never let one stalled subscriber block broadcast loops for healthy subscribers.
