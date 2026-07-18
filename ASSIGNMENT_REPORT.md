# Assignment report

## Schedule choice
`@monthly` with `catchup=False`: TLC publishes monthly parquet, so one run per month matches the data grain.

## Task dependency graph
`ingest_taxi_month >> dbt_run >> dbt_test` — a failed ingest blocks dbt instead of running it on missing data.

## Debugging case
`dbt_run` failed with a missing profiles dir; fixed by adding `--profiles-dir include/dbt_project` to the uvx command.

## {{ ds }} usage and backfill
The ingest task derives its month from `_ds_from_context()` (logical date), never `datetime.now()`.
Backfill: `airflow backfill create --max-active-runs 1 --from 2024-01-01 --to 2024-01-07`; re-running the same range left row counts unchanged (idempotent delete-then-append).

## Shared deploy
Deployed as `<name>_taxi_pipeline` (tag `student:<name>`) to c55-shared-airflow; merged PR: <link>.
