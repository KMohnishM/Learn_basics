# Module 01: Architecture and Inverted Index — Q&A

---

### Q1. What is an inverted index and how does Lucene structure the term dictionary and postings list?

An inverted index reverses the mapping of a traditional row-oriented forward index. Instead of storing `doc_id -> [words]`, it stores `term -> [sorted doc_ids containing term]`, enabling direct lookup and set intersection without scanning every document in the shard.

Inside each Lucene segment, the inverted index splits into three tightly coupled files:

1. **Term Index (`.tip`)**: A compact Finite State Transducer (FST) held in memory that maps term prefixes to byte offsets inside the on-disk dictionary.
2. **Term Dictionary (`.tim`)**: All unique terms sorted lexicographically, storing document frequency (`df`), total term frequency (`ttf`), and file pointers into the postings files.
3. **Postings Lists (`.doc`, `.pos`, `.pay`)**: Sorted, delta-encoded, bit-packed lists of segment-local integer document IDs, term frequencies (for BM25), token positions (for phrase/proximity queries), and optional character offsets (for fast highlighting).

```json
POST /_search
{
  "query": {
    "match_phrase": {
      "body": {
        "query": "distributed search",
        "slop": 1
      }
    }
  }
}
```

In the query above, Lucene looks up `distributed` and `search` via the FST -> `.tim` pointer, intersects their `.doc` postings lists, and verifies using `.pos` that the position difference is `<= 1` (plus `1` for slop). Without positional postings, phrase queries would have to re-parse raw text from disk.

---

### Q2. Why are Lucene segments immutable, and how do deletes and updates work under the hood?

A Lucene shard consists of multiple self-contained, immutable segments. Once a segment is written, its `.tim`, `.doc`, and `.pos` files are never modified in place. This unlocks five core properties: lock-free concurrent reads (readers never contend with writers), maximum OS page cache efficiency (no dirty cache invalidation), predictable per-segment caches (FST, filter bitsets, `doc_values`), zero disk fragmentation, and high bit-packing compression because all values are known before encoding.

Because segments cannot be edited, deletes and updates rely on indirection:

- **Delete**: Lucene flips the document's bit to `0` in a lightweight per-segment live-docs tombstone file (`.liv`). Old postings remain physically on disk and are simply skipped during query evaluation until a background segment merge rewrites the segment without dead documents.
- **Update**: An update is an atomic **delete + insert**. Elasticsearch reads `_source`, merges the changes, tombstones the old doc ID in `.liv`, and indexes a brand-new full document into the active in-memory buffer.

```bash
# Inspect live docs vs deleted tombstone counts across segments
curl -s "http://localhost:9200/_cat/segments/products?v"
```

```text
index    shard prirep ip        segment generation docs.count docs.deleted size
products 0     p      127.0.0.1 _3      3          120        18           24.5kb
```

Notice `docs.deleted = 18`: those 18 documents still occupy disk space and slow down scanning slightly until background merging compacts `_3` into a newer segment.

---

### Q3. Explain the difference between `refresh` and `flush` in Elasticsearch, and what role the `translog` plays.

`refresh` controls **search visibility**, while `flush` controls **durable disk persistence** (Lucene commit). Confusing the two is a common source of performance mistakes and data-loss misunderstandings.

- **`refresh`** (default every `1s`): Empties the in-memory indexing buffer into a brand-new immutable Lucene segment written to the **OS filesystem page cache**. It skips `fsync()` because `fsync` is slow. The moment `refresh` finishes, the segment is open to `_search` queries, even though it is not yet durably committed to physical storage.
- **`translog`** (transaction log): An append-only write-ahead log (WAL) stored on disk. By default (`index.translog.durability: request`), every write is appended and `fsync`ed to the translog before Elasticsearch returns `200`/`201`. If the JVM crashes after a write but before a `flush`, Elasticsearch replays the translog on restart so zero acknowledged writes are lost.
- **`flush`** (triggered when translog reaches `512mb` or explicitly): Executes a refresh, calls `fsync()` on all un-committed segment files, writes a new Lucene commit point (`segments_N`), and truncates the old translog file because its data is now safely durable inside Lucene segments.

```bash
# Inspect current refresh, flush, and translog counters
curl -s "http://localhost:9200/products/_stats/refresh,flush,translog?pretty"

# Force a durable flush manually (rarely needed in normal operation)
curl -X POST "http://localhost:9200/products/_flush"
```

Note that `index.translog.durability` defaults to `request` (fsync on every write), guaranteeing zero loss on abrupt node crashes. Changing it to `async` (with `sync_interval: 5s`) boosts bulk throughput at the risk of losing up to 5 seconds of acknowledged writes on sudden power loss.

For bulk ingestion pipelines, temporarily raising `refresh_interval` (e.g., `30s` or `-1`) reduces refresh overhead dramatically while keeping durability intact via the translog. Remember to restore `refresh_interval: "1s"` once ingestion finishes.

---

### Q4. Why is Elasticsearch called "Near Real-Time" (NRT) and how do you force immediate visibility when testing?

Elasticsearch is called **Near Real-Time (NRT)** because newly indexed documents are not instantaneously visible to `_search` queries. Between the moment `PUT /index/_doc/1` returns `201 Created` and the next scheduled `refresh` (default `1s`), the document sits in the in-memory indexing buffer and the translog — not yet in a searchable Lucene segment. (By contrast, direct `GET /index/_doc/1` checks the translog first and **is** strictly real-time.)

In integration tests or synchronous CLI scripts, you have three options to make a write immediately searchable:

```bash
# Option 1 (Preferred in tests): refresh=wait_for blocks until the next scheduled
# refresh completes, without forcing extra tiny segments.
curl -X PUT "http://localhost:9200/orders/_doc/101?refresh=wait_for" \
  -H "Content-Type: application/json" \
  -d '{"status": "paid", "total": 99.00}'

# Option 2: Force an immediate refresh on this single write (creates tiny segment!)
curl -X PUT "http://localhost:9200/orders/_doc/102?refresh=true" \
  -H "Content-Type: application/json" \
  -d '{"status": "shipped", "total": 45.00}'

# Option 3: Refresh the entire index after batch setup
curl -X POST "http://localhost:9200/orders/_refresh"
```

Avoid passing `?refresh=true` on every production write: refreshing per request destroys batching, produces thousands of tiny 1-doc segments, spikes CPU/merge I/O, and can stall the cluster. Prefer `?refresh=wait_for` only for rare user-facing "read-your-own-write" actions.

---

### Q5. How does Elasticsearch route a document to a primary shard, and why can't you easily change `number_of_primary_shards` later?

When a document is indexed, updated, deleted, or fetched by ID, the coordinating node calculates the target primary shard deterministically using:

```text
shard_num = hash(_routing) % number_of_primary_shards
```

By default, `_routing` equals the document's `_id`, and `hash()` uses **Murmur3Hash3** (32-bit hash). For indices eligible to be split later, Elasticsearch internally uses `Math.floorMod(hash(_routing), number_of_routing_shards) / routing_factor`, which preserves power-of-two sub-ranges while behaving identically for routing lookups.

You cannot simply update `number_of_primary_shards` on an existing index because changing the modulus breaks document location mapping. For instance, suppose `hash("doc-7")` evaluates to `13`:

- With `3` primaries: `13 % 3 = 1` (stored on Shard 1).
- If changed to `5` primaries: `13 % 5 = 3` (lookups go to Shard 3).

Subsequent `GET /idx/_doc/doc-7` calls would return `404 Not Found` even though the document still exists on Shard 1, and re-indexing `"doc-7"` would silently create a **duplicate** document on Shard 3.

```bash
# To test how custom routing collocates related documents (e.g., per tenant)
curl -X PUT "http://localhost:9200/orders/_doc/ord-99?routing=tenant_42" \
  -H "Content-Type: application/json" \
  -d '{"tenant_id": "tenant_42", "amount": 250}'

# Always pass the same routing key on reads to hit only one shard
curl -s "http://localhost:9200/orders/_search?routing=tenant_42"
```

To change shard count safely later, create a new index and use `_reindex` (with an alias swap), `_split`, or `_shrink`.

---

### Q6. Explain the two-phase distributed search execution (Query Phase vs Fetch Phase).

Because a `_search` query can match documents residing on any shard in the index, Elasticsearch broadcasts the request to one copy of every shard (primary or replica) using a two-phase scatter-gather protocol called **Query Then Fetch**:

1. **Query Phase (Scatter-Gather of IDs and scores only)**:
   - The coordinating node forwards the query to every target shard.
   - Each shard executes the query locally against its Lucene segments and places the top `from + size` matching `(doc_id, _score / sort_values)` pairs into a local priority queue.
   - Each shard sends only that tiny priority queue back to the coordinating node — **never** full `_source` documents.
   - The coordinating node merges all shard queues into a global sorted queue and selects the final `size` winners.
2. **Fetch Phase (Targeted `_source` retrieval)**:
   - The coordinating node sends multi-GET requests **only** to the specific shards holding the winning doc IDs.
   - Those shards read `_source` from disk/page cache, apply `_source` filtering or highlighting, and return the JSON documents.
   - The coordinating node assembles the final HTTP JSON response.

```json
POST /products/_search?search_type=query_then_fetch
{
  "from": 0,
  "size": 10,
  "query": {
    "match": { "name": "mechanical keyboard" }
  }
}
```

Separating Query and Fetch saves enormous network overhead — e.g., when querying 20 shards for the top 10 hits of 50 KB documents, only 10 full documents cross the wire instead of 200. Use `?search_type=dfs_query_then_fetch` if small shard counts skew BM25 IDF statistics.

---

### Q7. What is the difference between `PUT /idx/_doc/1` and `POST /idx/_doc`? What about `op_type=create`?

These endpoints differ in **ID generation**, **HTTP idempotency**, and **overwrite behavior**:

- **`PUT /idx/_doc/1`**: Client supplies the explicit `_id` (`1`). It is an **upsert/replace** operation: if doc `1` does not exist, it creates it (`201 Created`, `result: "created"`); if doc `1` already exists, it completely replaces `_source` and increments `_version` (`200 OK`, `result: "updated"`).
- **`POST /idx/_doc`**: Server auto-generates a globally unique, 20-character base64 FlakeID optimized for Lucene indexing speed (because auto-generated IDs avoid checking existing segments for duplicates before inserting). Every `POST` creates a new document and is **not idempotent**.
- **`PUT /idx/_create/1` (alias for `PUT /idx/_doc/1?op_type=create`)**: Enforces **insert-only** semantics. If document `1` already exists, Elasticsearch aborts with HTTP `409 Conflict` (`version_conflict_engine_exception`) instead of overwriting.

```bash
# Upsert (creates or completely overwrites doc 1)
curl -X PUT "http://localhost:9200/users/_doc/1" \
  -H "Content-Type: application/json" -d '{"name": "Alice"}'

# Auto-generated ID (fastest for append-only logs/events)
curl -X POST "http://localhost:9200/events/_doc" \
  -H "Content-Type: application/json" -d '{"msg": "login success"}'

# Insert-only: returns 409 Conflict if doc 1 already exists
curl -X PUT "http://localhost:9200/users/_doc/1?op_type=create" \
  -H "Content-Type: application/json" -d '{"name": "Bob"}'
```

When indexing high-volume append-only telemetry with no business primary key, prefer `POST` (auto-ID) or `_create` inside `_bulk` for significantly higher indexing throughput.

---

### Q8. How does Optimistic Concurrency Control (`_seq_no` and `_primary_term`) prevent lost updates?

Elasticsearch exposes no distributed row-level locks across HTTP calls. Without concurrency control, two workers reading a document, modifying different fields locally, and writing it back will trigger a **lost update**: the slower writer silently erases the faster writer's changes.

Every write operation on a shard is stamped with two monotonically increasing integers:

- **`_seq_no`**: Unique sequence number per shard, incremented by `1` on every index, update, or delete.
- **`_primary_term`**: Incremented whenever a new primary shard is elected (acting as a fencing token across failovers).

When you read a document, capture both values and pass them back as `if_seq_no` and `if_primary_term`. The primary shard atomically checks whether the document's stored pair still matches before applying the write:

```bash
# 1. Read returns: {"_seq_no": 4, "_primary_term": 1, "_source": {"stock": 10}}
curl -s "http://localhost:9200/products/_doc/42"

# 2. Conditional write succeeds only if doc 42 is still at (4, 1)
curl -X PUT "http://localhost:9200/products/_doc/42?if_seq_no=4&if_primary_term=1" \
  -H "Content-Type: application/json" \
  -d '{"stock": 9}'

# 3. Stale concurrent writer gets HTTP 409 Conflict
#    reason: "required seqNo [4], primary term [1]. current document has seqNo [5]"
```

For partial updates (`POST /idx/_update/42?retry_on_conflict=3`), Elasticsearch runs this check-and-retry loop internally on the primary shard for up to 3 attempts, reducing client-side error handling.

---

### Q9. Why is Elasticsearch not recommended as a primary system-of-record database?

Elasticsearch is designed as a **search and analytics engine**, not an ACID transactional OLTP database. Treating it as your single source of truth exposes applications to five fundamental gaps:

1. **No multi-document ACID transactions**: A failure halfway through a `_bulk` request leaves earlier items permanently indexed with no rollback capability.
2. **Eventual consistency (NRT)**: A write acknowledged with `201 Created` is invisible to `_search` until the next `refresh` cycle (1 second default), complicating invariants like "enforce unique email address on signup."
3. **No referential integrity or cross-index unique constraints**: You cannot define foreign keys, cascading deletes, or `UNIQUE` constraints on arbitrary columns outside `_id` inside a single shard/routing key.
4. **High update write amplification**: Because Lucene segments are immutable, changing a single boolean field marks the old document deleted and re-indexes the entire document JSON. High-churn OLTP rows trigger relentless segment merges and CPU/disk spikes.
5. **Re-indexing requirement for schema changes**: Changing a field's type or analyzer requires creating a brand-new index and re-indexing all data.

```json
// Example: Updating only 1 field re-indexes the whole document internally
POST /users/_update/42
{
  "doc": { "last_login": "2026-01-15T10:30:00Z" }
}
```

The battle-tested architecture stores authoritative state in PostgreSQL/MySQL and feeds Elasticsearch asynchronously via Change Data Capture (e.g., Debezium + Kafka) or an outbox worker so indices remain disposable and rebuildable.

---

### Q10. What are the different node roles in an Elasticsearch cluster and what does a Coordinating-only node do?

In Elasticsearch 8.x, node roles are configured via `node.roles` in `elasticsearch.yml` to isolate CPU, memory, and disk bottlenecks:

- **`master`**: Master-eligible nodes that maintain cluster state, track nodes, and allocate shards. Run 3 dedicated lightweight nodes in production clusters.
- **`data`** (or tiered **`data_content`**, **`data_hot`**, **`data_warm`**, **`data_cold`**, **`data_frozen`**): Store shards and execute indexing, search, and shard-level aggregations matching their hardware profile (NVMe for hot, dense storage for warm/cold, object-storage cache for frozen).
- **`ingest`**: Execute ingest pipelines (parsing, enrichment, geoip) before documents reach data shards.
- **`ml`** / **`transform`**: Dedicated compute for anomaly detection, NLP inference, and continuous pivot transforms.
- **`coordinating_only`** (`node.roles: []`): Holds **zero** shards, never joins master elections, and runs no ingest pipelines.

```yaml
# elasticsearch.yml for a dedicated coordinating-only node
node.name: coord-node-1
node.roles: []
```

A **coordinating-only node** acts as a cluster-aware router and scatter-gather aggregator. Client traffic hits the coordinating nodes instead of random data nodes. It hashes `_routing` for writes, broadcasts `_search` requests across shards, and performs the memory-intensive **reduce phase** (merging top-N priority queues, large bucket aggregations, and sorting results). Keeping heavy reduce workloads off data nodes prevents OutOfMemory pauses from taking down shard storage and lowers tail latency.

---

### Q11. How do replica shards improve both availability and read throughput?

Every replica shard is a complete, independent Lucene index synchronized with its primary shard via parallel write replication. Elasticsearch enforces an anti-affinity rule: **a replica shard is never allocated on the same node as its primary shard**.

This yields two distinct benefits:

1. **High Availability (Failover)**: If a node crashes, all primary shards on that node vanish temporarily. The active master immediately promotes the corresponding in-sync replica shards on surviving nodes to become the new primaries and allocates fresh replicas elsewhere (once a replacement node is available). Zero acknowledged data is lost.
2. **Read Throughput Scaling**: Read operations (`GET` and `_search`) execute identically on primaries and replicas. Elasticsearch routes read requests using **Adaptive Replica Selection**, favoring whichever node holding a copy of that shard currently exhibits the lowest service time and shortest queue depth.

```json
// Dynamically increase replicas during a read traffic spike (no re-index needed!)
PUT /catalog/_settings
{
  "index": {
    "number_of_replicas": 2
  }
}
```

With 3 nodes and `1 primary + 2 replicas`, every node holds a full copy, tripling total read QPS. The trade-off is extra storage (3x disk) and extra indexing CPU/network overhead, because every write must be indexed independently on all three copies. Note that changing `number_of_replicas` **is** dynamic and requires zero re-indexing.

---

### Q12. Explain the `_bulk` API NDJSON format and common performance pitfalls (batch size, thread pool rejections).

The `_bulk` endpoint batches multiple `index`, `create`, `update`, and `delete` operations into a single HTTP request using **NDJSON** (Newline-Delimited JSON). Each line is a standalone compact JSON object separated by `\n`, and the **very last line must end with a trailing `\n`**. Actions `index`, `create`, and `update` take two lines (metadata header + body); `delete` takes one line (metadata header only).

```bash
curl -X POST "http://localhost:9200/_bulk" \
  -H "Content-Type: application/x-ndjson" \
  --data-binary $'{"index":{"_index":"logs","_id":"1"}}\n{"level":"INFO","msg":"started"}\n{"delete":{"_index":"logs","_id":"0"}}\n'
```

Expected response envelope includes per-item status:

```json
{ "took": 6, "errors": false, "items": [
  { "index":  { "_index": "logs", "_id": "1", "status": 201 } },
  { "delete": { "_index": "logs", "_id": "0", "status": 200 } }
] }
```

Common production pitfalls include:

1. **Oversized batches**: Sending 100 MB payloads spikes JVM heap pressure on the coordinating node because the full payload and response live in memory simultaneously. Sweet spot is typically **5 MB to 15 MB** (roughly 1,000–5,000 small documents), tuned via benchmarking.
2. **Ignoring `"errors": true`**: The outer HTTP status is `200 OK` even when individual items fail with `400` or `409`. Always parse `items[]` and handle per-item errors.
3. **Write thread pool rejections (HTTP `429`)**: If too many concurrent bulk clients flood a node, its bounded `write` queue fills up and rejects requests with `es_rejected_execution_exception`. Retry **only** rejected items using exponential backoff with jitter, and scale concurrency gradually until latency bends upward.
4. **Using `curl -d` instead of `--data-binary`**: `-d` strips newline characters, breaking NDJSON parsing with `400 Bad Request`.

---

### Q13. What happens during segment merging and why can it cause I/O spikes?

Because `refresh` writes a new immutable segment every second, an active shard quickly accumulates dozens of tiny segments. Querying too many segments degrades search latency (each segment requires separate FST/postings lookups and priority-queue merging) and consumes open file descriptors and heap metadata.

Elasticsearch's background **TieredMergePolicy** continuously selects several similarly sized segments and executes a **merge**:

1. Opens the source segments and performs a streaming k-way merge of their sorted term dictionaries, postings lists, `doc_values`, and `_source` blocks.
2. **Physically drops** every document whose bit is cleared in the `.liv` tombstone bitset, reclaiming disk space from deletes and updates.
3. Writes a brand-new, larger immutable segment to disk and `fsync`s it.
4. Atomically updates the active segment reader view to point to the merged segment and deletes the old smaller segment files once no active search holds an open reference.

```bash
# Check merge count, total merged bytes, and throttling time
curl -s "http://localhost:9200/products/_stats/merge?pretty"

# ONLY for strictly read-only, closed-to-writes indices (e.g. yesterday's logs):
curl -X POST "http://localhost:9200/logs-2026-01-01/_forcemerge?max_num_segments=1"
```

Merges cause **I/O and CPU spikes** because merging a 5 GB segment reads 5 GB and writes ~5 GB concurrently with live indexing and querying — temporarily requiring up to 2x free disk space on the node (never run Elasticsearch disks above 85–90% full!). On heavily updated indices or spinning HDDs, unthrottled merges saturate disk bandwidth and stall indexing queues. Never run `_forcemerge` on an active read/write index because a single giant segment stops participating in normal balanced merging and traps dead tombstones.

---

### Q14. How do `_split` and `_shrink` APIs work when you need to change shard counts?

Although `number_of_primary_shards` cannot be modified in place on a live index, Elasticsearch provides two specialized structural APIs — `_split` and `_shrink` — that reuse existing Lucene segments via **hard links** (far faster than full `_reindex` document parsing):

- **`_split` (increase primary shards)**: Multiplies primary shards by a factor of `number_of_routing_shards` (e.g., `2 -> 4 -> 8`). Each existing segment is hard-linked into the new child shards, and Lucene simply marks docs that belong to the sibling shard as deleted in `.liv`!
- **`_shrink` (decrease primary shards)**: Divides primary shards into a factor of the current count (e.g., `6 -> 3 -> 1`). All primary shards of the source index must first be relocated onto a **single node**, and the index must be marked read-only.

```json
// Prerequisites before shrinking "logs-raw" (6 shards) -> "logs-compact" (2 shards)
PUT /logs-raw/_settings
{
  "settings": {
    "index.routing.allocation.require._name": "es-node-1",
    "index.blocks.write": true
  }
}

POST /logs-raw/_shrink/logs-compact
{
  "settings": {
    "index.number_of_shards": 2,
    "index.number_of_replicas": 1,
    "index.routing.allocation.require._name": null,
    "index.blocks.write": null
  }
}
```

Use `_reindex` instead of `_split`/`_shrink` whenever you also need to change field mappings, analyzers, or an arbitrary non-factor shard count (e.g., `5 -> 8`), since hard-linking keeps existing Lucene segment schemas unchanged.

---

### Q15. What is a Roaring Bitmap and why does Lucene use it for filter bitsets and postings?

A **Roaring Bitmap** is a hybrid compressed bitset data structure that stores sorted sets of 32-bit unsigned integers (such as Lucene segment-local doc IDs matching a `filter` clause like `status: "active"`). A naive uncompressed bitset for 100 million documents takes 12.5 MB **even if only 5 documents match**; Roaring Bitmaps avoid wasting memory on sparse sets while staying blazing fast on dense sets.

Roaring splits every 32-bit doc ID into its upper 16 bits (identifying a **container/chunk** covering 65,536 docs) and its lower 16 bits (position inside that chunk). Each chunk independently chooses the most compact encoding:

1. **Array Container** (`< 4,096` matching docs): Sorted array of 16-bit integers (`2 bytes` per doc). Stores 10 docs in just 20 bytes instead of 8 KB.
2. **Bitmap Container** (`>= 4,096` matching docs): Fixed 65,536-bit dense bitmap (`8 KB`). Supports constant-time bitwise `AND`, `OR`, and `ANDNOT` using CPU SIMD instructions.
3. **Run Container**: Stores contiguous runs as `(start, length)` pairs (ideal for sorted time-series blocks).

```json
POST /products/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "category": "peripherals" } },
        { "term": { "in_stock": true } }
      ]
    }
  }
}
```

Because `filter` clauses skip BM25 scoring, Elasticsearch caches each clause's resulting **Roaring Bitmap** inside the node query cache. Intersecting `category: peripherals` AND `in_stock: true` executes in microseconds via pure CPU bitwise operations across aligned 16-bit chunks.
