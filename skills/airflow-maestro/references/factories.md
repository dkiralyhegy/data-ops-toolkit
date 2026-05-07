# DAG Factories e DRY

## Princípio DRY em Airflow

**NUNCA** copie-e-cole um DAG inteiro mudando apenas 3 variáveis. Crie uma factory function.

## Factory Básica para Dataform

```python
from typing import Any
from datetime import datetime, timedelta
from airflow import DAG
from airflow.providers.google.cloud.operators.dataform import (
    DataformCreateCompilationResultOperator,
    DataformCreateWorkflowInvocationOperator,
)

# Configuration centralizada
PIPELINES = [
    {
        "name": "retention_offers",
        "schedule": "0 5 * * *",  # 05:00 UTC-3 = 08:00 UTC
        "tags": ["retention_offers"],
        "layers": ["staging", "core", "mart", "assertion"],
        "sla_hours": 2,
        "priority": 10,
    },
    {
        "name": "churn_prediction",
        "schedule": "0 6 * * *",
        "tags": ["churn_prediction"],
        "layers": ["staging", "core", "mart"],
        "sla_hours": 3,
        "priority": 8,
    },
    {
        "name": "cross_sell",
        "schedule": "0 7 * * *",
        "tags": ["cross_sell"],
        "layers": ["staging", "core", "mart", "assertion"],
        "sla_hours": 4,
        "priority": 5,
    },
]

def create_dataform_execution(
    task_id: str,
    tags: list[str],
    pool: str | None = None,
    priority_weight: int = 5,
) -> DataformCreateWorkflowInvocationOperator:
    """Factory function para criar tasks de execução Dataform."""
    return DataformCreateWorkflowInvocationOperator(
        task_id=task_id,
        project_id=GCP_PROJECT,
        region=REGION,
        repository_id=DATAFORM_REPO,
        workflow_invocation={
            "compilation_result": (
                "{{ task_instance.xcom_pull('compile_dataform')['name'] }}"
            ),
            "invocation_config": {
                "included_tags": tags,
                "transitive_dependencies_included": True,
                "fully_refresh_incremental_tables_enabled": False,
            },
        },
        pool=pool,
        priority_weight=priority_weight,
    )


def create_dataform_dag(config: dict[str, Any]) -> DAG:
    """Gera DAG Dataform padronizado.

    Args:
        config: Dicionário com configuração do pipeline (name, schedule, tags, layers, sla_hours)

    Returns:
        DAG configurado com tasks de compilação e execução por camada
    """
    dag = DAG(
        dag_id=f"dataform_{config['name']}",
        schedule=config["schedule"],
        start_date=datetime(2024, 1, 1),
        catchup=False,
        tags=["dataform", "daily"] + config["tags"],
        max_active_runs=1,
        default_args={
            "owner": "data-team",
            "retries": 2,
            "retry_delay": timedelta(minutes=5),
            "retry_exponential_backoff": True,
            "sla": timedelta(hours=config["sla_hours"]),
            "on_failure_callback": notify_on_failure,
        },
        doc_md=f"""
        ### Pipeline: {config['name']}

        **Schedule:** {config['schedule']}
        **Layers:** {', '.join(config['layers'])}
        **SLA:** {config['sla_hours']} horas

        Orquestra pipeline Dataform com execução em camadas.
        """,
    )

    with dag:
        compile_task = DataformCreateCompilationResultOperator(
            task_id="compile_dataform",
            project_id=GCP_PROJECT,
            region=REGION,
            repository_id=DATAFORM_REPO,
            compilation_result={
                "git_commitish": "main",
                "code_compilation_config": {
                    "default_database": GCP_PROJECT,
                    "default_schema": "analytics",
                    "vars": {
                        "execution_date": "{{ ds }}",
                        "pipeline": config["name"],
                    },
                },
            },
        )

        prev_task = compile_task
        for layer in config["layers"]:
            exec_task = create_dataform_execution(
                f"exec_{layer}",
                config["tags"] + [layer],
                pool="dataform_pool",
                priority_weight=config.get("priority", 5),
            )
            prev_task >> exec_task
            prev_task = exec_task

    return dag


# Gera DAGs dinamicamente
for pipeline_config in PIPELINES:
    globals()[f"dataform_{pipeline_config['name']}"] = create_dataform_dag(
        pipeline_config
    )
```

## Factory com Multi-Environment

```python
import os
from typing import Any

ENVIRONMENT = os.getenv("AIRFLOW_ENVIRONMENT", "dev")

ENV_CONFIG = {
    "dev": {
        "gcp_project": "dev-project",
        "dataform_repo": "dataform-dev",
        "full_refresh": True,
        "sla_multiplier": 10,  # SLA relaxado em dev
    },
    "staging": {
        "gcp_project": "staging-project",
        "dataform_repo": "dataform-staging",
        "full_refresh": False,
        "sla_multiplier": 2,
    },
    "prod": {
        "gcp_project": "prod-project",
        "dataform_repo": "dataform-prod",
        "full_refresh": False,
        "sla_multiplier": 1,
    },
}

env = ENV_CONFIG[ENVIRONMENT]

def create_aware_dag(config: dict[str, Any]) -> DAG:
    """Factory que se adapta ao ambiente."""
    return DAG(
        dag_id=f"dataform_{config['name']}",
        default_args={
            "sla": timedelta(hours=config["sla_hours"] * env["sla_multiplier"]),
        },
        ...
    )
```

## Factory para Hybrid Pipelines

```python
def create_hybrid_dag(
    name: str,
    schedule: str,
    extract_sources: list[str],
    dataform_layers: list[str],
) -> DAG:
    """Cria DAG híbrido com extração customizada + Dataform."""

    with DAG(
        dag_id=f"hybrid_{name}",
        schedule=schedule,
        start_date=datetime(2024, 1, 1),
        catchup=False,
    ) as dag:

        with TaskGroup("extract") as tg_extract:
            for source in extract_sources:
                KubernetesPodOperator(
                    task_id=f"extract_{source}",
                    name=f"extract-{source}",
                    image="gcr.io/project/etl:latest",
                    arguments=["--source", source, "--date", "{{ ds }}"],
                )

        with TaskGroup("load_raw") as tg_load:
            GCSToBigQueryOperator(
                task_id="load_to_bq",
                bucket="{{ var.value.raw_bucket }}",
                source_objects=[f"{name}_{{ ds_nodash }}/*.parquet"],
                destination_project_dataset_table=f"{env['gcp_project']}.raw_{name}.events",
                write_disposition="WRITE_TRUNCATE",
            )

        with TaskGroup("transform") as tg_transform:
            compile = DataformCreateCompilationResultOperator(...)
            for layer in dataform_layers:
                create_dataform_execution(f"exec_{layer}", [name, layer])

        tg_extract >> tg_load >> tg_transform

    return dag
```

## Factory com Callbacks Customizáveis

```python
from typing import Callable

def create_dag_with_callbacks(
    name: str,
    schedule: str,
    on_failure_callback: Callable | None = None,
    on_success_callback: Callable | None = None,
    sla_miss_callback: Callable | None = None,
) -> DAG:
    """Factory com callbacks customizáveis."""

    default_args = {
        "owner": "data-team",
        "retries": 2,
    }

    if on_failure_callback:
        default_args["on_failure_callback"] = on_failure_callback
    if on_success_callback:
        default_args["on_success_callback"] = on_success_callback

    return DAG(
        dag_id=name,
        schedule=schedule,
        default_args=default_args,
        sla_miss_callback=sla_miss_callback,
        ...
    )
```

## Factory para TaskGroups Reutilizáveis

```python
def create_dataform_quality_group(
    pipeline_name: str,
    include_assertions: bool = True,
    include_row_count: bool = True,
    min_rows: int = 100,
) -> TaskGroup:
    """Cria TaskGroup de qualidade de dados reutilizável."""

    with TaskGroup(f"{pipeline_name}_quality") as tg:
        tasks = []

        if include_assertions:
            assertions = DataformCreateWorkflowInvocationOperator(
                task_id="run_assertions",
                included_tags=[pipeline_name, "assertion"],
                ...
            )
            tasks.append(assertions)

        if include_row_count:
            def check_row_count(**context):
                # Implementation
                pass

            row_check = BranchPythonOperator(
                task_id="row_count_check",
                python_callable=check_row_count,
            )
            if tasks:
                tasks[-1] >> row_check
            tasks.append(row_check)

    return tg
```

## Boas Práticas para Factories

1. **Type hints obrigatórios**
   ```python
   def create_dag(config: dict[str, Any]) -> DAG:  # ✅
   def create_dag(config):  # ❌
   ```

2. **Docstrings descritivas**
   ```python
   def create_dataform_dag(config: dict[str, Any]) -> DAG:
       """Gera DAG Dataform padronizado.

       Args:
           config: Dicionário com name, schedule, tags, layers, sla_hours

       Returns:
           DAG configurado
       """
   ```

3. **Validação de configuração**
   ```python
   def create_dag(config: dict[str, Any]) -> DAG:
       required_keys = ["name", "schedule", "tags", "layers"]
       missing = [k for k in required_keys if k not in config]
       if missing:
           raise ValueError(f"Config missing keys: {missing}")
       ...
   ```

4. **Constants centralizadas**
   ```python
   # constants.py
   GCP_PROJECT = "{{ var.value.gcp_project }}"
   REGION = "{{ var.value.gcp_region }}"
   DATAFORM_REPO = "{{ var.value.dataform_repo }}"
   DEFAULT_POOL = "dataform_pool"
   DEFAULT_SLA_HOURS = 2
   ```
