# Server Implementations (Node.js, Python, Java) - Cheatsheet

## Stack Comparison

| Stack | Protocol | Raw WS Compatible? | Built-In Rooms | Ack Callbacks | Fallback | Concurrency |
|---|---|---|---|---|---|---|
| Node `ws` | RFC 6455 | Yes | No (`Map`) | Manual `reqId` | No | Event loop |
| Node `Socket.IO` | Engine.IO + Socket.IO | **No** | Yes (+ Namespaces) | Built-in | HTTP long polling | Event loop |
| Python FastAPI | RFC 6455 (Starlette) | Yes | No (`ConnectionManager`) | Manual `reqId` | No | `asyncio` loop |
| Spring `TextWebSocketHandler` | RFC 6455 | Yes | No (`ConcurrentHashMap`) | Manual `reqId` | Optional SockJS | Servlet / thread pool |
| Spring STOMP | STOMP 1.2 over WS | No (needs STOMP client) | Yes (`/topic`, `/queue`) | STOMP `RECEIPT` | Optional SockJS | Broker + thread pool |

> Note: `ws` heartbeats use `ws.ping()` + `ws.on("pong")`; browsers reply to `0x9` with `0xA` automatically but cannot send `0x9` from JS.

---

## Browser `WebSocket` API Quick Reference

| Member | Type / Value | Description |
|---|---|---|
| `ws.readyState` | `0` `CONNECTING` | TCP/TLS + HTTP `101` handshake in progress |
| `ws.readyState` | `1` `OPEN` | Ready; only valid state for `ws.send()` |
| `ws.readyState` | `2` `CLOSING` | Close handshake (`0x8`) in progress |
| `ws.readyState` | `3` `CLOSED` | Terminated; single-use (create new instance) |
| `ws.bufferedAmount` | `number` (bytes) | Queued outbound payload bytes not yet flushed |
| `ws.binaryType` | `"blob"` / `"arraybuffer"` | Set `"arraybuffer"` for zero-copy binary reads |
| `ws.send(data)` | Method | Sends `string` (`0x1`) or `ArrayBuffer`/`Blob` (`0x2`) |
| `ws.close(code, reason)` | Method | Sends `0x8` Close frame (`code=1000`, reason <=123 B) |
| `onopen` / `onmessage` | Events | Handshake complete / frame received (`event.data`) |
| `onerror` / `onclose` | Events | Error (hides HTTP status) / closed (`code`, `reason`, `wasClean`) |

---

## Exponential Backoff + Full Jitter

```text
Full Jitter  : delay = random() * min(maxDelayMs, baseDelayMs * 2 ** attempt)
Equal Jitter : half  = min(maxDelayMs, baseDelayMs * 2 ** attempt) / 2
               delay = half + random() * half
```

```javascript
function scheduleReconnect(attempt, connectFn, baseMs = 500, maxMs = 30_000) {
  const cap = Math.min(maxMs, baseMs * 2 ** attempt);
  const delay = Math.floor(Math.random() * cap); // full jitter breaks thundering herd
  return setTimeout(connectFn, delay);
}
```

Reset `attempt = 0` on successful open (or after a 5s stability window). Trigger fast retry on `window.addEventListener("online", ...)`.

---

## Spring Boot STOMP Prefixes & Annotations

| Prefix / Annotation | Purpose | Example |
|---|---|---|
| `/app` | Routes client `SEND` to `@MessageMapping` methods | Client sends `/app/rooms/eng.send` |
| `/topic` | Pub-sub broadcast broker destination (1-to-many) | Client subscribes `/topic/rooms.eng` |
| `/queue` | Point-to-point broker destination (1-to-1) | Errors / private session deliveries |
| `/user` | Rewritten per active `Principal` session queue | Client subscribes `/user/queue/messages` |
| `@MessageMapping` | Controller handler for inbound app messages | `@MessageMapping("/rooms/{id}.send")` |
| `@SendTo` | Broadcast return value to topic destination | `@SendTo("/topic/rooms.{id}")` |
| `@SendToUser` | Send return value / exception to caller only | `@SendToUser("/queue/errors")` |
| `convertAndSendToUser` | Server push to all tabs of a named user | `tpl.convertAndSendToUser("alice", "/queue/messages", dto)` |

```java
// Always wrap raw Spring WebSocketSession for thread-safe concurrent writes:
new ConcurrentWebSocketSessionDecorator(rawSession, 5_000, 512 * 1024);
```

---

## Core Production Patterns Checklist

- **Node `ws`**: `WeakMap` metadata, `isAlive` + `ping`/`pong` reaper, `ws.terminate()` on missed pong, serialize broadcast JSON once, `bufferedAmount` cap, `1001` drain on `SIGTERM`.
- **FastAPI**: `ConnectionManager` with `client.rooms` inverse index, delete empty rooms, snapshot iteration, bounded `asyncio.Queue` writer, `asyncio.wait(..., FIRST_COMPLETED)` + cancel pending, `finally: disconnect()`.
- **Socket.IO**: Auth in `io.use(...)`, join/leave via `socket.join()`, handle `disconnecting` before rooms clear, emit acks via `emitWithAck()`.
- **Spring STOMP**: Authenticate JWT inside `ChannelInterceptor` on `StompCommand.CONNECT` and call `accessor.setUser(principal)`; swap `enableSimpleBroker` to `enableStompBrokerRelay` for multi-node scale.
