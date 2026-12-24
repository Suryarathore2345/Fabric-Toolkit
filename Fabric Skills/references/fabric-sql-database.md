# Fabric SQL Database — Reference

## What it is

Fabric SQL Database is a newer Fabric workload that provides an operational SQL database
experience within Fabric. It offers a broader T-SQL surface area than Fabric Warehouse,
closer to Azure SQL Database, but it is still NOT full SQL Server.

## Hard boundaries (architectural — unlikely to change)

- Managed service — no access to server-level configuration
- No SQL Server Agent — use Fabric pipelines or other scheduling mechanisms
- No linked servers in the traditional SQL Server sense
- Fabric-managed storage — no filegroups or manual file management
- Part of Fabric's unified platform — integrated with OneLake and other Fabric workloads

## Common traps

Because this environment is closer to full SQL Server, Claude is more likely to
assume everything works. Verify these before using:

- **CLR integration** — search "Fabric SQL Database CLR support"
- **Service Broker** — search "Fabric SQL Database Service Broker"
- **Cross-database queries** — search "Fabric SQL Database cross database queries"
- **Linked servers** — search "Fabric SQL Database linked servers"
- **SQL Server Agent jobs** — not available; search for scheduling alternatives
- **System stored procedures** — search "Fabric SQL Database system stored procedures"
  to verify which sp_* procedures are available
- **Extended stored procedures (xp_*)** — search "Fabric SQL Database extended procedures"
- **System databases (master, msdb, tempdb)** — search "Fabric SQL Database system databases"
- **BULK INSERT / OPENROWSET** — search "Fabric SQL Database data loading"
- **Full-text search** — search "Fabric SQL Database full text search"
- **Change Data Capture (CDC)** — search "Fabric SQL Database CDC"
- **Temporal tables** — search "Fabric SQL Database temporal tables"
- **Graph tables** — search "Fabric SQL Database graph"
- **In-memory OLTP** — search "Fabric SQL Database in-memory OLTP"

## What is likely supported (verify anyway)

Based on its design as a broader T-SQL engine, these are more likely to work
than in Warehouse, but still verify:

- Stored procedures, functions (scalar and table-valued)
- Triggers
- Indexes (clustered, nonclustered)
- Constraints (primary key, foreign key, unique, check, default)
- TRY...CATCH error handling
- Transactions (BEGIN TRAN, COMMIT, ROLLBACK)
- MERGE statement
- Cursors (even if discouraged)
- Sequences
- Views and indexed views
- Common sys.* catalog views

**Always verify before using.** "Likely supported" is not "confirmed supported."

## Search guidance

For any Fabric SQL Database task, search:
- `site:learn.microsoft.com fabric sql database [feature name]`
- Note: this is a newer workload, so documentation may be less comprehensive;
  also search for Azure SQL Database equivalents and check if Fabric's version matches

## Key doc entry points

- Fabric SQL Database overview: https://learn.microsoft.com/fabric/database/sql/overview
- Features comparison: https://learn.microsoft.com/fabric/database/sql/features
- Limitations: https://learn.microsoft.com/fabric/database/sql/limitations
