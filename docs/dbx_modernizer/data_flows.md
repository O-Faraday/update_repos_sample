# Data flows

What the code reads and writes, from the code and from Unity Catalog lineage.

```mermaid
flowchart LR
  n1[/"/Volumes/demo/update_repos_sample/raw/customers"/]
  n2[/"/Volumes/demo/update_repos_sample/raw/exports/orders"/]
  n3[/"/Volumes/demo/update_repos_sample/raw/orders"/]
  n4[("demo.update_repos_sample.customers")]
  n5[("demo.update_repos_sample.orders_clean")]
  n6[("demo.update_repos_sample.orders_raw")]
  n7[("demo.update_repos_sample.stg_customers")]
  n8[("demo.update_repos_sample.stg_orders")]
  n9[("demo.update_repos_sample_marts.customer_orders")]
  n10[("demo.update_repos_sample_marts.daily_revenue")]
  n11["src/ingest/load_customers"]
  n12["src/ingest/load_orders"]
  n13["src/ops/export_partner"]
  n14["src/prepare/clean_orders"]
  n15["transform/models/marts/customer_orders.sql"]
  n16["transform/models/marts/daily_revenue.sql"]
  n17["transform/models/staging/stg_customers.sql"]
  n18["transform/models/staging/stg_orders.sql"]
  n1 --> n11
  n11 --> n4
  n3 --> n12
  n12 --> n6
  n5 --> n13
  n13 --> n2
  n6 --> n14
  n14 --> n5
  n7 --> n15
  n8 --> n15
  n15 --> n9
  n8 --> n16
  n16 --> n10
  n4 --> n17
  n17 --> n7
  n6 --> n18
  n18 --> n8
```

| Data | Written by | Read by |
|---|---|---|
| volume folder `/Volumes/demo/update_repos_sample/raw/customers` | - | `src/ingest/load_customers` |
| volume folder `/Volumes/demo/update_repos_sample/raw/exports/orders` | `src/ops/export_partner` | - |
| volume folder `/Volumes/demo/update_repos_sample/raw/orders` | - | `src/ingest/load_orders` |
| `demo.update_repos_sample.customers` | `src/ingest/load_customers` | `transform/models/staging/stg_customers.sql` |
| `demo.update_repos_sample.orders_clean` | `src/prepare/clean_orders` | `src/ops/export_partner` |
| `demo.update_repos_sample.orders_raw` | `src/ingest/load_orders` | `src/prepare/clean_orders`, `transform/models/staging/stg_orders.sql` |
| `demo.update_repos_sample.stg_customers` (created by the code; not in the workspace yet) | `transform/models/staging/stg_customers.sql` | `transform/models/marts/customer_orders.sql` |
| `demo.update_repos_sample.stg_orders` (created by the code; not in the workspace yet) | `transform/models/staging/stg_orders.sql` | `transform/models/marts/customer_orders.sql`, `transform/models/marts/daily_revenue.sql` |
| `demo.update_repos_sample_marts.customer_orders` (created by the code; not in the workspace yet) | `transform/models/marts/customer_orders.sql` | - |
| `demo.update_repos_sample_marts.daily_revenue` (created by the code; not in the workspace yet) | `transform/models/marts/daily_revenue.sql` | - |
