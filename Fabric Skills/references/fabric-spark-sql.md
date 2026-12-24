# Fabric Spark SQL — Reference

## What it is

Spark SQL in Fabric runs inside Fabric notebooks using the Apache Spark engine.
It supports standard Spark SQL syntax with Delta Lake extensions, but it is NOT T-SQL
and it is NOT identical to open-source Spark SQL — Fabric may have specific version
pinning, additional functions, or restrictions.

## Hard boundaries (architectural — unlikely to change)

- Runs inside Fabric notebooks — cannot be executed from Warehouse or SQL endpoint
- Uses Delta Lake as the default table format
- No T-SQL syntax — this is Spark SQL, a different dialect
- No stored procedures in the T-SQL sense — use notebook cells or functions
- Session-scoped — temporary views and variables exist within the notebook session
- Spark runtime version is managed by Fabric — search for current Spark version

## Common traps

Before generating Spark SQL code, verify these if the task involves them:

- **T-SQL syntax leaking in** — no `TOP`, no `ISNULL()` (use `COALESCE` or `IFNULL`),
  no square bracket identifiers (use backticks), no `GETDATE()` (use `current_timestamp()`)
- **Delta-specific DDL** — search "Fabric Spark SQL CREATE TABLE Delta" for correct syntax
- **MERGE INTO** — supported on Delta tables but syntax differs from T-SQL MERGE;
  search "Fabric Spark SQL MERGE INTO Delta"
- **Schema evolution** — search "Fabric Delta table schema evolution" for ALTER TABLE support
- **Managed vs external tables** — search "Fabric Spark managed external tables"
- **Hive metastore functions** — some Hive UDFs may or may not be available;
  search "Fabric Spark SQL built-in functions"
- **VACUUM and OPTIMIZE** — Delta maintenance commands; search "Fabric Delta VACUUM OPTIMIZE"
- **Time travel** — search "Fabric Delta time travel" for query syntax

## Syntax reminders

These are Spark SQL conventions, not Fabric-specific, but Claude often mixes T-SQL in:

- String concatenation: `CONCAT()` or `||`, not `+`
- Null check: `COALESCE()`, `IFNULL()`, `ISNULL` (Spark version), not T-SQL `ISNULL()`
- Date functions: `current_date()`, `current_timestamp()`, `date_add()`, `datediff()` —
  verify exact signatures against Spark SQL docs
- Identifier quoting: backticks `` ` ``, not square brackets `[]`
- LIMIT, not TOP
- Boolean: `TRUE`/`FALSE`, not `1`/`0` in boolean contexts

## Search guidance

For any Spark SQL task in Fabric, search:
- `site:learn.microsoft.com fabric spark sql [feature name]`
- `site:learn.microsoft.com fabric notebook [operation]`
- For Delta-specific: `site:learn.microsoft.com fabric delta [operation]`

## Key doc entry points

- Spark overview in Fabric: https://learn.microsoft.com/fabric/data-engineering/spark-compute
- Fabric notebooks: https://learn.microsoft.com/fabric/data-engineering/how-to-use-notebook
- Delta Lake in Fabric: https://learn.microsoft.com/fabric/data-engineering/lakehouse-and-delta-tables
- Spark runtime versions: https://learn.microsoft.com/fabric/data-engineering/runtime
