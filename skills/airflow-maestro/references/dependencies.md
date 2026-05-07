# Cross-DAG Dependencies

## Visão Geral

Cross-DAG dependencies permitem que DAGs esperem por ou disparem outros DAGs. Use para coordenar pipelines interdependentes.

---

## Option 1: Dataset-Based (Preferred) 🔥

**Airflow 2.4+** - A abordagem mais moderna e desacoplada.

### Como Funciona

Producer DAG "publica" um Dataset, consumer DAG "consome" esse Dataset via `schedule=[DATASET]`.

### Vantagens

- ✅ Desacoplamento: consumer não conhece producer por nome
- ✅ Flexibilidade: múltiplos consumers podem reagir ao mesmo dataset
- ✅ Visualização: Airflow UI mostra lineage
- ✅ Auto-trigger: consumer é automaticamente agendado quando dataset atualiza

### Implementação

```python
from airflow.datasets import Dataset
from airflow import DAG

# ========================
# PRODUCER DAG
# ========================
from airflow.providers.google.cloud.operators.dataform import DataformCreateWorkflowInvocationOperator

MART_DATASET = Dataset("bigquery://project.analytics.mart_retention_offers")

with DAG(
    "dataform_retention_offers",
    schedule="0 8 * * *",
    start_date=datetime(2024, 1, 1),
    catchup=False,
) as producer_dag:

    exec_marts = DataformCreateWorkflowInvocationOperator(
        task_id="exec_marts",
        ...
    )

    # Publica dataset quando task completa
    exec_marts.outlets = [MART_DATASET]


# ========================
# CONSUMER DAG
# ========================
from airflow.operators.python import PythonOperator

def build_ml_features(**context):
    # Build features from the mart
    pass

with DAG(
    "ml_feature_engineering",
    schedule=[MART_DATASET],  # ← Triggered by dataset, not cron!
    start_date=datetime(2024, 1, 1),
    catchup=False,
) as consumer_dag:

    build_features = PythonOperator(
        task_id="build_features",
        python_callable=build_ml_features,
    )

    # Opcional: registra que consome o dataset (para UI lineage)
    build_features.inlets = [MART_DATASET]
```

### Múltiplos Datasets

```python
from airflow.datasets import Dataset

# Define múltiplos datasets
SALES_DATASET = Dataset("bigquery://project.analytics.mart_sales")
MARKETING_DATASET = Dataset("bigquery://project.analytics.mart_marketing")

# Consumer espera por AMBOS
with DAG(
    "unified_report",
    schedule=[SALES_DATASET, MARKETING_DATASET],
    ...
) as dag:
    # Só executa quando ambos atualizaram
    create_report = ...
```

---

## Option 2: ExternalTaskSensor

Use quando precisa esperar por uma **task específica** de outro DAG (não apenas conclusão do DAG).

### Quando Usar

- Task específica é o ponto de sincronização
- Não pode modificar o producer DAG
- Precisa de maior controle sobre timeout/comportamento

### Implementação Básica

```python
from airflow.sensors.external_task import ExternalTaskSensor

with DAG(...) as dag:

    wait_for_upstream = ExternalTaskSensor(
        task_id="wait_for_raw_ingestion",
        external_dag_id="raw_data_ingestion",
        external_task_id="load_complete",  # Task específica ou None para DAG completo
        timeout=7200,                     # 2 horas max wait
        poke_interval=300,                # Check every 5 min
        mode="reschedule",                # Free up worker slot while waiting
        allowed_states=["success"],
        failed_states=["failed", "skipped"],
    )

    downstream_task = ...
    wait_for_upstream >> downstream_task
```

### Execution Date Matching

Por padrão, ExternalTaskSensor usa `execution_date` para match. Se os DAGs têm schedules diferentes:

```python
# Option 1: Usar logical_date relative
wait_for_upstream = ExternalTaskSensor(
    task_id="wait_for_upstream",
    external_dag_id="upstream_dag",
    external_task_id="final_task",
    execution_date_fn=lambda dt: dt,  # Use mesma execution date
    ...
)

# Option 2: Usar data Delta
from datetime import timedelta

wait_for_upstream = ExternalTaskSensor(
    task_id="wait_for_upstream",
    external_dag_id="upstream_dag",
    execution_date_fn=lambda dt: dt - timedelta(days=1),  # Wait for yesterday's run
    ...
)
```

### Multiple External Tasks

```python
from airflow.sensors.external_task import ExternalTaskSensor

with DAG(...) as dag:
    wait_a = ExternalTaskSensor(
        task_id="wait_pipeline_a",
        external_dag_id="pipeline_a",
        external_task_id="complete",
    )

    wait_b = ExternalTaskSensor(
        task_id="wait_pipeline_b",
        external_dag_id="pipeline_b",
        external_task_id="complete",
    )

    # Continue apenas quando AMBOS completarem
    downstream = ...
    [wait_a, wait_b] >> downstream
```

---

## Option 3: TriggerDagRunOperator

Use quando quer **disparar** outro DAG programaticamente (não esperar).

### Quando Usar

- Trigger manual via DAG
- Passar configuração dinâmica para downstream
- Fan-out de pipelines

### Implementação

```python
from airflow.operators.trigger_dagrun import TriggerDagRunOperator

with DAG(...) as dag:

    trigger_downstream = TriggerDagRunOperator(
        task_id="trigger_ml_pipeline",
        trigger_dag_id="ml_feature_engineering",
        conf={  # Passa configuração
            "source_dag": "{{ dag.dag_id }}",
            "execution_date": "{{ ds }}",
            "pipeline": "retention_offers",
        },
        wait_for_completion=False,  # Não espera (fire-and-forget)
        reset_dag_run=True,        # Reset se já existe run para essa data
    )

    some_task >> trigger_downstream
```

### Com Espera

```python
trigger_downstream = TriggerDagRunOperator(
    task_id="trigger_ml_pipeline",
    trigger_dag_id="ml_feature_engineering",
    wait_for_completion=True,     # Espera conclusão
    poke_interval=60,             # Check every minute
)
```

### Accessing Passed Conf

No DAG receptor:

```python
def read_conf(**context):
    conf = context["dag_run"].conf
    source_dag = conf.get("source_dag")
    execution_date = conf.get("execution_date")

with DAG(...) as dag:
    read_conf_task = PythonOperator(
        task_id="read_conf",
        python_callable=read_conf,
    )
```

---

## Option 4: Wait for One of Many (Any One)

Use BranchPythonOperator para selecionar qual upstream completou:

```python
from airflow.operators.python import BranchPythonOperator
from airflow.sensors.external_task import ExternalTaskSensor

def check_which_upstream(**context) -> str:
    """Verifica qual upstream completou."""
    # Lógica customizada para determinar
    return "process_a"

with DAG(...) as dag:
    wait_a = ExternalTaskSensor(
        task_id="wait_a",
        external_dag_id="pipeline_a",
        mode="reschedule",
    )

    wait_b = ExternalTaskSensor(
        task_id="wait_b",
        external_dag_id="pipeline_b",
        mode="reschedule",
    )

    decide = BranchPythonOperator(
        task_id="decide_which",
        python_callable=check_which_upstream,
    )

    process_a = ...
    process_b = ...

    [wait_a, wait_b] >> decide >> [process_a, process_b]
```

---

## Comparison Table

| Feature | Dataset | ExternalTaskSensor | TriggerDagRun |
|---|---|---|---|
| **Airflow Version** | 2.4+ | All | All |
| **Coupling** | Loose (dataset URI) | Tight (dag_id + task_id) | Tight (dag_id) |
| **Auto-trigger** | ✅ Yes | ✅ Yes | ❌ No (manual) |
| **UI Lineage** | ✅ Yes | ❌ No | ❌ No |
| **Pass config** | ❌ No | ❌ No | ✅ Yes |
| **Wait for completion** | N/A (implicit) | ✅ Yes | Optional |
| **Multiple consumers** | ✅ Yes | Limited | ✅ Yes |
| **Best for** | Data pipelines | Task sync | Manual triggers |

---

## Anti-Patterns

| ❌ Anti-Pattern | ✅ Correct Approach |
|---|---|
| ExternalTaskSensor com `mode="poke"` | `mode="reschedule"` para liberar worker slot |
| Sem `timeout` definido | Sempre set `timeout` para evitar espera infinita |
| Schedule mismatch sem `execution_date_fn` | Ajusta execution date se schedules diferentes |
| TriggerDagRun como única dependência | Datasets são preferíveis para dependências de dados |
| Wait for entire DAG quando precisa de 1 task | Use `external_task_id` para task específica |
