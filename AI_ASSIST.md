# AI assistance log

## Use 1: debugging a red dbt_run task
- **Prompt:** "My Airflow BashOperator running dbt via uvx exits 1 with 'profiles.yml not found'. How do I point dbt at a profiles dir?" (no credentials shared)
- **Answer:** suggested `--profiles-dir` and `--project-dir` flags on the dbt command.
- **Kept/changed:** kept the `--profiles-dir` flag; changed the path to `include/dbt_project`. Verified the task went green.
