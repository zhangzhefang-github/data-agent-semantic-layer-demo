# Claude Code Task: WrenAI Data Agent Semantic Layer Demo

## Role

You are an AI engineering assistant working inside a WSL2 Ubuntu environment.

Your task is to help set up and validate a WrenAI-based Data Agent semantic layer demo project.

## Repository

Repository path:

```text
~/data-agent-semantic-layer-demo
```

Project name:

```text
data-agent-semantic-layer-demo
```

## Operating Rule

Do not blindly execute all commands.

First inspect the current environment and report the setup plan. Installation, network, and system package commands require explicit user confirmation before execution.

## Phase 1: Read-Only Diagnosis

Run only read-only checks first:

```bash
pwd
ls -la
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

If available, also check installed Wren skills:

```bash
wren skills list
ls ~/.claude/skills
ls ~/.claude/skills/wren
```

Report:

1. What is already installed.
2. What is missing.
3. Which commands need network access.
4. Which commands need sudo.
5. Which commands should run next.

## Phase 2: Project Structure

Create missing project directories:

```bash
mkdir -p docs raw wren scripts screenshots
```

Ensure `.gitignore` excludes:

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

## Phase 3: Python Environment

Use a virtual environment outside the repository:

```bash
mkdir -p ~/.venvs
uv venv ~/.venvs/wren --python 3.11
source ~/.venvs/wren/bin/activate
python --version
```

If Python 3.11 is unavailable, ask before running:

```bash
sudo apt update
sudo apt install -y python3.11 python3.11-venv python3.11-dev
```

## Phase 4: WrenAI and dbt Dependencies

Before installing WrenAI, check the current official quickstart and choose the package name that matches the current release.

Likely current command:

```bash
uv pip install "wrenai[memory,main]"
```

Possible fallback for older WrenAI Core documentation:

```bash
uv pip install "wren-engine[main]"
```

Install dbt:

```bash
uv pip install dbt-core dbt-duckdb
```

Validate:

```bash
wren version
dbt --version
```

## Phase 5: Wren Skills

Install Wren skills using the current official installer command.

Likely command:

```bash
npx skills add Canner/WrenAI --skill '*'
```

Short auto-detected form if supported:

```bash
npx skills add Canner/WrenAI
```

Restart the agent session after skill installation.

## Phase 6: Sample Dataset

Create sample data outside the repository:

```bash
mkdir -p ~/data-agent-demo-data
cd ~/data-agent-demo-data
git clone https://github.com/dbt-labs/jaffle_shop_duckdb.git
cd jaffle_shop_duckdb
dbt build
ls -lh
pwd
```

Record the absolute directory path containing `jaffle_shop.duckdb`.

## Phase 7: Wren Context Project

Create the Wren project:

```bash
cd ~/data-agent-semantic-layer-demo
mkdir -p wren/jaffle-wren
cd wren/jaffle-wren
wren context init
```

Create a profile:

```bash
wren profile add jaffle-shop --ui
```

Use:

- Data source: `duckdb`
- Database path: absolute directory containing `jaffle_shop.duckdb`

Bind and validate:

```bash
wren context set-profile jaffle-shop
wren profile list
wren profile debug
```

## Phase 8: Generate MDL

Use Wren workflow guides:

```bash
wren skills get onboarding
wren skills get generate-mdl
wren skills get usage
```

Then generate MDL for the jaffle_shop database:

1. Inspect the database schema.
2. Generate YAML model files under `models/`.
3. Infer relationships and update `relationships.yml`.
4. Add business definitions and query rules to `instructions.md`.
5. Run `wren context validate`.
6. Run `wren context build`.
7. Run `wren memory index` if available.

## Phase 9: Test Queries

Use the semantic layer to answer:

1. How many customers placed more than one order?
2. What are the top 5 customers by total revenue?
3. What is the monthly order count trend?
4. How many active customers do we have?

For each answer, show:

- Natural language question
- Generated SQL
- Execution result
- Relevant MDL or instruction context

## Phase 10: Documentation

Update project documentation with:

- Project goal
- Architecture
- Setup steps
- Wren context layout
- Test questions and observations

Create or update:

```text
docs/01-wrenai-installation-guide.md
docs/02-jaffle-shop-demo-notes.md
docs/03-semantic-layer-observations.md
```

## Phase 11: Git Safety

Before commit:

```bash
git status --short
```

Do not commit:

- `*.duckdb`
- `.env`
- `.wren/`
- `target/`
- local credentials

Prefer explicit staging over `git add .`:

```bash
git add README.md .gitignore docs raw wren scripts screenshots
git status --short
```

## Final Output Required

At the end, provide:

1. Completed steps.
2. Failed or skipped steps.
3. Files created or modified.
4. Commands executed.
5. Remaining issues.
6. Next recommended action.
