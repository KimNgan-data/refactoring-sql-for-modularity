<h1 align="center">Refactoring SQL for Modularity · Practice Project</h1>

<p align="center">
  <img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white" alt="dbt">
  <img src="https://img.shields.io/badge/SQL-336791?style=flat-square" alt="SQL">
  <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white" alt="Snowflake">
</p>

<p align="center">
  My hands-on project for the <b>Refactoring SQL for Modularity (VS Code)</b> course by dbt Labs:
  taking one long legacy SQL query, rebuilding it as modular dbt models,
  and proving with an audit that the results did not change.
</p>

## 🎯 What this project covers

- **Migration**: moving a legacy query into dbt 1:1 and keeping the original for comparison
- **Sources**: replacing hard-coded `raw.` tables with `{{ source() }}`
- **CTE structure**: import CTEs, logical CTEs, a final CTE and `select * from final`
- **Layers**: staging models for 1:1 cleanup, intermediate models per grain, one final fact model
- **Performance and correctness**: window functions instead of a self-join, aggregating before joining to remove fan-out
- **Auditing**: comparing the legacy and refactored models with `audit_helper`

## 🔀 Refactoring process

Each step is built on its own branch and merged through a pull request.

| Step | What I do | Branch | Status |
| --- | --- | --- | --- |
| 1 · Migrate legacy code | Copy the legacy query into `models/legacy/` and a working copy into `models/marts/` | `step-1-migrate-legacy` | ⬜ To do |
| 2 · Implement sources | Declare `jaffle_shop` and `stripe` sources, replace the 6 hard-coded tables | `step-2-sources` | ⬜ To do |
| 3 · Choose a strategy | Refactor alongside the legacy model (no new code) | – | ⬜ To do |
| 4 · CTE groupings and cleanup | Lowercase, formatting, import/logical/final CTEs, window functions | `step-4-cte-groupings` | ⬜ To do |
| 5a · Staging models | `stg_jaffle_shop__customers`, `stg_jaffle_shop__orders`, `stg_stripe__payment` | `step-5a-staging` | ⬜ To do |
| 5b · Intermediate model | `int_orders`: payments aggregated per order, filters moved upstream | `step-5b-intermediate` | ⬜ To do |
| 5c · Final model | `int_customers` and a clean `fct_customer_orders` | `step-5c-final-model` | ⬜ To do |
| 6 · Audit | `audit_helper` row counts and column comparison, every difference explained | `step-6-audit` | ⬜ To do |

## 🗂️ Target structure

```text
models/
├── legacy/
│   └── customer_orders_legacy.sql      # original query, kept for the audit
├── staging/
│   ├── jaffle_shop/
│   │   ├── _src_jaffle_shop.yml
│   │   ├── stg_jaffle_shop__customers.sql
│   │   └── stg_jaffle_shop__orders.sql
│   └── stripe/
│       ├── _src_stripe.yml
│       └── stg_stripe__payment.sql
└── marts/
    ├── intermediate/
    │   ├── int_orders.sql              # one row per order
    │   └── int_customers.sql           # customer-level metrics
    └── fct_customer_orders.sql         # final model
packages.yml                            # audit_helper
```

```mermaid
flowchart LR
  c[(jaffle_shop.customers)] --> sc[stg_jaffle_shop__customers]
  o[(jaffle_shop.orders)] --> so[stg_jaffle_shop__orders]
  p[(stripe.payment)] --> sp[stg_stripe__payment]
  so --> io[int_orders]
  sp --> io
  io --> ic[int_customers]
  sc --> ic
  ic --> f[fct_customer_orders]
```

## ▶️ How to run

1. The raw data comes from my [dbt-fundamentals](https://github.com/KimNgan-data/dbt-fundamentals) project: run its `setup/snowflake_setup.sql` once in Snowflake.
2. This project uses the same `jaffle_shop` profile in `~/.dbt/profiles.yml` (password read from `env_var('SNOWFLAKE_PASSWORD')`).
3. Clone the repo, open the folder in VS Code with the dbt extension, then run `dbtf debug`.
4. Models build into `<dev schema>_refactoring` (see `dbt_project.yml`), so they never overwrite the dbt-fundamentals models.

## 🔁 How I work

1. Branch off an up-to-date `main`: `git checkout main`, `git pull`, `git checkout -b step-N-<topic>`
2. Refactor, run `dbtf run -s +fct_customer_orders`, compare with the legacy model, commit in small steps
3. Write notes for the step in `notes/`, push, open a pull request, then squash and merge

📘 [Study guide (Vietnamese): theory and every practice step](study-guide/) · 📂 [Notes per step](notes/)
