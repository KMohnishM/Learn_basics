# Module 05: Operations, ILM, and the ELK Stack — Q&A

These 15 interview-style and operational questions reinforce core Elasticsearch production concepts with concrete JSON payloads, REST commands, and troubleshooting procedures.

---

### Q1. Why must Elasticsearch JVM heap never exceed ~31GB even on a 128GB RAM server?

On 64-bit HotSpot JVMs, object references (pointers) normally consume 64 bits (8 bytes). Below roughly 32 GB (specifically ~30.5 GB to 31 GB in practice depending on JVM alignment and garbage collector layout), the JVM enables **Compressed Ordinary Object Pointers (Compressed OOPs)**, packing references into 32-bit offsets shifted by 3 bits (8-byte alignment). Once heap crosses that threshold, Compressed OOPs turns off automatically, doubling every reference from 4 bytes to 8 bytes. A 36 GB or 40 GB heap therefore wastes so much space on enlarged pointers that it holds **fewer Java objects** than a 31 GB heap while hurting CPU cache efficiency and lengthening GC stop-the-world pauses.

Equally important, Elasticsearch relies heavily on **Lucene**, which operates outside the JVM heap using memory-mapped files (`mmap`) and the **OS page cache**. Keeping 50% to 75% of RAM outside the JVM lets the kernel cache hot inverted index segments, FST term dictionaries, doc values, and vector graphs with zero garbage-collection overhead. On a 128 GB host, configuring `-Xms31g -Xmx31g` leaves ~97 GB for the OS page cache and system processes.

Verify Compressed OOPs is active on every node:

```json
GET _nodes/jvm?filter_path=nodes.*.name,nodes.*.jvm.mem.heap_max,nodes.*.jvm.using_compressed_ordinary_object_pointers
```

Expected confirmation: `"using_compressed_ordinary_object_pointers": true`.

---

### Q2. Explain the 5 ILM phases (Hot, Warm, Cold, Frozen, Delete) and when `rollover` triggers.

Index Lifecycle Management (ILM) automates time-series data movement across five sequential phases mapped to node tiers:

1. **Hot**: Actively receives writes and serves frequent queries. Key actions: `rollover`, `set_priority` (high, e.g., `100`), `unfollow`.
2. **Warm**: Read-only; no more writes arrive. Key actions: `readonly`, `allocate` (move to `data_warm`, adjust replicas), `shrink` (fewer primary shards), `forcemerge` (`max_num_segments: 1`), `set_priority` (`50`).
3. **Cold**: Infrequently queried archival tier on cheaper disk or snapshot-backed storage. Key actions: `allocate` (`data_cold`, often lowering replicas if backed by snapshots), `searchable_snapshot` (full mount), `set_priority` (`0`).
4. **Frozen**: Rarely queried long-term archive stored in object storage (S3, GCS, Azure). Key actions: `searchable_snapshot` (partial mount caching hot byte ranges locally). Requires Enterprise license / Elastic Cloud.
5. **Delete**: Removes expired indices or mounted searchable snapshots using `delete`, optionally guarded by `wait_for_snapshot`.

`rollover` triggers inside the **Hot** phase whenever **any single condition** matches (logical OR), evaluated periodically by `indices.lifecycle.poll_interval` (default `10m`):

```json
"rollover": {
  "max_primary_shard_size": "50gb",
  "max_age": "1d",
  "max_docs": 100000000
}
```

Always prefer `max_primary_shard_size` over `max_size` so target shard sizing stays predictable regardless of `number_of_shards`. Also note that for phases **after** Hot (`warm`, `cold`, `frozen`, `delete`), `min_age` starts counting from **rollover time**, not index creation time.

---

### Q3. What is a Data Stream in Elasticsearch and why is it better than manual daily indices (`logs-2026.12.25`)?

A **Data Stream** is a first-class Elasticsearch abstraction for **append-only** time-series data (logs, metrics, traces, security events). Clients write to and read from one logical name (`logs-app-prod`), while Elasticsearch transparently manages hidden rolling backing indices (`.ds-logs-app-prod-2026.12.25-000001`, `-000002`, etc.) underneath.

Manual daily indices (`logs-2026.12.25`) create severe operational problems: quiet weekends yield hundreds of tiny megabyte-sized shards that bloat JVM heap, while outage spikes create 300 GB+ shards that are slow to recover or relocate. External cron scripts deleting old indices also introduce drift and accidental data loss. Classic rollover aliases solved size-based rotation but forced users to manually bootstrap `-000001` indices and track `is_write_index: true`.

Data Streams fix all of those issues:

- No manual bootstrap index or `index.lifecycle.rollover_alias` configuration is required.
- ILM rolls backing indices strictly by `max_primary_shard_size` and/or `max_age` while keeping writes directed to the newest backing index automatically.
- Enforces `@timestamp` presence and `op_type: "create"`, avoiding expensive update lookups on append-only ingestion.

```json
PUT _index_template/logs_template
{
  "index_patterns": ["logs-*"],
  "data_stream": {},
  "composed_of": ["logs_settings", "logs_mappings"]
}

POST logs-app-prod/_doc
{
  "@timestamp": "2026-12-25T05:30:00Z",
  "message": "order accepted"
}
```

---

### Q4. What is the difference between Green, Yellow, and Red cluster health status?

Elasticsearch reports overall shard allocation health across three colors via `GET _cat/health?v` or `GET _cluster/health`:

- **Green**: Every primary shard and every replica shard in the cluster is allocated and `STARTED`. Both data availability and configured fault tolerance are intact.
- **Yellow**: Every **primary** shard is allocated and serving reads/writes, but at least one **replica** shard is `UNASSIGNED`. Data is 100% accessible right now, but losing another node could result in downtime or data loss. This is very common on **single-node** dev clusters because Elasticsearch refuses to place a replica on the same node as its primary.
- **Red**: At least one **primary** shard is `UNASSIGNED`. Queries and writes touching affected indices return partial results (`_shards.failed > 0`) or fail completely. Treat Red as an active outage.

Quick inspection commands:

```text
GET _cat/health?v
GET _cat/indices?v&health=red
GET _cat/shards?v&h=index,shard,prirep,state,unassigned.reason
```

To clear Yellow on a single-node local test cluster (never in multi-node production):

```json
PUT my_dev_index/_settings
{
  "index": { "number_of_replicas": 0 }
}
```

---

### Q5. An index went read-only with `FORBIDDEN/12/index read-only / allow delete (api)` — why did this happen and how do you fix it?

This error means a node hosting shards of that index crossed the **flood-stage disk watermark** (`cluster.routing.allocation.disk.watermark.flood_stage`, default **95%** disk used). To prevent completely filling the disk and corrupting Lucene commits, Elasticsearch automatically sets `index.blocks.read_only_allow_delete: true` on affected indices. Writes and updates fail, while `DELETE` requests remain permitted specifically so operators can reclaim disk space.

Follow this exact recovery order:

1. Check node disk utilization:
   ```text
   GET _cat/allocation?v&s=disk.percent:desc
   ```
2. **Free disk space first** (delete expired indices, drop surplus replicas, or expand disk storage). Find top consumers with:
   ```text
   GET _cat/indices?v&s=store.size:desc
   ```
3. Once disk usage falls below the `high` watermark (**90%** by default), modern Elasticsearch (7.4+ / 8.x) automatically clears the block. If the index remains locked or you want to confirm/clear manually after freeing space:
   ```json
   PUT logs-app-prod/_settings
   {
     "index.blocks.read_only_allow_delete": null
   }
   ```
4. Never fix this permanently by disabling disk watermarks — running a node to 100% disk causes shard corruption and crashes.

---

### Q6. How do you diagnose why a shard is `UNASSIGNED` (`_cluster/allocation/explain`)?

Start by listing unassigned shards and their short reason code:

```text
GET _cat/shards?v&h=index,shard,prirep,state,unassigned.reason&s=state:desc
```

Then ask the master node for the full per-node eligibility breakdown using `_cluster/allocation/explain`. With no request body, it picks the first unassigned shard automatically; for a specific shard, pass its identity:

```json
GET _cluster/allocation/explain
{
  "index": "logs-app-prod-000014",
  "shard": 0,
  "primary": false
}
```

Key fields to read in the response:

- `unassigned_info.reason` and `details`: tells you why it became unassigned (e.g., `NODE_LEFT`, `ALLOCATION_FAILED`, `INDEX_CREATED`).
- `can_allocate`: `"no"` or `"yes"` (or `"throttled"`).
- `node_allocation_decisions[]`: lists each node with `"deciders"` explaining the exact rejection (`disk_threshold`, `same_shard`, `filter`, `max_retry`, `throttling`).

If the root cause was transient (for example, disk full now resolved) and the shard hit its max retry cap (`ALLOCATION_FAILED`), trigger re-allocation with:

```json
POST _cluster/reroute?retry_failed=true
```

---

### Q7. What are the dangers of oversharding (too many tiny shards) in an Elasticsearch cluster?

Every shard in Elasticsearch is a complete standalone Lucene index with its own segment metadata, FST term dictionary structures loaded in heap, write buffers, translog files, and open file descriptors. Creating thousands of tiny shards (for example, 100 MB daily indices with 5 primaries each) causes severe operational degradation:

- **Heap exhaustion**: Fixed per-shard overhead accumulates rapidly even when indices receive almost no traffic, pushing GC pressure up and leaving less room for aggregations and query execution.
- **Query fan-out latency**: Searching across 100 tiny shards consumes 100 task slots in the `search` thread pool instead of 2 or 3, increasing queue contention and HTTP 429 rejections, plus extra scatter-gather merging on coordinating nodes.
- **Master node instability**: The cluster state JSON must track every shard's routing table and allocation state. Massive shard counts slow down mapping updates, failovers, and restarts.
- **Worse disk compression**: Small segments have fewer repeated terms and values to compress effectively.

Follow the sizing rules of thumb: target **10 GB to 50 GB per shard**, and keep **<= 20 shards per GB of JVM heap** on each data node (e.g., <= ~600 total shards on a 30 GB heap node). Inspect shard density per node:

```text
GET _cat/nodes?v&h=name,heap.max,heap.percent,shards
GET _cat/shards?v&h=index,shard,prirep,store&s=store:asc
```

Fix oversharding with ILM `rollover` + `shrink` or `_reindex` into fewer primaries.

---

### Q8. How do you optimize Elasticsearch for a massive one-time bulk reindex or backfill?

Default settings optimize for near-real-time search visibility and instant replication, which slows multi-million-document backfills drastically. For a one-time backfill into a new target index, apply these temporary optimizations:

```json
PUT target_backfill_v2
{
  "settings": {
    "number_of_shards": 6,
    "number_of_replicas": 0,
    "refresh_interval": "-1",
    "codec": "best_compression"
  }
}
```

Combine those settings with client-side best practices:

- **Auto-generated IDs**: Omit `_id` whenever custom IDs are unnecessary so Elasticsearch skips Lucene existence/version lookups per document and performs pure append writes.
- **Bulk sizing**: Send `_bulk` requests sized roughly **5 MB to 15 MB** (typically 1,000 - 5,000 documents) across multiple concurrent worker threads until CPU or disk I/O saturates. Inspect per-item `errors` in the bulk JSON response and retry `429` items with exponential backoff.
- **Disable refresh & replicas**: `refresh_interval: "-1"` stops segment creation every second; `number_of_replicas: 0` avoids duplicating indexing CPU and network traffic. (Optionally set `index.translog.durability: "async"` only if the source can be replayed after a crash.)

Once ingestion completes, **restore normal production settings** and force a refresh (and consider `_forcemerge` if static):

```json
PUT target_backfill_v2/_settings
{
  "index": {
    "refresh_interval": "1s",
    "number_of_replicas": 1
  }
}
POST target_backfill_v2/_refresh
```

---

### Q9. Compare Logstash vs Filebeat/Elastic Agent vs Elasticsearch Ingest Pipelines.

These three tools complement each other across the ingestion pipeline rather than serving identical purposes:

| Dimension | Filebeat / Elastic Agent | Elasticsearch Ingest Pipelines | Logstash |
| --- | --- | --- | --- |
| Primary role | Lightweight edge shipper collecting logs/metrics/events | Pre-indexing transforms running inside ES `ingest` nodes | Standalone JVM ETL engine for heavy routing & transformation |
| Resource cost | Very low CPU/RAM footprint on source hosts | Uses ES cluster CPU/RAM (isolate on dedicated `ingest` nodes) | Requires separate JVM cluster/instances to run and monitor |
| Inputs / Outputs | Mostly local files/OS/containers -> ES, Logstash, or Kafka | Only documents already entering ES | Many inputs (JDBC, Kafka, syslog, S3) and multiple sinks (ES + S3 + SIEM) |
| Buffering | Lightweight in-memory/file spooling | Relies on caller for retries/backpressure | Disk-backed **Persistent Queues** and Dead Letter Queues (DLQ) |
| Transform power | Basic parsing/dropping/metadata | Stateless `grok`, `dissect`, `date`, `geoip`, `enrich`, Painless | Complex stateful filters (`aggregate`, multiline, Ruby, external lookups) |

**Decision guideline**: Prefer **Elastic Agent / Filebeat -> Elasticsearch Ingest Pipeline** by default for simplicity and lower cost when Elasticsearch is the sole destination and parsing is stateless. Add **Logstash** when you need multi-destination fan-out, non-HTTP legacy inputs (syslog/JDBC), durable disk buffering independent of Elasticsearch, or heavy stateful transforms.

Minimal Filebeat-to-Elasticsearch Ingest Pipeline snippet vs Logstash output routing:

```yaml
# filebeat.yml (ship directly to ES ingest pipeline)
output.elasticsearch:
  hosts: ["https://es-01:9200"]
  pipeline: "parse_logs"
```

```text
# Equivalent Logstash config when fanning out to multiple sinks
output {
  elasticsearch { hosts => ["https://es-01:9200"] data_stream => "true" }
  s3 { bucket => "company-raw-logs-archive" region => "us-east-1" }
}
```

---

### Q10. How do Elasticsearch snapshots work (incremental at segment level) and why is copying the `data/` directory unsafe?

Elasticsearch snapshots are **incremental at the Lucene segment file level**. When a snapshot starts, Elasticsearch records the current cluster metadata (if `include_global_state: true`) and identifies every immutable flushed segment file backing each shard. On the first snapshot, all segment files are uploaded to the registered repository (S3, GCS, Azure, or shared `path.repo` filesystem). On every subsequent snapshot, Elasticsearch skips every segment file already present in the repository and uploads **only newly flushed segments** plus fresh metadata. When an old snapshot is deleted, shared segments referenced by newer snapshots stay untouched; only unreferenced segments are garbage-collected.

Copying `/var/lib/elasticsearch/data` directly with `tar`, `rsync`, or VM snapshots of running nodes is **unsafe** because:

- Lucene segments and translogs are actively updated across shards; unsynchronized copies produce mismatched `segments_N` commits and corrupt checksums.
- Shard state and cluster metadata span multiple nodes and master consensus; copying one node at a time leaves the cluster logically inconsistent.
- Elasticsearch does not support restoring from raw `data/` backups across versions or node counts reliably.

Always configure a verified snapshot repository and schedule snapshots via SLM:

```json
PUT _snapshot/my_repo/snap_1?wait_for_completion=true
{
  "indices": "orders-*",
  "ignore_unavailable": true
}
POST _snapshot/my_repo/_verify
```

---

### Q11. What do Elasticsearch Circuit Breakers do and what triggers `CircuitBreakingException`?

Circuit breakers act as memory safety fuses that estimate how much JVM heap an operation will consume **before** allocating it. If the estimated memory would exceed a configured fraction of JVM heap, Elasticsearch rejects just that request with HTTP `429` (`CircuitBreakingException: [parent] Data too large`) instead of allowing an `OutOfMemoryError` to crash the entire node and trigger cluster-wide shard reallocation.

Key breakers and defaults:

- **`indices.breaker.total.limit` (`95%`)**: Parent breaker checking **real JVM heap usage** (when `use_real_memory: true`) across all breakers combined.
- **`indices.breaker.fielddata.limit` (`40%`)**: Trips when sorting/aggregating on analyzed `text` fields with `fielddata: true` consumes too much heap.
- **`indices.breaker.request.limit` (`60%`)**: Trips on oversized per-request structures like high-cardinality nested `terms` aggregations or large script allocations.
- **`network.breaker.inflight_requests.limit` (`100%`)**: Guards against too many giant concurrent HTTP payloads (e.g., 100 MB `_bulk` calls).

Inspect which breaker tripped and how many times:

```json
GET _nodes/stats/breaker?human
```

Resolve the root cause rather than raising limits to `99%`: replace `fielddata` with `keyword` subfields, paginate large aggregations with `composite`, reduce `_bulk` request sizes to 5-15 MB, lower shard count, or scale heap/nodes.

---

### Q12. Explain the difference between `_index_template` and `_component_template`.

In Elasticsearch's composable template system (introduced in 7.8+), templates are split into two layers to eliminate duplicated JSON across dozens of index patterns:

- **Component Template (`_component_template`)**: A reusable building block that defines a partial fragment of `settings`, `mappings`, or `aliases`. It does **not** match any index on its own and cannot define `index_patterns`, `priority`, or `data_stream`.
- **Composable Index Template (`_index_template`)**: The active matching rule that declares `index_patterns`, `priority` (highest wins on overlap), optional `data_stream: {}`, and an ordered `composed_of` array referencing one or more component templates. If the same key exists in multiple components, later entries override earlier ones, and the template's own inline `template` block overrides all components.

```json
PUT _component_template/shared_ilm_settings
{
  "template": {
    "settings": { "index.lifecycle.name": "logs_policy", "index.codec": "best_compression" }
  }
}

PUT _index_template/service_a_logs
{
  "index_patterns": ["logs-service-a-*"],
  "data_stream": {},
  "composed_of": ["shared_ilm_settings", "logs_mappings"],
  "priority": 200
}
```

Use `GET _index_template/service_a_logs/_simulate` (or `POST _index_template/_simulate_index/logs-service-a-prod`) to preview the final merged settings and mappings before ingesting live data.

---

### Q13. How do `forcemerge` (`max_num_segments: 1`) and `shrink` save disk and memory on Warm/Cold indices?

Once an index rolls over and becomes read-only in the Warm phase, optimizing its physical layout yields significant savings without sacrificing search capability:

- **`shrink`** reduces the number of primary shards (target must be a factor of the original count, e.g., 6 -> 2 -> 1). Fewer shards immediately eliminate duplicate Lucene instance overhead in JVM heap, reduce open file descriptors, reduce master cluster-state size, and reduce scatter-gather query overhead across nodes.
- **`forcemerge` (`max_num_segments: 1`)** merges all immutable Lucene segments inside each shard into **one single segment**. Because updates and deletes only mark old documents as deleted in a tombstone bitmap (`.del`), `forcemerge` physically **expunges deleted documents**, dramatically reclaiming disk space. Merging also consolidates per-segment FST term indexes, norms, and doc values, reducing heap usage and improving compression ratios and sequential read speed.

Example Warm-phase ILM actions (note `readonly` precedes `shrink` and `forcemerge`):

```json
"warm": {
  "min_age": "2d",
  "actions": {
    "readonly": {},
    "shrink": { "number_of_shards": 1 },
    "forcemerge": { "max_num_segments": 1 }
  }
}
```

Manual execution is identical (`POST my_ro_index/_forcemerge?max_num_segments=1`). Never run `forcemerge` on actively written Hot indices because writes negate the single-segment state immediately and trigger expensive cascading merges.

---

### Q14. What causes `EsRejectedExecutionException` (HTTP 429) and how do you resolve it?

Elasticsearch uses bounded thread pools with fixed queues to isolate workloads (defaults: `write` queue size `10000`; `search` queue size `1000`). When incoming writes or searches arrive faster than data nodes can process them (CPU saturation, slow disk I/O, long GC pauses, skewed shards, or excessive concurrency), the queue fills and Elasticsearch sheds load immediately by returning `EsRejectedExecutionException` (HTTP `429 Too Many Requests`).

Note a crucial bulk-API gotcha: `_bulk` can return an outer HTTP `200 OK` while individual items inside `items[]` fail with `"status": 429`. Clients must always check `"errors": true` and inspect item-level status codes.

Diagnosis steps:

```text
# Run twice, 15 seconds apart, to check if rejected counter is actively climbing
GET _cat/thread_pool/write,search?v&h=node_name,name,active,queue,rejected,completed
GET _cat/nodes?v&h=name,cpu,load_1m,heap.percent,shards
```

Resolution steps:

1. Do **not** blindly enlarge thread-pool queues — huge queues mask saturation and trigger OOM crashes.
2. Add **exponential backoff with jitter** in client retry logic on HTTP 429 and bulk item `429`.
3. Optimize writes (`refresh_interval: "30s"`, 5-15 MB bulk batches, auto-generated IDs) or queries (eliminate expensive wildcards/deep aggregations, scale read replicas).
4. Rebalance skewed shards or add more data nodes if CPU/disk remains sustained above capacity.

---

### Q15. How do you safely test an Ingest Pipeline before attaching it to live traffic?

Use the `_simulate` endpoint, which runs documents through the exact processor chain purely **in memory** without creating indices, writing shards, or affecting production data streams. Pass `?verbose=true` to inspect how every processor mutates the document step by step, making it easy to pinpoint which `grok`, `date`, or `script` step dropped or misparsed a field.

You can validate an **already saved** pipeline (`POST _ingest/pipeline/parse_logs/_simulate?verbose=true`), or better yet, validate a **candidate JSON definition inline** in CI/CD before overwriting the live pipeline:

```json
POST _ingest/pipeline/_simulate?verbose=true
{
  "pipeline": {
    "processors": [
      {
        "grok": {
          "field": "message",
          "patterns": ["^%{LOGLEVEL:log.level} %{GREEDYDATA:msg}$"]
        }
      },
      { "lowercase": { "field": "log.level" } }
    ],
    "on_failure": [
      { "set": { "field": "tags", "value": ["ingest_failure"] } }
    ]
  },
  "docs": [
    { "_source": { "message": "ERROR Disk threshold exceeded" } },
    { "_source": { "message": "malformed input line" } }
  ]
}
```

Always include at least one malformed sample document in your test cases to verify that your `on_failure` handler captures `_ingest.on_failure_message` and tags/reroutes failures cleanly instead of silently rejecting production logs.
