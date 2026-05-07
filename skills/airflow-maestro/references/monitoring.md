# Monitoring e SLA

## SLA (Service Level Agreement)

### DAG-level SLA

```python
from datetime import timedelta

default_args = {
    "sla": timedelta(hours=2),  # DAG deve completar em 2h
}

with DAG(
    dag_id="sla_dag",
    default_args=default_args,
    schedule="0 8 * * *",
    ...
) as dag:
    task1 = ...
    task2 = ...
```

### Task-level SLA

```python
with DAG(...) as dag:
    critical_task = BigQueryInsertJobOperator(
        task_id="critical",
        sla=timedelta(hours=1),  # Task específica
        ...
    )
```

### SLA Miss Callback

```python
def sla_miss_handler(dag, task_list, blocking_task_list, slas, blocking_tis):
    """Executado quando SLA é perdido."""
    message = f"SLA MISS: {dag.dag_id} - tasks {[t.task_id for t in task_list]}"
    notify_critical(message)

with DAG(
    dag_id="sla_dag",
    sla_miss_callback=sla_miss_handler,
    ...
) as dag:
    ...
```

---

## Execution Timeout

```python
from datetime import timedelta

with DAG(...) as dag:
    task_with_timeout = BigQueryInsertJobOperator(
        task_id="query_task",
        execution_timeout=timedelta(hours=1),
        # Task é marcada como FAILED após 1h sem resposta
    )
```

### Default Timeout

```python
default_args = {
    "execution_timeout": timedelta(hours=2),
}
```

---

## Pool Configuration

### Definindo Pools

Via Airflow UI: **Admin → Pools**

Ou via CLI:

```bash
airflow pools set dataform_pool 5 "Limit concurrent Dataform executions"
airflow pools set bigquery_pool 20 "Limit concurrent BigQuery jobs"
airflow pools set api_pool 10 "Limit concurrent API calls"
```

### Usando Pools

```python
with DAG(...) as dag:
    dataform_task = DataformCreateWorkflowInvocationOperator(
        task_id="exec_dataform",
        pool="dataform_pool",
        priority_weight=10,  # Maior = executa primeiro quando há fila
        ...
    )

    low_priority_task = PythonOperator(
        task_id="cleanup",
        pool="default_pool",
        priority_weight=1,
        ...
    )
```

### Pool Strategy

| Pool | Slots | Uso |
|---|---|---|
| `dataform_pool` | 3 | Limita concorrência Dataform (custo BQ) |
| `bigquery_pool` | 20 | Limita queries concorrentes |
| `api_pool` | 5 | Rate limiting de APIs externas |
| `heavy_pool` | 2 | Tasks pesadas (K8s pods) |

---

## Priority Weight

```python
# Maior peso = executa primeiro quando pool está cheio
high_priority = BigQueryInsertJobOperator(
    task_id="high_priority",
    pool="bigquery_pool",
    priority_weight=20,  # Executa antes de peso menor
)

medium_priority = BigQueryInsertJobOperator(
    task_id="medium_priority",
    pool="bigquery_pool",
    priority_weight=10,
)

low_priority = BigQueryInsertJobOperator(
    task_id="low_priority",
    pool="bigquery_pool",
    priority_weight=1,
)
```

---

## max_active_runs e max_active_tasks

```python
with DAG(
    dag_id="controlled_dag",
    max_active_runs=1,      # Apenas 1 run por vez
    max_active_tasks=4,       # Máx 4 tasks em paralelo
    ...
) as dag:
```

### Quando Usar

| Setting | Quando Usar |
|---|---|
| `max_active_runs=1` | DAGs que não podem ter runs concorrentes (SCD) |
| `max_active_runs=3` | DAGs com schedule menor que execution time |
| `max_active_tasks=N` | Limitar paralelismo dentro do DAG |

---

## Custom Metrics

```python
from airflow.providers.google.cloud.hooks.bigquery import BigQueryHook
from airflow.operators.python import PythonOperator

def emit_custom_metric(**context):
    """Emite métrica customizada para Cloud Monitoring."""
    from google.cloud import monitoring_v3

    client = monitoring_v3.MetricServiceClient()
    project_name = f"projects/{GCP_PROJECT}"

    series = monitoring_v3.TimeSeries(
        {
            "metric": {
                "type": "custom.googleapis.com/airflow/pipeline_duration",
                "labels": {
                    "dag_id": context["dag"].dag_id,
                    "pipeline": "retention_offers",
                },
            },
            "resource": {"type": "global"},
            "points": [
                {
                    "interval": {
                        "end_time": {"seconds": int(time.time())},
                    },
                    "value": {"double_value": context["duration_seconds"]},
                }
            ],
        }
    )

    client.create_time_series(name=project_name, time_series=[series])

with DAG(...) as dag:
    emit_metric = PythonOperator(
        task_id="emit_metric",
        python_callable=emit_custom_metric,
        trigger_rule="all_done",
    )
```

---

## Data Quality Monitoring

### BigQuery Row Count Checks

```python
def check_row_count(**context):
    """Checa row count e emite métrica."""
    from google.cloud import bigquery

    client = bigquery.Client()
    query = f"""
        SELECT COUNT(*) as cnt
        FROM `{GCP_PROJECT}.analytics.mart_retention_offers`
        WHERE DATE(created_at) = '{context['ds']}'
    """
    result = client.query(query).result()
    row_count = list(result)[0].cnt

    # Emite métrica
    emit_metric("airflow/row_count", row_count, {"pipeline": "retention_offers"})

    if row_count < 100:
        raise ValueError(f"Row count too low: {row_count}")

with DAG(...) as dag:
    row_count_check = PythonOperator(
        task_id="row_count_check",
        python_callable=check_row_count,
    )
```

---

## Log-based Alerts

```python
from airflow.providers.google.cloud.hooks.logging import LoggingHook

def query_logs_for_errors(**context):
    """Query Cloud Logging por erros específicos."""
    hook = LoggingHook(gcp_conn_id="google_cloud_default")

    filter_str = f"""
        resource.type="cloud_composer_environment"
        severity>=ERROR
        jsonPayload.dag_id="{context['dag'].dag_id}"
    """

    results = hook.get_logs_entries(filter_=filter_str)
    if results:
        send_slack(f"Found {len(results)} errors in logs")
```

---

## Dashboard Queries

### Cloud Monitoring Queries

```
# DAG execution duration
fetch airflow_state
| metric 'composer.googleapis.com/environment/airflow/task_duration'
| align delta(1m)
| every 1m

# Failed tasks rate
fetch airflow_state
| metric 'composer.googleapis.com/environment/airflow/task_failures'
| align rate(5m)
| every 5m

# DAG queue depth
fetch airflow_state
| metric 'composer.googleapis.com/environment/dag_queue_depth'
| every 1m
```

### BigQuery Queries para Monitoring

```sql
-- Histórico de execuções
SELECT
    dag_id,
    state,
    COUNT(*) as run_count,
    AVG(TIMESTAMP_DIFF(end_date, start_date, SECOND)) as avg_duration_seconds
FROM `region-us.INFORMATION_SCHEMA.JOBS`
WHERE DATE(creation_time) >= CURRENT_DATE() - 7
GROUP BY 1, 2
ORDER BY 3 DESC;
```

---

## Health Checks

```python
def health_check(**context):
    """Health check do pipeline."""
    checks = {
        "bq_connection": check_bq_connection(),
        "gcs_access": check_gcs_access(),
        "dataform_repo": check_dataform_repo(),
    }

    all_passed = all(checks.values())
    emit_metric("airflow/health_check", 1 if all_passed else 0, checks)

    if not all_passed:
        failed = [k for k, v in checks.items() if not v]
        raise ValueError(f"Health check failed: {failed}")

with DAG("health_check_dag", schedule="*/15 * * * *", ...) as dag:
    health = PythonOperator(
        task_id="health_check",
        python_callable=health_check,
    )
```
