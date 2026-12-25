# Server Implementations: Node.js, Python, and Java

## Table of Contents

1. [Choosing a WebSocket Stack](#1-choosing-a-websocket-stack)
2. [Node.js: Raw `ws` vs `Socket.IO`](#2-nodejs-raw-ws-vs-socketio)
   - [Architecture Differences (`ws` vs `Socket.IO` / Engine.IO)](#architecture-differences-ws-vs-socketio--engineio)
   - [Complete Runnable `ws` Server (Rooms, Reaper, Routing, Drain)](#complete-runnable-ws-server-rooms-reaper-routing-drain)
   - [Understanding Engine.IO Wire Framing](#understanding-engineio-wire-framing)
   - [Complete Runnable `Socket.IO` Server and Client](#complete-runnable-socketio-server-and-client)
3. [Python: FastAPI and `asyncio`](#3-python-fastapi-and-asyncio)
   - [Designing an Async `ConnectionManager` with Bounded Queues](#designing-an-async-connectionmanager-with-bounded-queues)
   - [Complete Runnable FastAPI Server (Rooms, Concurrent Tasks, Lifespan Drain)](#complete-runnable-fastapi-server-rooms-concurrent-tasks-lifespan-drain)
   - [Handling `WebSocketDisconnect` and Concurrent Task Cancellation](#handling-websocketdisconnect-and-concurrent-task-cancellation)
4. [Java: Spring Boot Raw WebSocket and STOMP](#4-java-spring-boot-raw-websocket-and-stomp)
   - [Raw `TextWebSocketHandler` with Thread-Safe Session Management](#raw-textwebsockethandler-with-thread-safe-session-management)
   - [STOMP over WebSocket Architecture](#stomp-over-websocket-architecture)
   - [Complete Runnable Spring Boot STOMP Configuration and Controller](#complete-runnable-spring-boot-stomp-configuration-and-controller)
   - [Authenticating STOMP `CONNECT` Frames with `ChannelInterceptor`](#authenticating-stomp-connect-frames-with-channelinterceptor)
5. [Resilient Browser Client (`WebSocket` API)](#5-resilient-browser-client-websocket-api)
   - [Connection State Machine](#connection-state-machine)
   - [Exponential Backoff and Full Jitter](#exponential-backoff-and-full-jitter)
   - [Complete TypeScript Resilient WebSocket Client](#complete-typescript-resilient-websocket-client)
   - [Usage Example](#usage-example)

---

## 1. Choosing a WebSocket Stack

RFC 6455 solves transport framing, not application architecture. Real-world backends quickly need room routing, presence, dead-socket reaping, authentication, request/response acknowledgements, backpressure protection, graceful shutdown, and horizontal fan-out across nodes. Different ecosystems sit at different points along the **control vs convenience** spectrum:

| Stack | Protocol Level | Built-In Rooms | Auto-Reconnect | Fallback Transport | Concurrency Model | Typical Best Fit |
|---|---|---|---|---|---|---|
| Node.js `ws` | Raw RFC 6455 | No (manual `Map`) | No (client code) | No | Single-thread event loop | High-scale custom protocols, gateways, lowest overhead |
| Node.js `Socket.IO` | Engine.IO + Socket.IO | Yes (+ Namespaces) | Yes (client lib) | HTTP long polling | Single-thread event loop | Rich app features, rapid chat/collab development |
| Python FastAPI | Raw RFC 6455 (Starlette) | No (manual manager) | No (client code) | No | `asyncio` event loop | ML/AI streaming backends, unified REST + WS Python APIs |
| Spring `TextWebSocketHandler` | Raw RFC 6455 | No (manual `Map`) | No (client code) | Optional SockJS | Servlet / thread pool (or WebFlux) | Custom binary/JSON protocols in JVM enterprise apps |
| Spring STOMP | STOMP 1.2 over WS | Yes (`/topic`, `/queue`) | Via STOMP.js | Optional SockJS | Broker + thread pool | Structured enterprise messaging, RabbitMQ/ActiveMQ relay |

---

## 2. Node.js: Raw `ws` vs `Socket.IO`

### Architecture Differences (`ws` vs `Socket.IO` / Engine.IO)

`ws` is a minimal, fast, RFC 6455-compliant WebSocket library. Any standard client -- browser `new WebSocket(...)`, Python `websockets`, Go `gorilla/websocket`, `curl`, or a raw TCP script -- connects to it directly. You own JSON routing, rooms, heartbeats, reconnects, and acknowledgements.

`Socket.IO` is **not** a raw WebSocket server. It is a higher-level messaging framework built on top of **Engine.IO** (its transport layer). Engine.IO adds:
- **HTTP Long-Polling fallback** (starts with long-polling by default and upgrades to WebSocket in the background when proxies allow it).
- **Custom packet framing** (packet type digits, namespaces, ack IDs, binary attachments).
- **Heartbeat negotiation** (`pingInterval` / `pingTimeout` sent in the handshake).

Because of Engine.IO framing, a standard browser `new WebSocket("ws://localhost:3000/socket.io/")` **cannot** communicate with a Socket.IO server -- you must use a matching Socket.IO client library.

| Feature | Raw `ws` | `Socket.IO` |
|---|---|---|
| Raw `new WebSocket()` compatible? | Yes | **No** (speaks Engine.IO) |
| Frame overhead | 2-6 bytes | Higher (Engine.IO + Socket.IO prefix) |
| Rooms & Namespaces | Build yourself | Built in |
| Binary attachments | Raw `Buffer`/`ArrayBuffer` | Mixed JSON + binary attachments |
| Event acknowledgements | Manual `reqId` map | Built-in callback acks |
| Reconnection & fallback | Manual client wrapper | Built-in backoff + polling fallback |
| Multi-node scaling | DIY Redis/NATS pub/sub | Official `@socket.io/redis-adapter` |

### Complete Runnable `ws` Server (Rooms, Reaper, Routing, Drain)

Install: `npm init -y && npm pkg set type=module && npm install ws`

Save as `ws_server.js`:

```javascript
/**
 * ws_server.js - Production-structured raw WebSocket server using Node.js `ws`.
 * Features:
 *   - HTTP server sharing + Origin check during `upgrade`
 *   - Rooms: Map<string, Set<WebSocket>> with clean removal
 *   - Per-socket metadata in WeakMap (prevents leaks when sockets GC)
 *   - Ping/Pong dead-socket reaper (`isAlive` pattern)
 *   - JSON command routing: join, leave, publish, ping, req/res ack
 *   - Slow-consumer `bufferedAmount` protection
 *   - Graceful shutdown sending 1001 Going Away
 */

import http from "node:http";
import crypto from "node:crypto";
import { WebSocketServer, WebSocket } from "ws";

const PORT = Number(process.env.PORT || 8080);
const HEARTBEAT_INTERVAL_MS = 25_000;
const MAX_BUFFERED_BYTES = 1 * 1024 * 1024; // 1 MiB
const MAX_PAYLOAD_BYTES = 256 * 1024;       // 256 KiB
const ALLOWED_ORIGINS = new Set([
  "http://localhost:3000",
  "http://127.0.0.1:3000",
  "https://app.example.com",
]);

/** @type {Map<string, Set<WebSocket>>} */
const rooms = new Map();

/** @type {WeakMap<WebSocket, { id: string, userId: string, isAlive: boolean, rooms: Set<string> }>} */
const metaMap = new WeakMap();

const server = http.createServer((req, res) => {
  if (req.url === "/health") {
    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify({ status: "ok", clients: wss.clients.size, rooms: rooms.size }));
    return;
  }
  res.writeHead(404).end();
});

// noServer: true gives full control over HTTP upgrade auth and Origin validation
const wss = new WebSocketServer({
  noServer: true,
  maxPayload: MAX_PAYLOAD_BYTES,
  perMessageDeflate: false, // disable for low-RAM broadcast workloads
});

function sendJson(ws, message, reqId = undefined) {
  if (ws.readyState !== WebSocket.OPEN) return false;
  if (ws.bufferedAmount > MAX_BUFFERED_BYTES) {
    ws.close(1013, "Slow consumer backpressure limit exceeded");
    return false;
  }
  const envelope = reqId ? { ...message, reqId } : message;
  ws.send(JSON.stringify(envelope));
  return true;
}

function joinRoom(ws, roomName) {
  const meta = metaMap.get(ws);
  if (!meta) return;
  let members = rooms.get(roomName);
  if (!members) {
    members = new Set();
    rooms.set(roomName, members);
  }
  members.add(ws);
  meta.rooms.add(roomName);
}

function leaveRoom(ws, roomName) {
  const meta = metaMap.get(ws);
  const members = rooms.get(roomName);
  if (members) {
    members.delete(ws);
    if (members.size === 0) rooms.delete(roomName);
  }
  if (meta) meta.rooms.delete(roomName);
}

function cleanupSocket(ws) {
  const meta = metaMap.get(ws);
  if (!meta) return;
  for (const roomName of meta.rooms) {
    const members = rooms.get(roomName);
    if (members) {
      members.delete(ws);
      if (members.size === 0) rooms.delete(roomName);
    }
  }
  meta.rooms.clear();
}

function broadcastToRoom(roomName, payload, excludeWs = null) {
  const members = rooms.get(roomName);
  if (!members) return 0;

  // Serialize once for the entire room instead of N times
  const serialized = JSON.stringify(payload);
  let delivered = 0;

  for (const client of members) {
    if (client === excludeWs || client.readyState !== WebSocket.OPEN) continue;
    if (client.bufferedAmount > MAX_BUFFERED_BYTES) {
      client.close(1013, "Slow consumer backpressure limit exceeded");
      continue;
    }
    client.send(serialized);
    delivered += 1;
  }
  return delivered;
}

// Validate Origin and authenticate before completing HTTP 101 upgrade
server.on("upgrade", (req, socket, head) => {
  const origin = req.headers.origin;
  if (origin && !ALLOWED_ORIGINS.has(origin)) {
    socket.write("HTTP/1.1 403 Forbidden\r\nConnection: close\r\n\r\n");
    socket.destroy();
    return;
  }

  const url = new URL(req.url || "/", `http://${req.headers.host || "localhost"}`);
  if (url.pathname !== "/ws") {
    socket.write("HTTP/1.1 404 Not Found\r\nConnection: close\r\n\r\n");
    socket.destroy();
    return;
  }

  // Example token extraction (replace with real JWT/ticket verification in production)
  const userId = url.searchParams.get("userId") || `anon-${crypto.randomUUID().slice(0, 8)}`;

  wss.handleUpgrade(req, socket, head, (ws) => {
    wss.emit("connection", ws, req, userId);
  });
});

wss.on("connection", (ws, _req, userId) => {
  const meta = {
    id: crypto.randomUUID(),
    userId,
    isAlive: true,
    rooms: new Set(),
  };
  metaMap.set(ws, meta);

  // Automatic RFC 6455 Pong handler resets liveness flag
  ws.on("pong", () => {
    meta.isAlive = true;
  });

  sendJson(ws, { type: "welcome", connId: meta.id, userId: meta.userId });

  ws.on("message", (raw, isBinary) => {
    if (isBinary) {
      sendJson(ws, { type: "error", code: "BINARY_UNSUPPORTED" });
      return;
    }

    let msg;
    try {
      msg = JSON.parse(raw.toString("utf8"));
    } catch {
      sendJson(ws, { type: "error", code: "INVALID_JSON" });
      return;
    }

    const reqId = typeof msg.reqId === "string" ? msg.reqId : undefined;

    switch (msg.type) {
      case "ping":
        sendJson(ws, { type: "pong", serverTs: Date.now() }, reqId);
        break;

      case "join": {
        if (typeof msg.room !== "string" || msg.room.length === 0 || msg.room.length > 64) {
          sendJson(ws, { type: "error", code: "INVALID_ROOM" }, reqId);
          return;
        }
        joinRoom(ws, msg.room);
        sendJson(ws, { type: "joined", room: msg.room }, reqId);
        broadcastToRoom(msg.room, { type: "presence", action: "join", userId: meta.userId, room: msg.room }, ws);
        break;
      }

      case "leave":
        if (typeof msg.room === "string") {
          leaveRoom(ws, msg.room);
          sendJson(ws, { type: "left", room: msg.room }, reqId);
          broadcastToRoom(msg.room, { type: "presence", action: "leave", userId: meta.userId, room: msg.room });
        }
        break;

      case "publish": {
        if (!meta.rooms.has(msg.room)) {
          sendJson(ws, { type: "error", code: "NOT_IN_ROOM" }, reqId);
          return;
        }
        const delivered = broadcastToRoom(msg.room, {
          type: "message",
          room: msg.room,
          from: meta.userId,
          data: msg.data,
          ts: Date.now(),
        });
        sendJson(ws, { type: "ack", ok: true, delivered }, reqId);
        break;
      }

      default:
        sendJson(ws, { type: "error", code: "UNKNOWN_TYPE", got: msg.type }, reqId);
    }
  });

  ws.on("close", () => cleanupSocket(ws));
  ws.on("error", (err) => {
    console.error(`[ws error] ${meta.id}:`, err.message);
    cleanupSocket(ws);
  });
});

// Dead-socket reaper: pings every 25s; sockets missing the prior pong are terminated
const reaper = setInterval(() => {
  for (const ws of wss.clients) {
    const meta = metaMap.get(ws);
    if (!meta || !meta.isAlive) {
      cleanupSocket(ws);
      ws.terminate(); // immediate TCP teardown (no waiting for close handshake)
      continue;
    }
    meta.isAlive = false;
    ws.ping(); // emits RFC 6455 opcode 0x9
  }
}, HEARTBEAT_INTERVAL_MS);

// Graceful shutdown: drain active clients with 1001 Going Away
function shutdown(signalName) {
  console.log(`[server] ${signalName} received, draining ${wss.clients.size} sockets...`);
  clearInterval(reaper);

  for (const ws of wss.clients) {
    if (ws.readyState === WebSocket.OPEN) {
      ws.close(1001, "Server shutting down");
    }
  }

  const forceExit = setTimeout(() => {
    for (const ws of wss.clients) ws.terminate();
    process.exit(0);
  }, 5000);
  forceExit.unref();

  wss.close(() => {
    server.close(() => {
      console.log("[server] shutdown complete");
      process.exit(0);
    });
  });
}

process.on("SIGTERM", () => shutdown("SIGTERM"));
process.on("SIGINT", () => shutdown("SIGINT"));

server.listen(PORT, () => {
  console.log(`[server] raw ws listening on ws://localhost:${PORT}/ws`);
});
```

### Understanding Engine.IO Wire Framing

When you inspect a Socket.IO connection in browser DevTools Network -> WS, you do not see raw JSON. You see Engine.IO packet-type prefixes layered underneath Socket.IO packet-type prefixes:

```text
Engine.IO Open (server->client):  0{"sid":"abc123","upgrades":["websocket"],"pingInterval":25000,"pingTimeout":20000}
Engine.IO Ping / Pong:            2   /   3
Engine.IO Probe (upgrade check):  2probe   /   3probe   /   5 (upgrade commit)
Socket.IO Connect (namespace):    40/chat,{"sid":"xyz789"}
Socket.IO Event + Ack ID 7:       42/chat,7["send_message",{"room":"eng","text":"hi"}]
Socket.IO Ack response for ID 7:  43/chat,7[{"ok":true}]
```

Here, leading `4` is Engine.IO packet type `MESSAGE`, `2` is Socket.IO packet type `EVENT`, `/chat,` is the namespace, `7` is the ack correlation ID, and the remainder is the JSON event array. Because of this custom protocol, standard `new WebSocket()` clients receive unreadable frames and fail to answer Engine.IO `2` ping packets.

### Complete Runnable `Socket.IO` Server and Client

Install: `npm install socket.io socket.io-client`

Save as `socketio_server.js`:

```javascript
/**
 * socketio_server.js - Socket.IO server demonstrating namespaces, rooms,
 * middleware auth, acknowledgements, and graceful shutdown.
 */

import http from "node:http";
import { Server } from "socket.io";

const httpServer = http.createServer();
const io = new Server(httpServer, {
  cors: {
    origin: ["http://localhost:3000", "http://127.0.0.1:3000"],
    credentials: true,
  },
  pingInterval: 25_000,
  pingTimeout: 20_000,
  maxHttpBufferSize: 1e6, // 1 MB
});

// Dedicated namespace `/chat` isolates handlers, middleware, and room space
const chatNsp = io.of("/chat");

// Handshake authentication middleware runs before `connection` fires
chatNsp.use((socket, next) => {
  const token = socket.handshake.auth?.token;
  if (!token || typeof token !== "string") {
    return next(new Error("UNAUTHORIZED: missing auth token"));
  }
  // Replace with real JWT verification in production
  socket.data.userId = token.replace(/^demo-/, "") || "guest";
  next();
});

chatNsp.on("connection", (socket) => {
  console.log(`[chat] connected socket=${socket.id} user=${socket.data.userId}`);

  // Join a room with optional acknowledgement callback
  socket.on("room:join", async (roomName, ack) => {
    if (typeof roomName !== "string" || !roomName.trim()) {
      ack?.({ ok: false, error: "Invalid room name" });
      return;
    }
    await socket.join(roomName);
    socket.to(roomName).emit("room:presence", {
      room: roomName,
      userId: socket.data.userId,
      action: "joined",
    });
    ack?.({ ok: true, room: roomName });
  });

  // Event with automatic ack correlation (client waits on callback result)
  socket.on("message:send", (payload, ack) => {
    const { room, text } = payload || {};
    if (!room || !socket.rooms.has(room)) {
      ack?.({ ok: false, error: "Not a member of room" });
      return;
    }
    const event = {
      id: `${Date.now()}-${socket.id.slice(0, 5)}`,
      room,
      from: socket.data.userId,
      text: String(text || ""),
      ts: Date.now(),
    };
    // Broadcast to everyone in room including sender
    chatNsp.to(room).emit("message:new", event);
    ack?.({ ok: true, messageId: event.id });
  });

  // disconnecting fires BEFORE Socket.IO removes socket from rooms
  socket.on("disconnecting", (reason) => {
    for (const room of socket.rooms) {
      if (room === socket.id) continue; // ignore default private room
      socket.to(room).emit("room:presence", {
        room,
        userId: socket.data.userId,
        action: "left",
        reason,
      });
    }
  });

  socket.on("disconnect", (reason) => {
    console.log(`[chat] disconnected socket=${socket.id} reason=${reason}`);
  });
});

// Separate namespace for admin metrics without mixing events with `/chat`
const adminNsp = io.of("/admin");
adminNsp.on("connection", (socket) => {
  const timer = setInterval(() => {
    socket.emit("metrics", { chatConnections: chatNsp.sockets.size, ts: Date.now() });
  }, 2000);
  socket.on("disconnect", () => clearInterval(timer));
});

process.on("SIGTERM", () => {
  io.close(() => process.exit(0));
});

httpServer.listen(3001, () => {
  console.log("[socketio] listening on http://localhost:3001 (namespaces: /chat, /admin)");
});
```

Matching client (`socketio_client.js`):

```javascript
import { io } from "socket.io-client";

const socket = io("http://localhost:3001/chat", {
  auth: { token: "demo-alice" },
  reconnection: true,
  reconnectionAttempts: Infinity,
  reconnectionDelay: 500,
  reconnectionDelayMax: 10_000,
  randomizationFactor: 0.5, // built-in jitter
});

socket.on("connect", async () => {
  console.log("connected via transport:", socket.io.engine.transport.name);
  const joinAck = await socket.emitWithAck("room:join", "engineering");
  console.log("join ack:", joinAck);

  const sendAck = await socket.emitWithAck("message:send", {
    room: "engineering",
    text: "Hello from Socket.IO client!",
  });
  console.log("send ack:", sendAck);
});

socket.on("message:new", (msg) => console.log("message:", msg));
socket.on("connect_error", (err) => console.error("connect_error:", err.message));
```

---

## 3. Python: FastAPI and `asyncio`

### Designing an Async `ConnectionManager` with Bounded Queues

In `asyncio`, every coroutine runs cooperatively on a single event loop thread. You do not need OS mutexes (`threading.Lock`) between coroutines, *unless* you cross thread boundaries -- **but** you must guard against two classic `asyncio` failure modes:
1. **Mutating a `set`/`dict` during `await`**: If `broadcast()` iterates directly over `self.rooms[room]` while `await ws.send_json(...)` yields control, another coroutine disconnecting can modify the set mid-iteration (`RuntimeError: Set changed size during iteration`). Always iterate over a snapshot (`list(members)`).
2. **Slow-consumer head-of-line blocking**: If `broadcast()` sequentially `await`s `ws.send_json()` on every client, a single stalled client stalls the entire room. Give each connected client a bounded `asyncio.Queue` drained by its own writer task; `broadcast()` uses `put_nowait()` and schedules slow-consumer disconnect when the queue overflows.

### Complete Runnable FastAPI Server (Rooms, Concurrent Tasks, Lifespan Drain)

Install: `pip install fastapi uvicorn`

Run: `uvicorn fastapi_ws_server:app --host 0.0.0.0 --port 8000`

```python
"""
fastapi_ws_server.py - Production-structured FastAPI WebSocket server.
Features:
  - Async ConnectionManager with room membership and snapshot iteration
  - Bounded per-connection asyncio.Queue writer task (isolates slow consumers)
  - Concurrent receive loop + background server producer task (FIRST_COMPLETED)
  - Proper WebSocketDisconnect and CancelledError cleanup
  - Lifespan hook sending 1001 Going Away on shutdown
"""

from __future__ import annotations

import asyncio
import json
import time
import uuid
from contextlib import asynccontextmanager
from dataclasses import dataclass, field
from typing import Any

from fastapi import FastAPI, Query, WebSocket, WebSocketDisconnect, status

MAX_OUTBOUND_QUEUE = 128
HEARTBEAT_SEC = 20.0


@dataclass(eq=False)
class ClientConnection:
    conn_id: str
    user_id: str
    websocket: WebSocket
    queue: asyncio.Queue[dict[str, Any]] = field(
        default_factory=lambda: asyncio.Queue(maxsize=MAX_OUTBOUND_QUEUE)
    )
    rooms: set[str] = field(default_factory=set)
    closed: bool = False


class ConnectionManager:
    def __init__(self) -> None:
        self.connections: dict[str, ClientConnection] = {}
        self.rooms: dict[str, set[ClientConnection]] = {}

    async def connect(self, websocket: WebSocket, user_id: str) -> ClientConnection:
        await websocket.accept()
        client = ClientConnection(
            conn_id=str(uuid.uuid4()),
            user_id=user_id,
            websocket=websocket,
        )
        self.connections[client.conn_id] = client
        return client

    def disconnect(self, client: ClientConnection) -> None:
        if client.closed:
            return
        client.closed = True
        self.connections.pop(client.conn_id, None)
        for room in list(client.rooms):
            self.leave_room(client, room)

    def join_room(self, client: ClientConnection, room: str) -> None:
        self.rooms.setdefault(room, set()).add(client)
        client.rooms.add(room)

    def leave_room(self, client: ClientConnection, room: str) -> None:
        members = self.rooms.get(room)
        if members is not None:
            members.discard(client)
            if not members:
                self.rooms.pop(room, None)
        client.rooms.discard(room)

    async def send_personal(self, client: ClientConnection, message: dict[str, Any]) -> bool:
        if client.closed:
            return False
        try:
            client.queue.put_nowait(message)
            return True
        except asyncio.QueueFull:
            # Slow consumer exceeded outbound buffer cap
            asyncio.create_task(self._drop_slow_client(client))
            return False

    async def broadcast_room(
        self,
        room: str,
        message: dict[str, Any],
        exclude: ClientConnection | None = None,
    ) -> int:
        members = list(self.rooms.get(room, ()))
        queued = 0
        for member in members:
            if member is exclude:
                continue
            if await self.send_personal(member, message):
                queued += 1
        return queued

    async def _drop_slow_client(self, client: ClientConnection) -> None:
        try:
            await client.websocket.close(
                code=status.WS_1013_TRY_AGAIN_LATER,
                reason="Outbound queue overflow",
            )
        except Exception:
            pass
        finally:
            self.disconnect(client)

    async def drain_all(self) -> None:
        for client in list(self.connections.values()):
            try:
                await client.websocket.close(
                    code=status.WS_1001_GOING_AWAY,
                    reason="Server shutting down",
                )
            except Exception:
                pass
            finally:
                self.disconnect(client)


manager = ConnectionManager()


@asynccontextmanager
async def lifespan(_app: FastAPI):
    yield
    await manager.drain_all()


app = FastAPI(lifespan=lifespan)


async def writer_loop(client: ClientConnection) -> None:
    """Sole coroutine permitted to write to client.websocket."""
    while not client.closed:
        message = await client.queue.get()
        await client.websocket.send_json(message)


async def receiver_loop(client: ClientConnection) -> None:
    """Reads and routes client JSON commands."""
    while True:
        raw = await client.websocket.receive_text()
        try:
            msg = json.loads(raw)
        except json.JSONDecodeError:
            await manager.send_personal(client, {"type": "error", "code": "INVALID_JSON"})
            continue

        msg_type = msg.get("type")
        req_id = msg.get("reqId")

        if msg_type == "ping":
            await manager.send_personal(
                client, {"type": "pong", "ts": time.time(), "reqId": req_id}
            )
        elif msg_type == "join":
            room = msg.get("room")
            if isinstance(room, str) and 1 <= len(room) <= 64:
                manager.join_room(client, room)
                await manager.send_personal(
                    client, {"type": "joined", "room": room, "reqId": req_id}
                )
                await manager.broadcast_room(
                    room,
                    {"type": "presence", "action": "join", "user": client.user_id, "room": room},
                    exclude=client,
                )
        elif msg_type == "leave":
            room = msg.get("room")
            if isinstance(room, str):
                manager.leave_room(client, room)
                await manager.send_personal(
                    client, {"type": "left", "room": room, "reqId": req_id}
                )
        elif msg_type == "publish":
            room = msg.get("room")
            if room not in client.rooms:
                await manager.send_personal(
                    client, {"type": "error", "code": "NOT_IN_ROOM", "reqId": req_id}
                )
                continue
            count = await manager.broadcast_room(
                room,
                {
                    "type": "message",
                    "room": room,
                    "from": client.user_id,
                    "data": msg.get("data"),
                    "ts": time.time(),
                },
            )
            await manager.send_personal(
                client, {"type": "ack", "delivered": count, "reqId": req_id}
            )


async def heartbeat_producer(client: ClientConnection) -> None:
    """Example background producer pushing periodic updates on the same socket."""
    seq = 0
    while not client.closed:
        await asyncio.sleep(HEARTBEAT_SEC)
        seq += 1
        await manager.send_personal(
            client, {"type": "heartbeat", "seq": seq, "ts": time.time()}
        )


@app.get("/health")
async def health() -> dict[str, Any]:
    return {
        "connections": len(manager.connections),
        "rooms": {name: len(members) for name, members in manager.rooms.items()},
    }


@app.websocket("/ws")
async def websocket_endpoint(
    websocket: WebSocket,
    user_id: str = Query(default="guest"),
    initial_room: str | None = Query(default=None),
) -> None:
    # Validate Origin before accept() if serving browser clients with cookies
    client = await manager.connect(websocket, user_id=user_id)
    if initial_room:
        manager.join_room(client, initial_room)

    await manager.send_personal(
        client, {"type": "welcome", "connId": client.conn_id, "userId": client.user_id}
    )

    tasks = [
        asyncio.create_task(receiver_loop(client), name=f"recv-{client.conn_id}"),
        asyncio.create_task(writer_loop(client), name=f"send-{client.conn_id}"),
        asyncio.create_task(heartbeat_producer(client), name=f"hb-{client.conn_id}"),
    ]

    try:
        # Stop ALL sibling tasks as soon as any task exits (e.g. client disconnects)
        done, pending = await asyncio.wait(tasks, return_when=asyncio.FIRST_COMPLETED)
        for task in pending:
            task.cancel()
        await asyncio.gather(*pending, return_exceptions=True)

        for task in done:
            exc = task.exception()
            if isinstance(exc, WebSocketDisconnect):
                print(f"[disconnect] {client.conn_id} code={exc.code}")
            elif exc is not None:
                print(f"[task error] {client.conn_id}: {exc!r}")
    finally:
        manager.disconnect(client)
```

### Handling `WebSocketDisconnect` and Concurrent Task Cancellation

Why `asyncio.wait(..., FIRST_COMPLETED)` (or Python 3.11+ `asyncio.TaskGroup` with exception handling) matters:
- If you naively call `await asyncio.gather(receiver_loop(), heartbeat_producer())`, when the client disconnects `receiver_loop()` raises `WebSocketDisconnect`, but `heartbeat_producer()` keeps running forever unless explicitly cancelled -- leaking one background task per disconnected client!
- Cancelling `pending` and awaiting `asyncio.gather(*pending, return_exceptions=True)` ensures zero leaked tasks and guarantees `finally: manager.disconnect(client)` removes the socket from every room immediately.

---

## 4. Java: Spring Boot Raw WebSocket and STOMP

Spring Boot supports two distinct WebSocket programming models:
1. **Low-level `TextWebSocketHandler` / `BinaryWebSocketHandler`**: direct access to RFC 6455 `WebSocketSession` frames.
2. **STOMP over WebSocket (`@EnableWebSocketMessageBroker`)**: a text-based messaging subprotocol layered on top of WebSockets with destination routing, pub/sub topics, private user queues, and optional external broker relays (RabbitMQ, ActiveMQ).

### Raw `TextWebSocketHandler` with Thread-Safe Session Management

In servlet-based Spring Boot (Tomcat/Jetty), multiple HTTP/WS worker threads invoke `afterConnectionEstablished`, `handleTextMessage`, `afterConnectionClosed`, and scheduled broadcast threads concurrently. Two thread-safety requirements are mandatory:
- Store sessions and room memberships in `ConcurrentHashMap` and `ConcurrentHashMap.newKeySet()`.
- Wrap each `WebSocketSession` with `ConcurrentWebSocketSessionDecorator` because **standard JSR-356 / Spring `WebSocketSession.sendMessage()` is NOT thread-safe** -- concurrent writes from two threads throw `IllegalStateException: TEXT_FULL_WRITING` and corrupt frames.

```java
package com.example.realtime.raw;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.socket.CloseStatus;
import org.springframework.web.socket.TextMessage;
import org.springframework.web.socket.WebSocketSession;
import org.springframework.web.socket.config.annotation.EnableWebSocket;
import org.springframework.web.socket.config.annotation.WebSocketConfigurer;
import org.springframework.web.socket.config.annotation.WebSocketHandlerRegistry;
import org.springframework.web.socket.handler.ConcurrentWebSocketSessionDecorator;
import org.springframework.web.socket.handler.TextWebSocketHandler;

import java.io.IOException;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

@Configuration
@EnableWebSocket
public class RawWebSocketConfig implements WebSocketConfigurer {
    private final ChatTextWebSocketHandler handler;

    public RawWebSocketConfig(ChatTextWebSocketHandler handler) {
        this.handler = handler;
    }

    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
        registry.addHandler(handler, "/ws/raw")
                .setAllowedOriginPatterns("https://app.example.com", "http://localhost:3000");
    }
}

@org.springframework.stereotype.Component
class ChatTextWebSocketHandler extends TextWebSocketHandler {
    private static final int SEND_TIME_LIMIT_MS = 5_000;
    private static final int BUFFER_SIZE_LIMIT_BYTES = 512 * 1024;

    private final ObjectMapper mapper = new ObjectMapper();
    private final Map<String, WebSocketSession> sessions = new ConcurrentHashMap<>();
    private final Map<String, Set<String>> rooms = new ConcurrentHashMap<>();
    private final Map<String, Set<String>> sessionRooms = new ConcurrentHashMap<>();

    @Override
    public void afterConnectionEstablished(WebSocketSession rawSession) {
        // Decorator serializes writes and enforces send time + buffer limits
        WebSocketSession safeSession = new ConcurrentWebSocketSessionDecorator(
                rawSession, SEND_TIME_LIMIT_MS, BUFFER_SIZE_LIMIT_BYTES);
        sessions.put(rawSession.getId(), safeSession);
        sessionRooms.put(rawSession.getId(), ConcurrentHashMap.newKeySet());
    }

    @Override
    protected void handleTextMessage(WebSocketSession rawSession, TextMessage message) throws IOException {
        JsonNode json = mapper.readTree(message.getPayload());
        String type = json.path("type").asText();
        String room = json.path("room").asText();
        String sid = rawSession.getId();

        switch (type) {
            case "join" -> {
                rooms.computeIfAbsent(room, k -> ConcurrentHashMap.newKeySet()).add(sid);
                sessionRooms.computeIfAbsent(sid, k -> ConcurrentHashMap.newKeySet()).add(room);
                sendSafe(sid, "{\"type\":\"joined\",\"room\":\"" + room + "\"}");
            }
            case "publish" -> {
                Set<String> members = rooms.getOrDefault(room, Set.of());
                String payload = mapper.writeValueAsString(Map.of(
                        "type", "message",
                        "room", room,
                        "from", sid,
                        "data", json.path("data")
                ));
                for (String memberId : members) {
                    sendSafe(memberId, payload);
                }
            }
            default -> sendSafe(sid, "{\"type\":\"error\",\"code\":\"UNKNOWN_TYPE\"}");
        }
    }

    private void sendSafe(String sessionId, String payload) {
        WebSocketSession session = sessions.get(sessionId);
        if (session == null || !session.isOpen()) return;
        try {
            session.sendMessage(new TextMessage(payload));
        } catch (IOException ex) {
            cleanup(sessionId);
        }
    }

    @Override
    public void handleTransportError(WebSocketSession session, Throwable exception) {
        cleanup(session.getId());
    }

    @Override
    public void afterConnectionClosed(WebSocketSession session, CloseStatus status) {
        cleanup(session.getId());
    }

    private void cleanup(String sessionId) {
        sessions.remove(sessionId);
        Set<String> joined = sessionRooms.remove(sessionId);
        if (joined != null) {
            for (String room : joined) {
                Set<String> members = rooms.get(room);
                if (members != null) {
                    members.remove(sessionId);
                    if (members.isEmpty()) rooms.remove(room, members);
                }
            }
        }
    }
}
```

### STOMP over WebSocket Architecture

**STOMP** (Simple Text Oriented Messaging Protocol) adds semantic messaging verbs (`CONNECT`, `SUBSCRIBE`, `SEND`, `MESSAGE`, `ACK`, `DISCONNECT`) and destination headers inside WebSocket text frames:

```text
Client -> Server:
  SEND
  destination:/app/chat.send
  content-type:application/json

  {"room":"general","text":"hello"}\0

Server -> Subscribers of /topic/rooms.general:
  MESSAGE
  destination:/topic/rooms.general
  subscription:sub-0

  {"from":"alice","text":"hello"}\0
```

Destination prefix routing in Spring STOMP:
- **`/app/...`**: Routed to `@MessageMapping` controller methods for business logic, validation, and persistence.
- **`/topic/...`**: Broadcast pub-sub channel handled by the message broker (1-to-many).
- **`/queue/...`**: Point-to-point queue channel handled by the message broker (1-to-1 / user notifications).
- **`/user/...`**: Special prefix rewritten by `UserDestinationMessageHandler` into a unique per-session destination such as `/queue/notifications-user<sessionId>` so private messages reach all tabs belonging to an authenticated `Principal`.

### Complete Runnable Spring Boot STOMP Configuration and Controller

Maven dependency: `spring-boot-starter-websocket`

```java
package com.example.realtime.stomp;

import org.springframework.context.annotation.Configuration;
import org.springframework.messaging.simp.config.MessageBrokerRegistry;
import org.springframework.web.socket.config.annotation.EnableWebSocketMessageBroker;
import org.springframework.web.socket.config.annotation.StompEndpointRegistry;
import org.springframework.web.socket.config.annotation.WebSocketMessageBrokerConfigurer;

@Configuration
@EnableWebSocketMessageBroker
public class StompWebSocketConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws/stomp")
                .setAllowedOriginPatterns("https://app.example.com", "http://localhost:3000");
        // Optional legacy fallback (note: SockJS wraps URLs under /info, /websocket, etc.)
        // .withSockJS();
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        // In-memory simple broker for single-node setups.
        // For multi-node scale, swap to enableStompBrokerRelay("/topic", "/queue") (RabbitMQ/ActiveMQ).
        registry.enableSimpleBroker("/topic", "/queue")
                .setHeartbeatValue(new long[]{15_000, 15_000});
        registry.setApplicationDestinationPrefixes("/app");
        registry.setUserDestinationPrefix("/user");
    }
}
```

Controller and DTO records:

```java
package com.example.realtime.stomp;

import org.springframework.messaging.handler.annotation.DestinationVariable;
import org.springframework.messaging.handler.annotation.MessageExceptionHandler;
import org.springframework.messaging.handler.annotation.MessageMapping;
import org.springframework.messaging.handler.annotation.Payload;
import org.springframework.messaging.handler.annotation.SendTo;
import org.springframework.messaging.simp.SimpMessagingTemplate;
import org.springframework.messaging.simp.annotation.SendToUser;
import org.springframework.stereotype.Controller;

import java.security.Principal;
import java.time.Instant;

record ChatInbound(String text) {}
record DirectInbound(String recipientUsername, String text) {}
record ChatOutbound(String from, String text, Instant timestamp) {}

@Controller
public class StompChatController {
    private final SimpMessagingTemplate messagingTemplate;

    public StompChatController(SimpMessagingTemplate messagingTemplate) {
        this.messagingTemplate = messagingTemplate;
    }

    // Client sends to /app/rooms/{roomId}.send -> broadcast to /topic/rooms.{roomId}
    @MessageMapping("/rooms/{roomId}.send")
    @SendTo("/topic/rooms.{roomId}")
    public ChatOutbound sendToRoom(
            @DestinationVariable String roomId,
            @Payload ChatInbound payload,
            Principal principal) {
        String sender = principal != null ? principal.getName() : "anonymous";
        return new ChatOutbound(sender, payload.text(), Instant.now());
    }

    // Client sends to /app/dm.send -> private delivery to recipient's /user/queue/messages
    @MessageMapping("/dm.send")
    public void sendPrivateMessage(@Payload DirectInbound payload, Principal principal) {
        String sender = principal != null ? principal.getName() : "anonymous";
        ChatOutbound outbound = new ChatOutbound(sender, payload.text(), Instant.now());

        // Internally resolves /user/{recipient}/queue/messages -> active session queues
        messagingTemplate.convertAndSendToUser(
                payload.recipientUsername(),
                "/queue/messages",
                outbound
        );
    }

    // Scoped error replies sent only to the offending caller
    @MessageExceptionHandler(IllegalArgumentException.class)
    @SendToUser("/queue/errors")
    public String handleBadInput(IllegalArgumentException ex) {
        return ex.getMessage();
    }
}
```

### Authenticating STOMP `CONNECT` Frames with `ChannelInterceptor`

Because browsers cannot attach custom `Authorization` headers to the initial `new WebSocket()` upgrade request, STOMP clients commonly pass the JWT inside the STOMP `CONNECT` frame headers (`Authorization: Bearer <jwt>`), which Spring intercepts on the inbound client channel:

```java
package com.example.realtime.stomp;

import org.springframework.context.annotation.Configuration;
import org.springframework.messaging.Message;
import org.springframework.messaging.MessageChannel;
import org.springframework.messaging.simp.config.ChannelRegistration;
import org.springframework.messaging.simp.stomp.StompCommand;
import org.springframework.messaging.simp.stomp.StompHeaderAccessor;
import org.springframework.messaging.support.ChannelInterceptor;
import org.springframework.messaging.support.MessageHeaderAccessor;
import org.springframework.web.socket.config.annotation.WebSocketMessageBrokerConfigurer;

import java.security.Principal;

@Configuration
public class StompAuthChannelConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void configureClientInboundChannel(ChannelRegistration registration) {
        registration.interceptors(new ChannelInterceptor() {
            @Override
            public Message<?> preSend(Message<?> message, MessageChannel channel) {
                StompHeaderAccessor accessor =
                        MessageHeaderAccessor.getAccessor(message, StompHeaderAccessor.class);
                if (accessor != null && StompCommand.CONNECT.equals(accessor.getCommand())) {
                    String authHeader = accessor.getFirstNativeHeader("Authorization");
                    if (authHeader == null || !authHeader.startsWith("Bearer ")) {
                        throw new IllegalArgumentException("Missing Bearer token on STOMP CONNECT");
                    }
                    String token = authHeader.substring("Bearer ".length());
                    // Replace with real JWT signature + expiry validation
                    String username = validateAndExtractUsername(token);
                    Principal user = () -> username;
                    accessor.setUser(user);
                }
                return message;
            }

            private String validateAndExtractUsername(String token) {
                if (token.isBlank()) throw new IllegalArgumentException("Empty token");
                return token; // placeholder
            }
        });
    }
}
```

Once `accessor.setUser(user)` binds the `Principal`, `SimpMessagingTemplate.convertAndSendToUser(username, "/queue/messages", ...)` automatically routes private messages across every WebSocket session owned by that user.

---

## 5. Resilient Browser Client (`WebSocket` API)

Raw browser `new WebSocket(url)` provides zero reconnection, zero outbound buffering while reconnecting, zero client-side timeout detection, and zero request/response correlation. Production browser clients wrap `WebSocket` inside a disciplined state machine.

### Connection State Machine

```text
               connect()
  [ IDLE ] ----------------> [ CONNECTING ]
     ^                            |
     | close()         onopen     |  onclose (unclean / network drop)
     |                            v         |
  [ CLOSED ] <--- [ CLOSING ]  [ OPEN ] ----+----> [ RECONNECTING ]
                                                     |          ^
                                  backoff timer fires|          | fail
                                                     v          |
                                                [ CONNECTING ]--+
```

### Exponential Backoff and Full Jitter

When a server restarts with 50,000 connected clients, naive fixed-interval reconnects (every 2 seconds) create a synchronized **thundering herd** that crashes the recovering server repeatedly. Exponential backoff spreads retries across time, and **random jitter** breaks synchronization across clients:

- **Deterministic exponential backoff**: `cap = min(maxDelayMs, baseDelayMs * 2 ** attempt)` (still synchronizes clients that disconnected together!)
- **Full jitter (AWS recommended)**:
  ```text
  delay = random() * min(maxDelayMs, baseDelayMs * 2 ** attempt)
  ```
- **Equal jitter**:
  ```text
  half = min(maxDelayMs, baseDelayMs * 2 ** attempt) / 2
  delay = half + random() * half
  ```

### Complete TypeScript Resilient WebSocket Client

Save as `resilient_ws_client.ts`:

```typescript
export type ClientState =
  | "IDLE"
  | "CONNECTING"
  | "OPEN"
  | "RECONNECTING"
  | "CLOSING"
  | "CLOSED";

export interface ResilientWsOptions {
  url: string;
  protocols?: string | string[];
  baseDelayMs?: number;        // initial backoff ceiling (default 500ms)
  maxDelayMs?: number;         // max backoff ceiling (default 30_000ms)
  maxQueueSize?: number;       // outbound buffer limit while offline
  heartbeatIntervalMs?: number;// app-level ping cadence (default 20_000ms)
  heartbeatTimeoutMs?: number; // force reconnect if silent (default 10_000ms)
  maxRetries?: number;         // Infinity by default
  onStateChange?: (state: ClientState) => void;
}

type MessageHandler = (payload: any) => void;

interface PendingRequest {
  resolve: (value: any) => void;
  reject: (err: Error) => void;
  timer: ReturnType<typeof setTimeout>;
}

export class ResilientWebSocketClient {
  private ws: WebSocket | null = null;
  private state: ClientState = "IDLE";
  private attempt = 0;
  private manualClose = false;

  private reconnectTimer: ReturnType<typeof setTimeout> | null = null;
  private heartbeatTimer: ReturnType<typeof setInterval> | null = null;
  private timeoutTimer: ReturnType<typeof setTimeout> | null = null;

  private outboundQueue: string[] = [];
  private handlers = new Map<string, Set<MessageHandler>>();
  private pendingRequests = new Map<string, PendingRequest>();

  private readonly opts: Required<Omit<ResilientWsOptions, "protocols" | "onStateChange">> & {
    protocols?: string | string[];
    onStateChange?: (state: ClientState) => void;
  };

  constructor(options: ResilientWsOptions) {
    this.opts = {
      baseDelayMs: 500,
      maxDelayMs: 30_000,
      maxQueueSize: 200,
      heartbeatIntervalMs: 20_000,
      heartbeatTimeoutMs: 10_000,
      maxRetries: Infinity,
      ...options,
    };

    if (typeof window !== "undefined") {
      window.addEventListener("online", this.handleNetworkOnline);
    }
  }

  public getState(): ClientState {
    return this.state;
  }

  public connect(): void {
    if (this.state === "CONNECTING" || this.state === "OPEN") return;
    this.manualClose = false;
    this.clearReconnectTimer();
    this.transition("CONNECTING");

    const ws = this.opts.protocols
      ? new WebSocket(this.opts.url, this.opts.protocols)
      : new WebSocket(this.opts.url);
    this.ws = ws;

    ws.onopen = () => {
      if (this.ws !== ws) return;
      this.attempt = 0;
      this.transition("OPEN");
      this.flushQueue();
      this.startHeartbeat();
    };

    ws.onmessage = (event) => {
      if (this.ws !== ws) return;
      this.resetHeartbeatWatchdog();

      if (typeof event.data !== "string") {
        this.emit("binary", event.data);
        return;
      }

      let msg: any;
      try {
        msg = JSON.parse(event.data);
      } catch {
        this.emit("raw", event.data);
        return;
      }

      // Resolve correlated request/response promises first
      if (typeof msg.reqId === "string" && this.pendingRequests.has(msg.reqId)) {
        const pending = this.pendingRequests.get(msg.reqId)!;
        clearTimeout(pending.timer);
        this.pendingRequests.delete(msg.reqId);
        if (msg.type === "error") {
          pending.reject(new Error(msg.code || "SERVER_ERROR"));
        } else {
          pending.resolve(msg);
        }
        return;
      }

      if (msg.type === "pong") return;
      this.emit(msg.type || "message", msg);
    };

    ws.onerror = () => {
      // Browsers always emit `onclose` after `onerror`; reconnection runs there.
    };

    ws.onclose = (event) => {
      if (this.ws !== ws) return;
      this.ws = null;
      this.stopHeartbeat();
      this.rejectAllPending(new Error(`Socket closed (${event.code})`));

      if (this.manualClose || event.code === 1000) {
        this.transition("CLOSED");
        return;
      }
      this.scheduleReconnect();
    };
  }

  public send(type: string, payload: Record<string, unknown> = {}): boolean {
    const encoded = JSON.stringify({ type, ...payload });
    if (this.ws && this.ws.readyState === WebSocket.OPEN) {
      this.ws.send(encoded);
      return true;
    }

    // Queue while connecting or reconnecting; evict oldest when full
    if (this.outboundQueue.length >= this.opts.maxQueueSize) {
      this.outboundQueue.shift();
    }
    this.outboundQueue.push(encoded);
    return false;
  }

  public request<T = any>(
    type: string,
    payload: Record<string, unknown> = {},
    timeoutMs = 5_000
  ): Promise<T> {
    const reqId =
      typeof crypto !== "undefined" && crypto.randomUUID
        ? crypto.randomUUID()
        : `${Date.now()}-${Math.random().toString(16).slice(2)}`;

    return new Promise<T>((resolve, reject) => {
      const timer = setTimeout(() => {
        this.pendingRequests.delete(reqId);
        reject(new Error(`Request '${type}' timed out after ${timeoutMs}ms`));
      }, timeoutMs);

      this.pendingRequests.set(reqId, { resolve, reject, timer });
      const encoded = JSON.stringify({ type, reqId, ...payload });

      if (this.ws && this.ws.readyState === WebSocket.OPEN) {
        this.ws.send(encoded);
      } else {
        this.outboundQueue.push(encoded);
      }
    });
  }

  public on(eventType: string, handler: MessageHandler): () => void {
    let set = this.handlers.get(eventType);
    if (!set) {
      set = new Set();
      this.handlers.set(eventType, set);
    }
    set.add(handler);
    return () => this.off(eventType, handler);
  }

  public off(eventType: string, handler: MessageHandler): void {
    this.handlers.get(eventType)?.delete(handler);
  }

  public close(code = 1000, reason = "Client closed"): void {
    this.manualClose = true;
    this.clearReconnectTimer();
    this.stopHeartbeat();
    this.outboundQueue = [];
    this.rejectAllPending(new Error("Client closed"));

    if (typeof window !== "undefined") {
      window.removeEventListener("online", this.handleNetworkOnline);
    }

    if (this.ws && (this.ws.readyState === WebSocket.OPEN || this.ws.readyState === WebSocket.CONNECTING)) {
      this.transition("CLOSING");
      this.ws.close(code, reason);
    } else {
      this.transition("CLOSED");
    }
  }

  private scheduleReconnect(): void {
    if (this.attempt >= this.opts.maxRetries) {
      this.transition("CLOSED");
      return;
    }

    this.transition("RECONNECTING");
    const cap = Math.min(this.opts.maxDelayMs, this.opts.baseDelayMs * 2 ** this.attempt);
    const delayMs = Math.floor(Math.random() * cap); // Full jitter
    this.attempt += 1;

    this.reconnectTimer = setTimeout(() => {
      this.reconnectTimer = null;
      this.connect();
    }, delayMs);
  }

  private startHeartbeat(): void {
    this.stopHeartbeat();
    this.heartbeatTimer = setInterval(() => {
      if (!this.ws || this.ws.readyState !== WebSocket.OPEN) return;
      this.ws.send(JSON.stringify({ type: "ping", clientTs: Date.now() }));
      if (!this.timeoutTimer) {
        this.timeoutTimer = setTimeout(() => {
          // Force abnormal close to trigger reconnect path on silent hang
          this.ws?.close();
        }, this.opts.heartbeatTimeoutMs);
      }
    }, this.opts.heartbeatIntervalMs);
  }

  private resetHeartbeatWatchdog(): void {
    if (this.timeoutTimer) {
      clearTimeout(this.timeoutTimer);
      this.timeoutTimer = null;
    }
  }

  private stopHeartbeat(): void {
    if (this.heartbeatTimer) {
      clearInterval(this.heartbeatTimer);
      this.heartbeatTimer = null;
    }
    this.resetHeartbeatWatchdog();
  }

  private flushQueue(): void {
    while (this.ws && this.ws.readyState === WebSocket.OPEN && this.outboundQueue.length > 0) {
      const next = this.outboundQueue.shift()!;
      this.ws.send(next);
    }
  }

  private clearReconnectTimer(): void {
    if (this.reconnectTimer) {
      clearTimeout(this.reconnectTimer);
      this.reconnectTimer = null;
    }
  }

  private rejectAllPending(err: Error): void {
    for (const [, pending] of this.pendingRequests) {
      clearTimeout(pending.timer);
      pending.reject(err);
    }
    this.pendingRequests.clear();
  }

  private handleNetworkOnline = (): void => {
    if (this.state === "RECONNECTING" && !this.manualClose) {
      this.attempt = 0;
      this.clearReconnectTimer();
      this.connect();
    }
  };

  private emit(eventType: string, payload: any): void {
    const listeners = this.handlers.get(eventType);
    if (!listeners) return;
    for (const fn of listeners) fn(payload);
  }

  private transition(next: ClientState): void {
    if (this.state === next) return;
    this.state = next;
    this.opts.onStateChange?.(next);
  }
}
```

### Usage Example

```typescript
const client = new ResilientWebSocketClient({
  url: "ws://localhost:8080/ws?userId=alice",
  onStateChange: (state) => console.log("[ws state]", state),
});

client.on("message", (msg) => console.log(`[${msg.room}] ${msg.from}:`, msg.data));
client.on("presence", (p) => console.log("presence:", p));

client.connect();

// Safe to call immediately: queued while CONNECTING and flushed on OPEN
const joinRes = await client.request("join", { room: "general" });
console.log("joined:", joinRes);

const pubRes = await client.request("publish", { room: "general", data: "Hello team" });
console.log("delivered to:", pubRes.delivered);
```
