# Runbook: Airflow DAG `shop_nightly`

Defined in `airflow/dags/nightly.py`; scheduled and run by Airflow, outside Databricks.
Schedule: `0 2 * * *` (Airflow).

## Tasks, in order

| Task | Does | After |
|---|---|---|
| `fetch_partner_rates` | runs in Airflow (BashOperator) | - |
| `ingest` | runs the Databricks job `sample_ingest` | `fetch_partner_rates` |
| `dbt_build` | runs dbt on Databricks (`dbt deps`, `dbt build`) | `ingest` |

## Runs on Databricks

- job `sample_ingest` (see [its runbook](job_sample_ingest.md))
- dbt project `transform/dbt_project.yml`

dbt models it builds:
- `transform/models/marts/customer_orders.sql`
- `transform/models/marts/daily_revenue.sql`
- `transform/models/staging/stg_customers.sql`
- `transform/models/staging/stg_orders.sql`

## If it fails

Left stale: `demo.update_repos_sample.customers`, `demo.update_repos_sample.orders_clean`, `demo.update_repos_sample.orders_raw`, `demo.update_repos_sample.stg_customers` (created by the code; not in the workspace yet), `demo.update_repos_sample.stg_orders` (created by the code; not in the workspace yet), `demo.update_repos_sample_marts.customer_orders` (created by the code; not in the workspace yet), `demo.update_repos_sample_marts.daily_revenue` (created by the code; not in the workspace yet).

Airflow reports the failed task; the Databricks runs it started keep their own history. Rerun from the failed task in Airflow.
