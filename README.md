# data-agent-semantic-layer-demo

A demo project for building a semantic layer for a Data Agent using WrenAI, DuckDB, and dbt's `jaffle_shop` sample project.

## What This Demo Contains

This repository documents and scaffolds a working WrenAI semantic layer over a local DuckDB database:

```text
dbt jaffle_shop models
  -> DuckDB database
  -> Wren profile
  -> Wren MDL models and relationships
  -> Business instructions
  -> Memory index
  -> SQL queries through Wren
```

## Current Status

Completed locally:

- Python 3.11.12 virtual environment created at `~/.venvs/wren`.
- WrenAI installed as `wrenai==0.9.0`.
- dbt installed with `dbt-core==1.11.11` and `dbt-duckdb==1.10.1`.
- Wren agent skill stub installed under `.agents/skills/wren`.
- `dbt build` completed successfully for `dbt-labs/jaffle_shop_duckdb`.
- Wren profile `jaffle-shop` created for DuckDB.
- Wren context initialized at `wren/jaffle-wren`.
- MDL generated for 8 tables/views and 5 relationships.
- `wren context validate`, `wren context build`, and `wren memory index` all passed.

The generated DuckDB database is intentionally outside this repository:

```text
~/data-agent-demo-data/jaffle_shop_duckdb/jaffle_shop.duckdb
```

## Repository Layout

```text
.
|-- .agents/skills/wren/
|-- docs/
|   |-- 01-wrenai-installation-guide.md
|   |-- 02-jaffle-shop-demo-notes.md
|   `-- 03-semantic-layer-observations.md
|-- scripts/
|   `-- wren-jaffle-shop-profile.yml
`-- wren/jaffle-wren/
    |-- models/
    |-- relationships.yml
    |-- instructions.md
    |-- queries.yml
    `-- wren_project.yml
```

## Run Commands

Use the dedicated virtual environment:

```bash
source ~/.venvs/wren/bin/activate
cd ~/data-agent-semantic-layer-demo/wren/jaffle-wren
```

Validate and build:

```bash
wren context validate
wren context build
wren memory index
```

Run sample queries:

```bash
wren --sql "SELECT COUNT(*) AS customer_count FROM customers"
wren --sql "SELECT COUNT(*) AS order_count FROM orders"
```

## Verified Sample Results

- Customer count: `100`
- Order count: `99`
- Repeat customers: `29`
- Active customers: `59`
- Monthly order counts: January 2018 `29`, February 2018 `27`, March 2018 `35`, April 2018 `8`

See [docs/02-jaffle-shop-demo-notes.md](docs/02-jaffle-shop-demo-notes.md) for setup details and [docs/03-semantic-layer-observations.md](docs/03-semantic-layer-observations.md) for semantic-layer notes.
