# Figure Out DB Schema

> **Purpose:** Pull a full database structure.
> **Phase:** Debugging · **Function:** Development

A set of clean, copy-paste SQL queries to run directly in **Supabase (Postgres)**
to extract your full database schema in a readable, audit-friendly way.

---

## Option 1 — Full schema overview (tables, columns, types, constraints)

**Best default.** This is what you want 90% of the time.

```sql
SELECT
    table_schema,
    table_name,
    column_name,
    data_type,
    is_nullable,
    column_default
FROM information_schema.columns
WHERE table_schema NOT IN ('pg_catalog', 'information_schema')
ORDER BY table_schema, table_name, ordinal_position;
```

Returns: all schemas, all tables, column names, data types, nullability, defaults.

## Option 2 — Tables + primary keys + foreign keys

Use this if you're documenting relationships (great for ERDs, AI context, audits).

```sql
SELECT
    tc.table_schema,
    tc.table_name,
    kcu.column_name,
    tc.constraint_type,
    ccu.table_name AS foreign_table,
    ccu.column_name AS foreign_column
FROM information_schema.table_constraints tc
LEFT JOIN information_schema.key_column_usage kcu
    ON tc.constraint_name = kcu.constraint_name
    AND tc.table_schema = kcu.table_schema
LEFT JOIN information_schema.constraint_column_usage ccu
    ON ccu.constraint_name = tc.constraint_name
WHERE tc.table_schema NOT IN ('pg_catalog', 'information_schema')
ORDER BY tc.table_schema, tc.table_name;
```

## Option 3 — One-row-per-table summary (fast scan)

Great for LLM context or high-level review.

```sql
SELECT
    table_schema,
    table_name,
    COUNT(*) AS column_count
FROM information_schema.columns
WHERE table_schema NOT IN ('pg_catalog', 'information_schema')
GROUP BY table_schema, table_name
ORDER BY table_schema, table_name;
```

## Option 4 — JSON schema export (LLM-ready) 🔥

Highly recommended if you're feeding this into GPT, Claude, Retool, or docs.

```sql
SELECT
    table_schema,
    table_name,
    json_agg(
        json_build_object(
            'column', column_name,
            'type', data_type,
            'nullable', is_nullable,
            'default', column_default
        )
        ORDER BY ordinal_position
    ) AS columns
FROM information_schema.columns
WHERE table_schema NOT IN ('pg_catalog', 'information_schema')
GROUP BY table_schema, table_name
ORDER BY table_schema, table_name;
```

---

## Notes for Supabase

- Run in the **SQL Editor**
- Works on **Postgres 13+**
- Includes `public`, `auth`, and custom schemas
- Safe, read-only queries

## Pro tip — follow-up asks

After running these, you can ask the AI to:
- Convert the output into **DBML** (dbdiagram.io)
- Generate an **ERD**
- Turn it into a **prompt-optimized schema context** for your AI agents
- Auto-label **PII / HIPAA-sensitive columns** for compliance mapping
