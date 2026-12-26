# Repository Structure for DAGs, dbt, SQL, and Tests

## The Separation of Concerns

Data engineering repositories contain three distinct layers: orchestration, transformation, and validation. Mixing these creates coupling that impedes independent development and testing. Orchestration defines when jobs run. Transformation defines what data changes. Validation ensures correctness. Keep them in separate directories with clear boundaries.

```
data-platform/
├── dags/                  # Airflow/Prefect orchestration
├── dbt_project/           # dbt models, tests, macros
├── scripts/               # Standalone Spark/Python jobs
├── tests/                 # Integration and unit tests
├── config/                # Environment configurations
└── docs/                  # Data dictionary and lineage
```

---

## Connected in Github-101

- [README and Special Repository Files](https://github.com/Balasubramanian-pg/Github-101/blob/main/interface/code/readme-and-special-files.md) — Connects folder-layout conventions in a data engineering repo with the special files GitHub surfaces automatically on the Code tab.

> **Cross-repo map:** [Browse all 60 Git-101 ↔ Github-101 connections](https://github.com/Balasubramanian-pg/Git-101/blob/main/GITHUB-101-CONNECTIONS.md).
