# Module 2: Producers Cheatsheet

## Key Producer Configurations

| Configuration | Default | What It Controls | Production Recommendation |
|---|---|---|---|
| `bootstrap.servers` | None | Initial broker host:port list for metadata discovery. | List 3+ brokers across distinct AZs (`b1:9092,b2:9092,b3:9092`). |
| `acks` | `all` (v3.0+) | Replica durability wait (`0`, `1`, `all`/`-1`). | `all` (paired with topic `min.insync.replicas=2`). |
| `enable.idempotence` | `true` (v3.0+) | PID + sequence deduplication per partition/session. | `true` (prevents retry duplicates and preserves ordering). |
| `max.in.flight.requests.per.connection` | `5` | Concurrent unacked batches per broker socket. | `5` (safe with idempotence; use `1` if idempotence is `false`). |
| `retries` | `2147483647` | Max retry attempts for transient retriable errors. | Keep `MAX_INT`; bound failures via `delivery.timeout.ms`. |
| `delivery.timeout.ms` | `120000` (120 s) | End-to-end budget (`linger.ms` + requests + backoffs). | `120000` (must be `>= linger.ms + request.timeout.ms`). |
| `batch.size` | `16384` (16 KB) | Max byte capacity per `ProducerBatch` in `BufferPool`. | `65536` (64 KB) or `131072` (128 KB) above p95 record size. |
| `linger.ms` | `0` | Max ms to wait filling a batch before `Sender` ships it. | `5`–`20` ms for high throughput and better compression. |
| `compression.type` | `none` | Batch payload codec (`none`, `lz4`, `snappy`, `zstd`, `gzip`). | `lz4` (lowest latency) or `zstd` (best ratio/disk savings). |
| `buffer.memory` | `33554432` (32 MB) | Total RAM reserved in `RecordAccumulator`. | `33554432`–`67108864` (alert if `buffer-available-bytes -> 0`). |
| `max.block.ms` | `60000` (60 s) | Max block time in `send()` on full buffer or missing metadata. | `5000`–`15000` ms in latency-sensitive API services. |

## Acknowledgement Modes (`acks`) Comparison

| Mode | Guarantees | Throughput | Latency | Failure Trade-off |
|---|---|---|---|---|
| **`acks=0`** | Fire-and-forget (none). | Highest | Lowest | Drops packets/errors silently; `offset = -1`; no retries. |
| **`acks=1`** | Leader wrote to local page cache. | High | Low | **Loses data** if leader crashes before followers pull batch. |
| **`acks=all`** | Leader + **all alive ISRs** persisted batch. | Moderate-High | Higher (+1 ISR RTT) | **Zero committed loss** when `min.insync.replicas >= 2` (`RF=3`). |

## Compression Types Comparison

| Codec | Ratio | CPU Cost | Speed | Recommended Use Case |
|---|---|---|---|---|
| `none` | 1.0x | Lowest | Instant | Pre-compressed binary payloads (images, Parquet, encrypted data). |
| `lz4` | ~2–3x | Very low | Fastest | Low-latency transactional microservices where CPU is tight. |
| `snappy` | ~2x | Low | Fast | Legacy Hadoop ecosystems; mostly superseded by `lz4`/`zstd`. |
| `zstd` | ~3–5x | Moderate | Fast decompress | **Default production pick** for JSON/Avro/logs (best bandwidth/disk savings). |
| `gzip` | ~3–4x | Highest | Slowest | Avoid in high-throughput services due to heavy CPU overhead. |

## Java Producer Quick-Reference Snippet (`kafka-clients:3.7.0`)

```java
Properties props = new Properties();
props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
props.put(ProducerConfig.ACKS_CONFIG, "all");
props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
props.put(ProducerConfig.COMPRESSION_TYPE_CONFIG, "zstd");
props.put(ProducerConfig.BATCH_SIZE_CONFIG, 65_536);
props.put(ProducerConfig.LINGER_MS_CONFIG, 10);

try (KafkaProducer<String, String> producer = new KafkaProducer<>(props)) {
    ProducerRecord<String, String> record = new ProducerRecord<>("orders.events", "cust-1", "{\"ok\":true}");
    producer.send(record, (meta, ex) -> {
        if (ex != null) ex.printStackTrace();
        else System.out.printf("partition=%d offset=%d%n", meta.partition(), meta.offset());
    });
    producer.flush();
}
```

## Python Producer Quick-Reference Snippet (`confluent-kafka==2.6.0`)

```python
import json
from confluent_kafka import Producer

producer = Producer({
    "bootstrap.servers": "localhost:9092",
    "acks": "all",
    "enable.idempotence": True,
    "compression.type": "zstd",
    "batch.size": 65536,
    "linger.ms": 10,
})

def on_delivery(err, msg):
    if err:
        print(f"Delivery failed: {err}")
    else:
        print(f"Delivered {msg.topic()}[{msg.partition()}]@{msg.offset()}")

producer.produce(
    topic="orders.events",
    key=b"cust-1",
    value=json.dumps({"orderId": "ord-1", "amount": 49.90}).encode("utf-8"),
    on_delivery=on_delivery,
)
producer.poll(0)
producer.flush(timeout=10.0)
```
