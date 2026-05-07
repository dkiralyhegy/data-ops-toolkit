# Modelagem Dimensional no Dataform

## Conceitos Fundamentais

### O que é Modelagem Dimensional?

É uma técnica de design de data warehouse que organiza dados em:
- **Fatos:** Tabelas que armazenam métricas numéricas (quantidade, receita)
- **Dimensões:** Tabelas que descrevem o contexto (quem, o quê, onde, quando)

**Origem:** Ralph Kimball, padrão "Star Schema"

### Fato vs Dimensão: Como Distinguir?

| Pergunta | Fato | Dimensão |
|----------|------|----------|
| O que mede? | Quantidades, valores | Descrições, atributos |
| Quantos registros? | Milhões/bilhões | Milhares |
| Cresce com? | Tempo/eventos | Catálogos, entidades |
| Exemplo | `fct_sales`: cada venda | `dim_product`: cada produto |

**Regra prática:** Se faz sentido perguntar "quanto?", provavelmente é um fato. Se faz sentido perguntar "qual?" ou "quem?", provavelmente é uma dimensão.

## Star Schema

```
                    ┌──────────────┐
                    │  dim_date    │
                    │  (tempo)     │
                    └──────┬───────┘
                           │
                    ┌──────┴───────┐
                    │              │
            ┌───────▼──────┐   ┌──▼─────────┐
            │  dim_store   │   │ dim_product│
            │  (local)     │   │  (produto) │
            └───────┬──────┘   └──┬─────────┘
                    │              │
                    └──────┬───────┘
                           │
                    ┌──────▼──────────┐
                    │   fct_sales     │
                    │   (fato central)│
                    └─────────────────┘
```

## Tabelas Dimensional (dim_)

### Dimensão de Produto

```sql
-- gold/dim_product.sqlx
config {
  type: "table",
  bigquery: {
    clusterBy: ["product_id", "category"]
  },
  tags: ["gold", "dimension", "product"]
}

WITH source_products AS (
  SELECT
    product_id,
    product_name,
    category,
    subcategory,
    brand,
    supplier_id,
    unit_cost,
    unit_price,
    updated_at
  FROM ${ref("slv_products")}
  WHERE updated_at >= DATE_SUB(CURRENT_DATE(), INTERVAL 30 DAY)
),

-- Surrogate key para uso em fatos
products_with_key AS (
  SELECT
    ${surrogateKey('product_id')} AS product_key,
    product_id,
    product_name,
    category,
    subcategory,
    brand,
    supplier_id,
    unit_cost,
    unit_price,
    -- Hierarquia de produto
    CONCAT(category, ' > ', subcategory) AS product_hierarchy,
    -- Margem
    unit_price - unit_cost AS unit_margin,
    SAFE_DIVIDE(unit_price - unit_cost, unit_price, 0) AS margin_pct,
    CURRENT_TIMESTAMP() AS row_updated_at
  FROM source_products
)

SELECT * FROM products_with_key
```

### Dimensão de Cliente (SCD Type 2)

```sql
-- gold/dim_customer.sqlx
config {
  type: "table",
  bigquery: {
    partitionBy: "DATE(valid_from)",
    clusterBy: ["customer_id"]
  },
  tags: ["gold", "dimension", "scd2", "customer"]
}

WITH current_source AS (
  SELECT
    customer_id,
    customer_name,
    email,
    phone,
    country,
    state,
    city,
    customer_segment,
    customer_tier,
    registration_date,
    updated_at
  FROM ${ref("slv_customer_profile")}
),

-- SCD Type 2: rastreia mudanças ao longo do tempo
previous_versions AS (
  SELECT
    customer_id,
    customer_tier,
    customer_segment,
    valid_to
  FROM ${self()}
  WHERE is_current = TRUE
),

-- Detecta clientes com mudanças relevantes
change_detection AS (
  SELECT
    c.*,
    p.customer_tier AS prev_tier,
    p.customer_segment AS prev_segment,
    CASE
      WHEN p.customer_id IS NULL THEN 'NEW'
      WHEN c.customer_tier != p.customer_tier THEN 'TIER_CHANGE'
      WHEN c.customer_segment != p.customer_segment THEN 'SEGMENT_CHANGE'
      ELSE 'NO_CHANGE'
    END AS change_type
  FROM current_source c
  LEFT JOIN previous_versions p
    ON c.customer_id = p.customer_id
),

-- Versionamento SCD Type 2
new_versions AS (
  SELECT
    -- Surrogate key única por versão
    ${surrogateKey('customer_id', 'updated_at')} AS customer_key,
    customer_id,
    customer_name,
    email,
    phone,
    country,
    state,
    city,
    customer_segment,
    customer_tier,
    registration_date,
    -- Período de validade desta versão
    updated_at AS valid_from,
    TIMESTAMP('9999-12-31 23:59:59') AS valid_to,
    TRUE AS is_current,
    change_type
  FROM change_detection
  WHERE change_type != 'NO_CHANGE'
),

-- Versões anteriores expiradas
expired_versions AS (
  SELECT
    customer_key,
    customer_id,
    customer_name,
    email,
    phone,
    country,
    state,
    city,
    customer_segment,
    customer_tier,
    registration_date,
    valid_from,
    -- Expira na data da mudança
    c.updated_at AS valid_to,
    FALSE AS is_current,
    'EXPIRED' AS change_type
  FROM ${self()}
  INNER JOIN change_detection c
    ON ${self()}.customer_id = c.customer_id
  WHERE ${self()}.is_current = TRUE
  AND c.change_type != 'NO_CHANGE'
),

-- Versões sem mudança (continuam ativas)
unchanged AS (
  SELECT *
  FROM ${self()}
  WHERE is_current = TRUE
    AND customer_id NOT IN (SELECT customer_id FROM change_detection WHERE change_type != 'NO_CHANGE')
)

-- UNION de todas as versões
SELECT * FROM new_versions
UNION ALL
SELECT * FROM expired_versions
UNION ALL
SELECT * FROM unchanged
```

### Dimensão de Data (Role Playing)

```sql
-- gold/dim_date.sqlx
config {
  type: "table",
  bigquery: {
    partitionBy: "date_value",
    clusterBy: ["year", "quarter"]
  },
  tags: ["gold", "dimension", "date", "role_playing"]
}

WITH date_series AS (
  SELECT DATE('2020-01-01') AS date_value
  UNION ALL
  SELECT DATE_ADD(date_value, INTERVAL 1 DAY)
  FROM date_series
  WHERE date_value < DATE('2030-12-31')
)

SELECT
  -- Primary key
  date_value,
  FORMAT_DATE('%Y%m%d', date_value) AS date_key,

  -- Atributos de data básicos
  EXTRACT(YEAR FROM date_value) AS year,
  EXTRACT(MONTH FROM date_value) AS month,
  EXTRACT(DAY FROM date_value) AS day,
  EXTRACT(QUARTER FROM date_value) AS quarter,
  EXTRACT(WEEK(MONDAY) FROM date_value) AS week_iso,
  EXTRACT(DAYOFWEEK FROM date_value) AS day_of_week,

  -- Formatações
  FORMAT_DATE('%Y-%m', date_value) AS year_month,
  FORMAT_DATE('%Y-Q%Q', date_value) AS year_quarter,
  FORMAT_DATE('%YW%V', date_value) AS year_week,

  -- Nomes
  FORMAT_DATE('%A', date_value) AS day_name,
  FORMAT_DATE('%B', date_value) AS month_name,

  -- Flags úteis
  EXTRACT(DAYOFWEEK FROM date_value) IN (1, 7) AS is_weekend,
  EXTRACT(DAYOFWEEK FROM date_value) = 1 AS is_sunday,
  EXTRACT(DAYOFWEEK FROM date_value) = 7 AS is_saturday,

  -- Flags de mês
  EXTRACT(DAY FROM date_value) = 1 AS is_month_start,
  EXTRACT(DAY FROM DATE_ADD(DATE_ADD(date_value, INTERVAL 1 MONTH), INTERVAL -1 DAY))
    = EXTRACT(DAY FROM date_value) AS is_month_end,

  -- Flags de trimestre
  EXTRACT(DAY FROM date_value) <= 7
    AND EXTRACT(MONTH FROM date_value) IN (1, 4, 7, 10) AS is_quarter_start,

  -- Feriados (exemplo)
  CASE
    WHEN FORMAT_DATE('%m-%d', date_value) IN ('01-01', '04-21', '05-01', '09-07',
       '10-12', '11-02', '11-15', '12-25') THEN TRUE
    ELSE FALSE
  END AS is_holiday,

  -- Relativos (úteis para filtros)
  DATE_DIFF(CURRENT_DATE(), date_value, DAY) AS days_ago,
  DATE_DIFF(CURRENT_DATE(), date_value, WEEK) AS weeks_ago,
  DATE_DIFF(CURRENT_DATE(), date_value, MONTH) AS months_ago

FROM date_series
```

**Role Playing Dimensions:** A mesma `dim_date` pode ter múltiplos significados:
- `order_date` → quando pedido foi feito
- `ship_date` → quando pedido foi enviado
- `delivery_date` → quando pedido foi entregue
- `return_date` → quando devolução ocorreu

Use a mesma tabela física com aliases lógicos:

```sql
-- No fato:
SELECT
  o.date_value AS order_date_key,
  s.date_value AS ship_date_key,
  d.date_value AS delivery_date_key
FROM fct_orders f
JOIN dim_date o ON f.order_date_key = o.date_value
JOIN dim_date s ON f.ship_date_key = s.date_value
JOIN dim_date d ON f.delivery_date_key = d.date_value
```

## Tabelas Fato (fct_)

### Fato de Vendas (Transaction Fact Table)

```sql
-- gold/fct_sales.sqlx
config {
  type: "incremental",
  bigquery: {
    partitionBy: "DATE(order_date)",
    clusterBy: ["customer_key", "product_key", "store_key"]
  },
  tags: ["gold", "fact", "sales", "transactional"]
}

WITH orders AS (
  SELECT
    -- Foreign keys para dimensões
    d_order.date_value AS order_date_key,
    d_ship.date_value AS ship_date_key,
    d_delivery.date_value AS delivery_date_key,
    dc.customer_key,
    dp.product_key,
    ds.store_key,

    -- Degenerate dimensions (sem tabela própria)
    o.order_id,
    o.order_number,
    o.promotion_code,

    -- Métricas (fatos)
    o.quantity AS quantity,
    o.gross_amount AS gross_revenue,
    o.discount_amount AS discount_amount,
    o.tax_amount AS tax_amount,
    o.net_amount AS net_revenue,
    o.cost_amount AS cost_amount,

    -- Métricas derivadas
    o.gross_amount - o.cost_amount AS gross_profit,
    SAFE_DIVIDE(o.gross_amount - o.cost_amount, o.gross_amount, 0) AS profit_margin_pct

  FROM ${ref("slv_order_items")} o
  INNER JOIN ${ref("dim_date")} d_order
    ON DATE(o.order_date) = d_order.date_value
  LEFT JOIN ${ref("dim_date")} d_ship
    ON DATE(o.ship_date) = d_ship.date_value
  LEFT JOIN ${ref("dim_date")} d_delivery
    ON DATE(o.delivery_date) = d_delivery.date_value
  INNER JOIN ${ref("dim_customer")} dc
    ON o.customer_id = dc.customer_id
    AND o.order_date >= dc.valid_from
    AND o.order_date < dc.valid_to
  INNER JOIN ${ref("dim_product")} dp
    ON o.product_id = dp.product_id
  INNER JOIN ${ref("dim_store")} ds
    ON o.store_id = ds.store_id

  WHERE o.order_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 365 DAY)
    ${when(incremental(), `
    AND o.order_date > (SELECT MAX(order_date) FROM ${self()})
    `)}
)

SELECT * FROM orders
```

### Fato Agregado (Aggregate Fact Table)

Para métricas pré-agregadas (melhora performance):

```sql
-- gold/fct_daily_sales_by_store.sqlx
config {
  type: "incremental",
  bigquery: {
    partitionBy: "DATE(order_date)",
    clusterBy: ["store_key", "product_category"]
  },
  tags: ["gold", "fact", "aggregate", "performance"]
}

WITH source AS (
  SELECT
    order_date,
    store_key,
    product_category,
    customer_segment,

    -- Métricas agregadas
    COUNT(DISTINCT order_id) AS order_count,
    COUNT(*) AS line_item_count,
    SUM(quantity) AS total_quantity,
    SUM(gross_revenue) AS gross_revenue,
    SUM(discount_amount) AS total_discount,
    SUM(net_revenue) AS net_revenue,
    SUM(cost_amount) AS total_cost,
    SUM(gross_profit) AS total_profit,

    -- Contagens distintivas para cálculos de média
    COUNT(DISTINCT customer_key) AS customer_count,
    COUNT(DISTINCT product_key) AS product_count

  FROM ${ref("fct_sales")}
  WHERE order_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 365 DAY)
    ${when(incremental(), `
    AND order_date > (SELECT MAX(order_date) FROM ${self()})
    `)}
  GROUP BY 1, 2, 3, 4
)

SELECT
  order_date,
  store_key,
  product_category,
  customer_segment,

  -- Métricas base
  order_count,
  line_item_count,
  total_quantity,
  gross_revenue,
  total_discount,
  net_revenue,
  total_cost,
  total_profit,

  -- Métricas derivadas
  total_profit / NULLIF(order_count, 0) AS avg_profit_per_order,
  net_revenue / NULLIF(total_quantity, 0) AS avg_price_per_unit,
  gross_revenue / NULLIF(customer_count, 0) AS revenue_per_customer,
  SAFE_DIVIDE(total_profit, gross_revenue, 0) AS profit_margin_pct,

  customer_count,
  product_count

FROM source
```

### Fato de Snapshot (Snapshot Fact Table)

Captura estado em um ponto no tempo (ex: estoque diário):

```sql
-- gold/fct_daily_inventory_snapshot.sqlx
config {
  type: "incremental",
  bigquery: {
    partitionBy: "DATE(snapshot_date)",
    clusterBy: ["product_key", "store_key"]
  },
  tags: ["gold", "fact", "snapshot", "inventory"]
}

SELECT
  snapshot_date,
  product_key,
  store_key,

  -- Métricas de estoque
  quantity_on_hand,
  quantity_on_order,
  quantity_reserved,
  quantity_available,

  -- Métricas financeiras
  quantity_on_hand * unit_cost AS inventory_value,
  quantity_on_hand * (unit_price - unit_cost) AS potential_profit,

  -- Flags
  CASE WHEN quantity_on_hand <= reorder_point THEN TRUE ELSE FALSE END AS is_below_reorder,
  CASE WHEN quantity_on_hand = 0 THEN TRUE ELSE FALSE END AS is_out_of_stock

FROM ${ref("slv_inventory_snapshot")}
WHERE snapshot_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 365 DAY)
  ${when(incremental(), `
  AND snapshot_date > (SELECT MAX(snapshot_date) FROM ${self()})
  `)}
```

### Factless Fact Table

Fato sem métricas numéricas (rastreia ocorrência de eventos):

```sql
-- gold/fct_customer_pageview.sqlx
-- Registra quais páginas quais clientes visitaram (sem métrica)
config {
  type: "incremental",
  bigquery: {
    partitionBy: "DATE(event_timestamp)",
    clusterBy: ["customer_key", "page_key"]
  },
  tags: ["gold", "fact", "factless", "web"]
}

SELECT
  event_timestamp,
  customer_key,
  page_key,
  session_key,

  -- Métricas simples de contagem
  1 AS pageview_count

FROM ${ref("slv_pageviews")}
WHERE event_timestamp >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 90 DAY)
  ${when(incremental(), `
  AND event_timestamp > (SELECT MAX(event_timestamp) FROM ${self()})
  `)}
```

## Slowly Changing Dimensions (SCD)

### SCD Type 0 - Retain Original

Mantém valor original, nunca muda:

```sql
-- Código do produto nunca muda, mesmo se o nome mudar
product_code AS original_code  -- Imutável
```

### SCD Type 1 - Overwrite

Sobrescreve valor anterior (sem histórico):

```sql
-- Atualização simples: sobrescreve
UPDATE dim_product
SET current_price = new_price,
    updated_at = CURRENT_TIMESTAMP()
WHERE product_id = 'XYZ'
```

### SCD Type 2 - Add New Row

Adiciona nova linha para cada mudança (com histórico):

```sql
-- Ver exemplo completo em dim_customer.sqlx acima
-- Colunas necessárias:
-- - surrogate_key (única por versão)
-- - valid_from (quando versão começou)
-- - valid_to (quando versão terminou ou 9999-12-31)
-- - is_current (flag para versão ativa)
```

### SCD Type 3 - Add Previous Value

Mantém valor atual e anterior em colunas separadas:

```sql
-- Tabela com coluna de valor anterior
SELECT
  customer_key,
  customer_id,
  current_tier,
  previous_tier,  -- Valor antes da mudança
  tier_changed_date
FROM dim_customer_history
```

### SCD Type 4 - Add History Table

Tabela atual + tabela histórica separada:

```sql
-- Tabela principal (somente estado atual)
dim_customer_current
  -- customer_key, customer_id, current_tier

-- Tabela de histórico
dim_customer_history
  -- customer_key, customer_id, tier, valid_from, valid_to
```

## Padrões Especiais de Dimensional

### Junk Dimension

Combina múltiplas colunas de baixa cardinalidade:

```sql
-- Em vez de múltiplas flags na fato:
-- has_discount, is_online, is_return, has_gift_wrap
-- Crie uma junk dimension:

-- gold/dim_order_flags.sqlx
SELECT
  ${surrogateKey('has_discount', 'is_online', 'is_return', 'has_gift_wrap')} AS flags_key,
  has_discount,
  is_online,
  is_return,
  has_gift_wrap,
  CONCAT(
    CASE WHEN has_discount THEN 'D' ELSE 'd' END,
    CASE WHEN is_online THEN 'O' ELSE 'o' END,
    CASE WHEN is_return THEN 'R' ELSE 'r' END,
    CASE WHEN has_gift_wrap THEN 'G' ELSE 'g' END
  ) AS flags_code
FROM (
  SELECT DISTINCT has_discount, is_online, is_return, has_gift_wrap
  FROM ${ref("slv_orders")}
)

-- Na fato, apenas:
flags_key  -- Em vez de 4 colunas
```

### Degenerate Dimension

Atributos que não têm tabela própria (geralmente IDs):

```sql
-- Na fato de vendas:
order_id,          -- Degenerate dimension
order_number,      -- Degenerate dimension
invoice_number,    -- Degenerate dimension
promotion_code     -- Degenerate dimension (ou junk dimension)
```

**Quando é degenerate vs dimensão própria?**
- Alta cardinalidade + baixa reuso → Degenerate (na fato)
- Baixa cardinalidade + alto reuso → Dimensão própria

### Bridge Table

Resolve relação many-to-many:

```sql
-- Múltiplos clientes podem ser associados a múltiplas contas bancárias
-- gold/brg_customer_accounts.sqlx
config {
  type: "table",
  bigquery: {
    clusterBy: ["customer_key", "account_key"]
  }
}

SELECT
  ${surrogateKey('customer_key', 'account_key')} AS bridge_key,
  customer_key,
  account_key,
  relationship_type,  -- 'primary', 'secondary', 'authorized'
  is_primary,
  valid_from,
  valid_to
FROM ${ref("slv_customer_accounts")}
```

## Hierarquias em Dimensões

### Hierarquia de Produto

```sql
-- Em dim_product:
product_id        -- Nível mais baixo (SKU)
subcategory_name  -- Nível médio
category_name     -- Nível alto
department_name   -- Nível mais alto

-- Coluna de caminho para drill-down:
CONCAT(
  department_name, ' > ',
  category_name, ' > ',
  subcategory_name, ' > ',
  product_name
) AS product_hierarchy_path

-- Nível de hierarquia (útil para rollups):
CASE
  WHEN product_id IS NOT NULL THEN 4
  WHEN subcategory_name IS NOT NULL THEN 3
  WHEN category_name IS NOT NULL THEN 2
  WHEN department_name IS NOT NULL THEN 1
END AS hierarchy_level
```

### Hierarquia de Localização

```sql
-- Em dim_store:
country
state
city
neighborhood
store_address

-- Colunas de rollup:
region AS CASE
  WHEN country IN ('US', 'CA') THEN 'North America'
  WHEN country IN ('BR', 'AR') THEN 'Latin America'
  ELSE 'Other'
END
```

## Checklist de Design Dimensional

**Para cada tabela FATO:**
- [ ] Tem apenas métricas numéricas (aditivas)?
- [ ] Foreign keys apontam para dimensões?
- [ ] Tem a menor granularidade possível (atomica)?
- [ ] Degenerate dimensions estão identificadas?
- [ ] Particionada por data de evento?

**Para cada tabela DIMENSÃO:**
- [ ] Tem surrogate key única?
- [ ] Tem natural key (ID de negócio)?
- [ ] Atributos são descritivos (não métricas)?
- [ ] SCD está definido (Type 0, 1, 2)?
- [ ] Hierarquias estão explícitas?

**Para o esquema geral:**
- [ ] Star schema está claro (1 fato central)?
- [ ] Não há snowflake desnecessário?
- [ ] Conformidade dimensional (dimensões compartilhadas)?
- [ ] Junk dimensions para flags de baixa cardinalidade?
- [ ] Bridge tables para many-to-many?
