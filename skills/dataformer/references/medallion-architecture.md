# Arquitetura Medallion no Dataform

## Conceito

A arquitetura **Medallion** (ou Multi-hop) organiza dados em camadas de qualidade progressiva, inspirada em medalhas: Bronze (primitivo) → Silver (refinado) → Gold (polido).

**Origem:** Databricks Delta Lake, amplamente adotada em data mesh e data warehouse modernos.

## Comparação: Medallion vs Camadas dbt

| Medallion | dbt Equivalent | Dataform Prefixo | Propósito |
|-----------|----------------|------------------|-----------|
| **Bronze** | Source / Staging | `raw_`, `stg_` | Dados brutos, ingestão 1:1 |
| **Silver** | Intermediate | `int_`, `cls_` | Limpos, combinados, validados |
| **Gold** | Marts | `mrt_`, `dim_`, `fct_` | Prontos para consumo BI/ML |

**Pode usar ambos os sistemas simultaneamente** - são complementares, não mutuamente exclusivos.

## Camada Bronze (Raw Data)

### Propósito
- Ingestão de dados brutos de fontes externas
- Mínima transformação (apenas tipo casting)
- Preservação de dados originais para auditoria

### Características
- **Granularidade:** 1:1 com fonte
- **Retenção:** Longa (auditoria, reprocessamento)
- **Schema evolution:** Permite adição de colunas
- **Transformações:** Apenas `TRIM()`, `SAFE_CAST()`, renomeação básica

### Implementação Dataform

```sql
-- bronze/bzn_orders.sqlx
config {
  type: "incremental",
  bigquery: {
    partitionBy: "DATE(ingestion_timestamp)",
    clusterBy: ["order_id"]
  },
  tags: ["bronze", "raw"]
}

SELECT
  -- Ingestion metadata
  CURRENT_TIMESTAMP() AS ingestion_timestamp,
  ingestion_run_id,

  -- Raw columns (mínima transformação)
  SAFE_CAST(id AS STRING) AS order_id,
  SAFE_CAST(customer_id AS STRING) AS customer_id,
  SAFE_CAST(order_date AS TIMESTAMP) AS order_timestamp,
  SAFE_CAST(total_amount AS FLOAT64) AS amount,
  TRIM(status) AS status,

  -- Raw payload para auditoria
  TO_JSON_STRING(t) AS raw_payload
FROM ${ref("orders")} AS t
WHERE TRUE
${when(incremental(), `
  AND ingestion_timestamp > (SELECT MAX(ingestion_timestamp) FROM ${self()})
`)}
```

### Boas Práticas Bronze
- ✅ Preserva colunas originais (mesmo que pareçam inúteis)
- ✅ Adiciona `ingestion_timestamp` e `ingestion_run_id`
- ✅ Usa `SAFE_CAST` para não falhar por tipo incorreto
- ✅ Armazena `raw_payload` para reprocessamento futuro
- ❌ NÃO faz joins com outras tabelas
- ❌ NÃO filtra registros (exceto duplicatas óbvias)
- ❌ NÃO agrega dados

## Camada Silver (Refined Data)

### Propósito
- Limpeza e padronização de dados
- Combinação de múltiplas fontes (joins)
- Validação de qualidade e regras de negócio
- Estrutura dimensional começando a emergir

### Características
- **Granularidade:** A nível de evento/entidade
- **Schema:** Estável, versionado
- **Transformações:** Limpeza, deduplicação, enriquecimento
- **Qualidade:** Assertions e data quality checks

### Implementação Dataform

```sql
-- silver/slv_orders_enriched.sqlx
config {
  type: "incremental",
  bigquery: {
    partitionBy: "DATE(order_timestamp)",
    clusterBy: ["customer_id", "order_id"]
  },
  uniqueKey: ["order_id"],
  assertions: {
    nonNull: ["order_id", "customer_id", "order_timestamp"],
    rowConditions: [
      "amount >= 0",
      "status IN ('pending', 'confirmed', 'shipped', 'delivered', 'cancelled')"
    ]
  },
  tags: ["silver", "enriched"]
}

WITH orders AS (
  SELECT
    order_id,
    customer_id,
    order_timestamp,
    amount,
    status
  FROM ${ref("bzn_orders")}
  WHERE ingestion_timestamp >= DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)
    ${when(incremental(), `
    AND order_timestamp > (SELECT MAX(order_timestamp) FROM ${self()})
    `)}
),

customers AS (
  SELECT
    customer_id,
    customer_segment,
    customer_tier
  FROM ${ref("bzn_customers"}
),

products AS (
  SELECT
    product_id,
    product_category,
    product_brand
  FROM ${ref("bzn_products")}
),

order_items AS (
  SELECT
    order_id,
    ARRAY_AGG(STRUCT(
      product_id,
      p.product_category,
      p.product_brand,
      quantity,
      unit_price
    )) AS items
  FROM ${ref("bzn_order_items")} oi
  LEFT JOIN products p ON oi.product_id = p.product_id
  GROUP BY order_id
)

SELECT
  o.order_id,
  o.customer_id,
  c.customer_segment,
  c.customer_tier,
  o.order_timestamp,
  o.amount,
  o.status,
  oi.items,
  -- Business logic aplicada
  CASE
    WHEN o.status IN ('delivered', 'shipped') THEN TRUE
    ELSE FALSE
  END AS is_completed,
  -- SCD Type 2 tracking
  o.ingestion_timestamp AS valid_from,
  TIMESTAMP('9999-12-31') AS valid_to
FROM orders o
INNER JOIN customers c ON o.customer_id = c.customer_id
INNER JOIN order_items oi ON o.order_id = oi.order_id
```

### Boas Práticas Silver
- ✅ Combina múltiplas fontes bronze
- ✅ Aplica regras de negócio complexas
- ✅ Padroniza valores (status, categorias)
- ✅ Adiciona metadados de SCD (`valid_from`, `valid_to`)
- ✅ Usa assertions fortes
- ❌ NÃO agrega a nível de relatório
- ❌ NÃO cria colunas derivadas para BI específico
- ❌ NÃO filtra por período de análise (deixe para Gold)

## Camada Gold (Business Ready)

### Propósito
- Dados prontos para consumo (BI dashboards, ML features)
- Agregações e métricas de negócio
- Modelagem dimensional completa (fatos e dimensões)
- Performance otimizada para queries de análise

### Características
- **Granularidade:** A nível de análise (dia, semana, cliente, produto)
- **Schema:** Orientado a consumo (nomes amigáveis)
- **Transformações:** Agregações, pivots, features
- **Performance:** Altamente otimizado (partition, cluster)

### Implementação Dataform - Fato

```sql
-- gold/fct_daily_sales.sqlx
config {
  type: "incremental",
  bigquery: {
    partitionBy: "DATE(order_date)",
    clusterBy: ["store_id", "product_category"]
  },
  tags: ["gold", "fact", "bi"]
}

WITH source AS (
  SELECT
    order_id,
    customer_id,
    store_id,
    order_date,
    amount,
    product_category,
    customer_segment,
    is_completed
  FROM ${ref("slv_orders_enriched")}
  WHERE order_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 365 DAY)
    ${when(incremental(), `
    AND order_date > (SELECT MAX(order_date) FROM ${self()})
    `)}
)

SELECT
  -- Dimensoes
  order_date,
  store_id,
  product_category,
  customer_segment,

  -- Métricas - pedidos
  COUNT(DISTINCT order_id) AS total_orders,
  COUNT(DISTINCT CASE WHEN is_completed THEN order_id END) AS completed_orders,
  SAFE_DIVIDE(
    COUNT(DISTINCT CASE WHEN is_completed THEN order_id END),
    COUNT(DISTINCT order_id),
    0
  ) AS completion_rate,

  -- Métricas - valor
  SUM(amount) AS gross_revenue,
  SUM(CASE WHEN is_completed THEN amount ELSE 0 END) AS net_revenue,
  AVG(amount) AS avg_order_value,

  -- Métricas - clientes
  COUNT(DISTINCT customer_id) AS unique_customers,
  SUM(amount) / COUNT(DISTINCT customer_id) AS revenue_per_customer

FROM source
GROUP BY 1, 2, 3, 4
```

### Implementação Dataform - Dimensão

```sql
-- gold/dim_customer.sqlx
config {
  type: "table",
  bigquery: {
    partitionBy: "DATE(updated_at)",
    clusterBy: ["customer_id"]
  },
  tags: ["gold", "dimension", "scd2"]
}

WITH current_customers AS (
  SELECT DISTINCT
    customer_id,
    customer_name,
    email,
    customer_segment,
    customer_tier,
    first_order_date,
    last_order_date,
    total_orders,
    total_spent,
    updated_at,
    -- SCD Type 2: cria nova versão se mudou
    ROW_NUMBER() OVER (PARTITION BY customer_id ORDER BY updated_at DESC) AS rn
  FROM ${ref("slv_customer_profile")}
),

-- Detecta mudanças para SCD Type 2
previous_customers AS (
  SELECT
    customer_id,
    customer_segment,
    customer_tier
  FROM ${self()}
  WHERE is_current = TRUE
)

SELECT
  customer_key,
  customer_id,
  customer_name,
  email,
  customer_segment,
  customer_tier,
  first_order_date,
  last_order_date,
  total_orders,
  total_spent,
  valid_from,
  valid_to,
  is_current,
  -- Verifica se houve mudança desde a versão anterior
  CASE
    WHEN prev.customer_id IS NULL THEN TRUE  -- Novo cliente
    WHEN (c.customer_segment != prev.customer_segment
       OR c.customer_tier != prev.customer_tier) THEN TRUE  -- Mudou
    ELSE FALSE
  END AS has_changed
FROM current_customers c
LEFT JOIN previous_customers prev
  ON c.customer_id = prev.customer_id
WHERE rn = 1
```

### Boas Práticas Gold
- ✅ Nomes de colunas amigáveis para negócio
- ✅ Agregações pré-calculadas
- ✅ Métricas derivadas (rates, ratios)
- ✅ Performance otimizada para queries BI
- ✅ Documentação completa de colunas
- ❌ NÃO faz joins complexos (deixe já resolvido)
- ❌ NÃO filtra por período (consumidor decide)

## Mapeamento de Transformações por Camada

| Tipo de Transformação | Bronze | Silver | Gold |
|----------------------|--------|--------|------|
| Type casting | ✅ | ✅ | ❌ |
| Renomeação | ✅ | ✅ | ✅ (amigável) |
| Filtering | Mínimo | Regras de negócio | Período de análise |
| Joins | ❌ | ✅ | ❌ (já resolvido) |
| Agregações | ❌ | ❌ | ✅ |
| Deduplicação | ✅ | ✅ | ❌ |
| Enrichment | ❌ | ✅ | ❌ |
| Business logic | ❌ | ✅ | ❌ |
| BI metrics | ❌ | ❌ | ✅ |

## Padrão de Nomenclatura Unificado

Você pode combinar ambas as convenções:

```javascript
// Estrutura recomendada
definitions/
├── bronze/
│   ├── bzn_orders.sqlx      -- Raw orders
│   ├── bzn_customers.sqlx   -- Raw customers
│   └── bzn_products.sqlx
│
├── silver/
│   ├── slv_orders_clean.sqlx      -- Orders limpos + validados
│   ├── slv_orders_enriched.sqlx   -- Orders com joins + business logic
│   └── slv_customer_profile.sqlx
│
└── gold/
    ├── dim_customer.sqlx    -- Dimensão cliente (SCD2)
    ├── dim_product.sqlx     -- Dimensão produto
    ├── dim_date.sqlx        -- Dimensão tempo
    ├── fct_sales.sqlx       -- Fato vendas
    └── fct_inventory.sqlx   -- Fato estoque
```

## Quando Usar Medallion vs dbt Layers

**Use Medallion quando:**
- Dados vêm de múltiplas fontes externas não confiáveis
- Precisa rastrear lineage completo de dados
- Auditoria e reprocessamento são críticos
- Dados são ingeridos em tempo real ou streaming

**Use dbt layers quando:**
- Fontes são relativamente estáveis
- Foco está em transformações de negócio
- Time já conhece bem dbt
- Simplicidade de estrutura é prioridade

**Use ambos quando:**
- Quer benefícios de auditoria (Medallion)
- Mas também quer clareza de transformação (dbt layers)
- Estrutura híbrida: Bronze → Staging → Intermediate → Marts

## Config Templates por Camada

```javascript
// includes/configs/medallion.js

/**
 * Config Bronze: ingestão incremental com particionamento de ingest
 */
const bronzeConfig = (sourceTimeCol, options = {}) => ({
  type: "incremental",
  bigquery: {
    partitionBy: "DATE(ingestion_timestamp)",
    clusterBy: options.clusterBy || ["id"]
  },
  tags: ["bronze", "raw"],
  ...options
});

/**
 * Config Silver: limpeza com assertions fortes
 */
const silverConfig = (partitionCol, clusterCols, uniqueKeys, options = {}) => ({
  type: "incremental",
  bigquery: {
    partitionBy: `DATE(${partitionCol})`,
    clusterBy: clusterCols
  },
  uniqueKey: uniqueKeys,
  tags: ["silver", "enriched"],
  ...options
});

/**
 * Config Gold Fato: agregações otimizadas para BI
 */
const goldFactConfig = (dateCol, dimensionCols, options = {}) => ({
  type: "incremental",
  bigquery: {
    partitionBy: `DATE(${dateCol})`,
    clusterBy: dimensionCols.slice(0, 4)  // Max 4 colunas
  },
  tags: ["gold", "fact", "bi"],
  ...options
});

/**
 * Config Gold Dimensão: SCD2 com tracking
 */
const goldDimConfig = (surrogateKeys, options = {}) => ({
  type: "table",
  bigquery: {
    partitionBy: "DATE(valid_from)",
    clusterBy: surrogateKeys.slice(0, 2)
  },
  tags: ["gold", "dimension", "scd2"],
  ...options
});

module.exports = {
  bronzeConfig,
  silverConfig,
  goldFactConfig,
  goldDimConfig
};
```

## Fluxo de Dados End-to-End

```
┌─────────────────┐
│  External APIs  │
│   Databases     │
│   Streaming     │
└────────┬────────┘
         │ ingestion
         ▼
┌─────────────────────────────────────────┐
│  BRONZE (bzn_)                          │
│  - Raw 1:1 from source                  │
│  - ingestion_timestamp                  │
│  - raw_payload for audit                │
│  - SAFE_CAST only                       │
└────────┬────────────────────────────────┘
         │ clean + validate
         ▼
┌─────────────────────────────────────────┐
│  SILVER (slv_)                          │
│  - Cleaned + typed                      │
│  - Joined across sources                │
│  - Business logic applied               │
│  - Data quality assertions              │
│  - SCD tracking (valid_from/to)         │
└────────┬────────────────────────────────┘
         │ aggregate + model
         ▼
┌─────────────────────────────────────────┐
│  GOLD (dim_, fct_, mrt_)                │
│  - Star schema ready                    │
│  - BI metrics pre-calculated            │
│  - ML features for training             │
│  - Optimized for consumption            │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────┐
│  BI Dashboards  │
│  ML Training    │
│  Analytics      │
└─────────────────┘
```

## Checklist de Implementação

Para cada tabela, pergunte:

**Bronze:**
- [ ] Dados estão idênticos à fonte (1:1)?
- [ ] Tem `ingestion_timestamp`?
- [ ] Tem `raw_payload` para reprocessamento?
- [ ] Usa `SAFE_CAST` para evitar falhas?
- [ ] Particionada por data de ingestão?

**Silver:**
- [ ] Combina múltiplas fontes bronze?
- [ ] Tem assertions de qualidade?
- [ ] Aplica regras de negócio?
- [ ] Padroniza valores/categorias?
- [ ] Rastreia linhagem (SCD)?

**Gold:**
- [ ] É orientada a consumo (BI/ML)?
- [ ] Tem nomes amigáveis?
- [ ] Métricas são pré-calculadas?
- [ ] Performance otimizada (cluster)?
- [ ] Documentação completa?
