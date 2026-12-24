# Microsoft Fabric SQL Development Skill

## What this skill does

Ensures Claude generates correct, executable SQL and PySpark code for Microsoft Fabric
environments by enforcing a research-first workflow and preventing SQL Server assumptions.

## Problem it solves

Claude often generates SQL using generic SQL Server or Spark capabilities that are not
supported in Microsoft Fabric. It assumes system tables, metadata objects, functions, and
syntax exist when they don't. This skill fixes that by:

1. Requiring environment identification before writing any code
2. Mandating documentation research for every feature used
3. Providing quick-reference files for known hard boundaries and common traps
4. Enforcing a verification checklist before delivering code

## Supported environments

- **Fabric Warehouse** — T-SQL DDL, DML, stored procedures, views
- **Lakehouse SQL endpoint** — Read-only T-SQL queries over Delta tables
- **Spark SQL** — Spark SQL in Fabric notebooks
- **PySpark DataFrames** — PySpark operations in Fabric notebooks
- **Fabric SQL Database** — T-SQL with broader SQL surface area

## File structure

```
fabric-sql/
├── fabric-sql.md              ← Main skill file (attach this to Claude)
├── references/
│   ├── fabric-warehouse.md    ← Warehouse search guidance and hard boundaries
│   ├── fabric-lakehouse.md    ← Lakehouse SQL endpoint constraints
│   ├── fabric-spark-sql.md    ← Spark SQL boundaries and syntax reminders
│   ├── fabric-pyspark.md      ← PySpark DataFrame guidance and OneLake paths
│   ├── fabric-sql-database.md ← Fabric SQL Database boundaries
│   ├── common-pitfalls.md     ← SQL Server assumptions that break in Fabric
│   └── data-types.md          ← Data type search guidance per environment
└── README.md                  ← This file
```

## How to use

1. Attach `fabric-sql.md` as a skill to your Claude session
2. The reference files in `references/` are consulted by the skill automatically
3. Ask Claude any Fabric SQL task — it will follow the research-first workflow

## Maintenance

The reference files contain search guidance and architectural constraints, not
exhaustive feature lists. They rarely need updating. If Microsoft changes the
fundamental architecture of a Fabric environment (e.g., Lakehouse SQL endpoint
becomes writable), update the relevant reference file's hard boundaries section.
