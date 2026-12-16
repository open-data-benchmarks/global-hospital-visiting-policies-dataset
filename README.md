# Global Hospital Overnight Companion & Visiting Policies Dataset (77 Countries)

> 7,648 verbatim policy quotes from 2,264 hospitals across 77 countries/regions on overnight companion rules — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-7,688-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`7,688` total rows, `0.4 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/global-hospital-visiting-policies-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `global_hospital_visiting_policies_dataset.parquet` | 7,688 | 0.40 MB | [Download Parquet](https://github.com/open-data-benchmarks/global-hospital-visiting-polici |

## Dataset Files & Schema Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `global_hospital_visiting_policies_dataset.parquet` | 7,688 | 0.40 MB | hospital_id, hospital, country, website, source_url |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/global-hospital-visiting-policies-dataset/releases/download/v2026.12/global_hospital_visiting_policies_dataset.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("global_hospital_visiting_policies_dataset.parquet")
```

## Schema Preview (`global_hospital_visiting_policies_dataset.parquet`)

| Column | Parquet Type |
| --- | --- |
| `hospital_id` | `VARCHAR` |
| `hospital` | `VARCHAR` |
| `country` | `VARCHAR` |
| `website` | `VARCHAR` |
| `source_url` | `VARCHAR` |
| `unit` | `VARCHAR` |
| `overnight` | `VARCHAR` |
| `people_count` | `VARCHAR` |
| `min_age` | `VARCHAR` |
| `must_be_related` | `VARCHAR` |
| `quote` | `VARCHAR` |
| `status` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-hosp-d&utm_source=github&utm_medium=dataset&utm_campaign=global-hospital-visiting-policies-dataset) for structured `googlemaps` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/hospital-companions and original public open records) and enriched with reproducible refresh tooling._
