# Module 02: Mappings and Text Analysis — Q&A

---

### Q1. Explain the exact difference between `text` and `keyword` field types in Elasticsearch.

`text` and `keyword` are the two fundamental string field types, built for completely opposite query patterns:

- **`text`** passes the raw string through an **analyzer** (default: `standard`), breaking it into lowercased, searchable tokens stored inside Lucene's inverted index. Use `text` for human prose such as titles, descriptions, comments, and log messages queried with `match` or `match_phrase`. Because `text` fields have **`doc_values` disabled**, you cannot sort or aggregate on them without enabling memory-heavy `fielddata`.
- **`keyword`** skips tokenization completely and stores the exact string as a **single verbatim token** (case-sensitive unless normalized by a `normalizer`). It has **`doc_values` enabled by default**, enabling fast exact `term` filters, sorting, and `terms` aggregations on IDs, SKUs, statuses, regions, and email addresses.

```json
POST /products/_search
{
  "query": {
    "bool": {
      "must":   [{ "match": { "description": "wireless ergonomic mouse" } }],
      "filter": [{ "term":  { "category": "Peripherals" } }]
    }
  },
  "sort": [{ "sku": "asc" }]
}
```

A classic beginner bug is running `term` on a `text` field with `"Peripherals"` (capital P): the inverted index only holds `"peripherals"` (lowercase), so `term` returns zero hits! Always pair `match` with `text` and `term` / `sort` / `aggs` with `keyword`.

---

### Q2. What are `multi-fields` and why does Elasticsearch default strings to `text` + `.keyword`?

**Multi-fields** (`fields` parameter) let Elasticsearch index the exact same JSON source value into multiple independent Lucene fields with different data types or analyzers — without duplicating the string inside `_source`.

When Elasticsearch dynamically maps an unknown JSON string, it cannot guess whether your application will run full-text search on it, exact-match filter on it, or aggregate/sort on it. To work out of the box for both patterns, dynamic mapping generates:

- `title` (`type: "text"`) — for full-text `match` relevance queries.
- `title.keyword` (`type: "keyword"`, `ignore_above: 256`) — for exact `term` filters, sorting, and aggregations.

```json
PUT /books
{
  "mappings": {
    "properties": {
      "title": {
        "type": "text",
        "fields": {
          "keyword":  { "type": "keyword", "ignore_above": 256 },
          "english":  { "type": "text", "analyzer": "english" }
        }
      }
    }
  }
}
```

In production, explicit mappings should **remove** unused sub-fields! Indexing a 10 KB log `message` with a `.keyword` sub-field wastes CPU, or keeping `text` on a UUID wastes inverted index disk space and term-dictionary RAM.

---

### Q3. Explain the `object` array flattening problem and how `nested` fixes it (with a concrete JSON example).

By default, JSON arrays of sub-objects are mapped with type `object`. Lucene stores flat fields inside a single document and **has no native boundary between array elements**, so it flattens sibling objects into independent parallel arrays.

Given this document:

```json
{
  "team": "Platform",
  "members": [
    { "name": "Alice", "role": "admin" },
    { "name": "Bob",   "role": "viewer" }
  ]
}
```

With default `object` mapping, Lucene indexes:

```text
members.name: ["alice", "bob"]
members.role: ["admin", "viewer"]
```

A `bool.must` query for `members.name: "Alice" AND members.role: "viewer"` **falsely matches** this document because `"alice"` exists somewhere in `members.name` and `"viewer"` exists somewhere in `members.role`.

Mapping `members` as `"type": "nested"` solves this by indexing **each array item as a hidden, separate Lucene document** adjacent to the parent doc inside the same segment. You then query it with a `nested` wrapper specifying `"path": "members"`:

```json
POST /teams/_search
{
  "query": {
    "nested": {
      "path": "members",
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
}
```

Now the query returns **0 hits** because no single hidden child document pairs Alice with `viewer`. Remember that updating one nested element re-indexes the parent plus every sibling nested child.

---

### Q4. Compare `dynamic: true`, `dynamic: false`, and `dynamic: "strict"` in mappings.

The `dynamic` parameter controls what Elasticsearch does when a document introduces a field name not yet declared in the index mapping:

- **`dynamic: true` (default)**: Automatically infers the field's data type, updates the cluster-wide index mapping, indexes the value, and keeps it in `_source`. Convenient for exploration, risky in production due to type guessing errors and mapping explosions.
- **`dynamic: false`**: Silently **ignores** the unknown field for indexing (it is **not** searchable, sortable, or aggregatable and does **not** alter the cluster state mapping). The original JSON value is **still stored inside `_source`** and returned on `GET` / `_search`.
- **`dynamic: "strict"`**: Rejects the entire document with HTTP `400 Bad Request` (`strict_dynamic_mapping_exception`). Nothing is indexed or stored.

```json
PUT /payments
{
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "payment_id": { "type": "keyword" },
      "metadata": {
        "type": "object",
        "dynamic": false
      }
    }
  }
}
```

Combining `dynamic: "strict"` at the index root with `dynamic: false` (or `type: "flattened"`) on an explicit `metadata` container gives you strict schema safety on core fields while allowing noisy optional payloads without blowing up the mapping.

---

### Q5. What are `doc_values` vs `fielddata`, and why is `fielddata` dangerous on `text` fields?

Inverted indices answer *"which documents contain term X?"* efficiently, but sorting, aggregations, and scripts need the exact **opposite** lookup: *"what value does document Y hold for field F?"*

- **`doc_values`**: An **on-disk columnar store** built at index time for `keyword`, numeric, `date`, `boolean`, `ip`, and `geo_point` fields. Because it lives on disk in immutable segments managed by the **OS page cache**, it uses virtually zero JVM heap and never triggers Garbage Collection pauses.
- **`fielddata`**: Used **only** for `text` fields (where `doc_values` cannot exist because one field contains many analyzed tokens). It is disabled by default (`fielddata: false`). If you turn it on, Elasticsearch un-inverts the entire shard's inverted index **inside the JVM heap** on the first aggregation or sort query — and keeps it pinned there.

```json
// DANGEROUS — avoid in production! Use a .keyword multi-field instead.
PUT /logs/_mapping
{
  "properties": {
    "message": { "type": "text", "fielddata": true }
  }
}
```

On high-cardinality `text` fields (such as logs or article bodies), `fielddata` rapidly consumes gigabytes of JVM heap, triggers circuit-breaker exceptions (`circuit_breaking_exception`), causes stop-the-world GC pauses, and can crash data nodes with `OutOfMemoryError`. Always aggregate or sort on a `keyword` sub-field backed by `doc_values`.

---

### Q6. Walk through the three stages of an Elasticsearch Analyzer (Character Filter, Tokenizer, Token Filter).

Every `text` field runs through an Analyzer pipeline in a strict three-stage order to transform raw text into normalized index terms:

1. **Character Filters (0 or more)**: Run on the raw character stream **before** splitting into tokens. They add, remove, or substitute characters while updating offset maps so highlighting still points to the original text. Examples: `html_strip` (removes HTML tags), `mapping` (replaces `&` with ` and `), `pattern_replace` (regex cleanup).
2. **Tokenizer (exactly 1)**: Splits the character stream into an ordered stream of discrete **tokens**, assigning `position` (`0, 1, 2...`), `start_offset`, and `end_offset`. Examples: `standard`, `whitespace`, `letter`, `keyword`, `edge_ngram`, `path_hierarchy`.
3. **Token Filters (0 or more)**: Modify, drop, or inject tokens sequentially. Order is critical — for instance, apply `lowercase` **before** `stop` so `"The"` gets lowercased to `"the"` before stopword removal checks it. Examples: `lowercase`, `asciifolding`, `stop`, `porter_stem`, `synonym_graph`, `shingle`.

```json
POST /_analyze
{
  "char_filter": ["html_strip"],
  "tokenizer": "standard",
  "filter": ["lowercase", "asciifolding", "porter_stem"],
  "text": "<b>R&eacute;sum&eacute;s</b> &amp; Running"
}
// Output tokens: ["resum", "run"] (or ["resum", "and", "run"] with mapping char filter)
```

Notice the same analyzer pipeline runs both at **index time** (building postings) and by default at **search time** (tokenizing user queries), ensuring terms match cleanly.

---

### Q7. Why should `edge_ngram` be used at index time with a `standard` `search_analyzer` for autocomplete?

If you apply an `edge_ngram` filter (`min_gram: 2, max_gram: 15`) using only the `analyzer` parameter, Elasticsearch applies it at **both index time and search time**. That destroys precision on short prefix overlaps.

Consider two indexed product titles: `"Elasticsearch"` and `"Elevate"`:

- At index time, `"Elasticsearch"` produces: `["el", "ela", "elas", "elast", ..., "elasticsearch"]`.
- At index time, `"Elevate"` produces: `["el", "ele", "elev", "eleva", "elevat", "elevate"]`.

If a user types `"elas"` and `edge_ngram` also runs at **search time**, the query string becomes `["el", "ela", "elas"]`. Because both documents share the `"el"` token, `"Elevate"` falsely matches a user searching for `"elas"`!

```json
PUT /autocomplete_idx
{
  "settings": {
    "analysis": {
      "filter": { "e_ngram": { "type": "edge_ngram", "min_gram": 2, "max_gram": 15 } },
      "analyzer": {
        "ac_index":  { "tokenizer": "standard", "filter": ["lowercase", "e_ngram"] },
        "ac_search": { "tokenizer": "standard", "filter": ["lowercase"] }
      }
    }
  },
  "mappings": {
    "properties": {
      "name": {
        "type": "text",
        "analyzer": "ac_index",
        "search_analyzer": "ac_search"
      }
    }
  }
}
```

With `ac_search`, typing `"elas"` emits only the single token `["elas"]`, matching `"Elasticsearch"` precisely and excluding `"Elevate"`.

---

### Q8. What is `scaled_float` and why is it preferred over `float`/`double` for monetary values?

Standard `float` (32-bit) and `double` (64-bit) use IEEE 754 binary floating-point representation, which **cannot represent many exact base-10 decimals** such as `0.1`, `0.2`, or `19.99`. Across thousands of documents in `sum` or `avg` aggregations, tiny representation errors accumulate (e.g., `$0.10 + $0.20 = $0.30000000000000004`), causing reconciliation mismatches in billing or e-commerce dashboards.

`scaled_float` stores a decimal number internally as an **exact 64-bit integer (`long`)** multiplied by a fixed `scaling_factor`:

```json
PUT /invoices
{
  "mappings": {
    "properties": {
      "amount": {
        "type": "scaled_float",
        "scaling_factor": 100
      }
    }
  }
}
```

With `scaling_factor: 100`, `$19.99` is stored internally as integer `1999`, `$0.10` as `10`, and `$0.20` as `20`. Exact integer math produces `10 + 20 = 30` (returned cleanly as `0.3`). Furthermore, integer BKD trees compress far tighter than IEEE 754 floats, reducing disk usage and improving range-query speed. Choose a `scaling_factor` matching your precision need (`100` for cents, `10000` for sub-cent FX rates) — excess digits beyond the factor are rounded on index.

---

### Q9. How does `copy_to` improve query performance compared to `multi_match` across many fields?

When a user searches a single query box against 8 separate text fields (e.g., `title`, `subtitle`, `author`, `tags`, `summary`, `brand`, `sku`, `category`), a `multi_match` query must execute 8 separate inverted-index lookups, compute 8 scoring passes, and merge scores across all 8 fields per query.

`copy_to` merges the **raw field values** into a single synthetic target field at **index time**, without duplicating data in `_source`:

```json
PUT /products
{
  "mappings": {
    "properties": {
      "title":    { "type": "text", "copy_to": "search_all" },
      "brand":    { "type": "text", "copy_to": "search_all" },
      "category": { "type": "keyword", "copy_to": "search_all" },
      "search_all": { "type": "text" }
    }
  }
}

POST /products/_search
{
  "query": { "match": { "search_all": "sony headphones" } }
}
```

At search time, Elasticsearch evaluates only **one inverted index** (`search_all`), slashing query CPU and latency while letting a single phrase span across `brand` + `title` effortlessly. Trade-off: you pay slightly more disk space and lose per-field relevance boosting (e.g., `title^5 brand^2`); use `multi_match` when field weights differ.

---

### Q10. What is a Mapping Explosion and how can `flattened` or `dynamic: strict` prevent it?

Every unique field name in an index creates an entry in the **index mapping inside the cluster state**, which is serialized and replicated in RAM to every single node in the cluster. A **mapping explosion** occurs when dynamic JSON keys — such as UUIDs, session IDs, user-supplied query params, or pod names (`{"tags": {"req_88a1": 1, "req_99f2": 1}}`) — generate tens of thousands of unique field mappings.

Symptoms include slow cluster-state updates, stuck shard allocations, elevated JVM heap usage, and eventually hard write failures once `index.mapping.total_fields.limit` (default `1000`) is hit.

Two clean defenses prevent mapping explosions:

1. **`dynamic: "strict"`**: Rejects any document containing an undeclared key immediately (`400 Bad Request`), forcing schema changes through deliberate code review and index templates.
2. **`flattened` field type**: Collapses an entire unpredictable JSON object and all of its nested keys into **1 single mapping field**, indexing leaf values as unanalyzed `keyword` tokens:

```json
PUT /k8s_logs
{
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "service": { "type": "keyword" },
      "labels":  { "type": "flattened" }
    }
  }
}
```

With `flattened`, `labels.app`, `labels.pod_xyz`, and 50,000 arbitrary keys still count as **1 field** in cluster state. (Trade-off: no full-text analysis and no numeric range queries inside `flattened`.)

---

### Q11. Compare `nested` objects vs `join` (parent-child) vs denormalization.

Because Elasticsearch avoids cross-index SQL `JOIN`s, modeling 1-to-many relationships requires picking among three approaches based on **read-to-write ratio** and **array size**:

1. **Denormalization (preferred default)**: Flatten parent fields into each child document (e.g., repeating `customer_name` on every `order`). Reads execute blazingly fast against standalone documents with zero join overhead. Trade-off: updating a parent field requires updating every matching child doc via `_update_by_query`.
2. **`nested`**: Stores parent + child objects as hidden separate Lucene docs inside the **exact same segment block**. Fast block-join queries and zero cross-object false positives. Trade-off: updating even 1 child re-indexes the parent **and every sibling child** — unsuitable for arrays with thousands of constantly mutating items.
3. **`join` (parent-child)**: Keeps parent and child as **independent top-level JSON documents** collocated on the same shard via `?routing=<parent_id>`. Updating a child or adding a millionth child never touches the parent. Trade-off: `has_child` and `has_parent` queries are significantly slower and consume heap memory via global ordinals.

```json
PUT /qa_forum
{
  "mappings": {
    "properties": {
      "relation": {
        "type": "join",
        "relations": { "question": "answer" }
      }
    }
  }
}
// Index answer using parent routing so both land on the same shard:
// PUT /qa_forum/_doc/a1?routing=q1 -> {"relation": {"name": "answer", "parent": "q1"}}
```

Default to denormalization whenever possible, use `nested` for small tightly coupled arrays, and reserve `join` strictly for high-churn 1-to-many graphs.

---

### Q12. What does `ignore_above` do on `keyword` fields?

`ignore_above` sets a maximum **UTF-8 character/byte length** threshold for indexing values inside a `keyword` field (defaulting to `256` on dynamically created `.keyword` multi-fields).

If a document contains a string **longer** than `ignore_above`:
- The field is **silently skipped** by the Lucene inverted index and `doc_values` (so `term` queries and aggregations will **not** match that value).
- The full untouched string **remains intact inside `_source`** and is still returned on `GET` / `_search`.

```json
PUT /audit_logs
{
  "mappings": {
    "properties": {
      "error_summary": {
        "type": "keyword",
        "ignore_above": 512
      }
    }
  }
}
```

`ignore_above` protects your cluster from two failure modes: first, Lucene imposes a hard **32,766-byte** limit per single keyword term — without `ignore_above`, a 40 KB stack trace crashes indexing with `BytesRefHash$MaxBytesLengthExceededException`. Second, indexing multi-kilobyte blobs as exact keywords bloats the term dictionary, FST memory, and columnar `doc_values` disk footprint for strings no user will ever filter by exact match.

---

### Q13. How do you test how Elasticsearch tokenizes a string before creating an index (`_analyze`)?

Use the `POST /_analyze` endpoint to dry-run built-in analyzers or ad-hoc combinations of `char_filter`, `tokenizer`, and `filter` directly against Elasticsearch's live analysis engine — with **no index required**.

```bash
curl -X POST "http://localhost:9200/_analyze" \
  -H "Content-Type: application/json" \
  -d '{
    "tokenizer": "standard",
    "filter": ["lowercase", "stop", "porter_stem"],
    "text": "The Distributed Systems are scaling rapidly!",
    "explain": true
  }'
```

Adding `"explain": true` outputs the intermediate token array produced **after every single stage** (`tokenizer` -> `lowercase` -> `stop` -> `porter_stem`), making it trivial to spot ordering mistakes (like placing a synonym filter after a stemmer).

Once an index exists, you can verify a **specific mapped field's analyzer** using:

```bash
curl -X POST "http://localhost:9200/products_search/_analyze" \
  -H "Content-Type: application/json" \
  -d '{
    "field": "name.autocomplete",
    "text": "Mechanical"
  }'
```

Always validate custom analyzers with `_analyze` across real edge cases (hyphenated SKUs, Unicode accents, HTML entities, contractions) before indexing millions of records.

---

### Q14. What is the difference between `store: true` and `_source`?

- **`_source`** is a hidden meta-field storing the **entire original JSON document** (compressed with LZ4/DEFLATE blocks) exactly as submitted. It powers returning search hits, partial `_update` operations, Painless scripts, `_reindex`, and default highlighting. Because `_source` is enabled by default, every field's original value is already retrievable without extra flags.
- **`store: true`** is a per-field mapping parameter (default `false`) that writes an **extra separate copy** of that single field into Lucene's stored-fields file outside `_source`.

```json
PUT /huge_docs
{
  "mappings": {
    "properties": {
      "doc_title": { "type": "text", "store": true },
      "raw_blob":  { "type": "text", "index": false }
    }
  }
}

POST /huge_docs/_search
{
  "_source": false,
  "fields": ["doc_title"],
  "query": { "match": { "doc_title": "architecture" } }
}
```

Enabling `store: true` normally **wastes disk space** via duplication. It makes sense in only two scenarios: (1) `_source` is explicitly disabled to save storage on massive write-only archives, or (2) documents contain multi-megabyte blobs inside `_source` and you need to fetch tiny `doc_title` metadata without decompressing entire megabyte `_source` blocks (note that `doc_values` / `fields` API often covers unanalyzed fields even more cheaply).

---

### Q15. How do `synonym` and `synonym_graph` token filters handle multi-word synonyms?

Single-word synonyms (`"laptop, notebook"`) occupy position length `1` and behave cleanly with the classic `synonym` filter. **Multi-word synonyms** (`"ny, new york"` or `"sre, site reliability engineer"`) break the classic `synonym` filter because it cannot emit `positionLength` metadata: it flattens `"new"`, `"york"`, and `"ny"` into misaligned positions, causing `match_phrase` queries to miss real matches or produce garbage cross-term phrase matches.

**`synonym_graph`** preserves a true **Directed Acyclic Graph (DAG)** of token positions and `positionLength` spans:

- `"ny"` sits at position `0` with `positionLength: 2`.
- `"new"` sits at position `0` (`positionLength: 1`) -> `"york"` sits at position `1` (`positionLength: 1`).
- A subsequent word `"city"` sits cleanly at position `2` in **both** graph paths!

```json
PUT /tech_docs
{
  "settings": {
    "analysis": {
      "filter": {
        "tech_syn": {
          "type": "synonym_graph",
          "synonyms": ["k8s, kubernetes", "aws, amazon web services"]
        }
      },
      "analyzer": {
        "tech_search": {
          "tokenizer": "standard",
          "filter": ["lowercase", "tech_syn"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "body": { "type": "text", "analyzer": "standard", "search_analyzer": "tech_search" }
    }
  }
}
```

Because Lucene inverted indices cannot store `positionLength` at index time, always apply `synonym_graph` as a **`search_analyzer`** (never index-time). Bonus: search-time synonyms can be updated live using `POST /tech_docs/_reload_search_analyzers` without re-indexing.
