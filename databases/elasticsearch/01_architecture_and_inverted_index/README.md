# Module 01: Architecture and Inverted Index

## Table of Contents

1. [What Elasticsearch Is and When to Use It](#1-what-elasticsearch-is-and-when-to-use-it)
2. [Apache Lucene Internals: The Inverted Index](#2-apache-lucene-internals-the-inverted-index)
3. [Segments, Immutability, Refresh, Flush, and Translog](#3-segments-immutability-refresh-flush-and-translog)
4. [Cluster, Nodes, and Shards](#4-cluster-nodes-and-shards)
5. [Distributed Read and Write Execution](#5-distributed-read-and-write-execution)
6. [Local Docker Compose Lab (Elasticsearch 8.x + Kibana)](#6-local-docker-compose-lab-elasticsearch-8x--kibana)
7. [Document CRUD, Bulk API, and Optimistic Concurrency](#7-document-crud-bulk-api-and-optimistic-concurrency)

---

## 1. What Elasticsearch Is and When to Use It

Elasticsearch is a distributed, RESTful search and analytics engine built on top of **Apache Lucene**, a high-performance Java information-retrieval library. While Lucene provides the low-level inverted index, text analysis, scoring, and segment storage inside a single JVM process, Elasticsearch wraps Lucene in a horizontally scalable cluster architecture with shard distribution, replication, cluster coordination, JSON document APIs, and distributed aggregations.

### Where Elasticsearch Excels

| Workload | Why Elasticsearch Fits |
| :--- | :--- |
| Full-text search | Inverted indices with BM25 relevance scoring, stemming, fuzziness, synonyms, phrase proximity, and highlighting. |
| Log, metric, and trace analytics | Append-heavy time-series ingestion with ILM (Index Lifecycle Management), data streams, compression, and fast date/term aggregations. |
| Faceted filtering and e-commerce | Columnar `doc_values` combined with Roaring Bitmap filter caches compute multi-dimensional facet counts in milliseconds. |
| Autocomplete and typo tolerance | In-memory Finite State Transducers (FST), edge n-grams, and Levenshtein automata serve keystroke-latency suggestions. |
| Hybrid and vector search | Native HNSW dense vector indexing (`dense_vector`) lets you combine BM25 lexical search with semantic kNN search. |

### Why Elasticsearch Is NOT an ACID Relational Primary Database

Elasticsearch optimizes for **read/search throughput**, **horizontal scale**, and **near real-time analytical aggregation** — not transactional integrity. Using it as your sole system of record introduces serious risks:

1. **No multi-document ACID transactions**: A `_bulk` request with 100 documents executes each item independently. If item 47 fails validation or encounters a version conflict, items 1 through 46 remain committed. There is no `BEGIN` / `COMMIT` / `ROLLBACK`.
2. **Eventual consistency and Near Real-Time (NRT) visibility**: A document that returns `201 Created` is durable in the write-ahead log (`translog`), but it is not searchable until the next `refresh` cycle (default: 1 second). Even worse, concurrent reads on primary vs. replica shards may briefly observe different visibility states during refresh intervals.
3. **No relational joins or foreign key constraints**: Data is typically denormalized at write time. There are no foreign key cascades, unique constraints on arbitrary non-`_id` fields, or SQL-style arbitrary `JOIN`s across indices.
4. **Expensive full-document updates**: Lucene segments are immutable. Updating one field in a 10 KB document marks the old document deleted and re-indexes a brand-new copy of the entire 10 KB document. High-frequency row mutations create massive write amplification and merge overhead.
5. **Distributed failure modes**: Network partitions and split-brain edge cases are harder to reason about than a single-leader ACID database with synchronous WAL replication.

### Recommended Production Pattern: Dual-Store Architecture

```text
                        +---------------------+
  Application Writes -> |  Primary DB (ACID)  |  (PostgreSQL / MySQL)
                        |  Source of Truth    |
                        +----------+----------+
                                   |
                         CDC (Debezium) / Outbox
                         or Async Event Queue (Kafka)
                                   |
                                   v
                        +---------------------+
  Search / Analytics -> |    Elasticsearch    |  (Derived Read Model)
                        |  Rebuildable Index  |
                        +---------------------+
```

Keeping your system of record in PostgreSQL/MySQL and asynchronously projecting documents into Elasticsearch lets you rebuild any index from scratch if mappings change or a cluster suffers corruption.

---

## 2. Apache Lucene Internals: The Inverted Index

Every Elasticsearch shard is a standalone **Apache Lucene index**. To understand why full-text queries complete in milliseconds across billions of documents, you have to understand how Lucene flips the traditional row-store layout upside down.

### Forward Index vs. Inverted Index

A **forward index** maps each document ID to the terms it contains — just like a table row stores column values:

| Doc ID | `title` field text |
| :--- | :--- |
| 1 | `distributed search engine` |
| 2 | `search relevance with lucene` |
| 3 | `distributed lucene shards` |

Answering `"Which documents contain 'distributed' AND 'lucene'?"` with a forward index requires scanning every single row: `O(N)` work.

An **inverted index** flips that mapping so each unique normalized **term** points to the sorted list of document IDs containing it (the **postings list**):

| Term (sorted) | Doc Freq (`df`) | Postings List: `(doc_id, term_freq, [positions])` |
| :--- | :--- | :--- |
| `distributed` | 2 | `(1, 1, [0])`, `(3, 1, [0])` |
| `engine` | 1 | `(1, 1, [2])` |
| `lucene` | 2 | `(2, 1, [3])`, `(3, 1, [1])` |
| `relevance` | 1 | `(2, 1, [1])` |
| `search` | 2 | `(1, 1, [1])`, `(2, 1, [0])` |
| `shards` | 1 | `(3, 1, [2])` |
| `with` | 1 | `(2, 1, [2])` |

Answering `"distributed" AND "lucene"` becomes a direct lookup of two sorted postings lists followed by an intersection: `[1, 3] INTERSECT [2, 3] = [3]`. No full table scan is needed.

### Core On-Disk and In-Memory Data Structures

A Lucene inverted index is decomposed into tightly engineered structures stored inside each segment:

1. **Term Dictionary (`.tim` file)**: Holds all unique terms in sorted lexicographical order, along with metadata pointers into the postings file, document frequency (`df`), and total term frequency (`ttf`). Storing every term in RAM would blow up heap memory for high-cardinality indices (such as UUIDs or log messages), so the `.tim` file stays on disk in the OS page cache.
2. **Term Index / Finite State Transducer (FST) (`.tip` file)**: A compressed, directed acyclic graph kept **in memory** (or memory-mapped in modern Lucene/ES 8.x) that maps term prefixes to byte offsets in the `.tim` file on disk. Instead of binary-searching gigabytes of disk, Lucene traverses the FST in microseconds to jump straight to the exact block on disk containing the target term.
3. **Postings List (`.doc`, `.pos`, `.pay` files)**:
   - **Document IDs (`.doc`)**: Stored in sorted order using delta encoding and Frame-of-Reference (`FOR`) bit-packing (e.g., storing `[100, 102, 105]` as deltas `[100, 2, 3]`, compressing heavily).
   - **Term Frequencies (`.doc`)**: How many times the term appears in that document, used by **BM25** scoring.
   - **Positions (`.pos`)**: Zero-based token index inside the field (`[0, 5, 19]`), required for `match_phrase` and proximity (`slop`) queries. For example, `"search engine"` matches Doc 1 only because `search` is at position `1` and `engine` is at position `2`.
   - **Offsets (optional)**: Start and end character offsets in the original string (e.g., `[12, 18]`), used for exact highlighting without re-analyzing `_source`.
4. **Skip Lists**: Embedded inside postings lists for large lists (e.g., common terms matching 5 million docs). When intersecting a rare term (`[10500, 992000]`) with a frequent term (`[1, 2, 3, ..., 1000000]`), Lucene uses multi-level skip pointers to jump directly to `>= 10500` and `>= 992000` in logarithmic steps rather than iterating one doc ID at a time.
5. **Roaring Bitmaps**: Used heavily in Lucene's query cache and filter bitsets (and sparse/dense doc ID sets). A 32-bit doc ID space is partitioned into 2^16-wide chunks (65,536 docs per chunk):
   - **Array Container**: When a chunk has fewer than 4,096 set bits, store sorted 16-bit integers (2 bytes each — tiny memory footprint for sparse filters).
   - **Bitmap Container**: When a chunk has 4,096 or more set bits, store a fixed 65,536-bit bitset (8 KB — constant time bitwise AND/OR/NOT using CPU SIMD/AVX instructions).
   - **Run Container**: Compresses contiguous ranges (e.g., `[100..5000]`) into `(start, length)` pairs.

```text
  Memory (FST Term Index, .tip)        Disk / OS Page Cache (.tim & .doc/.pos)
  +-----------------------------+      +--------------------------------------+
  |        (root)               |      | .tim (Sorted Term Dictionary Blocks) |
  |        /    \               | ---> |   "distributed" -> df=2, offset=0    |
  |      'd'    'l'             |      |   "engine"      -> df=1, offset=48   |
  |       |      |              |      |   "lucene"      -> df=2, offset=96   |
  |     "di*"  "lu*"            |      +--------------------------------------+
  |   -> blk 0 -> blk 2         |                         |
  +-----------------------------+                         v
                                       +--------------------------------------+
                                       | .doc / .pos (Bit-packed Postings)    |
                                       |   blk 0: doc=[1,3], tf=[1,1], pos=[] |
                                       |   blk 2: doc=[2,3], tf=[1,1], pos=[] |
                                       +--------------------------------------+
```

Note on **Lucene doc IDs vs. Elasticsearch `_id`**: A Lucene doc ID is a compact, segment-local, dense 32-bit integer (`0, 1, 2, ...`). Elasticsearch's `_id` is an arbitrary user string mapped to doc IDs via an internal index. Compact integer doc IDs are what make delta encoding, skip lists, and Roaring Bitmaps fast.

---

## 3. Segments, Immutability, Refresh, Flush, and Translog

A single Lucene shard is **not** one giant inverted index. It is a collection of smaller, self-contained, **immutable** inverted indices called **segments**. When you search a shard, Lucene queries every segment in that shard sequentially (or concurrently across segment slices) and merges the top-scoring hits.

### Why Lucene Segments Are Immutable

Immutability is one of the smartest engineering choices in Lucene:

1. **Zero lock contention on reads**: Readers never compete with writers for locks on existing segments. Multiple search threads read the exact same immutable byte buffers simultaneously.
2. **OS page cache friendliness**: Because segment files never mutate in place, the operating system kernel keeps hot segment blocks resident in RAM (outside the JVM heap, avoiding Garbage Collection pauses) without invalidation storms.
3. **Predictable caching**: Filter caches, FST term indices, and `fielddata`/`doc_values` structures built for a segment remain valid for the entire lifetime of that segment.
4. **Zero disk fragmentation**: Sequential writes append new segment files rather than punching holes in old B-trees.
5. **High compression ratios**: Knowing all terms and doc IDs upfront before writing a segment allows optimal delta/FOR encoding and dictionary compression.

### Deletes and Updates on Immutable Segments

Because segments cannot be edited in place:

- **Delete**: Lucene writes the segment-local integer doc ID into a lightweight per-segment **live-docs tombstone bitset** file (`.liv`). Queries still scan postings but filter out any doc ID whose bit is cleared in `.liv`. The deleted bytes remain on disk until a background segment merge rewrites the segment without them.
- **Update**: An update is implemented atomically as **delete + insert**. Elasticsearch reads the current `_source`, applies the update (or Painless script), marks the old document deleted in its segment's `.liv` file, and writes the full new document into the active in-memory indexing buffer.

### The Elasticsearch Write Path: Buffer, Translog, Refresh, Flush

```text
  Incoming Write (index / update / delete)
       |
       +--------------------------------------+
       |                                      |
       v                                      v
  +------------------------+            +---------------------------+
  |   In-Memory Buffer     |            |  Translog (Write-Ahead    |
  | (NOT searchable yet)   |            |  Log on disk, fsynced     |
  +-----------+------------+            |  per request by default)  |
              |                         +-------------+-------------+
              |  refresh (default: 1s)                |
              v                                       |
  +------------------------+                          |
  |  New Immutable Segment |                          |
  |  in OS Page Cache      |  <-- Searchable NOW!     |
  |  (NOT fsynced to disk) |      (Near Real-Time)    |
  +-----------+------------+                          |
              |                                       |
              |  flush (default: translog >= 512 MB   |
              |         or periodically on idle)      |
              v                                       v
  +------------------------+            +---------------------------+
  | Lucene Commit Point    |            |  Old Translog Truncated   |
  | + fsync() all segments |            |  & New Generation Opened  |
  | to durable storage     |            +---------------------------+
  +------------------------+
```

Let's break down each stage precisely:

1. **In-Memory Indexing Buffer + Translog**:
   - When a write arrives at a primary shard, it is added to the shard's **in-memory buffer** (converting JSON fields into inverted structures) AND appended to the **translog** (transaction log).
   - By default (`index.translog.durability: request`), Elasticsearch `fsync`s the translog to disk after every index/bulk/delete/update request before acknowledging the client. This guarantees durability even if the JVM crashes before a Lucene commit.
   - For extreme log-ingestion throughput where losing a few seconds on hard power loss is acceptable, teams occasionally set `index.translog.durability: async` (with `sync_interval: 5s`).
2. **Refresh (Memory Buffer -> OS Page Cache Segment)**:
   - Every `index.refresh_interval` (default: `1s`), Elasticsearch writes the contents of the in-memory buffer into a brand-new immutable segment inside the **OS filesystem page cache** (without calling an expensive `fsync`) and clears the memory buffer.
   - The new segment is opened for searching immediately. This 1-second delay is why Elasticsearch is called **Near Real-Time (NRT)** rather than strictly real-time.
   - Note: In Elasticsearch 7+/8+, idle indices that have not received search traffic for 30 seconds automatically pause periodic refreshes until a search hits them, conserving CPU and I/O.
3. **Flush (Lucene Commit -> Durable Disk + Truncate Translog)**:
   - Calling `fsync` on every 1-second refresh would saturate disk IOPS. Instead, Elasticsearch performs a **flush** only when the translog grows large (default `index.translog.flush_threshold_size: 512mb`) or explicitly via `POST /my_index/_flush`.
   - A flush: (a) forces a refresh of the memory buffer, (b) `fsync`s every un-committed segment file to durable disk, (c) writes a new Lucene **commit point** (`segments_N`) listing all durable segments, and (d) truncates/clears the committed translog generation.
   - **Crash Recovery**: If a node restarts unexpectedly, Lucene opens the latest durable commit point (`segments_N`) and replays every operation still inside the translog, restoring every acknowledged write.

### Background Segment Merging

Refreshing every second produces dozens of tiny segments per minute. Searching 1,000 tiny segments would waste CPU, file descriptors, and memory. Elasticsearch runs a background **tiered merge policy** that picks similarly sized segments, combines them into a larger immutable segment, physically **purges documents marked deleted in `.liv`**, rewrites fresh segment files, and swaps the reader pointer atomically before deleting the old smaller segments.

- **Merge throttling**: Merges consume significant read/write disk I/O and CPU. Elasticsearch automatically throttles merge throughput to avoid starving live search traffic, though bursty bulk writes or heavy deletes can still trigger write backpressure if merges fall behind.
- **Force merge (`_forcemerge`)**: Useful **only** for strictly read-only, closed-to-writes indices (like yesterday's log index in a warm/cold tier). Never run `_forcemerge?max_num_segments=1` on an index that still receives writes — it creates a giant segment that stops being eligible for normal merging and accumulates massive delete waste.

---

## 4. Cluster, Nodes, and Shards

An Elasticsearch **cluster** is a set of one or more **nodes** (JVM processes) sharing a unique `cluster.name`. Nodes discover each other, elect a master, maintain the **cluster state** (index mappings, shard allocation table, templates), and coordinate distributed queries.

### Node Roles (Elasticsearch 8.x)

In production, you assign explicit roles in `elasticsearch.yml` (`node.roles: [...]`) so resource-intensive workloads do not interfere with cluster stability:

| Role | Purpose | Production Sizing Guidance |
| :--- | :--- | :--- |
| `master` | Master-eligible node. One is elected active master to manage cluster state, shard allocation, and index creation/deletion. | Dedicate 3 small/medium nodes (odd count). Do not mix with heavy `data` or `ingest` workloads on large clusters. |
| `data` | General-purpose data node holding shards and executing search/write/aggregation work. | Used when data tiering is not needed. |
| `data_content` | Holds non-time-series indices (e.g., product catalogs, user profiles). | Balanced CPU, RAM, fast SSD. |
| `data_hot` | Holds actively indexed, frequently queried time-series data (data streams). | Highest CPU and NVMe IOPS. |
| `data_warm` | Holds older, read-only time-series indices queried occasionally. | Higher disk-to-RAM ratio, cheaper SSDs. |
| `data_cold` | Holds infrequently accessed read-only indices and searchable snapshots. | Large storage density, lower CPU/RAM. |
| `data_frozen` | Holds rarely searched archive indices backed purely by object storage (S3/GCS/Azure) via searchable snapshots. | Minimal local cache disk, huge capacity. |
| `ingest` | Executes ingest pipelines (grok parsing, date parsing, geoip enrichment, field transforms) before indexing. | CPU-bound; offload from `data` nodes if parsing heavy logs. |
| `transform` | Runs continuous/batch pivot transforms. | Isolate for heavy analytical rollups. |
| `ml` | Runs machine learning anomaly detection and trained NLP models. | High RAM/CPU (or GPU where applicable). |
| `coordinating_only` | Configured with `node.roles: []` (empty list). Acts solely as a smart load balancer / scatter-gather router that aggregates search results without holding data or participating in master elections. | CPU/RAM heavy; protects data nodes from massive aggregation reduce steps. |

### Indices, Primary Shards, and Replica Shards

- An **Index** is a logical namespace (roughly analogous to a database table) grouping documents with similar structure/mappings.
- Every index is split into **Primary Shards** (`number_of_shards`, default `1` in ES 7+/8+). Each primary shard is a complete Lucene index holding a subset of the index's documents. Splitting an index across 5 primary shards distributes storage and indexing throughput across up to 5 nodes.
- Each primary shard can have zero or more **Replica Shards** (`number_of_replicas`, default `1`). A replica is an exact copy of its primary shard and serves two critical goals:
  1. **High Availability / Failover**: Elasticsearch **never** places a primary shard and its own replica on the same node. If a node holding Primary 0 dies, the master promotes Replica 0 (on another node) to Primary 0 within seconds.
  2. **Read Throughput Scaling**: Both primaries and replicas serve `_search` and `GET` requests. With 1 primary + 2 replicas, you have 3 full copies answering queries in parallel.

### Document Routing Formula and Shard Count Immutability

When you index a document without specifying a custom `routing` parameter, Elasticsearch routes it using its `_id`:

```text
shard_num = hash(_routing) % number_of_primary_shards
```

Where `_routing` defaults to `_id`, and `hash()` is the **Murmur3Hash3** 32-bit hash function (note: for indices eligible for `_split`, ES internally computes `Math.floorMod(hash(_routing), number_of_routing_shards) / routing_factor`, which mathematically preserves consistent routing across power-of-two splits and reduces to the modulo formula above when `routing_factor == 1`).

Why you **cannot** trivially change `number_of_primary_shards` on a live index:
If you change the divisor from `5` to `8`, then `hash("order-42") % 5` produces a different shard than `hash("order-42") % 8`. Every existing document would sit on the wrong shard, causing `GET /orders/_doc/order-42` to return `404 Not Found` and duplicate IDs to appear across shards.

To change primary shard count later, you must use one of three approaches:
1. **`_reindex`**: Create a new index with the desired shard count, copy documents over, and swap an alias atomically.
2. **`_split`**: Multiply shard count by a factor of `number_of_routing_shards` (read-only source index required).
3. **`_shrink`**: Reduce shard count to a divisor of the current count (read-only index with all primary shards relocated to one node).

### Split-Brain Prevention and Quorum

A **split-brain** occurs when a network partition divides a cluster so two separate subsets each elect their own active master and independently accept writes — causing irreversible data divergence.

To guarantee at most one active master can ever exist, elections require a strict **quorum** (majority) of voting master-eligible nodes:

```text
quorum = floor(master_eligible_nodes / 2) + 1
```

| `master_eligible_nodes` | Quorum Required | Fault Tolerance (Nodes That Can Fail) | Why Even Counts Are Bad |
| :--- | :--- | :--- | :--- |
| 1 | 1 | 0 | Single point of failure. |
| 2 | 2 | 0 | Losing 1 node breaks quorum; **worse** than 1 node for availability. |
| 3 | 2 | 1 | Standard production minimum. |
| 4 | 3 | 1 | Costs more than 3 nodes with the exact same fault tolerance. |
| 5 | 3 | 2 | Recommended for large mission-critical clusters. |

In Elasticsearch 6.x and earlier, operators had to configure `discovery.zen.minimum_master_nodes` manually — misconfiguring it caused split-brain. Starting in **Elasticsearch 7.0+ and 8.x**, Zen2 cluster coordination automatically tracks a **voting configuration** (a Raft-inspired protocol) and automatically recalculates quorum as nodes join or gracefully leave. You simply supply `cluster.initial_master_nodes` once when bootstrapping a brand-new cluster.

---

## 5. Distributed Read and Write Execution

Every node in an Elasticsearch cluster is capable of receiving client HTTP requests. The node that receives your HTTP request becomes the **Coordinating Node** for that single request, regardless of whether it holds the target shards.

### Distributed Write Flow

Suppose a client sends `PUT /products/_doc/101` to Node 2, while Primary Shard `P0` lives on Node 1 and Replica Shards `R0` live on Node 2 and Node 3:

```text
  Client
    |
    | 1. PUT /products/_doc/101
    v
  [Node 2: Coordinating] --(hash("101") % num_primaries -> P0)--> [Node 1: Primary P0]
    ^                                                                |         |
    |                                       2. Validate & write      |         |
    |                                          locally (assign       |         |
    |                                          _seq_no,              |         |
    |                                          _primary_term)        |         |
    |                                                                v         v
    |                                                 3. Parallel   [R0 on   [R0 on
    |                                                    replication Node 2]  Node 3]
    |                                                                |         |
    |                                                 4. Replica acks back     |
    |                                                    to Primary P0 <-------+
    |                                                                |
    |<------- 5. Ack + _seq_no / _primary_term ----------------------+
```

Step-by-step execution:
1. **Routing**: The coordinating node hashes `_routing` (default `_id`), determines Primary Shard `P0` is on Node 1, and forwards the request to Node 1.
2. **Active Shard Check**: Node 1 checks `wait_for_active_shards` (default: `1`, meaning only the primary itself must be active before proceeding; can be raised to `all` or a number for stricter consistency).
3. **Primary Execution**: Node 1 validates the document against mappings, assigns the monotonically increasing `_seq_no` and current `_primary_term`, writes to its in-memory buffer + translog (and fsyncs translog).
4. **Parallel Replication**: Node 1 sends the operation in parallel to every **in-sync** replica copy (`R0` on Node 2 and Node 3). Each replica executes the exact same operation with the assigned `_seq_no` and `_primary_term` and responds to Node 1. (Note: Replicas marked stale/lagging are removed from the in-sync copies set by the master.)
5. **Ack**: Once all in-sync replicas respond, Node 1 notifies the coordinating node (Node 2), which sends `201 Created` (or `200 OK`) back to the client.

### Distributed Read Flow: `GET` by ID vs. `_search`

#### A. Document `GET` by ID (`GET /products/_doc/101`)
1. The coordinating node computes the shard directly using `hash("101") % number_of_primary_shards`.
2. It picks one copy of that shard (primary or replica) using Adaptive Replica Selection (favoring the node with lowest queue/response latency).
3. That single shard reads the document directly from its **translog** if it hasn't been refreshed yet (**real-time GET** — `GET` by ID sees unrefreshed writes immediately, unlike `_search`!).
4. The document JSON is returned directly to the client.

#### B. Distributed `_search` (Two-Phase Scatter-Gather)

Because a full-text search query does not know which shard contains matching documents, Elasticsearch must query **every** shard of the target index (one copy per shard ID: either the primary or a replica). Fetching full 20 KB `_source` JSON documents from 10 shards when the user only wants the top `10` hits overall would waste huge network bandwidth.

Instead, `_search` uses **Query Then Fetch**:

```text
  Phase 1: QUERY PHASE (Lightweight — Doc IDs + Sort Values / Scores Only)
  -------------------------------------------------------------------------
  Client -> [Coordinating Node]
                  |  Broadcast query (from: 0, size: 10)
                  +---> [Shard 0 (Node 1)] -> returns top 10 (doc_id, _score)
                  +---> [Shard 1 (Node 2)] -> returns top 10 (doc_id, _score)
                  +---> [Shard 2 (Node 3)] -> returns top 10 (doc_id, _score)
            [Coordinating Node merges 30 items in priority queue,
             picks global top 10]

  Phase 2: FETCH PHASE (Retrieve Full _source Only for Global Top 10)
  -------------------------------------------------------------------------
            [Coordinating Node]
                  +---> [Shard 0] -> multi-GET _source for 4 winning doc IDs
                  +---> [Shard 1] -> multi-GET _source for 2 winning doc IDs
                  +---> [Shard 2] -> multi-GET _source for 4 winning doc IDs
            [Coordinating Node assembles final JSON response] -> Client
```

Notice the **Deep Pagination Trap**: If a client asks for `from: 10000, size: 10` across 5 shards, every shard must collect and sort `10010` results, sending `50050` entries to the coordinating node just to throw away `50040` of them! For deep pagination, use `search_after` (with a deterministic tie-breaker like `_id` or shard doc) or PIT (Point in Time), never huge `from` offsets.

> **Accuracy Tip (`dfs_query_then_fetch`)**: By default, each shard computes BM25 Inverse Document Frequency (`IDF`) using **local shard statistics**. When an index has few documents or skewed distribution across shards, relevance scores can drift slightly. Passing `?search_type=dfs_query_then_fetch` adds a quick pre-flight phase to gather global term/document frequencies across all shards before scoring.

---

## 6. Local Docker Compose Lab (Elasticsearch 8.x + Kibana)

Elasticsearch 8.x enables TLS and authentication by default for production clusters. For a fast local **learning lab** isolated to `localhost`, disable xpack security so you can test REST commands cleanly with `curl` and Kibana Dev Tools. **Never disable security on any networked or production cluster.**

### `docker-compose.yml`

Save the following as `docker-compose.yml` in a lab directory:

```yaml
services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.15.3
    container_name: es-lab
    environment:
      - node.name=es-node-1
      - cluster.name=learn-es-cluster
      - discovery.type=single-node
      - xpack.security.enabled=false
      - xpack.security.enrollment.enabled=false
      - "ES_JAVA_OPTS=-Xms1g -Xmx1g"
    ulimits:
      memlock:
        soft: -1
        hard: -1
      nofile:
        soft: 65536
        hard: 65536
    ports:
      - "9200:9200"
      - "9300:9300"
    volumes:
      - esdata:/usr/share/elasticsearch/data
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://localhost:9200/_cluster/health | grep -vq '\"status\":\"red\"'"]
      interval: 10s
      timeout: 5s
      retries: 10

  kibana:
    image: docker.elastic.co/kibana/kibana:8.15.3
    container_name: kibana-lab
    depends_on:
      elasticsearch:
        condition: service_healthy
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    ports:
      - "5601:5601"

volumes:
  esdata:
    driver: local
```

> **Linux Host Note**: If Elasticsearch exits with `max virtual memory areas vm.max_map_count [65530] is too low`, run `sudo sysctl -w vm.max_map_count=262144` on the host (or inside your WSL2 / Docker Desktop Linux VM).

### Starting and Verifying the Lab

```bash
# Start both containers in detached mode
docker compose up -d

# Wait until Elasticsearch responds
curl -s http://localhost:9200 | jq .
```

Expected response:

```json
{
  "name": "es-node-1",
  "cluster_name": "learn-es-cluster",
  "cluster_uuid": "9u3F7W9yQxKl2kD8M1z7aA",
  "version": {
    "number": "8.15.3",
    "build_flavor": "default",
    "build_type": "docker",
    "lucene_version": "9.11.1"
  },
  "tagline": "You Know, for Search"
}
```

Inspect cluster health, nodes, and indices with the `_cat` APIs (`?v` adds column headers):

```bash
curl -s "http://localhost:9200/_cat/health?v"
curl -s "http://localhost:9200/_cat/nodes?v"
curl -s "http://localhost:9200/_cat/indices?v"
curl -s "http://localhost:9200/_cat/shards?v"
```

Open Kibana Dev Tools Console in your browser at `http://localhost:5601/app/dev_tools#/console` for autocomplete while typing REST queries.

---

## 7. Document CRUD, Bulk API, and Optimistic Concurrency

First, create an index with explicit shard settings. On a single-node lab, set `number_of_replicas: 0` so cluster health stays `green` instead of `yellow` (unassigned replicas cannot be placed on the same node as their primary).

```bash
curl -X PUT "http://localhost:9200/products" \
  -H "Content-Type: application/json" \
  -d '{
    "settings": {
      "number_of_shards": 2,
      "number_of_replicas": 0,
      "refresh_interval": "1s"
    }
  }'
```

Expected response:

```json
{
  "acknowledged": true,
  "shards_acknowledged": true,
  "index": "products"
}
```

### Create / Index with Explicit ID (`PUT /index/_doc/{id}`)

`PUT` is **idempotent**: if document `1` already exists, it completely overwrites it and increments `_version` and `_seq_no`.

```bash
curl -X PUT "http://localhost:9200/products/_doc/1" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Mechanical Keyboard",
    "category": "peripherals",
    "price": 149.99,
    "stock": 42
  }'
```

Expected response (`201 Created`):

```json
{
  "_index": "products",
  "_id": "1",
  "_version": 1,
  "result": "created",
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 0,
  "_primary_term": 1
}
```

To **fail if the ID already exists** (insert-only semantics), use `_create/{id}` or `?op_type=create`:

```bash
curl -X PUT "http://localhost:9200/products/_create/1" \
  -H "Content-Type: application/json" \
  -d '{"name": "Duplicate Attempt"}'
```

Expected response (`409 Conflict`):

```json
{
  "error": {
    "type": "version_conflict_engine_exception",
    "reason": "[1]: version conflict, document already exists (current version [1])"
  },
  "status": 409
}
```

### Create with Auto-Generated ID (`POST /index/_doc`)

Use `POST` when you want Elasticsearch to generate a URL-safe, base64-encoded UUID (FlakeID) optimized for Lucene indexing locality:

```bash
curl -X POST "http://localhost:9200/products/_doc" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Wireless Mouse",
    "category": "peripherals",
    "price": 79.50,
    "stock": 100
  }'
```

### Read (`GET /index/_doc/{id}` and `_source`)

```bash
# Full document envelope + metadata
curl -s "http://localhost:9200/products/_doc/1"

# Source JSON body only
curl -s "http://localhost:9200/products/_source/1"

# Check existence quickly without transferring body (HTTP 200 vs 404)
curl -I "http://localhost:9200/products/_doc/1"

# Filter returned fields to reduce bandwidth
curl -s "http://localhost:9200/products/_doc/1?_source_includes=name,price"
```

Expected response for `GET /products/_doc/1`:

```json
{
  "_index": "products",
  "_id": "1",
  "_version": 1,
  "_seq_no": 0,
  "_primary_term": 1,
  "found": true,
  "_source": {
    "name": "Mechanical Keyboard",
    "category": "peripherals",
    "price": 149.99,
    "stock": 42
  }
}
```

### Partial Update (`POST /index/_update/{id}`)

Under the hood, `_update` still executes a **get -> merge in memory -> delete old -> re-index full doc** inside the primary shard, saving a network round-trip and eliminating race conditions when combined with scripts.

```bash
# Merge partial doc
curl -X POST "http://localhost:9200/products/_update/1" \
  -H "Content-Type: application/json" \
  -d '{
    "doc": {
      "price": 139.99
    }
  }'

# Scripted atomic increment (uses Painless with parameterized values to cache compiled script)
curl -X POST "http://localhost:9200/products/_update/1" \
  -H "Content-Type: application/json" \
  -d '{
    "script": {
      "source": "ctx._source.stock -= params.qty",
      "lang": "painless",
      "params": {
        "qty": 3
      }
    }
  }'
```

### Delete (`DELETE /index/_doc/{id}`)

```bash
curl -X DELETE "http://localhost:9200/products/_doc/1"
```

Expected response:

```json
{
  "_index": "products",
  "_id": "1",
  "_version": 4,
  "result": "deleted",
  "_shards": {
    "total": 1,
    "successful": 1,
    "failed": 0
  },
  "_seq_no": 3,
  "_primary_term": 1
}
```

### Force Refresh for Immediate Search Visibility (Tests Only)

```bash
# Force refresh on a single index (expensive in production — use only in tests/scripts)
curl -X POST "http://localhost:9200/products/_refresh"

# Or wait inline until the next scheduled refresh picks up this write
curl -X PUT "http://localhost:9200/products/_doc/2?refresh=wait_for" \
  -H "Content-Type: application/json" \
  -d '{"name": "USB-C Hub", "category": "accessories", "price": 45.00, "stock": 60}'
```

### The `_bulk` API (NDJSON Format)

Indexing documents one HTTP request at a time introduces massive TCP, HTTP parsing, and coordinator overhead. In production, always batch writes with `_bulk`.

The payload **must** be **NDJSON** (Newline-Delimited JSON):
- Every line is a compact single-line JSON object (no pretty-printing across lines).
- `index`, `create`, and `update` take **two lines**: an action metadata line followed by a document/payload line.
- `delete` takes **one line** (no body line follows it).
- **Mandatory trailing newline (`\n`)**: Elasticsearch's streaming NDJSON parser expects every record — including the very last line — to end with `\n`. Omitting the final newline causes a `400 Bad Request` (`The bulk request must be terminated by a newline`).
- Always use `--data-binary` (not `-d`) in `curl`, because `-d` strips newlines!

```bash
curl -X POST "http://localhost:9200/_bulk" \
  -H "Content-Type: application/x-ndjson" \
  --data-binary $'{"index":{"_index":"products","_id":"10"}}\n{"name":"4K Monitor","category":"displays","price":399.00,"stock":15}\n{"create":{"_index":"products","_id":"11"}}\n{"name":"Desk Lamp","category":"lighting","price":59.00,"stock":30}\n{"update":{"_index":"products","_id":"10"}}\n{"doc":{"price":379.00}}\n{"delete":{"_index":"products","_id":"2"}}\n'
```

Expected response (abbreviated):

```json
{
  "took": 18,
  "errors": false,
  "items": [
    { "index":  { "_index": "products", "_id": "10", "_version": 1, "result": "created", "status": 201 } },
    { "create": { "_index": "products", "_id": "11", "_version": 1, "result": "created", "status": 201 } },
    { "update": { "_index": "products", "_id": "10", "_version": 2, "result": "updated", "status": 200 } },
    { "delete": { "_index": "products", "_id": "2",  "_version": 2, "result": "deleted", "status": 200 } }
  ]
}
```

**Critical production rule**: Always inspect `"errors": true` in the response JSON even when the HTTP status code is `200 OK`! Partial item failures (e.g., mapping type conflict or `409` on `create`) still return HTTP `200` for the overall bulk envelope. Also watch for HTTP `429 Too Many Requests` (write thread pool queue full) and implement exponential backoff retries for failed items only.

### Optimistic Concurrency Control (`if_seq_no` and `if_primary_term`)

Because Elasticsearch does not support row locks across HTTP requests, two concurrent clients executing a read-modify-write cycle can silently overwrite each other (**lost update** anomaly):

1. Client A reads doc `10` (`stock: 15`, `_seq_no: 7`, `_primary_term: 1`).
2. Client B reads doc `10` (`stock: 15`, `_seq_no: 7`, `_primary_term: 1`).
3. Client A decrements stock to `14` and writes it back (`_seq_no` becomes `8`).
4. Client B blindly decrements its stale `15` to `14` and overwrites Client A's update!

To prevent this, pass `if_seq_no` and `if_primary_term` captured from the `GET` response:

- **`_seq_no`**: Per-shard sequence number incremented on every write operation (insert, update, delete) on that shard.
- **`_primary_term`**: Counter incremented every time a new primary shard is elected (fencing token preventing stale writes from a partitioned old primary).

```bash
# Step 1: Read document and record _seq_no=7, _primary_term=1
curl -s "http://localhost:9200/products/_doc/10"

# Step 2: Conditional write succeeds only if nobody modified doc 10 since seq_no 7
curl -X PUT "http://localhost:9200/products/_doc/10?if_seq_no=7&if_primary_term=1" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "4K Monitor",
    "category": "displays",
    "price": 379.00,
    "stock": 14
  }'
```

If Client B tries the exact same `if_seq_no=7&if_primary_term=1` right after Client A succeeded, Elasticsearch rejects it with HTTP `409 Conflict`:

```json
{
  "error": {
    "type": "version_conflict_engine_exception",
    "reason": "[10]: version conflict, required seqNo [7], primary term [1]. current document has seqNo [8] and primary term [1]"
  },
  "status": 409
}
```

Client B catches `409`, re-reads doc `10` (`stock: 14`, `_seq_no: 8`), recomputes `stock: 13`, and retries cleanly. This pattern also works inside `_update` (via `retry_on_conflict=3`) and inside `_bulk` action metadata (`"if_seq_no": 7, "if_primary_term": 1`).

### Summary: Inspecting Segments and Recovery State

Once you have indexed documents into `products`, inspect what Lucene created underneath:

```bash
# View individual immutable Lucene segments per shard
curl -s "http://localhost:9200/_cat/segments/products?v"

# View translog size, flush stats, refresh count, and merge metrics
curl -s "http://localhost:9200/products/_stats/refresh,flush,translog,merge?pretty"
```

When finished experimenting, clean up with:

```bash
curl -X DELETE "http://localhost:9200/products"
docker compose down -v
```
