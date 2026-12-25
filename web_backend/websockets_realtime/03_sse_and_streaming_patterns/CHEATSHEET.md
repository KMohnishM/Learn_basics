# SSE and Streaming Patterns — Cheatsheet

## SSE vs WebSockets Decision Matrix

| Criteria | SSE (`text/event-stream`) | WebSockets (`wss://`) |
| :--- | :--- | :--- |
| Flow | Server -> Client only | Full-duplex bidirectional |
| Encoding | UTF-8 text only | UTF-8 text + raw binary |
| Auto-reconnect | Built-in (`EventSource` + `Last-Event-ID`) | Manual backoff + resume |
| HTTP/2 multiplexing | Yes (100+ streams / 1 TCP socket) | No (1 TCP socket / WS) |
| Custom headers / POST | Only via `fetch()` / `fetch-event-source` | No headers in browser WS |
| Best for | Feeds, alerts, CI logs, tickers, LLM tokens | Games, collab editors, audio/video signaling |

## `text/event-stream` Headers & Wire Fields

| Header | Value / Purpose |
| :--- | :--- |
| `Content-Type` | `text/event-stream; charset=utf-8` (mandatory) |
| `Cache-Control` | `no-cache, no-transform` (prevent caching & edge gzip) |
| `Connection` | `keep-alive` (HTTP/1.1 only; omit on HTTP/2) |
| `X-Accel-Buffering` | `no` (disable Nginx response buffering) |

| Field | Semantics |
| :--- | :--- |
| `data: <text>` | Payload line; multiple `data:` lines join with `\n`. Empty block dispatches nothing. |
| `event: <name>` | Custom event type (`addEventListener`); resets to `"message"` after dispatch. |
| `id: <val>` | Persists across events; sent as `Last-Event-ID` header on reconnect. No `\0`. |
| `retry: <ms>` | Digits only; sets browser reconnect delay in ms (default ~3000 ms). |
| `: <text>` | Comment line; ignored by listeners. Used for `: keepalive\n\n` every 15-30s. |
| `\n\n` | Mandatory event terminator (blank line). |

## HTTP/1.1 vs HTTP/2 Gotcha

- **HTTP/1.1**: Browser cap = **6 TCP connections per origin across all tabs**. 6 SSE tabs starve every REST call.
- **HTTP/2**: Multiplexed over **1 TCP connection** (typically 100+ concurrent streams). Requires TLS/ALPN (`h2`).

## FastAPI (Python)

```python
async def sse_gen(request: Request):
    queue = bus.subscribe()
    try:
        yield "retry: 3000\n\n"
        while not await request.is_disconnected():
            try:
                ev = await asyncio.wait_for(queue.get(), timeout=15)
                yield f"id: {ev['id']}\nevent: {ev['type']}\ndata: {json.dumps(ev['data'])}\n\n"
            except asyncio.TimeoutError:
                yield ": keepalive\n\n"
    except asyncio.CancelledError:
        pass
    finally:
        bus.unsubscribe(queue)

return StreamingResponse(
    sse_gen(request),
    media_type="text/event-stream",
    headers={"Cache-Control": "no-cache, no-transform", "X-Accel-Buffering": "no"},
)
```

## Express (Node.js)

```javascript
app.get("/events", (req, res) => {
  res.setHeader("Content-Type", "text/event-stream; charset=utf-8");
  res.setHeader("Cache-Control", "no-cache, no-transform");
  res.setHeader("Connection", "keep-alive");
  res.setHeader("X-Accel-Buffering", "no");
  res.flushHeaders();

  const ping = setInterval(() => res.write(": keepalive\n\n"), 15_000);
  clients.add(res);
  req.on("close", () => { clearInterval(ping); clients.delete(res); });
});
// Note: disable gzip/compression middleware for text/event-stream!
```

## Spring MVC (`SseEmitter`)

```java
@GetMapping(path = "/events", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public ResponseEntity<SseEmitter> stream() {
    SseEmitter emitter = new SseEmitter(0L);
    emitters.add(emitter);
    emitter.onCompletion(() -> emitters.remove(emitter));
    emitter.onTimeout(() -> { emitters.remove(emitter); emitter.complete(); });
    emitter.onError(e -> { emitters.remove(emitter); emitter.completeWithError(e); });
    return ResponseEntity.ok()
        .header("Cache-Control", "no-cache, no-transform")
        .header("X-Accel-Buffering", "no")
        .body(emitter);
}
```

## Browser `fetch()` + `AbortController` Consumer (POST / LLM)

```javascript
const controller = new AbortController();
const res = await fetch("/v1/chat/stream", {
  method: "POST",
  headers: { "Content-Type": "application/json", Authorization: `Bearer ${token}` },
  body: JSON.stringify({ prompt }),
  signal: controller.signal,
});
const reader = res.body.pipeThrough(new TextDecoderStream()).getReader();
let buffer = "";
while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  buffer += value.replace(/\r\n/g, "\n");
  const blocks = buffer.split("\n\n");
  buffer = blocks.pop() ?? "";
  for (const block of blocks) {
    const data = block.split("\n")
      .filter((l) => l.startsWith("data:"))
      .map((l) => l.slice(5).replace(/^ /, ""))
      .join("\n");
    if (!data || data === "[DONE]") continue;
    onToken(JSON.parse(data).delta);
  }
}
// Cancel mid-stream: controller.abort();
```

## Quick Debug Command

```bash
curl -N -i -H "Accept: text/event-stream" -H "Last-Event-ID: 10" http://localhost:8000/events
```
