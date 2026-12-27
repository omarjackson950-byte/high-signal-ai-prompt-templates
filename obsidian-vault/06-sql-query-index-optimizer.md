---
id: lm_06_sql_optimizer
title: "SQL Query & Index Optimizer"
category: "Coding & Debugging"
tags: [sql, postgres, performance]
variables: [db, row_counts, query, explain]
favorite: false
source: PromptVault Local Starter Pack
updated: 2026-12-24
---

# SQL Query & Index Optimizer

Analyze this {{db:PostgreSQL}} query and schema for bottlenecks.

- **Table sizes / row counts:** {{row_counts:1M rows}}
- **Query:**
```sql
{{query}}
```
- **EXPLAIN ANALYZE (optional):**
{{explain:none provided}}

Provide: rewritten query, exact `CREATE INDEX` statements, and why each change reduces scan cost.
