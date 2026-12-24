# Notes per module

One file per refactoring module, written on the same branch as the code and merged through a pull request.

| module | Branch | What changes | Notes |
| --- | --- | --- | --- |
| 2 · Migrate legacy code | `module-1-migrating-legacy-code` | `customer_orders_legacy` and a working copy `fct_customer_orders` | [02-migrating-legacy-code.md](02-migrating-legacy-code.md) |
| 3 · Implement sources | `module-2-sources` | `_src_jaffle_shop.yml`, `_src_stripe.yml`, `{{ source() }}` everywhere | [03-implement-sources.md](03-implement-sources.md) |
| 4 · Choose a strategy | – | Refactor alongside the legacy model | [04-refactoring-strategy.md](04-refactoring-strategy.md) |
| 5 · CTE groupings and cleanup | `module-4-cte-groupings` | Import, logical and final CTEs; window functions instead of the self-join | planned |
| 6 · Staging models | `module-5a-staging` | Three `stg_` models with renamed columns and dollar amounts | planned |
| 7 · Intermediate model | `module-5b-intermediate` | `int_orders`, filters moved upstream, `valid_order_date` | planned |
| 8 · Final model | `module-5c-final-model` | `int_customers`, final `fct_customer_orders` with legacy column names | planned |
| 9 · Audit | `module-6-audit` | `audit_helper` comparison and a reconciliation query | planned |

Each note follows the same structure: What I built, What I learned, Checks, Gotcha.
