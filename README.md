# Data Pipelines

*Reliable ingestion, validation, and automation.*

> Analytical and AI systems are only as dependable as the data they receive.

A pipeline has to do more than move records. It has to handle changing inputs, protect credentials, validate structure and logic, manage failures, and make every run observable. This repository shows how, with practical patterns: **API ingestion, SQL processing, data-quality validation, database connectivity, monitoring, and workflow automation**.

> **4 GB → under 200 MB.**  
> The RAM overhead I observed when I moved a workload from container-based to native execution. One local setup, not a general benchmark.

Reliability comes from appropriate design, validation, and orchestration, not from infrastructure size.

## One pipeline, three ways to run it

```mermaid
flowchart LR
    A["Windows Task Scheduler<br/>local batch scripts"] --> B["Azure DevOps<br/>variable-group secrets"] --> C["GitHub Actions<br/>self-hosted runner"]
```

1. **Local automation.** `run_all_pipelines.bat` coordinates execution through Windows Task Scheduler. It's enough for lightweight workflows.
2. **Azure DevOps.** `azure-pipelines.yml` with a self-hosted agent. Sensitive values come from variable groups, never from the scripts.
3. **GitHub Actions.** A self-hosted Windows runner configured as a service. Orchestration is separate from the pipeline scripts, and credentials come from repository secrets.

In both CI/CD options, the cloud orchestrates and the code runs on a self-hosted agent or runner, so execution stays local.

## Four layers

| Layer | Responsibility |
|---|---|
| Ingestion | Retrieve data from REST APIs and flat files |
| Validation | Check schema integrity and logical consistency (`data_validator.py`) |
| Persistence and linkage | Store structured data and connect relational databases |
| Monitoring and audit | Record execution, detect selected anomalies, send Slack alerts |

## Three scenarios

- **Secure API ingestion.** `api_pipeline.py` pulls JSON from a REST API with token-based authentication. Configuration stays outside the code, and requests handle timeouts and common connection and HTTP failures.
- **Python-to-SQL loading.** Ingestion is separate from loading. The loader uses parameterized statements, maps nested JSON into tables, and rolls back the transaction when an operation fails.
- **Database-to-database SQL.** `database_link.sql` joins data across separate SQLite database files with `ATTACH`, so not every transformation has to go through application code. `run_sql_link.py` runs it.

## Credentials never live in code

- Keep API tokens, database passwords, and notification credentials outside source files.
- Use `.env` for local configuration, and Azure DevOps variable groups or GitHub repository secrets for CI/CD.
- Keep local environment files and sensitive artifacts out of version control.

<details>
<summary><b>Repository contents</b></summary>

```text
pipeline/
├── .env                         # Local secrets/configuration; not committed
├── .gitignore
├── practice_warehouse.db        # Demonstration database
└── APIKey_DataConection/
    ├── api_pipeline.py          # REST API ingestion
    ├── Python to SQL.py         # SQL loading workflow
    ├── check_db_data.py         # Data inspection/validation
    ├── database_link.sql        # Cross-database SQL example
    └── run_sql_link.py          # SQL execution wrapper
```

Folder names and exact paths may differ between repository versions.

</details>

## Part of a larger body of work

This repository is the data foundation: how information is acquired, checked, connected, and made available for analysis.

- [Data-Driven Foresight](https://github.com/panxiaoyan225-sudo/Data-Driven-Foresight): structured historical data used for predictive analysis.
- [Notebooks: Databricks and Colab](https://github.com/panxiaoyan225-sudo/Notebooks_Databricks-Colab): data-processing approaches compared across execution environments.
- [Agentic RAG Pipeline](https://github.com/panxiaoyan225-sudo/Agentic_RAG_Pipeline): retrieval and evidence evaluation applied to organizational knowledge.

**Reliable intelligence begins with reliable data movement and validation.**