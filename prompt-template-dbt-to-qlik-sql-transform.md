# Prompt Template: dbt SQL to Qlik Cloud Script Transform

**Date:** 2026-06-16
**Author:** Tatiana Svyrydiuk — Data Engineer / EPAM
**Project:** PTVG-DWH
**Model:** Claude via DIAL
**DIAL location:** https://chat.lab.epam.com/share/R9JZw7EhKujbBt68CZYEPNucrgP8yXTzsoYSVzhQa8CQvhrtdecxody1RHorbxK3R5YD7EaemYqLCeRRJCnP3hxu1Y8qpTFzxCbSaqP86kp6Ueui5pUhYkA8rkpcjVc83Y2PCnffF2toVHrwyreUhYMhM
**Committed location:** [[Repo path]](https://github.com/tatianasvyrydiuk/AI_run_26/blob/3a76ccb792e4b65d647f624eef5d1b9a03acd110/prompt-template-dbt-to-qlik-sql-transform.md
)

---

## Purpose

Converts a dbt SQL model (including Jinja templating, `ref()`, `source()`, and CTEs) into a runnable Qlik Cloud load script, so data engineers can migrate or mirror logic between platforms without manual rewriting.

---

## Variable Placeholders

| Placeholder | Description | Example value |
|---|---|---|
| `{{dbt_sql}}` | Full dbt model SQL, including Jinja macros, `ref()` / `source()` calls, and any CTEs | See Prompt Body example |
| `{{target_table_name}}` | Name of the resulting Qlik resident table or QVD output | `Sales_Orders` |
| `{{source_connection}}` | Qlik Data Connection name that maps to the upstream data source | `Snowflake_DWH` |

---

## Output Format Instruction

Return a single fenced Qlik Cloud load script block (` ```qlik ... ``` `). Include:
1. One `//` comment line per logical section (source, joins, field renames, filters).
2. All field aliases preserving the original column names from the dbt model.
3. A `STORE` statement at the end, commented out, showing how to persist to QVD.
4. No prose before or after the code block — only the script.

---

## Prompt Body

```
You are a senior data engineer who knows both dbt (with Jinja templating) and Qlik Cloud scripting deeply.

Convert the following dbt SQL model to a valid Qlik Cloud load script.

Rules:
- Replace every `{{ ref('model_name') }}` with a Resident load from a table named exactly `model_name` (assume it is already loaded in the Qlik app).
- Replace every `{{ source('schema', 'table') }}` with a SQL SELECT from the connection `{{source_connection}}` using fully qualified `schema.table` notation.
- Convert CTEs (WITH clauses) to sequential named Resident loads in Qlik, in dependency order.
- Translate SQL aggregate functions, CASE WHEN, DATE_TRUNC, and COALESCE to their Qlik equivalents (RangeSum, If(), MonthStart(), Alt()).
- Preserve all column aliases exactly as written in the dbt model.
- Use `{{target_table_name}}` as the name of the final Qlik table.
- Do NOT use Direct Query syntax — produce a standard in-memory load.

dbt SQL model:
---
{{dbt_sql}}
---

Return only the Qlik Cloud load script, inside a fenced code block. Add a short `//` comment at the start of each logical section.
```

---

## Test Run (Author)

**Input values used:**
- `{{dbt_sql}}` =
  ```sql
  {{ config(materialized='table') }}
  WITH orders AS (
      SELECT order_id, customer_id, order_date, total_amount
      FROM {{ source('raw', 'orders') }}
      WHERE status = 'completed'
  ),
  customers AS (
      SELECT customer_id, customer_name, region
      FROM {{ ref('dim_customers') }}
  )
  SELECT
      o.order_id,
      o.order_date,
      c.customer_name,
      c.region,
      o.total_amount
  FROM orders o
  LEFT JOIN customers c ON o.customer_id = c.customer_id
  ```
- `{{target_table_name}}` = `Fact_CompletedOrders`
- `{{source_connection}}` = `Snowflake_DWH`

**Output quality:** Output was usable as-is; Qlik Resident load order and JOIN syntax were correct, minor tweak needed to date field format function.

---

## Peer Review

**Reviewer:** [Name — Role]
**Date reviewed:** YYYY-MM-DD
**Model used by reviewer:** [Model name]

**Reviewer input values used:**
- `{{dbt_sql}}` = [value reviewer used]
- `{{target_table_name}}` = [value reviewer used]
- `{{source_connection}}` = [value reviewer used]

| Review question | Reviewer answer |
|---|---|
| Could you run the template without asking the author anything? | Yes / No — [one sentence] |
| Was the output format what you expected? | Yes / No — [one sentence] |
| Would you use this template on your own work? | Yes / No — [one sentence] |
| One concrete improvement suggestion | [One sentence] |

---

## Revision History

| Version | Date | Change | Author |
|---|---|---|---|
| 1.0 | 2026-06-16 | Initial commit | Tatiana Svyrydiuk |
| 1.1 | YYYY-MM-DD | Post-review update | [Name] |
