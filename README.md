# Taobao & JD.com E-Commerce Product Specs, Prices & Buyer Q&A Sample Dataset (2026)

[![Rows](https://img.shields.io/badge/rows-2,082%2B_Rolling-2563eb)](https://github.com/everyinfra/taobao-jd-product-specs-qa-sample-2026/releases/tag/v2026.12) [![Format](https://img.shields.io/badge/format-ZSTD_Parquet_%2B_CSV-16a34a)](https://github.com/everyinfra/taobao-jd-product-specs-qa-sample-2026/releases/tag/v2026.12) [![Hugging Face](https://img.shields.io/badge/Hugging_Face-Mirror-ffd21e)](https://huggingface.co/datasets/everyinfra/taobao-jd-product-specs-qa-sample-2026) [![License](https://img.shields.io/badge/license-CC_BY_4.0-64748b)](https://creativecommons.org/licenses/by/4.0/) [![DOI](https://img.shields.io/badge/Zenodo_DOI-10.5281%2Fzenodo.25296259-0f766e)](https://doi.org/10.5281/zenodo.25296259)

> **淘宝与京东商品参数价格及买家问答数据集 (2026) | Taobao & JD.com E-Commerce SKUs, Specs & Buyer Q&A Dataset**  
> Structured China e-commerce product listings, normalized pricing, SKU specs, and buyer Q&A pairs in ZSTD Parquet & CSV.  
> Plug live Taobao, JD.com, 1688 & 121 platforms directly into Claude / Cursor / Codex via **[EveryInfra MCP Server](https://everyinfra.com/?ref=g3-ds-tbjd-d&utm_source=github&utm_medium=readme&utm_campaign=tbjd-top5)**.

## 1-Line Zero-Download Quickstart

```sql
-- Query remote Parquet directly with DuckDB (zero manual download)
SELECT * FROM read_parquet('https://github.com/everyinfra/taobao-jd-product-specs-qa-sample-2026/releases/download/v2026.12/taobao_products_2026.parquet') LIMIT 10;
```

```python
# Or load directly from Hugging Face Datasets
from datasets import load_dataset
ds = load_dataset("everyinfra/taobao-jd-product-specs-qa-sample-2026")
```

## Live Data Preview (`data/sample_1k.csv`, first 5 rows)

| id | url | title | price | currency | price_basis |
| --- | --- | --- | --- | --- | --- |
| 975571749466 | https://item.taobao.com/item.htm?id=975571749466 | 华为freebuds se4 ANC无线蓝牙耳机2025新款运动降噪耳机华为耳机 | 185.59 | CNY | promotion |
| 1039411764568 | https://item.taobao.com/item.htm?id=103941176456… | 【小米耳机新品】红米耳机8 REDMIBuds 8 蓝牙耳机通话降噪耳机 | 169.15 | CNY | promotion |
| 883680679526 | https://item.taobao.com/item.htm?id=883680679526 | 得力隔音耳罩降噪耳机睡眠头戴式专用静音宿舍学习耳塞套睡觉神器 | 45.9 | CNY | promotion |
| 970576269944 | https://item.taobao.com/item.htm?id=970576269944 | 华为耳机freebuds7i无线蓝牙政府补贴运动入耳式主动降噪耳机 | 368.0 | CNY | promotion |
| 938024820750 | https://item.taobao.com/item.htm?id=938024820750 | 耳机vivoTWSAir3Pro半入耳无线蓝牙降噪耳机官方正品 | 152.15 | CNY | promotion |

## Download Mirrors & Files

- **GitHub Release (`v2026.12` ZSTD Parquet)**: [`releases/tag/v2026.12`](https://github.com/everyinfra/taobao-jd-product-specs-qa-sample-2026/releases/tag/v2026.12)
- **Hugging Face Datasets**: [everyinfra/taobao-jd-product-specs-qa-sample-2026](https://huggingface.co/datasets/everyinfra/taobao-jd-product-specs-qa-sample-2026)
- **1,000-Row Sanitized CSV Preview**: [`data/sample_1k.csv`](data/sample_1k.csv) · **Schema**: [`data/schema.json`](data/schema.json)
- **Full Open Datasets Catalog (100+ Vertical Repos)**: [bestdataapi.com/datasets/](https://bestdataapi.com/datasets/)

## One-Click MCP Integration for Coding Agents (Claude / Cursor / Codex)

```json
{
  "mcpServers": {
    "everyinfra": {
      "command": "npx",
      "args": ["-y", "@everyinfra/mcp-server"],
      "env": { "EVERYINFRA_API_KEY": "YOUR_KEY" }
    }
  }
}
```

Backed by **94.04%** live MCP tool reliability across 10,644 production agent invocations (CERN Zenodo DOI: [`10.5281/zenodo.25315581`](https://doi.org/10.5281/zenodo.25315581)). Get started free (no card): **[everyinfra.com](https://everyinfra.com/?ref=g3-ds-tbjd-d&utm_source=github&utm_medium=readme&utm_campaign=tbjd-top5)**.


---
*Published under CC BY 4.0. Upstream public source attribution preserved.*
