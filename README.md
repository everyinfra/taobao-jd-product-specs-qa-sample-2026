# Taobao & JD.com E-Commerce Product Specs, Prices & Buyer Q&A Sample Dataset (2026)

> Fresh 2026 China e-commerce product listings, pricing, SKU metadata, and buyer Q&A from Taobao & JD.com in ZSTD Parquet + live API refresh script.

[![Rows](https://img.shields.io/badge/rows-167-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`167` total rows, `0.0 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/taobao-jd-product-specs-qa-sample-2026/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `taobao_products_2026.parquet` | 158 | 0.03 MB | [Download Parquet](https://github.com/everyinfra/taobao-jd-product-specs-qa-sample-2026/re |
| `jd_products_2026.parquet` | 5 | 0.01 MB | [Download Parquet](https://github.com/everyinfra/taobao-jd-product-specs-qa-sample-2026/re |
| `jd_buyer_qa_2026.parquet` | 4 | 0.00 MB | [Download Parquet](https://github.com/everyinfra/taobao-jd-product-specs-qa-sample-2026/re |

## Collected Tables & Schema Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `taobao_products_2026.parquet` | 158 | 29.4 KB | id, url, title, price, currency, price_basis |
| `jd_products_2026.parquet` | 5 | 5.3 KB | item_id, url, title, price, currency, review_count |
| `jd_buyer_qa_2026.parquet` | 4 | 4.0 KB | id, item_id, text, posted_date, author_name, ip_location |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/taobao-jd-product-specs-qa-sample-2026/releases/download/v2026.12/taobao_products_2026.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("taobao_products_2026.parquet")
```

## Schema Preview (`taobao_products_2026.parquet`)

| Column | Parquet Type |
| --- | --- |
| `id` | `VARCHAR` |
| `url` | `VARCHAR` |
| `title` | `VARCHAR` |
| `price` | `DOUBLE` |
| `currency` | `VARCHAR` |
| `price_basis` | `VARCHAR` |
| `location` | `VARCHAR` |
| `shop_name` | `VARCHAR` |
| `image_url` | `VARCHAR` |
| `original_price` | `DOUBLE` |
| `is_tmall` | `BOOLEAN` |
| `search_rank` | `BIGINT` |
| `free_shipping` | `BOOLEAN` |
| `images` | `VARCHAR[]` |
| `platform` | `VARCHAR` |
| `query_keyword` | `VARCHAR` |
| `captured_at_utc` | `TIMESTAMP WITH TIME ZONE` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Fetch live Taobao, JD.com, 1688, Pinduoduo, and 121 platform product specs, prices, reviews, and Q&A via EveryInfra API.

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-ds-tbjd-a&utm_source=github&utm_medium=dataset&utm_campaign=taobao-jd-product-specs-qa-sample-2026
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Taobao & JD.com product and Q&A snapshots collected in December 2026 via EveryInfra API) and enriched with reproducible refresh tooling._
