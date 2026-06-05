# WrenAI Data Agent Semantic Layer Installation Guide

## Goal

This repository is a hands-on demo for building a Data Agent semantic layer with WrenAI, DuckDB, dbt jaffle_shop, and an AI coding agent.

The target workflow is:

```text
Database schema
  -> Wren context / MDL
  -> Business instructions
  -> Semantic memory
  -> Agent SQL generation
  -> DuckDB query execution
  -> Result
```

## Environment

Target environment:

- Windows 11 with WSL2 Ubuntu
- Python 3.11 or newer
- uv
- Node.js and npm
- Claude Code or Codex
- Git

Run commands inside WSL2 Ubuntu unless a step explicitly says otherwise.

## Repository Layout

Recommended structure:

```text
data-agent-semantic-layer-demo/
|-- README.md
|-- LICENSE
|-- .gitignore
|-- docs/
|-- raw/
|-- wren/
|-- scripts/
`-- screenshots/
```

Create missing directories from the repository root:

```bash
mkdir -p docs raw wren scripts screenshots
```

## Git Ignore Rules

The repository should not commit local databases, runtime output, credentials, or editor state.

Required patterns:

```gitignore
.venv/
.venvs/
*.duckdb
*.db
*.sqlite
*.sqlite3
.wren/
target/
.env
*.key
*.pem
.vscode/
.idea/
.DS_Store
```

## Read-Only Preflight

Run these checks before installing anything:

```bash
pwd
git status --short
python3 --version
git --version
node -v
npm -v
uv --version
claude --version
wren version
dbt --version
```

It is acceptable for `wren version` and `dbt --version` to fail before installation.

## Python Environment

Use a dedicated virtual environment outside the repository:

```bash
mkdir -p ~/.venvs
uv venv ~/.venvs/wren --python 3.11
source ~/.venvs/wren/bin/activate
python --version
```

If Python 3.11 is missing, install it through the system package manager only after confirming the command:

```bash
sudo apt update
sudo apt install -y python3.11 python3.11-venv python3.11-dev
```

## WrenAI and dbt Installation

Check the current official WrenAI quickstart before choosing the package name. Current documentation has referenced both the older `wren-engine[main]` package path and the newer `wrenai[memory,main]` package path.

Preferred command when following the current WrenAI Core quickstart:

```bash
uv pip install "wrenai[memory,main]"
```

Fallback if the official guide for the selected version still specifies `wren-engine`:

```bash
uv pip install "wren-engine[main]"
```

Install dbt with the DuckDB adapter:

```bash
uv pip install dbt-core dbt-duckdb
```

Verify:

```bash
wren version
dbt --version
```

## Wren Agent Skills

WrenAI skills are workflow guides for AI coding agents. The installed stub lets the agent fetch version-matched workflow content with commands such as `wren skills get onboarding`, `wren skills get generate-mdl`, and `wren skills get usage`.

Use the official installer form for the current release:

```bash
npx skills add Canner/WrenAI --skill '*'
```

If the current official documentation says auto-detection is enough, this shorter form is also valid:

```bash
npx skills add Canner/WrenAI
```

After installing skills, restart the AI coding agent session so the skill stub is loaded.

## jaffle_shop DuckDB Sample Data

Keep generated data outside the repository:

```bash
mkdir -p ~/data-agent-demo-data
cd ~/data-agent-demo-data
git clone https://github.com/dbt-labs/jaffle_shop_duckdb.git
cd jaffle_shop_duckdb
dbt build
ls -lh
pwd
```

Expected result: a `jaffle_shop.duckdb` database file in the sample project directory.

Record the absolute directory path. Wren's DuckDB profile expects the directory containing the `.duckdb` file, not necessarily the database file path itself.

## Wren Context Project

Create the Wren project inside this repository:

```bash
cd ~/data-agent-semantic-layer-demo
mkdir -p wren/jaffle-wren
cd wren/jaffle-wren
wren context init
```

Expected project files:

```text
wren_project.yml
models/
views/
relationships.yml
instructions.md
```

Remove generated examples only if they are present and clearly sample files:

```bash
rm -rf models/example_model views/example_view
```

## Wren Profile

Create a profile for the jaffle_shop DuckDB database:

```bash
wren profile add jaffle-shop --ui
```

If the browser does not open automatically from WSL2, copy the local URL from the terminal and open it in the Windows browser.

Use:

- Data source: `duckdb`
- Database path: the absolute directory containing `jaffle_shop.duckdb`

Bind the profile to the project:

```bash
wren context set-profile jaffle-shop
wren profile list
wren profile debug
```

## Generate MDL

From the Wren project directory:

```bash
cd ~/data-agent-semantic-layer-demo/wren/jaffle-wren
wren skills get onboarding
wren skills get generate-mdl
```

Ask the AI coding agent to use the Wren generate-MDL workflow to:

1. Inspect the DuckDB schema.
2. Generate model YAML files under `models/`.
3. Generate relationships in `relationships.yml`.
4. Add business rules in `instructions.md`.
5. Run validation and build commands.

Validate manually:

```bash
wren context validate
wren context build
wren memory index
```

Expected important outputs:

```text
models/
relationships.yml
instructions.md
target/mdl.json
```

## Business Rules

Add initial business definitions to `instructions.md`:

```markdown
## Business Definitions

- Revenue means paid order amount, excluding cancelled and refunded orders.
- Active customer means a customer with at least one paid order in the last 90 days.
- Repeat customer means a customer with two or more paid orders.

## Query Rules

- Use order_date for business time analysis.
- Do not use created_at for revenue analysis unless explicitly requested.
- Always limit exploratory result sets to 100 rows.
```

Rebuild after changing instructions:

```bash
wren context validate
wren context build
wren memory index
```

## Test Questions

Use the semantic layer to answer:

1. How many customers placed more than one order?
2. What are the top 5 customers by total revenue?
3. What is the monthly order count trend?
4. How many active customers do we have?

For each answer, capture:

- Natural language question
- Generated SQL
- Execution result
- Relevant MDL files or instructions used

## Git Safety

Before committing:

```bash
git status --short
```

Do not commit:

- `*.duckdb`
- `.env`
- `.wren/`
- `target/`
- local credentials

Prefer explicit staging:

```bash
git add README.md .gitignore docs raw wren scripts screenshots
git status --short
```

Commit only after reviewing the staged files.

## Success Criteria

The setup is complete when:

1. `wren version` works.
2. `dbt --version` works in the selected virtual environment.
3. Wren skills are installed and available to the selected AI agent.
4. jaffle_shop DuckDB sample data is built outside the repository.
5. A `jaffle-shop` Wren profile exists and points to the sample data directory.
6. The Wren context project is initialized under `wren/jaffle-wren`.
7. MDL model files and `relationships.yml` are generated.
8. `instructions.md` contains business definitions and query rules.
9. `wren context validate` and `wren context build` pass.
10. The agent can answer test questions and show generated SQL.
