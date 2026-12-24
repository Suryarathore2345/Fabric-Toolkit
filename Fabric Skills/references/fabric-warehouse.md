# Fabric Warehouse — Reference

## What it is

Fabric Warehouse uses a Synapse-based T-SQL engine. It is NOT full SQL Server.
It supports a subset of T-SQL for DDL, DML, stored procedures, views, and functions,
but many SQL Server features are absent or behave differently.

## Hard boundaries (architectural — unlikely to change)

- No SQL Server Agent or scheduled jobs — use Fabric pipelines for scheduling
- No linked servers or cross-database queries in the traditional SQL Server sense
- No BULK INSERT or OPENROWSET for file-based data loading — use COPY INTO or pipelines
- Warehouse uses a distributed query engine — some query patterns that work on single-node
  SQL Server may behave differently or fail
- No full-text search
- Storage is managed — no filegroups, no manual file management

## Common traps (SQL Server features Claude often assumes exist here)

Before generating code, verify these if the task involves them:

- **MERGE statement** — search "Fabric Warehouse MERGE support"
- **Cursors** — search "Fabric Warehouse cursor support"
- **Temporary tables (# tables)** — search "Fabric Warehouse temporary tables"
- **Table variables** — search "Fabric Warehouse table variables"
- **TRY...CATCH** — search "Fabric Warehouse error handling"
- **System stored procedures (sp_help, sp_who, sp_columns, etc.)** — search "Fabric Warehouse system stored procedures"
- **sys.* catalog views** — search "Fabric Warehouse system views" (many SQL Server sys views don't exist)
- **IDENTITY columns** — search "Fabric Warehouse IDENTITY column support"
- **Triggers** — search "Fabric Warehouse trigger support"
- **User-defined functions (scalar, table-valued)** — search "Fabric Warehouse user defined functions"
- **Cross-database queries** — search "Fabric Warehouse cross database queries"
- **Sequences** — search "Fabric Warehouse sequence support"

## Metadata access

Do not assume standard SQL Server metadata patterns work. Before using:

- `INFORMATION_SCHEMA.*` — verify which views are available
- `sys.tables`, `sys.columns`, `sys.types`, etc. — verify which catalog views exist
- `sp_help`, `sp_helptext`, `sp_columns` — verify availability
- DMVs (Dynamic Management Views) — search "Fabric Warehouse DMV support"

## Search guidance

For any Warehouse task, search:
- `site:learn.microsoft.com fabric warehouse [feature name]`
- Check under: Microsoft Fabric > Data Warehouse documentation

## Key doc entry points

- Fabric Warehouse overview: https://learn.microsoft.com/fabric/data-warehouse/
- T-SQL surface area: https://learn.microsoft.com/fabric/data-warehouse/tsql-surface-area
- Data types: https://learn.microsoft.com/fabric/data-warehouse/data-types
- Limitations: https://learn.microsoft.com/fabric/data-warehouse/limitations
