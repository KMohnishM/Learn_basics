# Scaling, Pub/Sub, and Distributed State — Interview Q&A

---

### 1. Why do sticky sessions solve Socket.IO handshakes but NOT cross-server message broadcasting?

Socket.IO (and SockJS) default to beginning a connection with multiple HTTP long-polling requests (`GET` then `POST` with `?sid=<id>`) before upgrading to WebSocket. In a round-robin load balancer without stickiness, the `GET` hits Node 1 (which allocates `sid=abc` in memory) and the subsequent `POST` hits Node 2 (which responds `400 Session ID unknown`). Sticky sessions (via LB affinity cookies or `ip_hash`) guarantee that all HTTP requests from that client land on Node 1 so the handshake succeeds.

However, stickiness only pins **one client's traffic to one server**. It does nothing to connect two different users:
```text
User A --WS--> Node 1 (local memory: rooms["chat:1"] = {User A})
User B --WS--> Node 2 (local memory: rooms["chat:1"] = {User B})
```
Example failure flow:
1. Client A sends `{"room":"chat:1","text":"hello"}` over its socket to Node 1.
2. Node 1 loops over `local_rooms["chat:1"]`, which contains **only User A**.
3. Node 1 has no handle to User B's TCP file descriptor inside Node 2's process/kernel space.
4. Result: User B never sees the message unless an external backplane fans it out across nodes.

```text
Handshake affinity  -> Sticky LB (cookie / ip_hash) -> solves polling sid= lookup
Cross-node delivery -> Redis Pub/Sub / Streams / Kafka -> solves Node 1 -> Node 2 routing
```
Treat sticky sessions purely as a load-balancer handshake requirement (or eliminate them by disabling polling fallback via `transports: ["websocket"]`), never as a distributed state solution.

---

### 2. Explain how the Redis Pub/Sub backplane enables horizontal scaling of WebSocket servers.

Every WebSocket node maintains (a) its own local map of `room_id -> Set<WebSocket>` for attached clients, and (b) a dedicated connection subscribed to Redis Pub/Sub plus a separate connection for `PUBLISH`. When a client connected to Node 1 sends a message to `room:42`, Node 1 publishes the serialized payload to Redis channel `ws:room:42`. Redis pushes that message to every node currently subscribed to `ws:room:42`, and each node delivers it over its local WebSocket descriptors.

```text
Node 1 (holds User A) --PUBLISH ws:room:42--> [ Redis ] --message--> Node 2 (holds User B)
                                                          --message--> Node 3 (holds User C)
```
Key optimization: nodes should subscribe **lazily** on Redis (only when the first local socket joins `room:42`) and `UNSUBSCRIBE` once the last local socket leaves `room:42`:
```python
async def join(self, room_id: str, ws: WebSocket):
    sockets = self.local_rooms.setdefault(room_id, set())
    if not sockets:
        await self.pubsub.subscribe(f"ws:room:{room_id}")
    sockets.add(ws)
```
That eliminates wasted network traffic to servers holding zero users in a given room.

---

### 3. What is the difference between Redis `PUBLISH`/`SUBSCRIBE` and Redis 7.0 Sharded Pub/Sub (`SPUBLISH`/`SSUBSCRIBE`)?

In classic Redis Cluster, `PUBLISH` and `SUBSCRIBE` are **not sharded**: whenever any client runs `PUBLISH room:42 msg`, the Redis node receiving that command **broadcasts the message over the cluster bus to every single node in the cluster**, regardless of which nodes hold subscribers. As a result, adding Redis shards increases cluster-wide CPU/network overhead (`O(N)` fan-out across cluster nodes) instead of scaling throughput.

Redis 7.0 introduced **Sharded Pub/Sub** (`SPUBLISH` and `SSUBSCRIBE`). Channel names are hashed to a specific cluster **hash slot**, just like keys. Only the primary shard owning that slot (and replicas if configured) handles the channel — there is no cluster-wide broadcast:
```text
Classic Cluster:  PUBLISH room:42  --> Node 1 -> broadcasts to Node 2, Node 3, Node 4
Sharded Cluster:  SPUBLISH room:42 --> hash("room:42") -> Node 2 ONLY
```
Usage in Redis CLI or clients:
```redis
# Terminal 1
SSUBSCRIBE ws:room:{42}
# Terminal 2
SPUBLISH ws:room:{42} '{"text":"hello"}'
```
Trade-off: clients must be cluster-aware (e.g., `redis-py` cluster client, `ioredis`, or `@socket.io/redis-adapter` `createShardedAdapter`) and route commands to the shard owning the channel's slot. Both remain fire-and-forget with no persistence.

---

### 4. When should you use Redis Streams or Kafka instead of Redis Pub/Sub behind WebSockets?

Redis Pub/Sub is strictly **at-most-once, fire-and-forget**: messages are never written to disk or retained in a buffer. If a WebSocket pod crashes, restarts during a deploy, or experiences a 2-second Redis reconnect blip, every event published during that gap is permanently gone.

Switch to a **durable append-only log** whenever dropped messages break product correctness (chat apps, financial executions, order statuses, collaborative documents, notification inboxes, CI/CD logs):
- **Redis Streams (`XADD` / `XREAD` / `XRANGE`)**: Ideal for moderate scale (tens to hundreds of thousands msg/sec, retention in GBs) when you already run Redis. Each entry gets a monotonic ID (`1735100000-0`) that doubles as an SSE `Last-Event-ID` or WebSocket catch-up cursor:
```python
# Append durably with approximate trimming to bound RAM
msg_id = await r.xadd("stream:room:42", {"data": payload}, maxlen=10_000, approximate=True)

# Replay any missed messages after reconnect cursor
missed = await r.xrange("stream:room:42", min=f"({last_id}", max="+", count=100)
```
- **Apache Kafka**: Ideal for massive throughput, multi-day/multi-year retention on disk, strict per-partition ordering keyed by `room_id`, and fanning the same real-time event stream into independent analytics, search, push-notification, and WS-gateway consumers.
```text
Producer -> Kafka (key=room_id, durable disk log)
              +-> WS Gateway Group A (live push to connected sockets)
              +-> DB Writer Group B  (persists history for REST catch-up)
```
Use Pub/Sub only for ephemeral, easily-replaced signals (cursors, typing indicators, live ticker snapshots).

---

### 5. How do you design a scalable user Presence system (online/offline) without hammering your SQL database?

Writing `UPDATE users SET online = true` to PostgreSQL/MySQL on every connect and disconnect kills the database during reconnect storms and leaves stale `"online"` flags behind whenever a server crashes (`SIGKILL`).

Instead, store ephemeral presence in **Redis** using TTL keys plus Sorted Sets (`ZSET`):
1. Refresh a per-user TTL key on each client heartbeat (every 20–25s):
   `SET presence:user:42 "online" EX 60`
2. Track **multi-device sessions** with a per-user `ZSET` of `(conn_id -> timestamp)` so closing a laptop tab does not mark a user offline while their phone app is still connected.
3. Track room online rosters using `ZSET` (`score = last_seen_unix_ts`), queryable via `ZRANGEBYSCORE`, swept via `ZREMRANGEBYSCORE`.
```redis
ZADD presence:room:general 1735100025 "user:42"
ZRANGEBYSCORE presence:room:general 1735099965 +inf
```
4. Use **pull-on-view** (`MGET` for only the 30–50 visible users on screen) and **batched presence diffs** (coalesced every 2–5s) instead of pushing every status flip to all friends/members.

If a user's network vanishes or a pod dies, Redis expires their presence automatically after 60 seconds with zero database load.

---

### 6. Explain the Thundering Herd problem during a WebSocket server deploy and how to prevent it.

When a pod holding 50,000 WebSockets terminates abruptly (or closes every socket in one loop), all 50,000 clients detect disconnect within milliseconds and simultaneously open new TLS + WebSocket connections to the surviving pods. TLS handshakes burn 100% CPU, authentication lookups overload the DB/Redis, surviving pods fail health checks and restart too — cascading into a full fleet outage.

Prevent reconnection storms with four layers:
1. **Client Exponential Backoff + Full Jitter**:
   ```javascript
   // Spreads 50,000 dropped clients uniformly over [0, cap] instead of a single spike
   const exp = Math.min(30_000, 500 * 2 ** attempt);
   const delay = Math.random() * exp;
   setTimeout(connect, delay);
   ```
2. **Staggered Graceful Draining**: On `SIGTERM`, mark `/readyz` false, then close existing sockets slowly (e.g., 2% per second) with close code `1001 Going Away` and a randomized reconnect delay hint:
   ```python
   for batch in chunks(active_sockets, size=max(1, len(active_sockets) // 30)):
       await asyncio.gather(*(ws.close(code=1001, reason="deploy") for ws in batch))
       await asyncio.sleep(1.0)
   ```
3. **Server-Side Admission Control**: Cap new WS upgrades per second per pod (token bucket); shed excess with HTTP `503` + `Retry-After` or WS close code `1013 Try Again Later`.
4. **Fast Stateless Auth**: Validate short-lived JWTs locally via cached JWKS public keys instead of hitting a central SQL session table on every reconnect.

---

### 7. What OS/kernel limits (`ulimit -n`, `somaxconn`, `rmem`/`wmem`) must be tuned to handle 100k+ concurrent WebSockets on Linux?

Linux defaults target short-lived HTTP requests, not 100,000+ persistent TCP sockets:

- **`ulimit -n` / `LimitNOFILE` & `fs.file-max`**: Every open WebSocket consumes 1 file descriptor. Defaults like `1024` or `65536` cause `EMFILE: Too many open files`. Raise both process (`LimitNOFILE=500000`) and system (`fs.file-max = 2097152`) caps.
- **`net.core.somaxconn` & `tcp_max_syn_backlog`**: Size the kernel accept/SYN queues. Low defaults (e.g., `128`–`4096`) silently drop incoming handshakes during reconnect bursts. Raise to `65535`.
- **`net.ipv4.tcp_rmem` & `tcp_wmem`**: Control per-socket read/write buffer sizes (min / default / max). Large defaults waste GBs of RAM across 100k mostly-idle sockets. Keep min/default tight (`4096 16384 262144`).
- **`net.ipv4.ip_local_port_range`**: Expand (`1024 65535`) for outbound proxy/load-generator connections (note: inbound server sockets do *not* consume ephemeral ports!).

```ini
# /etc/sysctl.d/99-websocket.conf
fs.file-max = 2097152
net.core.somaxconn = 65535
net.ipv4.tcp_max_syn_backlog = 65535
net.ipv4.ip_local_port_range = 1024 65535
net.ipv4.tcp_rmem = 4096 16384 262144
net.ipv4.tcp_wmem = 4096 16384 262144
```
Apply with `sysctl --system` and verify on the live PID via `/proc/<pid>/limits`.

---

### 8. How do you guarantee message ordering and recover missed messages after a brief client disconnect?

TCP guarantees ordered delivery **only within a single unbroken connection**. Once a client drops and reconnects (or traverses multiple backend nodes + Redis Pub/Sub), messages can be missed or arrive slightly out of order relative to a catch-up query.

Use **per-room monotonic sequence numbers (`seq`)**:
1. Assign every persisted message a strict integer `seq` per room (e.g., single-writer Kafka partition, DB sequence/row-lock counter, or Redis `INCR room:{id}:seq` before durable append).
2. Clients persist `last_seq` for each open room.
3. On live message arrival:
   - If `seq <= last_seq`: ignore (duplicate).
   - If `seq == last_seq + 1`: apply immediately and set `last_seq = seq`.
   - If `seq > last_seq + 1`: **gap detected!** Buffer incoming live WS frames in a `pending` array, call `GET /rooms/{id}/messages?after_seq=<last_seq>`, merge REST results + `pending`, sort by `seq`, deduplicate by `message_id`, and commit in order.

```text
last_seq=10 -> receives WS seq=13 -> buffer [13] -> REST ?after_seq=10 returns [11,12,13]
-> merge & dedup -> apply 11, 12, 13 -> last_seq=13
```
This guarantees strict, gap-free ordering across reconnects and distributed nodes without blocking live delivery on slow clients.

---

### 9. Why is `ip_hash` load balancing problematic for mobile clients or corporate NATs?

`ip_hash` routes every client sharing the same source IPv4 address to the exact same backend server. That breaks in two common real-world environments:
1. **Hotspots behind NAT / CGNAT**: An entire enterprise office (5,000 employees behind one gateway IP) or tens of thousands of mobile subscribers sharing a single carrier-grade NAT IP all hash onto **one overloaded node** while sibling nodes sit idle.
2. **Broken stickiness on roaming mobile devices**: A phone walking from Wi-Fi to 5G changes its public IP address mid-handshake. `ip_hash` then sends its next Socket.IO polling request to a **different server**, failing with `400 Session ID unknown`.
3. **Node resize churn**: Adding or removing a backend server changes the hash ring modulus, kicking large fractions of users onto different nodes simultaneously.

Better alternatives:
- Use **LB cookie-based session affinity** (e.g., AWS ALB target-group cookies, HAProxy `cookie SERVERID insert`), which tracks individual client sessions independent of IP.
- Best of all, if your clients do not need HTTP long-polling fallback, configure pure WebSockets with **`least_conn`** load balancing — zero stickiness needed:
```javascript
// Client skips polling handshake completely (no multi-request sid affinity needed)
const socket = io("wss://ws.example.com", { transports: ["websocket"] });
```
```nginx
upstream ws_nodes {
    least_conn;   # Balances by active open sockets rather than source IP hash
    server 10.0.1.10:8000;
    server 10.0.1.11:8000;
    server 10.0.1.12:8000;
}
```
Notice the extra advantage of `least_conn`: when a brand-new pod joins during autoscaling, it immediately has `0` connections and receives new WebSocket upgrades preferentially until balanced with older pods.

---

### 10. How does `@socket.io/redis-adapter` work under the hood?

`@socket.io/redis-adapter` hooks into Socket.IO's `Adapter` interface, replacing purely local room broadcasts with a Redis-backed cross-node protocol. On startup, each server generates a random `uid` and connects two Redis clients (`pubClient` and `subClient`).

When your server calls `io.to("room42").emit("chat", payload)`:
1. The originating node **immediately emits** the packet to its own local sockets inside `room42`.
2. It encodes the packet + target rooms + excluded socket IDs + its own `uid` using **MessagePack** (compact binary encoding) and calls `PUBLISH socket.io#/#room42# <binary_buf>`.
3. Every node subscribed to that channel receives the packet. The originating node checks `packet.uid === self.uid` and **ignores its own echo**.
4. Other nodes decode the packet and deliver it to their local sockets belonging to `room42`.

```javascript
import { createAdapter } from "@socket.io/redis-adapter";
io.adapter(createAdapter(pubClient, subClient));
// io.in("room42").fetchSockets() also uses temporary Redis request/response channels!
```
Cross-node utility methods (`fetchSockets`, `socketsJoin`, `disconnectSockets`) publish a request message with a correlation ID and wait for all peer nodes to reply on a response channel until timeout. For Redis 7.0 Cluster, swap to `createShardedAdapter` so channels stay slot-scoped.

---

### 11. What is the "Fan-Out Problem" in large chat rooms or live sports broadcasts, and how do you mitigate it?

In a small 10-person chat room, 1 message triggers 10 socket writes. In a 100,000-viewer live sports stream or keynote Q&A, **1 message triggers 100,000 writes** (`O(N)` per event). At 50 messages/sec, a single channel generates **5,000,000 deliveries/sec**, saturating Redis egress, event loops, and NIC bandwidth.

Mitigate fan-out across four layers:
1. **Batching / Coalescing**: For high-rate streams (chat floods, live prices, likes), buffer updates for 100–250 ms and emit **one bundled frame** (e.g., array of 10 comments or latest price snapshot) instead of 10 separate syscalls and headers.
2. **Pre-serialize once per node**: JSON-stringify (or MessagePack-encode) the broadcast payload **once**, then write the exact same byte buffer to all 20,000 local sockets instead of calling `JSON.stringify` 20,000 times:
```javascript
const preEncoded = JSON.stringify({ event: "score", home: 2, away: 1 });
for (const ws of roomSockets) {
  if (ws.readyState === WebSocket.OPEN) ws.send(preEncoded);
}
```
3. **Tree / Hierarchical Fan-Out**: Put a thin **Relay/Broker tier** between Redis/Kafka and edge WS gateways so Redis publishes to 5 relays instead of 500 gateway pods directly:
```text
Redis/Kafka -> [Relay 1..5] -> [Edge WS Nodes 1..500] -> [100k+ Viewers]
```
4. **Tiered / Sampled Updates**: For giant rooms (>10k viewers), slow down or aggregate non-critical signals (show `"142 people typing..."` or `"5.2k reactions/s"` rather than individual events), or push read-only bursts via **CDN-cached HTTP polling / HLS-style snapshots** when sub-second latency is unnecessary.

---

### 12. Compare in-memory local room maps + Redis Pub/Sub vs broadcasting every single message through Redis.

There are two ways to wire Redis Pub/Sub to a cluster of WebSocket nodes:

- **Global firehose (single Redis channel `all_messages`)**: Every node subscribes to one channel and filters locally. Simple code, zero `SUBSCRIBE`/`UNSUBSCRIBE` churn, **but terrible scaling**: Node 1 receives 100% of all cluster traffic even if 99% of rooms live on Nodes 2–20. Every node wastes CPU deserializing and discarding unrelated JSON.
- **Lazy per-room channels + local room maps**: Each node tracks `local_rooms[room_id] = Set<WebSocket>`. It sends `SUBSCRIBE ws:room:<id>` **only** when local member count moves `0 -> 1`, and `UNSUBSCRIBE` when it moves `1 -> 0`. Redis routes messages only to nodes actually hosting at least one member of that room.

```text
Global channel:  Node 3 receives 10,000 msg/s, discards 9,950 msg/s (wasted CPU/NIC!)
Per-room map:    Node 3 subscribes only to rooms with local users -> receives 50 msg/s!
```
Reference-counted room join/leave pattern:
```python
async def leave(self, room_id: str, ws: WebSocket):
    sockets = self.local_rooms.get(room_id)
    if not sockets:
        return
    sockets.discard(ws)
    if not sockets:
        del self.local_rooms[room_id]
        await self.pubsub.unsubscribe(f"ws:room:{room_id}")
```
One nuance: if your system has **millions of tiny 2-person rooms** connecting/disconnecting rapidly, high `SUBSCRIBE`/`UNSUBSCRIBE` churn adds Redis control overhead (especially on Redis Cluster). Middle ground: **consistent-hash bucket channels** (e.g., `bucket = crc32(room_id) % 1024`), bounding total Redis channels to 1,024 while cutting irrelevant fan-out by ~1000x.

---

### 13. How do you handle graceful rolling deployments in Kubernetes when pods hold long-lived WebSocket connections?

Default Kubernetes pod termination sends `SIGTERM`, waits `30s`, then sends `SIGKILL` — cutting thousands of WebSockets instantaneously with no warning and triggering a reconnect storm.

Proper graceful rolling drain sequence:
1. **`maxSurge` / `maxUnavailable`**: Set `maxUnavailable: 0, maxSurge: 1` (or 10%) so new pods are ready and absorbing traffic **before** old pods drain.
2. **Readiness probe + `preStop` delay**: When `SIGTERM` arrives, immediately fail `/readyz` and sleep `10s` in `preStop` so kube-proxy / Ingress / ALB finishes removing the pod IP from load-balancer pools before you stop accepting upgrades.
3. **Staggered client draining**: Close sockets gradually over 30–60s (e.g., 2–3% per second) using WebSocket close code **`1001 Going Away`**, keeping clients' reconnect waves evenly spread.
4. **Long grace period**: Set `terminationGracePeriodSeconds: 120` (greater than `preStop` + drain window).

```yaml
spec:
  terminationGracePeriodSeconds: 120
  containers:
    - name: ws-gateway
      lifecycle:
        preStop:
          exec:
            command: ["sh", "-c", "sleep 10"]
```
Combine this with client-side exponential backoff + full jitter so zero user errors or CPU spikes appear during routine production deploys.

---

### 14. Explain how `permessage-deflate` memory overhead multiplies at 100,000 concurrent connections.

`permessage-deflate` (RFC 7692) runs zlib DEFLATE compression independently per WebSocket connection. By default, zlib allocates a 32 KB sliding window (`windowBits=15`) plus internal hash tables, state structs, and output buffers for **both** the deflate (send) and inflate (receive) contexts — totaling roughly **256–320 KB per live socket**.

At small scale (500 users), `500 x 300 KB = 150 MB` is invisible. At **100,000 concurrent connections**:
```text
100,000 sockets x 260 KB (deflate + inflate) = ~26 GB RAM JUST for zlib buffers!
```
Meanwhile, typical WebSocket chat/status frames are 80–250 bytes of JSON, where compression yields minimal savings (and can actually *inflate* tiny frames) while burning significant CPU.

Production options:
1. **Disable `permessage-deflate` entirely** when sending small JSON messages or already-compressed binary payloads:
```javascript
// Node.js `ws` library: disable permessage-deflate for predictable low RSS
const wss = new WebSocketServer({ port: 8080, perMessageDeflate: false });
```
```python
# Python `websockets` library: disable compression
async with websockets.serve(handler, "0.0.0.0", 8080, compression=None):
    ...
```
2. **Use `server_no_context_takeover` / `client_no_context_takeover`**: Frees zlib state between messages (trades compression ratio for dramatically lower idle RAM).
3. **Reduce `windowBits` (e.g., `10`) and set a size threshold** (e.g., only compress payloads > 1 KB).

Always benchmark idle RSS memory with 10k realistic TLS connections before sizing production clusters.

---

### 15. How do you implement idempotent message delivery on the client when combining REST catch-up with live WebSocket streams?

Whenever a client reconnects and calls `GET /rooms/{id}/messages?after_seq=100` while live WebSocket frames continue arriving, overlap is inevitable: message `seq=103` may be pushed live over WebSocket **and** returned inside the REST response. Without idempotency, users see duplicate chat messages or double-counted balances.

Make ingestion **strictly idempotent** by keying on a server-generated immutable `message_id` (UUID/ULID) alongside monotonic `seq`:
```javascript
class RoomDeduplicator {
  constructor() {
    this.lastSeq = 0;
    this.seen = new Set(); // Bounded (e.g., last 5,000 IDs) in long-lived tabs
  }
  apply(msg, renderFn) {
    if (this.seen.has(msg.id) || msg.seq <= this.lastSeq) return false;
    this.seen.add(msg.id);
    if (this.seen.size > 5000) this.seen.delete(this.seen.values().next().value);
    this.lastSeq = msg.seq;
    renderFn(msg);
    return true;
  }
}
```
Pair this with optimistic client sends using a **`client_nonce` / `idempotency_key`**: when the client retries an unacknowledged send after a drop, the server deduplicates `UNIQUE(room_id, client_nonce)` in Postgres/Redis and returns the exact same `message_id` and `seq` — guaranteeing users neither lose nor duplicate messages end to end.
