# Model Selection Note

**Date:** 2026-06-15
**Author:** Tatiana Svyrydiuk — EPAM
**Project:** Qlik Cloud data pipeline development
**Task:** Convert raw datetime strings (e.g., "2023-12-01 02:41:41.0000000 +00:00") to ISO date format ("YYYY-MM-DD") inside a Qlik Cloud loading script.
**Committed location:** https://github.com/tatianasvyrydiuk/AI_run_26/blob/50dc36d2721c1964767e39113b0ea1e733a7e069/model-selection-note.md

---

## Evaluation Criteria

| # | Criterion | Why it matters for this task |
|---|-----------|------------------------------|
| 1 | Accuracy | Qlik distinguishes between string values and typed date values; a solution that returns the wrong type silently breaks date filters and sorting. |
| 2 | Format compliance | The answer must include valid, copy-paste-ready Qlik script syntax — not generic pseudocode or scaffolding that adds noise. |
| 3 | Completeness | The task recurs in different contexts (display-only vs. date arithmetic); a complete answer covers both cases so the developer can choose. |

---

## Prompt Used

How do I transform a string like "2023-12-01 02:41:41.0000000 +00:00" into "2023-12-01" in Qlik Cloud's loading script?

---

## Output Comparison

### Model A: GPT-4.1
> To transform a string like "2023-12-01 02:41:41.0000000 +00:00" into "2023-12-01" in Qlik Cloud's loading script, you can use the left() function to extract the first 10 characters, which represent the date part.
>
> Here's how you can do it in your script:
>
> LOAD
>     left([YourDateField], 10) as FormattedDate
> FROM ...
>
> Replace [YourDateField] with the actual field name containing your date string. This will create a new field FormattedDate with the desired format "YYYY-MM-DD".
>
> Would you like help with more advanced date transformations or formatting?

### Model B: Claude Sonnet 4.6
> In Qlik's load script, use Left() to extract the first 10 characters:
>
> Date(Left(YourField, 10), 'YYYY-MM-DD') AS YourDateField
>
> Or if you want it as a proper date type for date calculations:
>
> Date#(Left(YourField, 10), 'YYYY-MM-DD') AS YourDateField
>
> Left(YourField, 10) — extracts "2023-12-01" from the string
> Date#(...) — interprets it as a date value (useful for sorting/filtering)
> Date(...) — formats a numeric date value back to the display string
> Use Date# if you need to do date arithmetic or comparisons; use Left alone if you only need the string for display.

---

## Scorecard

| Criterion | Model A score (1–3) | Model A evidence | Model B score (1–3) | Model B evidence |
|-----------|---------------------|------------------|---------------------|------------------|
| Accuracy | 2 | Returns a plain string via `left()` only; does not address Qlik's typed date distinction, which means date filters and sorts will silently fail. | 3 | Provides both `Date()` and `Date#()` and correctly explains when each applies, matching Qlik's actual data-type semantics. |
| Format compliance | 2 | Wraps code in a `LOAD...FROM` scaffold irrelevant to the question; uses the non-standard `qlik` code-block label; lowercase `left()` diverges from Qlik convention. | 3 | Minimal, copy-paste-ready snippets with no extraneous scaffold; uses standard Qlik casing (`Left`, `Date#`, `Date`). |
| Completeness | 1 | Covers string extraction only; omits the date-type conversion case entirely, leaving the developer without guidance for arithmetic or comparison use cases. | 3 | Covers both the display-string case and the typed-date case, with a clear decision rule ("use `Date#` if you need arithmetic"). |
| **Total** | **5** | | **9** | |

---

## Decision

**Selected model:** Claude Sonnet 4.6

**Rationale:** Claude Sonnet 4.6 scored 9/9 against GPT-4.1's 5/9, winning on all three criteria. The decisive gap was completeness: Sonnet's answer covered Qlik's `Date#()` typed-date conversion — a requirement that surfaces every time the field is used in a filter or calculation — while GPT-4.1 returned only a plain string and left that case unaddressed. GPT-4.1's main shortcoming for this recurring task is that its one-case answer requires a follow-up prompt on virtually every real use.

---

## Active Constraint

**What could change this decision within 30 days:**
If the project moves Qlik script generation into a context where GPT-4.1 is the only approved model (e.g., a Copilot-gated environment), the gap in completeness would need to be compensated by a more explicit prompt that forces GPT-4.1 to address both the string and typed-date cases.

---

## Revision history

| Version | Date | Change |
|---------|------|--------|
| 1.0 | 2026-06-15 | Initial commit |
