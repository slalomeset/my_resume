---
name: status-mine
description: Extract resume-worthy, non-confidential achievements from weekly status notes in ~/work/week_status.
---

# Status Mine

Turn raw weekly notes into candidate resume bullets. Propose only; do not edit
the resume (use `cv-edit` after approval).

## Inputs

- Period (e.g. `W30-W48`, or all notes by default).
- Optional target resume version or role focus.

## Workflow

1. Read `~/work/week_status/2026-W*.txt` for the requested period.
2. Group recurring work into themes (ownership, delivery, debugging, tooling,
   coordination); ignore routine or one-off tasks.
3. Compare with the current resume and keep only items that are new or
   materially stronger.
4. Write each candidate as a generalized capability bullet and run the
   `confidentiality-check` rules on it.
5. Keep only verifiable claims; mark any impact that needs user confirmation.

## Output

| Theme | Proposed bullet | Source weeks | Already in resume? | Confidentiality notes |
|---|---|---|---|---|

Then list questions about impact or wording the user must confirm.
