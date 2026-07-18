# RUNBOOK

## What this DAG does
`taxi_pipeline` ingests one month of NYC TLC yellow-taxi trips into
`airflow_<student>.raw_trips`, then runs dbt (`dbt_run` then `dbt_test`) against
the shared dbt project via `uvx --python 3.11`.

## Schedule
`@monthly`, `catchup=False`. The partition comes from the logical date
(`_ds_from_context()`), so a re-run of the same month reprocesses that month.

## Operating it
- Trigger a specific month: pass a past logical date (e.g. `2024-01-01`).
- Backfill: `airflow backfill create --max-active-runs 1 ...`.
- If `dbt_run` is red: read the task log, check the parquet URL for that month exists.
- If a run hangs: the DAG uses `max_active_runs=1`, so only one run executes at a time.

## Recovery
Clear the failed task instance and it retries (retries configured in default_args).
Ingest is idempotent (delete-then-append per month), so re-running is safe.
