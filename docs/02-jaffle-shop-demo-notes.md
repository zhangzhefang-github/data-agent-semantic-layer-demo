# jaffle_shop Demo Notes

## Local Environment

The local setup was completed in WSL2 Ubuntu with a user-managed Python from `uv`.

Installed components:

- Python: `3.11.12`
- WrenAI: `0.9.0`
- dbt-core: `1.11.11`
- dbt-duckdb: `1.10.1`
- Node.js: `20.18.2`
- npm: `10.9.3`

The virtual environment is outside the repository:

```text
~/.venvs/wren
```

## Data Location

The dbt sample project and generated DuckDB database are outside this repository:

```text
~/data-agent-demo-data/jaffle_shop_duckdb
~/data-agent-demo-data/jaffle_shop_duckdb/jaffle_shop.duckdb
```

This keeps generated data out of git.

## dbt Build

The sample project was built with:

```bash
cd ~/data-agent-demo-data/jaffle_shop_duckdb
~/.venvs/wren/bin/dbt build
```

Result:

```text
PASS=28 WARN=0 ERROR=0 SKIP=0 NO-OP=0 TOTAL=28
```

Generated DuckDB objects:

```text
main.customers
main.orders
main.raw_customers
main.raw_orders
main.raw_payments
main.stg_customers
main.stg_orders
main.stg_payments
```

## Wren Profile

The Wren profile is named:

```text
jaffle-shop
```

Profile template:

```text
scripts/wren-jaffle-shop-profile.yml
```

Connection fields:

```yaml
datasource: duckdb
url: /home/zzf/data-agent-demo-data/jaffle_shop_duckdb
format: duckdb
```

The profile was validated successfully.

## Wren Context

The Wren project lives at:

```text
wren/jaffle-wren
```

Validation result:

```text
Valid - 8 models, 0 views, 5 relationships.
```

Build result:

```text
Built: 8 models, 0 views -> target/mdl.json
```

Memory index result:

```text
Indexed 51 schema items, 25 seed queries.
```

`target/` is generated runtime output and is ignored by git.
