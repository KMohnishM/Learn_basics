# Apache Kafka Production Operations

Operating Apache Kafka in production requires strict contract governance, deterministic capacity planning, disciplined broker and JVM tuning, proactive observability, reliable external integration pipelines, multi-datacenter disaster recovery, and layered security. This module covers the architecture, theory, exact CLI tooling, and production configurations required to run Kafka reliably at scale.

---

## 1. Schema Registry and Schema Evolution

Apache Kafka treats keys and values as raw opaque byte arrays (`byte[]`). Without centralized schema governance, a producer deploying an incompatible JSON or binary change silently breaks downstream consumers, causing deserialization crashes, dropped events, or corrupted analytical tables.

**Confluent Schema Registry** (and compatible implementations such as Apicurio Registry) provides centralized schema versioning, serialization contract enforcement, and wire-format compactness.

### Internal Architecture and Wire Format

1. **Backing Topic (`_schemas`)**: Schema Registry is stateless on disk; all schemas, subject mappings, and unique integer IDs are persisted in an internal compacted Kafka topic named `_schemas` (`partitions=1`, `cleanup.policy=compact`, `replication.factor=3`). A single partition guarantees linearizable sequential schema ID allocation across primary/follower registry nodes.
2. **Producer Serialization Path**: Instead of embedding a full JSON or Avro schema inside every Kafka message (which wastes network bandwidth and broker storage), the Avro/Protobuf/JSON Schema serializer calls `POST /subjects/<subject>/versions` (cached locally in memory after first lookup), retrieves the unique 4-byte integer **Schema ID**, and writes a compact binary frame:
   - **Byte 0**: Magic byte (`0x00`) identifying the Confluent wire format.
   - **Bytes 1-4**: Big-endian 32-bit integer Schema ID.
   - **Bytes 5-N**: Binary Avro/Protobuf payload (or UTF-8 JSON Schema payload).
3. **Consumer Deserialization Path**: The deserializer reads byte 0 (`0x00`), extracts the 4-byte Schema ID, fetches the writer schema via `GET /schemas/ids/<id>` (caching it indefinitely since schema IDs are immutable), and decodes the payload against the consumer's expected reader schema.

### Subject Naming Strategies

By default (`TopicNameStrategy`), subjects are named `<topic>-key` and `<topic>-value`, enforcing one schema lineage per topic. When multiplexing multiple distinct event types onto a single topic (to preserve cross-event ordering on a shared entity key), switch to `RecordNameStrategy` (`<namespace>.<recordName>`) or `TopicRecordNameStrategy` (`<topic>-<namespace>.<recordName>`).

### Compatibility Modes

| Mode | Guarantee | Permitted Avro Changes | Required Deployment Order |
| :--- | :--- | :--- | :--- |
| **`BACKWARD`** (default) | New schema (`N`) can read data written with previous schema (`N-1`) | Add optional field (must declare `"default"`), delete any field | Upgrade **Consumers first**, then Producers |
| **`BACKWARD_TRANSITIVE`** | New schema (`N`) can read data written with **all** prior schemas (`1..N-1`) | Same as `BACKWARD`, checked across entire version history | Upgrade **Consumers first**, then Producers |
| **`FORWARD`** | Previous schema (`N-1`) can read data written with new schema (`N`) | Add any field, delete optional field that had a `"default"` | Upgrade **Producers first**, then Consumers |
| **`FORWARD_TRANSITIVE`** | **All** prior schemas (`1..N-1`) can read data written with new schema (`N`) | Same as `FORWARD`, checked across entire version history | Upgrade **Producers first**, then Consumers |
| **`FULL`** | Both `BACKWARD` and `FORWARD` between `N` and `N-1` | Add or delete **only** fields that declare a `"default"` value | Upgrade in **any order** |
| **`FULL_TRANSITIVE`** | Both `BACKWARD` and `FORWARD` across **all** prior versions (`1..N-1`) | Add or delete **only** fields with `"default"` across full history | Upgrade in **any order** |
| **`NONE`** | Compatibility checks disabled | Any structural change accepted | Manual coordination required |

### Avro Schema Evolution Example (`BACKWARD` and `FULL` Compatible)

Version 1 (`order-v1.avsc`):

```json
{
  "type": "record",
  "namespace": "com.example.events",
  "name": "OrderCreated",
  "fields": [
    { "name": "orderId", "type": "string" },
    { "name": "customerId", "type": "string" },
    { "name": "amountCents", "type": "long" }
  ]
}
```

Version 2 (`order-v2.avsc`) adds an optional nullable `promoCode` field with `"default": null` and a default `currency` field (`"default": "USD"`), making it both `BACKWARD` and `FULL` compatible:

```json
{
  "type": "record",
  "namespace": "com.example.events",
  "name": "OrderCreated",
  "fields": [
    { "name": "orderId", "type": "string" },
    { "name": "customerId", "type": "string" },
    { "name": "amountCents", "type": "long" },
    { "name": "currency", "type": "string", "default": "USD" },
    { "name": "promoCode", "type": ["null", "string"], "default": null }
  ]
}
```

### Schema Registry REST API Commands

```bash
# List all registered subjects
curl -s http://localhost:8081/subjects | jq

# Register a new schema version under subject orders-value
curl -s -X POST http://localhost:8081/subjects/orders-value/versions \
  -H "Content-Type: application/vnd.schemaregistry.v1+json" \
  -d "$(jq -Rs '{schema: .}' order-v2.avsc)" | jq

# Fetch the latest version metadata and schema for orders-value
curl -s http://localhost:8081/subjects/orders-value/versions/latest | jq

# Fetch an immutable schema directly by its wire ID
curl -s http://localhost:8081/schemas/ids/1 | jq

# Test compatibility of a candidate schema before registering it
curl -s -X POST http://localhost:8081/compatibility/subjects/orders-value/versions/latest \
  -H "Content-Type: application/vnd.schemaregistry.v1+json" \
  -d "$(jq -Rs '{schema: .}' order-v2.avsc)" | jq

# Enforce FULL_TRANSITIVE compatibility on a specific subject
curl -s -X PUT http://localhost:8081/config/orders-value \
  -H "Content-Type: application/vnd.schemaregistry.v1+json" \
  -d '{"compatibility": "FULL_TRANSITIVE"}' | jq
```

---

## 2. Complete Kafka CLI Reference

Modern Apache Kafka CLI tools connect directly to brokers via `--bootstrap-server` (or controller endpoints via `--bootstrap-controller` for KRaft metadata operations). Avoid legacy `--zookeeper` flags, which were removed in Kafka 3.0+ / 4.0.

### Topic Management (`kafka-topics.sh` and `kafka-configs.sh`)

```bash
# Create a topic with 6 partitions, RF=3, min.insync.replicas=2, and 7-day retention
kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic orders \
  --partitions 6 \
  --replication-factor 3 \
  --config min.insync.replicas=2 \
  --config retention.ms=604800000

# List all topics in the cluster
kafka-topics.sh --bootstrap-server localhost:9092 --list

# Inspect partition leaders, replicas, ISR, and topic-level overrides
kafka-topics.sh --bootstrap-server localhost:9092 --describe --topic orders

# Identify topics with under-replicated or unavailable partitions cluster-wide
kafka-topics.sh --bootstrap-server localhost:9092 --describe --under-replicated-partitions
kafka-topics.sh --bootstrap-server localhost:9092 --describe --unavailable-partitions

# Increase partitions from 6 to 12 (irreversible; alters key-to-partition modulo mapping)
kafka-topics.sh --bootstrap-server localhost:9092 \
  --alter --topic orders --partitions 12

# Dynamically alter topic-level configuration without restarting brokers
kafka-configs.sh --bootstrap-server localhost:9092 \
  --alter --entity-type topics --entity-name orders \
  --add-config cleanup.policy=compact,delete,retention.ms=259200000

# Delete a topic (requires delete.topic.enable=true on brokers, enabled by default)
kafka-topics.sh --bootstrap-server localhost:9092 --delete --topic orders
```

### Produce and Consume (`kafka-console-producer.sh` and `kafka-console-consumer.sh`)

```bash
# Produce keyed messages interactively using ':' as the key/value delimiter
kafka-console-producer.sh --bootstrap-server localhost:9092 \
  --topic orders \
  --property key.separator=: \
  --property parse.key=true

# Consume from beginning printing timestamps, partitions, offsets, headers, and keys
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic orders \
  --from-beginning \
  --property print.key=true \
  --property print.timestamp=true \
  --property print.partition=true \
  --property print.offset=true \
  --property print.headers=true

# Consume strictly committed transactional messages from partition 0 starting at offset 500
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic orders \
  --partition 0 \
  --offset 500 \
  --isolation-level read_committed \
  --max-messages 20
```

### Consumer Groups and Offset Management (`kafka-consumer-groups.sh`)

Note: `--reset-offsets` only executes when the target consumer group is in state `Empty` (all consumer instances stopped) or when resetting specific unassigned topics. Always run `--dry-run` before `--execute`.

```bash
# List all active and inactive consumer groups
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --list

# Inspect per-partition current offset, log-end offset (LEO), lag, and member client host
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group my-group

# Inspect group coordinator state and member assignment strategy
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group my-group --state

# Reset all partitions of 'orders' to earliest offset (dry-run first, then execute)
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group my-group --reset-offsets --to-earliest --topic orders --dry-run

kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group my-group --reset-offsets --to-earliest --topic orders --execute

# Reset partition 0 specifically to exact offset 1000
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group my-group --reset-offsets --to-offset 1000 --topic orders:0 --execute

# Rewind offsets backward by 100 messages across all partitions of 'orders'
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group my-group --reset-offsets --shift-by -100 --topic orders --execute

# Reset offsets to the first offset at or after a specific ISO-8601 UTC timestamp
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group my-group --reset-offsets --to-datetime 2024-01-15T10:00:00.000 --topic orders --execute
```

### Log Segment Inspection and Storage (`kafka-dump-log.sh` and `kafka-log-dirs.sh`)

```bash
# Decode binary log segment contents, offsets, timestamps, keys, and headers on broker disk
kafka-dump-log.sh \
  --files /var/kafka/data/orders-0/00000000000000000000.log \
  --print-data-log

# Verify index/timeindex integrity against a segment without printing record payloads
kafka-dump-log.sh \
  --files /var/kafka/data/orders-0/00000000000000000000.log \
  --verify-index-only

# Inspect byte sizes per broker log directory and partition replica for 'orders'
kafka-log-dirs.sh --bootstrap-server localhost:9092 \
  --topic-list orders --describe
```

### KRaft Metadata Quorum (`kafka-metadata-quorum.sh`)

```bash
# Inspect active KRaft quorum leader, voter lag, and observer brokers
kafka-metadata-quorum.sh --bootstrap-server localhost:9092 \
  --command-config admin.properties describe --status

# Inspect per-voter replication offsets and last fetch timestamps
kafka-metadata-quorum.sh --bootstrap-server localhost:9092 \
  --command-config admin.properties describe --replication
```

---

## 3. Partition Reassignment and Replication Throttling

When you scale out a cluster by adding new brokers (e.g., brokers 4 and 5) or prepare to decommission an aging broker, Kafka does **not** automatically move existing partition replicas onto new brokers. Left unaddressed, new topics spread across all brokers while older high-traffic topics overload the original nodes.

`kafka-reassign-partitions.sh` orchestrates online zero-downtime replica movement across brokers in three phases: **Generate**, **Execute (with throttling)**, and **Verify**.

### Why Throttling Is Mandatory in Production

Moving multi-terabyte partitions copies huge volumes of historical log segments over inter-broker NICs and hammers both source leader disks (sequential reads) and destination follower disks (sequential writes). Without a replication bandwidth cap, reassignment traffic saturates NICs and disk I/O queues, inflating `produce` latency for `acks=all` clients and shrinking ISRs. Applying a throttle caps reassignment replication bytes/sec while leaving regular catch-up replication for healthy in-sync replicas unthrottled (specifically, throttles apply to replicas listed in `leader.replication.throttled.replicas` / `follower.replication.throttled.replicas`).

### Step-by-Step Reassignment Workflow

Step 1: Create `topics-to-move.json`:

```json
{
  "topics": [
    { "topic": "orders" },
    { "topic": "payments" }
  ],
  "version": 1
}
```

Step 2: Generate the proposed plan across target brokers `1,2,3,4`:

```bash
kafka-reassign-partitions.sh --bootstrap-server localhost:9092 \
  --topics-to-move-json-file topics-to-move.json \
  --broker-list "1,2,3,4" \
  --generate > generated-output.txt
```

Inspect `generated-output.txt`. Save the **Current partition replica assignment** JSON block into `rollback-plan.json` (in case you need to abort and revert) and save the **Proposed partition reassignment configuration** JSON block into `reassignment-plan.json`. Example `reassignment-plan.json`:

```json
{
  "version": 1,
  "partitions": [
    { "topic": "orders", "partition": 0, "replicas": [4, 1, 2], "log_dirs": ["any", "any", "any"] },
    { "topic": "orders", "partition": 1, "replicas": [1, 2, 3], "log_dirs": ["any", "any", "any"] },
    { "topic": "orders", "partition": 2, "replicas": [2, 3, 4], "log_dirs": ["any", "any", "any"] }
  ]
}
```

Step 3: Execute the reassignment with a 50 MB/s (`50000000` bytes/sec) replication throttle:

```bash
kafka-reassign-partitions.sh --bootstrap-server localhost:9092 \
  --reassignment-json-file reassignment-plan.json \
  --throttle 50000000 \
  --execute
```

You can also inspect or raise/lower the broker throttle dynamically mid-flight via `kafka-configs.sh`:

```bash
# Adjust inter-broker leader/follower replication throttle to 50 MB/s on broker 4
kafka-configs.sh --bootstrap-server localhost:9092 \
  --alter --entity-type brokers --entity-name 4 \
  --add-config 'leader.replication.throttled.rate=50000000,follower.replication.throttled.rate=50000000'
```

Step 4: Monitor progress until completion and trigger preferred leader election:

```bash
# Verify completion; automatically removes reassignment throttles once all partitions finish
kafka-reassign-partitions.sh --bootstrap-server localhost:9092 \
  --reassignment-json-file reassignment-plan.json \
  --verify

# Rebalance partition leadership onto the first replica in each partition's replica list
kafka-leader-election.sh --bootstrap-server localhost:9092 \
  --election-type PREFERRED --all-topic-partitions
```

---

## 4. Monitoring and Observability (JMX Metrics)

Kafka brokers, producers, and consumers expose rich operational telemetry over **Java Management Extensions (JMX)**. In production, attach the Prometheus JMX Exporter (`jmx_prometheus_javaagent.jar`) via `KAFKA_OPTS` so Prometheus scrapes `/metrics` over HTTP without exposing unauthenticated RMI JMX ports.

### Critical Broker, Producer, and Consumer JMX Metrics

| Component | MBean / Metric Name | Alert Threshold | Severity | Root Cause and Remediation |
| :--- | :--- | :--- | :--- | :--- |
| **Broker** | `kafka.server:type=ReplicaManager,name=UnderReplicatedPartitions` | `> 0` for > 1 min | **Critical** | Follower broker down, network saturation, slow disk, or GC pause causing ISR shrinkage. |
| **Broker** | `kafka.controller:type=KafkaController,name=OfflinePartitionsCount` | `> 0` immediately | **P1 Outage** | Partitions have **no active leader**; producers/consumers blocked. Recover failed brokers or verify `min.insync.replicas`. |
| **Controller** | `kafka.controller:type=KafkaController,name=ActiveControllerCount` | `!= 1` cluster sum | **P1 Outage** | `0` = no active controller; `> 1` = split-brain controller state. Check KRaft quorum or ZK session health. |
| **Broker** | `kafka.server:type=BrokerTopicMetrics,name=MessagesInPerSec` | Baseline anomaly | Warning | Sudden drop indicates upstream producer outage; spike may require broker/partition scale-out. |
| **Broker** | `kafka.server:type=BrokerTopicMetrics,name=BytesInPerSec` | `> 75%` NIC capacity | Warning | Approaching network ingress saturation or missing producer compression. |
| **Broker** | `kafka.server:type=BrokerTopicMetrics,name=BytesOutPerSec` | `> 75%` NIC capacity | Warning | High consumer fan-out or catch-up reads bypassing OS page cache (check disk read IOPS). |
| **Broker** | `kafka.network:type=SocketServer,name=NetworkProcessorAvgIdlePercent` | `< 0.30` | Warning | Network threads saturated; increase `num.network.threads`. |
| **Broker** | `kafka.server:type=KafkaRequestHandlerPool,name=RequestHandlerAvgIdlePercent` | `< 0.30` | Warning | I/O request handlers saturated (disk or compression overhead); increase `num.io.threads`. |
| **Broker** | `kafka.server:type=ReplicaManager,name=IsrShrinksPerSec` | Sustained `> 0` | Warning | Replicas flapping in and out of ISR; inspect GC logs, `replica.lag.time.max.ms`, and disk latency. |
| **Producer** | `kafka.producer:type=producer-metrics,client-id=*,name=record-send-rate` | Unexpected drop | Warning | Upstream stagnation or blocked producer buffer (`bufferpool-wait-time-total`). |
| **Producer** | `kafka.producer:type=producer-metrics,client-id=*,name=record-error-rate` | `> 0` | Critical | Serialization errors, `NotEnoughReplicasException`, or authorization failures. |
| **Producer** | `kafka.producer:type=producer-metrics,client-id=*,name=request-latency-avg` | `> 50 ms` | Warning | Slow broker `acks=all` replication or overloaded leader broker. |
| **Producer** | `kafka.producer:type=producer-metrics,client-id=*,name=batch-size-avg` | Very small (`< 1 KB`) | Info | Increase `linger.ms` / `batch.size` to improve throughput and compression ratio. |
| **Consumer** | `kafka.consumer:type=consumer-fetch-manager-metrics,client-id=*,name=records-lag-max` | Growing monotonically | Critical | Consumer throughput lower than ingress rate, rebalance storm, or slow downstream DB writes. |
| **Consumer** | `kafka.consumer:type=consumer-fetch-manager-metrics,client-id=*,name=fetch-latency-avg` | `> 500 ms` | Warning | Check `fetch.max.wait.ms`, broker disk I/O (cold page-cache reads), or network latency. |
| **Consumer** | `kafka.consumer:type=consumer-fetch-manager-metrics,client-id=*,name=records-consumed-rate` | Drop to `0` | Critical | Consumer stuck, deadlocked, or hit unhandled exception without error handler. |

---

## 5. Kafka Exporter and Prometheus Lag Monitoring

While consumer client JMX exposes `records-lag-max` from the client's perspective, a dead or crashed consumer group emits zero client metrics—creating a monitoring blind spot precisely when lag spikes fastest. **Kafka Exporter** (`danielqsj/kafka-exporter` or `bitnami/kafka-exporter`) runs centrally against the Kafka brokers, queries `ListGroups`, `OffsetFetch`, and `ListOffsets` directly from the cluster, and exposes exact per-partition lag metrics even when zero consumers are alive.

### Key Prometheus Metrics Exposed by `kafka-exporter`

- `kafka_consumergroup_lag{consumergroup, topic, partition}`: `LogEndOffset - CurrentCommittedOffset` for each group/partition.
- `kafka_consumergroup_current_offset{consumergroup, topic, partition}`: Last committed offset.
- `kafka_topic_partition_current_offset{topic, partition}`: Partition high-watermark / log-end offset (rate gives message ingress rate per partition).
- `kafka_topic_partition_under_replicated_partition{topic, partition}`: `1` if partition is under-replicated, `0` otherwise.

### Docker Compose and Prometheus Scrape + Alerting Configuration

`docker-compose.monitoring.yml`:

```yaml
services:
  kafka-exporter:
    image: danielqsj/kafka-exporter:v1.8.0
    container_name: kafka-exporter
    command:
      - "--kafka.server=kafka-1:9092"
      - "--kafka.server=kafka-2:9092"
      - "--kafka.server=kafka-3:9092"
      - "--refresh.metadata=30s"
      - "--topic.filter=.*"
      - "--group.filter=.*"
    ports:
      - "9308:9308"
    restart: unless-stopped

  prometheus:
    image: prom/prometheus:v2.54.1
    container_name: prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - ./kafka-alerts.yml:/etc/prometheus/kafka-alerts.yml:ro
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:11.2.2
    container_name: grafana
    ports:
      - "3000:3000"
```

`prometheus.yml`:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  - /etc/prometheus/kafka-alerts.yml

scrape_configs:
  - job_name: kafka-exporter
    static_configs:
      - targets: ["kafka-exporter:9308"]
```

`kafka-alerts.yml`:

```yaml
groups:
  - name: kafka-consumer-lag-alerts
    rules:
      - alert: KafkaConsumerGroupHighLag
        expr: sum by (consumergroup, topic) (kafka_consumergroup_lag) > 10000
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High consumer lag on {{ $labels.consumergroup }} ({{ $labels.topic }})"
          description: "Consumer group {{ $labels.consumergroup }} is lagging by {{ $value }} messages on topic {{ $labels.topic }} for over 5 minutes."

      - alert: KafkaConsumerPartitionLagCritical
        expr: kafka_consumergroup_lag > 10000
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "Single partition lag > 10k on {{ $labels.topic }}[{{ $labels.partition }}]"
          description: "Group {{ $labels.consumergroup }} partition {{ $labels.partition }} lag is {{ $value }}."

      - alert: KafkaUnderReplicatedPartitions
        expr: sum(kafka_topic_partition_under_replicated_partition) > 0
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Kafka cluster has {{ $value }} under-replicated partitions"
          description: "One or more partition followers are not in sync with their leader."
```

In Grafana, import community **Dashboard ID `7589`** (*Kafka Exporter Overview*) and point it at your Prometheus datasource to immediately visualize cluster brokers, partition counts, message ingress rates (`rate(kafka_topic_partition_current_offset[5m])`), and per-consumer-group lag heatmaps.

---

## 6. Performance Tuning — Broker Side

Kafka achieves multi-gigabyte/sec throughput not by buffering records inside JVM object heaps, but by delegating caching and I/O scheduling directly to the **Linux Kernel Page Cache** and sequential disk writes.

### Why Modest JVM Heaps Outperform Huge Heaps

Unlike traditional enterprise Java servers, a Kafka broker does **not** store message payloads in heap memory long-term. Every produced batch passes quickly through short-lived network buffers into the OS page cache (`write()`), and consumers reading near the tail fetch bytes directly from the OS page cache via the zero-copy `sendfile()` system call—bypassing JVM heap allocation and serialization altogether.
- **Rule of thumb**: Set JVM heap to **4 GB - 6 GB** (`-Xms6g -Xmx6g`) even on a 64 GB or 128 GB RAM broker host. Leave the remaining 90%+ of physical RAM for the Linux page cache! Oversized heaps (e.g., 32 GB+) starve the page cache, causing consumer reads to miss cache and fall back to slow disk seeks while exposing the broker to multi-second Stop-The-World GC pauses that trigger ZooKeeper/KRaft session timeouts.

### Key Broker & OS Tuning Parameters

1. **`num.network.threads`** (default `3`): Threads in the `SocketServer` acceptor/processor pool reading bytes from TCP sockets into request queues and sending responses back. Increase to `8`-`16` on high-connection or TLS-enabled brokers (`SASL_SSL` adds CPU cost per socket read/write).
2. **`num.io.threads`** (default `8`): Threads draining the request queue, executing disk/page-cache reads/writes, and appending records to log segments. Set to at least the number of physical disks or CPU cores (`16`-`32` on modern NVMe nodes).
3. **`log.flush.interval.messages` and `log.flush.interval.ms`**: Defaults (`Long.MAX_VALUE` / unset) rely on background OS page-cache flushing (`vm.dirty_background_ratio`). **Do not force per-message `fsync()`** (`log.flush.interval.messages=1`) in production: synchronous disk flushes destroy throughput by 10x-100x. Kafka achieves durability via **replication** (`acks=all`, `min.insync.replicas=2`) across independent failure domains rather than single-disk synchronous `fsync()`.
4. **`socket.send.buffer.bytes` and `socket.receive.buffer.bytes`** (default `102400` / 100 KB): Increase to `1048576` (1 MB) on cross-AZ or high bandwidth-delay product (BDP) networks, or set `-1` to let Linux TCP autotuning (`net.ipv4.tcp_rmem` / `tcp_wmem`) manage window scaling.
5. **JVM GC Configuration**: Always use **G1GC** (or ZGC on JDK 17/21 with `-XX:+UseZGC -XX:+ZGenerational`) with `KAFKA_HEAP_OPTS` and `KAFKA_JVM_PERFORMANCE_OPTS`:

```bash
export KAFKA_HEAP_OPTS="-Xms4g -Xmx4g"
export KAFKA_JVM_PERFORMANCE_OPTS="-server -XX:+UseG1GC -XX:MaxGCPauseMillis=20 -XX:InitiatingHeapOccupancyPercent=35 -XX:G1HeapRegionSize=16M -XX:MinMetaspaceFreeRatio=50 -XX:MaxMetaspaceFreeRatio=80 -XX:+ExplicitGCInvokesConcurrent -Djava.awt.headless=true"
```

Production KRaft Broker `server.properties` performance section:

```properties
process.roles=broker
node.id=1
controller.quorum.voters=101@ctrl-1:9093,102@ctrl-2:9093,103@ctrl-3:9093

listeners=SASL_SSL://0.0.0.0:9092
advertised.listeners=SASL_SSL://kafka-1.internal:9092
inter.broker.listener.name=SASL_SSL
controller.listener.names=CONTROLLER

# Thread pools
num.network.threads=8
num.io.threads=16
num.replica.fetchers=4

# Socket buffers (1 MB)
socket.send.buffer.bytes=1048576
socket.receive.buffer.bytes=1048576
socket.request.max.bytes=104857600

# Page-cache-backed durability (do NOT enable per-message fsync)
log.dirs=/mnt/nvme0/kafka-logs,/mnt/nvme1/kafka-logs
num.recovery.threads.per.data.dir=4
log.segment.bytes=1073741824
log.retention.hours=168

# Replication safety defaults
default.replication.factor=3
min.insync.replicas=2
unclean.leader.election.enable=false
auto.leader.rebalance.enable=true
```

---

## 7. Capacity Planning

Accurate sizing prevents disk-full outages, network saturation, and metadata overload. Capacity planning follows four deterministic calculations.

### Formulas

1. **Ingress & Disk Write Throughput**:
   - `Ingress_Bytes_Per_Sec = Messages_Per_Sec * Avg_Message_Bytes * (1 - Compression_Savings)`
   - `Cluster_Disk_Write_Bytes_Per_Sec = Ingress_Bytes_Per_Sec * Replication_Factor`
2. **Cluster Egress (Consumer + Replication) Network Throughput**:
   - `Replication_Bytes_Per_Sec = Ingress_Bytes_Per_Sec * (Replication_Factor - 1)`
   - `Consumer_Egress_Bytes_Per_Sec = Ingress_Bytes_Per_Sec * Active_Consumer_Groups`
   - `Total_Cluster_Egress_Bytes_Per_Sec = Replication_Bytes_Per_Sec + Consumer_Egress_Bytes_Per_Sec`
3. **Total Cluster Storage Required**:
   - `Raw_Retention_Bytes = Ingress_Bytes_Per_Sec * Retention_Seconds * Replication_Factor`
   - `Provisioned_Disk_Bytes = Raw_Retention_Bytes * Index_And_Headroom_Factor / Max_Disk_Utilization`
   - Typically include ~`1.10` overhead for `.index`/`.timeindex`/compaction segments and target `Max_Disk_Utilization <= 0.70` (70% max fill so burst spikes and retention jitter never hit 100% disk full, which halts Kafka brokers).
4. **Partition Count Sizing & Broker Partition Limits**:
   - `Target_Partitions = max(Peak_Write_MBps / Single_Partition_Write_MBps, Peak_Read_MBps / Single_Partition_Read_MBps, Required_Consumer_Parallelism)`
   - **Broker partition guideline**: Keep total partition replicas per broker **<= 4,000** (leader + follower replicas combined) and cluster total under ~200,000 in ZooKeeper clusters (KRaft scales metadata significantly higher, yet `<= 4,000` partitions/broker remains a practical bound for file descriptors, recovery I/O, and memory footprint).

### Worked Sizing Example

Suppose an e-commerce platform produces **50,000 messages/sec** peak, **1 KB** average payload (after LZ4 compression), **RF = 3**, **7-day retention** (`604,800` seconds), and **2 consumer groups**:

- **Ingress rate**: `50,000 * 1,024 B = 51.2 MB/s` (~49 MiB/s)
- **Total cluster disk write rate**: `51.2 MB/s * 3 = 153.6 MB/s` across all brokers
- **Total cluster network egress**: `(51.2 * 2 replication) + (51.2 * 2 consumers) = 204.8 MB/s`
- **Raw stored data over 7 days**: `51.2 MB/s * 604,800 s * 3 = 92,897,280 MB` = **92.9 TB**
- **Provisioned cluster disk (with 1.1x index overhead & 70% max disk target)**: `92.9 TB * 1.10 / 0.70` = **~146 TB total cluster storage**
- **Node count**: With 6 brokers each carrying 26 TB NVMe storage (156 TB total), each broker handles ~`8.5 MB/s` ingress, `25.6 MB/s` disk write, and `34.1 MB/s` network egress—well within 10 Gbps NIC and NVMe bounds.
- **Partition count**: Assuming 10 MB/s single-partition producer/consumer budget -> `51.2 / 10 = 6` partitions minimum; provisioning **24 partitions** across 6 brokers gives 4 leaders per broker and scales up to 24 parallel consumer pods.

---

## 8. Kafka Connect

**Kafka Connect** is Kafka's distributed, pluggable framework for streaming data between Apache Kafka and external systems (databases, object stores, search indexes, message queues) without writing fragile custom producer/consumer boilerplate for offset checkpointing, error retries, schema conversion, and task rebalancing.

### Core Concepts

- **Source Connector**: Reads from an external system and writes records to Kafka topics (`offset.storage.topic` tracks source cursors like binlog positions or incremental DB IDs).
- **Sink Connector**: Reads from Kafka topics and writes to an external target (relies on standard Kafka consumer group offsets in `__consumer_offsets`).
- **Tasks**: Execution units created by a connector up to `tasks.max` for parallel execution.
- **Workers**: JVM processes executing connectors and tasks.
- **Converters & SMTs**: Converters (`AvroConverter`, `JsonConverter`, `ProtobufConverter`) serialize/deserialize Connect `Struct`s; **Single Message Transforms (SMTs)** apply lightweight per-record mutations (field masking, timestamp formatting, topic routing) inline.

### Deployment Modes

- **Standalone Mode** (`connect-standalone.sh`): Single JVM storing offsets in a local file (`offset.storage.file.filename`). Suitable strictly for local testing—zero fault tolerance.
- **Distributed Mode** (`connect-distributed.sh`): Cluster of workers coordinating via Kafka's consumer group rebalance protocol and persisting state in three compacted internal Kafka topics (`config.storage.topic`, `offset.storage.topic`, `status.storage.topic`). Exposes an HTTP **REST API** on port `8083`.

### Production `connect-distributed.properties`

```properties
bootstrap.servers=kafka-1:9092,kafka-2:9092,kafka-3:9092
group.id=prod-connect-cluster

key.converter=org.apache.kafka.connect.storage.StringConverter
value.converter=io.confluent.connect.avro.AvroConverter
value.converter.schema.registry.url=http://schema-registry:8081

# Compacted internal state topics (must use cleanup.policy=compact)
config.storage.topic=connect-configs
config.storage.replication.factor=3
offset.storage.topic=connect-offsets
offset.storage.replication.factor=3
offset.storage.partitions=25
status.storage.topic=connect-status
status.storage.replication.factor=3
status.storage.partitions=5

offset.flush.interval.ms=10000
plugin.path=/usr/share/java,/opt/kafka/plugins
rest.advertised.host.name=connect-worker-1
rest.port=8083
```

### Popular Ecosystem Connectors

- **Debezium Connectors** (MySQL, PostgreSQL, SQL Server, Oracle, MongoDB): Real-time log-based CDC.
- **Confluent JDBC Source / Sink**: Polling-based DB ingestion and upsert export.
- **Confluent S3 Sink / GCS Sink**: Partitioned Parquet/Avro/JSON archival to object storage with exactly-once semantics.
- **Elasticsearch / OpenSearch Sink**: Near-real-time search indexing.

### Kafka Connect REST API Operations

```bash
# List active connector plugins installed on the workers
curl -s http://localhost:8083/connector-plugins | jq

# List deployed connectors
curl -s http://localhost:8083/connectors | jq

# Check connector and per-task runtime status (RUNNING, PAUSED, FAILED)
curl -s http://localhost:8083/connectors/mysql-orders-cdc/status | jq

# Update or create a connector idempotently via PUT
curl -s -X PUT http://localhost:8083/connectors/s3-orders-sink/config \
  -H "Content-Type: application/json" \
  -d '{
    "connector.class": "io.confluent.connect.s3.S3SinkConnector",
    "tasks.max": "3",
    "topics": "orders",
    "s3.bucket.name": "prod-data-lake-orders",
    "s3.region": "us-east-1",
    "flush.size": "10000",
    "rotate.interval.ms": "60000",
    "storage.class": "io.confluent.connect.s3.storage.S3Storage",
    "format.class": "io.confluent.connect.s3.format.parquet.ParquetFormat",
    "partitioner.class": "io.confluent.connect.storage.partitioner.TimeBasedPartitioner",
    "path.format": "'year'=YYYY/'month'=MM/'day'=dd/'hour'=HH",
    "partition.duration.ms": "3600000",
    "locale": "en-US",
    "timezone": "UTC"
  }' | jq

# Restart only failed tasks on a connector
curl -s -X POST "http://localhost:8083/connectors/mysql-orders-cdc/restart?includeTasks=true&onlyFailed=true"

# Pause and resume a connector without losing offsets
curl -s -X PUT http://localhost:8083/connectors/mysql-orders-cdc/pause
curl -s -X PUT http://localhost:8083/connectors/mysql-orders-cdc/resume

# Delete a connector
curl -s -X DELETE http://localhost:8083/connectors/mysql-orders-cdc
```

---

## 9. Debezium (Change Data Capture with Kafka)

Polling relational tables periodically via `SELECT * FROM orders WHERE updated_at > ?` suffers from four critical flaws: it misses hard `DELETE`s, struggles with identical millisecond timestamps, introduces DB query load, and misses intermediate state transitions between polling intervals.

**Debezium** solves this via **log-based Change Data Capture (CDC)** running as a Kafka Connect Source Connector. Instead of querying application tables, Debezium attaches directly to the database's native commit log:
- **MySQL**: Reads the **binlog** (`binlog_format=ROW`, `binlog_row_image=FULL`).
- **PostgreSQL**: Reads the **Write-Ahead Log (WAL)** via logical replication (`pgoutput` plugin).
- **MongoDB**: Tails the **oplog** / change streams.

Every committed row change emits a structured Kafka event containing:
- `before`: Column values prior to the change (`null` on `INSERT`).
- `after`: Column values after the change (`null` on `DELETE`).
- `op`: Operation code (`"r"` initial snapshot read, `"c"` create/insert, `"u"` update, `"d"` delete).
- `source`: Exact database, table, timestamp, and binlog/LSN coordinates.

Common CDC use cases: **Transactional Outbox pattern** (eliminating dual-write inconsistency between DB and Kafka), **real-time cache invalidation**, **CQRS materialized read views**, and **zero-downtime search index synchronization**.

### Runnable Docker Compose Stack (Kafka KRaft + MySQL 8 + Debezium Connect)

```yaml
services:
  kafka:
    image: apache/kafka:3.8.0
    container_name: kafka
    environment:
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: PLAINTEXT://:9092,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://kafka:9092
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      CLUSTER_ID: MkU3OEVBNTcwNTJENDM2Qk
    ports:
      - "9092:9092"

  mysql:
    image: mysql:8.4
    container_name: mysql
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: inventory
      MYSQL_USER: debezium
      MYSQL_PASSWORD: dbzpassword
    command:
      - "--server-id=1"
      - "--log-bin=mysql-bin"
      - "--binlog-format=ROW"
      - "--binlog-row-image=FULL"
      - "--gtid-mode=ON"
      - "--enforce-gtid-consistency=ON"
    ports:
      - "3306:3306"

  connect:
    image: quay.io/debezium/connect:2.7
    container_name: debezium-connect
    depends_on:
      - kafka
      - mysql
    environment:
      BOOTSTRAP_SERVERS: kafka:9092
      GROUP_ID: debezium-cluster
      CONFIG_STORAGE_TOPIC: connect_configs
      OFFSET_STORAGE_TOPIC: connect_offsets
      STATUS_STORAGE_TOPIC: connect_statuses
    ports:
      - "8083:8083"
```

### Debezium MySQL Connector Configuration JSON

```bash
curl -s -X POST http://localhost:8083/connectors \
  -H "Content-Type: application/json" \
  -d '{
    "name": "inventory-mysql-cdc",
    "config": {
      "connector.class": "io.debezium.connector.mysql.MySqlConnector",
      "tasks.max": "1",
      "database.hostname": "mysql",
      "database.port": "3306",
      "database.user": "root",
      "database.password": "rootpassword",
      "database.server.id": "184054",
      "topic.prefix": "dbserver1",
      "database.include.list": "inventory",
      "table.include.list": "inventory.orders,inventory.customers",
      "schema.history.internal.kafka.bootstrap.servers": "kafka:9092",
      "schema.history.internal.kafka.topic": "schema-changes.inventory",
      "include.schema.changes": "true",
      "tombstones.on.delete": "true"
    }
  }' | jq
```

Resulting CDC event structure published to `dbserver1.inventory.orders` when updating an order amount:

```json
{
  "before": { "id": 1001, "customer_id": 42, "amount": 49.50, "status": "PENDING" },
  "after":  { "id": 1001, "customer_id": 42, "amount": 49.50, "status": "PAID" },
  "source": {
    "version": "2.7.3.Final",
    "connector": "mysql",
    "name": "dbserver1",
    "ts_ms": 1735689600123,
    "db": "inventory",
    "table": "orders",
    "file": "mysql-bin.000003",
    "pos": 1542
  },
  "op": "u",
  "ts_ms": 1735689600240
}
```

---

## 10. Disaster Recovery and Multi-Datacenter Replication

Disaster Recovery (DR) strategies for Kafka balance **RPO** (Recovery Point Objective—maximum acceptable data loss measured in time/records) against **RTO** (Recovery Time Objective—maximum acceptable recovery time) and cross-region network latency:

- **Stretch Cluster (Multi-AZ Synchronous Replication)**: Single logical cluster spanning 3 availability zones in one region with `acks=all`, `min.insync.replicas=2`, and `broker.rack` awareness. Achieves **RPO = 0** (zero data loss on single-AZ outage) and near-instant RTO, but cannot span continents due to high RTT hurting `acks=all` produce latency.
- **Active-Passive DR with MirrorMaker 2 (MM2)**: Primary cluster (`us-east`) serves production traffic while MM2 asynchronously mirrors topics, topic configs, ACLs, and translated consumer offsets to standby DR cluster (`us-west`). Typical **RPO = seconds** (async lag), **RTO = minutes** (DNS/client failover + offset translation).
- **Active-Active Multi-Region**: Both clusters ingest local writes simultaneously and replicate bidirectionally via MM2. **Topic prefixing** (`us-east.orders`, `us-west.orders`) is essential by default (`DefaultReplicationPolicy`) so MM2 never re-replicates mirrored records back to their origin in an infinite loop!

### MirrorMaker 2 Architecture

Introduced in Kafka 2.4 (`connect-mirror-maker.sh`), **MirrorMaker 2** replaces legacy MirrorMaker 1 (`kafka-mirror-maker.sh`, removed in 4.0) by running directly on Kafka Connect:
1. **`MirrorSourceConnector`**: Replicates topic records, partition counts, and topic configurations (`retention.ms`, `cleanup.policy`).
2. **`MirrorCheckpointConnector`**: Emits periodic offset checkpoints mapping source cluster consumer group offsets to their corresponding target cluster offsets (critical because absolute offsets diverge between independent clusters!) and optionally syncs `__consumer_offsets` (`sync.group.offsets.enabled = true`).
3. **`MirrorHeartbeatConnector`**: Emits heartbeat records (`heartbeats`) to verify end-to-end replication health and measure replication lag.

### Production `mm2.properties` (Active-Passive and Active-Active Ready)

```properties
# Cluster aliases
clusters = primary, dr

primary.bootstrap.servers = kafka-east-1:9092,kafka-east-2:9092,kafka-east-3:9092
dr.bootstrap.servers = kafka-west-1:9092,kafka-west-2:9092,kafka-west-3:9092

# Enable unidirectional replication primary -> dr (set dr->primary.enabled = true for active-active)
primary->dr.enabled = true
dr->primary.enabled = false

# Topic and consumer group regex filters
topics = orders.*, payments.*, customers.*
topics.exclude = .*\.internal, .*\.DLT, __.*
groups = order-.*, billing-.*
groups.exclude = console-consumer-.*, connect-.*

# Automatically mirror new topics, configs, ACLs, and translated consumer offsets
refresh.topics.enabled = true
refresh.topics.interval.seconds = 30
sync.topic.configs.enabled = true
sync.topic.acls.enabled = true
sync.group.offsets.enabled = true
sync.group.offsets.interval.seconds = 30
emit.checkpoints.enabled = true
emit.checkpoints.interval.seconds = 30
emit.heartbeats.enabled = true
emit.heartbeats.interval.seconds = 5

# Topic naming: DefaultReplicationPolicy prefixes topics as primary.orders
replication.policy.class = org.apache.kafka.connect.mirror.DefaultReplicationPolicy
replication.factor = 3
tasks.max = 6
```

Launch MirrorMaker 2:

```bash
connect-mirror-maker.sh /etc/kafka/mm2.properties
```

---

## 11. Security (TLS, SASL, and ACLs)

Production Kafka clusters must enforce four security layers: **Encryption in transit (TLS/SSL)**, **Client & Inter-Broker Authentication (SASL or mTLS)**, **Authorization (ACLs)**, and **Network Segmentation**.

### 1. Encryption (TLS/SSL)

Encrypts traffic between clients and brokers and between brokers (`SASL_SSL` or `SSL`), preventing eavesdropping and tampering. Brokers require a PKCS12/JKS keystore holding the broker's private key/certificate and a truststore holding trusted CA certificates (essential for mTLS client cert verification).

### 2. Authentication (SASL Mechanisms and mTLS)

- **`SASL/PLAIN`**: Simple username/password validated via JAAS configuration. **Must never be deployed without SSL (`SASL_SSL`)** because credentials cross the wire in base64 plaintext. Requires broker restart (or dynamic JAAS config) when adding static users.
- **`SASL/SCRAM-SHA-256` / `SCRAM-SHA-512`**: Salted Challenge-Response Authentication Mechanism. Credentials are stored salted and hashed inside KRaft metadata (or ZooKeeper `/config/users`) and managed dynamically without restarting brokers via `kafka-configs.sh`.
- **`SASL/GSSAPI` (Kerberos)**: Enterprise ticket-based SSO integrating with Active Directory / MIT KDC.
- **`SASL/OAUTHBEARER`**: Token-based OIDC/JWT authentication integrating with Keycloak, Okta, or cloud IAM.
- **`mTLS` (`SSL` with `ssl.client.auth=required`)**: Authenticates clients by X.509 certificate Subject Distinguished Name (DN).

### 3. Authorization (ACLs)

Once a client authenticates as a `Principal` (e.g., `User:order-service`), Kafka evaluates **Access Control Lists (ACLs)** before allowing `Read`, `Write`, `Create`, `Delete`, `Describe`, or `Alter` operations on `Topic`, `Group`, `Cluster`, or `TransactionalId` resources.
- In **KRaft mode**, set `authorizer.class.name=org.apache.kafka.metadata.authorizer.StandardAuthorizer`.
- In **ZooKeeper mode**, set `authorizer.class.name=kafka.security.authorizer.AclAuthorizer`.
- Always set `allow.everyone.if.no.acl.found=false` (fail-closed) and define explicit `super.users=User:admin` so cluster operators and inter-broker communication are never locked out.

### Broker Security Configuration (`server.properties`)

```properties
listeners=SASL_SSL://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
advertised.listeners=SASL_SSL://kafka-1.prod.internal:9092
listener.security.protocol.map=CONTROLLER:SASL_SSL,SASL_SSL:SASL_SSL
inter.broker.listener.name=SASL_SSL

# SASL/SCRAM-SHA-512 configuration
sasl.enabled.mechanisms=SCRAM-SHA-512
sasl.mechanism.inter.broker.protocol=SCRAM-SHA-512
sasl.mechanism.controller.protocol=SCRAM-SHA-512

# TLS keystores and truststores
ssl.keystore.location=/etc/kafka/secrets/kafka.broker.keystore.p12
ssl.keystore.password=changeit-keystore
ssl.keystore.type=PKCS12
ssl.key.password=changeit-keystore
ssl.truststore.location=/etc/kafka/secrets/kafka.truststore.p12
ssl.truststore.password=changeit-truststore
ssl.truststore.type=PKCS12
ssl.enabled.protocols=TLSv1.3,TLSv1.2

# KRaft Authorization (use kafka.security.authorizer.AclAuthorizer on ZooKeeper clusters)
authorizer.class.name=org.apache.kafka.metadata.authorizer.StandardAuthorizer
super.users=User:admin;User:kafka-broker
allow.everyone.if.no.acl.found=false
```

### Client Properties (`client-sasl-ssl.properties`)

```properties
security.protocol=SASL_SSL
sasl.mechanism=SCRAM-SHA-512
sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required \
  username="app1" \
  password="StrongApp1Password!";
ssl.truststore.location=/etc/kafka/secrets/kafka.truststore.p12
ssl.truststore.password=changeit-truststore
ssl.truststore.type=PKCS12
```

### Dynamic SCRAM User Provisioning and ACL CLI Commands

```bash
# Create or update a SCRAM-SHA-512 user dynamically without restarting brokers
kafka-configs.sh --bootstrap-server kafka-1.prod.internal:9092 \
  --command-config admin-sasl-ssl.properties \
  --alter --add-config 'SCRAM-SHA-512=[iterations=8192,password=StrongApp1Password!]' \
  --entity-type users --entity-name app1

# Grant User:app1 permission to consume from topic 'orders' AND commit offsets in group 'order-workers'
kafka-acls.sh --bootstrap-server kafka-1.prod.internal:9092 \
  --command-config admin-sasl-ssl.properties \
  --add --allow-principal User:app1 \
  --operation Read --operation Describe \
  --topic orders

kafka-acls.sh --bootstrap-server kafka-1.prod.internal:9092 \
  --command-config admin-sasl-ssl.properties \
  --add --allow-principal User:app1 \
  --operation Read \
  --group order-workers

# Grant User:producer-svc permission to produce to topic 'orders'
kafka-acls.sh --bootstrap-server kafka-1.prod.internal:9092 \
  --command-config admin-sasl-ssl.properties \
  --add --allow-principal User:producer-svc \
  --operation Write --operation Describe \
  --topic orders

# List all ACLs applied to topic 'orders'
kafka-acls.sh --bootstrap-server kafka-1.prod.internal:9092 \
  --command-config admin-sasl-ssl.properties \
  --list --topic orders

# Deny User:untrusted-svc from reading any topic matching prefix 'pii-'
kafka-acls.sh --bootstrap-server kafka-1.prod.internal:9092 \
  --command-config admin-sasl-ssl.properties \
  --add --deny-principal User:untrusted-svc \
  --operation Read --topic pii- --resource-pattern-type prefixed
```
