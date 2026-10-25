# Module 05: Operations, ILM, and the ELK Stack

Moving an Elasticsearch cluster from a local prototype to a reliable production system requires shifting focus from query syntax to lifecycle automation, resource protection, durability, and day-two troubleshooting. This module covers how to automate time-series retention with Index Lifecycle Management (ILM) and Data Streams, transform documents before indexing with Ingest Pipelines, tune JVM memory and sharding to avoid outages, protect data with incremental snapshots and SLM, architect the Elastic (ELK) Stack, and respond methodically when a cluster turns yellow, red, or returns HTTP 429.

All REST examples use Kibana Dev Tools syntax (`METHOD path` + JSON body). When running them from a shell, prefix with `curl -u elastic:<password> -k -H "Content-Type: application/json" -X <METHOD> "https://localhost:9200/<path>" -d '<json>'`.

---

## Table of Contents

1. [Index Lifecycle Management (ILM) and Data Streams](#1-index-lifecycle-management-ilm-and-data-streams)
2. [Ingest Pipelines](#2-ingest-pipelines)
3. [Performance and Resource Tuning](#3-performance-and-resource-tuning)
4. [Snapshots, Restore, and SLM](#4-snapshots-restore-and-slm)
5. [The ELK / Elastic Stack](#5-the-elk--elastic-stack)
6. [Cluster Monitoring and Troubleshooting Runbook](#6-cluster-monitoring-and-troubleshooting-runbook)

---

## 1. Index Lifecycle Management (ILM) and Data Streams

### 1.1 Why Manual Time-Based Indices Break Down

Historically, operators wrote logs into daily indices such as `logs-2026.12.25`. While simple conceptually, calendar-based naming ties shard sizes to traffic spikes:

- A quiet Sunday produces a 200 MB shard (wasting heap on tiny Lucene indices).
- A Black Friday outage produces a 400 GB shard (too large to relocate, recover, or query quickly).
- Retention jobs depend on brittle external cron scripts running `DELETE /logs-2026.11.*`.

**Index Lifecycle Management (ILM)** replaces external scripts with a declarative state machine inside Elasticsearch that rolls over indices by **size, document count, or age**, shifts older indices across cheaper hardware tiers, optimizes storage layout, and deletes expired data automatically.

### 1.2 The Five ILM Phases and Data Tiers

```text
  [Ingest]
     |
     v
  +-------+   rollover   +-------+   min_age    +-------+   min_age    +--------+   min_age    +--------+
  |  HOT  | -----------> | WARM  | -----------> | COLD  | -----------> | FROZEN | -----------> | DELETE |
  +-------+              +-------+              +-------+              +--------+              +--------+
  NVMe/SSD               High-density HDD       Low-cost storage       Object store (S3)       Removed
  Read + Write           Read-only              Read-only              Searchable snapshot     or wait
  priority: 100          shrink + forcemerge    searchable_snapshot    partial mount           for SLM
```

Each phase maps cleanly to a node role (`data_hot`, `data_warm`, `data_cold`, `data_frozen`) and executes a defined sequence of actions:

| Phase | Workload Profile | Common Hardware | Key ILM Actions |
| --- | --- | --- | --- |
| **Hot** | Active writes and recent queries (minutes to days) | Fast NVMe/SSD, high CPU & RAM | `rollover`, `set_priority` (e.g. `100`), `unfollow` (for CCR) |
| **Warm** | No new writes; occasional reads and dashboards | Larger SSD or fast HDD, lower CPU | `readonly`, `allocate` (`number_of_replicas`, tier move), `shrink`, `forcemerge` (`max_num_segments: 1`), `set_priority` (`50`) |
| **Cold** | Infrequent compliance or incident queries | Dense HDD or snapshot-backed storage | `allocate`, `searchable_snapshot` (full mount on cold tier), `set_priority` (`0`) |
| **Frozen** | Rare archival investigations (months to years) | Object storage (S3/GCS/Azure) + small NVMe cache | `searchable_snapshot` (partial mount fetched on demand), `set_priority` (`0`) |
| **Delete** | Retention window expired | N/A | `wait_for_snapshot` (optional safety gate), `delete` (`delete_searchable_snapshot: true`) |

Key mechanics inside each action:

- **`rollover`**: Creates a new write index (for example, rotating `.ds-logs-app-prod-2026.12.25-000001` to `-000002`) when **any** configured threshold is crossed: `max_primary_shard_size` (recommended), `max_age`, or `max_docs`. Always prefer `max_primary_shard_size` over the legacy `max_size` setting: `max_size` sums all primary shards combined, whereas `max_primary_shard_size` targets a predictable size per individual shard regardless of shard count.
- **`shrink`**: Reduces the number of primary shards on a read-only index (the target must be a factor of the original shard count, for example 6 -> 3 -> 1). Internally, Elasticsearch hard-links Lucene segments where possible and writes a consolidated index.
- **`forcemerge` (`max_num_segments: 1`)**: Merges all Lucene segments in each shard into a single segment and physically purges soft-deleted documents (`.del` tombstones). A single segment minimizes per-segment heap overhead (term index FSTs, norms, doc values structures) and maximizes compression. Only run `forcemerge` on **read-only** indices; running it on indices still receiving writes stalls I/O and creates giant segments that are expensive to merge later.
- **`allocate`**: Adjusts replica count (e.g., dropping replicas from `1` to `0` on Cold indices backed by snapshots) and applies routing rules such as `_tier_preference`.
- **`searchable_snapshot`**: Mounts a snapshot stored in object storage (S3, GCS, Azure Blob) as a read-only index. A **full mount** (Cold tier) keeps a copy on local disk; a **partial mount** (Frozen tier) caches only recently queried byte ranges in a shared local cache, dramatically cutting storage cost. Note that partial-mounted searchable snapshots and Cold/Frozen tiers require an Enterprise license (or Elastic Cloud).
- **`delete`**: Removes the index (and its mounted searchable snapshot if `delete_searchable_snapshot: true`). Pair with `wait_for_snapshot` so Elasticsearch refuses to delete an index until a specified SLM policy has backed it up.

> **Important timing nuance**: For phases **after** `hot`, `min_age` is measured from the moment the index **rolled over**, not from the moment the index was originally created. If an index has no `rollover` action in the `hot` phase, `min_age` is measured from index creation time.

### 1.3 Complete ILM Policy Configuration

The following policy rolls over whenever any primary shard reaches 50 GB or the index reaches 1 day old, shrinks and force-merges in Warm after 2 days, mounts a searchable snapshot in Frozen after 30 days, and deletes after 90 days.

```json
PUT _ilm/policy/logs_policy
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_primary_shard_size": "50gb",
            "max_age": "1d"
          },
          "set_priority": {
            "priority": 100
          }
        }
      },
      "warm": {
        "min_age": "2d",
        "actions": {
          "set_priority": {
            "priority": 50
          },
          "readonly": {},
          "shrink": {
            "number_of_shards": 1
          },
          "forcemerge": {
            "max_num_segments": 1
          }
        }
      },
      "cold": {
        "min_age": "7d",
        "actions": {
          "set_priority": {
            "priority": 0
          },
          "allocate": {
            "number_of_replicas": 1
          }
        }
      },
      "frozen": {
        "min_age": "30d",
        "actions": {
          "searchable_snapshot": {
            "snapshot_repository": "my_s3_repo",
            "force_merge_index": true
          }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "wait_for_snapshot": {
            "policy": "daily-snapshots"
          },
          "delete": {
            "delete_searchable_snapshot": true
          }
        }
      }
    }
  }
}
```

Inspect active ILM execution state across indices (useful when checking why an index has not rolled over or shrunk):

```json
GET logs-app-prod/_ilm/explain
```

For fast local testing in development, remember that the ILM background poll interval defaults to `10m`. Never leave a 1-second poll interval enabled in production, but in a lab cluster you can temporarily inspect or accelerate it:

```json
PUT _cluster/settings
{
  "transient": {
    "indices.lifecycle.poll_interval": "10s"
  }
}
```

### 1.4 Composable Index Templates, Component Templates, and Data Streams

Modern Elasticsearch (7.8+ / 8.x) separates reusable configuration blocks from index matching rules using three primitives:

1. **Component Templates (`_component_template`)**: Small, reusable building blocks holding `settings`, `mappings`, or `aliases`.
2. **Composable Index Templates (`_index_template`)**: Combines multiple component templates in order, declares `index_patterns`, sets `priority` (higher wins when patterns overlap), and optionally enables `data_stream: {}`.
3. **Data Streams (`_data_stream`)**: A high-level abstraction tailored for **append-only** time-series data (logs, metrics, traces, security events).

Why Data Streams beat classic rollover aliases and daily indices:

- Clients always write to one logical endpoint (`logs-app-prod`) without managing `-000001` bootstrap indices or `is_write_index: true` alias flags.
- Elasticsearch enforces `@timestamp` presence and requires `op_type: "create"`, allowing optimizations for append-only ingestion.
- Reads seamlessly span all hidden backing indices (`.ds-logs-app-prod-2026.12.25-000001`, `.ds-logs-app-prod-2026.12.26-000002`, etc.) while writes always target the newest backing index automatically.
- ILM attaches directly to the data stream template with no `index.lifecycle.rollover_alias` required.

Step-by-step setup:

```json
PUT _component_template/logs_settings
{
  "template": {
    "settings": {
      "index.lifecycle.name": "logs_policy",
      "index.number_of_shards": 2,
      "index.number_of_replicas": 1,
      "index.refresh_interval": "5s",
      "index.codec": "best_compression"
    }
  }
}
```

```json
PUT _component_template/logs_mappings
{
  "template": {
    "mappings": {
      "properties": {
        "@timestamp": { "type": "date" },
        "service": {
          "properties": {
            "name": { "type": "keyword" },
            "environment": { "type": "keyword" }
          }
        },
        "log": {
          "properties": {
            "level": { "type": "keyword" }
          }
        },
        "http": {
          "properties": {
            "method": { "type": "keyword" },
            "status_code": { "type": "short" },
            "latency_ms": { "type": "float" }
          }
        },
        "client": {
          "properties": {
            "ip": { "type": "ip" }
          }
        },
        "message": { "type": "text" },
        "tags": { "type": "keyword" }
      }
    }
  }
}
```

```json
PUT _index_template/logs_template
{
  "index_patterns": ["logs-*"],
  "data_stream": {},
  "composed_of": ["logs_settings", "logs_mappings"],
  "priority": 200,
  "_meta": {
    "description": "Data stream template for application logs"
  }
}
```

Now create (or simply write to) a matching data stream:

```json
PUT _data_stream/logs-app-prod

POST logs-app-prod/_doc
{
  "@timestamp": "2026-12-25T05:30:00Z",
  "service": { "name": "checkout-api", "environment": "prod" },
  "log": { "level": "INFO" },
  "message": "GET /api/v1/orders 200 18.4ms client=10.20.30.40"
}
```

Inspect the data stream and its hidden backing indices:

```json
GET _data_stream/logs-app-prod
GET _cat/indices/.ds-logs-app-prod-*?v
```

Note on mutating documents in a Data Stream: direct `UPDATE` or `DELETE` calls against `logs-app-prod` fail because data streams are append-only. If you must fix or remove a specific document (for example, GDPR deletion), target the specific hidden backing index directly (`.ds-logs-app-prod-2026.12.25-000001`) or use `POST logs-app-prod/_delete_by_query`.

---

## 2. Ingest Pipelines

### 2.1 Execution Model

An **Ingest Pipeline** executes a sequential list of lightweight document transformations **inside Elasticsearch** before a document is indexed into a Lucene shard:

```text
  Client / Filebeat ---> Coordinating Node ---> Ingest Node (Pipeline Processors) ---> Primary Shard (Lucene)
```

- Ingest pipelines run on nodes possessing the `ingest` role (by default, multi-role nodes carry `ingest`, though large clusters often isolate dedicated `ingest` nodes to keep heavy parsing CPU away from `data` nodes).
- Because documents are transformed **before** indexing, parsed fields are properly typed, mapped, and indexed into the inverted index and doc values.
- Pipelines can be invoked per request (`?pipeline=parse_logs`), via `index.default_pipeline` (applied when the request omits a pipeline), or via `index.final_pipeline` (always runs last, even if the client specifies another pipeline).

### 2.2 Common Processors and Error Handling

| Processor | Purpose | Key Tip |
| --- | --- | --- |
| `grok` | Extract structured fields from unstructured text using regex patterns | Anchor patterns (`^`) or prefer `dissect` when delimiters are fixed to avoid catastrophic backtracking |
| `date` | Parse a string timestamp into `@timestamp` (or custom `target_field`) | Always include `formats` and explicit `timezone` if source lacks offset |
| `set` | Create or overwrite a field (supports mustache templates `{{field}}`) | Use `override: false` to supply defaults without clobbering existing values |
| `remove` | Strip temporary/raw fields after parsing | Set `ignore_missing: true` to avoid pipeline errors on sparse events |
| `lowercase` | Normalize casing for keyword fields (`service.name`, `log.level`) | Keeps `term` queries and aggregations deterministic |
| `split` | Split a delimited string into an array field | Useful for CSV tags (`"auth,pci,edge"` -> `["auth", "pci", "edge"]`) |
| `script` | Run inline or stored Painless logic for custom computation | Guard against `null` fields before calling methods on `ctx` |
| `on_failure` | Catch processor or pipeline exceptions | Route failed documents to a dead-letter index (`set` `_index`) or tag them instead of dropping data silently |

### 2.3 Complete Example: `parse_logs` Pipeline

This pipeline parses an unstructured web-service log line, converts the timestamp, normalizes fields, splits comma-separated tags, computes a `slow_request` flag with Painless, removes scratch fields, and captures failures cleanly into a quarantine index name.

```json
PUT _ingest/pipeline/parse_logs
{
  "description": "Parse application logs, normalize fields, classify latency, and tag failures",
  "processors": [
    {
      "grok": {
        "field": "message",
        "patterns": [
          "^%{TIMESTAMP_ISO8601:raw_ts} %{LOGLEVEL:log.level} %{WORD:http.method} %{URIPATHPARAM:url.path} %{NUMBER:http.status_code:int} %{NUMBER:http.latency_ms:float}ms client=%{IP:client.ip}(?: tags=%{DATA:raw_tags})?$"
        ],
        "ignore_missing": false
      }
    },
    {
      "date": {
        "field": "raw_ts",
        "target_field": "@timestamp",
        "formats": ["ISO8601", "yyyy-MM-dd HH:mm:ss.SSS"],
        "timezone": "UTC"
      }
    },
    {
      "lowercase": {
        "field": "log.level",
        "ignore_missing": true
      }
    },
    {
      "set": {
        "field": "event.dataset",
        "value": "app.http",
        "override": false
      }
    },
    {
      "split": {
        "field": "raw_tags",
        "separator": ",",
        "target_field": "tags",
        "ignore_missing": true
      }
    },
    {
      "script": {
        "lang": "painless",
        "source": """
          if (ctx.http != null && ctx.http.latency_ms != null) {
            ctx.http.slow_request = ctx.http.latency_ms >= params.threshold_ms;
          }
          if (ctx.tags != null) {
            ctx.tags = ctx.tags.stream().map(t -> t.trim().toLowerCase()).collect(Collectors.toList());
          }
        """,
        "params": {
          "threshold_ms": 250.0
        }
      }
    },
    {
      "remove": {
        "field": ["raw_ts", "raw_tags"],
        "ignore_missing": true
      }
    }
  ],
  "on_failure": [
    {
      "set": {
        "field": "error.message",
        "value": "{{ _ingest.on_failure_message }}"
      }
    },
    {
      "set": {
        "field": "error.processor_type",
        "value": "{{ _ingest.on_failure_processor_type }}"
      }
    },
    {
      "set": {
        "field": "tags",
        "value": ["ingest_failure"]
      }
    },
    {
      "set": {
        "field": "_index",
        "value": "logs-ingest-failed-{{ _index }}"
      }
    }
  ]
}
```

### 2.4 Safely Testing Pipelines with `_simulate`

Never attach an untested pipeline to production traffic. The `_simulate` API runs documents through the pipeline purely in memory without writing anything to an index. Add `?verbose=true` to inspect the exact document state after every single processor:

```json
POST _ingest/pipeline/parse_logs/_simulate?verbose=true
{
  "docs": [
    {
      "_index": "logs-app-prod",
      "_source": {
        "message": "2026-12-25T05:30:00Z INFO POST /api/v1/checkout 201 312.5ms client=192.0.2.10 tags=payments, PCI ,edge"
      }
    },
    {
      "_index": "logs-app-prod",
      "_source": {
        "message": "malformed line that should trigger on_failure"
      }
    }
  ]
}
```

You can also simulate an **unsaved** pipeline definition inline (passing `"pipeline": { ... }` alongside `"docs": [...]` to `POST _ingest/pipeline/_simulate`) during CI/CD checks before overwriting the live pipeline.

Attach the validated pipeline via a component template so every new backing index inherits it:

```json
PUT _component_template/logs_pipeline_binding
{
  "template": {
    "settings": {
      "index.default_pipeline": "parse_logs"
    }
  }
}
```

---

## 3. Performance and Resource Tuning

### 3.1 JVM Heap Sizing and the 31 GB Compressed OOPs Boundary

Two rules govern Elasticsearch memory sizing:

1. **Set JVM heap (`-Xms` and `-Xmx`) to at most 50% of physical RAM**, with `-Xms` equal to `-Xmx` so the JVM never pauses to resize heap at runtime.
2. **Never set JVM heap above ~31 GB** (specifically stay below the JVM Compressed Ordinary Object Pointers threshold, which sits around 32 GB depending on JVM vendor, alignment, and GC settings).

Why is crossing ~32 GB counterproductive even on a 128 GB or 256 GB server?

- **Compressed OOPs**: On a 64-bit JVM, object references normally require 8 bytes (64 bits). Below ~32 GB, HotSpot compresses object references into **32-bit offsets** (4 bytes) shifted by 3 bits (8-byte object alignment), allowing 32-bit pointers to address up to 32 GB.
- Crossing the threshold disables Compressed OOPs (`UseCompressedOops = false`). Every pointer immediately doubles from 4 bytes to 8 bytes. As a result, a 36 GB or 40 GB heap actually holds **fewer Java objects** than a 31 GB heap while incurring worse CPU cache locality and longer Garbage Collection (GC) pauses. You only break even near ~48 GB, and by then GC pauses become far harder to bound.
- **OS Page Cache for Lucene**: Lucene relies heavily on memory-mapped files (`mmap`) and the Linux/OS page cache to serve hot inverted index segments, FST term dictionaries, doc values, and HNSW vector graphs straight from RAM. Memory kept in the OS page cache never triggers JVM GC pauses. Leaving 50% to 75% of a 128 GB host (for example, 31 GB heap + 97 GB OS/page cache) makes Elasticsearch drastically faster than giving 64 GB or 96 GB to the JVM.

Verify Compressed OOPs is active on every running node:

```json
GET _nodes/jvm?filter_path=nodes.*.name,nodes.*.jvm.mem.heap_max,nodes.*.jvm.using_compressed_ordinary_object_pointers
```

Configure explicit heap (if overriding ES 8.x automatic sizing) in `/etc/elasticsearch/jvm.options.d/heap.options`:

```text
-Xms31g
-Xmx31g
```

Always disable swap (or set `bootstrap.memory_lock: true` with `vm.swappiness=1`) because swapping even a few hundred megabytes of JVM heap pages causes multi-second GC stop-the-world pauses that trigger node disconnects.

### 3.2 Indexing Throughput Tuning

Default index settings favor near-real-time visibility (1-second refresh) and immediate durability (1 replica). During heavy logging or large one-time bulk backfills, adjust these levers deliberately:

| Setting / Pattern | Default | Bulk / High-Throughput Setting | Trade-off |
| --- | --- | --- | --- |
| `index.refresh_interval` | `"1s"` | `"30s"` (steady ingestion) or `"-1"` (initial backfill) | Delays search visibility until refresh; drastically reduces tiny segment creation and merge churn |
| `index.number_of_replicas` | `1` | `0` during initial backfill, restore to `1`+ after | Zero redundancy during backfill; eliminates duplicate indexing CPU and network replication |
| Document `_id` strategy | Auto-generated if omitted | Omit `_id` (let ES auto-generate) | Auto-generated IDs skip Lucene existence/version lookups, turning writes into pure appends |
| `index.codec` | `"default"` (LZ4) | `"best_compression"` | Cuts stored field disk usage (higher CPU during merges/reads). ES 8.x uses DEFLATE for `best_compression`; newer Lucene/ES builds also support ZSTD profiles where configured |
| `_bulk` batch size | N/A | 5 MB - 15 MB per request (often 1,000 - 5,000 small docs) | Avoid giant 100 MB bulk requests that spike heap buffers and trip circuit breakers |
| `index.translog.durability` | `"request"` | `"async"` + `sync_interval: "5s"` (backfill only if source is replayable) | Risks losing up to `sync_interval` of acknowledged writes on an abrupt node crash |

Example bulk-load preparation and post-load restoration:

```json
PUT orders_backfill
{
  "settings": {
    "number_of_shards": 4,
    "number_of_replicas": 0,
    "refresh_interval": "-1",
    "codec": "best_compression"
  }
}
```

After the backfill finishes:

```json
PUT orders_backfill/_settings
{
  "index": {
    "refresh_interval": "1s",
    "number_of_replicas": 1
  }
}

POST orders_backfill/_refresh
```

### 3.3 Shard Sizing Rule of Thumb and Oversharding

Shards are **not free**: every single shard is a standalone Lucene index with its own segments, write buffers, FSTs, doc value structures, translog, file descriptors, and cluster-state metadata tracked by the master node.

Practical sizing rules:

- **Target shard size**: **10 GB to 50 GB per shard**.
  - For low-latency search indices, aim near 10 GB - 30 GB.
  - For high-volume logs and metrics, aim near 30 GB - 50 GB.
  - Above ~50 GB, shard recovery and relocation across nodes slow down noticeably.
- **Heap-to-shard ratio**: Keep **<= 20 shards per GB of JVM heap** on any data node.
  - Example: a node with 30 GB heap should generally hold at most ~600 shards (primaries + replicas combined).
  - Elasticsearch enforces a safety cap via `cluster.max_shards_per_node` (default `1000`). Raising this limit hides the symptom while worsening GC and cluster instability.

Symptoms of oversharding (hundreds or thousands of tiny 50 MB shards):

- High idle JVM heap consumption with almost no traffic.
- Slow cluster state updates when adding fields or mappings.
- High query latency because a single search spawns tasks across dozens of tiny shards, saturating the `search` thread pool queue.
- Poor compression ratio (small shards cannot compress term dictionaries or fields as effectively as larger segments).

### 3.4 Circuit Breakers

Elasticsearch protects nodes from `OutOfMemoryError` (OOM) crashes using **circuit breakers**. Before executing an expensive allocation (such as loading fielddata, parsing a huge aggregation bucket tree, or buffering inflight HTTP requests), the breaker estimates memory cost and rejects the request with `CircuitBreakingException` (HTTP 429) if the threshold would be exceeded.

| Circuit Breaker Setting | Default | Protects Against |
| --- | --- | --- |
| `indices.breaker.total.limit` | `95%` (with `use_real_memory: true`) | Parent breaker checking **real JVM heap usage** across all child breakers combined |
| `indices.breaker.fielddata.limit` | `40%` of heap | Unbounded fielddata loading (e.g., sorting/aggregating on `text` fields with `fielddata: true`) |
| `indices.breaker.request.limit` | `60%` of heap | Per-request memory structures (massive `terms` aggregations, nested buckets, scripts) |
| `network.breaker.inflight_requests.limit` | `100%` of heap | Too many concurrent large `_bulk` or `_search` HTTP payloads queued in memory |
| `indices.breaker.accounting.limit` | `100%` of heap | Long-lived Lucene segment memory held in heap |

Inspect circuit breaker trips and estimated usage:

```json
GET _nodes/stats/breaker?human
```

Never blindly raise `indices.breaker.total.limit` to `99%` to silence `CircuitBreakingException`. Instead, check `tripped` counts per breaker:

- `fielddata` trips -> map fields as `keyword`, disable `fielddata`, or inspect `GET _nodes/stats/indices/fielddata?fields=*`.
- `request` trips -> reduce aggregation `size`, break wide date ranges into smaller queries, or use `composite` aggregations for pagination.
- `parent` / `total` trips -> look for concurrent expensive queries, oversized `_bulk` batches, oversharding, or simply under-provisioned heap/nodes.

---

## 4. Snapshots, Restore, and SLM

### 4.1 Why Segment-Level Snapshots Beat Filesystem Copies

A common beginner mistake is backing up Elasticsearch by running `tar` or `rsync` against `/var/lib/elasticsearch/data`. That approach is **unsafe** and unsupported:

- Lucene files and translogs are actively mutated while nodes run; copying them mid-flush produces inconsistent checksums and missing `segments_N` generations.
- Cluster metadata (index templates, mappings, shard allocation state, security indices) is synchronized via the master quorum and cannot be captured safely by copying one node at a time.

Elasticsearch **Snapshots** work incrementally at the **Lucene segment file level**:

- Because flushed Lucene segments are **immutable**, the first snapshot copies all segments belonging to each shard into the repository.
- Subsequent snapshots inspect which segment files already exist in the repository and copy **only newly created segments** (plus updated metadata).
- Deleting an older snapshot removes only metadata and segment files no longer referenced by any remaining snapshot; shared segments stay intact.

### 4.2 Supported Repositories and Registration

Production clusters should store snapshots in object storage (S3, GCS, Azure Blob) or a highly available shared filesystem mounted at the exact same path on every master and data node (configured via `path.repo` in `elasticsearch.yml`).

Example 1: Shared filesystem repository (requires `path.repo: ["/mnt/es_snapshots"]` in `elasticsearch.yml` on all nodes):

```json
PUT _snapshot/my_repo
{
  "type": "fs",
  "settings": {
    "location": "/mnt/es_snapshots/prod_cluster",
    "compress": true
  }
}
```

Example 2: Amazon S3 repository (using the built-in `repository-s3` plugin/integration; credentials should be placed in `elasticsearch-keystore` rather than plaintext JSON):

```json
PUT _snapshot/my_s3_repo
{
  "type": "s3",
  "settings": {
    "bucket": "company-es-snapshots-prod",
    "region": "us-east-1",
    "base_path": "clusters/logs-01"
  }
}
```

Always verify that every master and data node can read, write, and delete inside the repository:

```json
POST _snapshot/my_repo/_verify
```

### 4.3 Taking, Checking, and Restoring Snapshots

Create a snapshot synchronously (useful in scripts) or asynchronously (omit `wait_for_completion` for multi-terabyte clusters):

```json
PUT _snapshot/my_repo/snap_1?wait_for_completion=true
{
  "indices": "logs-*,orders-*",
  "ignore_unavailable": true,
  "include_global_state": false
}
```

Check snapshot history and progress:

```json
GET _snapshot/my_repo/_all
GET _snapshot/my_repo/snap_1/_status
```

Restore an index to a **renamed** index (ideal for safe recovery comparisons without overwriting live production data):

```json
POST _snapshot/my_repo/snap_1/_restore
{
  "indices": "orders-2026",
  "ignore_unavailable": true,
  "include_global_state": false,
  "rename_pattern": "orders-(.+)",
  "rename_replacement": "restored_orders_$1",
  "index_settings": {
    "index.number_of_replicas": 0
  }
}
```

Once validated, remove the old snapshot safely with `DELETE _snapshot/my_repo/snap_1`.

### 4.4 Snapshot Lifecycle Management (SLM)

Just as ILM automates index tiers, **Snapshot Lifecycle Management (SLM)** automates scheduled backups and retention pruning:

```json
PUT _slm/policy/daily-snapshots
{
  "schedule": "0 30 1 * * ?",
  "name": "<daily-snap-{now/d}>",
  "repository": "my_s3_repo",
  "config": {
    "indices": ["logs-*", "orders-*"],
    "include_global_state": true,
    "ignore_unavailable": true
  },
  "retention": {
    "expire_after": "30d",
    "min_count": 5,
    "max_count": 50
  }
}
```

Notice the Quartz cron expression (`0 30 1 * * ?` runs daily at 01:30 UTC), date-math naming (`<daily-snap-{now/d}>`), and guardrails (`min_count: 5` prevents retention from deleting your only good backups even if the scheduler pauses for a month).

Operational commands for SLM:

```json
POST _slm/policy/daily-snapshots/_execute
GET _slm/policy/daily-snapshots
GET _slm/stats
```

---

## 5. The ELK / Elastic Stack

### 5.1 End-to-End Architecture

```text
  [App Servers / Hosts / K8s]
     |-- Elastic Agent (Fleet-managed) or Beats (Filebeat, Metricbeat, Packetbeat, Auditbeat)
     v
  [Optional Buffer: Kafka / Redis]
     |
     v
  [Logstash]  <--- Optional heavy ETL, multi-source joins, non-ES outputs, persistent disk queue
     |
     v
  [Elasticsearch]  (Ingest Nodes -> Data Nodes: hot/warm/cold/frozen -> Master Quorum)
     |
     v
  [Kibana]  (Discover, Lens, Dashboards, Dev Tools, Stack Management, Fleet, Alerting)
```

Role of each component:

- **Beats / Elastic Agent**: Lightweight edge shippers running directly on servers or Kubernetes DaemonSets.
  - Single-purpose **Beats** (Filebeat for logs, Metricbeat for CPU/mem/DB metrics, Packetbeat for network flows, Auditbeat for security events).
  - **Elastic Agent** unifies Beats capabilities under a single binary centrally configured via **Fleet** in Kibana.
- **Logstash**: JVM-based ETL pipeline engine designed for complex parsing, stateful cross-event filters, external enrichment (JDBC, Memcached, Redis), multiple inputs (Kafka, syslog, HTTP, S3), and routing to **multiple outputs** (Elasticsearch plus S3 archive or SIEM).
- **Elasticsearch**: Distributed search, storage, aggregation, and inline ingest-pipeline execution engine.
- **Kibana**: Web UI for exploration (**Discover**), drag-and-drop visualizations (**Lens**), interactive REST console (**Dev Tools**), ILM/SLM/template management (**Stack Management**), and Fleet agent control.

### 5.2 When to Replace Logstash with Elasticsearch Ingest Pipelines

Running Logstash adds another stateful JVM tier to monitor, size, and patch. For many modern workloads, shipping directly from Elastic Agent / Filebeat into **Elasticsearch Ingest Pipelines** is simpler and cheaper.

| Criterion | Elasticsearch Ingest Pipelines | Logstash |
| --- | --- | --- |
| Primary destination | Elasticsearch only | Multiple destinations (ES, S3, Kafka, Splunk, email) |
| Data inputs | HTTP / Beats / Elastic Agent pushing to ES | Diverse inputs (JDBC polling, TCP/UDP syslog, Kafka, S3, files) |
| Transform complexity | Stateless per-document (`grok`, `dissect`, `date`, `geoip`, `enrich`, Painless) | Stateful/heavy (multiline across complex protocols, `aggregate`, external lookups, Ruby filters) |
| Buffering / backpressure | Relies on upstream shipper or Kafka queue | Built-in **Persistent Queues** on local disk and Dead Letter Queues (DLQ) |
| Operational footprint | Zero extra middleware to deploy (optionally dedicate `ingest` nodes) | Extra JVM fleet to deploy, scale, monitor, and upgrade |
| Throughput isolation | Shares cluster unless dedicated `ingest` nodes are deployed | Naturally isolates heavy parsing CPU from ES data nodes |

Rule of thumb: Start with **Elastic Agent / Filebeat -> Elasticsearch Ingest Pipeline**. Introduce **Logstash** (or Kafka + Logstash) when you need multi-sink fan-out, durable buffering outside the ES cluster, legacy protocol ingestion (syslog/SNMP/JDBC), or heavy stateful enrichment.

---

## 6. Cluster Monitoring and Troubleshooting Runbook

### 6.1 Essential `_cat` Inspection Commands

The `_cat` APIs return compact, human-readable tabular views ideal during live incidents.

```text
# 1. Cluster status, node count, active shards, pending tasks
GET _cat/health?v

# 2. Node roles, JVM heap %, RAM %, CPU, load, disk %, shard count
GET _cat/nodes?v&h=name,node.role,heap.percent,ram.percent,cpu,load_1m,disk.used_percent,shards&s=name

# 3. Largest indices first, with health, primary/replica counts, doc counts, disk size
GET _cat/indices?v&s=store.size:desc&h=health,status,index,pri,rep,docs.count,docs.deleted,store.size,pri.store.size

# 4. Find unassigned or initializing shards immediately
GET _cat/shards?v&h=index,shard,prirep,state,docs,store,node,unassigned.reason&s=state:desc

# 5. Thread pool saturation and rejections (critical for HTTP 429 triage)
GET _cat/thread_pool/write,search?v&h=node_name,name,active,queue,rejected,completed
```

Sample output of `GET _cat/nodes?v`:

```text
name    node.role heap.percent ram.percent cpu load_1m disk.used_percent shards
es-01   cdfhilmr  64           98          32  1.84    71.2              218
es-02   cdfhilmr  61           97          28  1.52    69.8              216
es-03   cdfhilmr  59           98          26  1.40    68.4              216
```

(High `ram.percent` of 97-98% is **normal and healthy** in Elasticsearch because Linux fills unused RAM with the OS page cache for Lucene. Watch `heap.percent`, not `ram.percent`.)

### 6.2 Interpreting Cluster Health Colors

| Color | Meaning | Data Availability | Common Cause |
| --- | --- | --- | --- |
| **Green** | All primary and replica shards are `STARTED` and allocated | 100% available and redundant | Normal healthy cluster |
| **Yellow** | All primary shards are allocated, but >= 1 **replica** shard is `UNASSIGNED` | 100% readable/writable, reduced fault tolerance | Single-node cluster with `number_of_replicas: 1`; a data node temporarily went down; disk watermark blocked replica placement |
| **Red** | At least one **primary** shard is `UNASSIGNED` | **Partial or complete outage** for affected indices | Disk failure; multiple nodes down simultaneously; corrupted shard; node left cluster before recovery finished |

On a **single-node** development cluster, Elasticsearch never places a replica shard on the same node as its primary shard. Creating an index with default `number_of_replicas: 1` immediately turns the cluster **yellow**. Fix it in dev by setting replicas to `0`:

```json
PUT my_dev_index/_settings
{
  "index": {
    "number_of_replicas": 0
  }
}
```

### 6.3 Diagnosing Unassigned Shards with `_cluster/allocation/explain`

Never guess why a shard is stuck `UNASSIGNED`. Ask the cluster master directly:

```json
GET _cluster/allocation/explain
```

To inspect a specific shard:

```json
GET _cluster/allocation/explain
{
  "index": "logs-app-prod-000014",
  "shard": 0,
  "primary": false
}
```

Typical reasons returned inside `node_allocation_decisions`:

- `NO_VALID_SHARD_COPY` / `PRIMARY_FAILED`: Missing node holding the last known good primary copy. Bring the missing node back online before forcing empty allocation (which permanently discards data).
- `ALLOCATION_FAILED`: Repeated shard open/recovery failures (check `allocate_explanation` stack trace). After fixing the root cause (e.g., disk full or permission issue), call `POST _cluster/reroute?retry_failed=true`.
- `DISK_THRESHOLD`: Node crossed the low (85%) or high (90%) disk watermark.
- `SAME_SHARD`: No additional node exists to hold the replica away from its primary (common single-node Yellow).
- `FILTER`: Index routing filter (`_tier_preference` or custom attribute) matches no eligible online nodes.
- `NODE_LEFT` / `DANGLING`: Check `cluster.routing.allocation.enable` is `"all"` and verify all expected nodes joined via `GET _cat/nodes?v`.

### 6.4 Handling HTTP 429 (`EsRejectedExecutionException`)

When indexing or search concurrency exceeds what nodes can drain, work piles up inside fixed-size thread-pool queues (`write` default queue size is `10000`; `search` default queue size is `1000`). Once a queue fills, Elasticsearch immediately rejects incoming work with HTTP `429 Too Many Requests` (`EsRejectedExecutionException`).

Troubleshooting sequence:

1. Check cumulative and live rejections:
   ```text
   GET _cat/thread_pool/write,search?v&h=node_name,name,active,queue,rejected,completed
   ```
   Wait 15 seconds and run it again to verify whether `rejected` is actively increasing or only reflects a past spike.
2. Check for hot spots / slow hardware:
   - Is one data node doing all writes because a shard count is skewed (`shards` column in `_cat/nodes?v`)?
   - Are GC pauses freezing a node? Inspect `GET _nodes/stats/jvm?filter_path=nodes.*.jvm.gc.collectors.old`.
   - Is disk I/O pegged during merges or snapshots?
3. Mitigate properly:
   - **Never** wildly expand thread pool queue sizes (larger queues just turn fast 429 backpressure into OOM crashes and cascading timeouts).
   - Add **exponential backoff with jitter** in indexing clients on HTTP 429 and bulk item status `429` (Elasticsearch bulk API returns HTTP `200` at the envelope level even when individual items fail with `429` — always inspect `errors: true` and per-item `status`!).
   - Optimize indexing settings (`refresh_interval: "30s"`, 5-15 MB bulk batches, auto-generated IDs).
   - For search rejections: inspect slow queries via slowlog, eliminate expensive wildcard/leading-regex/high-cardinality `terms` aggregations, or add data nodes / replicas to scale read capacity horizontally.

### 6.5 Disk Watermarks and `read_only_allow_delete` Locks

Elasticsearch guards against completely filling a node's disk (which corrupts Lucene commits and wedges the node) using three progressive disk watermark thresholds:

| Watermark Setting | Default | Action Taken |
| --- | --- | --- |
| `cluster.routing.allocation.disk.watermark.low` | `85%` | Stops allocating **new** shards (replicas or newly created primaries) to the node |
| `cluster.routing.allocation.disk.watermark.high` | `90%` | Actively **relocates existing shards** away from the node to healthier nodes |
| `cluster.routing.allocation.disk.watermark.flood_stage` | `95%` | Applies `index.blocks.read_only_allow_delete: true` to every index with a shard on that node (writes fail with `FORBIDDEN/12/index read-only / allow delete (api)`) |

Once `flood_stage` trips, clients receive:

```text
ClusterBlockException: index [logs-app-prod] blocked by: [FORBIDDEN/12/index read-only / allow delete (api)]
```

Recovery runbook:

1. Identify which node(s) crossed the threshold:
   ```text
   GET _cat/allocation?v&s=disk.percent:desc
   ```
2. **Free disk space first** — the block specifically allows `DELETE` requests so you can delete obsolete indices, reduce unnecessary replicas, or expand the attached disk volume. Check largest indices with `GET _cat/indices?v&s=store.size:desc`.
3. Once disk usage drops **below the `high` watermark (90%)**, modern Elasticsearch (7.4+ / 8.x) automatically releases the `read_only_allow_delete` block. If an index remains locked (older version, custom block, or confirming immediately), clear the block explicitly:
   ```json
   PUT logs-app-prod/_settings
   {
     "index.blocks.read_only_allow_delete": null
   }
   ```
   (To clear across all affected indices in an emergency after verifying free disk space, use `PUT _all/_settings`.)
4. If the cluster is temporarily stuck with no indices you can delete immediately and disk space is still above 95% on a large volume (e.g., 4 TB disk with 180 GB free), you can temporarily override watermarks to absolute byte sizes (`100gb` / `50gb` / `20gb`) while scaling storage — and then **reset them back to defaults** immediately afterward:
   ```json
   PUT _cluster/settings
   {
     "transient": {
       "cluster.routing.allocation.disk.watermark.low": "85%",
       "cluster.routing.allocation.disk.watermark.high": "90%",
       "cluster.routing.allocation.disk.watermark.flood_stage": "95%"
     }
   }
   ```
5. Verify writes succeed and cluster health returns to `green`.
