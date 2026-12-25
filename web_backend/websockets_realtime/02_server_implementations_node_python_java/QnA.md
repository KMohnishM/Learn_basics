# Server Implementations (Node.js, Python, Java) - Q&A

15 interview and architecture questions with runnable code and protocol examples.

---

### Q1. What is the difference between raw WebSockets (`ws`) and `Socket.IO`? Can a standard browser `new WebSocket()` connect to Socket.IO?

No -- a standard browser `new WebSocket("ws://host/socket.io/")` **cannot** speak to a Socket.IO server in normal operation. `ws` implements the bare RFC 6455 WebSocket specification directly, while **Socket.IO is an application framework layered on top of Engine.IO**, its own transport protocol.

Key differences:
- **Wire protocol**: `ws` frames carry your raw UTF-8/binary payload directly. Socket.IO wraps messages inside Engine.IO + Socket.IO packet type prefixes, namespaces, and acknowledgement IDs (e.g., `42/chat,7["send",{"text":"hi"}]`).
- **Features**: `ws` gives minimal overhead and full interoperability with any RFC 6455 client. Socket.IO adds rooms, namespaces, HTTP long-polling fallback, built-in client reconnection, event ack callbacks, and Redis multi-node adapters.
- **When to choose**: Use `ws` for public/multi-language APIs, gateways, games, or maximum connection density. Use Socket.IO when you control both client and server (JS/TS or supported SDKs) and want batteries-included reliability behind unpredictable corporate proxies.

```javascript
// Raw ws: standard browser client works directly
const raw = new WebSocket("ws://localhost:8080/ws");

// Socket.IO: MUST use socket.io-client (understands Engine.IO `0`, `2`, `3`, `42`)
import { io } from "socket.io-client";
const sio = io("http://localhost:3001/chat", { auth: { token: "demo" } });
```

---

### Q2. Explain the `isAlive` + `ping`/`pong` dead-connection reaper pattern in Node.js `ws`.

Idle TCP connections can become half-open (laptop sleeps, cellular drops, NAT table expires) without firing `ws.on("close")`. The `isAlive` reaper detects and forcefully terminates dead sockets inside a fixed time window (e.g., 25-50s) instead of waiting ~2 hours for OS TCP keepalive:

1. On `connection`, set `ws.isAlive = true` (or better, store it in a `WeakMap` so you don't mutate library objects).
2. Register `ws.on("pong", () => { meta.isAlive = true; })`. Browsers automatically answer server RFC 6455 Ping (`0x9`) frames with Pong (`0xA`) frames even though JS has no `ping()` method.
3. On a fixed interval (e.g., every `25s`), loop over `wss.clients`:
   - If `meta.isAlive` is still `false`, the client failed to reply to the previous Ping -- call `ws.terminate()` (immediate TCP teardown, skipping the Close handshake which would hang on a dead peer) and clean up rooms.
   - Otherwise, flip `meta.isAlive = false` and send `ws.ping()`.

```javascript
const metaMap = new WeakMap();
wss.on("connection", (ws) => {
  metaMap.set(ws, { isAlive: true });
  ws.on("pong", () => { metaMap.get(ws).isAlive = true; });
});

const interval = setInterval(() => {
  for (const ws of wss.clients) {
    const meta = metaMap.get(ws);
    if (!meta || !meta.isAlive) { ws.terminate(); continue; }
    meta.isAlive = false;
    ws.ping();
  }
}, 25_000);
wss.on("close", () => clearInterval(interval));
```

---

### Q3. How do you structure a `ConnectionManager` in FastAPI to handle multiple rooms and clean disconnects?

Centralize socket ownership in a dedicated `ConnectionManager` that maintains two inverse indices for `O(1)` join, leave, and disconnect cleanup:
- `connections: dict[str, ClientConnection]` (by connection ID)
- `rooms: dict[str, set[ClientConnection]]` (room name -> member set)
- `client.rooms: set[str]` (rooms joined by that client, avoiding a full scan of all rooms on disconnect)

For production reliability, avoid calling `await ws.send_json()` sequentially inside `broadcast_room()`. Instead, give each client a bounded `asyncio.Queue` drained by its own writer coroutine, iterate over a snapshot (`list(self.rooms.get(room, ()))`) so concurrent disconnects cannot raise `RuntimeError: Set changed size during iteration`, and delete empty room keys to prevent unbounded dictionary growth.

```python
class ConnectionManager:
    def __init__(self) -> None:
        self.rooms: dict[str, set[ClientConnection]] = {}

    def join(self, client: ClientConnection, room: str) -> None:
        self.rooms.setdefault(room, set()).add(client)
        client.rooms.add(room)

    def disconnect(self, client: ClientConnection) -> None:
        for room in list(client.rooms):
            members = self.rooms.get(room)
            if members:
                members.discard(client)
                if not members:
                    del self.rooms[room]  # prevent empty room leak
        client.rooms.clear()
```

---

### Q4. Why is `WebSocketDisconnect` handling critical in FastAPI/Starlette, and what happens if you forget to remove closed sockets?

In Starlette/FastAPI, `await websocket.receive_text()` (or `receive_json()` / `receive_bytes()`) signals that the client closed the connection by raising **`WebSocketDisconnect`**. It does not return `None` or break out of `while True:` silently.

If you fail to catch `WebSocketDisconnect` and remove the socket inside a `finally` block:
1. **Memory leak**: The dead `WebSocket` object and its associated metadata stay pinned in `manager.connections` and every `rooms[name]` set forever, eventually causing OOM crashes.
2. **Broken broadcasts**: Subsequent broadcasts repeatedly try to write to the closed socket, throwing `RuntimeError: WebSocket is not connected` or `ClientDisconnected` and aborting delivery to healthy clients later in the loop unless wrapped individually.
3. **Inaccurate presence/metrics**: Online counts and room rosters stay inflated indefinitely, and background producer tasks keep generating payloads for nobody.

```python
@app.websocket("/ws/{room}")
async def ws_endpoint(websocket: WebSocket, room: str) -> None:
    client = await manager.connect(websocket, room)
    try:
        while True:
            text = await websocket.receive_text()
            await manager.broadcast_room(room, {"text": text})
    except WebSocketDisconnect as exc:
        print(f"Client {client.conn_id} disconnected with code={exc.code}")
    finally:
        # Runs on WebSocketDisconnect, unexpected errors, AND task cancellation
        manager.disconnect(client)
```

---

### Q5. Compare raw `TextWebSocketHandler` vs STOMP over WebSocket in Spring Boot.

Both sit on top of Spring's WebSocket support (`spring-boot-starter-websocket`), but solve different layers of the problem:

- **Raw `TextWebSocketHandler`**: Delivers raw RFC 6455 text/binary frames to `handleTextMessage()`. You define your own JSON envelope, command router, room maps, `ConcurrentWebSocketSessionDecorator`, error handling, and multi-node pub/sub sync. Choose it for minimal overhead, custom binary protocols (Protobuf), or non-STOMP standard clients.
- **STOMP over WebSocket (`@EnableWebSocketMessageBroker`)**: Layers STOMP 1.2 messaging semantics (`CONNECT`, `SUBSCRIBE`, `SEND`, `MESSAGE`) on top of WebSockets. Spring provides `@MessageMapping` controllers (mirroring `@RequestMapping`), `@SendTo` broadcasts, `/topic` pub-sub, `/queue` point-to-point queues, `Principal`-aware `/user` routing, built-in heartbeat negotiation, and drop-in external broker relay (`RabbitMQ`, `ActiveMQ`) for horizontal scaling.

```java
// Raw handler: manual JSON routing and ConcurrentHashMap room tracking
@Override
protected void handleTextMessage(WebSocketSession session, TextMessage msg) { /* parse & fan out */ }

// STOMP controller: declarative routing, serialization, and broker broadcast
@MessageMapping("/rooms/{roomId}.send")
@SendTo("/topic/rooms.{roomId}")
public ChatMessage handle(@DestinationVariable String roomId, ChatMessage msg) {
    return msg;
}
```

STOMP adds modest header overhead (~100-200 bytes per frame) and requires a STOMP client library (e.g., `@stomp/stompjs`), which pays off rapidly in enterprise messaging apps.

---

### Q6. How does `SimpMessagingTemplate.convertAndSendToUser` route private messages to a specific user in Spring STOMP?

`convertAndSendToUser(username, destination, payload)` decouples private messaging from raw session IDs so one user logged in across multiple browser tabs receives messages everywhere:

1. During the STOMP `CONNECT` handshake (via HTTP session auth or a `ChannelInterceptor`), Spring binds a `Principal` whose `getName()` equals `username` (e.g., `"alice"`).
2. The client subscribes to `/user/queue/messages`. Spring's `UserDestinationMessageHandler` automatically translates that subscription into a session-specific broker destination like `/queue/messages-user<sessionId>`.
3. When the server calls `messagingTemplate.convertAndSendToUser("alice", "/queue/messages", payload)`, Spring sends a message to `/user/alice/queue/messages`.
4. `UserDestinationMessageHandler` looks up all active sessions registered in `SimpUserRegistry` under user `"alice"` and fans the message out to each matching `/queue/messages-user<sessionId>`.

```java
@MessageMapping("/dm.send")
public void sendDirect(DirectMsg msg, Principal caller) {
    var out = new OutboundMsg(caller.getName(), msg.text());
    messagingTemplate.convertAndSendToUser(msg.toUsername(), "/queue/messages", out);
}
```

If `"alice"` has two tabs open, both tabs receive the message; if `"alice"` is offline, the message is silently dropped unless you persist it in a database/outbox first.

---

### Q7. Why should client reconnection logic always combine exponential backoff with random jitter?

When a WebSocket backend restarts or recovers from a brief network blip, tens of thousands of connected clients drop simultaneously. Two naive strategies make recovery worse:
- **Fixed interval** (e.g., retry every 2s): All 50,000 clients retry at the exact same second, creating a sustained **thundering herd** that exhausts CPU, TLS handshakes, DB auth lookups, and connection backlogs.
- **Pure exponential backoff** (`500ms, 1s, 2s, 4s, 8s`): Wait times grow, **but clients that dropped together still retry in synchronized waves** (`t=0.5s`, `t=1.5s`, `t=3.5s`).

Adding **random jitter** breaks synchronization across clients so retry traffic spreads smoothly across each backoff window. AWS recommends **full jitter**, which distributes retries uniformly across `[0, cap)`:

```javascript
function nextBackoffMs(attempt, baseDelayMs = 500, maxDelayMs = 30_000) {
  const cap = Math.min(maxDelayMs, baseDelayMs * 2 ** attempt);
  return Math.floor(Math.random() * cap); // full jitter: uniform in [0, cap)
}

// Equal jitter alternative guarantees at least cap/2 quiet time:
function nextEqualJitterMs(attempt, baseDelayMs = 500, maxDelayMs = 30_000) {
  const half = Math.min(maxDelayMs, baseDelayMs * 2 ** attempt) / 2;
  return Math.floor(half + Math.random() * half);
}
```

Reset `attempt = 0` only after `onopen` succeeds (or even better, after staying open for a stability threshold such as 5s so flapping servers don't defeat backoff). Cap `maxDelayMs` (e.g., 30s) so users recover reasonably fast once service returns, and listen to browser `window.addEventListener("online", ...)` to reconnect promptly when connectivity returns.

---

### Q8. How do you run a background task pushing updates while simultaneously listening for incoming client messages on the same FastAPI WebSocket?

Do not alternate `receive_text()` and `send_json()` in a single `while True:` loop -- `await websocket.receive_text()` blocks waiting for client input, starving server-pushed updates! Instead, spawn separate coroutines for receiving, background producing, and (optionally) serialized writing, coordinated with `asyncio.wait(..., FIRST_COMPLETED)`:

```python
async def reader(ws: WebSocket) -> None:
    while True:
        cmd = await ws.receive_json()
        print("client command:", cmd)

async def ticker(ws: WebSocket) -> None:
    while True:
        await asyncio.sleep(1.0)
        await ws.send_json({"type": "price", "value": 101.25})

@app.websocket("/ws/feed")
async def feed(ws: WebSocket) -> None:
    await ws.accept()
    tasks = [asyncio.create_task(reader(ws)), asyncio.create_task(ticker(ws))]
    try:
        done, pending = await asyncio.wait(tasks, return_when=asyncio.FIRST_COMPLETED)
        for task in pending:
            task.cancel()
        await asyncio.gather(*pending, return_exceptions=True)
        for task in done:
            if task.exception() and not isinstance(task.exception(), WebSocketDisconnect):
                raise task.exception()
    finally:
        manager.disconnect(ws)
```

Using `FIRST_COMPLETED` plus cancelling `pending` is critical: the moment the client disconnects and `reader()` raises `WebSocketDisconnect`, `ticker()` is immediately cancelled rather than leaking forever.

---

### Q9. What are Socket.IO Namespaces vs Rooms?

Both partition Socket.IO communication, but they operate at different scopes:

- **Namespaces** (e.g., `/`, `/chat`, `/admin`, `/notifications`): Separate **logical multiplexed channels** sharing the same underlying TCP/WebSocket connection. Each namespace has its **own** authentication middleware (`io.of("/admin").use(...)`), its **own** event handlers, and its **own** isolated room registry. A socket connects explicitly to each namespace it needs.
- **Rooms** (e.g., `"room-42"`, `"org:acme"`): **Server-side dynamic grouping tags** *inside* a single namespace. Clients cannot arbitrarily join rooms unless server code calls `await socket.join("room-42")`. Rooms exist purely on the server to target broadcasts (`io.of("/chat").to("room-42").emit(...)`), and each socket automatically joins a private room named after its own `socket.id`.

```javascript
// Namespace: separate auth & handler space over the same TCP connection
const admin = io.of("/admin");
admin.use(requireAdminJwt);

admin.on("connection", (socket) => {
  // Room: arbitrary server-managed subset within `/admin`
  socket.join("region:us-east");
  admin.to("region:us-east").emit("alert", { msg: "CPU high" });
});
```

Use namespaces to separate application domains/privileges; use rooms to fan out messages to dynamic subsets of users within one domain.

---

### Q10. Why do you need `ConcurrentHashMap` (or thread-safe collections) when managing `WebSocketSession` objects in Java?

In servlet-based Spring Boot (Tomcat, Jetty, Undertow), WebSocket lifecycle events execute across **multiple concurrent threads**: incoming frames for different users run on worker pool threads, heartbeats/tickers run on `ScheduledExecutorService` threads, and REST controllers may trigger WebSocket notifications from HTTP threads.

Using plain `HashMap` or `HashSet` causes severe bugs:
- `ConcurrentModificationException` when a broadcast iterates over `rooms.get(room)` while another thread joins or disconnects.
- Lost updates or silent internal bucket corruption under concurrent writes.
- Stale reads across CPU cores without happens-before visibility guarantees.

In addition to storing maps in `ConcurrentHashMap` and sets in `ConcurrentHashMap.newKeySet()`, **wrap every `WebSocketSession` in `ConcurrentWebSocketSessionDecorator`**. Even with thread-safe maps, calling `session.sendMessage()` concurrently from two threads on a raw Tomcat `WebSocketSession` throws `IllegalStateException: TEXT_FULL_WRITING` and aborts the connection.

```java
Map<String, WebSocketSession> sessions = new ConcurrentHashMap<>();
Map<String, Set<String>> rooms = new ConcurrentHashMap<>();

WebSocketSession safe = new ConcurrentWebSocketSessionDecorator(rawSession, 5_000, 512 * 1024);
sessions.put(rawSession.getId(), safe);
rooms.computeIfAbsent("general", k -> ConcurrentHashMap.newKeySet()).add(rawSession.getId());
```

---

### Q11. How do you implement request/response correlation (acknowledgements) over raw WebSockets?

Because WebSockets are asynchronous and full-duplex, messages arrive in arbitrary interleaved order -- frame #3 might be a server push while the response to frame #1 arrives as frame #4. Add a client-generated correlation ID (`reqId`) to outbound JSON envelopes and store pending Promise resolvers in a `Map` with a timeout:

```javascript
const pending = new Map();

function request(ws, type, payload, timeoutMs = 5000) {
  const reqId = crypto.randomUUID();
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => {
      pending.delete(reqId);
      reject(new Error(`Timeout waiting for ${type} (${reqId})`));
    }, timeoutMs);
    pending.set(reqId, { resolve, reject, timer });
    ws.send(JSON.stringify({ type, reqId, ...payload }));
  });
}

ws.addEventListener("message", ({ data }) => {
  const msg = JSON.parse(data);
  if (msg.reqId && pending.has(msg.reqId)) {
    const { resolve, reject, timer } = pending.get(msg.reqId);
    clearTimeout(timer);
    pending.delete(msg.reqId);
    msg.type === "error" ? reject(new Error(msg.code)) : resolve(msg);
  }
});
```

On the server, simply echo `reqId` back on the reply (`{ type: "ack", reqId, ok: true }`). Always reject all entries in `pending` inside `ws.onclose` so callers never hang forever on disconnects, and consider idempotency keys on the server if clients retry timed-out mutating requests.

---

### Q12. What is the `WebSocket.readyState` lifecycle (`0` CONNECTING, `1` OPEN, `2` CLOSING, `3` CLOSED)?

Every browser `WebSocket` (and Node.js `ws` instance) exposes an integer `readyState` tracking the RFC 6455 connection lifecycle:

- **`0` (`WebSocket.CONNECTING`)**: TCP/TLS connect and HTTP `101 Upgrade` handshake are in progress. Calling `ws.send()` throws `InvalidStateError`.
- **`1` (`WebSocket.OPEN`)**: Handshake succeeded; full-duplex framing is active. This is the **only** state where `ws.send()` succeeds (and `onopen` has fired).
- **`2` (`WebSocket.CLOSING`)**: `ws.close()` was called (or a Close frame was received) and the RFC 6455 `0x8` Close handshake is completing. Further `send()` calls are silently discarded.
- **`3` (`WebSocket.CLOSED`)**: TCP socket is completely closed (or initial connection failed). A `WebSocket` instance is **single-use** -- you cannot reopen it; create a `new WebSocket(url)`.

```javascript
function safeSend(ws, data) {
  if (!ws || ws.readyState !== WebSocket.OPEN) {
    console.warn("Cannot send; readyState =", ws?.readyState);
    return false;
  }
  ws.send(data);
  return true;
}
```

Use the named constants (`WebSocket.OPEN`) instead of magic numbers (`1`) for readability, and guard all outbound calls -- even inside timers or event handlers -- against states `0`, `2`, and `3`.

---

### Q13. When does Socket.IO fall back to HTTP Long Polling and what is the upgrade mechanism in Engine.IO?

Socket.IO's Engine.IO transport layer protects against restrictive corporate firewalls, antivirus MITM proxies, and load balancers that strip `Upgrade: websocket` headers or drop long-lived upgraded sockets.

By default, Engine.IO **starts with HTTP Long Polling first** and then probes WebSocket upgrades in the background:
1. Client sends HTTP `GET /socket.io/?EIO=4&transport=polling`. Server returns an Engine.IO Open packet: `0{"sid":"abc","upgrades":["websocket"],"pingInterval":25000,"pingTimeout":20000}`.
2. Events immediately flow reliably over HTTP long polling so the app is usable even before upgrade finishes.
3. Concurrently, the client opens a WebSocket to `/socket.io/?EIO=4&transport=websocket&sid=abc`.
4. Client sends probe frame `"2probe"`; server replies `"3probe"`.
5. If the probe succeeds, the client flushes pending polling packets, sends `"5"` (UPGRADE commit), and stops issuing long-polling requests. All traffic seamlessly moves onto WebSockets with zero lost messages.
6. If a proxy blocks the WebSocket handshake or the probe times out, Engine.IO silently stays on HTTP long polling.

```javascript
// Inspect which transport is active and watch upgrades live
socket.io.engine.on("upgrade", (transport) => {
  console.log("Upgraded transport to:", transport.name); // "websocket"
});
```

---

### Q14. How do you gracefully shut down a WebSocket server (draining active connections with `1001 Going Away`)?

Killing a process immediately (`SIGKILL`) severs every TCP socket simultaneously, generating `1006 Abnormal Closure` errors on all clients, dropping in-flight messages, and triggering frantic synchronized reconnects. A graceful drain on `SIGTERM`/`SIGINT` ensures clean handovers during rolling deploys:

1. **Stop accepting new connections** (mark readiness health check `503` so load balancers stop routing new upgrades to this pod).
2. **Stop heartbeats/reapers** and flush any queued domain writes.
3. **Send Close frame `1001 Going Away`** (or `1012 Service Restart`) to every active WebSocket so clients receive `event.wasClean === true` and know to reconnect immediately to a healthy sibling pod (ideally with jitter!).
4. **Wait up to a drain deadline** (e.g., 5-10 seconds, shorter than Kubernetes `terminationGracePeriodSeconds`) for echoed Close frames, then forcefully `terminate()` stragglers and exit `0`.

```javascript
process.on("SIGTERM", () => {
  isDraining = true; // /health returns 503
  clearInterval(reaper);
  for (const ws of wss.clients) {
    if (ws.readyState === WebSocket.OPEN) {
      ws.close(1001, "Server deploying");
    }
  }
  setTimeout(() => process.exit(0), 5_000).unref();
  wss.close(() => server.close(() => process.exit(0)));
});
```

---

### Q15. How do you avoid memory leaks when storing per-connection metadata in Node.js or Python?

Long-lived WebSocket servers run for weeks; retaining even 10 KB per closed connection leaks 1 GB across 100,000 reconnects. Three common leak vectors are **strong global maps never pruned on close/error**, **unremoved room references**, and **dangling timers/event listeners/background tasks**.

Best practices:
- **Node.js `WeakMap<WebSocket, Meta>`**: Prefer `WeakMap` over `Map<WebSocket, Meta>` for per-socket metadata (`isAlive`, `userId`, `rooms`). If a socket drops without running cleanup, the entry becomes eligible for GC automatically once `ws` is unreachable. Still clean up explicit `rooms` `Set`s and delete empty room keys inside **both** `close` and `error` handlers.
- **Python `WeakKeyDictionary` + `try/finally`**: Track ephemeral metadata with `weakref.WeakKeyDictionary` when appropriate, call `manager.disconnect(client)` in a `finally` block covering `WebSocketDisconnect` and `CancelledError`, delete empty rooms (`if not members: del self.rooms[room]`), and cancel all per-connection producer/writer tasks with `asyncio.wait(..., FIRST_COMPLETED)`.
- **Timers and outbound queues**: Always clear per-socket `setInterval` timers on `close`, and cap outbound queue sizes so stalled consumers cannot retain megabytes of buffered messages.

```javascript
const meta = new WeakMap(); // never pins closed WebSocket instances in RAM
wss.on("connection", (ws) => {
  meta.set(ws, { userId: "u1", rooms: new Set() });
  const cleanup = () => leaveAllRooms(ws, meta.get(ws));
  ws.once("close", cleanup);
  ws.once("error", cleanup);
});
```
