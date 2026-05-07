# Operations no Dataform

## Conceito

`type: "operations"` executa SQL arbitrário sem criar tabela ou view. É o equivalente do dbt `run-operation` + macros, ou de `pre-hook`/`post-hook` standalone.

Diferente de `table`, `incremental` ou `view`, operations não produzem um dataset consumível via `ref()` — são ações laterais no pipeline.

## Dataform vs dbt: Operations

| Aspecto | dbt | Dataform |
|---------|-----|----------|
| SQL avulso | `run-operation` + macro | `type: "operations"` em SQLX |
| Programático | macro chamada via CLI | `operate()` em `.js` |
| Grants | `grants` config ou `post-hook` | Operations dedicada |
| Cleanup | macro + `run-operation` | Operations com `ref()` |
| Múltiplos statements | statements separados na macro | Array de queries em `.js` |

## Padrão 1: Operations em SQLX

```sql
-- definitions/operations/grant_access.sqlx
config {
  type: "operations",
  tags: ["admin"],
  hasOutput: false
}

GRANT SELECT ON `project.dataset.table`
TO "group:analytics-team@company.com";
```

**`hasOutput: false`** indica que esta operation não produz resultado consultável. É o padrão para grants, deletes e DDL.

## Padrão 2: Operations em JS

```javascript
// definitions/operations/cleanup.js
operate("cleanup_old_partitions", {
  tags: ["maintenance"]
}).queries(ctx => [
  `DELETE FROM ${ctx.ref("events")} WHERE event_date < DATE_SUB(CURRENT_DATE(), INTERVAL 365 DAY)`
]);
```

**`.queries()`** aceita um array — cada elemento é um statement SQL executado sequencialmente.

## Padrão 3: Múltiplos Statements

```javascript
// definitions/operations/setup_udfs.js
operate("create_udfs", {
  tags: ["setup"],
  hasOutput: false
}).queries(ctx => [
  `CREATE OR REPLACE FUNCTION \`project.dataset.normalize_name\`(name STRING)
   RETURNS STRING
   AS (LOWER(TRIM(name)))`,

  `CREATE OR REPLACE FUNCTION \`project.dataset.safe_divide\`(num FLOAT64, den FLOAT64)
   RETURNS FLOAT64
   AS (IF(den = 0 OR den IS NULL, 0, num / den))`
]);
```

## Padrão 4: Grants Dinâmicos

```javascript
// definitions/operations/grants.js
const datasets = ["core", "marts", "staging"];
const team = "group:data-analytics@company.com";

datasets.forEach(ds => {
  operate(`grant_${ds}`, {
    tags: ["admin"],
    hasOutput: false
  }).queries(() => [
    `GRANT SELECT ON SCHEMA \`project.${ds}\` TO "${team}"`
  ]);
});
```

## Padrão 5: Operations com Dependências

```sql
-- definitions/operations/post_load_cleanup.sqlx
config {
  type: "operations",
  tags: ["pipeline_name", "maintenance"],
  hasOutput: false,
  dependencies: ["metrics_retention_offers"]
}

-- Só executa DEPOIS que a mart terminar
DELETE FROM ${ref("retention_offers")}
WHERE event_date < DATE_SUB(CURRENT_DATE(), INTERVAL 720 DAY);
```

**`dependencies`** garante ordem de execução — a operation roda depois do modelo referenciado.

## Quando Usar

| Caso | Use operations? | Alternativa |
|------|----------------|-------------|
| GRANT/REVOKE permissões | ✅ Sim | — |
| DELETE partições antigas | ✅ Sim | `pre_operations` se for parte do incremental |
| CREATE UDF/FUNCTION | ✅ Sim | — |
| MERGE manual complexo | ✅ Sim | `type: "incremental"` com `uniqueKey` |
| INSERT INTO seed table | ✅ Sim | — |
| ALTER TABLE (add column, etc) | ✅ Sim | — |
| Transformação que gera tabela | ❌ Não | `type: "table"` ou `type: "incremental"` |
| Check de qualidade | ❌ Não | `type: "assertion"` |
| View para consumo | ❌ Não | `type: "view"` |

## Operations vs pre_operations

| Aspecto | `pre_operations` | `type: "operations"` |
|---------|-----------------|---------------------|
| Escopo | Dentro de um modelo específico | Standalone, independente |
| Execução | Antes do SELECT do modelo | Como modelo próprio no DAG |
| Dependência | Automática (parte do modelo) | Explícita via `dependencies` |
| Uso típico | Delete de janela incremental | Grants, cleanup, DDL |
| Visibilidade | Embutida no modelo | Aparece como nó no DAG |

**Regra prática:** se o SQL é pré-requisito de um modelo específico, use `pre_operations`. Se é uma ação independente no pipeline, use `type: "operations"`.

## Anti-Patterns

- ❌ Usar operations para criar uma tabela consumida por outros modelos — use `type: "table"`
- ❌ Colocar lógica de transformação em operations — operations são para efeitos colaterais
- ❌ Operations sem tags — ficam invisíveis na execução seletiva
- ❌ Esquecer `hasOutput: false` — Dataform pode tentar validar output inexistente
