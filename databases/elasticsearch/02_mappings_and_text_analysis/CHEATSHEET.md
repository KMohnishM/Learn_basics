# Module 02: Mappings and Text Analysis — Cheatsheet

## Dynamic Mapping Modes

| Mode | Unmapped Field Indexed? | In `_source`? | Mapping Updated? | When to Use |
| :--- | :--- | :--- | :--- | :--- |
| `true` (default) | Yes (guessed type) | Yes | Yes | Prototyping; risk of type mismatch / mapping explosion |
| `false` | No (not searchable) | Yes | No | Extra payload attributes returned but never queried |
| `"strict"` | No (HTTP `400` error) | No (rejected) | No | Production indices requiring strict schemas |
| `"runtime"` | Query-time script | Yes | Runtime only | Dynamic log fields without inverted index bloat |

## Core Field Data Types

| Type | Analyzed? | `doc_values`? | Sort / Agg? | Key Use Case |
| :--- | :--- | :--- | :--- | :--- |
| `text` | Yes | No | No (`fielddata` risky) | Full-text prose (`match`, `match_phrase`) |
| `keyword` | No | Yes | Yes | Exact IDs, enums, tags (`term`, filters, aggs) |
| Multi-field (`fields`) | Per sub-field | Per sub-field | Via `.keyword` | `text` + `.keyword` on same JSON field |
| `long` / `integer` / `short` | No (BKD tree) | Yes | Yes | Whole numbers & fast numeric range queries |
| `scaled_float` | No (BKD tree) | Yes | Yes | Currency/exact decimals (`scaling_factor: 100`) |
| `date` | No (BKD tree) | Yes | Yes | UTC `epoch_millis`, ISO-8601, custom `format` |
| `boolean` | No | Yes | Yes | Flags (`true` / `false`) |
| `ip` | No (BKD tree) | Yes | Yes | IPv4/IPv6 + CIDR queries (`10.0.0.0/8`) |
| `geo_point` | No | Yes | Yes | `lat`/`lon`, `geo_distance`, bounding box |
| `flattened` | No (all `keyword`) | Yes | Yes | Arbitrary JSON keys in **1 mapping field** |
| `object` (default) | Sub-fields flat | Sub-fields | Sub-fields | Single nested object (flattens arrays!) |
| `nested` | Hidden child docs | Per child | Via `nested` agg | Arrays of objects needing independent matching |
| `join` | Parent/child docs | Yes | `has_child` / `has_parent` | High-churn 1:N (must share `?routing=parent_id`) |
| `search_as_you_type` | Auto shingles | No | No | Built-in `bool_prefix` multi-word autocomplete |
| `completion` | In-memory FST | No | No | Fastest prefix suggestions (RAM-resident) |

## Essential Mapping Parameters

| Parameter | Default | Purpose |
| :--- | :--- | :--- |
| `index` | `true` | `false` skips inverted index (display-only `_source` field) |
| `doc_values` | `true` (not `text`) | On-disk columnar store; set `false` on filter-only IDs to save disk |
| `store` | `false` | Duplicate field outside `_source` (avoid unless `_source` disabled) |
| `null_value` | `null` | Substitute value indexed when field is explicitly JSON `null` |
| `copy_to` | None | Merge multiple raw fields into 1 search target (faster than `multi_match`) |
| `ignore_above` | `256` (dynamic) | Skip indexing `keyword` strings longer than N chars (prevents 32 KB limit error) |

## Text Analysis Pipeline Components

| Stage (Order) | Count | Common Built-ins | Purpose |
| :--- | :--- | :--- | :--- |
| Character Filter | `0+` | `html_strip`, `mapping`, `pattern_replace` | Clean raw string before splitting; preserves offsets |
| Tokenizer | **Exactly `1`** | `standard`, `whitespace`, `letter`, `keyword`, `ngram`, `edge_ngram`, `path_hierarchy` | Split string into tokens + record positions & offsets |
| Token Filter | `0+` | `lowercase`, `asciifolding`, `stop`, `stemmer` / `porter_stem`, `synonym`, `synonym_graph`, `shingle` | Normalize, stem, drop stopwords, expand synonyms |

## Custom Analyzer & `_analyze` Template

```json
PUT /autocomplete_demo
{
  "settings": {
    "analysis": {
      "filter": {
        "ac_edge": { "type": "edge_ngram", "min_gram": 2, "max_gram": 15 },
        "syn_grp": { "type": "synonym_graph", "synonyms": ["k8s, kubernetes"] }
      },
      "analyzer": {
        "ac_index":  { "tokenizer": "standard", "filter": ["lowercase", "asciifolding", "ac_edge"] },
        "ac_search": { "tokenizer": "standard", "filter": ["lowercase", "asciifolding", "syn_grp"] }
      }
    }
  },
  "mappings": {
    "properties": {
      "name": {
        "type": "text",
        "analyzer": "ac_index",
        "search_analyzer": "ac_search",
        "fields": { "keyword": { "type": "keyword", "ignore_above": 256 } }
      }
    }
  }
}
```

```bash
# Dry-run any analyzer pipeline (add "explain": true for stage-by-stage trace)
curl -X POST "http://localhost:9200/_analyze" -H "Content-Type: application/json" \
  -d '{"char_filter":["html_strip"],"tokenizer":"standard","filter":["lowercase","porter_stem"],"text":"<b>Running</b> Fast"}'

# Test a mapped field's analyzer on an existing index
curl -X POST "http://localhost:9200/autocomplete_demo/_analyze" -H "Content-Type: application/json" \
  -d '{"field":"name","text":"Mechanical"}'

# Reload updated search-time synonyms without re-indexing
curl -X POST "http://localhost:9200/autocomplete_demo/_reload_search_analyzers"
```
