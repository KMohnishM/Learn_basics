# Kafka Operations Q&A

**Q1: What is Schema Registry and what is the difference between BACKWARD and FORWARD compatibility?**

Schema Registry is a centralized contract service that stores versioned Avro, Protobuf, and JSON Schemas in an internal compacted Kafka topic (`_schemas`), assigns each schema version a unique 32-bit integer ID, and enforces evolution rules before incompatible schemas enter production.
Producers embed only a compact 5-byte header (`0x00` magic byte + 4-byte Schema ID) before the serialized payload, while consumers look up and cache writer schemas via `GET /schemas/ids/{id}`.
Compatibility modes determine safe evolution and deployment order:
- **`BACKWARD` (default)**: Consumers on the **new** schema (`N`) can read data produced with the **old** schema (`N-1`). Permits adding optional fields with a `"default"` and deleting any field. Upgrade **consumers first**, then producers.
- **`FORWARD`**: Consumers on the **old** schema (`N-1`) can read data produced with the **new** schema (`N`). Permits adding any field and deleting optional fields that declared a `"default"`. Upgrade **producers first**, then consumers.
- **`FULL`**: Enforces both directions simultaneously (add/delete only fields with `"default"`), allowing upgrades in any order.

```bash
# Validate compatibility of order-v2.avsc before registering it under orders-value
curl -s -X POST http://localhost:8081/compatibility/subjects/orders-value/versions/latest \
  -H "Content-Type: application/vnd.schemaregistry.v1+json" \
  -d "$(jq -Rs '{schema: .}' order-v2.avsc)" | jq
# Switch subject compatibility to FULL
curl -s -X PUT http://localhost:8081/config/orders-value \
  -H "Content-Type: application/vnd.schemaregistry.v1+json" \
  -d '{"compatibility": "FULL"}' | jq
```

**Q2: How do you reset a consumer group's offsets to a specific timestamp using the CLI?**

Use `kafka-consumer-groups.sh --reset-offsets --to-datetime <ISO-8601-timestamp>`.
First, ensure **all active consumer instances in that group are stopped** so the group is in the `Empty` state; Kafka refuses offset resets for active groups to prevent coordinator race conditions.
Format the timestamp in ISO-8601 (`YYYY-MM-DDTHH:mm:ss.sss`, optionally with timezone offset like `Z` or `+00:00`).
Under the hood, the CLI sends a `ListOffsets` request with that epoch millisecond timestamp to each partition leader, resolves the first offset whose record timestamp is `>=` the target time, and commits the updated offsets to `__consumer_offsets`.
Always run `--dry-run` first to inspect the calculated target offsets per partition before passing `--execute`.

```bash
# 1. Confirm consumer group is Empty (no active members)
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group my-group --state
# 2. Preview new offsets for 2024-01-15T10:00:00.000 UTC
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group my-group --reset-offsets --to-datetime 2024-01-15T10:00:00.000 --topic orders --dry-run
# 3. Execute the offset reset
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group my-group --reset-offsets --to-datetime 2024-01-15T10:00:00.000 --topic orders --execute
```

**Q3: What is partition reassignment and how do you throttle it to avoid impacting production?**

Partition reassignment relocates partition replicas across brokers online using `kafka-reassign-partitions.sh`, commonly after scaling out with new brokers or before decommissioning old nodes.
Kafka does not automatically migrate existing partitions when new brokers join a cluster.
Because copying gigabytes or terabytes of log segments triggers heavy sequential disk reads on source leaders and disk writes on new followers, unthrottled reassignments can saturate NICs and disk queues—causing `acks=all` produce latency spikes and ISR shrinkages.
To protect production traffic, pass `--throttle <bytes_per_sec>` (e.g., `50000000` for 50 MB/s) during `--execute`, which applies `leader.replication.throttled.rate` and `follower.replication.throttled.rate` only to the replicas being moved.
Keep polling `--verify` until all partitions report completion, because `--verify` automatically clears the temporary replication throttles once finished.

```bash
kafka-reassign-partitions.sh --bootstrap-server localhost:9092 \
  --topics-to-move-json-file topics.json --broker-list "1,2,3,4" --generate
kafka-reassign-partitions.sh --bootstrap-server localhost:9092 \
  --reassignment-json-file plan.json --throttle 50000000 --execute
kafka-reassign-partitions.sh --bootstrap-server localhost:9092 \
  --reassignment-json-file plan.json --verify
```

**Q4: What JMX metrics should you alert on for a Kafka broker and why?**

Production Kafka alerting prioritizes availability, replication durability, and thread/network saturation:
- **`OfflinePartitionsCount > 0`** (P1 immediate page): One or more partitions lack an active leader, halting reads and writes.
- **`ActiveControllerCount != 1`** cluster-wide (P1 immediate page): `0` means no controller exists; `> 1` indicates a split-brain controller state.
- **`UnderReplicatedPartitions > 0`** sustained over 1-2 minutes (Critical): Followers are offline or falling behind, reducing fault tolerance.
- **`IsrShrinksPerSec > 0`** repeatedly (Warning): Signals intermittent GC pauses, slow disks, or network congestion knocking followers out of ISR.
- **`NetworkProcessorAvgIdlePercent < 0.30`** or **`RequestHandlerAvgIdlePercent < 0.30`** (Warning): Network or disk I/O thread pools are saturated.
- **`BytesInPerSec` / `BytesOutPerSec > 75%` NIC capacity** (Warning): Approaching network saturation.

```properties
# Core JMX MBeans exported via Prometheus JMX Exporter
kafka.controller:type=KafkaController,name=OfflinePartitionsCount
kafka.controller:type=KafkaController,name=ActiveControllerCount
kafka.server:type=ReplicaManager,name=UnderReplicatedPartitions
kafka.network:type=SocketServer,name=NetworkProcessorAvgIdlePercent
kafka.server:type=KafkaRequestHandlerPool,name=RequestHandlerAvgIdlePercent
```

**Q5: What is UnderReplicatedPartitions and what does it indicate?**

`UnderReplicatedPartitions` (`kafka.server:type=ReplicaManager,name=UnderReplicatedPartitions`) measures how many partition leaders on a broker currently have fewer In-Sync Replicas (ISRs) than the topic's configured `replication.factor`.
In a healthy cluster, this metric must remain `0` continuously.
A value greater than `0` means one or more follower replicas are either offline or lagging behind the leader beyond `replica.lag.time.max.ms` (default 30 seconds).
Typical root causes include:
- A crashed, restarting, or rolling-upgraded follower broker.
- Saturated cross-AZ network bandwidth or noisy-neighbor disk I/O stalls on a follower.
- Long JVM Stop-The-World GC pauses freezing replica fetcher threads.
- Unbalanced partition leadership overloading one hot broker.
If `min.insync.replicas=2` and `RF=3`, an additional broker failure turns under-replicated partitions into `NotEnoughReplicasException` write failures or offline partitions.

```bash
# Inspect all under-replicated partitions and compare Replicas vs Isr columns
kafka-topics.sh --bootstrap-server localhost:9092 \
  --describe --under-replicated-partitions
```

**Q6: How do you calculate disk space requirements for a Kafka cluster?**

Capacity planning derives required storage from sustained compressed ingress rate, retention period, replication factor, segment index overhead, and safe maximum disk utilization:
1. **Ingress rate**: `Ingress_Bps = Messages_Per_Sec * Avg_Message_Bytes` (multiplied by `(1 - Compression_Savings)`).
2. **Raw replicated retention bytes**: `Raw_Bytes = Ingress_Bps * Retention_Seconds * Replication_Factor`.
3. **Index and compaction overhead**: Multiply by `1.10` to cover `.index`, `.timeindex`, `.snapshot`, and uncompacted segment tail space.
4. **Utilization headroom**: Divide by `0.70` (70% max target disk fill) so traffic bursts, delayed log deletion, or partition reassignments never fill a volume to 100% and crash the broker.
Always pair disk capacity math with write throughput (`Ingress_Bps * Replication_Factor`) and consumer egress bandwidth (`Ingress_Bps * Consumer_Groups`) so neither NVMe IOPS nor NIC links become the bottleneck before disks fill.

```text
Worked Example: 50,000 msgs/sec, 1 KB compressed payload, RF = 3, 7-day retention (604,800 s)
Ingress_Bps      = 50,000 * 1,024 B = 51.2 MB/s
Disk_Write_Bps   = 51.2 MB/s * 3    = 153.6 MB/s cluster-wide
Raw_Bytes        = 51.2 MB/s * 604,800 s * 3 = 92.9 TB
Provisioned_Disk = (92.9 TB * 1.10 overhead) / 0.70 max_fill = ~146 TB total cluster storage
```

**Q7: What is Kafka Connect and when would you use it over a custom producer/consumer?**

Kafka Connect is Kafka's distributed, fault-tolerant runtime framework for streaming data between Kafka topics and external systems (relational databases, S3/GCS, Snowflake, Elasticsearch, JMS) using declarative configuration rather than custom application code.
It abstracts parallel execution (`tasks.max`), schema serialization converters (Avro/Protobuf/JSON), inline Single Message Transforms (SMTs), dead-letter queues, and durable checkpointing via internal Kafka topics (`config.storage.topic`, `offset.storage.topic`, `status.storage.topic`).
Use Kafka Connect instead of writing custom producer/consumer services whenever your requirement is **reliable data movement or format conversion without complex stateful business logic**.
Connect eliminates custom offset-management bugs, provides built-in worker rebalancing, and exposes a standard HTTP REST API (`:8083`) for operational management.
Reserve custom Kafka consumers/producers or Kafka Streams for domain business workflows, multi-topic joins, and microservice choreography.

```bash
# Deploy or update an S3 Sink Connector idempotently via Kafka Connect REST API
curl -s -X PUT http://localhost:8083/connectors/s3-orders-sink/config \
  -H "Content-Type: application/json" \
  -d '{
    "connector.class": "io.confluent.connect.s3.S3SinkConnector",
    "tasks.max": "3",
    "topics": "orders",
    "s3.bucket.name": "prod-lake",
    "flush.size": "10000"
  }' | jq
```

**Q8: What is Debezium and how does it implement Change Data Capture?**

Debezium is a distributed platform built on Kafka Connect Source Connectors that captures every committed row-level `INSERT`, `UPDATE`, and `DELETE` from databases in real time using **log-based Change Data Capture (CDC)**.
Unlike JDBC polling (which skips hard deletes, hits OLTP tables with expensive `SELECT` queries, and misses intermediate state changes between polls), Debezium reads the database's internal transaction log directly:
- **MySQL**: Reads the row-based **binlog** (`binlog_format=ROW`, `binlog_row_image=FULL`).
- **PostgreSQL**: Consumes the **Write-Ahead Log (WAL)** via logical replication (`pgoutput`).
- **MongoDB**: Tails the **oplog** / change streams.
After a consistent initial snapshot (`op: "r"`), Debezium emits immutable change events (`op: "c"`, `"u"`, `"d"`) containing both `before` and `after` column snapshots and exact log coordinates, powering the Transactional Outbox pattern, cache invalidation, and zero-lag ETL.

```json
{
  "name": "inventory-mysql-cdc",
  "config": {
    "connector.class": "io.debezium.connector.mysql.MySqlConnector",
    "database.hostname": "mysql",
    "database.server.id": "184054",
    "topic.prefix": "dbserver1",
    "table.include.list": "inventory.orders",
    "schema.history.internal.kafka.bootstrap.servers": "kafka:9092",
    "schema.history.internal.kafka.topic": "schema-changes.inventory"
  }
}
```

**Q9: How does MirrorMaker 2 work for multi-datacenter Kafka replication?**

MirrorMaker 2 (MM2) is Kafka's multi-datacenter replication tool built atop the Kafka Connect framework (`connect-mirror-maker.sh`), replacing legacy MirrorMaker 1.
MM2 coordinates three internal connectors per directional flow:
- **`MirrorSourceConnector`**: Mirrors topic messages, partition counts, and topic configurations (`retention.ms`, `cleanup.policy`) from source to target cluster.
- **`MirrorCheckpointConnector`**: Translates source consumer group offsets into corresponding target cluster offsets (essential because absolute partition offsets differ across independent clusters) and optionally syncs `__consumer_offsets`.
- **`MirrorHeartbeatConnector`**: Emits periodic heartbeat records to verify connectivity and track cross-region replication lag.
To prevent infinite replication loops in active-active deployments, MM2's `DefaultReplicationPolicy` prefixes replicated topic names with the source cluster alias (e.g., `us-east.orders`).

```properties
clusters = us-east, us-west
us-east.bootstrap.servers = east-1:9092,east-2:9092
us-west.bootstrap.servers = west-1:9092,west-2:9092
us-east->us-west.enabled = true
topics = orders.*, payments.*
sync.group.offsets.enabled = true
replication.policy.class = org.apache.kafka.connect.mirror.DefaultReplicationPolicy
```

**Q10: What is the kafka-dump-log.sh tool used for?**

`kafka-dump-log.sh` is an offline broker-filesystem inspection utility that reads and decodes raw binary `.log`, `.index`, and `.timeindex` segment files inside `log.dirs`.
Operators run it during low-level incident triage when clients report unexpected deserialization errors, CRC checksum failures, or suspected data corruption, or when auditing internal topics like `__consumer_offsets` and `__transaction_state`.
Passing `--verify-index-only` quickly checks that `.index` and `.timeindex` entries align cleanly with `.log` offsets without printing payloads.
Passing `--print-data-log` prints each record batch's base offset, producer ID, producer epoch, transactional markers (`COMMIT`/`ABORT`), compression type, timestamps, headers, keys, and values.

```bash
# Inspect individual records, transactional markers, keys, and timestamps in segment 0
kafka-dump-log.sh \
  --files /var/kafka/data/orders-0/00000000000000000000.log \
  --print-data-log

# Validate segment and index file consistency without dumping message payloads
kafka-dump-log.sh \
  --files /var/kafka/data/orders-0/00000000000000000000.log \
  --verify-index-only
```

**Q11: How do you use ACLs to restrict access to a Kafka topic?**

Access Control Lists (ACLs) enforce fine-grained authorization after clients authenticate via SASL or mTLS.
Enable an authorizer in `server.properties` (`org.apache.kafka.metadata.authorizer.StandardAuthorizer` for KRaft, or `kafka.security.authorizer.AclAuthorizer` for ZooKeeper), set `allow.everyone.if.no.acl.found=false` so unauthorized requests fail closed, and list operator/broker accounts in `super.users`.
Then manage permissions via `kafka-acls.sh`:
- Producers require `--operation Write --operation Describe` on the target `--topic`.
- Consumers require `--operation Read --operation Describe` on `--topic` **plus** `--operation Read` on `--group <group-name>`.
- Explicit `--deny-principal` rules (including `--resource-pattern-type prefixed`) override allow rules.

```bash
# Grant User:app1 read access on topic 'orders' and consumer group 'order-workers'
kafka-acls.sh --bootstrap-server localhost:9092 --command-config admin.properties \
  --add --allow-principal User:app1 --operation Read --operation Describe --topic orders
kafka-acls.sh --bootstrap-server localhost:9092 --command-config admin.properties \
  --add --allow-principal User:app1 --operation Read --group order-workers
# List ACLs configured for topic 'orders'
kafka-acls.sh --bootstrap-server localhost:9092 --command-config admin.properties \
  --list --topic orders
```

**Q12: What are the key broker JVM settings for production?**

Because Kafka delegates message buffering and zero-copy `sendfile()` consumer reads to the **Linux Kernel Page Cache** rather than the JVM heap, oversized heaps actually hurt performance by starving the page cache and inducing long Stop-The-World pauses.
Production JVM tuning principles:
- Keep heap **small and fixed** (`-Xms4g -Xmx4g` to `-Xms6g -Xmx6g`) even on 64 GB or 128 GB RAM hosts, dedicating remaining RAM to OS page cache.
- Use **G1GC** (`-XX:+UseG1GC`) with low pause targets (`-XX:MaxGCPauseMillis=20`), early concurrent marking (`-XX:InitiatingHeapOccupancyPercent=35`), and `-XX:G1HeapRegionSize=16M` (or Generational ZGC on JDK 21).
- Set `-Xms` equal to `-Xmx` to prevent runtime heap expansion overhead and ensure `-XX:+ExplicitGCInvokesConcurrent` protects against external `System.gc()` calls.
- Enable GC logging (`-Xlog:gc*:file=/var/log/kafka/gc.log:time,uptime:filecount=5,filesize=20m`) so unexpected ISR shrinkages can be correlated against GC pauses.

```bash
# Production broker JVM heap + G1GC configuration (leave ~90% of RAM for OS page cache)
export KAFKA_HEAP_OPTS="-Xms6g -Xmx6g"
export KAFKA_JVM_PERFORMANCE_OPTS="-server -XX:+UseG1GC -XX:MaxGCPauseMillis=20 -XX:InitiatingHeapOccupancyPercent=35 -XX:G1HeapRegionSize=16M -XX:MinMetaspaceFreeRatio=50 -XX:MaxMetaspaceFreeRatio=80 -XX:+ExplicitGCInvokesConcurrent -Djava.awt.headless=true"
# Optional JDK 21 Generational ZGC flags for ultra-low tail latency:
# export KAFKA_JVM_PERFORMANCE_OPTS="-server -XX:+UseZGC -XX:+ZGenerational -Djava.awt.headless=true"
```

**Q13: How does Kafka Exporter expose consumer lag to Prometheus?**

Client-side consumer JMX metrics (`records-lag-max`) vanish when consumer pods crash or scale to zero, hiding critical lag spikes.
`kafka-exporter` (`danielqsj/kafka-exporter` or `bitnami/kafka-exporter`) solves this by running as a centralized cluster-level scraper connected directly to Kafka bootstrap brokers.
On each scrape/refresh cycle, it queries broker `Metadata` and `ListOffsets` APIs to discover partition log-end offsets (`kafka_topic_partition_current_offset`) and queries `__consumer_offsets` via `ListGroups` and `OffsetFetch` for committed offsets (`kafka_consumergroup_current_offset`).
It exposes `kafka_consumergroup_lag{consumergroup, topic, partition}` over `:9308/metrics` for Prometheus scraping, Grafana **Dashboard ID 7589**, and Alertmanager rules.

```yaml
# Prometheus Alertmanager rule for sustained consumer lag > 10,000 messages
groups:
  - name: kafka-lag
    rules:
      - alert: KafkaConsumerGroupHighLag
        expr: sum by (consumergroup, topic) (kafka_consumergroup_lag) > 10000
        for: 5m
        labels:
          severity: warning
```

**Q14: What is the guideline for maximum partitions per broker?**

A proven production ceiling is **<= 4,000 total partition replicas (leaders plus followers) per broker** (and roughly 200,000 total across ZooKeeper clusters, while KRaft supports higher cluster totals cleanly yet still benefits from the 4,000/broker rule of thumb).
Every partition replica adds persistent open file descriptors (`.log`, `.index`, `.timeindex`, `.snapshot` per rolling segment), JVM metadata structures, replication fetcher overhead, and recovery threads.
Exceeding 4,000 replicas per broker degrades cluster stability in three ways:
1. Unplanned broker restarts take significantly longer to recover logs and catch up ISR.
2. Controller leader elections during failovers take seconds instead of milliseconds.
3. Unchecked file descriptor growth triggers `TooManyOpenFiles` errors unless kernel `nofile` limits are generously provisioned.
Always monitor total replicas per broker as part of capacity reviews before onboarding high-partition topics.

```bash
# Audit total partition replicas assigned across brokers via kafka-log-dirs.sh
kafka-log-dirs.sh --bootstrap-server localhost:9092 --describe \
  | grep -o '"partition":"[^"]*"' | wc -l
# Check per-broker open file descriptor limits on Linux
cat /proc/$(pgrep -f kafka.Kafka)/limits | grep "Max open files"
```

**Q15: How do you safely add partitions to an existing topic and what are the caveats?**

Increase partitions online using `kafka-topics.sh --alter --topic <name> --partitions <new_count>`.
Before executing, understand three critical operational caveats:
1. **Irreversibility**: Kafka **cannot decrease** partition counts in place; shrinking requires creating a new topic and migrating clients and data.
2. **Broken Key Affinity & Ordering**: Default Murmur2 key hashing routes keys via `hash(key) % numPartitions`. Existing records for key `user-99` remain in their old partition while newly produced records for `user-99` hash to a different partition, breaking per-key ordering guarantees for consumers reading historical + live records.
3. **Kafka Streams Join Breakage**: Any co-partitioned `KStream-KTable` or `KStream-KStream` topology immediately fails with a `TopologyException` or silent join misses unless every co-partitioned topic is altered simultaneously and historical data is re-keyed.
Whenever key affinity matters, prefer creating a new v2 topic and migrating traffic cleanly rather than altering partitions in place.

```bash
# 1. Inspect existing partition count and replica placement
kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic orders
# 2. Expand from 6 to 12 partitions (irreversible; verify downstream impact first)
kafka-topics.sh --bootstrap-server localhost:9092 --alter --topic orders --partitions 12
```
