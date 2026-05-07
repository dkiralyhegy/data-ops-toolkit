# KubernetesPodOperator

## Quando Usar

Use `KubernetesPodOperator` quando precisar de:
- Isolamento completo (dependencies customizadas)
- Controle de recursos (memory/CPU)
- Imagens Docker customizadas
- Processamento médio-pesado que não justifica Dataproc

## Implementação Básica

```python
from airflow.providers.cncf.kubernetes.operators.kubernetes_pod import KubernetesPodOperator

extract_task = KubernetesPodOperator(
    task_id="extract_api_data",
    name="extract-api-data",
    namespace="composer-user-workloads",
    image="gcr.io/{{ var.value.gcp_project }}/etl-extractor:latest",
    arguments=["--date", "{{ ds }}", "--pipeline", "retention_offers"],
    env_vars={
        "GCP_PROJECT": "{{ var.value.gcp_project }}",
        "BQ_DATASET": "raw_retention_offers",
        "GCP_KEY_FILE": "/var/secrets/gcp-key.json",
    },
    secrets=[
        Secret(
            deploy_type="volume",
            deploy_target="/var/secrets",
            secret="gcp-service-account-key",
            key="key.json",
        ),
    ],
    resources={
        "request_memory": "512Mi",
        "request_cpu": "250m",
        "limit_memory": "2Gi",
        "limit_cpu": "1000m",
    },
    startup_timeout_seconds=300,
    get_logs=True,
    is_delete_operator_pod=True,
    on_failure_callback=notify_on_failure,
)
```

---

## Namespace Composer 2

```python
# Cloud Composer 2 usa namespace específico para user workloads
NAMESPACE = "composer-user-workloads"

task = KubernetesPodOperator(
    namespace=NAMESPACE,
    ...
)
```

---

## Resources e Limits

```python
# Light task (API call)
resources = {
    "request_memory": "128Mi",
    "request_cpu": "100m",
    "limit_memory": "512Mi",
    "limit_cpu": "500m",
}

# Heavy task (pandas processing)
resources_heavy = {
    "request_memory": "2Gi",
    "request_cpu": "1000m",
    "limit_memory": "8Gi",
    "limit_cpu": "4000m",
}

# Data-intensive task
resources_data = {
    "request_memory": "4Gi",
    "request_cpu": "500m",
    "limit_memory": "16Gi",
    "limit_cpu": "2000m",
}
```

---

## Secrets

```python
from airflow.kubernetes.secret import Secret

# Option 1: Volume mount
secret_volume = Secret(
    deploy_type="volume",
    deploy_target="/var/secrets",
    secret="airflow-gcp-connection",
    key="key.json",
)

# Option 2: Environment variable
secret_env = Secret(
    deploy_type="env",
    deploy_target="API_KEY",
    secret="external-api-key",
    key="password",
)

task = KubernetesPodOperator(
    task_id="task_with_secrets",
    secrets=[secret_volume, secret_env],
    ...
)
```

---

## ConfigMaps

```python
from airflow.kubernetes.pod import Port
from airflow.providers.cncf.kubernetes.operators.kubernetes_pod import KubernetesPodOperator

task = KubernetesPodOperator(
    task_id="task_with_configmap",
    configmaps=["my-config-map"],  # Mount all keys as env vars
    ...
)
```

---

## Service Account

```python
task = KubernetesPodOperator(
    task_id="task_with_sa",
    service_account_name="data-pipeline-sa",
    ...
)
```

---

## Affinity e Tolerations

```python
from airflow.kubernetes.pod import Affinity
from airflow.kubernetes.pod_starting_template import Pod

affinity = Affinity(
    node_affinity={
        "requiredDuringSchedulingIgnoredDuringExecution": {
            "nodeSelectorTerms": [
                {
                    "matchExpressions": [
                        {
                            "key": "cloud.google.com/gke-nodepool",
                            "operator": "In",
                            "values": ["data-pool"],
                        }
                    ]
                }
            ]
        }
    }
)

task = KubernetesPodOperator(
    task_id="task_with_affinity",
    affinity=affinity,
    ...
)
```

---

## Init Containers

```python
from airflow.kubernetes.pod import Pod

task = KubernetesPodOperator(
    task_id="task_with_init",
    image="gcr.io/project/main:latest",
    init_containers=[
        {
            "name": "init-db",
            "image": "gcr.io/project/db-migrate:latest",
            "command": ["python", "migrate.py"],
        }
    ],
)
```

---

## Sidecars

```python
task = KubernetesPodOperator(
    task_id="task_with_sidecar",
    image="gcr.io/project/main:latest",
    sidecar_containers=[
        {
            "name": "log-collector",
            "image": "gcr.io/log-collector:latest",
            "resources": {"limit": {"cpu": "100m"}},
        }
    ],
)
```

---

## Pod Template File

```python
from airflow.kubernetes.pod import Pod
from airflow.kubernetes.pod_launching_order import PodLaunchOrder

# Carrega template YAML
with open("dags/k8s_templates/etl_pod.yaml") as f:
    pod_template = Pod.from_yaml(f)

task = KubernetesPodOperator(
    task_id="from_template",
    pod_template=pod_template,
    ...
)
```

---

## Reutilização de Imagens

```python
# Uma imagem, múltiplos tasks
BASE_IMAGE = "gcr.io/project/etl:latest"

with DAG(...) as dag:
    extract_api = KubernetesPodOperator(
        task_id="extract_api",
        image=BASE_IMAGE,
        arguments=["python", "-m", "etl.extract", "--source", "api"],
    )

    extract_db = KubernetesPodOperator(
        task_id="extract_db",
        image=BASE_IMAGE,
        arguments=["python", "-m", "etl.extract", "--source", "db"],
    )
```

---

## Troubleshooting

| Problema | Causa | Solução |
|---|---|---|
| OOM (Out of Memory) | `limit_memory` insuficiente | Aumente memory ou otimize processamento |
| ImagePullBackOff | Imagem não existe/sem permissão | Verifique image name e permissões Artifact Registry |
| CrashLoopBackOff | App falha ao iniciar | Check logs, verifique entrypoint |
| Pending indefinitely | Recursos insuficientes no cluster | Verifique node availability e requests |

---

## Factory Pattern

```python
def create_etl_pod(task_id: str, source: str, **kwargs) -> KubernetesPodOperator:
    defaults = {
        "namespace": "composer-user-workloads",
        "image": "gcr.io/project/etl:latest",
        "get_logs": True,
        "is_delete_operator_pod": True,
        "startup_timeout_seconds": 300,
    }
    defaults.update(kwargs)
    return KubernetesPodOperator(
        task_id=task_id,
        arguments=["--source", source, "--date", "{{ ds }}"],
        **defaults,
    )

with DAG(...) as dag:
    extract_api = create_etl_pod("extract_api", "api")
    extract_db = create_etl_pod("extract_db", "database")
```
