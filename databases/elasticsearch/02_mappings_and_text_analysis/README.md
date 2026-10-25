# Module 02: Mappings and Text Analysis

## Table of Contents

1. [Dynamic vs Explicit Mapping](#1-dynamic-vs-explicit-mapping)
2. [Core Field Data Types](#2-core-field-data-types)
3. [`object` vs `nested` vs `join` (Relational Modeling Traps)](#3-object-vs-nested-vs-join-relational-modeling-traps)
4. [Essential Mapping Parameters](#4-essential-mapping-parameters)
5. [The Text Analysis Pipeline](#5-the-text-analysis-pipeline)
6. [Custom Analyzers and Index vs Search-Time Analysis](#6-custom-analyzers-and-index-vs-search-time-analysis)
7. [Autocomplete Strategies Compared](#7-autocomplete-strategies-compared)

---

## 1. Dynamic vs Explicit Mapping

A **mapping** in Elasticsearch is the schema definition for an index: it tells Lucene what data type each field holds, whether it should be analyzed for full-text search or stored verbatim for exact filtering, what analyzer to apply, and whether columnar `doc_values` should be built for sorting and aggregations.

Unlike SQL tables, Elasticsearch lets you index JSON documents without defining a mapping upfront (**dynamic mapping**). While convenient during prototyping, relying on dynamic mapping in production leads to subtle bugs and cluster outages.

### The Three Dynamic Mapping Modes

Set `dynamic` at the index root mapping level or on individual `object` fields:

| Mode | Unmapped Field Indexed? | Stored in `_source`? | Added to Mapping? | Use Case |
| :--- | :--- | :--- | :--- | :--- |
| `true` (default) | Yes (type guessed) | Yes | Yes | Quick local prototyping, tightly controlled pipelines |
| `false` | **No** (not searchable/agg-able) | **Yes** | No | Payloads with noisy extra attributes you only want to return |
| `"strict"` | Rejected (`400` exception) | No (doc rejected) | No | Production schemas where unapproved fields indicate bugs |

*(Note: ES 7.12+/8.x also supports `"runtime"`, which maps new fields dynamically as query-time runtime fields without bloating the index mapping or Lucene inverted index — useful for flexible log schemas at the cost of slower query performance.)*

```bash
# Example: Strict mapping rejects unexpected fields with HTTP 400
curl -X PUT "http://localhost:9200/orders" \
  -H "Content-Type: application/json" \
  -d '{
    "mappings": {
      "dynamic": "strict",
      "properties": {
        "order_id": { "type": "keyword" },
        "total_usd": { "type": "scaled_float", "scaling_factor": 100 },
        "created_at": { "type": "date" }
      }
    }
  }'

# Indexing an unexpected field "extra_flag" fails cleanly
curl -X PUT "http://localhost:9200/orders/_doc/1" \
  -H "Content-Type: application/json" \
  -d '{"order_id": "ORD-1", "total_usd": 49.95, "created_at": "2026-01-10T12:00:00Z", "extra_flag": true}'
```

Expected error response (`400 Bad Request`):

```json
{
  "error": {
    "type": "strict_dynamic_mapping_exception",
    "reason": "mapping set to strict, dynamic introduction of [extra_flag] within [_doc] is not allowed"
  },
  "status": 400
}
```

### Why Dynamic Mapping Breaks Production

1. **Type Guessing Traps**: If the first document indexed contains `{"status_code": 200}`, Elasticsearch maps `status_code` as `long`. If a later document contains `{"status_code": "200"}` or `{"zip_code": "02138"}` after `{"zip_code": 90210}`, either data is silently coerced or documents are **rejected with `mapper_parsing_exception`**. Worse, changing an existing field's type requires creating a new index and running `_reindex`!
2. **Mapping Explosion**: Suppose an application logs arbitrary user HTTP headers, query parameters, or dynamic JSON keys like `{"metrics": {"cpu_pod_a9f3": 0.4, "cpu_pod_b11c": 0.7}}`. Every unique key adds a field entry to the **cluster state** distributed across every node in memory! Once field count exceeds `index.mapping.total_fields.limit` (default: `1000`), indexing halts — and even before that limit, huge cluster states slow down master elections, shard recovery, and heap usage.
3. **Inefficient String Defaults**: Dynamic mapping indexes every JSON string as **both** `text` AND a `.keyword` sub-field (`ignore_above: 256`). For IDs, UUIDs, enums, or log levels, the full-text `text` inverted index wastes disk and RAM.

### Dynamic Templates (`dynamic_templates`)

When you need controlled flexibility (for example, naming conventions across hundreds of structured attributes), combine `dynamic_templates` with naming rules:

```bash
curl -X PUT "http://localhost:9200/app_events" \
  -H "Content-Type: application/json" \
  -d '{
    "mappings": {
      "dynamic_templates": [
        {
          "ids_as_keyword": {
            "match_mapping_type": "string",
            "match": "*_id",
            "mapping": {
              "type": "keyword"
            }
          }
        },
        {
          "metrics_as_double": {
            "path_match": "metrics.*",
            "mapping": {
              "type": "double"
            }
          }
        },
        {
          "strings_as_text_and_keyword": {
            "match_mapping_type": "string",
            "mapping": {
              "type": "text",
              "fields": {
                "raw": {
                  "type": "keyword",
                  "ignore_above": 256
                }
              }
            }
          }
        }
      ]
    }
  }'
```

Templates are evaluated **in order from top to bottom**; the first matching rule wins. Here, `user_id` becomes pure `keyword` (saving space), `metrics.latency_ms` becomes `double`, and `message` becomes `text` with a `.raw` keyword sub-field.

---

## 2. Core Field Data Types

Choosing the right field type determines **whether a field can be searched, filtered, sorted, or aggregated** and how much RAM/disk it consumes.

### `text` vs `keyword`

| Property | `text` | `keyword` |
| :--- | :--- | :--- |
| Analyzer applied? | Yes (default: `standard`) | No (stored as one exact token) |
| Full-text `match` query? | **Yes** (`"Quick Brown Fox"` matches `"fox"`) | Only exact case-sensitive match |
| Exact `term` filter / enum? | Usually broken (lowercased & split!) | **Yes** (exact match on `"US-EAST-1"`) |
| `doc_values` (on-disk columnar)? | **No** (disabled) | **Yes** (enabled by default) |
| Sorting & Aggregations? | Disabled (`fielddata` required = heap danger!) | **Yes** (fast, OS page-cache backed) |
| Typical Fields | Titles, descriptions, articles, log messages | IDs, emails, SKUs, statuses, tags, regions |

### Multi-Fields (`fields`)

Often, you need **both** full-text search AND exact sorting/aggregation on the same string — for instance, searching `"mechanical keyboard"` with relevance scoring on `product_name`, while sorting alphabetically or aggregating top product names on `product_name.keyword`. **Multi-fields** index the exact same raw JSON value multiple ways without duplicating `_source`:

```bash
curl -X PUT "http://localhost:9200/catalog" \
  -H "Content-Type: application/json" \
  -d '{
    "mappings": {
      "properties": {
        "title": {
          "type": "text",
          "analyzer": "standard",
          "fields": {
            "keyword": {
              "type": "keyword",
              "ignore_above": 256
            },
            "english": {
              "type": "text",
              "analyzer": "english"
            }
          }
        },
        "price": {
          "type": "scaled_float",
          "scaling_factor": 100
        },
        "stock": {
          "type": "integer"
        },
        "in_stock": {
          "type": "boolean"
        },
        "client_ip": {
          "type": "ip"
        },
        "warehouse_location": {
          "type": "geo_point"
        },
        "published_at": {
          "type": "date",
          "format": "strict_date_optional_time||epoch_millis"
        },
        "raw_labels": {
          "type": "flattened"
        }
      }
    }
  }'
```

Querying different facets of the same field:
- Full-text English-stemmed match: `{"match": {"title.english": "running shoes"}}`
- Exact match / aggregation / sort: `{"term": {"title.keyword": "Running Shoes Pro"}}`

### Numeric, Currency, Date, Geo, IP, and `flattened` Types

| Type | Details and Best Practices |
| :--- | :--- |
| `long`, `integer`, `short`, `byte` | Signed integers (64, 32, 16, 8 bits). Indexed with **BKD trees** (multi-dimensional range trees), NOT inverted lists — making numeric range queries blazingly fast. Pick the smallest type that fits safely. |
| `float`, `double`, `half_float` | IEEE 754 binary floating-point. **Do NOT use for money** (`0.1 + 0.2 = 0.30000000000000004` precision bugs in aggregations!). |
| `scaled_float` | Stores a floating-point number internally as a **`long` integer** multiplied by `scaling_factor` (e.g., `scaling_factor: 100` stores `$19.99` as `1999`). Exact decimal arithmetic for currency, better compression, and faster range/agg performance. |
| `date` | Stored internally as UTC `long` (`epoch_millis` by default; `date_nanos` for nanoseconds). Accepts ISO-8601 (`"2026-01-15T10:00:00Z"`), epoch integers, or custom `format` patterns separated by `||`. |
| `boolean` | Accepts `true`/`false` (and strings `"true"`/`"false"`). |
| `ip` | Supports IPv4 and IPv6 addresses **plus CIDR subnet range queries** (`"192.168.1.0/24"`). |
| `geo_point` | Lat/lon pairs (object `{"lat": 37.7, "lon": -122.4}`, string `"37.7,-122.4"`, GeoJSON, or geohash). Supports `geo_distance` and `geo_bounding_box` filters. |
| `flattened` | Maps an **entire nested JSON object with arbitrary dynamic keys into ONE single field** in the mapping! All leaf values are indexed as unanalyzed `keyword` tokens. Prevents mapping explosion for user metadata, Kubernetes labels, or HTTP headers. Trade-off: no full-text analysis, no numeric range queries inside it. |

Note on `flattened` queries:

```json
POST /catalog/_search
{
  "query": {
    "bool": {
      "must": [
        { "term": { "raw_labels.env": "prod" } },
        { "term": { "raw_labels": "critical" } }
      ]
    }
  }
}
```

Even if `raw_labels` receives 50,000 distinct key names across millions of documents, the index mapping still counts **1 field**, protecting the cluster state completely.

---

## 3. `object` vs `nested` vs `join` (Relational Modeling Traps)

JSON naturally represents arrays of sub-objects, such as a document containing an array of team members. **By default, Elasticsearch maps every JSON sub-object as type `object` — and Lucene has NO native concept of object boundaries inside arrays!**

### The `object` Array Flattening Trap (Cross-Object False Positives)

Suppose we index one project document into an index using default `object` mapping:

```bash
curl -X PUT "http://localhost:9200/projects_bad/_doc/1?refresh=wait_for" \
  -H "Content-Type: application/json" \
  -d '{
    "project": "Search Rewrite",
    "members": [
      { "name": "Alice", "role": "admin" },
      { "name": "Bob",   "role": "viewer" }
    ]
  }'
```

Look closely at what Lucene **actually indexes** internally when `members` is type `object` — it **flattens** every sub-object into independent parallel arrays, **destroying** which `name` belonged to which `role`:

```text
project       : ["search", "rewrite"]
members.name  : ["alice", "bob"]
members.role  : ["admin", "viewer"]
```

Now run a query asking: *"Find projects where **Alice** has the **viewer** role."*

```bash
curl -s "http://localhost:9200/projects_bad/_search" \
  -H "Content-Type: application/json" \
  -d '{
    "query": {
      "bool": {
        "must": [
          { "match": { "members.name": "Alice" } },
          { "match": { "members.role": "viewer" } }
        ]
      }
    }
  }'
```

**WRONG RESULT**: Project 1 (`"Search Rewrite"`) **MATCHES!** Why? Because `"alice"` is in `members.name` AND `"viewer"` is in `members.role` — even though Alice is `admin` and Bob is `viewer`!

### How `nested` Fixes Cross-Object Matching

Changing `members` to `"type": "nested"` tells Lucene to index **each object inside the array as its own hidden, separate Lucene document**, stored right next to the parent document inside the exact same segment block (enabling fast block-join execution):

```text
  Hidden Lucene Doc 0: { members.name: "alice", members.role: "admin"  }
  Hidden Lucene Doc 1: { members.name: "bob",   members.role: "viewer" }
  Root Lucene Doc 2:   { project: "search rewrite" }
```

*(Side effect: `_cat/indices` reports `docs.count = 3` Lucene documents even though Elasticsearch `_count` reports `1` JSON document!)*

Create the index with `nested` mapping and index the exact same JSON:

```bash
curl -X PUT "http://localhost:9200/projects_good" \
  -H "Content-Type: application/json" \
  -d '{
    "mappings": {
      "properties": {
        "project": { "type": "text" },
        "members": {
          "type": "nested",
          "properties": {
            "name": { "type": "keyword" },
            "role": { "type": "keyword" }
          }
        }
      }
    }
  }'

curl -X PUT "http://localhost:9200/projects_good/_doc/1?refresh=wait_for" \
  -H "Content-Type: application/json" \
  -d '{
    "project": "Search Rewrite",
    "members": [
      { "name": "Alice", "role": "admin" },
      { "name": "Bob",   "role": "viewer" }
    ]
  }'
```

You **must** wrap queries against nested fields inside a `nested` query specifying `path`:

```bash
curl -s "http://localhost:9200/projects_good/_search" \
  -H "Content-Type: application/json" \
  -d '{
    "query": {
      "nested": {
        "path": "members",
        "inner_hits": {},
        "query": {
          "bool": {
            "must": [
              { "term": { "members.name": "Alice" } },
              { "term": { "members.role": "viewer" } }
            ]
          }
        }
      }
    }
  }'
```

**Correct result**: `hits.total.value = 0`! Because no single hidden child document has both `Alice` and `viewer`. (And querying `name: "Bob"` + `role: "viewer"` matches and returns **only Bob** inside `inner_hits`.)

**Nested caveats**:
- Updating one element in a nested array forces Elasticsearch to delete and re-index the **parent + every sibling nested document**.
- Guardrails exist (`index.mapping.nested_fields.limit: 50`, `index.mapping.nested_objects.limit: 10000`) to prevent a single doc with 100,000 nested children from exhausting heap.

### `join` Field (Parent-Child) vs `nested` vs Denormalization

| Strategy | Storage Layout | Update Child Cost | Query Speed | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Denormalization** | Duplicate parent data onto each child doc | Independent (fast) | **Fastest** (flat single doc) | Read-heavy search where parent rarely changes (e.g., product + category name) |
| **`nested`** | Hidden child docs inside same Lucene block | Re-indexes parent + ALL children | Fast (block join) | Small arrays (`< 100` items) updated together with parent |
| **`join` (Parent-Child)** | Separate top-level docs routed to **same shard** (`?routing=parent_id`) | **Independent** (updates only child!) | Slowest (`has_child` / `has_parent` uses global ordinals in heap) | 1-to-many with millions of children or constant child churn (e.g., Question -> Answers) |

Remember: With `join`, children **must** pass `?routing=<parent_id>` on index/update/delete so parent and child land on the exact same shard — Elasticsearch cannot execute `has_child` across shard boundaries. Always prefer **denormalization** first in Elasticsearch; reach for `nested` second; use `join` only as a last resort when child write rate genuinely makes denormalization or `nested` untenable.

---

## 4. Essential Mapping Parameters

Beyond choosing a field's `type`, mapping parameters tune storage size, indexing speed, search behavior, and missing-value handling:

| Parameter | Default | Purpose & Practical Trade-Off |
| :--- | :--- | :--- |
| `index` | `true` | If `false`, the field is **not** placed in the inverted index (still stored in `_source` if enabled). Saves disk and indexing CPU for payloads you only display (e.g., `thumbnail_url`, `debug_trace`). Note: cannot be queried or used in `term` filters. |
| `doc_values` | `true` (except `text`, `annotated_text`) | On-disk **columnar** store built at index time alongside the inverted index, kept in OS page cache. Powers fast sorting, aggregations, and scripts. Set `doc_values: false` on `keyword` IDs you **filter** on (`term`) but never sort or aggregate on, to save disk space. |
| `store` | `false` | Stores a separate copy of a single field outside `_source`. Rarely needed because `_source` already stores the original JSON compressed in blocks. Useful only if `_source` is disabled or you want to retrieve one tiny field out of a gigantic multi-megabyte `_source` doc without decompressing the entire JSON. |
| `null_value` | `null` (not indexed) | Because Lucene cannot index JSON `null` (or `[]`), `term` queries cannot match missing values. Setting `"null_value": "MISSING"` on a `keyword` field indexes explicit `null` inputs as `"MISSING"` (does **not** modify `_source`, and does **not** apply to omitted keys!). |
| `copy_to` | None | Copies values from multiple fields into one synthetic target field at index time (not added to `_source`). Lets you query a single field with `match` instead of evaluating `multi_match` across 6 separate inverted indices. |
| `ignore_above` | `256` (dynamic `keyword`) | On `keyword` fields, strings longer than `ignore_above` bytes/UTF-8 characters are **not indexed** (still preserved in `_source`). Prevents Lucene's 32 KB `UTF8` term-byte limit crash and prevents massive blobs (stack traces accidentally mapped as `keyword`) from bloating the term dictionary and `doc_values`. |

### Concrete Example Using Mapping Parameters

```bash
curl -X PUT "http://localhost:9200/articles" \
  -H "Content-Type: application/json" \
  -d '{
    "mappings": {
      "properties": {
        "title": {
          "type": "text",
          "copy_to": "full_search"
        },
        "subtitle": {
          "type": "text",
          "copy_to": "full_search"
        },
        "author": {
          "type": "keyword",
          "null_value": "anonymous",
          "ignore_above": 128
        },
        "full_search": {
          "type": "text"
        },
        "trace_id": {
          "type": "keyword",
          "doc_values": false
        },
        "hero_image_url": {
          "type": "keyword",
          "index": false
        }
      }
    }
  }'
```

Important nuance on `copy_to`: Because Elasticsearch copies the **raw field value** (not tokens), `full_search` runs its own analyzer once over the combined values. You cannot search `full_search` with per-field boosting (`title^3`, `subtitle^1`) — use `multi_match` when field weights differ.

---

## 5. The Text Analysis Pipeline

Every `text` field passes through an **Analyzer** before tokens enter Lucene's inverted index (and again when a full-text query such as `match` runs). An Analyzer is strictly a three-stage sequential pipeline:

```text
  Raw Input String
     |
     v
  [1. Character Filters]   (0 or more)  -> Transform raw character stream
     |                                     e.g. strip HTML tags, replace "&" -> " and "
     v
  [2. Tokenizer]           (exactly 1)  -> Split stream into discrete tokens
     |                                     + record position & start/end offsets
     v
  [3. Token Filters]       (0 or more)  -> Add, remove, or modify tokens
     |                                     e.g. lowercase, asciifolding, stemmer, synonym
     v
  Final Indexed Terms -> Lucene Inverted Index (.tim / .doc / .pos)
```

### Stage 1: Character Filters (0 or more)

Operate on the raw string **before** tokenization (preserving offset mappings back to original text for accurate highlighting):

| Character Filter | What It Does | Example |
| :--- | :--- | :--- |
| `html_strip` | Strips HTML tags and decodes HTML entities (`&amp;` -> `&`). | `"<b>Caf&eacute;</b>"` -> `"Café"` |
| `mapping` | Deterministic key-value substring replacements. | `":)" => " _smile_ "`, `"&" => " and "` |
| `pattern_replace` | Regex-based find/replace. | `"(\\d+)-(\\d+)"` -> `"$1$2"` (normalize phone numbers/SKUs) |

### Stage 2: Tokenizer (exactly 1)

Chops the character stream into ordered **tokens** and assigns `position`, `start_offset`, and `end_offset`:

| Tokenizer | Behavior | `"ES-8.15 is fast!"` Output |
| :--- | :--- | :--- |
| `standard` | Unicode Text Segmentation (breaks on whitespace and most punctuation). Default. | `["ES", "8.15", "is", "fast"]` |
| `whitespace` | Splits **only** on whitespace characters. | `["ES-8.15", "is", "fast!"]` |
| `letter` | Breaks whenever a non-letter character appears (drops digits). | `["ES", "is", "fast"]` |
| `keyword` | Emits the **entire string** as one single token (still allows token filters like `lowercase`!). | `["ES-8.15 is fast!"]` |
| `edge_ngram` | Emits prefix slices anchored at the start of words (`min_gram`/`max_gram`). | `"fast"` (`2..4`) -> `["fa", "fas", "fast"]` |
| `ngram` | Sliding window substrings anywhere inside text (heavy index bloat!). | `"fast"` (`2..2`) -> `["fa", "as", "st"]` |
| `path_hierarchy` | Splits file paths into progressive ancestor prefixes (great for folder filters). | `"/var/log/nginx"` -> `["/var", "/var/log", "/var/log/nginx"]` |

### Stage 3: Token Filters (0 or more)

Applied sequentially to the token stream. **Order matters!** (For example, place `lowercase` *before* `stop` or `synonym` so `"The"` matches lowercase stopword `"the"`.)

| Token Filter | Purpose | Example |
| :--- | :--- | :--- |
| `lowercase` | Normalizes tokens to lowercase. | `["ES", "Fast"]` -> `["es", "fast"]` |
| `asciifolding` | Converts accented/non-ASCII Unicode to ASCII equivalents. | `["café", "résumé"]` -> `["cafe", "resume"]` |
| `stop` | Removes high-frequency stopwords (`the`, `is`, `of`). Caution: breaks phrase searches like `"to be or not to be"` or `"The Who"`. | `["the", "search", "is", "on"]` -> `["search"]` |
| `stemmer` / `porter_stem` | Reduces inflected words to root stems so `"running"`, `"runs"`, `"ran"` match consistently. | `["running", "foxes"]` -> `["run", "fox"]` |
| `synonym` | Replaces or expands single-token synonyms. | `"laptop"` -> `["laptop", "notebook"]` |
| `synonym_graph` | Properly handles **multi-word synonyms** by maintaining correct token position graphs (recommended at search time). | `"nyc"` -> `["nyc", "new" -> "york" -> "city"]` |
| `shingle` | Combines adjacent tokens into bigrams/trigrams for faster phrase matching. | `["quick", "brown", "fox"]` -> `["quick brown", "brown fox"]` |

### Testing Analyzers Live with `POST /_analyze`

Before committing an analyzer to an index mapping, verify its exact token output using `_analyze`:

```bash
curl -X POST "http://localhost:9200/_analyze" \
  -H "Content-Type: application/json" \
  -d '{
    "char_filter": ["html_strip"],
    "tokenizer": "standard",
    "filter": ["lowercase", "asciifolding", "porter_stem"],
    "text": "<p>Running in the <b>Caf&eacute;</b> &mdash; fast searches!</p>"
  }'
```

Expected response:

```json
{
  "tokens": [
    { "token": "run",    "start_offset": 3,  "end_offset": 10, "type": "<ALPHANUM>", "position": 0 },
    { "token": "in",     "start_offset": 11, "end_offset": 13, "type": "<ALPHANUM>", "position": 1 },
    { "token": "the",    "start_offset": 14, "end_offset": 17, "type": "<ALPHANUM>", "position": 2 },
    { "token": "cafe",   "start_offset": 21, "end_offset": 31, "type": "<ALPHANUM>", "position": 3 },
    { "token": "fast",   "start_offset": 44, "end_offset": 48, "type": "<ALPHANUM>", "position": 4 },
    { "token": "search", "start_offset": 49, "end_offset": 57, "type": "<ALPHANUM>", "position": 5 }
  ]
}
```

Look at `start_offset` and `end_offset` for `"cafe"`: even after `html_strip` removed `<b>` and decoded `&eacute;`, Lucene kept exact character offsets back to the raw HTML string for highlighting! You can also run `POST /my_index/_analyze` with `"field": "title"` to inspect the exact analyzer bound to an existing field.

---

## 6. Custom Analyzers and Index vs Search-Time Analysis

Custom analyzers are declared under `settings.analysis` when creating an index (or while an index is **closed** — you cannot change an analyzer in place on an open index with existing inverted tokens).

### Why `edge_ngram` Must Be Index-Time ONLY

This is one of the classic Elasticsearch mistakes. Suppose you configure `edge_ngram` (`min_gram: 2, max_gram: 15`) as the **only** `analyzer` (so it runs at both index time AND search time):

1. You index `"Elasticsearch"` -> indexed tokens: `["el", "ela", "elas", "elast", ..., "elasticsearch"]`.
2. You index `"Elevate"` -> indexed tokens: `["el", "ele", "elev", "eleva", "elevat", "elevate"]`.
3. A user types `"elastic"`. If `edge_ngram` also runs at **search time**, the query `"elastic"` is tokenized into: `["el", "ela", "elas", "elast", "elasti", "elastic"]`!
4. The query now matches `"Elevate"` simply because both share the 2-letter token `"el"`! Every unrelated word sharing a 2-letter prefix pollutes your search results and kills relevance.

**The Fix**: Set `analyzer` (index-time) to `autocomplete_index` (with `edge_ngram`) and explicitly set **`search_analyzer`** to `standard` (or `autocomplete_search` with `lowercase` only):

```bash
curl -X PUT "http://localhost:9200/products_search" \
  -H "Content-Type: application/json" \
  -d '{
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 0,
      "analysis": {
        "filter": {
          "autocomplete_edge": {
            "type": "edge_ngram",
            "min_gram": 2,
            "max_gram": 15
          }
        },
        "analyzer": {
          "autocomplete_index": {
            "type": "custom",
            "tokenizer": "standard",
            "filter": ["lowercase", "asciifolding", "autocomplete_edge"]
          },
          "autocomplete_search": {
            "type": "custom",
            "tokenizer": "standard",
            "filter": ["lowercase", "asciifolding"]
          }
        }
      }
    },
    "mappings": {
      "properties": {
        "name": {
          "type": "text",
          "analyzer": "standard",
          "fields": {
            "autocomplete": {
              "type": "text",
              "analyzer": "autocomplete_index",
              "search_analyzer": "autocomplete_search"
            }
          }
        }
      }
    }
  }'
```

Now trace what happens:
- Document `"Elasticsearch"` indexes: `["el", "ela", "elas", ..., "elasticsearch"]`.
- Document `"Elevate"` indexes: `["el", "ele", "elev", "eleva", "elevat", "elevate"]`.
- User query `"elas"` analyzes at search time to **one exact token**: `["elas"]`.
- Matches `"Elasticsearch"`; does **NOT** match `"Elevate"`!

### Multi-Word Synonym Pitfalls (`synonym` vs `synonym_graph`)

Using the plain `synonym` token filter at **index time** for multi-word synonyms like `"ny, new york"` breaks phrase positions and forces a full `_reindex` every time marketing adds a new synonym. Even worse, expanding `"ny"` into `"new" "york"` at index time corrupts IDF frequencies and creates false phrase matches.

**Best practice (Elasticsearch 8.x)**: Apply **`synonym_graph`** at **search time** only (and update via the Synonyms API or reloadable synonym sets with `_reload_search_analyzers` — zero re-indexing needed!):

```bash
curl -X PUT "http://localhost:9200/docs_synonyms" \
  -H "Content-Type: application/json" \
  -d '{
    "settings": {
      "analysis": {
        "filter": {
          "search_synonyms": {
            "type": "synonym_graph",
            "synonyms": [
              "ny, new york, big apple",
              "k8s, kubernetes"
            ]
          }
        },
        "analyzer": {
          "synonym_search_analyzer": {
            "tokenizer": "standard",
            "filter": ["lowercase", "search_synonyms"]
          }
        }
      }
    },
    "mappings": {
      "properties": {
        "body": {
          "type": "text",
          "analyzer": "standard",
          "search_analyzer": "synonym_search_analyzer"
        }
      }
    }
  }'
```

`synonym_graph` constructs a proper DAG (token graph) where `"ny"` spans `positionLength: 3` parallel to `"new" -> "york"` (positions 0 -> 1 -> 2), so `match_phrase` queries match `"new york city"` and `"ny city"` accurately without cross-contamination. (Note: `synonym_graph` is designed for search-time only — Lucene cannot persist `positionLength` inside inverted index postings.)

---

## 7. Autocomplete Strategies Compared

Elasticsearch offers four distinct ways to implement type-ahead / autocomplete search. Picking the wrong one either bloats RAM/disk or produces poor UX:

| Strategy | Data Structure | Mid-String / Multi-Word? | Fuzzy / Typo? | Index Size Overhead | Best Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`edge_ngram` custom analyzer** | Inverted index terms | Multi-word supported; prefix per token | Optional | Medium-High | Full control over custom tokenizers, scoring, and filters |
| **`search_as_you_type` field** | Auto-created `_2gram`, `_3gram`, `_index_prefix` sub-fields | **Yes** (matches word sequences anywhere) | With `multi_match` | High (~2-3x of `text`) | Out-of-the-box Google-like search box across phrases |
| **`prefix` / `match_phrase_prefix`** | Term dictionary scan at query time | Prefix of last word only | No | **None** | Quick low-traffic autocomplete without changing mapping |
| **Completion Suggester (`completion`)** | In-memory **FST** (Finite State Transducer) | **Left-anchored prefix only** (unless multiple `input` variants) | Yes (`fuzziness`) | Low-Medium (**RAM resident!**) | Sub-millisecond keystroke suggestions (top 5 titles/queries) |

### Quick Examples of the Built-In Types

#### A. `search_as_you_type` (Zero custom analyzer boilerplate)

```bash
curl -X PUT "http://localhost:9200/movies" \
  -H "Content-Type: application/json" \
  -d '{
    "mappings": {
      "properties": {
        "title": { "type": "search_as_you_type" }
      }
    }
  }'

curl -X PUT "http://localhost:9200/movies/_doc/1?refresh=wait_for" \
  -H "Content-Type: application/json" \
  -d '{"title": "The Lord of the Rings"}'

# Matches "lord of r" using bool_prefix across shingles and prefix sub-field
curl -s "http://localhost:9200/movies/_search" \
  -H "Content-Type: application/json" \
  -d '{
    "query": {
      "multi_match": {
        "query": "lord of r",
        "type": "bool_prefix",
        "fields": ["title", "title._2gram", "title._3gram"]
      }
    }
  }'
```

#### B. Completion Suggester (Fastest Keystroke Latency via FST)

```bash
curl -X PUT "http://localhost:9200/suggest_demo" \
  -H "Content-Type: application/json" \
  -d '{
    "mappings": {
      "properties": {
        "suggest_title": { "type": "completion" }
      }
    }
  }'

curl -X PUT "http://localhost:9200/suggest_demo/_doc/1?refresh=wait_for" \
  -H "Content-Type: application/json" \
  -d '{
    "suggest_title": {
      "input": ["Mechanical Keyboard", "Keyboard Mechanical"],
      "weight": 50
    }
  }'

curl -s "http://localhost:9200/suggest_demo/_search" \
  -H "Content-Type: application/json" \
  -d '{
    "suggest": {
      "product-suggest": {
        "prefix": "mech",
        "completion": {
          "field": "suggest_title",
          "size": 5,
          "fuzzy": { "fuzziness": 1 }
        }
      }
    }
  }'
```

Remember: `completion` FSTs reside **off-heap in memory per segment** and are optimized purely for speed — they cannot combine cleanly with arbitrary complex `bool` filters (use `contexts` inside completion mappings for category/tenant filtering, or fall back to `edge_ngram` / `search_as_you_type` when filtering by complex ACLs and price ranges).
