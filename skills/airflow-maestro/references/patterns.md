# DAG Design Patterns

## Pattern 1: Full Dataform Pipeline (Layer-by-Layer)

Executa camadas Dataform em ordem com qualidade de dados bloqueante.

```
[check_source] → [compile] → [staging] → [core] → [marts] → [assertions] → [notify_success]
                                                                    ↓ (on_failure)
                                                              [alert_failure]
```

**Quando usar:**
- Pipeline padrão Dataform com separação clara de camadas
- Necessidade de qualidade de dados como circuit breaker
- SLA estrito para conclusão do pipeline

**Implementação:**

```python
from __future__ import annotations

import logging
from datetime import datetime, timedelta

from airflow import DAG
from airflow.providers.google.cloud.operators.dataform import (
    DataformCreateCompilationResultOperator,
    DataformCreateWorkflowInvocationOperator,
)
from airflow.providers.google.cloud.sensors.bigquery import BigQueryTableExistenceSensor
from airflow.operators.python import PythonOperator

logger = logging.getLogger(__name__)

GCP_PROJECT = "{{ var.value.gcp_project }}"
REGION = "{{ var.value.gcp_region }}"
DATAFORM_REPO = "{{ var.value.dataform_repo }}"
PIPELINE_NAME = "retention_offers"

default_args = {
    "owner": "data-team",
    "retries": 2,
    "retry_delay": timedelta(minutes=5),
    "retry_exponential_backoff": True,
    "sla": timedelta(hours=2),
    "on_failure_callback": notify_on_failure,
}

with DAG(
    dag_id=f"dataform_{PIPELINE_NAME}",
    default_args=default_args,
    schedule="0 8 * * *",
    start_date=datetime(2024, 1, 1),
    catchup=False,
    max_active_runs=1,
    tags=["dataform", "daily", PIPELINE_NAME],
    doc_md=f"""
    ### Pipeline: {PIPELINE_NAME}

    **Fonte:** API de Produtos + CRM
    **Destino:** BigQuery analytics.mart_retention_offers
    **Camadas:** staging → core → marts → assertions
    **SLA:** 2 horas após início
    """,
) as dag:

    # Check source data availability
    check_source = BigQueryTableExistenceSensor(
        task_id="check_source_exists",
        project_id=GCP_PROJECT,
        dataset_id="raw_retention_offers",
        table_id="events_{{ ds_nodash }}",
        timeout=3600,
        poke_interval=300,
        mode="reschedule",
    )

    # Compile Dataform project
    compile_result = DataformCreateCompilationResultOperator(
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
                    "incremental_days": "7",
                },
            },
        },
    )

    def create_execution(task_id: str, layer: str) -> DataformCreateWorkflowInvocationOperator:
        return DataformCreateWorkflowInvocationOperator(
            task_id=task_id,
            project_id=GCP_PROJECT,
            region=REGION,
            repository_id=DATAFORM_REPO,
            workflow_invocation={
                "compilation_result": "{{ task_instance.xcom_pull('compile_dataform')['name'] }}",
                "invocation_config": {
                    "included_tags": [PIPELINE_NAME, layer],
                    "transitive_dependencies_included": True,
                },
            },
        )

    # Execute layers sequentially
    exec_staging = create_execution("exec_staging", "staging")
    exec_core = create_execution("exec_core", "core")
    exec_marts = create_execution("exec_marts", "mart")
    exec_assertions = create_execution("exec_assertions", "assertion")

    # Define dependencies
    check_source >> compile_result >> exec_staging >> exec_core >> exec_marts >> exec_assertions
```

---

## Pattern 2: Hybrid Pipeline (Extract → Transform → Serve)

Combina extração customizada com transformação Dataform/dbt.

```
[extract_api] ──→ [load_to_gcs] → [gcs_to_bq_raw] → [dataform_staging] → [dataform_core] → [dbt_marts] → [refresh_dashboard]
[extract_db]  ──↗                                                                                ↓
                                                                                          [run_assertions]
```

**Quando usar:**
- Fontes de dados não suportadas nativamente pelo Dataform
- Necessidade de pré-processamento customizado
- Combinação de ferramentas (Python + Dataform + dbt)

**Implementação:**

```python
from airflow.utils.task_group import TaskGroup
from airflow.providers.cncf.kubernetes.operators.kubernetes_pod import KubernetesPodOperator
from airflow.providers.google.cloud.transfers.gcs_to_bigquery import GCSToBigQueryOperator

with DAG(...) as dag:

    with TaskGroup("extract", tooltip="Data extraction from sources") as tg_extract:
        extract_api = KubernetesPodOperator(
            task_id="extract_api",
            name="extract-api-data",
            namespace="composer-user-workloads",
            image="gcr.io/{{ var.value.gcp_project }}/etl-extractor:latest",
            arguments=["--date", "{{ ds }}", "--source", "api"],
        )

        extract_db = KubernetesPodOperator(
            task_id="extract_db",
            name="extract-db-data",
            namespace="composer-user-workloads",
            image="gcr.io/{{ var.value.gcp_project }}/etl-extractor:latest",
            arguments=["--date", "{{ ds }}", "--source", "database"],
        )

    load_raw = GCSToBigQueryOperator(
        task_id="load_raw_to_bq",
        bucket="{{ var.value.raw_bucket }}",
        source_objects=["raw_events_{{ ds_nodash }}/*.json"],
        destination_project_dataset_table=f"{GCP_PROJECT}.raw_retention_offers.events_{{ ds_nodash }}",
        source_format="NEWLINE_DELIMITED_JSON",
        write_disposition="WRITE_TRUNCATE",
        create_disposition="CREATE_IF_NEEDED",
    )

    with TaskGroup("transform", tooltip="Dataform transformations") as tg_transform:
        compile = DataformCreateCompilationResultOperator(task_id="compile", ...)
        exec_stg = create_dataform_execution("staging", [PIPELINE_NAME, "staging"])
        exec_core = create_dataform_execution("core", [PIPELINE_NAME, "core"])
        compile >> exec_stg >> exec_core

    with TaskGroup("serve", tooltip="dbt marts + assertions") as tg_serve:
        exec_marts = DbtTaskGroup(group_id="dbt_marts", ...)
        run_assertions = create_dataform_execution("assertions", [PIPELINE_NAME, "assertion"])

    tg_extract >> load_raw >> tg_transform >> exec_marts >> run_assertions
```

---

## Pattern 3: Fan-Out / Fan-In (Parallel Independent Pipelines)

Executa múltiplos pipelines independentes em paralelo e depois consolida.

```
              ┌→ [pipeline_a_staging] → [pipeline_a_core] ─┐
[compile] ────┼→ [pipeline_b_staging] → [pipeline_b_core] ─┼→ [unified_marts] → [assertions]
              └→ [pipeline_c_staging] → [pipeline_c_core] ─┘
```

**Quando usar:**
- Múltiplos domínios de dados independentes
- Necessidade de processamento paralelo para reduzir tempo total
- Consolidação final em marts unificados

**Implementação:**

```python
PIPELINES = ["retention_offers", "churn_prediction", "cross_sell"]

with DAG(...) as dag:
    compile_result = DataformCreateCompilationResultOperator(...)

    # Create fan-out tasks dynamically
    staging_tasks = []
    core_tasks = []

    for pipeline in PIPELINES:
        stg = create_dataform_execution(f"{pipeline}_staging", [pipeline, "staging"])
        core = create_dataform_execution(f"{pipeline}_core", [pipeline, "core"])

        compile_result >> stg >> core

        staging_tasks.append(stg)
        core_tasks.append(core)

    # Fan-in: unified marts after all cores complete
    unified_marts = create_dataform_execution("unified_marts", ["unified", "mart"])

    # Wait for ALL core tasks to complete before unified marts
    for core_task in core_tasks:
        core_task >> unified_marts

    assertions = create_dataform_execution("unified_assertions", ["unified", "assertion"])
    unified_marts >> assertions
```

---

## Pattern 4: Event-Driven with Sensors

Reage a eventos externos (arquivo no GCS, mensagem Pub/Sub).

```
[sensor_gcs_file] → [validate_schema] → [load_raw] → [transform] → [quality_check] → [publish]
                           ↓ (invalid)
                     [quarantine_file] → [alert_data_producer]
```

**Quando usar:**
- Dados chegam de forma assíncrona
- Necessidade de reação a eventos em tempo real
- Processamento de arquivos landed em GCS

**Implementação:**

```python
from airflow.providers.google.cloud.sensors.gcs import GCSObjectsWithPrefixExistenceSensor
from airflow.operators.python import BranchPythonOperator
from airflow.utils.trigger_rule import TriggerRule

def validate_schema(**context) -> str:
    """Validate file schema and branch accordingly."""
    bucket = context["dag_run"].conf.get("bucket")
    file = context["dag_run"].conf.get("file")

    # Read and validate schema
    if is_valid_schema(bucket, file):
        return "load_raw"
    else:
        return "quarantine_file"

with DAG(...) as dag:
    wait_for_file = GCSObjectsWithPrefixExistenceSensor(
        task_id="wait_for_file",
        bucket="{{ var.value.raw_bucket }}",
        prefix="incoming/events_{{ ds_nodash }}.json",
        mode="reschedule",
        poke_interval=300,
    )

    validate = BranchPythonOperator(
        task_id="validate_schema",
        python_callable=validate_schema,
    )

    load_raw = BigQueryInsertJobOperator(
        task_id="load_raw",
        configuration={
            "query": {
                "query": "SELECT * FROM `project.dataset.table`",
                "useLegacySql": False,
            }
        },
    )

    quarantine = GCSToGCSOperator(
        task_id="quarantine_file",
        source_bucket="{{ var.value.raw_bucket }}",
        source_object="incoming/events_{{ ds_nodash }}.json",
        destination_bucket="{{ var.value.quarantine_bucket }}",
    )

    alert = PythonOperator(
        task_id="alert_producer",
        python_callable=send_schema_error_alert,
    )

    transform = DataformCreateWorkflowInvocationOperator(...)
    quality_check = BranchPythonOperator(...)
    publish = ...

    # Define branching
    wait_for_file >> validate >> [load_raw, quarantine]
    quarantine >> alert
    load_raw >> transform >> quality_check >> publish
```

---

## Pattern 5: Multi-Environment DAG

Mesmo DAG se comporta diferente em dev/staging/prod.

```python
from airflow.models import Variable

ENVIRONMENT = Variable.get("environment", default_var="dev")

CONFIG_BY_ENV = {
    "dev": {
        "project": "dev-project",
        "repo": "dataform-dev",
        "full_refresh": True,
        "sla_hours": 24,
    },
    "staging": {
        "project": "staging-project",
        "repo": "dataform-staging",
        "full_refresh": False,
        "sla_hours": 4,
    },
    "prod": {
        "project": "prod-project",
        "repo": "dataform-prod",
        "full_refresh": False,
        "sla_hours": 2,
    },
}

config = CONFIG_BY_ENV[ENVIRONMENT]

with DAG(
    dag_id="multi_env_pipeline",
    default_args={"sla": timedelta(hours=config["sla_hours"])},
    ...
) as dag:
    compile = DataformCreateCompilationResultOperator(
        task_id="compile",
        project_id=config["project"],
        repository_id=config["repo"],
        ...
    )
```
