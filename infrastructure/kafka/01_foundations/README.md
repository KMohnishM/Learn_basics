# Module 1: Apache Kafka Foundations

Apache Kafka is a distributed event streaming platform built around an append-only, immutable commit log. To use Kafka reliably in production, you must understand why it rejects the traditional message-queue model, how its storage engine turns sequential disk writes into millions of messages per second, how KRaft coordinates cluster state without ZooKeeper, and how replication guarantees durability under node failures.

---

## Table of Contents

1. [What Kafka Is and Why It Exists](#1-what-kafka-is-and-why-it-exists)
2. [Core Kafka Architecture](#2-core-kafka-architecture)
3. [Topics and Partitions in Depth](#3-topics-and-partitions-in-depth)
4. [Replication and In-Sync Replicas (ISR)](#4-replication-and-in-sync-replicas-isr)
5. [KRaft Mode: Modern Kafka Without ZooKeeper](#5-kraft-mode-modern-kafka-without-zookeeper)
6. [Storage Internals: Segments, Indexes, and Physical Layout](#6-storage-internals-segments-indexes-and-physical-layout)
7. [Consumer Groups and Partition Assignment](#7-consumer-groups-and-partition-assignment)
8. [Record Retention and Log Compaction](#8-record-retention-and-log-compaction)
9. [Zero-Copy I/O and OS Page Cache](#9-zero-copy-io-and-os-page-cache)
10. [Local Development Environment and CLI Lab](#10-local-development-environment-and-cli-lab)

---

## 1. What Kafka Is and Why It Exists

### The Limitations of Traditional Message Queues

Before Kafka, enterprise messaging relied heavily on broker-centric queues such as RabbitMQ (AMQP) and ActiveMQ (JMS). In a traditional message queue, the broker is stateful with respect to individual message consumption:

1. **Destructive Consumption**: When a consumer acknowledges a message, the broker deletes it from the queue. Once consumed, the message is gone forever. If a consumer deploys a bug that corrupts downstream state, you cannot replay yesterday's events to rebuild state.
2. **Broker-Side Tracking Overhead**: Traditional brokers maintain per-message delivery state (delivered, unacknowledged, redelivered, dead-lettered) in memory and index structures. Under massive backlogs (millions of unread messages), broker memory pressure spikes and queue throughput degrades rapidly.
3. **Scaling vs. Ordering Dilemma**: If you attach multiple competing consumers to a single RabbitMQ queue to scale throughput, messages are dispatched round-robin across workers. Worker B may finish message 2 before Worker A finishes message 1, destroying per-entity ordering.
4. **Expensive Fan-Out Coupling**: If a new downstream service (for example, a fraud detector or search indexer) needs the same events already consumed by billing, you must reconfigure exchanges/bindings to duplicate messages into a new queue before they arrive.

### Kafka as a Distributed Commit Log

Kafka approaches the problem by modeling messaging as a **distributed, partitioned, append-only commit log**, conceptually identical to the Write-Ahead Log (WAL) in PostgreSQL or RocksDB.

```text
Traditional Queue (Destructive Read)
  Producer ---> [ msg4 | msg3 | msg2 | msg1 ] ---> Consumer (msg1 deleted on ACK)

Kafka Commit Log (Immutable Append-Only)
  Producer ---> [ 0 | 1 | 2 | 3 | 4 | 5 ] (retained on disk)
                   ^           ^
                   |           |
       Consumer Group B    Consumer Group A
       (Analytics: off=1)  (Billing: off=4)
```

Key architectural consequences of the log abstraction:

- **Reads do not mutate the log**: Consuming a record only advances a client's numeric cursor (its **offset**).
- **Multi-subscriber by default**: A thousand independent consumer groups can read the exact same topic at completely different speeds—real-time microservices at the tail, batch ETL jobs hours behind, and disaster-recovery replay consumers reading from offset `0`.
- **Decoupled retention**: Retention is governed by time or size on disk, not by whether consumers have read the data.
- **Dumb broker, smart consumer**: Brokers do not track individual message ACKs in memory; they simply append sequential batches and serve byte ranges on request.

### The Event Streaming Paradigm

Kafka is more than a queue; it is a durable event store and streaming backbone. Events represent immutable facts (`OrderPlaced`, `InventoryReserved`, `PaymentSettled`) stored in strict chronological order per partition. Instead of overwriting rows in a shared database or making synchronous point-to-point REST calls across microservices, services publish facts to Kafka and react to streams asynchronously.

### Core Production Use Cases

| Use Case | How Kafka Enables It | Why Traditional Queues Struggle |
|---|---|---|
| **Event Sourcing** | Stores every state transition as an ordered immutable event stream; applications materialize current state by replaying from offset `0` or from snapshots. | Messages are deleted upon acknowledgement, making full state reconstruction impossible. |
| **Change Data Capture (CDC)** | Tools like Debezium stream database WAL/binlog inserts, updates, and deletes into Kafka topics with per-row key ordering and log compaction. | No built-in key compaction or multi-consumer replay if a search index or cache must be rebuilt from scratch. |
| **Stream Processing** | Kafka Streams and Apache Flink consume partitions continuously for windowed aggregations, deduplication, anomaly detection, and stream-table joins. | Lacks partitioned state locality and deterministic replay required for exactly-once stateful stream processing. |
| **Decoupled Microservices** | Producers emit domain events without knowing downstream subscribers; absorbs traffic spikes (backpressure) without dropping requests or cascading timeouts. | Fan-out requires explicit broker topology changes per new consumer; large backlogs degrade broker latency. |
| **Immutable Audit Logs** | Regulatory and security events are retained for weeks, months, or indefinitely (with tiered storage) as an append-only source of truth. | Ephemeral storage design makes long-term compliance logs impractical. |

---

## 2. Core Kafka Architecture

A Kafka deployment forms a hierarchy from physical cluster nodes down to individual byte-level records:

```text
Kafka Cluster
 ├── Broker 1 (Node ID: 1)
 │    ├── Topic "orders" - Partition 0 [Leader]   --> 0000000000.log, .index, .timeindex
 │    └── Topic "orders" - Partition 1 [Follower] --> replicated from Broker 2
 ├── Broker 2 (Node ID: 2)
 │    ├── Topic "orders" - Partition 0 [Follower] --> replicated from Broker 1
 │    └── Topic "orders" - Partition 1 [Leader]   --> 0000000000.log, .index, .timeindex
 └── Broker 3 (Node ID: 3)
      ├── Topic "orders" - Partition 0 [Follower]
      └── Topic "orders" - Partition 1 [Follower]
```

### Cluster and Brokers

A **Kafka cluster** is a set of server processes called **brokers**. Each broker is identified by an integer `node.id` (formerly `broker.id`). Clients connect initially to any reachable broker listed in `bootstrap.servers`, send a `MetadataRequest`, and receive the full cluster topology: all live brokers, topics, partitions, and which broker currently leads each partition. Clients then connect directly to the partition leaders without an intermediate proxy hop.

### Topics and Partitions

- **Topic**: A logical named stream of records (for example, `payments.transactions.v1`). Topics are always multi-producer and multi-subscriber.
- **Partition**: The physical unit of storage, ordering, and replication. Every topic is split into one or more partitions (`0` to `N-1`). A partition is an ordered, immutable, append-only sequence of records hosted on a single broker (its leader) and optionally replicated to follower brokers.

Kafka guarantees **strict ordering only within a single partition**, never across partitions of the same topic.

### Anatomy of a Kafka Record and RecordBatch

Since Kafka 0.11 (Record Format v2, magic byte `2`), brokers store and transfer records inside a **RecordBatch** rather than one loose message at a time. Batching at the wire and storage layer enables delta encoding, batch-level CRCs, batch-level compression, and idempotency/transaction tracking.

```text
RecordBatch (v2)
 ├── baseOffset (int64)           -- First offset in this batch
 ├── batchLength (int32)          -- Byte length of the remaining batch fields
 ├── partitionLeaderEpoch (int32) -- Epoch used to detect zombie leaders / log divergence
 ├── magic (int8)                 -- Format version (2)
 ├── crc (int32)                  -- CRC32C checksum covering attributes through records
 ├── attributes (int16)           -- Bitmask: compression codec, timestamp type, transactional, control
 ├── lastOffsetDelta (int32)      -- Offset of last record minus baseOffset
 ├── baseTimestamp (int64)        -- Timestamp of first record in batch
 ├── maxTimestamp (int64)         -- Maximum timestamp in batch
 ├── producerId (int64)           -- PID for idempotent/transactional producer (-1 if disabled)
 ├── producerEpoch (int16)        -- Epoch of producer PID
 ├── baseSequence (int32)         -- Sequence number of first record for deduplication
 └── records[]                    -- Array of compressed or uncompressed Records
      └── Record
           ├── length (varint)
           ├── attributes (int8)
           ├── timestampDelta (varint) -- Offset from baseTimestamp
           ├── offsetDelta (varint)    -- Offset from baseOffset
           ├── keyLength (varint)
           ├── key (byte[])            -- Optional; null means keyLength = -1
           ├── valueLength (varint)
           ├── value (byte[])          -- Payload; null denotes a tombstone in compacted topics
           └── headers[]               -- Array of (headerKey: string, headerValue: byte[])
```

Each logical record therefore exposes five core fields to applications:

1. **Key (`byte[]`, nullable)**: Used for deterministic partition routing and log compaction identity.
2. **Value (`byte[]`, nullable)**: The opaque event payload (JSON, Avro, Protobuf, or binary). Brokers never inspect or deserialize record values.
3. **Timestamp (`long`)**: Either `CreateTime` (set by producer) or `LogAppendTime` (overwritten by broker upon append, configured via `log.message.timestamp.type`).
4. **Headers (`Header[]`)**: Key-value metadata pairs (trace IDs, schema IDs, content-type, source service) inspected without deserializing the payload.
5. **Offset (`long`)**: Monotonically increasing 64-bit integer assigned sequentially by the partition leader starting at `0`.

### How Offsets Track Position and Consistency

Three distinct offset watermarks govern every partition:

- **Log End Offset (LEO)**: The offset of the *next* record to be appended to a replica. If offsets `0..99` exist, `LEO = 100`.
- **High Watermark (HW)**: The highest offset that has been replicated to **all** In-Sync Replicas. Consumers can only fetch records up to `HW - 1`. This guarantees a consumer never reads uncommitted data that could vanish if the leader crashes before replication completes.
- **Committed Offset**: The position saved by a consumer group (in the internal `__consumer_offsets` topic) indicating the next offset the group intends to process upon restart or rebalance.

---

## 3. Topics and Partitions in Depth

### Why Partition Topics?

1. **Breaking Single-Machine Storage Limits**: A topic receiving 50 TB of events cannot live on one disk. Splitting it into 30 partitions spreads 30 smaller logs across 10 brokers (~5 TB per broker).
2. **Write Parallelism**: Each partition has one leader broker handling appends. Splitting writes across partitions distributes CPU, NIC, and disk I/O across all brokers in the cluster.
3. **Consumer Parallelism**: Within a single consumer group, Kafka enforces an exclusive ownership rule: **one partition can be assigned to at most one consumer instance in the group at a time**. Consequently, the partition count defines the hard upper bound on parallel consumers in a group.

```text
Topic "payments" (4 Partitions) + Consumer Group "fraud-engine" (4 Consumers) -> Max Parallelism
  Partition 0 ---> Consumer 1
  Partition 1 ---> Consumer 2
  Partition 2 ---> Consumer 3
  Partition 3 ---> Consumer 4

If you add Consumer 5 to "fraud-engine":
  Consumer 5 stays IDLE (0 partitions assigned).
```

### Data Distribution and Key-Based Routing

When a producer publishes a record without specifying an explicit partition number, the default partitioner applies two rules:

1. **Key is non-null**: Computes `Utils.toPositive(Utils.murmur2(keyBytes)) % numPartitions`. Because Murmur2 is deterministic and platform-independent, all records with key `customer-42` always land on the exact same partition—preserving strict chronological ordering for that customer.
2. **Key is null**: Modern Kafka uses the **Sticky Partitioner** (KIP-480). Instead of cycling every individual record round-robin across partitions (which creates tiny single-record batches), the producer sticks to one partition until its batch fills (`batch.size`) or `linger.ms` expires, then rotates to another partition.

> **Critical Design Constraint**: Never casually increase partitions on a topic where consumers rely on key-based ordering or stateful aggregation. Changing `numPartitions` from `6` to `12` alters `murmur2(key) % numPartitions` for existing keys—old events for `customer-42` remain on Partition 2 while new events land on Partition 8, breaking ordering across historical and live data. Furthermore, Kafka **cannot decrease** the partition count of an existing topic.

### Partition Count Trade-Offs

More partitions increase parallelism, but partitions are not free:

| Dimension | Cost of Excessive Partitions |
|---|---|
| **OS File Descriptors** | Each partition has at least one `.log`, `.index`, `.timeindex`, and `.snapshot` file per segment. 10,000 partitions on a broker with 3 segments each requires ~120,000 open file descriptors (`ulimit -n`). |
| **Client Memory** | Producers allocate `RecordAccumulator` batches per target partition (`batch.size` per active partition), reducing batch fill ratios and raising memory/GC overhead. |
| **End-to-End Replication Load** | Follower fetch threads pack fewer bytes per partition when data is thinly spread, lowering compression efficiency and increasing per-request overhead. |
| **Unavailability During Broker Failure** | When a broker fails, the controller must elect new leaders and broadcast metadata updates for every partition hosted on that node. Even in KRaft mode, tens of thousands of partition re-elections per failed broker consume CPU and network bandwidth. |

**Practical Sizing Heuristic**:

```text
Required Partitions = max(
    Target Topic Throughput / Single-Partition Producer Throughput,
    Target Topic Throughput / Single-Consumer Processing Throughput
)
```

For example, if target throughput is `120 MB/s`, a single partition producer sustains `30 MB/s`, and a single consumer instance processes `10 MB/s` (because of database writes), you need `max(4, 12) = 12` partitions—rounded to a multiple of your broker count (e.g., 12 partitions across 3 or 6 brokers) for balanced leader distribution.

---

## 4. Replication and In-Sync Replicas (ISR)

Kafka achieves fault tolerance without sacrificing append performance by replicating partitions across distinct brokers (ideally spread across availability zones via `broker.rack`).

### Leader and Follower Model

For a topic with `replication.factor=3`:

- **1 Leader Replica**: Handles all client `Produce` requests and `Fetch` requests (unless rack-aware follower fetching is explicitly configured via `client.rack` and `replica.selector.class`).
- **2 Follower Replicas**: Passive replicas that run background fetcher threads (`ReplicaFetcherThread`) pulling records sequentially from the leader using the same `Fetch` protocol consumers use.

### How ISR Works

The **In-Sync Replicas (ISR)** list is the subset of replicas (always including the leader) considered caught up with the leader. A follower remains in the ISR as long as it issues fetch requests and catches up to the leader's Log End Offset within `replica.lag.time.max.ms` (default: `30000` ms / 30 seconds).

```text
Leader (Broker 1)   LEO = 1050, HW = 1048
 ├── Follower (Broker 2) LEO = 1050 (lag: 0ms)   --> IN ISR
 └── Follower (Broker 3) LEO = 900  (stalled 35s) --> DROPPED FROM ISR (exceeded replica.lag.time.max.ms)

ISR shrinks from [1, 2, 3] to [1, 2].
HW immediately advances to 1050 because all remaining ISRs [1, 2] have offset 1049!
```

When Broker 3 recovers from its GC pause or network hiccup and fetches up to the leader's current LEO, the leader notifies the KRaft controller via `AlterPartition` to add Broker 3 back into the ISR.

### Durability Math: `acks=all` + `min.insync.replicas`

A common production pitfall is configuring `acks=all` without setting `min.insync.replicas`.

- `acks=all` (`-1`) instructs the leader to wait for **all replicas currently in the ISR**—NOT all replicas in the replication factor.
- If `replication.factor=3` and two followers die, the ISR shrinks to `[Leader]`. With default `min.insync.replicas=1`, the leader satisfies `acks=all` alone! If that single broker then loses its disk, committed data is lost.

Production durability requires three settings working together:

```properties
# Broker / Topic configuration
default.replication.factor=3
min.insync.replicas=2
unclean.leader.election.enable=false

# Producer configuration
acks=all
```

Failure tolerance matrix for `replication.factor=3`, `min.insync.replicas=2`, `acks=all`:

| Alive Brokers in ISR | Write Result (`acks=all`) | Read Availability | Data Loss Guarantee |
|---|---|---|---|
| **3 of 3** | Succeeds (waits for 3 replicas) | Available | Zero data loss |
| **2 of 3** (1 node down) | Succeeds (2 >= `min.insync.replicas=2`) | Available | Zero data loss |
| **1 of 3** (2 nodes down) | **Fails** (`NotEnoughReplicasException`) | Reads up to HW still succeed if leader is up | Zero data loss (chooses Consistency over Write Availability) |

### Unclean Leader Election and Leader Failover

When the active leader of a partition crashes, the **Controller** detects the failure (after `broker.session.timeout.ms`, default `9000` ms in KRaft) and elects a new leader from the remaining alive replicas in the **ISR**.

What if the leader crashes *and* no alive replica exists in the ISR (for example, both followers had already fallen out of ISR before the leader died)?

- **`unclean.leader.election.enable=false` (Recommended Default)**: The partition remains offline (unavailable for reads and writes) until one of the previous ISR replicas comes back online. Guarantees **zero committed data loss**.
- **`unclean.leader.election.enable=true`**: The controller elects an out-of-sync follower outside the ISR as the new leader. Writes resume immediately, but any committed records that existed only on the dead leader are **permanently lost**, and consumers holding offsets past the new leader's LEO face silent offset truncation or gaps.

---

## 5. KRaft Mode: Modern Kafka Without ZooKeeper

Prior to Kafka 3.3 (production-ready) and Kafka 4.0 (complete ZooKeeper removal), Kafka depended on an external Apache ZooKeeper ensemble to elect the controller, track live brokers via ephemeral znodes, and store topic/partition/ACL metadata.

### Why ZooKeeper Was Removed (KIP-500)

1. **Dual-System Operational Burden**: Teams had to operate, secure (SASL/TLS), monitor, back up, and upgrade two completely separate distributed systems with different JVM tuning and configuration models.
2. **Metadata Bottleneck and Slow Failover**: When a ZooKeeper-backed controller failed, the newly elected controller had to read every topic, partition, and replica znode from ZooKeeper across the network and rebuild in-memory state before accepting changes. On clusters with 100,000+ partitions, controller failover could stall metadata operations for minutes.
3. **Split-State Bugs**: ZooKeeper held the source of truth while the active controller held an asynchronous in-memory cache and pushed RPCs (`LeaderAndIsr`, `UpdateMetadata`) to brokers. Dropped RPCs or ZooKeeper session expirations caused brokers and the controller to disagree on partition leadership.

### How KRaft Works

KRaft (Kafka Raft) eliminates ZooKeeper by making Kafka manage its own metadata as an event-sourced Raft log stored inside a single-partition internal topic: **`__cluster_metadata`**.

```text
        +---------------------------------------------------------+
        |                  KRaft Controller Quorum                |
        |  [Controller 1: Active] <=== Raft ===> [Controller 2]   |
        |          |                   Logs      [Controller 3]   |
        +----------|----------------------------------------------+
                   |  __cluster_metadata (Event-sourced Metadata Log)
                   |  (Brokers pull metadata snapshots + deltas via Fetch)
         +---------+--------------------+--------------------+
         v                              v                    v
   [Broker 101]                   [Broker 102]         [Broker 103]
```

Key architectural properties of KRaft:

- **Raft Quorum Election**: Controller nodes (`process.roles=controller`) elect one **Active Controller** via Raft consensus (requires a strict majority `(N/2) + 1`, so run 3 or 5 controllers in production).
- **Hot Standby Controllers**: Inactive controller nodes continuously replicate `__cluster_metadata` via Raft and apply records to their in-memory metadata image. If the active controller dies, a standby already holds the full cluster state in memory—controller failover finishes in milliseconds rather than minutes.
- **Pull-Based Broker Synchronization**: Instead of the controller pushing monolithic `UpdateMetadata` requests to every broker, brokers periodically send `Fetch` requests to the active controller to pull incremental metadata records (plus periodic metadata snapshots), guaranteeing eventual convergence to the exact same log offset.
- **Scale**: Clusters cleanly scale to millions of partitions because metadata propagation is incremental and log-backed.

### Combined Mode vs. Isolated Mode

| Deployment Mode | `process.roles` Setting | Architecture | When to Use |
|---|---|---|---|
| **Combined Mode** | `broker,controller` | Same JVM acts as both data broker and Raft controller voter. | Local development, CI pipelines, small single-node or compact 3-node test clusters. Risky in heavy production because broker GC pauses or disk saturation can disrupt Raft quorum heartbeats. |
| **Isolated (Dedicated) Mode** | `controller` (3 or 5 nodes) and `broker` (N nodes) | Controller quorum runs on dedicated lightweight nodes with isolated disks; brokers only serve client traffic. | **All production clusters.** Isolates metadata consensus latency from heavy produce/fetch disk I/O. |

### Inspecting KRaft Quorum State

Run `kafka-metadata-quorum` (or `kafka-metadata-quorum.sh` in Apache tarballs) to verify quorum health and replication lag:

```bash
# Check current Raft leader, quorum voters, and high watermark
kafka-metadata-quorum --bootstrap-server localhost:9092 describe --status

# View replication lag and last-caught-up timestamp for every controller and broker observer
kafka-metadata-quorum --bootstrap-server localhost:9092 describe --replication
```

---

## 6. Storage Internals: Segments, Indexes, and Physical Layout

Kafka does not store an entire partition in one monolithic multi-terabyte file. Deleting expired records from the beginning of a single file would require rewriting gigabytes of data. Instead, each partition directory is divided into **log segments**.

### Physical Directory Layout

For topic `orders-events`, partition `0`, on a broker configured with `log.dirs=/var/lib/kafka/data`:

```text
/var/lib/kafka/data/orders-events-0/
 ├── 00000000000000000000.log          # Closed segment: offsets 0 .. 1,420,999
 ├── 00000000000000000000.index        # Sparse offset -> physical byte position index
 ├── 00000000000000000000.timeindex    # Sparse timestamp -> relative offset index
 ├── 00000000000001421000.log          # Active segment: offsets 1,421,000+ (receives writes)
 ├── 00000000000001421000.index        # Active offset index (memory-mapped)
 ├── 00000000000001421000.timeindex    # Active time index (memory-mapped)
 ├── 00000000000001421000.snapshot     # Producer PID/sequence snapshot for recovery
 ├── leader-epoch-checkpoint           # Maps leader epoch -> start offset
 └── partition.metadata                # Topic UUID stored at partition root
```

Every segment file is named using the **20-digit zero-padded base offset** of the first record contained in that segment.

### Active vs. Closed Segments and Segment Rolling

- Only the newest segment—the **active segment**—accepts new appends.
- All earlier segments are **closed (immutable)** segments. Retention deletion and log compaction operate *exclusively* on closed segments; Kafka never deletes or compacts the active segment.
- Kafka **rolls** (closes the current segment and opens a new one) whenever *any* of these thresholds is reached:
  - `log.segment.bytes` (default: `1073741824` = 1 GB)
  - `log.roll.ms` / `log.roll.hours` (default: `168` hours = 7 days since the first message in the segment)
  - Offset or time index reaches `log.index.size.max.bytes` (default: `10485760` = 10 MB)

### Sparse Offset Index (`.index`) and Time Index (`.timeindex`)

Indexing every single record offset would consume gigabytes of index files and degrade write performance. Instead, Kafka builds **sparse indexes** controlled by `log.index.interval.bytes` (default: `4096` bytes). An entry is appended to `.index` and `.timeindex` only after at least `4096` bytes of record batches have been written since the last index entry.

Each `.index` entry is fixed at **8 bytes**:
- `relativeOffset` (4 bytes): `offset - baseOffset` (saves 4 bytes compared to storing a 64-bit offset).
- `position` (4 bytes): Physical byte offset inside the `.log` file.

Each `.timeindex` entry is fixed at **12 bytes**:
- `timestamp` (8 bytes): Monotonically non-decreasing timestamp.
- `relativeOffset` (4 bytes): `offset - baseOffset`.

### Lookup Algorithm: Binary Search + Bounded Sequential Scan

When a consumer asks for offset `1,421,855`:

```text
1. Find Segment:
   Segment map in memory: [0 -> seg0, 1421000 -> seg1]
   Selects segment base offset 1421000 (00000000000001421000.*).

2. Binary Search .index (mmap'd in RAM):
   Entries in 00000000000001421000.index:
     [relOffset: 0     -> pos: 0]
     [relOffset: 512   -> pos: 4192]
     [relOffset: 840   -> pos: 8304]   <-- Largest relative offset <= (1421855 - 1421000 = 855)
     [relOffset: 1200  -> pos: 12450]

3. Sequential Scan in .log:
   Jump directly to byte 8304 in 00000000000001421000.log.
   Scan forward at most ~4 KB (15 records) to locate exact offset 1,421,855.
```

Because index files are small and mapped into memory via `mmap()`, lookups run in microseconds with zero random disk reads across the massive `.log` file.

---

## 7. Consumer Groups and Partition Assignment

A **Consumer Group** is a logical set of consumer instances sharing the same `group.id`. Kafka balances partitions across live members of the group so every partition is processed concurrently while preserving per-partition ordering.

### The Group Coordinator

For each consumer group, one broker is designated as the **Group Coordinator**—specifically, the leader of the `__consumer_offsets` partition selected by:

```text
targetPartition = Math.abs(groupId.hashCode()) % offsetsTopicPartitionCount  (default 50)
```

The Group Coordinator manages group membership, detects dead consumers via heartbeats (`session.timeout.ms`, `heartbeat.interval.ms`) and poll deadlines (`max.poll.interval.ms`), stores committed offsets, and orchestrates partition **rebalances** whenever consumers join, crash, leave cleanly, or subscribed topics add partitions.

### Partition Assignment Strategies (`partition.assignment.strategy`)

| Strategy | How It Assigns | Rebalance Behavior | Strengths & Weaknesses |
|---|---|---|---|
| **`RangeAssignor`** (Default) | Per topic: sorts partitions numerically and consumers lexicographically; assigns contiguous ranges. | **Eager** (stop-the-world). | Co-partitions topics with identical partition counts (useful for stream joins), **but** overloads the first consumer when partition counts are not divisible across multiple topics. |
| **`RoundRobinAssignor`** | Pools all partitions from all subscribed topics into one sorted list and cycles one-by-one across consumers. | **Eager** (stop-the-world). | Very balanced distribution when all consumers subscribe to the same topics; suffers churn during rebalances. |
| **`StickyAssignor`** | Achieves balanced assignment while preserving as many existing partition-to-consumer mappings as possible. | **Eager** (still revokes all partitions at start of rebalance). | Minimizes state loss across rebalances, but still pauses the entire group briefly. |
| **`CooperativeStickyAssignor`** | Sticky assignment using the **Incremental Cooperative Rebalance Protocol (KIP-429)**. | **Cooperative** (incremental, multi-phase). | **Best choice for production.** Only revokes the subset of partitions that actually move to a different consumer; remaining partitions keep consuming uninterrupted. |

### Eager vs. Cooperative Rebalancing

```text
Eager Rebalance (Range / RoundRobin / Sticky):
  [C1: P0, P1]  [C2: P2, P3]  -- C3 joins -->
  STOP ALL CONSUMPTION (C1 revokes P0,P1; C2 revokes P2,P3)
  JoinGroup -> SyncGroup ->
  [C1: P0, P1]  [C2: P2]  [C3: P3]  (Every consumer paused even though P0,P1,P2 stayed!)

Cooperative Rebalance (CooperativeStickyAssignor):
  [C1: P0, P1]  [C2: P2, P3]  -- C3 joins -->
  Phase 1: C1 keeps P0,P1; C2 revokes ONLY P3 (P2 keeps running!)
  Phase 2: Coordinator assigns P3 -> C3
  Zero pause for P0, P1, and P2!
```

---

## 8. Record Retention and Log Compaction

Kafka manages disk usage at the closed-segment level using `cleanup.policy`:

### 1. Time- and Size-Based Deletion (`cleanup.policy=delete`)

- **Time-based retention**:
  - `log.retention.ms` (highest precedence), `log.retention.minutes`, or `log.retention.hours` (default: `168` hours = 7 days).
  - **Crucial detail**: Retention checks the **maximum record timestamp** in a closed segment (`maxTimestamp`), *not* the OS file modification time. If a segment spans Monday to Wednesday and retention is 7 days, the entire segment becomes eligible 7 days after Wednesday's timestamp.
  - Set `-1` to retain forever (unlimited time).
- **Size-based retention**:
  - `log.retention.bytes` (default: `-1` unlimited). Applies **per partition**, not per topic! A topic with 10 partitions and `retention.bytes=10737418240` (10 GB) can hold up to `100 GB` total across the cluster.
- When both time and size limits are set, whichever threshold a closed segment breaches first triggers deletion. Background cleaner checks run every `log.retention.check.interval.ms` (default `300000` ms = 5 minutes).

### 2. Log Compaction (`cleanup.policy=compact`)

For stateful workloads (user profiles, product catalog state, CDC mirrors, `__consumer_offsets`), deleting events after 7 days loses rarely updated records. **Log compaction** guarantees Kafka retains at least the **latest value for each distinct key** within a partition forever.

```text
Before Compaction (Closed Segments):
  Offset:  0       1       2       3       4       5
  Key:     K1      K2      K1      K3      K2      K1
  Value:   v1      v1      v2      v1     null     v3
                                          (tombstone)

After Compaction (Offsets preserved, superseded keys removed):
  Offset:  3       4       5
  Key:     K3      K2      K1
  Value:   v1     null     v3
                  (kept until delete.retention.ms expires)
```

Notice that compaction **never renumbers offsets**—offsets `0`, `1`, and `2` simply vanish, leaving gaps that consumers skip seamlessly.

#### Tombstone Records in Compacted Topics

If you want to permanently remove key `K2` from a compacted log, produce a record with `key = "K2"` and **`value = null`** (a **tombstone**).

1. During the first compaction pass, older records for `K2` are purged, while the tombstone (`K2: null`) is retained so any consumer tailing the topic observes the deletion and removes `K2` from its local database or cache.
2. After `log.cleaner.delete.retention.ms` (default: `86400000` ms = 24 hours) elapses since the tombstone's segment was compacted, subsequent cleaner passes purge the tombstone itself, reclaiming all space for `K2`.

### 3. Hybrid Policy (`cleanup.policy=compact,delete`)

Combines both behaviors: log cleaner deduplicates keys in closed segments, and any segment whose age or partition size exceeds retention limits is deleted outright. Ideal for changelog topics that still require bounded storage windows.

---

## 9. Zero-Copy I/O and OS Page Cache

Kafka routinely saturates `10 Gbps` or `25 Gbps` NICs using modest CPU resources. Two kernel-level design decisions explain why.

### 1. Relying on the OS Page Cache Instead of JVM Heap

Most data systems build custom in-process object caches inside JVM heap memory. In Kafka, doing so would be catastrophic:
- Deserialized Java objects consume 2x–4x the memory of raw serialized bytes.
- Caching 64 GB of buffers inside JVM heap triggers long Garbage Collection pauses that stall heartbeats and trigger false broker failures.
- The operating system already caches recently written and read disk blocks in free RAM (**OS Page Cache**).

When a Kafka broker writes a `RecordBatch`, it simply invokes a sequential `write()` into the OS page cache—it does **not** call `fsync()` on every write (durability is guaranteed by replicating across brokers in different failure domains, `acks=all`, rather than synchronous single-disk flushes). As a result, live consumers tailing the log read straight out of RAM in the OS page cache without touching physical platters or SSDs.

### 2. Zero-Copy Data Transfer via `sendfile()`

When serving historical or live data to a consumer, a naive network server reads bytes from disk into kernel space, copies them into a user-space application buffer, copies them back into a kernel socket buffer, and sends them to the network interface card (NIC):

```text
Traditional Read + Write Path (4 Context Switches, 4 Data Copies):
  [Disk] --DMA--> [Kernel Page Cache] --CPU--> [JVM User Buffer] --CPU--> [Kernel Socket Buffer] --DMA--> [NIC]

Kafka Zero-Copy Path via sendfile() / FileChannel.transferTo() (2 Context Switches, 0 CPU Copies):
  [Disk] --DMA--> [Kernel Page Cache] =================== SG-DMA ===================> [NIC]
                          (Socket buffer holds only descriptor/length metadata)
```

Using Java NIO's `FileChannel.transferTo()`, which invokes Linux `sendfile(2)`:
- Zero bytes enter the JVM user-space memory.
- CPU never copies payload bytes between buffers; the NIC reads directly from kernel page-cache pages via scatter-gather DMA.
- Broker heap sizes stay remarkably small (typically `6 GB`–`8 GB` JVM heap even on machines with `128 GB`–`256 GB` RAM, leaving the vast majority of system RAM to the OS page cache).

> **Note on TLS/SSL**: When TLS encryption is enabled on Kafka listeners, the broker must encrypt bytes in user space (unless kernel TLS offloading is active), bypassing `sendfile()` zero-copy. Even then, sequential page-cache reads keep throughput high, though CPU usage rises proportionally to throughput.

### 3. Why Sequential Disk I/O Beats Random Memory-Style Assumptions

Disk seek latency (moving read/write heads on HDDs, or managing non-contiguous erase/page mappings on SSDs) dominates random I/O. Because Kafka appends sequentially to the active segment and serves consumers via sequential reads with OS read-ahead prefetching, disk throughput operates near hardware bus limits—often outperforming naive random-access B-tree databases by an order of magnitude.

---

## 10. Local Development Environment and CLI Lab

The following `docker-compose.yml` spins up a single-node **KRaft** Kafka broker (combined `broker,controller` role, zero ZooKeeper), **Confluent Schema Registry**, and **AKHQ** (web UI on port `8080`).

Save this as `docker-compose.yml`:

```yaml
version: "3.8"
services:
  kafka:
    image: confluentinc/cp-kafka:7.6.0
    hostname: kafka
    container_name: kafka
    ports:
      - "9092:9092"
      - "9093:9093"
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_INTER_BROKER_LISTENER_NAME: PLAINTEXT
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
      CLUSTER_ID: "MkU3OEVBNTcwNTJENDM2Qk"
    volumes:
      - kafka-data:/var/lib/kafka/data

  schema-registry:
    image: confluentinc/cp-schema-registry:7.6.0
    hostname: schema-registry
    container_name: schema-registry
    depends_on:
      - kafka
    ports:
      - "8081:8081"
    environment:
      SCHEMA_REGISTRY_HOST_NAME: schema-registry
      SCHEMA_REGISTRY_KAFKASTORE_BOOTSTRAP_SERVERS: kafka:9092
      SCHEMA_REGISTRY_LISTENERS: http://0.0.0.0:8081

  akhq:
    image: tchiotludo/akhq:0.24.0
    container_name: akhq
    ports:
      - "8080:8080"
    environment:
      AKHQ_CONFIGURATION: |
        akhq:
          connections:
            local:
              properties:
                bootstrap.servers: kafka:9092
              schema-registry:
                url: http://schema-registry:8081
    depends_on:
      - kafka
      - schema-registry

volumes:
  kafka-data:
```

### Production Broker `server.properties` Reference (Isolated KRaft Broker)

While Docker uses `KAFKA_*` environment variables, bare-metal or VM deployments configure `config/kraft/broker.properties` directly:

```properties
# Role & identity
process.roles=broker
node.id=101
controller.quorum.voters=1@ctrl1:9093,2@ctrl2:9093,3@ctrl3:9093
controller.listener.names=CONTROLLER

# Network listeners
listeners=PLAINTEXT://0.0.0.0:9092
advertised.listeners=PLAINTEXT://broker-101.internal:9092
listener.security.protocol.map=CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
inter.broker.listener.name=PLAINTEXT

# Storage & retention
log.dirs=/var/lib/kafka/data
num.partitions=6
log.segment.bytes=1073741824
log.retention.hours=168
log.retention.check.interval.ms=300000

# Replication & durability defaults
default.replication.factor=3
min.insync.replicas=2
unclean.leader.election.enable=false
replica.lag.time.max.ms=30000
offsets.topic.replication.factor=3
transaction.state.log.replication.factor=3
transaction.state.log.min.isr=2
```

### Hands-On CLI Lab

Execute the following steps after saving `docker-compose.yml`. (Inside `confluentinc/cp-kafka`, CLI tools do not use `.sh` suffixes—use `kafka-topics`; in upstream Apache Kafka distributions, append `.sh`.)

#### Step 1: Start the Cluster and Verify KRaft Quorum

```bash
# Start Kafka, Schema Registry, and AKHQ in the background
docker compose up -d

# Wait until broker logs report startup complete, then inspect KRaft quorum
docker exec -it kafka kafka-metadata-quorum \
  --bootstrap-server localhost:9092 \
  describe --status
```

Open `http://localhost:8080` in your browser to view topics, consumer groups, and live messages in AKHQ.

#### Step 2: Create and Describe a Topic

```bash
# Create a topic with 3 partitions and custom retention/segment configs
docker exec -it kafka kafka-topics \
  --bootstrap-server localhost:9092 \
  --create \
  --topic orders.events \
  --partitions 3 \
  --replication-factor 1 \
  --config retention.ms=86400000 \
  --config segment.bytes=104857600

# Inspect partition leadership, replicas, ISR, and topic-level overrides
docker exec -it kafka kafka-topics \
  --bootstrap-server localhost:9092 \
  --describe \
  --topic orders.events
```

#### Step 3: Produce Keyed Records via Console Producer

```bash
# Launch interactive console producer parsing "key:value" per line
docker exec -it kafka kafka-console-producer \
  --bootstrap-server localhost:9092 \
  --topic orders.events \
  --property parse.key=true \
  --property key.separator=:
```

Paste these lines into the prompt, then press `Ctrl+D` (or `Ctrl+C`) to exit:

```text
cust-101:{"orderId":"ord-1","amount":49.90}
cust-202:{"orderId":"ord-2","amount":125.00}
cust-101:{"orderId":"ord-3","amount":19.50}
cust-303:{"orderId":"ord-4","amount":310.00}
cust-101:{"orderId":"ord-5","amount":88.00}
```

Notice later that every `cust-101` record always lands on the exact same partition because of deterministic `murmur2` key hashing.

#### Step 4: Consume Records with Partition, Offset, Key, and Timestamp

```bash
# Read from offset 0 across all partitions and print metadata fields
docker exec -it kafka kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic orders.events \
  --from-beginning \
  --property print.partition=true \
  --property print.offset=true \
  --property print.timestamp=true \
  --property print.key=true \
  --property key.separator=" => "
```

#### Step 5: Consumer Groups, Lag Inspection, and Offset Reset

```bash
# Consume as a named consumer group (press Ctrl+C after messages print)
docker exec -it kafka kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic orders.events \
  --group billing-service \
  --from-beginning

# List all consumer groups registered on the cluster
docker exec -it kafka kafka-consumer-groups \
  --bootstrap-server localhost:9092 \
  --list

# Inspect per-partition CURRENT-OFFSET, LOG-END-OFFSET, and LAG
docker exec -it kafka kafka-consumer-groups \
  --bootstrap-server localhost:9092 \
  --group billing-service \
  --describe

# Produce two more events without running the consumer, then re-run --describe to see LAG = 2
printf "cust-101:{\"orderId\":\"ord-6\",\"amount\":42.00}\ncust-202:{\"orderId\":\"ord-7\",\"amount\":99.00}\n" | \
docker exec -i kafka kafka-console-producer \
  --bootstrap-server localhost:9092 \
  --topic orders.events \
  --property parse.key=true \
  --property key.separator=:

docker exec -it kafka kafka-consumer-groups \
  --bootstrap-server localhost:9092 \
  --group billing-service \
  --describe

# Reset offsets back to earliest (dry-run first, then --execute; group must have 0 active consumers)
docker exec -it kafka kafka-consumer-groups \
  --bootstrap-server localhost:9092 \
  --group billing-service \
  --topic orders.events \
  --reset-offsets --to-earliest --execute
```

#### Step 6: Inspect On-Disk Segment Files and Dump Raw Log Records

```bash
# List physical segment, index, timeindex, and checkpoint files for Partition 0
docker exec -it kafka ls -lh /var/lib/kafka/data/orders.events-0/

# Inspect the contents, offsets, CRCs, keys, and values inside the .log segment
docker exec -it kafka kafka-dump-log \
  --files /var/lib/kafka/data/orders.events-0/00000000000000000000.log \
  --print-data-log \
  --deep-iteration

# Inspect the sparse offset index (.index)
docker exec -it kafka kafka-dump-log \
  --files /var/lib/kafka/data/orders.events-0/00000000000000000000.index
```

### Programmatic Cluster Inspection (Python & Java)

Beyond CLI utilities, production services inspect cluster topology and topic configurations programmatically via Kafka's **AdminClient**.

#### Python Admin Inspection (`confluent-kafka`)

Install dependency: `pip install confluent-kafka==2.6.0`

```python
from confluent_kafka.admin import AdminClient, NewTopic, ConfigResource, ResourceType


def inspect_cluster(bootstrap_servers: str = "localhost:9092") -> None:
    admin = AdminClient({"bootstrap.servers": bootstrap_servers})

    # 1. Fetch cluster metadata (brokers, topics, partitions, leaders, ISRs)
    metadata = admin.list_topics(timeout=10)
    print(f"Cluster ID: {metadata.cluster_id}")
    print(f"Controller Broker ID: {metadata.controller_id}")
    print("Brokers:")
    for broker_id, broker in metadata.brokers.items():
        print(f"  - Broker {broker_id}: {broker.host}:{broker.port}")

    # 2. Ensure a compacted topic exists programmatically
    topic_name = "customers.profiles.compacted"
    if topic_name not in metadata.topics:
        new_topic = NewTopic(
            topic=topic_name,
            num_partitions=3,
            replication_factor=1,
            config={
                "cleanup.policy": "compact",
                "min.cleanable.dirty.ratio": "0.1",
                "delete.retention.ms": "86400000",
                "segment.bytes": "67108864",
            },
        )
        futures = admin.create_topics([new_topic])
        for name, future in futures.items():
            future.result()  # Raises KafkaException on failure
            print(f"Created topic: {name}")

    # 3. Refresh metadata and print partition/ISR topology for orders.events
    metadata = admin.list_topics(topic="orders.events", timeout=10)
    if "orders.events" in metadata.topics:
        topic_meta = metadata.topics["orders.events"]
        print(f"\nTopic: {topic_meta.topic}")
        for pid, pmeta in sorted(topic_meta.partitions.items()):
            print(
                f"  Partition {pid}: leader={pmeta.leader}, "
                f"replicas={pmeta.replicas}, isrs={pmeta.isrs}"
            )

    # 4. Describe topic-level dynamic configuration overrides
    resource = ConfigResource(ResourceType.TOPIC, topic_name)
    config_futures = admin.describe_configs([resource])
    for res, fut in config_futures.items():
        configs = fut.result()
        print(f"\nNon-default configs for {res.name}:")
        for key, entry in configs.items():
            if not entry.is_default:
                print(f"  {key} = {entry.value} (source={entry.source})")


if __name__ == "__main__":
    inspect_cluster()
```

#### Java Admin Inspection (`org.apache.kafka:kafka-clients:3.7.0`)

```java
package com.example.kafka.foundations;

import org.apache.kafka.clients.admin.AdminClient;
import org.apache.kafka.clients.admin.AdminClientConfig;
import org.apache.kafka.clients.admin.DescribeClusterResult;
import org.apache.kafka.clients.admin.DescribeTopicsResult;
import org.apache.kafka.clients.admin.TopicDescription;
import org.apache.kafka.common.Node;
import org.apache.kafka.common.TopicPartitionInfo;

import java.util.Collections;
import java.util.Properties;
import java.util.concurrent.ExecutionException;

public class ClusterTopologyInspector {

    public static void main(String[] args) throws ExecutionException, InterruptedException {
        Properties props = new Properties();
        props.put(AdminClientConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(AdminClientConfig.REQUEST_TIMEOUT_MS_CONFIG, 5000);

        try (AdminClient admin = AdminClient.create(props)) {
            DescribeClusterResult cluster = admin.describeCluster();
            String clusterId = cluster.clusterId().get();
            Node controller = cluster.controller().get();

            System.out.printf("Cluster ID: %s%n", clusterId);
            System.out.printf("Active Controller: id=%d, host=%s:%d%n",
                    controller.id(), controller.host(), controller.port());

            for (Node broker : cluster.nodes().get()) {
                System.out.printf("Broker Node: id=%d, host=%s:%d, rack=%s%n",
                        broker.id(), broker.host(), broker.port(), broker.rack());
            }

            DescribeTopicsResult topicsResult = admin.describeTopics(
                    Collections.singletonList("orders.events"));
            TopicDescription description = topicsResult.topicNameValues().get("orders.events").get();

            System.out.printf("%nTopic: %s (topicId=%s, internal=%b)%n",
                    description.name(), description.topicId(), description.isInternal());

            for (TopicPartitionInfo partition : description.partitions()) {
                System.out.printf("  Partition %d -> Leader: %d, Replicas: %s, ISR: %s%n",
                        partition.partition(),
                        partition.leader() != null ? partition.leader().id() : -1,
                        partition.replicas(),
                        partition.isr());
            }
        }
    }
}
```

#### Cleanup

```bash
# Stop containers while preserving the kafka-data volume
docker compose down

# Stop containers AND wipe all Kafka log segments and volumes
docker compose down -v
```
