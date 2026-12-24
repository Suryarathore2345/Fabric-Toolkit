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
Fabric Skills/
├── SKILL.md                   <- Main skill file (auto-triggers in Claude)
├── Fabric Skills.skill        <- Packaged skill file (for installation and sharing)
├── references/
│   ├── fabric-warehouse.md    <- Warehouse search guidance and hard boundaries
│   ├── fabric-lakehouse.md    <- Lakehouse SQL endpoint constraints
│   ├── fabric-spark-sql.md    <- Spark SQL boundaries and syntax reminders
│   ├── fabric-pyspark.md      <- PySpark DataFrame guidance and OneLake paths
│   ├── fabric-sql-database.md <- Fabric SQL Database boundaries
│   ├── common-pitfalls.md     <- SQL Server assumptions that break in Fabric
│   └── data-types.md          <- Data type search guidance per environment
└── README.md                  <- This file
```

## Installation (for yourself)

### Option 1: Using the .skill file (Recommended)

1. Download `Fabric Skills.skill` from this repo
2. Open **Claude Desktop App** (Code tab or chat)
3. Go to your **Skills** settings (profile menu > Skills, or /skills)
4. Click **Add Skill** or drag and drop the `.skill` file
5. The skill is now installed and will auto-trigger whenever you work with Microsoft Fabric SQL

### Option 2: Claude Code CLI

1. Clone this repo or download the `Fabric Skills` folder
2. Copy it to your Claude skills directory:
   - Windows: `%APPDATA%\Claude\skills\`
   - macOS: `~/Library/Application Support/Claude/skills/`
   - Linux: `~/.config/claude/skills/`
3. The skill will be available in your next Claude Code session

### Option 3: Manual attachment

1. Open any Claude session
2. Attach `SKILL.md` as context to your conversation
3. The skill will guide Claude for that session (not persistent)

## Sharing with others

### For teammates / colleagues

**Quick share:**
- Send them the `Fabric Skills.skill` file directly — they can install it using Option 1 above

**From GitHub:**
- Share the repo link: `https://github.com/Suryarathore2345/Fabric-Toolkit`
- They navigate to `Fabric Skills/` folder and download `Fabric Skills.skill`
- Install using Option 1 above

**Organization-wide:**
- If your org uses Claude for Teams / Enterprise, an admin can add skills for the whole org
- Otherwise, share the `.skill` file via Teams, Slack, or email

### For the public / open-source community

- The skill is already public on GitHub at this repo
- Anyone can clone the repo and install the skill
- They can also just download the single `Fabric Skills.skill` file from the releases or directly from the repo

## How it works

Once installed, the skill automatically activates when you:
- Mention Microsoft Fabric, Warehouse, Lakehouse, Fabric SQL Database, or Fabric notebooks
- Ask to write, modify, debug, or optimize SQL or PySpark for Fabric
- Ask about Fabric-specific metadata, DMVs, or capabilities

The skill enforces a 6-step workflow:
1. **Identify** the target Fabric environment (asks if unclear)
2. **Research** current Microsoft documentation for the specific features needed
3. **Generate** code using only verified, supported syntax
4. **Explain** any limitations with Fabric-compatible alternatives
5. **Ask** output format preference (.sql file or in-chat)
6. **Verify** against a checklist before delivering

## Maintenance

The reference files contain search guidance and architectural constraints, not
exhaustive feature lists. They rarely need updating. If Microsoft changes the
fundamental architecture of a Fabric environment (e.g., Lakehouse SQL endpoint
becomes writable), update the relevant reference file's hard boundaries section.
