# Module 4: Aggregations and Data Modeling

Elasticsearch is both a full-text search engine and a real-time distributed analytics engine. While queries select and rank matching documents, **aggregations** summarize, slice, bucket, and compute statistics over the matching document set in the same round trip. Because Elasticsearch does not support arbitrary SQL `JOIN`s at runtime without steep performance penalties, **data modeling** determines whether your queries and aggregations run in 15 milliseconds or time out under cluster memory pressure.

Every example targets Elasticsearch **8.x** and uses the Python `elasticsearch` 8.x SDK.

## Table of Contents

1. [Aggregations Architecture](#1-aggregations-architecture)
2. [Metric Aggregations](#2-metric-aggregations)
3. [Bucket Aggregations](#3-bucket-aggregations)
4. [Pipeline Aggregations](#4-pipeline-aggregations)
5. [Data Modeling Patterns in Elasticsearch](#5-data-modeling-patterns-in-elasticsearch)
6. [Complete Runnable Python Client (ES 8.x)](#6-complete-runnable-python-client-es-8x)
7. [Summary and Key Takeaways](#7-summary-and-key-takeaways)

---

## 0. Example Index Schema (`orders`)

We use an e-commerce `orders` index with root fields and a `nested` array of line items so metric, bucket, pipeline, and nested aggregations operate on realistic data.

```json
PUT /orders
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1
  },
  "mappings": {
    "properties": {
      "order_id": { "type": "keyword" },
      "customer_id": { "type": "keyword" },
      "region": { "type": "keyword" },
      "channel": { "type": "keyword" },
      "status": { "type": "keyword" },
      "order_total": { "type": "double" },
      "converted": { "type": "boolean" },
      "latency_ms": { "type": "integer" },
      "created_at": { "type": "date" },
      "items": {
        "type": "nested",
        "properties": {
          "sku": { "type": "keyword" },
          "category": { "type": "keyword" },
          "unit_price": { "type": "double" },
          "quantity": { "type": "integer" }
        }
      }
    }
  }
}
```

---

## 1. Aggregations Architecture

### 1.1 Three Families of Aggregations

Every aggregation in Elasticsearch belongs to one of three categories:

1. **Metric aggregations**: Extract numeric values from documents and compute statistics (`avg`, `sum`, `min`, `max`, `cardinality`, `percentiles`, `top_hits`).
2. **Bucket aggregations**: Group documents into named buckets based on field values, numeric ranges, time intervals, or filters (`terms`, `histogram`, `date_histogram`, `range`, `filters`, `nested`, `composite`).
3. **Pipeline aggregations**: Consume the output of *other* aggregations (ratios, moving averages, derivatives, bucket filtering, bucket sorting) rather than scanning raw documents.

Aggregations compose as a **tree**: a bucket aggregation can contain nested sub-aggregations (either more buckets or metrics).

### 1.2 Pure Analytics: Setting `"size": 0`

When you only need aggregation results (dashboards, reports, counts, facet panels), always set `"size": 0` at the root of the request:

- Skips fetching and deserializing `_source` JSON for the top 10 hits (the **fetch phase** is skipped completely).
- Eliminates coordinator hit-merge sorting and reduces response payload size.
- Makes the request eligible for the **Shard Request Cache** (enabled by default for requests with `size: 0` when the query uses rounded/deterministic values like `now-7d/d`).

If you also do not need an exact total count above 10,000 hits, leave `track_total_hits` at default (or set `"track_total_hits": false` when only aggs matter).

### 1.3 Why Aggregations Rely on `doc_values` (Not the Inverted Index)

The **inverted index** answers: *"Given term `electronics`, which documents contain it?"*

Aggregations ask the **opposite** question: *"Given matching documents `{2, 7, 15, ...}`, what are their `category` and `order_total` values?"*

Scanning the inverted index backward would be catastrophically slow. Therefore, at index time, Lucene writes a columnar on-disk structure called **`doc_values`** alongside the inverted index for `keyword`, numeric, boolean, date, `ip`, and `geo_point` fields:

```text
Inverted Index (for Search)            doc_values (Columnar, for Sort & Aggs)
---------------------------            --------------------------------------
"east"  -> [doc 1, doc 4]              doc 1 -> region: "east", total: 120.50
"west"  -> [doc 2, doc 3]              doc 2 -> region: "west", total:  84.00
                                       doc 3 -> region: "west", total: 210.00
                                       doc 4 -> region: "east", total:  45.00
```

Key architectural properties of `doc_values`:
- Stored **on disk**, read through the **OS file-system page cache** (off-heap!), so large aggregations do not blow up JVM garbage collection.
- **Disabled for `text` fields**: Analyzed prose has no single column value, so running `terms` on a `text` field fails with `Fielddata is disabled on [field] in [index]`. Enabling `fielddata: true` forces Lucene to uninvert the entire inverted index into **JVM heap memory** — almost always a mistake. Use a `.keyword` sub-field instead.

### 1.4 Distributed Execution Flow

```text
Client -> Coordinator Node
             |-- sends query + agg tree --> Shard 0 (computes partial agg via doc_values)
             |-- sends query + agg tree --> Shard 1 (computes partial agg via doc_values)
             |-- sends query + agg tree --> Shard 2 (computes partial agg via doc_values)
             |<-- merges partial bucket/metric states on Coordinator -> JSON Response
```

Every shard evaluates the `query` scope first, executes aggregations **only on documents matching that query**, and sends compact partial results back to the coordinating node, which merges them into the final response.

---

## 2. Metric Aggregations

### 2.1 Single-Value and Multi-Value Statistics

- **Single-value**: `min`, `max`, `sum`, `avg`, `value_count` (counts non-null values, including duplicates across arrays).
- **Multi-value**:
  - `stats`: returns `count`, `min`, `max`, `avg`, and `sum` in a single pass.
  - `extended_stats`: adds `sum_of_squares`, `variance`, `variance_population`, `std_deviation`, and `std_deviation_bounds` (useful for anomaly detection).

```json
POST /orders/_search
{
  "size": 0,
  "query": {
    "term": { "status": "completed" }
  },
  "aggs": {
    "revenue_stats": {
      "extended_stats": {
        "field": "order_total",
        "sigma": 2
      }
    }
  }
}
```

### 2.2 `cardinality` (HyperLogLog++)

Computing an **exact** distinct count (`COUNT(DISTINCT user_id)`) across 100 million documents in a distributed cluster requires shipping every unique ID across the network and holding huge hash sets in RAM.

Elasticsearch uses **HyperLogLog++ (HLL++)**, a probabilistic sketch algorithm that hashes each value and estimates unique cardinality from the maximum count of leading zeros in the hash bitstreams — using tiny, **bounded memory**!

- **`precision_threshold`** (default `3000`, maximum `40000`):
  - Counts **below** `precision_threshold` are nearly exact (within ~0–1%).
  - Above the threshold, accuracy degrades gracefully with small relative error (typically < 1–5% depending on setting).
  - Approximate per-bucket memory cost: **`precision_threshold * 8` bytes** (at default `3000`, ~24 KB per bucket; at `40000`, ~320 KB per bucket).
  - **Danger**: Nesting `cardinality` with `precision_threshold: 40000` inside a `terms` agg returning 10,000 buckets allocates `10,000 * 320 KB = 3.2 GB` of memory across shards for one query!

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "unique_customers": {
      "cardinality": {
        "field": "customer_id",
        "precision_threshold": 10000
      }
    }
  }
}
```

### 2.3 `percentiles` (TDigest)

Averages hide tail latency (a handful of 10-second timeouts barely nudge the mean). `percentiles` computes quantiles such as `p50` (median), `p95`, and `p99` using the **TDigest** algorithm.

TDigest clusters values into adaptive centroids: centroids near the extreme tails (`p1`, `p99`, `p99.9`) stay tiny for high precision, while centroids near the center merge more aggressively.

- **`percents`**: Defaults to `[1, 5, 25, 50, 75, 95, 99]`.
- **`tdigest.compression`** (default `100`): Controls accuracy vs. memory/CPU. Higher compression (e.g., `200`–`500`) narrows tail error at higher memory cost (`~20 * compression` centroids worst case).
- **`keyed`**: Set `false` to return an array of `{key, value}` objects instead of a string-keyed map (easier for many JSON parsers).

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "latency_pct": {
      "percentiles": {
        "field": "latency_ms",
        "percents": [50, 95, 99, 99.9],
        "tdigest": { "compression": 200 },
        "keyed": false
      }
    }
  }
}
```

### 2.4 `top_hits`

`top_hits` returns the top-N actual documents inside each bucket — the Elasticsearch equivalent of SQL `ROW_NUMBER() OVER (PARTITION BY group ORDER BY ts DESC) <= N`. Common uses include deduplication (showing the latest order per customer) or displaying top 3 products per category.

**Caution**: Never combine large `top_hits.size` with large parent `terms.size`, as memory grows multiplicatively (`parent_buckets * top_hits.size`). Always restrict `_source` to only required columns.

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "latest_order_per_customer": {
      "terms": { "field": "customer_id", "size": 10 },
      "aggs": {
        "latest": {
          "top_hits": {
            "size": 1,
            "sort": [{ "created_at": { "order": "desc" } }],
            "_source": ["order_id", "order_total", "status", "created_at"]
          }
        }
      }
    }
  }
}
```

---

## 3. Bucket Aggregations

### 3.1 `terms` and the Distributed Accuracy Trap (`doc_count_error_upper_bound` / `shard_size`)

`terms` groups documents by unique values of a `keyword`, numeric, boolean, or IP field (SQL `GROUP BY`).

#### Why `terms` Counts Can Be Inaccurate Across Multiple Shards

Each shard does **not** send all its unique values to the coordinator (that would explode network bandwidth on high-cardinality fields). Instead, each shard sends only its local top **`shard_size`** buckets (default: `size * 1.5 + 10`).

Consider an index with **3 shards** requesting `"size": 2` with hypothetical `shard_size: 2`:

| Term | Shard 0 | Shard 1 | Shard 2 | True Global Total |
| --- | --- | --- | --- | --- |
| `"alpha"` | 100 (sent) | 0 | 0 | 100 |
| `"beta"` | 95 (sent) | 95 (sent) | 0 | 190 |
| `"gamma"` | 0 | 100 (sent) | 100 (sent) | 200 |
| `"delta"` | **80 (dropped!)** | **80 (dropped!)** | **80 (dropped!)** | **240 (#1 globally!)** |

`"delta"` is the **#1 most frequent term globally** (`240`), yet it never appeared in any shard's local top 2 and is **completely missing** from the response! Even for `"alpha"`, if it appeared on Shard 1 with count 79 (dropped), its reported `doc_count` of `100` would undercount the truth (`179`).

Elasticsearch warns you about this using two diagnostic fields in the response:
- **`doc_count_error_upper_bound`**: The maximum number of documents that could possibly be missing for any term that did not appear on every shard.
- **`sum_other_doc_count`**: Sum of documents falling outside the returned top `size` buckets.

**Mitigations**:
1. Increase **`shard_size`** explicitly (higher accuracy, more network/memory).
2. Enable **`show_term_doc_count_error: true`** to inspect worst-case error per individual bucket.
3. For exact counts over all unique terms (exporting/ETL), switch to **`composite`** aggregation (Section 3.6).
4. Avoid ordering `terms` by `_count: "asc"` (least frequent) across shards — shard local minimums magnify error dramatically.

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "top_regions": {
      "terms": {
        "field": "region",
        "size": 10,
        "shard_size": 100,
        "show_term_doc_count_error": true,
        "order": { "total_rev": "desc" },
        "missing": "UNKNOWN"
      },
      "aggs": {
        "total_rev": { "sum": { "field": "order_total" } }
      }
    }
  }
}
```

### 3.2 `histogram` and `date_histogram`

- **`histogram`**: Numeric fixed-width buckets (`interval: 50` yields `0-49.99`, `50-99.99`, etc.).
- **`date_histogram`**: Time-series buckets. Crucially distinguishes:
  - **`calendar_interval`** (`minute`, `hour`, `day`, `week`, `month`, `quarter`, `year`): Calendar-aware! A `month` can be 28, 29, 30, or 31 days; a `day` adjusts cleanly across Daylight Saving Time transitions when `time_zone` is supplied. Only single-unit intervals are allowed (`1d`, `1M`, not `2d`).
  - **`fixed_interval`** (`ms`, `s`, `m`, `h`, `d`): Exact fixed multiples of time units (`5m`, `2h`, `30s`). A `fixed_interval: "1d"` is always strictly `86,400,000 ms`, ignoring DST shifts.

#### Filling Gaps for Charts (`min_doc_count: 0` + `extended_bounds`)

By default, `date_histogram` omits empty trailing/leading buckets (and sometimes interior gaps). To render continuous time-series charts without broken lines:
- Set **`"min_doc_count": 0`** to emit buckets with zero matching docs.
- Set **`"extended_bounds": { "min": ..., "max": ... }`** to pad empty buckets out to the exact chart window edges (even if the earliest/latest matching document sits inside the window).
- Never use `extended_bounds` across absurd spans (e.g., 10 years at `1m` interval generates 5.2 million empty buckets and trips `search.max_buckets`).

```json
POST /orders/_search
{
  "size": 0,
  "query": {
    "range": {
      "created_at": {
        "gte": "2026-12-01T00:00:00Z",
        "lte": "2026-12-31T23:59:59Z"
      }
    }
  },
  "aggs": {
    "orders_per_day": {
      "date_histogram": {
        "field": "created_at",
        "calendar_interval": "day",
        "time_zone": "UTC",
        "min_doc_count": 0,
        "extended_bounds": {
          "min": "2026-12-01",
          "max": "2026-12-31"
        },
        "format": "yyyy-MM-dd"
      },
      "aggs": {
        "daily_revenue": { "sum": { "field": "order_total" } }
      }
    }
  }
}
```

### 3.3 `range`, `date_range`, and `filters`

- **`range`**: Custom numeric buckets (`to` is **exclusive**, `from` is **inclusive**).
- **`date_range`**: Same semantics with date math support (`now-30d/d`).
- **`filters`**: Defines arbitrary named query/filter buckets in a single request (great for dashboards comparing slices without issuing N separate HTTP requests).

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "price_tiers": {
      "range": {
        "field": "order_total",
        "ranges": [
          { "key": "small", "to": 50 },
          { "key": "medium", "from": 50, "to": 250 },
          { "key": "large", "from": 250 }
        ]
      }
    },
    "channel_slices": {
      "filters": {
        "other_bucket": true,
        "other_bucket_key": "other_channels",
        "filters": {
          "web_high_value": {
            "bool": {
              "filter": [
                { "term": { "channel": "web" } },
                { "range": { "order_total": { "gte": 200 } } }
              ]
            }
          },
          "mobile_all": {
            "term": { "channel": "mobile" }
          }
        }
      }
    }
  }
}
```

### 3.4 Faceted Search: `filter` Agg vs. `post_filter`

In e-commerce search, suppose a user searches `"headphones"` and clicks the checkbox `brand = Sony`.
- If you put `brand = Sony` inside **`bool.filter`**, both `hits` **and** the `brands` sidebar aggregation shrink to only `Sony` — the user can no longer see `Bose (14)` or `Sennheiser (9)` to check another brand!
- Instead, put `brand = Sony` in **`post_filter`**. `post_filter` executes **after** aggregations finish: `hits` show only Sony headphones, while aggregations reflect all matching headphone brands.
- Use a **`filter` sub-aggregation** (inside `aggs`) when you want *other* facets (like `price_ranges`) to stay constrained by `brand = Sony`, while leaving the `brands` facet itself unfiltered.

### 3.5 `nested` and `reverse_nested` Aggregations

When a document contains an array of `nested` objects (like `orders.items`), Lucene stores each element as a hidden separate document. Regular aggregations cannot read `nested` fields directly; you must step into them with a **`nested`** aggregation.

Once inside the `nested` context, bucket `doc_count` counts **line items**, not orders. If you need to calculate metrics or group by a **root-level** document field (like counting unique `order_id`s, summing root `order_total`, or grouping by `region` per item category), step back up to the parent document with **`reverse_nested`**:

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "item_details": {
      "nested": { "path": "items" },
      "aggs": {
        "by_category": {
          "terms": { "field": "items.category", "size": 10 },
          "aggs": {
            "units_sold": { "sum": { "field": "items.quantity" } },
            "back_to_orders": {
              "reverse_nested": {},
              "aggs": {
                "order_regions": {
                  "terms": { "field": "region", "size": 5 }
                },
                "avg_parent_order_value": {
                  "avg": { "field": "order_total" }
                }
              }
            }
          }
        }
      }
    }
  }
}
```

### 3.6 `composite` Aggregation (Paginating Millions of Buckets)

Trying to dump all 500,000 `(customer_id, category)` pairs with a giant `terms` agg crashes cluster memory (`search.max_buckets`, default `65536`). **`composite`** streams through **every** unique bucket combination safely in fixed-size pages using an **`after_key`** cursor — analogous to `search_after` for aggregations!

Supported composite sources: `terms`, `histogram`, `date_histogram`, `geotile_grid`. Results are returned sorted by the composite key (never by metric value).

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "all_region_days": {
      "composite": {
        "size": 1000,
        "sources": [
          { "day": { "date_histogram": { "field": "created_at", "calendar_interval": "day" } } },
          { "region": { "terms": { "field": "region" } } }
        ],
        "after": {
          "day": 1764547200000,
          "region": "east"
        }
      },
      "aggs": {
        "revenue": { "sum": { "field": "order_total" } }
      }
    }
  }
}
```

On the first page, omit `"after"`. Loop while `buckets` is non-empty, passing the response's `after_key` into the next request's `"after"`.

---

## 4. Pipeline Aggregations

Pipeline aggregations operate on **buckets already produced by other aggregations**. They reference sibling or child metrics using **`buckets_path`** syntax (`"agg_name>metric_name"` or `"agg_name.multi_metric_property"`).

Two architectural classes:
- **Parent pipeline aggregations**: Operate *within* each bucket produced by their direct parent bucket agg (`bucket_script`, `bucket_selector`, `bucket_sort`, `cumulative_sum`, `derivative`, `moving_fn`).
- **Sibling pipeline aggregations**: Sit *beside* a multi-bucket agg and compute a single summary across all its buckets (`avg_bucket`, `sum_bucket`, `min_bucket`, `max_bucket`, `stats_bucket`).

### 4.1 `bucket_script`, `bucket_selector`, and `bucket_sort`

Think of them as SQL equivalents:
- **`bucket_script`**: Computed expression in `SELECT` (e.g., conversion rate = `converted / total`).
- **`bucket_selector`**: `HAVING` clause (drops buckets failing a boolean Painless expression).
- **`bucket_sort`**: `ORDER BY ... LIMIT ... OFFSET ...` on the buckets themselves.

### 4.2 Time-Series Pipeline Aggs: `moving_fn`, `derivative`, `cumulative_sum`

- **`moving_fn`**: Applies a sliding window function over prior buckets using Painless (`MovingFunctions.unweightedAvg(values)` — ES 8.x standard replacement for legacy `moving_avg`).
- **`derivative`**: Calculates the delta between consecutive buckets (growth/velocity).
- **`cumulative_sum`**: Running total across ordered histogram buckets.

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "daily": {
      "date_histogram": {
        "field": "created_at",
        "calendar_interval": "day",
        "min_doc_count": 0
      },
      "aggs": {
        "revenue": { "sum": { "field": "order_total" } },
        "converted_orders": {
          "filter": { "term": { "converted": true } }
        },
        "conversion_rate": {
          "bucket_script": {
            "buckets_path": {
              "conv": "converted_orders>_count",
              "total": "_count"
            },
            "script": "params.total > 0 ? (params.conv * 100.0) / params.total : 0"
          }
        },
        "revenue_running_total": {
          "cumulative_sum": { "buckets_path": "revenue" }
        },
        "revenue_delta": {
          "derivative": { "buckets_path": "revenue" }
        },
        "revenue_7d_ma": {
          "moving_fn": {
            "buckets_path": "revenue",
            "window": 7,
            "script": "MovingFunctions.unweightedAvg(values)"
          }
        },
        "only_active_days": {
          "bucket_selector": {
            "buckets_path": { "cnt": "_count", "rev": "revenue" },
            "script": "params.cnt >= 5 && params.rev > 100"
          }
        }
      }
    },
    "avg_daily_revenue": {
      "avg_bucket": {
        "buckets_path": "daily>revenue"
      }
    }
  }
}
```

Note on execution order: `bucket_selector` removes buckets **after** `moving_fn` / `derivative` / `cumulative_sum` only if you pay attention to `gap_policy` — double-check when filtering sparse series that you do not unintentionally remove zeros before computing moving averages! (Usually apply `bucket_selector` on non-time-series `terms` buckets, or in post-processing after `moving_fn`.)

---

## 5. Data Modeling Patterns in Elasticsearch

Because Elasticsearch excels at flat, immutable, denormalized documents, relational 3NF normalization causes major performance pain. Choose among five core patterns based on **read/write ratio**, **update frequency**, and **array correlation requirements**.

### 5.1 Denormalization (The Default Pattern)

Duplicate read-heavy attributes directly onto every document (e.g., embed `customer_name` and `customer_tier` inside every `order` document, and `category` inside every `product`).

- **Pros**: Fastest single-query reads and aggregations; scales horizontally effortlessly across shards.
- **Cons**: Higher disk usage and write amplification when duplicated attributes change (e.g., renaming a brand requires an `_update_by_query` across all products of that brand).
- **Best for**: Historical snapshots (order prices at checkout time), read-heavy catalogs, logs/events, and attributes that rarely change.

### 5.2 Application-Side Joins

Store two normalized indices (e.g., `users` and `orders`). Perform two lightweight queries in your application code: fetch the user ID(s) from `users`, then pass them into a `terms` filter on `orders` (or use `terms` lookup for static lists).

- **Pros**: Zero write amplification when shared entities update frequently; clean mappings.
- **Cons**: Two network round trips; awkward for global aggregations or sorting orders by a mutable user attribute.
- **Best for**: Small/medium result sets where one entity updates very frequently (e.g., user profile status or dynamic pricing tiers).

### 5.3 Nested Objects (`"type": "nested"`)

#### Why Standard Object Arrays Break Correlation

Suppose an `order` stores an array of standard `object` items:

```json
{
  "items": [
    { "sku": "A1", "category": "audio", "quantity": 1 },
    { "sku": "B2", "category": "books", "quantity": 5 }
  ]
}
```

Lucene **flattens** standard object arrays into parallel lists:
```text
items.category: ["audio", "books"]
items.quantity: [1, 5]
```
The correlation between `"audio"` and `1` is **lost**! Searching `items.category: "audio" AND items.quantity: 5` falsely matches this document.

#### How `"type": "nested"` Fixes It

Mapping `items` as `"type": "nested"` indexes **each array element as a hidden separate Lucene document** stored immediately next to the root document inside the **same segment block** (block join). Reads are fast because parent and children live contiguously on disk.

- **Pros**: Preserves object correlation for both `nested` queries and `nested` / `reverse_nested` aggregations.
- **Cons**: Updating even one root field re-indexes the root **plus every nested child doc**. Watch `index.mapping.nested_fields.limit` (default `50`) and `index.mapping.nested_objects.limit` (default `10000`) to guard against mapping/memory explosions.

```json
POST /orders/_search
{
  "query": {
    "nested": {
      "path": "items",
      "query": {
        "bool": {
          "filter": [
            { "term": { "items.category": "audio" } },
            { "range": { "items.quantity": { "gte": 2 } } }
          ]
        }
      },
      "inner_hits": {}
    }
  }
}
```

### 5.4 Parent-Child (`join` Field)

The `join` field models true independent parent and child documents within the **same index** and **same shard** (enforced by passing `?routing=<parent_id>` on every child write/read/delete!).

- **Pros**: Children can be indexed, updated, or deleted independently without re-indexing the parent (ideal when one parent has 100,000+ rapidly changing children, e.g., comments on a viral post).
- **Cons**: Significant query-time performance penalty (`has_child`, `has_parent` are **5–10x slower** than flat/nested queries), extra JVM memory consumed by **global ordinals**, mandatory manual routing management, and only **one `join` field per index**.

```json
PUT /forum
{
  "mappings": {
    "properties": {
      "body": { "type": "text" },
      "relation": {
        "type": "join",
        "relations": {
          "question": "answer"
        }
      }
    }
  }
}

PUT /forum/_doc/q-1
{ "body": "How does BM25 work?", "relation": "question" }

PUT /forum/_doc/a-1?routing=q-1
{ "body": "BM25 saturates TF using k1.", "relation": { "name": "answer", "parent": "q-1" } }

POST /forum/_search
{
  "query": {
    "has_child": {
      "type": "answer",
      "query": { "match": { "body": "saturates" } },
      "inner_hits": {}
    }
  }
}
```

### 5.5 Time-Series Modeling and Data Streams

Logs, metrics, traces, and append-only events should **never** live in a single monolithic index that grows forever. Instead, use **Data Streams** managed by **Index Lifecycle Management (ILM)**:

- A **Data Stream** presents a single logical name (e.g., `logs-app-prod`) backed by hidden rolling indices (`.ds-logs-app-prod-2026.12.25-000001`).
- Every document **must** carry an `@timestamp` field.
- Writes are strictly **append-only** (optimized for bulk ingestion).
- **ILM** automatically handles:
  - **Hot**: Active writes/searches on fast NVMe nodes; rolls over at e.g. `50gb` or `30d`.
  - **Warm**: Read-only, `forcemerge` segments to 1, shrink shards, cheaper disks.
  - **Cold / Frozen**: Rarely queried, searchable snapshots on object storage (S3/GCS).
  - **Delete**: Drop entire backing index instantaneously in O(1) — never run massive `delete_by_query` jobs to expire old logs!

In ES 8.x, for pure metrics with recurring dimension combinations, **Time Series Data Streams (TSDS)** (`"index.mode": "time_series"`) sort data by dimension keys and apply Gorilla/delta compression for up to 70% disk savings.

### 5.6 Pattern Selection Summary

| Pattern | Query Speed | Agg Speed | Update Cost | Array Correlation | Best Fit |
| --- | --- | --- | --- | --- | --- |
| Denormalize | Fastest | Fastest | High (fan-out) | No (use flat) | Read-heavy, rarely updated data |
| Application Join | Fast (2 RTT) | Limited | Lowest | N/A | Frequently changing shared entity |
| `nested` | Fast | Moderate | Re-indexes whole doc | Yes | Small/medium correlated arrays (order items) |
| `join` (parent-child) | Slow (5–10x) | Slow + heap | Independent updates | Yes | 1 parent : 100k+ volatile children |
| Data Streams + ILM | Fast (time-pruned) | Fast | Append-only | Per doc | Logs, metrics, telemetry, audit trails |

---

## 6. Complete Runnable Python Client (ES 8.x)

This self-contained script covers:
1. Connecting to Elasticsearch 8.x and verifying connectivity.
2. Creating the `orders` index with explicit `nested`, `keyword`, `date`, and numeric mappings.
3. High-throughput bulk indexing via `elasticsearch.helpers.bulk` with chunking and error handling.
4. Executing a combined `bool` filter + `nested` + `terms` + `date_histogram` + `bucket_script` + `bucket_selector` aggregation.
5. Stateless deep pagination using `open_point_in_time` + `search_after` + `close_point_in_time`.

```python
import sys
from elasticsearch import Elasticsearch
from elasticsearch.helpers import bulk

ES_URL = "http://localhost:9200"
INDEX = "orders_module4_demo"


def create_client() -> Elasticsearch:
    # For Elastic Cloud / HTTPS with auth, pass:
    # Elasticsearch(ES_URL, basic_auth=("elastic", "password"), verify_certs=True)
    es = Elasticsearch(ES_URL, request_timeout=30, max_retries=3, retry_on_timeout=True)
    if not es.ping():
        print(f"Cannot reach Elasticsearch at {ES_URL}", file=sys.stderr)
        sys.exit(1)
    info = es.info()
    print(f"Connected to ES cluster={info['cluster_name']} version={info['version']['number']}")
    return es


def setup_index(es: Elasticsearch) -> None:
    if es.indices.exists(index=INDEX):
        es.indices.delete(index=INDEX)

    es.indices.create(
        index=INDEX,
        settings={"number_of_shards": 2, "number_of_replicas": 0},
        mappings={
            "properties": {
                "order_id": {"type": "keyword"},
                "customer_id": {"type": "keyword"},
                "region": {"type": "keyword"},
                "channel": {"type": "keyword"},
                "status": {"type": "keyword"},
                "order_total": {"type": "double"},
                "converted": {"type": "boolean"},
                "created_at": {"type": "date"},
                "items": {
                    "type": "nested",
                    "properties": {
                        "sku": {"type": "keyword"},
                        "category": {"type": "keyword"},
                        "unit_price": {"type": "double"},
                        "quantity": {"type": "integer"},
                    },
                },
            }
        },
    )
    print(f"Created index: {INDEX}")


def bulk_load_orders(es: Elasticsearch) -> None:
    sample_orders = [
        {
            "order_id": "ORD-1001", "customer_id": "C-1", "region": "us-east",
            "channel": "web", "status": "completed", "order_total": 350.0,
            "converted": True, "created_at": "2026-12-20T09:15:00Z",
            "items": [
                {"sku": "AUD-1", "category": "audio", "unit_price": 250.0, "quantity": 1},
                {"sku": "ACC-2", "category": "accessories", "unit_price": 50.0, "quantity": 2},
            ],
        },
        {
            "order_id": "ORD-1002", "customer_id": "C-2", "region": "us-west",
            "channel": "mobile", "status": "completed", "order_total": 180.0,
            "converted": True, "created_at": "2026-12-20T14:30:00Z",
            "items": [
                {"sku": "BOK-1", "category": "books", "unit_price": 30.0, "quantity": 6},
            ],
        },
        {
            "order_id": "ORD-1003", "customer_id": "C-3", "region": "us-east",
            "channel": "web", "status": "abandoned", "order_total": 120.0,
            "converted": False, "created_at": "2026-12-20T18:00:00Z",
            "items": [
                {"sku": "AUD-2", "category": "audio", "unit_price": 120.0, "quantity": 1},
            ],
        },
        {
            "order_id": "ORD-1004", "customer_id": "C-1", "region": "eu-west",
            "channel": "web", "status": "completed", "order_total": 520.0,
            "converted": True, "created_at": "2026-12-21T10:05:00Z",
            "items": [
                {"sku": "AUD-1", "category": "audio", "unit_price": 250.0, "quantity": 2},
                {"sku": "BOK-2", "category": "books", "unit_price": 20.0, "quantity": 1},
            ],
        },
        {
            "order_id": "ORD-1005", "customer_id": "C-4", "region": "us-west",
            "channel": "mobile", "status": "completed", "order_total": 95.0,
            "converted": True, "created_at": "2026-12-21T16:45:00Z",
            "items": [
                {"sku": "ACC-5", "category": "accessories", "unit_price": 95.0, "quantity": 1},
            ],
        },
    ]

    def generate_actions(records):
        for rec in records:
            yield {
                "_op_type": "index",
                "_index": INDEX,
                "_id": rec["order_id"],
                "_source": rec,
            }

    success, errors = bulk(
        es,
        generate_actions(sample_orders),
        chunk_size=500,
        max_chunk_bytes=5 * 1024 * 1024,
        raise_on_error=False,
        stats_only=False,
    )
    es.indices.refresh(index=INDEX)
    print(f"Bulk indexed: success={success}, error_count={len(errors)}")
    if errors:
        print("Sample error:", errors[0], file=sys.stderr)


def run_analytics_query(es: Elasticsearch) -> None:
    response = es.search(
        index=INDEX,
        size=0,  # Pure aggregation query: skip hits fetch phase
        query={
            "bool": {
                "filter": [
                    {"range": {"created_at": {"gte": "2026-12-01/d", "lte": "2026-12-31/d"}}}
                ]
            }
        },
        aggs={
            "by_day": {
                "date_histogram": {
                    "field": "created_at",
                    "calendar_interval": "day",
                    "min_doc_count": 0,
                    "extended_bounds": {"min": "2026-12-20", "max": "2026-12-21"},
                    "format": "yyyy-MM-dd",
                },
                "aggs": {
                    "daily_revenue": {"sum": {"field": "order_total"}},
                    "unique_customers": {
                        "cardinality": {"field": "customer_id", "precision_threshold": 3000}
                    },
                    "converted_docs": {"filter": {"term": {"converted": True}}},
                    "conversion_rate_pct": {
                        "bucket_script": {
                            "buckets_path": {
                                "conv": "converted_docs>_count",
                                "total": "_count",
                            },
                            "script": "params.total > 0 ? (params.conv * 100.0) / params.total : 0",
                        }
                    },
                    "active_days": {
                        "bucket_selector": {
                            "buckets_path": {"cnt": "_count"},
                            "script": "params.cnt > 0",
                        }
                    },
                },
            },
            "item_categories": {
                "nested": {"path": "items"},
                "aggs": {
                    "by_category": {
                        "terms": {"field": "items.category", "size": 10, "shard_size": 50},
                        "aggs": {
                            "units_sold": {"sum": {"field": "items.quantity"}},
                            "parent_order": {
                                "reverse_nested": {},
                                "aggs": {
                                    "regions": {"terms": {"field": "region", "size": 5}}
                                },
                            },
                        },
                    }
                },
            },
        },
    )

    print("\n=== Daily Revenue & Conversion Rate ===")
    for bucket in response["aggregations"]["by_day"]["buckets"]:
        print(
            f"{bucket['key_as_string']} | orders={bucket['doc_count']} | "
            f"rev=${bucket['daily_revenue']['value']:.2f} | "
            f"uniq_cust={bucket['unique_customers']['value']} | "
            f"conv={bucket['conversion_rate_pct']['value']:.1f}%"
        )

    print("\n=== Nested Item Categories -> Reverse Nested Regions ===")
    for cat in response["aggregations"]["item_categories"]["by_category"]["buckets"]:
        regions = [r["key"] for r in cat["parent_order"]["regions"]["buckets"]]
        print(f"{cat['key']:12s} | units={int(cat['units_sold']['value'])} | regions={regions}")


def paginate_all_orders_pit(es: Elasticsearch, page_size: int = 2) -> None:
    print("\n=== PIT + search_after Deep Pagination ===")
    pit_id = es.open_point_in_time(index=INDEX, keep_alive="2m")["id"]
    search_after = None
    total = 0

    try:
        while True:
            search_kwargs = {
                "size": page_size,
                "pit": {"id": pit_id, "keep_alive": "2m"},
                "query": {"term": {"status": "completed"}},
                "sort": [{"created_at": "asc"}, {"_shard_doc": "asc"}],
                "_source": ["order_id", "order_total", "created_at"],
            }
            if search_after is not None:
                search_kwargs["search_after"] = search_after

            resp = es.search(**search_kwargs)
            pit_id = resp.get("pit_id", pit_id)  # Update PIT ID in case it rotated
            hits = resp["hits"]["hits"]
            if not hits:
                break

            batch = [(h["_source"]["order_id"], h["_source"]["order_total"]) for h in hits]
            print("  page:", batch)
            total += len(hits)
            search_after = hits[-1]["sort"]
    finally:
        es.close_point_in_time(id=pit_id)

    print(f"Finished paginating {total} completed orders cleanly.")


def main() -> None:
    es = create_client()
    setup_index(es)
    bulk_load_orders(es)
    run_analytics_query(es)
    paginate_all_orders_pit(es, page_size=2)


if __name__ == "__main__":
    main()
```

---

## 7. Summary and Key Takeaways

- Always set `"size": 0` for pure aggregation requests to skip the fetch phase and unlock the shard request cache.
- Aggregations run off-heap via columnar `doc_values` (`keyword`, numbers, dates, booleans). Never enable `fielddata: true` on `text` fields; aggregate `.keyword` sub-fields instead.
- `cardinality` (HyperLogLog++) and `percentiles` (TDigest) trade controlled approximation for bounded memory; tune `precision_threshold` and `compression` carefully inside deeply nested buckets.
- On multi-shard indices, `terms` aggregations can drop or undercount global top terms unless `shard_size` is raised; inspect `doc_count_error_upper_bound`. Use `composite` with `after` to paginate across millions of unique buckets.
- Use `nested` + `reverse_nested` to preserve object-array correlations while jumping back to parent attributes, and pipeline aggregations (`bucket_script`, `bucket_selector`, `moving_fn`, `derivative`, `cumulative_sum`) for post-bucket math and filtering.
- Default to **denormalization**; choose **application-side joins** for volatile shared entities, **`nested`** for bounded correlated arrays, **`join` parent-child** only as a last resort for huge volatile child collections, and **Data Streams + ILM** for time-series data.
