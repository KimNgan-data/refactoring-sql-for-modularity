# Module 3 Implementing Sources

## What I built

- `models/staging/jaffle_shop/_scr_jaffle_shop.yml`: source `jaffle_shop` with tables `customers` and `orders` 
- `models/staging/stripe/_scr_stripe.yml`: source `stripe` with table `payment`
- `models/marts/fct_customer_orders.sql`: every hard-coded `raw.` table replaced with `source()`

| Before | After|
|---|---|
| `raw.jaffle_shop.orders` | `{{source('jaffle_shop','orders')}}` |
| `raw.jaffle_shop.customers` | `{{source('jaffle_shop','customers')}}` |
| `raw.stripe.payment` | `{{source('stripe','payment')}}` |

`customer_orders_legacy.sql` still uses the hard-coded names, because it is the baseline

## What I learned

- A source tells dbt where a raw table lives. If the location changes, I only edit the YAML file
- `source('stripe','payment')` uses the source `name` and the table `name` from the YAML 
- dbt builds the lineage graph from `source()` and `ref()`. With hard-coded names, the model stands alone in the graph. 

## Checks
- [x] dbt build -s fct_customer_orders succeeds for models 
- [x] Lineage shows 3 sources feeding feeding `fct_customer_orders`
- [x] No `raw.` left in `fct_customer_orders.sql`
