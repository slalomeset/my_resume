---
name: cv-edit
description: Apply surgical, fact-grounded edits to a canonical LaTeX resume and rebuild it.
---

# CV Edit

## Inputs

- Resume version: `short` or `detailed` (ask if not given).
- The requested change, or approved suggestions from `cv-review`.

## Workflow

1. Read the relevant section of the selected source.
2. Make surgical edits only; do not rewrite unrelated sections or remove
   content unless asked.
3. Keep tense conventions, macros, and escaping from
   `.github/copilot-instructions.md`.
4. If any text comes from weekly notes, run `confidentiality-check` on it.
5. Run `build-check` for the edited version.
6. If the short resume exceeds 2 pages, shorten the bullets that wrap and rebuild.

## Output

1. **Changes made** — before/after for each bullet
2. **Build status** — result, page count, new warnings
3. **Remaining decisions**
