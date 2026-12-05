# AGENTS.md

## Snowflake
- Database: `DEMO_DB`
- Schema: `TPCH_TRANSFORMED`
- Warehouse: `DEMO_WH`
- Source data: `SNOWFLAKE_SAMPLE_DATA.TPCH_SF1`. Reference all raw tables through `_sources.yml` (use `source()`), never directly.

## dbt
- Build all: `dbt build --project-dir dbt/`
- Build one model: `dbt build --select <model_name> --project-dir dbt/`
- Model files use snake_case names.

## Environment
- Use the `de214` conda environment when running locally.
- This project uses CoCo Desktop — do not use the `cortex` CLI command.

## Git
- Feature branches: `feature/<description>`
- PRs are required before merging to `main`.
