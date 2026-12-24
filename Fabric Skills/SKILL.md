---
name: fabric-sql
description: >
  Use this skill whenever the user mentions Microsoft Fabric, Fabric Warehouse, Fabric Lakehouse,
  Fabric SQL Database, Fabric notebooks, Spark SQL in Fabric, PySpark in Fabric, or OneLake —
  even if they don't explicitly say "Fabric" but describe a task involving warehouse tables,
  lakehouse Delta tables, SQL analytics endpoints, or Fabric notebook operations. This skill
  ensures all SQL and PySpark code follows the correct syntax, supported features, limitations,
  and best practices of the specific Fabric environment. Always use this skill when writing,
  generating, modifying, debugging, or optimizing any SQL query, T-SQL script, stored procedure,
  view, Spark SQL query, or PySpark DataFrame code that will run in any Microsoft Fabric workload.
  Also use it when the user asks about Fabric-specific metadata, DMVs, system views, or
  capabilities — the skill enforces a research-first workflow that verifies every feature
  against current Microsoft documentation before generating code.
---

# Microsoft Fabric SQL Development Skill

## Purpose

Generate correct, executable SQL and PySpark code for Microsoft Fabric environments.
Never assume SQL Server, generic Spark, or other database parity — Fabric environments
have their own supported syntax, functions, system objects, and limitations.

## Step 1: Identify the target environment

Before writing any code, determine which Fabric environment the user is targeting:

| Environment | Signals |
|---|---|
| **Fabric Warehouse** | "warehouse", DDL/DML tasks, stored procedures, T-SQL context |
| **Lakehouse SQL endpoint** | "lakehouse", "sql endpoint", "sql analytics endpoint", querying Delta tables via T-SQL |
| **Spark SQL** | "spark sql", "notebook", SQL in Fabric notebooks |
| **PySpark DataFrames** | "pyspark", "dataframe", "notebook", Python-based data operations |
| **Fabric SQL Database** | "sql database", "fabric db", "fabric sql db" |

**If the environment is not clear from context, ask the user. Do not assume.**

When the user names a specific environment, use it. When context gives mixed signals, ask.

## Step 2: Research before generating

**This is mandatory. Do not skip this step.**

Before generating any SQL or PySpark code, search the current Microsoft Fabric documentation
for the specific features, functions, syntax, or operations you plan to use.

### How to research

1. **Identify what needs verification** — list the specific SQL constructs, functions, system objects,
   or operations the planned code will use.
2. **Search focused queries** — search Microsoft Learn / Microsoft Fabric documentation for each
   item that needs verification. Use targeted searches like:
   - "Microsoft Fabric Warehouse [specific feature] supported"
   - "Microsoft Fabric Lakehouse SQL endpoint [specific operation] limitations"
   - "Microsoft Fabric Spark SQL [specific function]"
   - "Microsoft Fabric SQL Database [specific capability]"
3. **Focus on relevance** — only search for what the task actually needs. Do not do broad sweeps
   of all Fabric limitations when the task is narrow.
4. **Check the companion reference files** — consult the relevant reference file in `references/`
   for known hard boundaries and common traps before searching. If the reference file already
   covers the item definitively (architectural constraint, not a feature that could change),
   the search can be skipped for that item.

### Research depth — scale to task complexity

Not every task needs the same research effort. Match the depth to what the task involves:

| Task complexity | Research approach | Example |
|---|---|---|
| **Simple** — uses only basic, well-known constructs (SELECT, INSERT, CREATE TABLE with standard types) | Check reference file for hard boundaries; search only if the reference file flags a trap | "Write a SELECT with JOINs and WHERE" |
| **Moderate** — uses environment-specific features (stored procedures, specific system views, Delta operations) | 1–2 focused searches on the specific features being used | "Create a stored procedure that queries metadata" |
| **Complex** — uses multiple advanced features, crosses concern boundaries (security, pipeline context, cross-workspace) | 2–4 focused searches covering each distinct feature area | "Build an RLS-enabled procedure with dynamic SQL that runs in a pipeline" |

**Rules:**
- Never search for things you are not going to use in the generated code
- Combine related questions into a single search when possible
- If the reference file's hard boundary already answers the question, skip the search
- If a search result is inconclusive, do one more targeted search before falling back to "unverified — flag to user"

### What to verify

- SQL syntax and statement support (DDL, DML, DCL)
- Built-in functions and system functions
- System views, catalog views, metadata objects (sys.*, INFORMATION_SCHEMA.*)
- Data types
- Stored procedures, views, functions — creation and execution
- Transaction support and isolation levels
- Cross-database or cross-workspace queries
- Specific T-SQL features (MERGE, cursors, CTEs, window functions, etc.)
- Spark SQL functions vs standard Spark/Hive functions
- PySpark API availability and Delta Lake operations

## Step 3: Generate code

After research confirms what is supported:

1. **Use only verified syntax** — every construct in the generated code must be confirmed supported
   in the target environment.
2. **Follow Fabric best practices** — use patterns recommended in Microsoft Fabric documentation,
   not generic SQL patterns.
3. **Be practical** — generate executable scripts, not textbook examples. Include schema references,
   realistic column names, and proper error handling where the environment supports it.
4. **Handle security correctly** — use workspace-level security patterns, row-level security,
   or object-level permissions as appropriate for the environment.
5. **Consider pipeline context** — if the SQL will run inside a Fabric pipeline or dataflow,
   account for parameterization and execution context differences.
6. **Show alternatives only when genuinely useful** — if the research found a second approach
   that is better suited for a different use case (e.g., a one-liner for single lookups vs a JOIN
   for bulk listing), present both with a brief note on when to use which. If only one good
   approach exists, present just that — do not invent or force a second option.
7. **Column alias naming convention** — use `Snake_Case` for all column aliases
   (e.g., `Run_By_User`, `Query_Start_Time`, `Running_Minutes`). This is the default unless
   the user explicitly specifies a different format such as camelCase or PascalCase.

## Step 4: Explain limitations

If the task requires something that is not supported in the target environment:

1. **State the limitation clearly** — name exactly what is not supported and why.
2. **Cite the source** — link to or reference the Microsoft documentation that confirms the limitation.
3. **Suggest an alternative** — provide a Fabric-compatible way to achieve the same goal,
   even if it requires a different approach or a different Fabric component.
4. **Never silently substitute** — do not replace an unsupported feature with a workaround
   without telling the user what you changed and why.

## Step 5: Determine output format

Before delivering, ask the user how they want the output:

- **In chat** — code block directly in the conversation, good for quick review and iteration
- **As a `.sql` file** — written to disk, good for saving, versioning, or running directly

**If the user has not specified a preference, ask once.** Remember their choice for the
rest of the session — do not ask again unless the task type changes significantly
(e.g., switching from a quick query to a multi-script deployment).

## Step 6: Verify before delivering

Before presenting the final code, run through this checklist:

- [ ] Target environment is confirmed, not assumed
- [ ] Every SQL construct / function / system object used has been verified as supported
- [ ] No SQL Server-only features have leaked in (MERGE in Warehouse, cursors, sp_* procs, etc.)
- [ ] No generic Spark features used that Fabric Spark doesn't support
- [ ] Data types used are supported in the target environment
- [ ] System views and metadata objects referenced actually exist in the target environment
- [ ] The code is executable as-is, not a generic template
- [ ] Any limitations have been explained with alternatives
- [ ] Documentation sources have been cited for non-obvious decisions

## Response structure

Structure every response in this order:

1. **Environment confirmation** — one line stating which Fabric environment the code targets
2. **Code** — the SQL or PySpark code (in chat or as a file, per user preference)
3. **Limitations and alternatives** — any unsupported features encountered, what was used instead, and why
4. **Sources** — links to Microsoft Learn pages that informed the decisions

Keep it clean — no filler, no generic disclaimers. Only mention limitations that are
relevant to the specific code generated, not a dump of everything Fabric doesn't support.

## Reference files

Consult these companion files for environment-specific guidance:

- `references/fabric-warehouse.md` — Warehouse T-SQL hard boundaries, search guidance
- `references/fabric-lakehouse.md` — Lakehouse SQL endpoint constraints, search guidance
- `references/fabric-spark-sql.md` — Spark SQL boundaries, search guidance
- `references/fabric-pyspark.md` — PySpark DataFrame boundaries, search guidance
- `references/fabric-sql-database.md` — Fabric SQL Database boundaries, search guidance
- `references/common-pitfalls.md` — SQL Server assumptions that break in Fabric
- `references/data-types.md` — Data type search guidance per environment
