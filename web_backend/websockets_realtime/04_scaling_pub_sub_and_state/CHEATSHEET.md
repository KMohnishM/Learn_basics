# Scaling, Pub/Sub, and State — Cheatsheet

## Backplane Comparison

| Mechanism | Persistence | Replay | Cluster Fan-Out | Latency | Best Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Redis Pub/Sub** | None | No | `O(N)` all nodes | <1 ms | Ephemeral fan-out (cursors, typing) |
| **Redis 7 Sharded Pub/Sub** | None | No | Slot-routed | <1 ms | High-scale ephemeral fan-out |
| **Redis Streams** | Memory (+AOF) | Yes (`XREAD`/`XRANGE`) | Key-sharded | ~1 ms | Durable chat replay, SSE `Last-Event-ID` |
| **Apache Kafka** | Disk log | Yes (offsets) | Partitioned | Low ms | High-volume durable backbone, audit |

## Load Balancing Quick Rules

- **Raw WebSockets**: `least_conn` (no sticky sessions required post-upgrade).
- **Socket.IO w/ polling fallback**: **LB cookie stickiness** required (avoid `ip_hash` behind corporate/mobile NATs).
- **Cross-node delivery**: Sticky sessions NEVER solve Node A -> Node B messaging; use Redis/Streams/Kafka backplane.

## Linux Kernel Tuning for C100K (`/etc/sysctl.d/99-websocket.conf`)

| Parameter | Recommended | Why |
| :--- | :--- | :--- |
| `ulimit -n` / `LimitNOFILE` | `500000` | 1 FD per socket (`EMFILE` otherwise) |
| `fs.file-max` | `2097152` | System-wide descriptor ceiling |
| `net.core.somaxconn` | `65535` | Accept queue depth for reconnect bursts |
| `net.ipv4.tcp_max_syn_backlog` | `65535` | SYN queue depth |
| `net.ipv4.ip_local_port_range` | `1024 65535` | Outbound proxy / load-test ephemeral ports |
| `net.ipv4.tcp_rmem` / `tcp_wmem` | `4096 16384 262144` | Prevent huge per-socket RAM at idle |

> Memory trap: Default `permessage-deflate` (`windowBits=15`) uses ~260 KB/socket (~26 GB RAM at 100k sockets). Disable it for small JSON frames or use `no_context_takeover`.

## Redis Presence & Sharded Pub/Sub Commands

```redis
# 1. Presence TTL key (refresh every 20-25s; never write SQL on connect/disconnect)
SET presence:user:42 "online" EX 60
MGET presence:user:1 presence:user:2 presence:user:42   # Pull-on-view batch check

# 2. Room online list via Sorted Set (score = Unix last_seen)
ZADD presence:room:general 1735100025 "user:42"
ZRANGEBYSCORE presence:room:general 1735099965 +inf
ZREMRANGEBYSCORE presence:room:general -inf 1735099964

# 3. Typing indicator (short TTL auto-expires on crash; client throttles to 1 / 3s)
SET typing:general:42 "1" EX 5

# 4. Redis 7.0+ Sharded Pub/Sub (no cluster-wide broadcast!)
SSUBSCRIBE ws:room:{42}
SPUBLISH   ws:room:{42} '{"id":"m1","seq":10,"text":"hi"}'

# 5. Redis Streams durable publish & gap replay
XADD stream:room:42 MAXLEN ~ 10000 * data '{"seq":10,"text":"hi"}'
XRANGE stream:room:42 (1735100000000-0 + COUNT 100
```

## Socket.IO Redis Adapter (Node.js)

```javascript
import { createAdapter } from "@socket.io/redis-adapter";
// Use createShardedAdapter(pub, sub) for Redis 7.0+ Cluster
const pub = createClient({ url });
const sub = pub.duplicate();
await Promise.all([pub.connect(), sub.connect()]);
io.adapter(createAdapter(pub, sub));
```

## Reconnection Storm Defense Checklist

- [ ] **Client backoff + full jitter**: `delay = Math.random() * Math.min(30_000, 500 * 2 ** attempt)`
- [ ] **Kubernetes drain**: Fail `/readyz` -> `preStop: sleep 10` -> close sockets staggered (`1001 Going Away`, ~2%/sec) -> `terminationGracePeriodSeconds: 120`
- [ ] **Server admission control**: Token bucket on upgrades; reject excess with HTTP `503` / WS `1013 Try Again Later`
- [ ] **Stateless auth**: Local JWT JWKS verification (no SQL session lookup per reconnect)

## Gap Recovery & Idempotency Flow

1. Server stamps every room message with monotonic `seq` + immutable `message_id`.
2. Client tracks `lastSeq` and bounded `seenIds` `Set`.
3. `seq <= lastSeq` or `id in seenIds` -> drop (idempotent).
4. `seq === lastSeq + 1` -> commit immediately, `lastSeq = seq`.
5. `seq > lastSeq + 1` -> buffer live frames, call `GET /rooms/{id}/messages?after_seq={lastSeq}`, merge + dedup + sort by `seq` + commit.
6. Client retries include `client_nonce` enforced via server `UNIQUE(room_id, client_nonce)`.

## Presence Fan-Out Rules

- Never broadcast presence globally in rooms > 500 users (O(N^2) explosion).
- Prefer **pull-on-view** (`MGET` visible viewport) + **batched diffs** (every 2-5s).
- Pre-serialize broadcast JSON **once** per node before looping over local sockets.
