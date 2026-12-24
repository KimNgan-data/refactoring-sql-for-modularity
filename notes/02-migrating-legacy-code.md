# Module 02 Migrating Legacy Code

## What I built

- `models/legacy/customer_orders_legacy.sql`: the original query, kept unchanged as the baseline (view)
- `models/marts/fct_cuatomer_orders.sql`: a copy of the same query, to be refactored in the next modules (table)

## What I learned

- The first step of refactoring is to run the old query in dbt without changing any logic
- A dbt model is only a `select`; dbt writes the `create view` / `create table` part
- Keeping the legacy model makes it possible to compare results later

## Checks
- [x] `dbt build -s customer_orders_legacy fct_customer_orders` succeeds for both models 
- [x] Both models return 99 rows in Snowflake