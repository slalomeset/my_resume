---
name: cv-review
description: Review a canonical LaTeX resume (short or detailed) and report prioritized findings without editing.
---

# CV Review

Review only. Do not edit files; use `cv-edit` for changes.

## Inputs

- Resume version: `short` or `detailed` (ask if not given).
- Optional target role or job description.

## Workflow

1. Read the selected source and, if given, the target role.
2. Assess:
   - factual accuracy and chronology (overlaps, gaps, title consistency);
   - role relevance and ordering;
   - impact: concrete achievements vs. duty lists;
   - wording: verbs, tense, parallelism, duplication, grammar;
   - ATS readability: plain headings, searchable text, accessible links;
   - confidentiality (apply the rules in `.github/copilot-instructions.md`);
   - LaTeX stability and the 2-page limit for the short version.
3. Optionally compare against `~/work/week_status` when the user asks; propose
   only generalized, non-confidential bullets.

## Output

1. **Executive summary**
2. **Priority findings** — Critical / High / Medium / Low, each with location
3. **Suggested revisions** — exact replacement text
4. **Questions** — facts or decisions needed from the user
