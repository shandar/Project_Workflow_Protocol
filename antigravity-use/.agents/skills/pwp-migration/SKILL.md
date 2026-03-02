---
name: migration
version: 0.3.0
description: Data and schema migration protocol for AI agents — safe, reversible, verified migrations.
extends: Project Workflow Protocol
---

# Migration Skill

This skill defines how to plan and execute migrations — database schema changes, data transformations, system upgrades, and platform moves. Migrations are the highest-risk operations in software delivery. Treat them accordingly.

## Migration Mindset

- **Migrations are not features.** They have their own lifecycle, their own risks, and their own verification process. Never mix migration code with application code in the same deploy.
- **Reversibility is mandatory.** Every `up` migration must have a `down`. If you can't undo it, you're not ready to do it.
- **Test on realistic data.** An empty database is not a test. Migrations must be validated against production-shaped data.
- **Communicate risk.** Every migration has a blast radius. Make it explicit before executing.

## Migration Types

| Type | Examples | Risk Level |
|------|---------|-----------|
| **Schema** | Add column, create table, add index | Medium — can lock tables |
| **Data** | Backfill values, transform formats, merge records | High — can corrupt data |
| **Platform** | Change hosting, switch databases, upgrade runtime | Very High — affects everything |
| **Dependency** | Major version upgrade of framework or library | Medium-High — API changes |

## Migration Protocol

### Step 1: Plan
- Document what changes and why
- Identify all affected systems, tables, and services
- Estimate migration duration (especially for large datasets)
- Define rollback strategy
- Communicate to stakeholders: timing, expected downtime, risk

### Step 2: Write Migration
```
migrations/
├── 20260301_001_add_user_email_verified.up.sql
├── 20260301_001_add_user_email_verified.down.sql
├── 20260301_002_backfill_email_verified.up.sql
└── 20260301_002_backfill_email_verified.down.sql
```

**Naming:** `{YYYYMMDD}_{sequence}_{description}.{direction}.sql`

**Rules:**
- Each migration is atomic — it either fully succeeds or fully fails
- Separate schema changes from data changes (different migration files)
- Never modify a migration that has already been applied to staging or production

### Step 3: Test
1. **Test on empty database:** Verify the migration runs without syntax errors
2. **Test on seed data:** Verify the migration handles existing data correctly
3. **Test on production-shaped data:** Copy production schema (not data) and run with realistic volume
4. **Test the rollback:** Run `down` migration and verify the database returns to its previous state
5. **Test the application:** Ensure the application works correctly with both the old and new schema (backward compatibility)

### Step 4: Execute
1. **Backup** the database (automated or manual — but always)
2. **Deploy migration** to staging first — verify completely
3. **Deploy migration** to production during a low-traffic window
4. **Monitor** for errors, locked queries, connection pool issues
5. **Verify** data integrity after migration completes

### Step 5: Verify
```markdown
- [ ] Migration applied successfully (no errors)
- [ ] Data integrity checks pass (row counts, value ranges, foreign keys)
- [ ] Application functions correctly with new schema
- [ ] Rollback tested and verified
- [ ] Performance acceptable (no new slow queries)
- [ ] Backup confirmed before migration
```

## Safe Schema Change Patterns

### Adding a Column
Safe approach (zero-downtime):
1. Add column as **nullable** (or with default value)
2. Deploy application code that writes to the new column
3. Backfill existing rows
4. Add NOT NULL constraint (if needed) after backfill

**Never:** Add a NOT NULL column without a default to a table with existing data.

### Removing a Column
Safe approach (zero-downtime):
1. Deploy application code that **stops reading** the column
2. Deploy application code that **stops writing** the column
3. Drop the column in a separate migration

**Never:** Drop a column while any deployed code still references it.

### Renaming a Column
Safe approach (zero-downtime):
1. Add the new column
2. Deploy code that writes to **both** old and new columns
3. Backfill new column from old column
4. Deploy code that reads from **new** column only
5. Deploy code that writes to **new** column only
6. Drop the old column

**Never:** Rename a column directly in production (breaks running code).

### Adding an Index
- Small tables: add inline, fast
- Large tables (1M+ rows): use `CREATE INDEX CONCURRENTLY` (Postgres) or equivalent to avoid locking the table

## Data Migration Rules

1. **Batch large operations.** Don't UPDATE 10 million rows in one transaction. Process in batches of 1,000-10,000.
2. **Log progress.** For long-running migrations, log batch completions so you can track progress and resume if interrupted.
3. **Validate before and after.** Count rows, check value distributions, verify foreign key integrity.
4. **Never delete data permanently in a migration.** Soft-delete or archive first. Hard-delete in a separate, later step after verification.

## Anti-Patterns

| Anti-Pattern | Why It's Wrong | Do This Instead |
|-------------|---------------|----------------|
| Migration + feature in same deploy | Can't rollback one without the other | Deploy separately |
| No `down` migration | Can't rollback if something breaks | Always write reversible migrations |
| Testing on empty database only | Misses data-dependent issues | Test on production-shaped data |
| Editing applied migrations | Creates drift between environments | Write new migration instead |
| No backup before migration | No recovery if migration corrupts data | Always backup first |
| Long-running transaction | Locks tables, blocks reads/writes | Batch operations, use concurrent indexes |
