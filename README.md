# Skills & Agents - Installation and Configuration

This repository contains custom skills and agents for team use.

## Structure

```
.
├── skills/                    # Skills
│   ├── airflow-maestro/       # Apache Airflow / Cloud Composer 2
│   │   └── references/        # Detailed documentation
│   ├── dataformer/            # Dataform / BigQuery pipelines
│   │   └── references/        # Detailed documentation
│   ├── data-scientist/        # Data Science / ML / Experimentation
│   │   └── references/        # Detailed documentation
│   ├── another-bricks/        # Databricks / PySpark / MLOps
│   ├── docdoc/                # Dataform documentation generator
│   ├── git-helper/            # Git workflow assistant
│   ├── reflect/               # Session analysis & improvement
│   ├── sql-boost/            # BigQuery SQL optimization
│
└── agents/                    # Agents
    ├── pipeliner.md           # Dataform pipeline orchestrator
    ├── discovery.md           # Pipeline analysis and planning
    ├── layer-builder.md       # .sqlx file implementation
    ├── 2nd-view.md            # Code quality review
    └── delivery.md            # Documentation generation
```


## Available Skills

| Skill | Description |
|-------|-------------|
| **airflow-maestro** | Apache Airflow / Cloud Composer 2 / Dataform / dbt |
| **dataformer** | Dataform / BigQuery / .sqlx pipelines |
| **data-scientist** | Data Science / ML / A/B ABCD Experimentation / MLOps |
| **another-bricks** | Databricks / PySpark / Delta Lake / MLOps |
| **docdoc** | Automated documentation for Dataform pipelines |
| **git-helper** | Git workflow / branches / merge requests support |
| **reflect** | Session analysis and skill improvement |
| **sql-boost** | SQL query optimization for BigQuery |

## Usage

### Skills

Skills are automatically activated by your AI Coding Assistant based on the conversation context. You can also invoke them explicitly:

```
Use the dataformer skill to create a pipeline...

/dataformer create the pipeline from query.sql 
```

### Agents

Agents are called through Agent tool:

```python
Agent(
    subagent_type="pipeliner",
    prompt="Transform this query into a Dataform pipeline: SELECT ..."
)
```

---

## Pipeliner - Dataform Pipeline Orchestrator

The **pipeliner** is an orchestrating agent that coordinates specialized subagents to transform a SQL query into a complete Dataform pipeline.

### How It Works

The pipeliner operates in 4 phases:

```
┌───────────────────────────────────────────────────────────────────┐
│                     PHASE 1: Discovery (Planning)                 │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │ 1. Loads the dataformer skill                                │ │
│  │ 2. Explores codebase to identify patterns                    │ │
│  │ 3. Analyzes the provided SQL query                           │ │
│  │ 4. Decomposes into layers (sources → staging → core → marts) │ │
│  │ 5. Generates a detailed plan (PIPELINE_PLAN.md)              │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                             ↓                                     │
│                    Presentation + User Approval                   │
└───────────────────────────────────────────────────────────────────┘
                                   ↓
┌───────────────────────────────────────────────────────────────────┐
│                  PHASE 2: Implementation (Layer by Layer)         │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │ For each step of the approved plan:                          │ │
│  │   1. Launches layer-builder with specific instructions       │ │
│  │   2. Loads the dataformer skill                              │ │
│  │   3. Implements the .sqlx file following patterns            │ │
│  │   4. Confirms creation before the next step                  │ │
│  └──────────────────────────────────────────────────────────────┘ │
│                          ↓                                        │
│  Mandatory order: sources → staging → core → marts → assertions  │
└───────────────────────────────────────────────────────────────────┘
                                   ↓
┌───────────────────────────────────────────────────────────────────┐
│              PHASE 3: Review Loop (Validation)                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │ LOOP until 100% compliance:                                  │ │
│  │   1. Launches 2nd-view with all created files                │ │
│  │   2. Loads the dataformer skill                              │ │
│  │   3. Compares against original plan and codebase patterns    │ │
│  │   4. Generates a compliance checklist                        │ │
│  │   5. IF ❌: layer-builder fixes → repeat                     │ │
│  │   6. IF ✅: proceed to Phase 4                               │ │
│  └──────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────┘
                                   ↓
┌───────────────────────────────────────────────────────────────────┐
│              PHASE 4: Documentation (Delivery)                    │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │ 1. Launches delivery with file list                          │ │
│  │ 2. Loads the docdoc skill                                    │ │
│  │ 3. Extracts metadata from .sqlx files                        │ │
│  │ 4. Generates pipeline README (with Mermaid diagram)          │ │
│  │ 5. Updates the project's root README                         │ │
│  └──────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────┘
```

### Pipeliner Subagents

| Subagent | Role | Color/Description |
|----------|------|-------------------|
| **discovery** | Architect & Analyst | Green - Analyzes query and codebase, creates detailed plan |
| **layer-builder** | Builder | Orange - Implements .sqlx files following the plan |
| **2nd-view** | Quality Reviewer | Yellow - Validates compliance with plan and patterns |
| **delivery** | Documenter | Purple - Generates READMEs and diagrams |

### Usage Example

```
User: Transform this query into a Dataform pipeline:

SELECT 
    o.order_id,
    c.customer_id,
    o.order_date,
    o.amount
FROM raw.orders o
LEFT JOIN raw.customers c ON o.customer_id = c.customer_id
WHERE o.order_date >= '2024-01-01'

Pipeliner:
1. 🔍 Analyzes codebase → identifies naming, tags, and partitioning patterns
2. 📋 Creates plan: sources → staging → core → marts
3. ✋ User approves the plan
4. 🔨 Implements each layer following identified patterns
5. 🔄 Reviews code in a loop until 100% compliance
6. 📚 Generates documentation with lineage diagram

Result: Complete pipeline with .sqlx files, README, and execution diagram
```

## Contributing

To add new skills or agents:

1. Create the skill directory at `skills/skill-name/`
2. Create the `SKILL.md` file with the appropriate frontmatter
3. Add references in `references/` if needed
4. For agents, create the `agent-name.md` file in `agents/`
5. Open a Merge Request
