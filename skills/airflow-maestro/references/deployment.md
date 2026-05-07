# Deployment no Cloud Composer

## Estrutura de Diretórios

```
dags/
├── __init__.py
├── config.py                    # Constantes centralizadas
├── callbacks.py                 # Reusable callbacks
├── factories.py                 # DAG factory functions
├── dataform_pipelines/
│   ├── dag_retention_offers.py
│   ├── dag_churn_prediction.py
│   └── dag_cross_sell.py
├── dbt_pipelines/
│   ├── __init__.py
│   ├── dag_dbt_analytics.py
│   └── profiles/
│       └── profiles.yml
├── etl_scripts/
│   ├── dag_api_extraction.py
│   └── dag_gcs_processing.py
└── utils/
    ├── __init__.py
    ├── bigquery_helpers.py
    └── gcs_helpers.py
```

## requirements.txt

```txt
# Airflow + GCP providers
apache-airflow==2.7.*
apache-airflow-providers-google==10.*
apache-airflow-providers-cncf-kubernetes==7.*
apache-airflow-providers-slack==8.*

# dbt + Cosmos
dbt-bigquery==1.7.*
astronomer-cosmos==1.3.*

# Client libraries
google-cloud-bigquery==3.*
google-cloud-storage==2.*
google-cloud-logging==3.*
pandas==2.*
requests==2.*
```

## CI/CD Pipeline

### Cloud Build

```yaml
# cloudbuild.yaml
steps:
  # Validar DAGs
  - name: 'python:3.11'
    id: 'validate-dags'
    entrypoint: 'python'
    args:
      - '-c'
      - |
        pip install -r requirements.txt
        python -c "from airflow.models import DagBag; db = DagBag('./dags'); assert not db.import_errors, db.import_errors"

  # Deploy para Composer
  - name: 'gcr.io/cloud-builders/gcloud'
    id: 'deploy-dags'
    entrypoint: 'bash'
    args:
      - '-c'
      - |
        gcloud composer environments storage dags import \
          --environment=${_COMPOSER_ENV} \
          --location=${_REGION} \
          --source=dags/

substitutions:
  _COMPOSER_ENV: 'prod-composer'
  _REGION: 'us-central1'
```

### GitLab CI

```yaml
# .gitlab-ci.yml
stages:
  - validate
  - deploy

validate_dags:
  stage: validate
  script:
    - pip install -r requirements.txt
    - python -c "from airflow.models import DagBag; db = DagBag('.'); assert not db.import_errors"
    - airflow dags list-import-errors
  only:
    - merge_requests
    - main

deploy_to_composer:
  stage: deploy
  script:
    - gcloud composer environments storage dags import
        --environment=$COMPOSER_ENV
        --location=$REGION
        --source=dags/
  only:
    - main
```

## Pr-Deploy Checklist

```bash
#!/bin/bash
# pre-deploy-check.sh

echo "=== Pre-Deploy Checklist ==="

# 1. Validar import
echo "1. Validando imports..."
python -c "from airflow.models import DagBag; db = DagBag('./dags'); assert not db.import_errors, db.import_errors"
if [ $? -ne 0 ]; then
    echo "❌ Import errors detected!"
    exit 1
fi

# 2. Validar sintaxe
echo "2. Validando sintaxe Python..."
python -m py_compile dags/**/*.py
if [ $? -ne 0 ]; then
    echo "❌ Syntax errors!"
    exit 1
fi

# 3. Checar requirements
echo "3. Validando requirements..."
pip install --dry-run -r requirements.txt

# 4. Testar DAGs críticos
echo "4. Testando DAGs críticos..."
airflow dags test dataform_retention_offers 2024-01-01

echo "✅ All checks passed!"
```

## Deploy via gcloud

```bash
# Deploy todos DAGs
gcloud composer environments storage dags import \
  --environment=my-composer \
  --location=us-central1 \
  --source=dags/

# Deploy arquivo específico
gcloud composer environments storage dags import \
  --environment=my-composer \
  --location=us-central1 \
  --source=dags/dataform_pipelines/dag_new.py

# Deploy com override
gcloud composer environments storage dags import \
  --environment=my-composer \
  --location=us-central1 \
  --source=dags/ \
  --overwrite
```

## PyPI Packages Customizados

Para operadores customizados:

```bash
# Build package
python setup.py sdist bdist_wheel

# Upload para PyPI privado
twine upload --repository-url=https://pypi.company.com/simple/ dist/*
```

## Testing Strategy

```bash
# Unit tests
pytest tests/unit/

# Integration tests
pytest tests/integration/

# DAG validation
python -m pytest tests/dag_validation.py
```

## Environment Variables

Configure no Composer:

```bash
# Via UI: Environment → Configuration
# Via gcloud:
gcloud composer environments update my-env \
  --location=us-central1 \
  --update-env-variables=\
    GCP_PROJECT=my-project,\
    DATAFORM_REPO=dataform-repo,\
    SLACK_WEBHOOK=https://hooks.slack.com/...
```

## Version Pinning

```txt
# Pin versions para estabilidade
apache-airflow==2.7.3
apache-airflow-providers-google==10.9.0
apache-airflow-providers-cncf-kubernetes==7.4.0
```

## Rollback Strategy

```bash
# Backup antes de deploy
gcloud composer environments storage dags export \
  --environment=my-composer \
  --location=us-central1 \
  --destination=./backup/

# Rollback se necessário
gcloud composer environments storage dags import \
  --environment=my-composer \
  --location=us-central1 \
  --source=./backup/
```

## Multi-Environment Deploy

```bash
#!/bin/bash
# deploy-all-envs.sh

for ENV in dev staging prod; do
  echo "Deploying to $ENV..."
  gcloud composer environments storage dags import \
    --environment=${ENV}-composer \
    --location=us-central1 \
    --source=dags/
done
```
