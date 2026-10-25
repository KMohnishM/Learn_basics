# Module 4 Q&A: Aggregations and Data Modeling

## 1. Why should you set `"size": 0` when running pure aggregation queries?

By default, every Elasticsearch `_search` request fetches and returns the top `10` matching document hits (`"size": 10`). For pure analytics queries (dashboards, facet counts, summary charts, SQL-style `GROUP BY` reports), returning those 10 hits wastes resources across every stage of query execution:

1. **Skips the Fetch Phase**: Shards never load compressed `_source` JSON blobs from disk or decompress and serialize them over the network.
2. **Eliminates Hit Sorting Heap**: The coordinator node skips allocating priority queues and merging top-N hit scores across shards.
3. **Unlocks the Shard Request Cache**: Elasticsearch only caches aggregation responses in the per-shard request cache when `"size": 0` (assuming deterministic queries such as rounded date math `now-7d/d`). Repeated dashboard refreshes become sub-millisecond cache hits.

```json
POST /orders/_search
{
  "size": 0,
  "track_total_hits": false,
  "query": {
    "range": { "created_at": { "gte": "now-7d/d" } }
  },
  "aggs": {
    "total_revenue": { "sum": { "field": "order_total" } }
  }
}
```

---

## 2. Explain the `terms` aggregation `doc_count_error_upper_bound` and `shard_size` distributed accuracy problem.

In a multi-shard index, sending every unique term from every shard to the coordinator would overwhelm network and heap memory on high-cardinality fields. Instead, each shard returns only its local top **`shard_size`** terms (default: `size * 1.5 + 10`).

This creates a subtle **distributed accuracy trap**: a term that ranks #4 locally on every shard can accumulate the **highest global count** across the cluster, yet never get sent to the coordinator if `shard_size` is too small. Likewise, a term returned by Shard 0 and Shard 1 might have missed being in Shard 2's top `shard_size`, causing its reported `doc_count` to be lower than the real total.

Elasticsearch exposes **`doc_count_error_upper_bound`** to report the maximum number of documents that could possibly be missing for any term not present in every shard's response (set `"show_term_doc_count_error": true` for per-bucket bounds). Fix by increasing `shard_size` explicitly, or switch to a **`composite`** aggregation when you require exact pagination over all unique terms.

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "top_skus": {
      "terms": {
        "field": "sku",
        "size": 10,
        "shard_size": 100,
        "show_term_doc_count_error": true
      }
    }
  }
}
```

---

## 3. How does the `cardinality` aggregation estimate unique counts without running out of memory?

An exact `COUNT(DISTINCT user_id)` across tens of millions of documents on multiple shards requires transferring raw unique values and storing huge hash sets in JVM heap memory. Elasticsearch avoids out-of-memory failures by implementing **HyperLogLog++ (HLL++)**, a probabilistic sketch algorithm.

HLL++ hashes every value into a uniform bit sequence and tracks the longest run of leading zeros across fixed buckets (registers). Intuitively, seeing a hash with 20 leading zeros takes roughly $2^{20}$ distinct items. Sketches from multiple shards merge deterministically with simple element-wise `max()`, keeping network payloads tiny.

You tune memory vs. accuracy via **`precision_threshold`** (default `3000`, max `40000`):
- Below the threshold, counts are nearly exact.
- Memory per aggregation bucket scales as roughly **`precision_threshold * 8` bytes** (~24 KB at `3000`, ~320 KB at `40000`). Be careful never to put a high `precision_threshold` inside a high-cardinality `terms` bucket, because memory multiplies by bucket count.

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "daily_active_users": {
      "date_histogram": { "field": "created_at", "calendar_interval": "day" },
      "aggs": {
        "unique_users": {
          "cardinality": { "field": "customer_id", "precision_threshold": 5000 }
        }
      }
    }
  }
}
```

---

## 4. What is the difference between `calendar_interval` and `fixed_interval` in `date_histogram`?

`date_histogram` offers two interval parameters because human calendars and physical clocks behave differently:

- **`calendar_interval`** understands calendar irregularities such as 28/29/30/31-day months, leap years, and **Daylight Saving Time (DST)** shifts (when paired with `time_zone`). Valid values are **single** calendar units only: `minute`/`1m`, `hour`/`1h`, `day`/`1d`, `week`/`1w`, `month`/`1M`, `quarter`/`1q`, `year`/`1y` (no `"2d"` or `"15m"`).
- **`fixed_interval`** creates strictly equal-width SI millisecond buckets (`5m`, `15m`, `2h`, `7d`). Every `"1d"` bucket is exactly `86,400,000 ms`, regardless of DST clock changes, and every `"1h"` is strictly 3600 seconds.

Use `calendar_interval` for business reporting ("monthly revenue in `America/New_York`"). Use `fixed_interval` for observability metrics and alerting ("5-minute CPU spikes") where arbitrary multiples and uniform bucket widths are essential.

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "monthly_biz": {
      "date_histogram": {
        "field": "created_at",
        "calendar_interval": "month",
        "time_zone": "America/New_York"
      }
    },
    "every_15_min": {
      "date_histogram": {
        "field": "created_at",
        "fixed_interval": "15m"
      }
    }
  }
}
```

---

## 5. How do `nested` and `reverse_nested` aggregations work together?

When an array of objects (like `orders.items`) is mapped as `"type": "nested"`, Lucene stores each array element as a hidden separate sub-document co-located in the same segment block. Standard root-level aggregations cannot access fields inside those nested sub-documents directly.

To aggregate inside the array, wrap your sub-aggregations in a **`nested`** aggregation specifying `"path": "items"`. Inside that scope, every metric and `doc_count` counts **individual nested line items**, not parent orders.

Whenever you need to join back out to **root document fields** — for instance, counting how many distinct parent orders or regions contained each item category, or averaging the parent `order_total` — add a **`reverse_nested`** sub-aggregation. Leaving `path` empty steps straight back to the root document; you can also provide an outer nested `path` for multi-level nested schemas.

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "items_scope": {
      "nested": { "path": "items" },
      "aggs": {
        "by_cat": {
          "terms": { "field": "items.category" },
          "aggs": {
            "qty": { "sum": { "field": "items.quantity" } },
            "root_order": {
              "reverse_nested": {},
              "aggs": {
                "regions": { "terms": { "field": "region" } }
              }
            }
          }
        }
      }
    }
  }
}
```

---

## 6. Explain how `composite` aggregation solves pagination over high-cardinality buckets.

A regular `terms` aggregation cannot paginate cleanly: asking for `"size": 500000` blows up shard memory and trips `search.max_buckets` (default `65536`), while multi-shard truncation introduces count errors.

The **`composite`** aggregation behaves like `search_after` for buckets. You declare an ordered list of `sources` (`terms`, `histogram`, `date_histogram`, `geotile_grid`) and a safe page `size` (e.g., `1000`). On each response, Elasticsearch returns:
- An exact page of unique bucket combinations sorted by their composite key (always exact across shards — no `doc_count_error_upper_bound` gap).
- An **`after_key`** map marking the last bucket returned.

You pass `after_key` back into the next request's `"after"` field and loop until `buckets` is empty. The trade-off: buckets are strictly ordered by key (alphabetical/numeric/timestamp), never by metric value such as `sum(revenue)`.

```python
after_key = None
while True:
    comp = {
        "size": 500,
        "sources": [
            {"region": {"terms": {"field": "region"}}},
            {"customer": {"terms": {"field": "customer_id"}}},
        ],
    }
    if after_key:
        comp["after"] = after_key
    res = es.search(index="orders", size=0, aggs={"pairs": {"composite": comp}})
    buckets = res["aggregations"]["pairs"]["buckets"]
    if not buckets:
        break
    after_key = res["aggregations"]["pairs"]["after_key"]
```

---

## 7. What are Pipeline Aggregations and how do `bucket_script` and `bucket_selector` act like SQL `SELECT` math and `HAVING`?

Pipeline aggregations do not scan documents directly; instead, they read and transform the **outputs of other aggregations** via `buckets_path` references (e.g., `"sub_agg>metric"`). Parent pipeline aggs operate inside each bucket of their parent multi-bucket agg, while sibling pipeline aggs sit beside a multi-bucket agg to summarize across all its buckets.

- **`bucket_script`** is equivalent to computed expressions in a SQL **`SELECT`** clause (e.g., `SELECT converted * 100.0 / COUNT(*) AS conversion_rate`). It executes a Painless expression over mapped numeric bucket paths and attaches the derived metric to every bucket.
- **`bucket_selector`** is equivalent to SQL **`HAVING`** (e.g., `HAVING COUNT(*) >= 50 AND conversion_rate < 5.0`). It evaluates a boolean Painless script on each bucket's metrics and drops buckets that evaluate to `false` (note: this filters the *bucket list returned*, not underlying document hits).

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "by_channel": {
      "terms": { "field": "channel" },
      "aggs": {
        "conv": { "filter": { "term": { "converted": true } } },
        "conv_rate": {
          "bucket_script": {
            "buckets_path": { "c": "conv>_count", "t": "_count" },
            "script": "params.t > 0 ? params.c / (double) params.t : 0"
          }
        },
        "significant_only": {
          "bucket_selector": {
            "buckets_path": { "t": "_count", "r": "conv_rate" },
            "script": "params.t >= 50 && params.r > 0.02"
          }
        }
      }
    }
  }
}
```

---

## 8. Compare `top_hits` inside a `terms` aggregation vs SQL `GROUP BY` + `LIMIT` per group.

In SQL, retrieving the latest 3 orders *per customer* requires window functions such as `ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY created_at DESC) <= 3` (since plain `GROUP BY` collapses rows and `LIMIT` caps the global output, not each group).

In Elasticsearch, nesting **`top_hits`** inside a **`terms`** aggregation achieves that exact pattern in one query:
- The outer `terms` aggregation partitions matching documents into buckets (e.g., top 20 customers).
- The inner `top_hits` metric aggregation keeps a small sorted priority queue of `size` actual documents (e.g., `3`) per bucket and fetches their `_source`.

Always set `"_source"` explicitly to only the fields you display and keep both `terms.size` and `top_hits.size` modest, because memory usage scales as `num_buckets * top_hits.size`.

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "per_region": {
      "terms": { "field": "region", "size": 5 },
      "aggs": {
        "top_3_orders": {
          "top_hits": {
            "size": 3,
            "sort": [{ "order_total": "desc" }],
            "_source": ["order_id", "order_total", "customer_id"]
          }
        }
      }
    }
  }
}
```

---

## 9. When should you denormalize vs use `nested` vs use `join` (parent-child) in Elasticsearch?

Choose the simplest model that matches your **update frequency** and **correlation** needs:

- **Denormalization (default)**: Duplicate read-heavy fields flatly onto each document (e.g., store `customer_tier` on each order). Fastest reads and aggregations with zero join overhead. Accept write amplification (`_update_by_query`) when duplicated fields change rarely.
- **`nested` objects**: Use when a document contains a bounded array of sub-objects whose fields must stay correlated during queries and aggregations (e.g., `order.items` where `category` must match `quantity` on the *same* item). Co-located in the same Lucene segment block (fast reads), but updating any field re-indexes the parent plus all nested elements. Avoid unbounded arrays (default limit: `10,000` nested objects per doc).
- **`join` (parent-child)**: Reserve for one-to-many relationships where a single parent has **tens of thousands of frequently updated children** (e.g., viral post + mutable comments). Children update independently without touching the parent, but require manual `?routing=parent_id`, consume heavy global-ordinal heap memory, and run `has_child`/`has_parent` queries **5–10x slower**.

```json
PUT /blog
{
  "mappings": {
    "properties": {
      "text": { "type": "text" },
      "rel": { "type": "join", "relations": { "post": "comment" } }
    }
  }
}
```

---

## 10. Why do `percentiles` aggregations return approximate values (TDigest) and how do you tune accuracy?

Computing an **exact** median (`p50`) or `p99` across millions of values in a distributed system requires gathering and sorting *every* raw numeric value on the coordinating node — impossible without unbounded RAM and massive network traffic.

Elasticsearch computes `percentiles` using **TDigest**, an online sketch structure that groups sorted data points into weighted centroids. Its key brilliance is **non-uniform precision**: centroids near the extreme tails (`p0.1`, `p1`, `p99`, `p99.9`) stay very small (often 1–2 observations), yielding extremely accurate tail latency estimates, while centroids near the middle (`p50`) merge more aggressively to save memory. Furthermore, TDigests from separate shards merge cleanly on the coordinator.

To tune accuracy, adjust **`tdigest.compression`** (default `100`): higher compression (e.g., `200`–`500`) keeps more centroids, reducing relative error at the cost of linear memory and CPU growth (`~20 * compression` centroids worst case). Also note: on very small datasets (< 100 docs), TDigest returns exact values automatically.

```json
POST /orders/_search
{
  "size": 0,
  "aggs": {
    "order_value_pct": {
      "percentiles": {
        "field": "order_total",
        "percents": [50, 90, 95, 99],
        "tdigest": { "compression": 250 }
      }
    }
  }
}
```

---

## 11. How do you filter documents *before* aggregating vs filtering *only* a subset inside an aggregation (`filter` agg vs `post_filter`)?

Elasticsearch provides three distinct filter scopes with different execution stages:

1. **Top-level `query` (`bool.filter`)**: Runs **first**. Restricts **both** search `hits` **and** every aggregation in the request.
2. **`filter` aggregation** (inside `aggs`): Runs **only** for its own sub-aggregations without altering `hits` or sibling aggregations. Ideal for computing conditional metrics inside the same request (e.g., `"high_value_avg"` or `"converted_orders"` alongside total count).
3. **`post_filter`** (top-level sibling of `query` and `aggs`): Runs **last**, after aggregations complete. Restricts **only** the returned `hits`, leaving all aggregation buckets intact.

```json
POST /orders/_search
{
  "query": { "match_all": {} },
  "post_filter": { "term": { "region": "us-east" } },
  "aggs": {
    "all_regions": { "terms": { "field": "region" } },
    "completed_only": {
      "filter": { "term": { "status": "completed" } },
      "aggs": { "completed_rev": { "sum": { "field": "order_total" } } }
    }
  }
}
```

---

## 12. What is the difference between `post_filter` and a `bool.filter` when building faceted e-commerce search?

Imagine a user searches `"headphones"` and clicks the sidebar facet checkbox `brand: Sony`.

- If you put `brand: Sony` into **`bool.filter`**, Elasticsearch removes non-Sony products *before* running aggregations. Consequently, the `brands` sidebar collapses to show only `Sony (42)`, hiding `Bose (19)` and `Apple (12)` so the user can no longer select a second brand or see alternatives!
- If you keep `"headphones"` in `query` and place `brand: Sony` into **`post_filter`**, Elasticsearch first runs aggregations across *all* headphones (keeping `Sony (42)`, `Bose (19)`, `Apple (12)` visible in the sidebar), and *then* filters `hits` down to Sony products only.

Note the performance trade-off: `post_filter` **cannot** leverage cached aggregation pruning — aggregations still scan every document matching the main `query`. Use `post_filter` **specifically** for multi-select faceted UX, never as a replacement for `bool.filter` on mandatory restrictions like `tenant_id` or `in_stock`.

```json
POST /products/_search
{
  "query": { "match": { "title": "headphones" } },
  "post_filter": { "term": { "brand": "Sony" } },
  "aggs": {
    "available_brands": { "terms": { "field": "brand", "size": 20 } },
    "filtered_prices": {
      "filter": { "term": { "brand": "Sony" } },
      "aggs": { "price_stats": { "stats": { "field": "price" } } }
    }
  }
}
```

---

## 13. How does `elasticsearch.helpers.bulk` improve indexing throughput in Python?

Calling `es.index(...)` inside a loop pays a full HTTP round-trip, TLS framing, JSON header parse, and Elasticsearch thread-pool dispatch **per single document** — rarely exceeding a few hundred docs/sec.

`elasticsearch.helpers.bulk` consumes any Python generator/iterable and packs hundreds or thousands of write actions into batched **`POST /_bulk`** NDJSON payloads:
- Cuts network round trips by **100x–1000x** (typically reaching tens of thousands of docs/sec).
- Splits batches cleanly by both **`chunk_size`** (action count, default `500`) and **`max_chunk_bytes`** (default `100 MB`; lower to `5–15 MB` for stability against cluster bulk-queue limits).
- Streams generator items lazily without buffering an entire dataset in Python RAM (use `streaming_bulk` or `parallel_bulk` for very large ETL pipelines).
- Setting `raise_on_error=False` lets you collect and retry partial item failures (e.g., mapping errors or `429` backpressure) cleanly without aborting the whole load.

```python
from elasticsearch import Elasticsearch
from elasticsearch.helpers import bulk

es = Elasticsearch("http://localhost:9200")
actions = (
    {"_index": "orders", "_id": f"ORD-{i}", "_source": {"order_total": i * 1.5}}
    for i in range(10000)
)
success, errors = bulk(es, actions, chunk_size=1000, max_chunk_bytes=5 * 1024 * 1024, raise_on_error=False)
print(f"Indexed {success} docs with {len(errors)} errors")
```

---

## 14. Why does `terms` aggregation disallow running on `text` fields by default?

Aggregations read columnar **`doc_values`**, which are built off-heap on disk at index time for `keyword`, numeric, boolean, date, and IP fields. **`text` fields do not generate `doc_values`** because they are analyzed into arbitrary streams of many tokens rather than single atomic values.

To aggregate directly on a `text` field, Elasticsearch would have to build an in-memory **`fielddata`** structure by uninverting the entire inverted index into **JVM heap memory** — and keeping it pinned there until GC or segment eviction. On real production indices, uninverting a large `text` field easily consumes gigabytes of heap and causes stop-the-world GC pauses or `OutOfMemoryError` node crashes.

Therefore, since ES 5.0+, `fielddata` is **disabled by default** on `text` fields. Always run `terms` aggregations against a **`keyword`** field (or the auto-generated `.keyword` multi-field, e.g., `"title.keyword"`). Only enable `fielddata: true` in rare, tightly bounded memory scenarios where you genuinely need token frequency analytics across prose.

```json
POST /products/_search
{
  "size": 0,
  "aggs": {
    "exact_brands": {
      "terms": { "field": "brand.keyword", "size": 20 }
    }
  }
}
```

---

## 15. How do you safely handle empty time buckets in a `date_histogram` for charting (`min_doc_count: 0` + `extended_bounds`)?

By default, `date_histogram` drops empty buckets outside the first and last matching documents (and omits gaps when `min_doc_count >= 1`). For time-series charts, missing timestamps create misleading diagonal lines bridging gaps instead of dropping cleanly to zero.

Two parameters fix this safely:
1. **`min_doc_count: 0`**: Forces Elasticsearch to emit buckets with `"doc_count": 0` for any empty interval between the earliest and latest matching document.
2. **`extended_bounds`**: Pads empty zero buckets **outward** to match your chart's exact X-axis window (`min` and `max`), even if no documents fell at the start or end of the range.

Always pair `extended_bounds` with a matching `range` filter inside `query` (or `hard_bounds` to clamp extreme outliers), otherwise an anomalous timestamp from year `1970` combined with `min_doc_count: 0` and `"calendar_interval": "hour"` will try to materialize half a million empty buckets and trip `search.max_buckets`!

```json
POST /orders/_search
{
  "size": 0,
  "query": {
    "range": { "created_at": { "gte": "2026-12-01", "lte": "2026-12-31" } }
  },
  "aggs": {
    "daily_chart": {
      "date_histogram": {
        "field": "created_at",
        "calendar_interval": "day",
        "min_doc_count": 0,
        "extended_bounds": { "min": "2026-12-01", "max": "2026-12-31" },
        "hard_bounds": { "min": "2026-12-01", "max": "2026-12-31" },
        "format": "yyyy-MM-dd"
      }
    }
  }
}
```
