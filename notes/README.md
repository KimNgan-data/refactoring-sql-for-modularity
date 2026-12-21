# Notes per step

One file per refactoring step, written on the same branch as the code and merged through a pull request.

| Step | Branch | What changes | Notes |
| --- | --- | --- | --- |
| 1 · Migrate legacy code | `step-1-migrate-legacy` | `customer_orders_legacy` and a working copy `fct_customer_orders` | planned |
| 2 · Implement sources | `step-2-sources` | `_src_jaffle_shop.yml`, `_src_stripe.yml`, `{{ source() }}` everywhere | planned |
| 3 · Choose a strategy | – | Refactor alongside the legacy model | planned |
| 4 · CTE groupings and cleanup | `step-4-cte-groupings` | Import, logical and final CTEs; window functions instead of the self-join | planned |
| 5a · Staging models | `step-5a-staging` | Three `stg_` models with renamed columns and dollar amounts | planned |
| 5b · Intermediate model | `step-5b-intermediate` | `int_orders`, filters moved upstream, `valid_order_date` | planned |
| 5c · Final model | `step-5c-final-model` | `int_customers`, final `fct_customer_orders` with legacy column names | planned |
| 6 · Audit | `step-6-audit` | `audit_helper` comparison and a reconciliation query | planned |

Each note follows the same structure: What I built, What I learned, Checks, Gotcha.
