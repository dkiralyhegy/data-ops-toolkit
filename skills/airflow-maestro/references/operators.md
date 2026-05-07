# Operadores GCP para Airflow

## BigQuery

### BigQueryInsertJobOperator

Executa queries ou cria tabelas.

```python
from airflow.providers.google.cloud.operators.bigquery import BigQueryInsertJobOperator

create_table = BigQueryInsertJobOperator(
    task_id="create_table",
    configuration={
        "query": {
            "query": """
                CREATE OR REPLACE TABLE `project.dataset.table` AS
                SELECT * FROM `project.source.table`
                WHERE DATE(created_at) = '{{ ds }}'
            """,
            "useLegacySql": False,
            "labels": {"pipeline": "retention_offers", "env": "prod"},
        }
    },
)
```

### BigQueryExecuteQueryOperator

Para queries que não precisam persistir resultado.

```python
from airflow.providers.google.cloud.operators.bigquery import BigQueryExecuteQueryOperator

execute = BigQueryExecuteQueryOperator(
    task_id="execute_query",
    sql="UPDATE `project.dataset.table` SET processed = TRUE WHERE DATE(created_at) = '{{ ds }}'",
)
```

### BigQueryCheckOperator

Verifica condições (row count, data freshness).

```python
from airflow.providers.google.cloud.operators.bigquery import BigQueryCheckOperator

check_rows = BigQueryCheckOperator(
    task_id="check_row_count",
    sql=f"SELECT COUNT(*) FROM `{GCP_PROJECT}.analytics.mart_retention_offers` WHERE DATE(created_at) = '{{ ds }}'",
    use_legacy_sql=False,
)
```

### BigQueryValueCheckOperator

Verifica valor específico (ex: soma mínima).

```python
from airflow.providers.google.cloud.operators.bigquery import BigQueryValueCheckOperator

check_sum = BigQueryValueCheckOperator(
    task_id="check_revenue",
    sql=f"SELECT SUM(amount) FROM `{GCP_PROJECT}.analytics.fct_sales` WHERE DATE(created_at) = '{{ ds }}'",
    pass_value=1000,  # Mínimo esperado
    tolerance=0.1,      # 10% de tolerância
)
```

---

## Google Cloud Storage

### GCSObjectsWithPrefixExistenceSensor

Espera por arquivos landed.

```python
from airflow.providers.google.cloud.sensors.gcs import GCSObjectsWithPrefixExistenceSensor

wait_for_file = GCSObjectsWithPrefixExistenceSensor(
    task_id="wait_for_file",
    bucket="{{ var.value.raw_bucket }}",
    prefix="incoming/events_{{ ds_nodash }}.json",
    mode="reschedule",
    poke_interval=300,
    timeout=3600,
)
```

### GCSToBigQueryOperator

Carrega arquivos GCS → BigQuery.

```python
from airflow.providers.google.cloud.transfers.gcs_to_bigquery import GCSToBigQueryOperator

load_to_bq = GCSToBigQueryOperator(
    task_id="load_to_bq",
    bucket="{{ var.value.raw_bucket }}",
    source_objects=["events_{{ ds_nodash }}/*.json"],
    destination_project_dataset_table=f"{GCP_PROJECT}.raw_events.events{{ ds_nodash }}",
    source_format="NEWLINE_DELIMITED_JSON",
    write_disposition="WRITE_TRUNCATE",
    create_disposition="CREATE_IF_NEEDED",
    schema_fields=[
        {"name": "event_id", "type": "STRING"},
        {"name": "event_type", "type": "STRING"},
        {"name": "timestamp", "type": "TIMESTAMP"},
    ],
)
```

### BigQueryToGCSOperator

Exporta BigQuery → GCS.

```python
from airflow.providers.google.cloud.transfers.bigquery_to_gcs import BigQueryToGCSOperator

export_to_gcs = BigQueryToGCSOperator(
    task_id="export_to_gcs",
    source_project_dataset_table=f"{GCP_PROJECT}.analytics.mart_output",
    destination_cloud_storage_uris=[
        f"gs://{bucket}/output/{{ ds_nodash }}/*.parquet"
    ],
    export_format="PARQUET",
    print_header=False,
)
```

---

## Dataflow

### DataflowTemplateOperator

Executa templates Dataflow.

```python
from airflow.providers.google.cloud.operators.dataflow import DataflowTemplateOperator

run_dataflow = DataflowTemplateOperator(
    task_id="run_dataflow",
    template="gs://bucket/templates/streaming_pipeline.json",
    job_name="streaming-{{ ds_nodash }}",
    parameters={
        "input": "gs://bucket/input/*.json",
        "output": f"gs://bucket/output/{{ ds_nodash }}/",
        "project": GCP_PROJECT,
        "region": REGION,
    },
    location=REGION,
)
```

---

## Dataproc

### DataprocSubmitJobOperator

Submete jobs Spark/PySpark/Hadoop.

```python
from airflow.providers.google.cloud.operators.dataproc import DataprocSubmitJobOperator

spark_job = DataprocSubmitJobOperator(
    task_id="submit_spark_job",
    job={
        "placement": {
            "cluster_name": "{{ var.value.dataproc_cluster }}",
        },
        "spark_job": {
            "main_jar_file_uri": "gs://bucket/jobs/transform.jar",
            "args": [
                "--date", "{{ ds }}",
                "--output", f"gs://bucket/output/{{ ds_nodash }}/",
            ],
        },
    },
    region=REGION,
)
```

### DataprocCreateClusterOperator

Cria cluster efêmero.

```python
from airflow.providers.google.cloud.operators.dataproc import DataprocCreateClusterOperator
from airflow.providers.google.cloud.operators.dataproc import DataprocDeleteClusterOperator

create_cluster = DataprocCreateClusterOperator(
    task_id="create_cluster",
    cluster_name="temp-cluster-{{ ds_nodash }}",
    cluster_config={
        "gce_cluster_config": {
            "zone": "us-central1-a",
            "master_config": {"num_instances": 1, "machine_type_uri": "n1-standard-4"},
            "worker_config": {"num_instances": 3, "machine_type_uri": "n1-standard-4"},
        },
        "software_config": {
            "image_version": "2.1-debian11",
        },
    },
    region=REGION,
)

delete_cluster = DataprocDeleteClusterOperator(
    task_id="delete_cluster",
    cluster_name="temp-cluster-{{ ds_nodash }}",
    region=REGION,
    trigger_rule="all_done",  # Delete mesmo se falhar
)

create_cluster >> spark_job >> delete_cluster
```

---

## Cloud Run

### CloudRunExecuteJobOperator

Executa job serverless.

```python
from airflow.providers.google.cloud.operators.cloud_run import CloudRunExecuteJobOperator

run_job = CloudRunExecuteJobOperator(
    task_id="run_etl_job",
    project_id=GCP_PROJECT,
    region=REGION,
    job_name="etl-processor",
    overrides={
        "containerOverrides": {
            "args": ["--date", "{{ ds }}"],
        },
    },
)
```

---

## Secret Manager

### SecretManagerSecretOperator

Busca secrets.

```python
from airflow.providers.google.cloud.operators.secret_manager import SecretManagerSecretOperator

get_api_key = SecretManagerSecretOperator(
    task_id="get_api_key",
    secret_id="external-api-key",
    project_id=GCP_PROJECT,
)

def use_secret(**context):
    api_key = context["task_instance"].xcom_pull(task_ids="get_api_key")
    # Use o secret
    pass

use_secret_task = PythonOperator(
    task_id="use_secret",
    python_callable=use_secret,
)

get_api_key >> use_secret_task
```

---

## Comparativo de Operadores

| Tarefa | Operador Recomendado | Observação |
|---|---|---|
| Query BQ → tabela | `BigQueryInsertJobOperator` | Use labels para cost tracking |
| Query BQ sem persistir | `BigQueryExecuteQueryOperator` | Mais leve |
| Check row count | `BigQueryCheckOperator` | Data quality gate |
| GCS → BQ | `GCSToBigQueryOperator` | Suporta JSON, CSV, Avro, Parquet |
| BQ → GCS | `BigQueryToGCSOperator` | Export |
| Streaming | `DataflowTemplateOperator` | Templates reutilizáveis |
| Batch Spark | `DataprocSubmitJobOperator` | Heavy processing |
| Python isolado | `KubernetesPodOperator` | Ver k8s-pod.md |
| Serverless | `CloudRunExecuteJobOperator` | Medium tasks
