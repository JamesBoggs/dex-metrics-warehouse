# DEX Trading Metrics Warehouse (SQL-Only)

A portfolio-grade **analytics engineering** repo: star schema, governed KPIs, cohort + funnel analyses, and SQL tests. Runs on **DuckDB** (recommended) or **Postgres**.

## Quickstart (DuckDB)
```bash
duckdb dex.duckdb -c ".read sql/duckdb/00_load_raw.sql"
duckdb dex.duckdb -c ".read sql/duckdb/01_build_staging.sql"
duckdb dex.duckdb -c ".read sql/duckdb/02_build_marts.sql"
duckdb dex.duckdb -c ".read sql/duckdb/03_tests.sql"
duckdb dex.duckdb -c ".read analysis/queries.sql"
```

## Star schema (grain)
- `marts.fact_swaps`: 1 row per swap (tx_hash + log_index)
- `marts.dim_*`: 1 row per entity (wallet/token/pool/date)

See `METRICS.md`.
# dex-metrics-warehouse
