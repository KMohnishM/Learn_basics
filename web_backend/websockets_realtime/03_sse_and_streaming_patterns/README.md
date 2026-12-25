# Server-Sent Events (SSE) and Streaming Patterns

Server-Sent Events (SSE) is a W3C standard (`EventSource` API, defined in the HTML Living Standard) for pushing continuous, unidirectional text streams from an HTTP server to a client over a single long-lived HTTP connection. Unlike WebSockets, which negotiate a protocol upgrade onto a custom bidirectional framing layer, SSE runs entirely inside standard HTTP semantics with MIME type `text/event-stream`.

This module covers the theory and wire protocol of SSE, automatic reconnection semantics, HTTP/1.1 versus HTTP/2 multiplexing behavior, production-ready server implementations in Python (FastAPI), Node.js (Express), Java (Spring Boot), and Redis, and modern LLM token streaming patterns using `fetch()` and `AbortController`.

---

## Table of Contents

1. [Server-Sent Events (SSE) Deep Dive](#1-server-sent-events-sse-deep-dive)
2. [The `text/event-stream` Wire Protocol](#2-the-textevent-stream-wire-protocol)
3. [Automatic Reconnection and `Last-Event-ID`](#3-automatic-reconnection-and-last-event-id)
4. [HTTP/1.1 vs HTTP/2 with SSE](#4-http11-vs-http2-with-sse)
5. [Runnable SSE Servers](#5-runnable-sse-servers)
   - [Python (FastAPI)](#51-python-fastapi)
   - [Node.js (Express)](#52-nodejs-express)
   - [Java (Spring Boot): SseEmitter vs WebFlux](#53-java-spring-boot-sseemitter-vs-webflux)
   - [Scaling SSE Fan-Out with Redis](#54-scaling-sse-fan-out-with-redis)
6. [LLM and AI Token Streaming Pattern](#6-llm-and-ai-token-streaming-pattern)
   - [OpenAI and Anthropic SSE Formats](#61-openai-and-anthropic-sse-formats)
   - [FastAPI LLM Streaming Endpoint](#62-fastapi-llm-streaming-endpoint)
   - [Browser Consumer with `fetch()`, `TextDecoderStream`, and `AbortController`](#63-browser-consumer-with-fetch-textdecoderstream-and-abortcontroller)
   - [Using `@microsoft/fetch-event-source`](#64-using-microsoftfetch-event-source)
7. [Production Pitfalls and Checklist](#7-production-pitfalls-and-checklist)

---

## 1. Server-Sent Events (SSE) Deep Dive

### Why Choose SSE Over WebSockets?

Real-time engineers often default to WebSockets for every streaming feature. In practice, a large fraction of real-time traffic is **strictly unidirectional** (server to client), while client-to-server actions are infrequent HTTP mutations (`POST /messages`, `POST /orders`, `DELETE /jobs/{id}`).

Consider these workloads:

- **Live activity feeds and notifications**: New likes, mentions, workflow status transitions, order tracking updates.
- **Financial tickers and observability dashboards**: Read-only price ticks, metrics snapshots, server-pushed alerts.
- **CI/CD build logs and deployment output**: Append-only line streams tied to a job ID.
- **LLM and AI token streaming**: Client sends one `POST` prompt; server streams hundreds or thousands of incremental tokens back over a few seconds.

In all of these scenarios, WebSockets introduce unnecessary operational and protocol overhead:

| Dimension | Server-Sent Events (SSE) | WebSockets (`ws://` / `wss://`) |
| :--- | :--- | :--- |
| **Direction** | Unidirectional (server -> client) | Full-duplex bidirectional (client <-> server) |
| **Transport Protocol** | Plain HTTP/1.1, HTTP/2, or HTTP/3 | HTTP `101 Switching Protocols` upgrade, then RFC 6455 binary framing |
| **Data Encoding** | UTF-8 text (`text/event-stream`) | UTF-8 text and raw binary frames |
| **Browser Auto-Reconnect** | Built into `EventSource` with `Last-Event-ID` | Manual (must implement backoff, jitter, and resume IDs) |
| **Proxy / Firewall Traversal** | Works through standard HTTP L7 proxies, CDNs, and corporate gateways | Often requires explicit `Upgrade` / `Connection` config and idle-timeout tuning |
| **Multiplexing** | Native over HTTP/2 (single TCP connection for many streams + REST) | One dedicated TCP connection per socket |
| **Authentication** | Cookies work on `EventSource`; Bearer headers work via `fetch()` | Cookies on handshake or query-param token (browsers forbid custom WS headers) |
| **Client-to-Server Traffic** | Separate HTTP requests (`POST`/`PUT`) | Same socket (low per-message framing overhead) |
| **Best Fit** | Dashboards, logs, alerts, stock tickers, LLM responses | Collaborative editors, multiplayer games, chat with high-frequency typing/cursors, audio/video signaling |

### High-Level Architecture

```text
Browser / Client                          Edge Proxy (Nginx / ALB)               App Server
----------------                          ------------------------               ----------
                                          (buffering disabled)
GET /events HTTP/2          ----------->  Forward HTTP stream      ----------->  Hold response open
Accept: text/event-stream                                                        Subscribe to feed
Last-Event-ID: 41                                                                (Redis / Kafka / Queue)

                            <-----------  200 OK                   <-----------  Flush headers
                                          Content-Type: text/event-stream
                                          Cache-Control: no-cache
                                          X-Accel-Buffering: no

on('price', e => ...)       <-----------  id: 42                   <-----------  Push event 42
                                          event: price
                                          data: {"sym":"AAPL","px":191.42}
                                          \n\n

(silent 15s interval)       <-----------  : keepalive\n\n          <-----------  Reset proxy idle timer

Client triggers action:
POST /orders HTTP/2         ----------->  Same TCP conn (HTTP/2)   ----------->  Normal REST handler
```

### When SSE Is *Not* the Right Tool

Do not force SSE onto bidirectional low-latency protocols:

1. **Sub-50ms high-frequency client input** (mouse cursors in Figma-like apps, FPS game state, live audio chunks). Sending a new HTTP request header block per tick wastes bandwidth and adds request-routing latency, even over HTTP/2.
2. **Heavy raw binary streams** (compressed audio, protobuf telemetry at high PPS, video segments). SSE mandates UTF-8 text; base64-encoding binary data adds ~33% wire overhead plus encode/decode CPU cost.
3. **Pure peer-to-peer media**: Use WebRTC data channels or media tracks instead.

---

## 2. The `text/event-stream` Wire Protocol

SSE is intentionally minimal and human-readable, making it easy to debug with `curl -N`. Every byte on the stream MUST be valid UTF-8. Line endings may be `\n`, `\r\n`, or `\r` (canonical servers emit `\n`). If a response begins with a UTF-8 Byte Order Mark (`0xEF 0xBB 0xBF`), conformant clients strip it once at the start of the stream.

### Required HTTP Response Headers

```http
HTTP/1.1 200 OK
Content-Type: text/event-stream; charset=utf-8
Cache-Control: no-cache, no-transform
Connection: keep-alive
X-Accel-Buffering: no
```

Header breakdown:

- **`Content-Type: text/event-stream`**: Mandatory. Browsers reject an `EventSource` response (firing an error and aborting) if the MIME type does not match `text/event-stream`. Adding `; charset=utf-8` makes encoding explicit to strict proxies.
- **`Cache-Control: no-cache, no-transform`**: Prevents browsers, CDNs, and reverse proxies from storing or buffering the stream as a cacheable document. `no-transform` instructs intermediaries (such as CDNs and corporate proxies) not to alter the body, e.g., by applying gzip compression or stripping whitespace.
- **`Connection: keep-alive`**: Valid on HTTP/1.1 to keep the TCP connection open. **Note for HTTP/2**: The HTTP/2 specification (RFC 9113) forbids hop-by-hop headers like `Connection: keep-alive`; reverse proxies and ASGI/WSGI servers running HTTP/2 strip it or reject it if emitted blindly by application code. Set it only when serving HTTP/1.1 or let your proxy/server manage it.
- **`X-Accel-Buffering: no`**: Critical behind **Nginx**. By default, Nginx buffers upstream responses in memory (`proxy_buffering on`) until a buffer fills (commonly 4 KB or 8 KB) before flushing bytes to the client. Because individual SSE messages are often 50–200 bytes, users see nothing for minutes and then receive a burst all at once. Setting `X-Accel-Buffering: no` disables buffering for that specific response without turning buffering off globally across REST APIs.

### Nginx Configuration for SSE

Even with `X-Accel-Buffering: no`, Nginx defaults `proxy_read_timeout` to `60s`. A quiet stream without heartbeats will be killed every minute:

```nginx
location /events {
    proxy_pass http://app_backend;
    proxy_http_version 1.1;
    proxy_set_header Connection "";

    # Disable response and request buffering for real-time flushing
    proxy_buffering off;
    proxy_cache off;
    chunked_transfer_encoding on;

    # Keep idle streams alive longer than your heartbeat interval
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;

    # Do not gzip small incremental chunks (gzip buffers to build Huffman tables)
    gzip off;
}
```

### Wire Format Fields

Each SSE stream consists of blocks (events) separated by a **blank line** (`\n\n`). Each line inside a block has the form `field: value` (or just `field`). If a single space follows the colon, the parser strips **exactly one** leading space; any additional spaces are preserved as part of the value.

| Field | Purpose | Default / Persistence | Parsing Rules |
| :--- | :--- | :--- | :--- |
| `data:` | Event payload | Reset after each dispatch (`\n\n`) | Multiple `data:` lines in one event are joined with `\n`. If no `data:` line was present when `\n\n` arrives, no event is dispatched. |
| `event:` | Custom event type name | Defaults to `"message"` if omitted; reset after dispatch | Dispatched to `es.addEventListener("<name>", fn)` instead of `es.onmessage`. |
| `id:` | Last event identifier | **Persists** across subsequent events until overwritten | Sent back as HTTP header `Last-Event-ID` on automatic reconnect. Ignored if it contains a NUL byte (`\0`). Empty `id:` clears the stored ID. |
| `retry:` | Reconnection delay (ms) | Browser default (~3000 ms in most browsers) | Must contain **only ASCII digits** (`0-9`). Any non-digit character causes the entire `retry:` line to be ignored. Persists for the connection lifetime. |
| `: ...` | Comment line | Ignored by event dispatch | Lines starting with `:` are skipped by parsers. Used for `: keepalive\n\n` heartbeats or server diagnostics. |
| *(unknown)* | Unknown field name | Ignored | Per spec, clients silently ignore unrecognized fields for forward compatibility. |

### Concrete Wire Examples

#### Simple default event (`message`)
```text
data: hello world

```
Triggers `eventSource.onmessage` with `event.data === "hello world"`.

#### Multi-line `data:` payload
```text
id: 101
event: log
data: Step 1: Compiling source
data: Step 2: Running tests
data:  (indented by 1 preserved space)

```
Notice the third `data:` line has **two** spaces after `:`. The parser strips only the first space, joins the three lines with `\n`, and delivers:

```text
Step 1: Compiling source
Step 2: Running tests
 (indented by 1 preserved space)
```

Because `\n\n` terminates an event, raw newlines inside user data (such as multi-line logs or markdown) **must** either be encoded (e.g., JSON with `\\n`) or split into multiple `data:` lines. Failing to escape a blank line breaks framing and splits one payload into two corrupted events.

#### Setting reconnect interval, heartbeat, and custom JSON event
```text
retry: 5000

: keepalive

id: 42
event: trade
data: {"symbol":"BTC-USD","price":94210.50,"qty":0.15}

id: 43
event: trade
data: {"symbol":"BTC-USD","price":94211.00,"qty":0.04}

```

#### Inspecting an SSE stream from the terminal
Always pass `-N` (`--no-buffer`) to `curl` so output flushes immediately:

```bash
curl -N -H "Accept: text/event-stream" -H "Last-Event-ID: 41" http://localhost:8000/events
```

### Why Gzip/Brotli Breaks Streaming

Standard HTTP compression (`gzip`, `br`) accumulates bytes in an internal sliding window to achieve good compression ratios. Flushing every single 40-byte token defeats compression and, worse, most middleware forgets to call `flush()` on the compressor (`Z_SYNC_FLUSH`). The result is a silent browser spinner until the buffer fills or the server closes the stream. Always disable compression on SSE routes (`gzip off;` in Nginx, exclude `text/event-stream` in Express `compression` middleware filter, and send `Cache-Control: no-transform`).

---

## 3. Automatic Reconnection and `Last-Event-ID`

One of SSE's strongest features is built-in connection recovery defined directly in the W3C specification.

### `EventSource` State Machine

```text
  new EventSource(url)
          |
          v
    CONNECTING (0)  <-----------------------------------+
          |                                             |
   200 OK & text/event-stream               Network drop / EOF / 5xx
          |                                 (wait `retry` ms; send
          v                                  Last-Event-ID header)
      OPEN (1)  ----------------------------------------+
          |
   es.close() OR HTTP 204 / non-200 non-retryable error
          |
          v
     CLOSED (2)
```

Exact reconnection sequence:

1. Server sends events stamped with monotonically increasing IDs (`id: 1`, `id: 2`, `id: 3`).
2. Browser updates its internal `lastEventId` buffer whenever an event carrying a valid `id:` field is received.
3. TCP drops (Wi-Fi switch, deploy restart, load balancer idle timeout).
4. `EventSource` transitions `readyState` to `CONNECTING (0)`, waits `retry` milliseconds (typically 3000 ms if the server never sent `retry:`), and automatically opens a new `GET` request to the same URL.
5. The browser automatically attaches the HTTP header:
   ```http
   Last-Event-ID: 3
   ```
   (Note: `EventSource` sends `Last-Event-ID` only on automatic reconnects, not on the initial page load.)
6. The server reads `Last-Event-ID`, replays events `4, 5, ...` from its replay buffer (e.g., an in-memory ring buffer, Redis Stream, or database table), and then seamlessly switches to live streaming without losing a single message.

```text
Client                    Server (Ring Buffer: [1, 2, 3, 4, 5])
  |  GET /events                 |
  |----------------------------->|
  |  id: 1 / data: A             |
  |<-----------------------------|
  |  id: 2 / data: B             |
  |<-----------------------------|
  |  id: 3 / data: C             |
  |<-----------------------------|
  |         X (TCP drop)         |
  |                              |  (Server emits 4:D, 5:E while client offline)
  |  (waits retry: 2000ms)       |
  |  GET /events                 |
  |  Last-Event-ID: 3            |
  |----------------------------->|  Replay > 3 -> [4, 5]
  |  id: 4 / data: D             |
  |<-----------------------------|
  |  id: 5 / data: E             |
  |<-----------------------------|
  |  id: 6 / data: F (live)      |
  |<-----------------------------|
```

### Handling Expired Event IDs

If a client was offline longer than your replay buffer retention (for example, buffer holds the last 1,000 events and client asks for `Last-Event-ID: 5` when the oldest retained event is `1200`), emit an explicit `event: resync` telling the client to fetch a fresh full snapshot via REST:

```text
event: resync
data: {"reason":"cursor_expired","oldest_available_id":1200}

```

And to tell the browser to stop reconnecting permanently (for example, a finished CI/CD build log), return **HTTP `204 No Content`** on reconnect, or emit a custom `event: done` and have the client call `es.close()`.

### Limitations of Native Browser `EventSource`

Despite its elegance, native `EventSource` has four major API limitations:

1. **HTTP `GET` only**: You cannot send a `POST` request body (required by LLM prompt endpoints, complex search filters, or GraphQL subscriptions).
2. **No custom request headers**: You cannot attach `Authorization: Bearer <jwt>`, `X-API-Key`, or `X-Trace-Id`. (Workarounds for native `EventSource` include `HttpOnly` `SameSite` session cookies via `{ withCredentials: true }`, or exchanging a JWT for a single-use short-lived URL token: `/events?ticket=<opaque-30s-token>` — never put long-lived JWTs in query strings where proxy logs record them.)
3. **Opaque error handling**: The `onerror` event provides no HTTP status code (`401` vs `429` vs `503`), no response headers (`Retry-After`), and no error body.
4. **Fixed reconnection policy**: No built-in exponential backoff or jitter (server-controlled fixed `retry:` only — risking reconnection storms after deploys).

**Solution**: Use `fetch()` with `ReadableStream` (or a small library such as `@microsoft/fetch-event-source`), demonstrated in Section 6.

---

## 4. HTTP/1.1 vs HTTP/2 with SSE

This is the single most common production outage caused by deploying SSE without understanding browser connection pools.

### The HTTP/1.1 6-Connection-Per-Origin Limit

Major browsers (Chrome, Firefox, Safari) cap concurrent HTTP/1.1 TCP connections to **6 per origin** (`scheme + host + port`). Because an SSE response never terminates, **every open browser tab consumes 1 of those 6 slots indefinitely**:

```text
Browser (HTTP/1.1 to https://app.example.com) -- MAX 6 TCP sockets total
------------------------------------------------------------------------
Tab 1: GET /events (SSE)  --> [Slot 1: BLOCKED FOREVER]
Tab 2: GET /events (SSE)  --> [Slot 2: BLOCKED FOREVER]
Tab 3: GET /events (SSE)  --> [Slot 3: BLOCKED FOREVER]
Tab 4: GET /events (SSE)  --> [Slot 4: BLOCKED FOREVER]
Tab 5: GET /events (SSE)  --> [Slot 5: BLOCKED FOREVER]
Tab 6: GET /events (SSE)  --> [Slot 6: BLOCKED FOREVER]

Tab 1: fetch('/api/user') --> [QUEUED INDEFINITELY - APP FREEZES!]
Tab 7: GET /events (SSE)  --> [QUEUED INDEFINITELY!]
```

Notice that this limit is **per origin across all tabs of the same browser profile**, not per tab. A user opening six tabs of your SaaS dashboard completely starves every API call, image load, and CSS fetch on that domain until they close a tab.

Legacy HTTP/1.1 workarounds:
- **Subdomain sharding**: Serve SSE from `events.example.com` while REST lives on `api.example.com` (still breaks once a user opens 6 tabs to `events.example.com`).
- **`SharedWorker` / `BroadcastChannel`**: Elect one tab to hold the single SSE connection and broadcast received events to sibling tabs (adds leader-election complexity; Safari historically had uneven `SharedWorker` support).
- **WebSockets**: Do not count toward the 6-connection HTTP/1.1 pool (browsers allow far more concurrent WebSocket connections per domain).

### HTTP/2 Stream Multiplexing

HTTP/2 eliminates the 6-connection bottleneck entirely by multiplexing many logical **streams** over a **single TCP connection** using binary framing:

```text
Browser (HTTP/2 to https://app.example.com) -- 1 TCP socket, 100+ streams
-------------------------------------------------------------------------
  +---> Stream 1  : GET /events (Tab 1 SSE)
  +---> Stream 3  : GET /events (Tab 2 SSE)
  +---> Stream 5  : GET /events (Tab 3 SSE)
  +---> Stream 7  : GET /events (Tab 4 SSE)
  +---> Stream 9  : GET /events (Tab 5 SSE)
  +---> Stream 11 : GET /events (Tab 6 SSE)
  +---> Stream 13 : GET /api/user (REST - completes immediately!)
  +---> Stream 15 : POST /orders  (REST - completes immediately!)
```

Key HTTP/2 details for SSE:

- **`SETTINGS_MAX_CONCURRENT_STREAMS`**: Servers advertise how many concurrent streams one TCP connection may open (Nginx default is `128`, Go `net/http` default is `250`, browsers request at least `100`). Even 50 open SSE tabs leave ample headroom for REST calls over one socket.
- **TLS / ALPN required in browsers**: Browsers only negotiate HTTP/2 over HTTPS (`h2` via TLS ALPN). On `http://localhost` during local development, your browser almost certainly falls back to **HTTP/1.1** — which is why developers frequently hit the 6-tab bug in dev or in staging environments that terminate HTTP/2 incorrectly!
- **Header compression (HPACK)**: Repeated requests (`POST /orders`) share compressed header tables.
- **TCP head-of-line (HOL) blocking caveat**: Because all HTTP/2 streams share one TCP connection, a single lost packet stalls delivery of every multiplexed stream until TCP retransmits it. HTTP/3 (QUIC over UDP) removes transport-level HOL blocking across independent streams.
- **Server-side connection/memory check**: Multiplexing saves TCP sockets at the browser/edge, but your upstream application server (e.g., Gunicorn behind Nginx) may still speak HTTP/1.1 to the proxy — meaning each open SSE stream still occupies one upstream worker slot if you use synchronous WSGI workers! Always use an **async/non-blocking server** (Uvicorn/FastAPI, Node.js, Spring WebFlux, Go `net/http`) or dedicated virtual threads.

---

## 5. Runnable SSE Servers

Every server below demonstrates four production essentials:
1. Exact `text/event-stream` headers (including `X-Accel-Buffering: no`).
2. Periodic `: keepalive\n\n` comments to prevent idle timeouts in load balancers and proxies.
3. Explicit client-disconnect detection so background tasks, queues, and timers never leak.
4. `Last-Event-ID` event replay from a bounded ring buffer.

### 5.1 Python (FastAPI)

Install dependencies:
```bash
pip install fastapi uvicorn
```

Save as `sse_server.py` and run with `uvicorn sse_server:app --host 0.0.0.0 --port 8000`:

```python
import asyncio
import json
import time
from collections import deque
from contextlib import asynccontextmanager
from typing import AsyncGenerator, Deque, Dict, List, Set

from fastapi import FastAPI, Request
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import JSONResponse, StreamingResponse
from pydantic import BaseModel

KEEPALIVE_INTERVAL_SECONDS = 15
REPLAY_BUFFER_SIZE = 500


class EventBus:
    """In-memory pub/sub bus with a bounded ring buffer for Last-Event-ID replay."""

    def __init__(self, max_history: int = REPLAY_BUFFER_SIZE) -> None:
        self._seq: int = 0
        self._history: Deque[Dict] = deque(maxlen=max_history)
        self._subscribers: Set[asyncio.Queue] = set()

    def publish(self, event_type: str, payload: Dict) -> Dict:
        self._seq += 1
        record = {
            "id": self._seq,
            "event": event_type,
            "data": payload,
            "ts": time.time(),
        }
        self._history.append(record)
        for queue in list(self._subscribers):
            if queue.full():
                # Drop oldest unread item for a slow consumer instead of OOMing
                try:
                    queue.get_nowait()
                except asyncio.QueueEmpty:
                    pass
            queue.put_nowait(record)
        return record

    def replay_since(self, last_event_id: int) -> tuple[List[Dict], bool]:
        if not self._history:
            return [], False
        oldest_id = self._history[0]["id"]
        gap_detected = last_event_id < oldest_id - 1
        missed = [ev for ev in self._history if ev["id"] > last_event_id]
        return missed, gap_detected

    def subscribe(self) -> asyncio.Queue:
        queue: asyncio.Queue = asyncio.Queue(maxsize=100)
        self._subscribers.add(queue)
        return queue

    def unsubscribe(self, queue: asyncio.Queue) -> None:
        self._subscribers.discard(queue)


def format_sse(
    data: str | Dict,
    event: str | None = None,
    event_id: int | str | None = None,
    retry_ms: int | None = None,
) -> str:
    """Format an SSE event block according to the text/event-stream spec."""
    lines: List[str] = []
    if retry_ms is not None:
        lines.append(f"retry: {retry_ms}")
    if event_id is not None:
        lines.append(f"id: {event_id}")
    if event is not None:
        lines.append(f"event: {event}")

    raw_data = json.dumps(data) if isinstance(data, dict) else str(data)
    for line in raw_data.splitlines() or [""]:
        lines.append(f"data: {line}")

    return "\n".join(lines) + "\n\n"


bus = EventBus()


async def demo_ticker() -> None:
    """Emit a synthetic event every 2 seconds so you can test with curl immediately."""
    count = 0
    while True:
        await asyncio.sleep(2)
        count += 1
        bus.publish("ticker", {"tick": count, "server_time": round(time.time(), 2)})


@asynccontextmanager
async def lifespan(_app: FastAPI):
    task = asyncio.create_task(demo_ticker())
    try:
        yield
    finally:
        task.cancel()
        try:
            await task
        except asyncio.CancelledError:
            pass


app = FastAPI(title="FastAPI SSE Demo", lifespan=lifespan)
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Lock down in production
    allow_methods=["GET", "POST"],
    allow_headers=["Authorization", "Content-Type", "Last-Event-ID"],
)


class PublishBody(BaseModel):
    event: str = "message"
    data: Dict


@app.post("/publish")
async def publish_event(body: PublishBody):
    record = bus.publish(body.event, body.data)
    return JSONResponse({"published": record})


@app.get("/events")
async def sse_events(request: Request) -> StreamingResponse:
    last_id_header = request.headers.get("last-event-id")

    async def event_generator() -> AsyncGenerator[str, None]:
        # Subscribe BEFORE reading history so we do not miss events emitted in between
        queue = bus.subscribe()
        sent_ids: Set[int] = set()
        try:
            # Configure browser reconnect delay to 3 seconds
            yield "retry: 3000\n\n"

            # Replay missed events if reconnecting with Last-Event-ID
            if last_id_header and last_id_header.isdigit():
                missed, gap = bus.replay_since(int(last_id_header))
                if gap:
                    oldest = bus._history[0]["id"] if bus._history else 0
                    yield format_sse(
                        {"reason": "cursor_expired", "oldest_id": oldest},
                        event="resync",
                    )
                for ev in missed:
                    sent_ids.add(ev["id"])
                    yield format_sse(ev["data"], event=ev["event"], event_id=ev["id"])

            # Live stream loop with periodic keepalive and disconnect checks
            while True:
                if await request.is_disconnected():
                    break

                try:
                    ev = await asyncio.wait_for(
                        queue.get(), timeout=KEEPALIVE_INTERVAL_SECONDS
                    )
                except asyncio.TimeoutError:
                    # Comment line resets proxy idle timers without firing JS listeners
                    yield ": keepalive\n\n"
                    continue

                if ev["id"] in sent_ids:
                    # Deduplicate events already sent during replay
                    sent_ids.discard(ev["id"])
                    continue

                yield format_sse(ev["data"], event=ev["event"], event_id=ev["id"])

        except asyncio.CancelledError:
            # Triggered by Uvicorn/Starlette when client disconnects mid-stream
            pass
        finally:
            bus.unsubscribe(queue)

    headers = {
        "Cache-Control": "no-cache, no-transform",
        "X-Accel-Buffering": "no",
        # Note: omit "Connection: keep-alive" if serving HTTP/2 directly from ASGI server
    }
    return StreamingResponse(
        event_generator(),
        media_type="text/event-stream",
        headers=headers,
    )
```

Notice the ordering detail in `event_generator()`: **subscribe first, then replay**, and deduplicate IDs already emitted during replay. If you replayed before subscribing, an event published between those two lines would be permanently lost.

### 5.2 Node.js (Express)

Install dependencies:
```bash
npm install express
```

Save as `sse_server.mjs` and run with `node sse_server.mjs`:

```javascript
import express from "express";

const app = express();
app.use(express.json());

const KEEPALIVE_MS = 15_000;
const MAX_HISTORY = 500;

let nextId = 0;
const history = [];
const clients = new Set();

function formatSse({ id, event, data, retry }) {
  const lines = [];
  if (retry !== undefined) lines.push(`retry: ${retry}`);
  if (id !== undefined) lines.push(`id: ${id}`);
  if (event !== undefined) lines.push(`event: ${event}`);

  const serialized = typeof data === "string" ? data : JSON.stringify(data);
  for (const line of serialized.split(/\r?\n/)) {
    lines.push(`data: ${line}`);
  }
  return `${lines.join("\n")}\n\n`;
}

function safeWrite(res, chunk) {
  if (res.writableEnded || res.destroyed) return;
  const ok = res.write(chunk);
  if (!ok) {
    // Kernel send buffer is full (slow client).
    // Real systems pause upstream source or drop non-critical updates until 'drain'.
    res.once("drain", () => {
      // Buffer drained; safe to resume high-volume producers.
    });
  }
}

function broadcast(event, data) {
  nextId += 1;
  const record = { id: nextId, event, data };
  history.push(record);
  if (history.length > MAX_HISTORY) history.shift();

  const frame = formatSse(record);
  for (const res of clients) {
    safeWrite(res, frame);
  }
  return record;
}

app.get("/events", (req, res) => {
  // 1. Set exact SSE headers before flushing
  res.setHeader("Content-Type", "text/event-stream; charset=utf-8");
  res.setHeader("Cache-Control", "no-cache, no-transform");
  res.setHeader("Connection", "keep-alive");
  res.setHeader("X-Accel-Buffering", "no");

  // 2. Disable Nagle's algorithm so small chunks leave the NIC immediately
  req.socket.setNoDelay(true);

  // 3. Push HTTP headers to the client immediately (do not wait for first data write)
  res.flushHeaders();

  // 4. Send reconnect policy
  safeWrite(res, "retry: 3000\n\n");

  // 5. Replay missed events if Last-Event-ID is present
  const lastIdRaw = req.header("Last-Event-ID");
  if (lastIdRaw && /^\d+$/.test(lastIdRaw)) {
    const lastId = Number(lastIdRaw);
    if (history.length > 0 && lastId < history[0].id - 1) {
      safeWrite(
        res,
        formatSse({
          event: "resync",
          data: { reason: "cursor_expired", oldestId: history[0].id },
        })
      );
    }
    for (const ev of history) {
      if (ev.id > lastId) {
        safeWrite(res, formatSse(ev));
      }
    }
  }

  // 6. Register subscriber and heartbeat timer
  clients.add(res);
  const heartbeat = setInterval(() => {
    safeWrite(res, ": keepalive\n\n");
  }, KEEPALIVE_MS);

  // 7. Always clean up timers and subscriber references when client disconnects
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
});

app.post("/publish", (req, res) => {
  const { event = "message", data = {} } = req.body ?? {};
  const record = broadcast(event, data);
  res.json({ published: record, activeClients: clients.size });
});

setInterval(() => {
  broadcast("ticker", { ts: new Date().toISOString(), clients: clients.size });
}, 2000);

app.listen(3000, () => {
  console.log("Express SSE server listening on http://localhost:3000/events");
});
```

Important Node.js caveat: if you use the `compression` middleware (`app.use(compression())`), you must skip compression for `text/event-stream`:

```javascript
app.use(
  compression({
    filter: (req, res) => {
      if (req.headers.accept === "text/event-stream") return false;
      if (String(res.getHeader("Content-Type") || "").includes("text/event-stream")) {
        return false;
      }
      return compression.filter(req, res);
    },
  })
);
```

### 5.3 Java (Spring Boot): `SseEmitter` vs WebFlux

Spring supports SSE in both **Spring MVC** (servlet-based, `SseEmitter`) and **Spring WebFlux** (reactive non-blocking, `Flux<ServerSentEvent<T>>`).

| Aspect | Spring MVC `SseEmitter` | Spring WebFlux `Flux<ServerSentEvent<T>>` |
| :--- | :--- | :--- |
| **Runtime** | Servlet container (Tomcat / Jetty) async dispatch | Reactive Netty event loop |
| **Backpressure** | Manual (blocking `send()` can throw `IOException`) | Built-in Reactive Streams (`onBackpressureBuffer`, `onBackpressureDrop`) |
| **Cancellation / Disconnect** | Detected on next `send()` failure, timeout, or `onCompletion` | Immediate Reactor `doOnCancel` / `doFinally` signal |
| **Keepalive** | Explicit `ScheduledExecutorService` sending `SseEmitter.event().comment("keepalive")` | `Flux.merge(events, Flux.interval(...))` |
| **Scale Profile** | Great up to thousands of streams (better with Java 21 virtual threads) | Ideal for tens of thousands of concurrent idle streams with minimal threads |

#### Spring MVC: `SseEmitter`

```java
package com.example.sse;

import jakarta.annotation.PreDestroy;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestHeader;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.mvc.method.annotation.SseEmitter;

import java.io.IOException;
import java.time.Instant;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.Executors;
import java.util.concurrent.ScheduledExecutorService;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicLong;

@RestController
public class MvcSseController {

    private final Set<SseEmitter> emitters = ConcurrentHashMap.newKeySet();
    private final AtomicLong seq = new AtomicLong(0);
    private final ScheduledExecutorService scheduler = Executors.newSingleThreadScheduledExecutor();

    public MvcSseController() {
        scheduler.scheduleAtFixedRate(this::sendKeepalives, 15, 15, TimeUnit.SECONDS);
    }

    @GetMapping(path = "/events", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public ResponseEntity<SseEmitter> streamEvents(
            @RequestHeader(value = "Last-Event-ID", required = false) String lastEventId
    ) {
        // 0L = no container timeout (or set explicit timeout e.g. 1_800_000L for 30 min)
        SseEmitter emitter = new SseEmitter(0L);
        emitters.add(emitter);

        // Register lifecycle callbacks BEFORE any async send
        emitter.onCompletion(() -> emitters.remove(emitter));
        emitter.onTimeout(() -> {
            emitters.remove(emitter);
            emitter.complete();
        });
        emitter.onError(ex -> {
            emitters.remove(emitter);
            emitter.completeWithError(ex);
        });

        try {
            emitter.send(SseEmitter.event()
                    .reconnectTime(3000)
                    .comment("connected lastEventId=" + (lastEventId == null ? "none" : lastEventId)));
        } catch (IOException ex) {
            emitters.remove(emitter);
            emitter.completeWithError(ex);
        }

        HttpHeaders headers = new HttpHeaders();
        headers.setCacheControl("no-cache, no-transform");
        headers.set("X-Accel-Buffering", "no");
        return ResponseEntity.ok().headers(headers).body(emitter);
    }

    @PostMapping("/publish")
    public Map<String, Object> publish(@RequestBody Map<String, Object> payload) {
        long id = seq.incrementAndGet();
        for (SseEmitter emitter : emitters) {
            try {
                emitter.send(SseEmitter.event()
                        .id(String.valueOf(id))
                        .name("update")
                        .data(payload));
            } catch (IOException ex) {
                emitters.remove(emitter);
                emitter.completeWithError(ex);
            }
        }
        return Map.of("id", id, "clients", emitters.size());
    }

    private void sendKeepalives() {
        for (SseEmitter emitter : emitters) {
            try {
                emitter.send(SseEmitter.event()
                        .comment("keepalive " + Instant.now()));
            } catch (IOException ex) {
                emitters.remove(emitter);
                emitter.completeWithError(ex);
            }
        }
    }

    @PreDestroy
    public void shutdown() {
        scheduler.shutdownNow();
        emitters.forEach(SseEmitter::complete);
        emitters.clear();
    }
}
```

#### Spring WebFlux: `Flux<ServerSentEvent<T>>`

```java
package com.example.sse;

import org.springframework.http.MediaType;
import org.springframework.http.codec.ServerSentEvent;
import org.springframework.http.server.reactive.ServerHttpResponse;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestHeader;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Sinks;

import java.time.Duration;
import java.time.Instant;
import java.util.Map;
import java.util.concurrent.atomic.AtomicLong;

@RestController
public class WebFluxSseController {

    private final Sinks.Many<ServerSentEvent<Map<String, Object>>> sink =
            Sinks.many().multicast().onBackpressureBuffer(1024, false);
    private final AtomicLong seq = new AtomicLong(0);

    @GetMapping(path = "/reactive/events", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<ServerSentEvent<Map<String, Object>>> streamEvents(
            @RequestHeader(value = "Last-Event-ID", required = false) String lastEventId,
            ServerHttpResponse response
    ) {
        response.getHeaders().add("Cache-Control", "no-cache, no-transform");
        response.getHeaders().add("X-Accel-Buffering", "no");

        Flux<ServerSentEvent<Map<String, Object>>> heartbeat = Flux.interval(Duration.ofSeconds(15))
                .map(tick -> ServerSentEvent.<Map<String, Object>>builder()
                        .comment("keepalive " + Instant.now())
                        .build());

        Flux<ServerSentEvent<Map<String, Object>>> initial = Flux.just(
                ServerSentEvent.<Map<String, Object>>builder()
                        .retry(Duration.ofSeconds(3))
                        .comment("connected lastEventId=" + (lastEventId == null ? "none" : lastEventId))
                        .build()
        );

        return Flux.concat(initial, Flux.merge(sink.asFlux(), heartbeat))
                .doOnCancel(() -> {
                    // Clean up per-client resources (e.g., Redis subscription) here
                });
    }

    @PostMapping("/reactive/publish")
    public Map<String, Object> publish(@RequestBody Map<String, Object> payload) {
        long id = seq.incrementAndGet();
        ServerSentEvent<Map<String, Object>> event = ServerSentEvent.<Map<String, Object>>builder()
                .id(String.valueOf(id))
                .event("update")
                .data(payload)
                .build();
        sink.tryEmitNext(event);
        return Map.of("id", id);
    }
}
```

### 5.4 Scaling SSE Fan-Out with Redis

An in-memory `EventBus` works on a single server process. When you run multiple replicas behind a load balancer, a `POST /publish` landing on Node A must reach SSE clients connected to Node B. Redis Pub/Sub (for ephemeral events) or **Redis Streams** (for durable `Last-Event-ID` replay using Redis stream entry IDs like `1735100000000-0`) solves cross-node delivery:

```python
import asyncio
import json
import redis.asyncio as redis
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse

app = FastAPI()
redis_client = redis.from_url("redis://localhost:6379", decode_responses=True)


@app.get("/channels/{channel}/events")
async def redis_sse(channel: str, request: Request):
    stream_key = f"sse:{channel}"
    # Redis Stream ID ("$" = only new entries, "0-0" = from start)
    last_id = request.headers.get("last-event-id") or "$"

    async def stream():
        nonlocal last_id
        yield "retry: 3000\n\n"
        while True:
            if await request.is_disconnected():
                break
            # Block up to 15s for new events; emit keepalive on timeout
            entries = await redis_client.xread(
                streams={stream_key: last_id}, block=15_000, count=50
            )
            if not entries:
                yield ": keepalive\n\n"
                continue
            for _key, messages in entries:
                for msg_id, fields in messages:
                    last_id = msg_id
                    ev_type = fields.get("event", "message")
                    data = fields.get("data", "{}")
                    yield f"id: {msg_id}\nevent: {ev_type}\ndata: {data}\n\n"

    return StreamingResponse(
        stream(),
        media_type="text/event-stream",
        headers={"Cache-Control": "no-cache, no-transform", "X-Accel-Buffering": "no"},
    )
```

Using a Redis Stream entry ID directly as the SSE `id:` gives you durable, multi-node, gapless `Last-Event-ID` replay with almost no custom bookkeeping. (Add `MAXLEN ~ 10000` on `XADD` so the stream stays bounded.)

---

## 6. LLM and AI Token Streaming Pattern

LLM inference takes seconds to generate full completions. Time-to-First-Token (TTFT) is typically 200–600 ms, while total completion time can be 10–30 seconds. Streaming tokens via SSE over `POST` makes the UI feel responsive and allows the user to hit **Stop Generating** mid-response to save GPU compute and API cost.

### 6.1 OpenAI and Anthropic SSE Formats

Major LLM APIs converged on SSE over HTTP `POST`, with slightly different envelope conventions.

**OpenAI Chat Completions style** (single default event type, explicit `[DONE]` sentinel):

```text
data: {"id":"chatcmpl-1","choices":[{"index":0,"delta":{"role":"assistant","content":""}}]}

data: {"id":"chatcmpl-1","choices":[{"index":0,"delta":{"content":"Hello"}}]}

data: {"id":"chatcmpl-1","choices":[{"index":0,"delta":{"content":", world!"}}]}

data: {"id":"chatcmpl-1","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]

```

**Anthropic Messages style** (named `event:` types for structured lifecycle events):

```text
event: message_start
data: {"type":"message_start","message":{"id":"msg_1","role":"assistant"}}

event: content_block_delta
data: {"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"Hello"}}

event: message_stop
data: {"type":"message_stop"}

```

### 6.2 FastAPI LLM Streaming Endpoint

Save as `llm_sse.py` and run with `uvicorn llm_sse:app --port 8001`:

```python
import asyncio
import json
from typing import AsyncGenerator

from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import StreamingResponse
from pydantic import BaseModel

app = FastAPI(title="LLM SSE Streaming Demo")


class PromptRequest(BaseModel):
    prompt: str
    model: str = "demo-gpt"


async def fake_token_stream(prompt: str) -> AsyncGenerator[str, None]:
    response_text = f"Streaming response for: {prompt}\nLine two shows preserved newlines."
    for word in response_text.split(" "):
        await asyncio.sleep(0.08)  # Simulate model decode step
        yield word + " "


@app.post("/v1/chat/stream")
async def stream_chat(body: PromptRequest, request: Request) -> StreamingResponse:
    auth = request.headers.get("authorization", "")
    if not auth.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="Missing Bearer token")

    async def sse_generator() -> AsyncGenerator[str, None]:
        try:
            async for token in fake_token_stream(body.prompt):
                if await request.is_disconnected():
                    # Client aborted via AbortController -> stop calling upstream LLM!
                    break
                payload = json.dumps({"delta": token})
                yield f"data: {payload}\n\n"
            yield "data: [DONE]\n\n"
        except asyncio.CancelledError:
            # Propagate cancellation so upstream HTTP/LLM stream closes immediately
            raise
        except Exception as exc:
            err_payload = json.dumps({"error": str(exc)})
            yield f"event: error\ndata: {err_payload}\n\n"

    return StreamingResponse(
        sse_generator(),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache, no-transform",
            "X-Accel-Buffering": "no",
        },
    )
```

Notice why cancellation matters financially: when the user presses Stop or navigates away, `request.is_disconnected()` / `asyncio.CancelledError` terminates the generator immediately, halting upstream token generation instead of billing you for tokens nobody will read.

### 6.3 Browser Consumer with `fetch()`, `TextDecoderStream`, and `AbortController`

Because TCP chunks can split **anywhere** — mid-UTF-8 multibyte character (e.g., em-dash or CJK rune), mid-JSON string, or right between `\n` and `\n` — you MUST:
1. Decode bytes with `TextDecoderStream` (or `new TextDecoder()` with `{ stream: true }`) so multibyte UTF-8 sequences split across chunks are buffered properly.
2. Accumulate decoded text in a string `buffer`, normalize `\r\n` to `\n`, split only on complete `\n\n` boundaries, and keep the trailing incomplete fragment for the next chunk.
3. Join multiple `data:` lines within one event block with `\n`.
4. Pass `AbortController.signal` to `fetch()` to cancel mid-stream cleanly.

```javascript
/**
 * Consume a POST SSE stream with custom headers, safe chunk-boundary parsing,
 * multi-line data handling, and AbortController cancellation.
 */
async function streamCompletion({ url, token, prompt, onToken, onDone, onError }) {
  const controller = new AbortController();

  const start = async () => {
    try {
      const response = await fetch(url, {
        method: "POST",
        headers: {
          "Content-Type": "application/json",
          Accept: "text/event-stream",
          Authorization: `Bearer ${token}`,
        },
        body: JSON.stringify({ prompt }),
        signal: controller.signal,
      });

      if (!response.ok) {
        const errText = await response.text();
        throw new Error(`HTTP ${response.status}: ${errText}`);
      }

      if (!response.body) {
        throw new Error("ReadableStream not supported in this browser.");
      }

      const reader = response.body
        .pipeThrough(new TextDecoderStream())
        .getReader();

      let buffer = "";

      while (true) {
        const { value, done } = await reader.read();
        if (done) break;

        // Normalize CRLF / CR to LF before splitting event blocks
        buffer += value.replace(/\r\n/g, "\n").replace(/\r/g, "\n");

        // Split on blank line delimiter; last element is incomplete remainder
        const rawEvents = buffer.split("\n\n");
        buffer = rawEvents.pop() ?? "";

        for (const rawEvent of rawEvents) {
          if (!rawEvent.trim()) continue;

          let eventName = "message";
          const dataLines = [];

          for (const line of rawEvent.split("\n")) {
            // Skip SSE comment lines such as ": keepalive"
            if (line.startsWith(":")) continue;

            const colonIdx = line.indexOf(":");
            const field = colonIdx === -1 ? line : line.slice(0, colonIdx);
            let fieldValue = colonIdx === -1 ? "" : line.slice(colonIdx + 1);
            // Spec: strip exactly ONE leading space if present
            if (fieldValue.startsWith(" ")) fieldValue = fieldValue.slice(1);

            if (field === "event") {
              eventName = fieldValue;
            } else if (field === "data") {
              dataLines.push(fieldValue);
            }
          }

          if (dataLines.length === 0) continue;
          const payload = dataLines.join("\n");

          if (payload === "[DONE]") {
            onDone?.();
            return;
          }

          if (eventName === "error") {
            throw new Error(JSON.parse(payload).error || "Stream error");
          }

          const parsed = JSON.parse(payload);
          if (parsed.delta) onToken(parsed.delta);
        }
      }

      onDone?.();
    } catch (err) {
      if (err.name === "AbortError") {
        // User intentionally cancelled generation
        onDone?.({ aborted: true });
        return;
      }
      onError?.(err);
    }
  };

  start();
  return () => controller.abort();
}

// Usage in UI:
const cancel = streamCompletion({
  url: "https://api.example.com/v1/chat/stream",
  token: "eyJhbGciOi...",
  prompt: "Explain HTTP/2 multiplexing briefly.",
  onToken: (delta) => {
    document.getElementById("output").textContent += delta;
  },
  onDone: (meta) => console.log("Finished", meta ?? ""),
  onError: (err) => console.error("Stream failed:", err),
});

// Wire to a "Stop Generating" button:
document.getElementById("stop-btn").addEventListener("click", cancel);
```

### 6.4 Using `@microsoft/fetch-event-source`

If you want `fetch()` flexibility (POST, custom headers, status-code inspection) **plus** built-in `Last-Event-ID` tracking, `retry:` parsing, and page-visibility handling without maintaining a custom parser, use `@microsoft/fetch-event-source`:

```javascript
import { fetchEventSource } from "@microsoft/fetch-event-source";

const controller = new AbortController();

await fetchEventSource("https://api.example.com/v1/chat/stream", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${token}`,
  },
  body: JSON.stringify({ prompt: "Summarize SSE." }),
  signal: controller.signal,
  openWhenHidden: true, // Keep streaming even if user switches browser tabs
  async onopen(res) {
    if (res.ok && res.headers.get("content-type")?.includes("text/event-stream")) {
      return;
    }
    throw new Error(`Unexpected status ${res.status}`);
  },
  onmessage(ev) {
    if (ev.data === "[DONE]") {
      controller.abort();
      return;
    }
    const { delta } = JSON.parse(ev.data);
    process.stdout?.write?.(delta);
  },
  onerror(err) {
    // Re-throwing stops automatic retries on fatal 4xx errors
    throw err;
  },
});
```

---

## 7. Production Pitfalls and Checklist

Before shipping an SSE endpoint to production, verify every item below:

1. **Reverse-proxy buffering**: Emit `X-Accel-Buffering: no` (Nginx) and disable buffering on your CDN/API gateway (Cloudflare, Envoy, AWS ALB idle timeout).
2. **Compression disabled**: Ensure gzip/brotli is turned off for `text/event-stream` routes (`Cache-Control: no-transform` + middleware filter).
3. **HTTP/2 enabled in staging and prod**: Confirm via Chrome DevTools Network panel (`Protocol: h2`) so 6+ open tabs do not starve REST calls.
4. **Heartbeats every 15–30 seconds**: Set keepalive intervals strictly lower than the shortest proxy/LB idle timeout in your path (e.g., AWS ALB default idle timeout is 60s; Nginx default `proxy_read_timeout` is 60s).
5. **Cleanup on disconnect**: Always unsubscribe queues, cancel Redis/Kafka consumers, clear `setInterval` timers, and abort upstream LLM calls on disconnect.
6. **Bounded queues for slow clients**: Never attach an unbounded buffer per subscriber; drop old snapshots or disconnect slow clients so one stalled mobile phone cannot OOM your server.
7. **Reconnect storms**: Do not emit `retry: 0` or `retry: 100`. During a deploy restart, thousands of clients reconnecting simultaneously can overload your API; use reasonable `retry` values (3000–5000 ms) or client-side jitter when using `fetch()`.
8. **Auth hygiene**: Do not pass long-lived JWTs in `?token=` query strings for native `EventSource`; prefer `HttpOnly` cookies, short-lived single-use tickets, or `fetch()` with `Authorization: Bearer`.
