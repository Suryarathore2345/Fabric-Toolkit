# Common Pitfalls — SQL Server Assumptions That Break in Fabric

## Purpose

This file lists the most frequent mistakes Claude makes when generating SQL for Fabric:
assuming SQL Server features exist. Check this list as a quick filter before the
documentation research step.

## SQL Server features to never assume in Fabric

### System objects that often don't exist

| SQL Server object | What to do |
|---|---|
| `sp_help`, `sp_helptext`, `sp_helpindex` | Search for availability in the target environment |
| `sp_who`, `sp_who2` | Not available; search for Fabric session/connection monitoring |
| `sp_columns`, `sp_tables` | Search; use `INFORMATION_SCHEMA` equivalents if available |
| `sp_executesql` | Search for dynamic SQL support in the target environment |
| `xp_cmdshell`, `xp_*` extended procedures | Not available in any Fabric environment |
| `sys.dm_exec_*` DMVs | Search for DMV availability per environment |
| `sys.dm_os_*` DMVs | Not available — Fabric is managed, no OS-level access |
| `DBCC` commands | Search per command per environment |
| `@@SERVERNAME`, `@@VERSION` | Search for availability per environment |
| `master`, `msdb`, `tempdb` system databases | Search for system database access per environment |

### Syntax patterns that may not work

| Pattern | Risk | What to do |
|---|---|---|
| `SELECT INTO #temp` | Temp tables may not be supported | Search per environment |
| `DECLARE @var TABLE(...)` | Table variables may not be supported | Search per environment |
| `MERGE ... WHEN MATCHED` | MERGE has varying support across Fabric | Search per environment |
| `CURSOR ... FETCH NEXT` | Cursors may not be supported | Search per environment |
| `BEGIN TRY ... END CATCH` | Error handling support varies | Search per environment |
| `EXEC sp_executesql` | Dynamic SQL support varies | Search per environment |
| `CREATE TRIGGER` | Triggers may not be supported | Search per environment |
| `CREATE FUNCTION` | UDF support varies | Search per environment |
| `USE [database]` | Database switching may not work | Search per environment |
| `CROSS APPLY` / `OUTER APPLY` | May not be supported everywhere | Search per environment |
| `OUTPUT` clause on DML | May not be supported | Search per environment |

### Features that never work in Fabric (any environment)

- SQL Server Agent jobs
- Linked servers (traditional `sp_addlinkedserver`)
- xp_cmdshell or any extended stored procedure
- Direct file system access via T-SQL
- SQL Server Profiler / SQL Trace
- Database mail (`sp_send_dbmail`)
- Server-level logins and configuration
- Replication (transactional, merge, snapshot)

## Cross-environment confusion

A common mistake is using the right syntax for the wrong Fabric environment:

| Mistake | Why it fails |
|---|---|
| DML on Lakehouse SQL endpoint | SQL endpoint is read-only |
| T-SQL in Spark notebook | Spark uses Spark SQL, not T-SQL |
| `spark.table()` in Warehouse | Warehouse uses T-SQL, not PySpark |
| Stored procedures on Lakehouse | SQL endpoint doesn't support them |
| Assuming Warehouse = SQL Database | Different engines, different T-SQL surface |

## Security patterns

Do not use SQL Server security patterns without verification:

- `CREATE LOGIN` / `CREATE USER` — search "Fabric [environment] user management"
- `GRANT` / `DENY` / `REVOKE` — search for permission model per environment
- Row-level security (RLS) — search "Fabric [environment] row level security"
- Dynamic data masking — search "Fabric [environment] data masking"
- `EXECUTE AS` — search per environment

Fabric security is primarily managed at the workspace level through Fabric's
own permission model, not through traditional SQL Server security.

## Pipeline and dataflow context

When SQL runs inside a Fabric pipeline or dataflow:

- Parameters may be passed differently than in SQL Server jobs
- Connection context and authentication may differ
- Search "Fabric pipeline SQL activity parameters" for parameterization syntax
- Search "Fabric dataflow SQL" for supported SQL within dataflows
