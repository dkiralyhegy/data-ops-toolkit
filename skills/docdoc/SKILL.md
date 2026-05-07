---
name: docdoc
description: Dataform documentation assistant. Use when user needs to update or create READMEs for Dataform pipelines. Automatically updates root README.md and creates/updates pipeline-specific READMEs in definitions/core/{pipeline}/. Detects pipeline changes and generates Mermaid diagrams, table catalogs, and execution instructions.
---

# DocDoc - Dataform Documentation Assistant

Automated documentation generator for Dataform projects. Keeps READMEs in sync with pipeline changes.

## When to Use

- After creating/modifying pipeline files (.sqlx)
- When adding a new pipeline
- When updating table structures or dependencies
- Before commits to ensure documentation is up-to-date

---

## Quick Start

```
User: "documente o pipeline jornada_360"
User: "atualize os READMEs do projeto"
User: "crie documentação para o novo pipeline"
```

---

## Execution Flow

### Step 1: Identify Pipeline(s)

Scan for .sqlx files to identify which pipeline(s) changed:

```bash
find definitions/ -name "*.sqlx" -type f
grep -h "tags:" definitions/**/*.sqlx | grep -oP '\["\K[^"]+' | sort -u
```

### Step 2: Ask User (if multiple pipelines)

> "Detectei alterações nos pipelines: {pipeline1}, {pipeline2}. Qual pipeline você quer documentar? (ou 'todos')"

### Step 3: Extract Metadata

For each .sqlx file in the pipeline, extract config block fields. See [parsers.md](references/parsers.md).

### Step 4: Build Lineage

Generate Mermaid diagram from dependencies. See [templates.md](references/templates.md) for styles.

### Step 5: Generate/Update READMEs

- Pipeline README: `definitions/core/{pipeline}/README.md`
- Root README: `README.md` (update pipeline list)

See [workflow.md](references/workflow.md) for complete flow.

---

## References

| File | Content |
|------|---------|
| [templates.md](references/templates.md) | README templates (root + pipeline), Mermaid styles, strategy descriptions |
| [parsers.md](references/parsers.md) | Regex patterns, extract functions, config parsing |
| [workflow.md](references/workflow.md) | Complete execution flow, steps, checklist |

---

## Output Format

After running, inform the user:

```
Documentação atualizada com sucesso!

Arquivos modificados:
- README.md (raiz)
- definitions/core/{pipeline}/README.md

Resumo do pipeline {pipeline}:
- {N} tabelas staging
- {N} tabelas core
- {N} tabelas mart
- {N} assertions

Próximos passos:
1. Revise os READMEs gerados
2. Adicione descrições de negócio se necessário
3. Commit: git add README.md definitions/core/{pipeline}/README.md
```

---

## Checklist

When documenting a pipeline, ensure:

- [ ] All .sqlx files scanned
- [ ] Mermaid diagram generated with correct lineage
- [ ] Table catalog includes all layers (staging, core, mart, assertions)
- [ ] Update strategy documented (incremental vs full reload)
- [ ] Execution commands included
- [ ] Root README updated with pipeline link
- [ ] Constants/parameters documented
