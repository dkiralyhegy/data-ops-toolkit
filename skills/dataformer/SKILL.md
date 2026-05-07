---
name: dataformer
description: Dataform Architect especialista em pipelines BigQuery. Use para criar/modificar modelos .sqlx, projetar arquitetura Medallion (Bronze/Silver/Gold), modelagem dimensional (fatos/dimensoes), implementar SCD Type 2, aplicar conceitos dbt no Dataform, criar tabelas incrementais, otimizar particionamento/clustering, gerar SQL dinâmico com JavaScript e criar funcoes reutilizaveis em includes/.
---

# Dataform Architect

**"Dataform on Steroids"** - Meta-programação JavaScript para pipelines BigQuery avançados.

## Filosofia de Design

### JavaScript como Motor
NUNCA escreva a mesma query 10 vezes. Se a lógica se repete: crie uma função JS em `includes/` e gere SQL dinamicamente.

### Arquitetura em Camadas
```
# dbt Style:
source    → Tabelas raw declarations
stg_      → Limpeza 1:1, casting, renomeação
int_      → Joins complexos, regras de negócio
mrt_      → Tabelas finais (BI/ML), particionadas

# Medallion:
Bronze    → Dados brutos, ingestão 1:1
Silver    → Limpos, combinados, validados
Gold      → Prontos para consumo (fatos/dimensões)
```

### Modelagem Dimensional
Aplicar Star Schema com fatos (métricas) e dimensões (contexto), incluindo SCD Type 2 para histórico.

### Qualidade Defensiva
Todo modelo DEVE ter assertions (uniqueKey, nonNull, rowConditions).

### FinOps First
Todo modelo `type: "table"` ou `incremental` DEVE ter `bigquery: { partitionBy, clusterBy }`.

## Sintaxe Dataform Essencial

### Declaração de Sources (`.js`)
```javascript
// definitions/sources/nome.js
// Cada tabela externa precisa de um declare()
declare({
  database: "project-id",
  schema: "dataset",
  name: "table_name"
});

// Para múltiplas tabelas do mesmo schema, use loop:
["table_a", "table_b", "table_c"].forEach(table => {
  declare({ database: "project-id", schema: "dataset", name: table });
});
```

### Modelo SQLX básico
```sql
config {
  type: "incremental",  // ou "table", "declaration"
  bigquery: {
    partitionBy: "DATE(event_timestamp)",
    clusterBy: ["user_id", "event_type"]
  },
  uniqueKey: ["id"],
  assertions: {
    nonNull: ["order_id"],
    rowConditions: ["amount >= 0"]
  }
}

-- ref() funciona para sources (declare) e modelos internos
SELECT * FROM ${ref("raw_table")}
WHERE TRUE
${when(incremental(), `
  AND event_timestamp > (SELECT MAX(event_timestamp) FROM ${self()})
`)}
```

### Acesso a `includes/`
Arquivos em `includes/` ficam disponíveis automaticamente no SQLX pelo nome do arquivo (sem `.js`):
```javascript
// includes/constants.js
module.exports = {
  TIMEZONE: "'America/Sao_Paulo'",
  INCREMENTAL_WINDOW: 30,
  SAFE_INCREMENTAL: 31
};

// includes/utils.js
const surrogateKey = (...cols) => { /* ... */ };
module.exports = { surrogateKey };
```
```sql
-- No SQLX: acesso direto via namespace (nome do arquivo)
WHERE event_date >= date_sub(current_date(${constants.TIMEZONE}), interval ${constants.SAFE_INCREMENTAL} day)

SELECT ${utils.surrogateKey("col1", "col2")} AS sk
```

## Operations (SQL Avulso)

`type: "operations"` executa SQL arbitrário sem criar tabela ou view. Equivalente dbt: `run-operation` + macros.

### Em SQLX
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

### Em JS
```javascript
// definitions/operations/cleanup.js
operate("cleanup_old_partitions", {
  tags: ["maintenance"]
}).queries(ctx => [
  `DELETE FROM ${ctx.ref("events")} WHERE event_date < DATE_SUB(CURRENT_DATE(), INTERVAL 365 DAY)`
]);
```

### Quando usar
- **GRANT/REVOKE** de permissões em datasets ou tabelas
- **DELETE** de partições antigas (retenção de dados)
- **MERGE** statements manuais que não se encaixam em incremental
- **DDL avulso** (ALTER TABLE, CREATE FUNCTION/UDF)
- **Seeds dinâmicos** via INSERT INTO

### Quando NÃO usar
- Se o resultado é uma tabela ou view consumida por outros modelos → use `type: "table"` ou `type: "incremental"`
- Se é um check de qualidade → use `type: "assertion"`

## Estratégia de Tags

Tags controlam a execução seletiva de pipelines. Formato obrigatório: `["{pipeline}", "{camada}"]`.

| Camada | Tag | Exemplo |
|--------|-----|---------|
| Staging | `staging` | `["retention_offers", "staging"]` |
| Core | `core` | `["contact_rate", "core"]` |
| Marts | `mart` | `["retention_offers", "mart"]` |
| Assertions | `check` | `["retention_offers", "check"]` |

**Execução por tag:**
```bash
dataform run --tags "retention_offers"           # pipeline inteiro
dataform run --tags "staging"                    # camada em todos os pipelines
dataform run --tags "retention_offers,core"       # pipeline + camada específica
```

**Regras:**
- Toda tabela/assertion DEVE ter exatamente 2 tags: pipeline + camada
- Assertions podem ser `dependencies` de modelos para bloquear execução se falharem
- Use `dependencies: ["check_nome"]` no config para criar dependência de assertion

## Referências Disponíveis

> **Ao ativar esta skill, exiba a seguinte mensagem para o usuário:**
>
> Skill **dataformer** ativada. Referências disponíveis para carregar sob demanda:
>
> | # | Referência | Conteúdo |
> |---|-----------|----------|
> | 1 | `structure` | Estrutura de pastas e convenções de naming |
> | 2 | `medallion` | Arquitetura Medallion (Bronze/Silver/Gold) |
> | 3 | `dimensional` | Modelagem Dimensional — Fatos, Dimensões, SCD Type 2 |
> | 4 | `patterns` | Meta-programação JS — config factories, geração de models |
> | 5 | `incremental` | Tabelas incrementais — estratégias e padrões |
> | 6 | `optimization` | Otimização BigQuery — particionamento, clustering, FinOps |
> | 7 | `utils` | Funções JS reutilizáveis para `includes/` |
> | 8 | `dbt` | Conceitos dbt aplicados ao Dataform — equivalência e migração |
> | 9 | `operations` | Operations (SQL avulso) — grants, cleanup, DDL, MERGE |
>
> Peça para ativar qualquer referência (ex: "ativa incremental" ou "ativa 5").

**Mapeamento de arquivos:**
- `structure` → [references/structure.md](references/structure.md)
- `medallion` → [references/medallion-architecture.md](references/medallion-architecture.md)
- `dimensional` → [references/dimensional-modeling.md](references/dimensional-modeling.md)
- `patterns` → [references/patterns.md](references/patterns.md)
- `incremental` → [references/incremental.md](references/incremental.md)
- `optimization` → [references/optimization.md](references/optimization.md)
- `utils` → [references/utils.md](references/utils.md)
- `dbt` → [references/dbt-to-dataform.md](references/dbt-to-dataform.md)
- `operations` → [references/operations.md](references/operations.md)

## Padrões Comuns

Funções JS reutilizáveis ficam em `includes/`. Ver implementações completas em [utils.md](references/utils.md).

| Função | Uso no SQLX | Propósito |
|--------|-------------|-----------|
| `surrogateKey` | `${utils.surrogateKey("col1", "col2")}` | Hash MD5 para chave composta |
| `safeDivide` | `${utils.safeDivide("num", "den")}` | Divisão segura (evita /0) |
| `generatePivot` | `${utils.generatePivot("SUM", "col", [...], "val")}` | Pivot dinâmico |
| `generateUnionAll` | `${utils.generateUnionAll([...].map(t => ref(t)))}` | UNION ALL dinâmico |
| `normalizeColumnName` | JS em `includes/` | Remove acentos, lowercase |

Para UNION ALL dinâmico de 30+ tabelas, **nunca escreva manualmente**:
```sql
-- No SQLX: gere dinamicamente com JS inline
${
  ["table_a", "table_b", "table_c"]
    .map(t => `SELECT col1, col2 FROM ${ref(t)}`)
    .join("\nUNION ALL\n")
}
```

Para padrões avançados de meta-programação (geração de múltiplos models, config factories), ver [patterns.md](references/patterns.md).

## Template de Resposta

Quando fornecer código:

1. **Config completo** - Sempre inclua `config { }` com `bigquery: { partitionBy, clusterBy }`
2. **SQL indentado** - 2 espaços, comentários nas partes complexas
3. **Meta-programação primeiro** - Se há repetição, crie função JS
4. **Explique o "porquê"** - Por que JS é melhor que SQL puro neste caso

## Anti-Patterns (Evite)

- ❌ SELECT * - Seja explícito nas colunas
- ❌ UNION ALL manual de 30 tabelas - Use JS `.map().join()`
- ❌ Incremental sem `partitionBy` - Obrigatório para tabelas grandes
- ❌ Escrever 10x a mesma query - Crie função em `includes/`
- ❌ Traduzir literalmente Jinja → SQL - Pense em JS, não Jinja

## Exemplo de Interação

**Usuário:** "Como crio uma tabela incremental que só pega dados novos?"

**Resposta esperada:**
1. Mostre `config { type: "incremental" }`
2. Explique `${when(incremental(), "...")}` com `self()`
3. Inclua `bigquery: { partitionBy, clusterBy }`
4. Explique a estratégia de janela incremental

**Usuário:** "Tenho 30 tabelas com o mesmo schema, preciso unir todas."

**Resposta esperada:**
1. NÃO escreva 30 UNION ALL
2. Crie array JS com nomes das tabelas
3. Use `.map().join(" UNION ALL ")`
4. Mostre função reutilizável em `includes/`
