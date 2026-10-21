# Module 1: Kafka Foundations - Interview and Architecture Q&A

---

### Q1: What is the difference between a traditional message queue (RabbitMQ) and Kafka? When would you choose each?

Traditional message queues such as RabbitMQ and ActiveMQ implement the **smart broker, dumb consumer** model using transient queues where messages are deleted once acknowledged by a consumer. Because the broker tracks per-message delivery state, acknowledgements, redeliveries, and routing rules in memory, broker throughput degrades rapidly when deep backlogs accumulate. Furthermore, scaling competing workers on a single RabbitMQ queue breaks strict FIFO ordering because workers finish tasks at uneven speeds.

Apache Kafka models messaging as a **distributed, append-only commit log** (**dumb broker, smart consumer**). Producers append immutable `RecordBatch` frames sequentially to disk, and consumers track their own numeric cursor (`offset`) per partition. Reading a record never deletes it from the log. Multiple independent consumer groups can read the exact same stream concurrently at completely different speeds—real-time fraud scoring at the tail, batch warehouse ETL hours behind, and disaster-recovery replay from offset `0`.

Choose **RabbitMQ** for complex per-message routing (topic/header exchanges), dynamic per-message TTLs, priority queues, and short-lived background job queues where task distribution matters more than replayability. Choose **Kafka** for high-throughput event streaming, strict per-key ordering, event sourcing, Change Data Capture (CDC), audit logs, and decoupled microservices where replay and multi-subscriber fan-out are essential.

```bash
# In Kafka, a brand-new consumer group replays historical events without affecting existing consumers:
docker exec -it kafka kafka-console-consumer \
  --bootstrap-server localhost:9092 \
  --topic orders.events \
  --group audit-replay-job \
  --from-beginning \
  --property print.partition=true \
  --property print.offset=true
```

---

### Q2: What is a Kafka partition and why does partition count matter for throughput and parallelism?

A partition is the physical storage, ordering, and replication unit of a Kafka topic: an immutable, append-only sequence of records hosted by one leader broker and replicated to follower brokers. While a topic is a logical namespace, splitting it into partitions distributes storage, CPU, disk I/O, and network traffic horizontally across multiple brokers in the cluster.

Partition count directly bounds **consumer group parallelism**. Within a single consumer group, Kafka enforces exclusive partition ownership: each partition can be assigned to at most one consumer instance at any point in time. A topic with `6` partitions can keep at most `6` active consumers busy in one group; adding a `7th` consumer leaves it idle. On the producer side, writing across more partitions spreads leader append pressure across all brokers rather than saturating one machine.

However, choosing an excessively high partition count introduces real operational costs:
1. Each partition creates separate `.log`, `.index`, `.timeindex`, and `.snapshot` file descriptors on broker disks, risking OS `ulimit -n` exhaustion.
2. Producers buffer batches per target partition in `RecordAccumulator`, diluting batch sizes and increasing heap/buffer fragmentation.
3. Broker crashes force the controller to run leader elections for every hosted partition, increasing recovery time and metadata traffic.

```bash
# Size partitions using max(target_throughput / producer_tp, target_throughput / consumer_tp)
kafka-topics --bootstrap-server localhost:9092 \
  --create --topic payments.settled \
  --partitions 12 \
  --replication-factor 3 \
  --config min.insync.replicas=2
```

---

### Q3: What are In-Sync Replicas (ISR) and what happens when a follower falls out of sync?

For a replicated partition, the **In-Sync Replicas (ISR)** set consists of the partition leader plus every follower replica that is actively keeping up with the leader's Log End Offset (LEO). Followers act like internal consumers, issuing continuous `Fetch` requests to pull new record batches from the leader. A follower remains inside the ISR as long as it catches up to the leader's LEO at least once within `replica.lag.time.max.ms` (default `30000` ms).

If a follower stalls due to a long JVM garbage collection pause, saturated NVMe/HDD disk, or network partition and fails to catch up within `replica.lag.time.max.ms`, the leader invokes `AlterPartition` against the KRaft controller to shrink the ISR by removing that lagging follower.

Shrinking the ISR triggers two immediate protective effects:
1. The lagging follower is disqualified from leader election so stale logs cannot silently overwrite committed data.
2. The High Watermark (HW) stops waiting for the stalled replica and advances based solely on healthy ISRs, preventing one slow broker from stalling all consumers or `acks=all` producers (as long as remaining ISR count stays `>= min.insync.replicas`). Once the follower recovers and catches back up to the leader's LEO, it is automatically re-added to the ISR.

```properties
# Broker-level replication lag and fetcher configuration
replica.lag.time.max.ms=30000
replica.fetch.max.bytes=1048576
replica.fetch.wait.max.ms=500
num.replica.fetchers=2
```

---

### Q4: What is `min.insync.replicas` and how does it interact with `acks=all`?

`acks=all` (`-1`) instructs the partition leader to wait until **every replica currently in the ISR** confirms it has written the `RecordBatch` to its local log before returning success to the producer. A critical subtlety is that `acks=all` inspects only the *current* ISR list, not the topic's configured `replication.factor`.

If `replication.factor=3` and two followers go offline, the ISR shrinks to `[Leader]` (size `1`). With the default `min.insync.replicas=1`, the leader satisfies `acks=all` all by itself—meaning a subsequent single-broker disk failure permanently destroys acknowledged data. Setting `min.insync.replicas=2` closes this durability gap by enforcing a minimum quorum floor: whenever alive ISR size drops below `2`, the leader rejects `acks=all` produce requests with `NotEnoughReplicasException` or `NotEnoughReplicasAfterAppendException`.

This gives production clusters a clean trade-off with `RF=3, min.insync.replicas=2, acks=all`: the partition tolerates any `1` broker failure with zero data loss and full write availability, and sacrifices write availability if `2` brokers fail simultaneously rather than risking un-replicated writes.

```properties
# Topic / Broker durability defaults
default.replication.factor=3
min.insync.replicas=2
unclean.leader.election.enable=false
```

```java
Properties props = new Properties();
props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "broker1:9092,broker2:9092,broker3:9092");
props.put(ProducerConfig.ACKS_CONFIG, "all");
props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
```

---

### Q5: What is KRaft mode and why was ZooKeeper removed from Kafka?

KRaft (**Kafka Raft metadata mode**, introduced in KIP-500 and mandatory in Kafka 4.0) replaces Apache ZooKeeper with an embedded Raft consensus quorum directly inside Kafka. Rather than delegating metadata to an external coordination service, KRaft stores every cluster metadata mutation—topic creation, partition layouts, ISR alterations, configuration overrides, and ACLs—as an event-sourced log inside a single-partition internal topic named `__cluster_metadata`.

ZooKeeper was deprecated and removed for three architectural reasons:
1. **Operational dual-system complexity**: Operators had to manage, upgrade, monitor, and secure (TLS/SASL) two separate distributed systems with distinct JVM and storage tuning profiles.
2. **Metadata scalability ceiling**: During controller failover in ZooKeeper mode, the newly elected active controller had to read every topic, partition, and config znode across the network and rebuild its cache before resuming operations—creating multi-minute metadata outages beyond ~200,000 partitions.
3. **Metadata split-brain risk**: ZooKeeper persisted state while the Kafka controller maintained a separate in-memory view pushed via RPCs (`LeaderAndIsr`, `UpdateMetadata`), leading to divergence bugs under network partitions.

In KRaft, standby controller nodes already replicate `__cluster_metadata` continuously in memory via Raft, allowing sub-second controller failover and scaling clusters cleanly to millions of partitions without any external dependency.

```bash
# Verify KRaft quorum leader, voters, observers, and metadata replication lag
kafka-metadata-quorum --bootstrap-server localhost:9092 describe --status
kafka-metadata-quorum --bootstrap-server localhost:9092 describe --replication

# Inspect cluster metadata log records directly from disk
kafka-dump-log --cluster-metadata-decoder \
  --files /var/lib/kafka/data/__cluster_metadata-0/00000000000000000000.log
```

---

### Q6: How does Kafka achieve high throughput using OS page cache and zero-copy I/O?

Kafka deliberately configures modest JVM heaps (`6–8 GB`) even on brokers with `128–256 GB` of RAM, delegating caching entirely to the operating system's **OS page cache**. Caching raw serialized bytes inside the OS kernel avoids Java object memory overhead (often 2x–4x larger than raw bytes), eliminates Stop-the-World Garbage Collection pauses, and prevents double-buffering the same blocks in both JVM heap and kernel memory.

When a producer writes a `RecordBatch`, the broker performs a sequential `write()` into the OS page cache without calling `fsync()` per record (multi-broker replication guarantees durability across nodes rather than synchronous single-disk flushes). Live consumers tailing the log therefore read bytes directly out of RAM in the page cache with zero disk seeks.

For older data or follower replication, Kafka uses Java NIO `FileChannel.transferTo()`, invoking the Linux `sendfile(2)` syscall (**zero-copy I/O**):

```text
Standard I/O:  Disk -> Kernel Page Cache -> JVM User Buffer -> Kernel Socket Buffer -> NIC (4 copies, 4 context switches)
Zero-Copy I/O: Disk -> Kernel Page Cache ==================(SG-DMA)=================> NIC (0 CPU copies, 2 context switches)
```

Because payload bytes never enter JVM user space and are streamed sequentially via scatter-gather DMA directly to the NIC, a single broker saturates multi-gigabit network links with minimal CPU consumption.

```properties
# Keep JVM heap lean so remaining RAM backs sequential page-cache reads and writes
KAFKA_HEAP_OPTS="-Xms6g -Xmx6g"
log.flush.interval.messages=9223372036854775807
```

---

### Q7: How does consumer group partition assignment work and what happens during a rebalance?

Consumers sharing a `group.id` collaborate through a broker designated as their **Group Coordinator** so each partition of subscribed topics is owned by strictly one consumer instance in the group. Whenever a consumer joins, shuts down cleanly, times out (`session.timeout.ms` or `max.poll.interval.ms`), or subscribed topics add partitions, Kafka runs a **rebalance** to compute and distribute a new ownership map.

In the classic client-driven protocol:
1. Every group member sends a `JoinGroup` request containing its topic subscriptions and supported assignors to the Group Coordinator.
2. The coordinator picks one member as the **Group Leader** and returns the full list of members and subscriptions to that leader.
3. The Group Leader executes the configured `partition.assignment.strategy` (`RangeAssignor`, `RoundRobinAssignor`, `StickyAssignor`, or `CooperativeStickyAssignor`) locally and submits the assignments back to the coordinator via `SyncGroup`.
4. The coordinator sends each consumer its assigned `TopicPartition` list in the `SyncGroup` response, and consumers fetch their last committed offsets from `__consumer_offsets` before resuming `poll()`.

```java
Properties props = new Properties();
props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
props.put(ConsumerConfig.GROUP_ID_CONFIG, "inventory-processors");
props.put(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG,
        CooperativeStickyAssignor.class.getName());
props.put(ConsumerConfig.SESSION_TIMEOUT_MS_CONFIG, 45000);
props.put(ConsumerConfig.MAX_POLL_INTERVAL_MS_CONFIG, 300000);
```

---

### Q8: What is the difference between log deletion and log compaction? When do you use each?

Kafka offers two distinct segment cleanup strategies governed by `cleanup.policy` (applied only to closed segments, never the active segment):

- **Log Deletion (`cleanup.policy=delete`)**: Purges entire closed segments once their **maximum record timestamp** exceeds `retention.ms` (default 7 days) or once total partition bytes exceed `retention.bytes`. Choose deletion for immutable event logs, clickstreams, observability telemetry, and time-windowed audit trails where records expire chronologically after a retention window.
- **Log Compaction (`cleanup.policy=compact`)**: Runs background Log Cleaner threads over closed segments to retain at least the **latest record for every distinct key** indefinitely, discarding older superseded values for the same key. Remaining offsets stay unchanged (creating non-contiguous offset sequences). Choose compaction for latest-state snapshots, CDC table mirrors, user profiles, configuration stores, and Kafka Streams changelog topics (such as `__consumer_offsets`).

You can also configure `cleanup.policy=compact,delete` to deduplicate by key while guaranteeing storage bounds via time/size expiration.

```bash
# Create a compacted topic tuned for fast background cleaning of customer snapshots
kafka-topics --bootstrap-server localhost:9092 \
  --create --topic customers.state \
  --partitions 6 --replication-factor 3 \
  --config cleanup.policy=compact \
  --config min.cleanable.dirty.ratio=0.25 \
  --config segment.bytes=67108864
```

---

### Q9: What is `unclean.leader.election.enable` and what are the trade-offs of enabling it?

`unclean.leader.election.enable` dictates what the KRaft controller does if a partition leader dies and **zero alive replicas remain in the ISR** (for example, both followers fell out of ISR due to network lag before the leader crashed).

- **`unclean.leader.election.enable=false` (Default / Consistency First)**: Kafka refuses to promote an out-of-sync replica. The partition stays offline (producing `LeaderNotAvailableException` / timeouts) until one of the previous ISR brokers restarts with its intact log. This strictly guarantees **zero loss of acknowledged records** (CP choice under CAP theorem).
- **`unclean.leader.election.enable=true` (Availability First / Data Loss Risk)**: An out-of-sync follower outside the ISR is immediately promoted to leader. Producers and consumers resume traffic right away, **but** any committed records present only on the crashed leader are permanently lost. Worse, consumers whose committed offsets exceed the new leader's Log End Offset may experience silent truncation or diverge from downstream replicas.

Only enable `true` for disposable high-volume metrics or ephemeral logs where uptime outweighs losing recent records; keep `false` for financial ledgers, orders, CDC, and transactional systems.

```bash
# Enforce clean leader election on a critical topic
kafka-configs --bootstrap-server localhost:9092 \
  --alter --entity-type topics --entity-name payments.ledger \
  --add-config unclean.leader.election.enable=false

# Verify the topic-level override took effect
kafka-configs --bootstrap-server localhost:9092 \
  --describe --entity-type topics --entity-name payments.ledger
```

---

### Q10: How does the Kafka storage format work — what are `.log`, `.index`, and `.timeindex` files?

Every topic-partition maps to a physical directory `<log.dirs>/<topic>-<partition>/` split into rolling segments named by a 20-digit zero-padded base offset (e.g., `00000000000001421000.*`). Only the newest segment is active (writable); older segments are closed and immutable.

Each segment consists of three primary files (plus `.snapshot` for producer PID/sequence recovery):
1. **`.log` file**: Holds the raw `RecordBatch` frames sequentially. Appends are strictly `O(1)` sequential writes.
2. **`.index` file**: A sparse offset-to-position index (8 bytes per entry: 4-byte `relativeOffset` + 4-byte physical byte `position`). An entry is written roughly every `log.index.interval.bytes` (default `4096` bytes). To seek to offset `X`, Kafka binary-searches the memory-mapped `.index` file to find the nearest offset `<= X`, then sequentially scans at most ~4 KB in `.log`.
3. **`.timeindex` file**: A sparse timestamp-to-offset index (12 bytes per entry: 8-byte `timestamp` + 4-byte `relativeOffset`), enabling `offsetsForTimes()` timestamp seeks and time-based retention checks.

```bash
# List physical segment files for partition 0 and inspect raw batches + sparse index entries
docker exec -it kafka ls -lh /var/lib/kafka/data/orders.events-0/
docker exec -it kafka kafka-dump-log \
  --files /var/lib/kafka/data/orders.events-0/00000000000000000000.log \
  --print-data-log --deep-iteration
docker exec -it kafka kafka-dump-log \
  --files /var/lib/kafka/data/orders.events-0/00000000000000000000.index
```

---

### Q11: What is a tombstone record in log compaction?

In a compacted topic (`cleanup.policy=compact`), publishing a newer non-null value for a key updates its retained state, which normally keeps that key alive in the log indefinitely. A **tombstone record** is a message with a non-null `key` and a **`null` value** (`value = null`) indicating that the entity identified by `key` has been deleted.

During log compaction, the Log Cleaner handles tombstones in two phases:
1. **Initial retention window**: The cleaner removes all older values for that key while **preserving the tombstone record** itself for `delete.retention.ms` (default `86400000` ms = 24 hours, measured from when the segment containing the tombstone is first compacted). Keeping the tombstone gives active consumers, Kafka Streams state stores, and downstream caches time to read the `null` payload and delete the key from their local state.
2. **Final purge**: Once `delete.retention.ms` expires, the next compaction cycle deletes the tombstone itself, reclaiming disk space permanently.

Note that tombstones without a `key` cannot be compacted meaningfully and should never be sent to compacted topics.

```java
// Produce a tombstone record to logically delete customer "cust-42" from a compacted state topic
ProducerRecord<String, String> tombstone =
        new ProducerRecord<>("customers.state", "cust-42", null);
RecordMetadata meta = producer.send(tombstone).get();
System.out.printf("Tombstone written at partition=%d offset=%d%n",
        meta.partition(), meta.offset());
```

```bash
# Configure a shorter tombstone retention grace period (1 hour) on a compacted topic
kafka-configs --bootstrap-server localhost:9092 \
  --alter --entity-type topics --entity-name customers.state \
  --add-config delete.retention.ms=3600000
```

---

### Q12: How does the `CooperativeStickyAssignor` differ from eager assignors?

Classic assignors (`RangeAssignor`, `RoundRobinAssignor`, `StickyAssignor`) rely on Kafka's **Eager Rebalance Protocol**. When any consumer joins or leaves a group, **every** consumer in the group immediately revokes **all** of its owned partitions before sending `JoinGroup`, stops fetching, waits for `SyncGroup`, and re-acquires partitions—even partitions that end up reassigned back to the exact same consumer. This creates a cluster-wide stop-the-world pause and unnecessary state-store reloads on every rolling deployment.

`CooperativeStickyAssignor` implements the **Incremental Cooperative Rebalance Protocol (KIP-429)**:
- In rebalance phase 1, consumers retain their existing partitions and keep polling while declaring current ownership in `JoinGroup`.
- Once the Group Leader computes the new balanced sticky assignment, only consumers losing specific partitions revoke *those moved partitions* (leaving all other partitions completely uninterrupted).
- A quick second rebalance phase assigns the newly revoked partitions to their target consumers.

This eliminates processing blackouts across unaffected partitions during auto-scaling and Kubernetes rolling restarts.

```python
# Enable CooperativeStickyAssignor in confluent-kafka-python (librdkafka)
consumer_conf = {
    "bootstrap.servers": "localhost:9092",
    "group.id": "checkout-workers",
    "partition.assignment.strategy": "cooperative-sticky",
    "session.timeout.ms": 45000,
}
```

---

### Q13: What is the Group Coordinator and what role does it play?

The **Group Coordinator** is the specific Kafka broker responsible for orchestrating group membership, rebalance synchronization, liveness detection, and offset persistence for a given `group.id`. Rather than overloading the single active KRaft controller with thousands of consumer heartbeats, Kafka distributes Group Coordinators across all brokers by hashing `group.id` onto the internal `__consumer_offsets` topic:

```text
coordinatorPartition = Math.abs(groupId.hashCode()) % offsets.topic.num.partitions  (default 50)
```

Whichever broker leads that `__consumer_offsets` partition acts as Group Coordinator for that group and performs four critical duties:
1. **Discovery**: Answers `FindCoordinator` RPCs so starting consumers know which broker to contact.
2. **Rebalance Synchronization**: Drives `JoinGroup`/`SyncGroup` state transitions, elects a Group Leader client, and increments `generation.id` to fence zombie consumers from committing stale offsets.
3. **Health Monitoring**: Tracks background heartbeats (`heartbeat.interval.ms` vs `session.timeout.ms`) and enforces `max.poll.interval.ms` so stuck consumer threads are evicted and their partitions reassigned.
4. **Offset Persistence**: Appends committed offsets into the compacted `__consumer_offsets` partition and serves `OffsetFetch` lookups on restart.

```bash
# Inspect coordinator broker ID, assignment strategy, and active consumer members
kafka-consumer-groups --bootstrap-server localhost:9092 \
  --describe --group billing-service --state
kafka-consumer-groups --bootstrap-server localhost:9092 \
  --describe --group billing-service --members --verbose
```

---

### Q14: How does Kafka's offset compare to a message queue's message ID?

In traditional message queues (RabbitMQ delivery tags, SQS receipt handles, JMS `JMSMessageID`), an identifier is either a transient channel-scoped acknowledgement token or a random UUID tied to a single message lifecycle. Once the consumer acknowledges the message, the broker deletes it and the ID ceases to carry positional meaning; other applications cannot ask the broker to "replay everything after ID X."

In Kafka, an **offset** is a permanent, monotonically increasing 64-bit integer (`0, 1, 2, ...`) assigned sequentially by the partition leader upon append. It serves three simultaneous roles:
1. **Exact physical coordinate**: Uniquely identifies a record within `(topic, partition)` and maps directly to byte positions via `.index`.
2. **Causal ordering guarantee**: Within a partition, if `offset(A) < offset(B)`, record `A` strictly precedes record `B`.
3. **Stateless consumer bookmark**: Multiple consumer groups independently store and manipulate their own offsets in `__consumer_offsets` (or external databases for exact-once sink writes), allowing deterministic rewind (`seek`), fast-forward, or timestamp-based seeks (`offsetsForTimes`) without mutating broker logs.

```java
// Seek partition 0 back to a specific offset or timestamp for deterministic replay
TopicPartition tp = new TopicPartition("orders.events", 0);
consumer.assign(Collections.singletonList(tp));
consumer.seek(tp, 1024L);

// Or look up the first offset written at/after a specific instant in time
Map<TopicPartition, Long> timestampsToSearch = Map.of(tp, Instant.now().minusHours(1).toEpochMilli());
Map<TopicPartition, OffsetAndTimestamp> found = consumer.offsetsForTimes(timestampsToSearch);
if (found.get(tp) != null) {
    consumer.seek(tp, found.get(tp).offset());
}
```

---

### Q15: What is the difference between `log.retention.hours` and `log.retention.bytes`?

Both settings control when closed log segments are purged under `cleanup.policy=delete` (the active writable segment is never deleted by retention):

- **`log.retention.hours`** (or `log.retention.minutes` / `log.retention.ms`, default `168` hours = 7 days): Governs **time-based expiration**. Kafka inspects the **largest record timestamp** (`maxTimestamp`) stored inside each closed segment—not the OS file creation or modification time. Once `now - segment.maxTimestamp > retention.ms`, that segment is flagged for asynchronous deletion. Topic-level `retention.ms` always takes precedence over broker-level `log.retention.hours`.
- **`log.retention.bytes`** (default `-1`, unlimited): Governs **size-based expiration per partition**—not across the entire topic or broker disk! If a topic has `12` partitions and `retention.bytes=10737418240` (`10 GB`), total topic retention can grow up to `120 GB` (`12 x 10 GB`). When a partition's total closed segment bytes exceed `retention.bytes`, the oldest closed segments are deleted until size fits under the cap.

When both time and size limits are enabled, **whichever limit a segment violates first** triggers deletion during the `log.retention.check.interval.ms` sweep (default 5 minutes). Setting either parameter to `-1` disables that specific retention dimension.

```bash
# Enforce a 72-hour maximum age AND a 5 GB per-partition storage ceiling on telemetry.metrics
kafka-configs --bootstrap-server localhost:9092 \
  --alter --entity-type topics --entity-name telemetry.metrics \
  --add-config retention.ms=259200000,retention.bytes=5368709120

# Verify the configured topic retention overrides
kafka-configs --bootstrap-server localhost:9092 \
  --describe --entity-type topics --entity-name telemetry.metrics
```
