# Data Types — Search Guidance Per Environment

## Purpose

Data type support varies across Fabric environments. Never assume a SQL Server data type
works in Fabric. This file provides search guidance, not an exhaustive type list.

## Why this matters

- Some SQL Server types don't exist in Fabric Warehouse (e.g., certain legacy types)
- Spark SQL and PySpark use different type systems entirely
- Fabric SQL Database may support more types than Warehouse but still not all SQL Server types
- Implicit conversions may behave differently

## Fabric Warehouse data types

Before using any data type in Warehouse DDL, search:
- `site:learn.microsoft.com fabric warehouse data types`

Common type traps:
- **`money` / `smallmoney`** — search for support
- **`sql_variant`** — search for support
- **`xml`** — search for support
- **`geography` / `geometry`** — search for support
- **`hierarchyid`** — search for support
- **`image` / `text` / `ntext`** — legacy types, search for support
- **`timestamp` / `rowversion`** — search for support
- **`datetimeoffset`** — search for support
- **Max-length types** (`varchar(max)`, `nvarchar(max)`, `varbinary(max)`) — search for support and limits

## Lakehouse SQL endpoint data types

The SQL endpoint exposes Delta table types as T-SQL types. The mapping is automatic:
- Search "Fabric Lakehouse SQL endpoint data type mapping" for how Delta types
  appear as T-SQL types
- Some Delta types may not map cleanly to T-SQL equivalents

## Spark SQL / PySpark data types

Spark uses its own type system. Never use T-SQL type names in Spark SQL.

| T-SQL type | Spark SQL equivalent | Notes |
|---|---|---|
| `int` | `INT` or `INTEGER` | Same name, different engine |
| `bigint` | `BIGINT` or `LONG` | Verify |
| `varchar(n)` | `STRING` | Spark has no length-limited strings |
| `decimal(p,s)` | `DECIMAL(p,s)` | Same syntax |
| `datetime` | `TIMESTAMP` | Different precision/behavior |
| `date` | `DATE` | Similar |
| `bit` | `BOOLEAN` | Different semantics |
| `float` | `DOUBLE` or `FLOAT` | Verify precision |
| `varbinary` | `BINARY` | Verify |

For PySpark types, use `pyspark.sql.types`:
- `IntegerType()`, `StringType()`, `DoubleType()`, etc.
- Search "Spark SQL data types" for the full list

## Fabric SQL Database data types

Expected to support most Azure SQL Database types, but verify:
- Search `site:learn.microsoft.com fabric sql database data types`
- Check for any types excluded from the Fabric version

## General rule

**Always search for data type support before using any type that is not one of the
universally safe basics** (`int`, `bigint`, `varchar`, `nvarchar`, `decimal`, `date`, `datetime`).
Even for these, verify length limits and precision behavior in the target environment.
