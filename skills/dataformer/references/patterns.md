# Padrões de Meta-programação JavaScript no Dataform

> Funções utilitárias prontas para uso estão em [utils.md](utils.md). Este documento foca nos **padrões de meta-programação** avançados.

## Como funciona JS no Dataform

### Em arquivos `.sqlx` (inline)
Use `${ }` para avaliar JavaScript. Funções de `includes/` ficam disponíveis pelo nome do arquivo:

```sql
-- staging/all_sales.sqlx
config {
  type: "table",
  bigquery: {
    partitionBy: "DATE(order_date)",
    clusterBy: ["customer_id"]
  }
}

-- UNION ALL dinâmico usando JS inline
${
  ["sales_202001", "sales_202002", "sales_202003"]
    .map(t => `SELECT * FROM ${ref(t)}`)
    .join("\nUNION ALL\n")
}
```

Ou usando função de `includes/utils.js`:
```sql
-- Pivot dinâmico com função de includes/
SELECT
  date,
  ${utils.generatePivot("SUM", "metric_name", 
    ["revenue", "orders", "sessions", "pageviews"], "metric_value")}
FROM ${ref("metrics_long")}
GROUP BY date
```

### Em arquivos `.js` (programático)
Use `publish()` / `declare()` / `operate()` com `ctx` para acesso ao contexto:

```javascript
// definitions/staging/dynamic_model.js
publish("combined_sales", {
  type: "table",
  bigquery: {
    partitionBy: "DATE(order_date)",
    clusterBy: ["customer_id"]
  }
}).query(ctx => {
  const tables = ["sales_202001", "sales_202002", "sales_202003"];
  return tables
    .map(t => `SELECT * FROM ${ctx.ref(t)}`)
    .join("\nUNION ALL\n");
});
```

**Regra:** Em `.sqlx` use `ref()`, `self()`, `when()` diretamente. Em `.js` use `ctx.ref()`, `ctx.self()`, `ctx.when()`.

## 1. Geração de Múltiplos Models Programaticamente

### Problema: Criar stg_ para 50 tabelas automaticamente

```javascript
// definitions/staging/bulk_staging.js
const tables = ["customers", "orders", "payments", "products"];

tables.forEach(table => {
  publish(`stg_${table}`, {
    type: "table",
    bigquery: { clusterBy: ["id"] },
    tags: ["pipeline_name", "staging"]
  }).query(ctx => `
    SELECT *
    FROM ${ctx.ref(table)}
  `);
});
```

## 2. Config Factory

Padronize configs reutilizáveis:

```javascript
// includes/config_factory.js
const createIncrementalConfig = (partitionBy, clusterBy, tags, extraOptions = {}) => {
  return {
    type: "incremental",
    bigquery: { partitionBy, clusterBy },
    tags,
    ...extraOptions
  };
};

module.exports = { createIncrementalConfig };
```

Uso no `.js`:
```javascript
// definitions/core/events.js
publish("events", config_factory.createIncrementalConfig(
  "DATE(event_timestamp)",
  ["user_id", "event_type"],
  ["pipeline_name", "core"]
)).query(ctx => `
  SELECT * FROM ${ctx.ref("stg_events")}
  WHERE TRUE
  ${ctx.when(ctx.incremental(), `
    AND event_timestamp > (SELECT MAX(event_timestamp) FROM ${ctx.self()})
  `)}
`);
```

## 3. Geração de Assertions Dinâmicas

```javascript
// definitions/assertions/bulk_assertions.js
const criticalTables = [
  { name: "retention_offers", cols: ["customer_id", "event_date"] },
  { name: "daily_support", cols: ["data", "canal"] }
];

criticalTables.forEach(({ name, cols }) => {
  assert(`check_${name}_not_null`, {
    tags: ["pipeline_name", "check"]
  }).query(ctx => `
    SELECT *
    FROM ${ctx.ref(name)}
    WHERE ${cols.map(c => `${c} IS NULL`).join(" OR ")}
  `);
});
```

## 4. Renomeação em Lote com includes/

```javascript
// includes/column_cleaner.js
const normalizeColumnName = (col) => {
  return col.toLowerCase()
    .replace(/[áàãâä]/g, 'a').replace(/[éèêë]/g, 'e')
    .replace(/[íìîï]/g, 'i').replace(/[óòõôö]/g, 'o')
    .replace(/[úùûü]/g, 'u').replace(/[ç]/g, 'c')
    .replace(/[^a-z0-9_]/g, '_').replace(/_+/g, '_')
    .replace(/^_|_$/g, '');
};

const generateRenameSelect = (columns) => {
  return columns.map(col => `  ${col} AS ${normalizeColumnName(col)}`).join(",\n");
};

module.exports = { normalizeColumnName, generateRenameSelect };
```

Uso no SQLX:
```sql
SELECT
  ${column_cleaner.generateRenameSelect(["Pedido_ID", "Cliente_Nome", "Data_Venda"])}
FROM ${ref("raw_data")}
```

## Boas Práticas

1. **Modularize**: uma função = uma responsabilidade (em `includes/`)
2. **Valide inputs** antes de gerar SQL
3. **Teste o SQL gerado** com `dataform compile` antes de rodar
4. **Use `.js` para geração de múltiplos models**, `.sqlx` para models individuais
5. **Documente funções** com JSDoc em `includes/`
