# Fabric Lakehouse SQL Endpoint — Reference

## What it is

The Lakehouse SQL analytics endpoint provides a read-only T-SQL interface over Delta tables
stored in a Fabric Lakehouse. It is NOT a full database engine — it is a query layer.

## Hard boundaries (architectural — unlikely to change)

- **Read-only** — no INSERT, UPDATE, DELETE, or MERGE operations via the SQL endpoint
- **No DDL** — cannot CREATE, ALTER, or DROP tables through the SQL endpoint
  (tables are created via Spark notebooks, pipelines, or dataflows)
- **No stored procedures** — cannot create or execute stored procedures
- **No user-defined functions** — cannot create scalar or table-valued functions
- **No triggers** — not applicable since no DML is supported
- **No indexes** — indexing is managed by the Delta format, not user-created indexes
- **Schema is auto-generated** — reflects the Delta tables and their schema as-is
- **No transactions** — read-only, no transaction control needed or available

## What IS supported

- SELECT queries against Delta tables
- JOINs, subqueries, CTEs, window functions (verify specific ones)
- Aggregations and grouping
- Views — search "Fabric Lakehouse SQL endpoint views" to verify current support
- INFORMATION_SCHEMA queries — search to verify which views are available
- Cross-database queries within the same workspace — search to verify current support

## Common traps

- **Attempting DML** — Claude may generate INSERT/UPDATE statements; these will fail
- **Creating tables via SQL** — must be done in Spark, not SQL endpoint
- **Assuming full T-SQL** — the SQL surface is limited to read operations
- **Stored procedure patterns** — cannot wrap logic in procedures; use Spark notebooks instead
- **Temp tables** — search "Fabric Lakehouse SQL endpoint temporary tables"

## When to redirect

If the user needs write operations on Lakehouse data, redirect to:
- **Spark SQL** — for DDL and DML on Delta tables
- **PySpark DataFrames** — for programmatic data manipulation
- **Fabric pipelines** — for data loading and transformation

Always explain WHY the redirect is needed (SQL endpoint is read-only).

## Search guidance

For any Lakehouse SQL endpoint task, search:
- `site:learn.microsoft.com fabric lakehouse sql endpoint [feature name]`
- `site:learn.microsoft.com fabric lakehouse sql analytics endpoint [feature name]`

## Key doc entry points

- Lakehouse overview: https://learn.microsoft.com/fabric/data-engineering/lakehouse-overview
- SQL analytics endpoint: https://learn.microsoft.com/fabric/data-engineering/lakehouse-sql-analytics-endpoint
- Lakehouse limitations: https://learn.microsoft.com/fabric/data-engineering/lakehouse-known-issues
