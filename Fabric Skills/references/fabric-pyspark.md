# Fabric PySpark DataFrames — Reference

## What it is

PySpark in Fabric runs inside Fabric notebooks using the Apache Spark Python API.
It provides DataFrame operations, Delta Lake integration, and access to Fabric-specific
APIs. It is NOT identical to open-source PySpark — Fabric may have version-specific
behavior, additional libraries, or restrictions.

## Hard boundaries (architectural — unlikely to change)

- Runs inside Fabric notebooks — not available from Warehouse or SQL endpoint
- Spark session is pre-configured by Fabric — do not create a new SparkSession manually
- Delta Lake is the default table format for read/write
- Fabric manages the Spark runtime version — libraries and APIs depend on the pinned version
- No direct access to the underlying file system in the same way as open-source Spark
  (Fabric uses OneLake paths)

## Common traps

Before generating PySpark code, verify these if the task involves them:

- **SparkSession creation** — in Fabric notebooks, `spark` is pre-initialized;
  search "Fabric notebook SparkSession" to confirm current behavior
- **File paths** — Fabric uses OneLake paths, not HDFS or local paths;
  search "Fabric notebook read write OneLake paths"
- **Library availability** — not all PyPI packages are pre-installed;
  search "Fabric Spark library management" for how to add packages
- **Delta Lake API version** — Delta operations (merge, optimize, vacuum) depend on the
  Delta Lake version bundled with Fabric's Spark runtime; search "Fabric Spark runtime version"
- **UDFs** — search "Fabric PySpark UDF support" for any restrictions
- **Pandas API on Spark** — search "Fabric PySpark pandas API" for availability
- **mssparkutils** — Fabric-specific utility library; search "Fabric mssparkutils" for
  available methods (file operations, notebook orchestration, credentials)
- **Semantic link** — Fabric-specific library for Power BI integration;
  search "Fabric sempy semantic link"

## OneLake paths

Fabric uses specific path patterns for reading and writing data:

- Tables path pattern — search "Fabric notebook tables path" for current format
- Files path pattern — search "Fabric notebook files path" for current format
- Shortcut paths — search "Fabric OneLake shortcuts" for cross-workspace access
- Do NOT use `hdfs://`, `s3://`, `abfss://` patterns from generic Spark tutorials
  without verifying they work in Fabric

## Delta Lake operations

These are common but verify syntax against the Fabric-bundled version:

- **Read Delta table** — `spark.read.format("delta")` or `spark.table("tablename")`
- **Write Delta table** — `.write.format("delta").saveAsTable()` or `.write.format("delta").save()`
- **DeltaTable API** — `from delta.tables import DeltaTable`; search "Fabric DeltaTable merge"
- **MERGE** — DeltaTable merge builder; verify syntax for Fabric's Delta version
- **OPTIMIZE / VACUUM** — search "Fabric Delta optimize vacuum PySpark"
- **Schema evolution** — `mergeSchema` option; search "Fabric Delta schema evolution"
- **Time travel** — version-based reads; search "Fabric Delta time travel PySpark"

## Search guidance

For any PySpark task in Fabric, search:
- `site:learn.microsoft.com fabric pyspark [operation]`
- `site:learn.microsoft.com fabric notebook python [operation]`
- `site:learn.microsoft.com fabric delta [operation] python`

## Key doc entry points

- Fabric notebooks: https://learn.microsoft.com/fabric/data-engineering/how-to-use-notebook
- Spark runtime: https://learn.microsoft.com/fabric/data-engineering/runtime
- Library management: https://learn.microsoft.com/fabric/data-engineering/library-management
- Delta Lake: https://learn.microsoft.com/fabric/data-engineering/lakehouse-and-delta-tables
- mssparkutils: https://learn.microsoft.com/fabric/data-engineering/microsoft-spark-utilities
