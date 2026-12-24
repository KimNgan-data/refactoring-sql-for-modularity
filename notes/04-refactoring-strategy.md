# Module 04 Refactoring strategy

## What I built

No new code in this module. I chose to refactor **alongside** the legacy model, using the two models from module 02:

- `models/legacy/customer_orders_legacy.sql`: the baseline, never edited
- `models/marts/fct_customer_orders.sql`: the new version, where all refactoring happens

| | In place | Alongside (chosen) |
|---|---|---|
| How it works | Edit the model already in use | Build a new model next to the old one |
| Baseline to compare | Only in Git history | Always in the warehouse |
| If I make a mistake | Downstream reports break on deploy | Reports still read the old model |
| Cost | Low | Extra compute, storage and cleanup |
| Best for | Small, easy-to-check changes | Long, complex queries |

## What I learned

- Working alongside gives me a baseline, so `audit_helper` can compare the two tables row by row
- Comparing after every small step shows which step caused a difference
- This query has nested subqueries, a self join and window functions, so mistakes are hard to spot by reading the code
- The legacy model can go only when the results match (or every difference is explained), the new model is stable in production, and nothing reads the old one

## Checks

- [x] `dbtf build` succeeds for both models
- [x] `customer_orders_legacy.sql` is unchanged since module 02
- [x] No other model uses `ref('customer_orders_legacy')`

## Gotcha

- Never fix logic in the legacy model. Once it changes, it is no longer a valid baseline
- Deleting a model file does not drop its table or view. When I retire the legacy model, I also have to drop it in the warehouse