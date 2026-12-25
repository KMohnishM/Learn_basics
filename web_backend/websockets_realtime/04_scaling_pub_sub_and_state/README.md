# Scaling WebSockets: Pub/Sub, Distributed State, and Resilience

Moving a WebSocket server from a single local process to 100,000+ concurrent connections across multiple nodes introduces systems problems that stateless REST APIs rarely face. Every client pins a live TCP socket, kernel buffers, TLS state, and subscription metadata to a specific server instance — yet messages must flow seamlessly between users connected to completely different machines.

This module covers the mechanics of scaling stateful real-time infrastructure: OS and memory bottlenecks, sticky sessions vs cross-node routing, the Redis Pub/Sub backplane (including Redis 7.0 Sharded Pub/Sub), durable event logs with Redis Streams and Kafka, scalable presence and typing indicators, thundering herd defense during deploys, and gapless message ordering with idempotent client recovery.

---

## Table of Contents

1. [Why Scaling WebSockets Is Hard](#1-why-scaling-websockets-is-hard)
   - [Per-Socket Memory Math (C100K Reality Check)](#11-per-socket-memory-math-c100k-reality-check)
   - [OS Kernel Limits and Linux Tuning](#12-os-kernel-limits-and-linux-tuning)
2. [Load Balancing and Sticky Sessions](#2-load-balancing-and-sticky-sessions)
   - [Why Multi-Step Handshakes Require Stickiness](#21-why-multi-step-handshakes-require-stickiness)
   - [`ip_hash` vs Cookie Affinity](#22-ip_hash-vs-cookie-affinity)
   - [What Sticky Sessions Do NOT Solve](#23-what-sticky-sessions-do-not-solve)
3. [The Redis Pub/Sub Backplane](#3-the-redis-pubsub-backplane)
   - [Architecture Overview](#31-architecture-overview)
   - [Classic Pub/Sub vs Redis 7.0 Sharded Pub/Sub](#32-classic-pubsub-vs-redis-70-sharded-pubsub)
   - [Runnable Python (`redis.asyncio` + FastAPI) Multi-Node Broadcaster](#33-runnable-python-redisasyncio--fastapi-multi-node-broadcaster)
   - [Runnable Node.js (`@socket.io/redis-adapter`) Setup](#34-runnable-nodejs-socketioredis-adapter-setup)
   - [Runnable Java (Spring Boot) Redis Pub/Sub Bridge](#35-runnable-java-spring-boot-redis-pubsub-bridge)
4. [Redis Streams and Kafka for Durable Real-Time](#4-redis-streams-and-kafka-for-durable-real-time)
   - [When Pub/Sub Is Not Enough](#41-when-pubsub-is-not-enough)
   - [Runnable Redis Streams Gateway & Replay (Python)](#42-runnable-redis-streams-gateway--replay-python)
   - [Kafka Backplane Pattern](#43-kafka-backplane-pattern)
5. [Presence and Typing Indicators at Scale](#5-presence-and-typing-indicators-at-scale)
   - [Why Naive SQL Presence Dies](#51-why-naive-sql-presence-dies)
   - [Redis TTL Keys and Sorted Sets (`ZSET`)](#52-redis-ttl-keys-and-sorted-sets-zset)
   - [Multi-Device Presence and Runnable Python Service](#53-multi-device-presence-and-runnable-python-service)
   - [Solving the N-Squared Presence Fan-Out Problem](#54-solving-the-n-squared-presence-fan-out-problem)
6. [Thundering Herd and Reconnection Storms](#6-thundering-herd-and-reconnection-storms)
   - [Exponential Backoff with Full Jitter (JS Client)](#61-exponential-backoff-with-full-jitter-js-client)
   - [Staggered Graceful Draining in Kubernetes](#62-staggered-graceful-draining-in-kubernetes)
7. [Message Ordering and Gap Recovery](#7-message-ordering-and-gap-recovery)
   - [Sequence Numbers, Buffering, and Deduplication](#71-sequence-numbers-buffering-and-deduplication)
   - [Runnable Client Gap-Recovery Controller (JS)](#72-runnable-client-gap-recovery-controller-js)

---

## 1. Why Scaling WebSockets Is Hard

Stateless HTTP services scale horizontally by adding containers behind a load balancer: any replica can serve Request 1, Request 2 can hit a different replica, and memory returns to baseline once each request finishes in 20 ms.

WebSockets break all three assumptions:
1. **Long-lived state**: Connections stay open for minutes, hours, or days. Adding a new server pod does **not** automatically rebalance existing open sockets.
2. **Routing affinity**: Only the specific server process holding User B's file descriptor can write a TCP frame directly to User B.
3. **Memory and kernel resources stay pinned**: Idle WebSockets consume RAM, TLS session structs, and OS file descriptors continuously — even when zero messages flow.

### 1.1 Per-Socket Memory Math (C100K Reality Check)

A rough per-connection memory budget for **100,000 concurrent TLS WebSockets** on a single Linux box:

| Layer | Typical Allocation per Socket | Total at 100k Sockets |
| :--- | :--- | :--- |
| Kernel TCP socket struct + `rmem`/`wmem` (idle default ~8–32 KB) | ~16 KB | ~1.6 GB |
| TLS state (OpenSSL/BoringSSL buffers + session keys) | ~16–40 KB | ~1.6–4.0 GB |
| Application objects (WS parser, user ID, room refs, queues) | ~4–16 KB | ~0.4–1.6 GB |
| **Optional `permessage-deflate` zlib contexts** (default `windowBits=15`) | **~256–320 KB** (send + recv) | **~25–32 GB** |

Look at the last row: enabling RFC 7692 **`permessage-deflate`** with default window size (`15` = 32 KB window plus internal hash/prev/window arrays in zlib for both inflate and deflate) balloons RAM by an order of magnitude. At C100K, either:
- Disable `permessage-deflate` for small JSON payloads (which compress poorly anyway and burn CPU),
- Use smaller window bits (`server_max_window_bits=10`, `client_max_window_bits=10`) with `server_no_context_takeover`, or
- Compress only payloads above a threshold (e.g., `threshold: 1024` bytes) and free contexts between messages.

### 1.2 OS Kernel Limits and Linux Tuning

Before hitting CPU limits, Linux hits default descriptor and network queue caps:

1. **File Descriptors (`ulimit -n` / `fs.file-max`)**: Every TCP socket consumes 1 file descriptor. Default soft limits on Linux containers are often `1024` or `65536`. At 100k sockets plus logs, Redis connections, and internal pipes, set `nofile` to at least `250000`.
2. **Listen Backlog (`net.core.somaxconn`)**: Controls how many completed TCP handshakes wait in the `accept()` queue. During a reconnect storm, a default `128` or `4096` overflows and drops `SYN`/`ACK` packets.
3. **Ephemeral Port Exhaustion (`net.ipv4.ip_local_port_range`)**: A common misconception is that a *server* runs out of ports after 65,535 inbound clients. **Inbound** connections share the same `(server_ip, 443)` tuple and are distinguished by `(client_ip, client_port)` — a single server easily holds millions of inbound sockets. **Outbound** connections (e.g., an Nginx reverse proxy or load-testing generator connecting to a single upstream `backend_ip:8000`) *do* exhaust the ~28,000–60,000 ephemeral ports per `(src_ip, dst_ip, dst_port)` tuple. Workaround for L7 proxies: bind multiple local source IP aliases (`proxy_bind`) or run multiple upstream IP/port endpoints.
4. **TCP Buffer Sizing (`rmem`/`wmem`)**: Huge default socket buffers (`tcp_wmem` max 16 MB) let a single slow client pin megabytes of kernel memory. Tune defaults lower for mostly-idle small-frame WebSockets.

Representative `/etc/sysctl.d/99-websocket.conf` baseline:

```ini
# System-wide max open file descriptors
fs.file-max = 2097152

# Accept queue and NIC backlog for reconnect bursts
net.core.somaxconn = 65535
net.core.netdev_max_backlog = 65535
net.ipv4.tcp_max_syn_backlog = 65535

# Wider ephemeral port range (helps proxies / load generators)
net.ipv4.ip_local_port_range = 1024 65535

# Keep idle socket memory tight: min=4KB, default=16KB, max=256KB
net.ipv4.tcp_rmem = 4096 16384 262144
net.ipv4.tcp_wmem = 4096 16384 262144

# Faster cleanup of half-closed connections
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_tw_reuse = 1
```

And in `/etc/security/limits.conf` (or systemd unit `LimitNOFILE=500000`):

```text
* soft nofile 500000
* hard nofile 500000
```

Apply kernel changes with `sudo sysctl --system` and verify inside the running server process via `cat /proc/<pid>/limits | grep "open files"`.

---

## 2. Load Balancing and Sticky Sessions

### 2.1 Why Multi-Step Handshakes Require Stickiness

A pure RFC 6455 WebSocket handshake is a single HTTP `GET` request with `Upgrade: websocket`, so once upgraded, the TCP connection stays bound to that single backend node automatically — **no sticky sessions are strictly required for raw WebSockets**.

However, libraries like **Socket.IO** and **SockJS** default to starting with **HTTP long-polling** (several sequential HTTP `GET`/`POST` requests carrying `?sid=<session_id>`) before upgrading to WebSocket:

```text
Client                      Load Balancer (round-robin, NO stickiness)
  |  GET /socket.io/?EIO=4&transport=polling            --> Node 1 (creates sid=abc)
  |  POST /socket.io/?EIO=4&transport=polling&sid=abc   --> Node 2 (400 "Session ID unknown"!)
```

Without sticky sessions (session affinity), Node 2 has no record of `sid=abc` and rejects the handshake, causing an endless reconnect loop.

### 2.2 `ip_hash` vs Cookie Affinity

| Strategy | How It Works | Major Pitfall |
| :--- | :--- | :--- |
| **`ip_hash` (Nginx)** | Hashes client source IP to pick backend node | Mobile devices switch towers/IPs mid-handshake; thousands of users behind one **corporate NAT** or **mobile carrier-grade NAT (CGNAT)** all hash to **one overloaded server**. |
| **LB Sticky Cookie** | LB sets an HTTP cookie (e.g., `AWSALB`, `SERVERID`) on the first response and routes matching cookies back to the same pod | Better distribution behind NATs; requires cookie support (fine in browsers; native mobile clients must persist cookies or disable polling). |
| **Skip Polling (Pure WS)** | Configure Socket.IO client with `transports: ["websocket"]` | Avoids stickiness entirely; trade-off is rare corporate proxies that block `Upgrade: websocket`. |

Nginx cookie-less example (`hash` by query/header or `ip_hash`) vs HAProxy/ALB cookie affinity:

```nginx
upstream ws_cluster {
    # Note: least_conn works great for raw WebSockets;
    # ip_hash is only for polling fallback if cookie stickiness is unavailable.
    least_conn;
    server 10.0.1.10:8000;
    server 10.0.1.11:8000;
    server 10.0.1.12:8000;
}

server {
    listen 443 ssl http2;

    location /ws {
        proxy_pass http://ws_cluster;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # Must exceed your app's ping/pong heartbeat interval
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

### 2.3 What Sticky Sessions Do NOT Solve

Sticky sessions only ensure a *single client's handshake* reaches one node. They do **not** route messages across users:

```text
User A ----WS----> Node 1  (local memory: rooms["general"] = {User A})
User B ----WS----> Node 2  (local memory: rooms["general"] = {User B})
User C ----WS----> Node 3  (local memory: rooms["general"] = {User C})
```

When User A sends `"hello"` to room `general`, Node 1 only holds User A's socket. User B and User C never hear the message unless all nodes share a **message backplane** (Pub/Sub, Redis Streams, NATS, or Kafka).

---

## 3. The Redis Pub/Sub Backplane

### 3.1 Architecture Overview

A Redis Pub/Sub backplane decouples which server holds a user's socket from which server originated an event:

```text
   [User A]          [User B]          [User C]
      |                 |                 |
      +--------+--------+--------+--------+
               |  (WSS / TLS)    |
               v                 v
        +----------------------------------+
        |   L4/L7 Load Balancer (sticky    |
        |   if polling; least_conn if WS)  |
        +----------------------------------+
           |              |              |
           v              v              v
     +-----------+  +-----------+  +-----------+
     | WS Node 1 |  | WS Node 2 |  | WS Node 3 |
     | room:42   |  | room:42   |  | (no users |
     | {User A}  |  | {User B}  |  | in rm 42) |
     +-----------+  +-----------+  +-----------+
           |              ^
           | PUBLISH      | SUBSCRIBE push
           | room:42      | (only Node 1 & 2 subscribed!)
           v              |
        +----------------------------------+
        |    Redis Pub/Sub (or Cluster     |
        |    Sharded Pub/Sub: SPUBLISH)    |
        +----------------------------------+
```

Best practice: **maintain a local room map** on each node and subscribe to Redis channel `room:<id>` **only when at least one local client joins that room** (unsubscribe when the last local client leaves). That avoids pushing every room's messages to nodes that have zero listeners for that room.

Also consider **echo / double-delivery**: When Node 1 publishes to Redis channel `room:42`, Node 1 receives its own message back if subscribed. Either:
- Tag each payload with `origin_id` and skip local delivery if `origin_id == self.node_id` (while delivering immediately to local sockets before publishing), **or**
- Do **not** deliver locally first — publish to Redis and deliver when Redis echoes it back (simpler ordering consistency across all nodes, adds ~0.5–1 ms hop latency).

### 3.2 Classic Pub/Sub vs Redis 7.0 Sharded Pub/Sub

Understand the exact trade-offs before picking Redis Pub/Sub:

1. **Fire-and-forget (at-most-once)**: Redis Pub/Sub does **not** persist messages. If Node 2 crashes or momentarily disconnects from Redis, every message published during that window is **permanently lost**. Clients only recover via a durable store (DB/Redis Streams) + gap recovery.
2. **Cluster broadcast bottleneck (`O(N)` fan-out)**: In classic Redis Cluster, `PUBLISH` **broadcasts every single message to every node in the cluster** over the cluster bus — regardless of where subscribers live! Adding more Redis shards gives you **zero** write/bandwidth scalability for Pub/Sub.
3. **Redis 7.0+ Sharded Pub/Sub (`SPUBLISH` / `SSUBSCRIBE`)**: Fixes the cluster bottleneck by hashing the channel name (e.g., `{room:42}`) to a single **hash slot**. Only the primary shard owning that slot (and clients connected to it) handles that channel's messages.

```text
Classic Redis Cluster PUBLISH:
  PUBLISH room:42  --> Shard 1 --(cluster bus)--> Shard 2, Shard 3, Shard 4 (ALL nodes!)

Redis 7.0 Sharded Pub/Sub SPUBLISH:
  hash(room:42) -> slot 9182 -> Shard 2 ONLY!  (Linear horizontal scaling!)
```

### 3.3 Runnable Python (`redis.asyncio` + FastAPI) Multi-Node Broadcaster

Run two instances locally to test cross-node delivery:
```bash
pip install fastapi uvicorn websockets redis
docker run -d --name redis -p 6379:6379 redis:7-alpine
uvicorn ws_node:app --port 8001
uvicorn ws_node:app --port 8002
```

Save as `ws_node.py`:

```python
import asyncio
import json
import os
import uuid
from contextlib import asynccontextmanager
from typing import Dict, Set

import redis.asyncio as redis
from fastapi import FastAPI, WebSocket, WebSocketDisconnect

REDIS_URL = os.getenv("REDIS_URL", "redis://localhost:6379")
NODE_ID = os.getenv("NODE_ID", str(uuid.uuid4())[:8])


class DistributedRoomManager:
    """
    Holds local WebSocket connections grouped by room_id and bridges
    rooms across multiple FastAPI nodes via Redis Pub/Sub.
    """

    def __init__(self, redis_url: str) -> None:
        self.redis_url = redis_url
        self.pub: redis.Redis | None = None
        self.sub_client: redis.Redis | None = None
        self.pubsub: redis.client.PubSub | None = None
        self.local_rooms: Dict[str, Set[WebSocket]] = {}
        self._listener_task: asyncio.Task | None = None
        self._lock = asyncio.Lock()

    async def start(self) -> None:
        # Separate connections for publishing vs blocking subscription loop
        self.pub = redis.from_url(self.redis_url, decode_responses=True)
        self.sub_client = redis.from_url(self.redis_url, decode_responses=True)
        self.pubsub = self.sub_client.pubsub()
        self._listener_task = asyncio.create_task(self._listen_loop())

    async def stop(self) -> None:
        if self._listener_task:
            self._listener_task.cancel()
            try:
                await self._listener_task
            except asyncio.CancelledError:
                pass
        if self.pubsub:
            await self.pubsub.close()
        if self.sub_client:
            await self.sub_client.close()
        if self.pub:
            await self.pub.close()

    @staticmethod
    def _channel(room_id: str) -> str:
        return f"ws:room:{room_id}"

    async def join(self, room_id: str, ws: WebSocket) -> None:
        await ws.accept()
        async with self._lock:
            sockets = self.local_rooms.setdefault(room_id, set())
            is_first_local = len(sockets) == 0
            sockets.add(ws)
            if is_first_local and self.pubsub:
                # Subscribe on Redis ONLY when this node gains its first member
                await self.pubsub.subscribe(self._channel(room_id))

    async def leave(self, room_id: str, ws: WebSocket) -> None:
        async with self._lock:
            sockets = self.local_rooms.get(room_id)
            if not sockets:
                return
            sockets.discard(ws)
            if not sockets:
                self.local_rooms.pop(room_id, None)
                if self.pubsub:
                    # Unsubscribe once no local client cares about this room
                    await self.pubsub.unsubscribe(self._channel(room_id))

    async def broadcast(self, room_id: str, sender: str, text: str) -> None:
        assert self.pub is not None
        seq = await self.pub.incr(f"room:{room_id}:seq")
        envelope = {
            "id": str(uuid.uuid4()),
            "seq": seq,
            "room_id": room_id,
            "sender": sender,
            "text": text,
            "origin_node": NODE_ID,
        }
        payload = json.dumps(envelope)
        # Deliver through Redis so all nodes (including self) observe same sequence order
        await self.pub.publish(self._channel(room_id), payload)

    async def _deliver_local(self, room_id: str, payload: str) -> None:
        sockets = list(self.local_rooms.get(room_id, set()))
        dead: list[WebSocket] = []
        for ws in sockets:
            try:
                await ws.send_text(payload)
            except Exception:
                dead.append(ws)
        for ws in dead:
            await self.leave(room_id, ws)

    async def _listen_loop(self) -> None:
        assert self.pubsub is not None
        while True:
            try:
                msg = await self.pubsub.get_message(
                    ignore_subscribe_messages=True, timeout=1.0
                )
                if msg and msg["type"] == "message":
                    channel: str = msg["channel"]
                    room_id = channel.removeprefix("ws:room:")
                    await self._deliver_local(room_id, msg["data"])
                else:
                    await asyncio.sleep(0.01)
            except asyncio.CancelledError:
                raise
            except Exception as exc:
                # Production: log error and re-subscribe all keys in self.local_rooms!
                print(f"[{NODE_ID}] Redis listener error: {exc}")
                await asyncio.sleep(1.0)


manager = DistributedRoomManager(REDIS_URL)


@asynccontextmanager
async def lifespan(_app: FastAPI):
    await manager.start()
    try:
        yield
    finally:
        await manager.stop()


app = FastAPI(title=f"WS Node {NODE_ID}", lifespan=lifespan)


@app.websocket("/ws/{room_id}/{user_id}")
async def websocket_endpoint(ws: WebSocket, room_id: str, user_id: str) -> None:
    await manager.join(room_id, ws)
    try:
        while True:
            text = await ws.receive_text()
            await manager.broadcast(room_id, sender=user_id, text=text)
    except WebSocketDisconnect:
        await manager.leave(room_id, ws)
```

Notice the reconnect note in `_listen_loop`: because Redis Pub/Sub is stateless, if the Redis connection blips, any recreated `PubSub` instance loses its subscription list — production implementations re-issue `SUBSCRIBE` for every active key in `local_rooms`. (Note: in Redis 7.0 Cluster, switch `pubsub.subscribe`/`pub.publish` to `ssubscribe`/`spublish`.)

### 3.4 Runnable Node.js (`@socket.io/redis-adapter`) Setup

Install dependencies:
```bash
npm install socket.io @socket.io/redis-adapter redis
```

Save as `socketio_node.mjs`:

```javascript
import { createServer } from "node:http";
import { Server } from "socket.io";
import { createClient } from "redis";
import { createAdapter } from "@socket.io/redis-adapter";
// For Redis 7.0+ Cluster sharded pub/sub:
// import { createShardedAdapter } from "@socket.io/redis-adapter";

const httpServer = createServer();
const io = new Server(httpServer, {
  cors: { origin: "*" },
  // Optional: skip HTTP long-polling if clients only use WebSockets (avoids sticky sessions)
  // transports: ["websocket"],
  pingInterval: 25_000,
  pingTimeout: 20_000,
});

const pubClient = createClient({ url: process.env.REDIS_URL || "redis://localhost:6379" });
const subClient = pubClient.duplicate();

pubClient.on("error", (err) => console.error("Redis pub error:", err));
subClient.on("error", (err) => console.error("Redis sub error:", err));

await Promise.all([pubClient.connect(), subClient.connect()]);

// Attach adapter: hooks io.to(room).emit(...) to Redis PUBLISH/SUBSCRIBE automatically
io.adapter(createAdapter(pubClient, subClient));
// For Redis 7.0 Cluster:
// io.adapter(createShardedAdapter(pubClient, subClient));

io.on("connection", (socket) => {
  socket.on("join", (roomId) => {
    socket.join(roomId);
    io.to(roomId).emit("system", { msg: `${socket.id} joined ${roomId}` });
  });

  socket.on("chat", ({ roomId, text }) => {
    // Reaches clients in `roomId` across ALL Socket.IO server replicas
    io.to(roomId).emit("chat", { from: socket.id, text, ts: Date.now() });
  });
});

const port = Number(process.env.PORT || 3001);
httpServer.listen(port, () => {
  console.log(`Socket.IO node listening on :${port}`);
});
```

Under the hood, `@socket.io/redis-adapter`:
1. Generates a unique `uid` per server node.
2. Subscribes `subClient` to `socket.io#<namespace>#` (plus per-room channels on `socket.io#<namespace>#<room>#`).
3. Serializes `io.to("room42").emit(...)` into MessagePack, publishes it to Redis, and every node **except** the originating `uid` (which already emitted locally) deserializes and emits to its local sockets matching that room.
4. Also implements cross-node RPC (`io.in("room42").fetchSockets()`) via temporary request/response channels.

### 3.5 Runnable Java (Spring Boot) Redis Pub/Sub Bridge

```java
package com.example.ws;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.Message;
import org.springframework.data.redis.connection.MessageListener;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.listener.PatternTopic;
import org.springframework.data.redis.listener.RedisMessageListenerContainer;
import org.springframework.web.socket.TextMessage;
import org.springframework.web.socket.WebSocketSession;

import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

@Configuration
public class RedisWsBackplaneConfig {

    private final Map<String, Set<WebSocketSession>> localRooms = new ConcurrentHashMap<>();

    @Bean
    public RedisMessageListenerContainer redisListenerContainer(
            RedisConnectionFactory connectionFactory
    ) {
        RedisMessageListenerContainer container = new RedisMessageListenerContainer();
        container.setConnectionFactory(connectionFactory);
        container.addMessageListener(roomMessageListener(), new PatternTopic("ws:room:*"));
        return container;
    }

    @Bean
    public MessageListener roomMessageListener() {
        return (Message message, byte[] pattern) -> {
            String channel = new String(message.getChannel(), StandardCharsets.UTF_8);
            String roomId = channel.replaceFirst("^ws:room:", "");
            String payload = new String(message.getBody(), StandardCharsets.UTF_8);

            Set<WebSocketSession> sessions = localRooms.getOrDefault(roomId, Set.of());
            for (WebSocketSession session : sessions) {
                if (session.isOpen()) {
                    try {
                        // Synchronize per session: Spring WebSocketSession sendMessage is not thread-safe
                        synchronized (session) {
                            session.sendMessage(new TextMessage(payload));
                        }
                    } catch (IOException ex) {
                        sessions.remove(session);
                    }
                }
            }
        };
    }

    public void publishToRoom(StringRedisTemplate redis, String roomId, String jsonPayload) {
        redis.convertAndSend("ws:room:" + roomId, jsonPayload);
    }
}
```

---

## 4. Redis Streams and Kafka for Durable Real-Time

### 4.1 When Pub/Sub Is Not Enough

Redis Pub/Sub is ideal for ephemeral updates (live cursor positions, typing indicators, non-critical UI refreshes). It fails for **business-critical** streams (chat messages, financial order fills, collaborative mutations, notifications that cannot vanish) because any dead subscriber misses events forever.

```text
Producers ---> [ Durable Append-Only Log: Redis Streams / Kafka ]
                       |                    |
                  (offset/ID)          (offset/ID)
                       v                    v
                WS Gateway Node 1    WS Gateway Node 2
                 (each tracks its     (replays missed
                  own read cursor)     events on restart)
```

| Dimension | Redis Pub/Sub | Redis 7 Sharded Pub/Sub | Redis Streams | Apache Kafka |
| :--- | :--- | :--- | :--- | :--- |
| **Persistence** | None (fire-and-forget) | None (fire-and-forget) | In-memory append log (+ AOF/RDB) | Disk-backed segmented log |
| **Replay / Catch-up** | No | No | Yes (`XREAD`/`XRANGE` by ID) | Yes (consumer offsets) |
| **Ordering Guarantee** | Best-effort per channel | Best-effort per shard channel | Strict per stream key | Strict per partition (`key=room_id`) |
| **Cluster Scaling** | Poor (`O(N)` cluster broadcast) | Good (slot-routed) | Good (sharded keys across cluster) | Massive (millions msg/sec, TB retention) |
| **Latency** | Sub-millisecond | Sub-millisecond | ~1 ms | Low ms (batching dependent) |
| **Best Fit** | Ephemeral fan-out, typing | High-scale ephemeral fan-out | Chat replay, SSE `Last-Event-ID`, small durable streams | High-throughput event backbone, financial ticks, audit logs |

### 4.2 Runnable Redis Streams Gateway & Replay (Python)

Using Redis Streams (`XADD` + `XREAD`), each message receives an ordered timestamp-sequence ID like `1735100000123-0`:

```python
import json
import redis.asyncio as redis

r = redis.from_url("redis://localhost:6379", decode_responses=True)


async def publish_durable(room_id: str, sender: str, text: str) -> str:
    stream_key = f"stream:room:{room_id}"
    payload = json.dumps({"sender": sender, "text": text})
    # MAXLEN ~ 10000 performs approximate trimming in O(1) amortized time
    msg_id = await r.xadd(stream_key, {"data": payload}, maxlen=10_000, approximate=True)
    return msg_id


async def catch_up_since(room_id: str, last_id: str, count: int = 100) -> list[dict]:
    """Replay messages strictly after last_id using XRANGE exclusive start '('."""
    stream_key = f"stream:room:{room_id}"
    start = f"({last_id}" if last_id != "0-0" else "-"
    entries = await r.xrange(stream_key, min=start, max="+", count=count)
    return [{"id": mid, **json.loads(fields["data"])} for mid, fields in entries]


async def tail_room(room_id: str, last_id: str = "$"):
    """Async generator yielding live messages after last_id."""
    stream_key = f"stream:room:{room_id}"
    cursor = last_id
    while True:
        res = await r.xread(streams={stream_key: cursor}, block=15_000, count=50)
        if not res:
            yield None  # Caller emits ping/keepalive
            continue
        for _key, messages in res:
            for msg_id, fields in messages:
                cursor = msg_id
                yield {"id": msg_id, **json.loads(fields["data"])}
```

### 4.3 Kafka Backplane Pattern

At higher throughput (e.g., market data, IoT telemetry, global chat platforms), WebSocket gateways act as **independent Kafka consumer groups** where **every WS gateway pod** has its own unique `group.id` (e.g., `ws-gw-${POD_NAME}`) when fanning out room updates — because every gateway needs to see messages for rooms held by its own local sockets. Kafka partitions keyed by `room_id` guarantee strict ordering inside each room, while a separate durable DB writer consumer group writes messages to Postgres/Cassandra/ScyllaDB for long-term history and REST catch-up.

---

## 5. Presence and Typing Indicators at Scale

### 5.1 Why Naive SQL Presence Dies

Updating `UPDATE users SET status = 'online', last_seen = NOW() WHERE id = ?` on every WebSocket connect/disconnect causes two disasters:
1. **Reconnect storm kills PostgreSQL/MySQL**: 100k sockets bouncing after a deploy triggers 100k synchronous row-locked writes in seconds.
2. **Zombie `"online"` users**: If a WebSocket pod receives `SIGKILL` or loses power, disconnect hooks never run — users remain stuck `"online"` forever.

### 5.2 Redis TTL Keys and Sorted Sets (`ZSET`)

Store ephemeral presence exclusively in **Redis** with automatic expiration:

1. **Simple per-user TTL key**:
   ```redis
   SET presence:user:42 "online" EX 60
   ```
   Client heartbeats every 20–25 seconds refresh `EX 60`. If the client or server crashes, Redis automatically expires the key after 60 seconds — **zero stale rows**.

2. **Room online list with Sorted Set (`ZSET`)**:
   Score = Unix timestamp of `last_seen`:
   ```redis
   # Heartbeat refresh (O(log N))
   ZADD presence:room:general 1735100025 "user:42"

   # Query users active in the last 60 seconds
   ZRANGEBYSCORE presence:room:general 1735099965 +inf

   # Periodic sweep removes stale members
   ZREMRANGEBYSCORE presence:room:general -inf 1735099964
   ```

### 5.3 Multi-Device Presence and Runnable Python Service

A subtle bug: if User 42 has **laptop tab A** and **phone app B** open, closing tab A must **not** mark User 42 offline. Track active `connection_id`s in a Redis hash/set with per-connection TTL (or a `ZSET` per user of `(conn_id, expires_at)`):

```python
import time
import redis.asyncio as redis

PRESENCE_TTL_SEC = 60


class PresenceService:
    def __init__(self, client: redis.Redis) -> None:
        self.r = client

    async def heartbeat(self, user_id: str, conn_id: str, room_ids: list[str]) -> None:
        now = time.time()
        cutoff = now - PRESENCE_TTL_SEC
        conn_key = f"presence:user:{user_id}:conns"

        async with self.r.pipeline(transaction=False) as pipe:
            # 1. Track this specific device/tab socket
            pipe.zadd(conn_key, {conn_id: now})
            pipe.zremrangebyscore(conn_key, "-inf", cutoff)
            pipe.expire(conn_key, PRESENCE_TTL_SEC * 2)
            # 2. Keep fast global boolean lookup
            pipe.set(f"presence:user:{user_id}", "online", ex=PRESENCE_TTL_SEC)
            # 3. Update room ZSETs
            for room_id in room_ids:
                rkey = f"presence:room:{room_id}"
                pipe.zadd(rkey, {user_id: now})
                pipe.expire(rkey, PRESENCE_TTL_SEC * 2)
            await pipe.execute()

    async def disconnect(self, user_id: str, conn_id: str) -> bool:
        """Returns True only if user has NO remaining active devices/tabs."""
        now = time.time()
        cutoff = now - PRESENCE_TTL_SEC
        conn_key = f"presence:user:{user_id}:conns"

        await self.r.zrem(conn_key, conn_id)
        await self.r.zremrangebyscore(conn_key, "-inf", cutoff)
        remaining = await self.r.zcard(conn_key)
        if remaining == 0:
            await self.r.delete(f"presence:user:{user_id}")
            return True
        return False

    async def get_online_map(self, user_ids: list[str]) -> dict[str, bool]:
        """Pull-on-view batch check with a single MGET round trip."""
        if not user_ids:
            return {}
        keys = [f"presence:user:{uid}" for uid in user_ids]
        values = await self.r.mget(keys)
        return {uid: (val == "online") for uid, val in zip(user_ids, values)}

    async def set_typing(self, room_id: str, user_id: str) -> None:
        # Short TTL auto-clears if client crashes mid-sentence
        await self.r.set(f"typing:{room_id}:{user_id}", "1", ex=5)
```

### 5.4 Solving the N-Squared Presence Fan-Out Problem

Consider a server with 10,000 members in one Discord-like guild. If everyone broadcasts `"I am online"` and `"I went offline"` to everyone else during a network flap, 10,000 transitions generate `10,000 x 10,000 = 100,000,000` messages!

Production mitigations:
1. **Pull-on-view (lazy presence)**: Do **not** broadcast presence globally. When a client renders a DM list or visible member sidebar (say 40 users), it calls `get_online_map(visible_user_ids)` via a single Redis `MGET` — polling or subscribing only to those 40 visible users.
2. **Batched presence diffs**: Instead of emitting individual `user_online` events immediately, buffer changes per room for 2–5 seconds and broadcast one compact diff: `{"event":"presence_diff","online":["u1","u9"],"offline":["u3"]}`.
3. **Hard cap for giant rooms**: Disable live per-user online lists above a threshold (e.g., > 500 users) and show only aggregate count (`"12,482 online"`).
4. **Throttled typing indicators**: Clients emit `typing:start` at most once every 3 seconds while the user types (never on every keystroke!). Receivers auto-clear the typing indicator after 5 seconds if no refresh arrives.

---

## 6. Thundering Herd and Reconnection Storms

Suppose a WebSocket node holding 100,000 sockets restarts during a deploy or crashes. Within 50 milliseconds, all 100,000 clients notice TCP EOF and execute `reconnect()` simultaneously:
- TLS handshakes saturate 100% CPU across surviving nodes.
- JWT/session validation hammers Auth DB and Redis.
- Even nodes that survived now crash from the spike — triggering a **cascading fleet collapse**.

Defend on **both** client and server sides:

### 6.1 Exponential Backoff with Full Jitter (JS Client)

Never reconnect immediately or on a fixed interval (`setTimeout(connect, 1000)`). Use **Full Jitter** (recommended by AWS Architecture):

```javascript
class ResilientWebSocket {
  constructor(url, { baseDelayMs = 500, maxDelayMs = 30_000, onMessage } = {}) {
    this.url = url;
    this.baseDelayMs = baseDelayMs;
    this.maxDelayMs = maxDelayMs;
    this.onMessage = onMessage;
    this.attempt = 0;
    this.closedByUser = false;
    this.ws = null;
    this.timer = null;
  }

  connect() {
    this.ws = new WebSocket(this.url);

    this.ws.onopen = () => {
      this.attempt = 0; // Reset backoff once healthy
    };

    this.ws.onmessage = (ev) => this.onMessage?.(ev.data);

    this.ws.onclose = (ev) => {
      if (this.closedByUser) return;
      // Full jitter: uniform random in [0, min(cap, base * 2^attempt)]
      const expDelay = Math.min(this.maxDelayMs, this.baseDelayMs * 2 ** this.attempt);
      const jitteredDelay = Math.random() * expDelay;
      this.attempt += 1;

      // Optional: respect server "Try Again Later" (1013) with longer floor
      const waitMs = ev.code === 1013 ? Math.max(jitteredDelay, 5000) : jitteredDelay;
      this.timer = setTimeout(() => this.connect(), waitMs);
    };
  }

  close() {
    this.closedByUser = true;
    clearTimeout(this.timer);
    this.ws?.close(1000, "client closing");
  }
}
```

### 6.2 Staggered Graceful Draining in Kubernetes

When rolling out a new pod version in Kubernetes:
1. Pod receives `SIGTERM`. Immediately mark `/readyz` failing so the Load Balancer stops routing **new** upgrades to this pod.
2. Sleep briefly (`preStop` hook, e.g., 5–10s) so kube-proxy / ALB finishes removing the pod endpoint.
3. **Drain existing WebSockets in staggered batches** (e.g., close 2% of sockets per second) using WebSocket close code **`1001 Going Away`**, optionally sending a JSON hint `{"reconnect_after_ms": random(1000, 15000)}` before closing.
4. Set `terminationGracePeriodSeconds: 90` (or longer) so the pod does not receive `SIGKILL` mid-drain.
5. On surviving pods, enforce a **token-bucket connection admission rate limiter** (e.g., reject excess handshakes above 500 new WS/sec with HTTP `503` + `Retry-After: 5` or close code `1013 Try Again Later`).

---

## 7. Message Ordering and Gap Recovery

### 7.1 Sequence Numbers, Buffering, and Deduplication

Even with Redis Streams or Kafka, a mobile user switching from Wi-Fi to 5G loses live frames sent during the 3-second disconnect window. Furthermore, combining a REST catch-up query with live WebSocket pushes introduces a classic race: you may receive message `seq=104` via **both** WebSocket and REST!

Solve both with **per-room monotonic sequence numbers (`seq`)** plus **idempotent `message_id` deduplication**:

```text
Normal:    last_seq = 100 --> WS receives seq=101 (OK, last_seq=101)

Gap found: last_seq = 101 --> WS receives seq=105 (105 > 102! GAP: missing 102,103,104)
           1. Buffer live WS messages [105, 106, ...] in pendingQueue.
           2. Fetch REST: GET /rooms/42/messages?after_seq=101
           3. REST returns [102, 103, 104, 105].
           4. Merge REST + pendingQueue, deduplicate by message_id, sort by seq.
           5. Apply in strict order: 102 -> 103 -> 104 -> 105 -> 106.
           6. Advance last_seq = 106 and resume normal live delivery.
```

### 7.2 Runnable Client Gap-Recovery Controller (JS)

```javascript
class OrderedRoomStream {
  constructor({ roomId, initialSeq = 0, fetchMissed, onApply }) {
    this.roomId = roomId;
    this.lastSeq = initialSeq;
    this.fetchMissed = fetchMissed; // async (afterSeq) => Message[]
    this.onApply = onApply;         // (msg) => void
    this.seenIds = new Set();       // Bounded LRU/FIFO in long-running sessions
    this.pendingBuffer = [];
    this.recovering = false;
  }

  ingestLive(msg) {
    if (this.seenIds.has(msg.id) || msg.seq <= this.lastSeq) {
      return; // Idempotent drop: duplicate or already applied
    }

    if (this.recovering) {
      this.pendingBuffer.push(msg);
      return;
    }

    if (msg.seq === this.lastSeq + 1) {
      this._commit(msg);
      return;
    }

    // Gap detected: msg.seq > this.lastSeq + 1
    this.pendingBuffer.push(msg);
    this._runRecovery();
  }

  async _runRecovery() {
    this.recovering = true;
    try {
      const missed = await this.fetchMissed(this.lastSeq);
      const merged = [...missed, ...this.pendingBuffer];
      this.pendingBuffer = [];

      // Sort strictly by room sequence number and apply idempotently
      merged.sort((a, b) => a.seq - b.seq);
      for (const msg of merged) {
        if (this.seenIds.has(msg.id) || msg.seq <= this.lastSeq) continue;
        this._commit(msg);
      }
    } finally {
      this.recovering = false;
      // Drain any frames that arrived while the final loop was running
      if (this.pendingBuffer.length > 0) {
        const leftover = this.pendingBuffer.sort((a, b) => a.seq - b.seq);
        this.pendingBuffer = [];
        for (const msg of leftover) this.ingestLive(msg);
      }
    }
  }

  _commit(msg) {
    this.seenIds.add(msg.id);
    if (this.seenIds.size > 5000) {
      // Drop oldest inserted key (JS Set preserves insertion order)
      const oldest = this.seenIds.values().next().value;
      this.seenIds.delete(oldest);
    }
    this.lastSeq = msg.seq;
    this.onApply(msg);
  }
}
```

Server-side catch-up endpoint contract (FastAPI + SQL or Redis Streams):

```python
@app.get("/rooms/{room_id}/messages")
async def get_missed_messages(room_id: str, after_seq: int = 0, limit: int = 200):
    # Query indexed (room_id, seq) ASC:
    # SELECT id, seq, sender, text, created_at FROM messages
    # WHERE room_id = $1 AND seq > $2 ORDER BY seq ASC LIMIT $3
    rows = await db.fetch_after_seq(room_id, after_seq, limit)
    return {"room_id": room_id, "messages": rows}
```

Combining **per-room `seq`**, **buffered live frames**, **REST catch-up**, and **client `message_id` deduplication** yields effectively-once ordered rendering even across flaky mobile networks, Redis Pub/Sub blips, and rolling server deployments.
