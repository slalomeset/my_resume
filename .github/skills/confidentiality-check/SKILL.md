---
name: confidentiality-check
description: Scan a resume, letter, or draft text for internal or confidential details and propose generalized rewrites.
---

# Confidentiality Check

## Inputs

- A file (`.tex`, `.md`) or pasted text. Defaults to the short resume.

## Flag

- Internal project, product, tool, repository, or team code names.
- Release counts, version numbers, silicon revision names, part numbers.
- Internal metrics, test results, yields, ratios, or percentages.
- Specific defect root causes, register/address details, partner or customer names.
- Unreleased features, schedules, or milestone names.
- Internal jargon that an outside recruiter would not understand.

Do not flag public technology names, standards, or public tools listed as
acceptable in `.github/copilot-instructions.md`.

## Workflow

1. Read the target text.
2. Optionally cross-check against `~/work/week_status` to spot phrases copied
   from internal notes.
3. Classify each finding: **Remove** (confidential) or **Generalize** (too specific).
4. Propose a capability-level rewrite that keeps the skill demonstrated.
5. Edit only if the user asks; then run `build-check`.

## Output

| Location | Text | Risk | Proposed rewrite |
|---|---|---|---|

End with a one-line verdict: **Clear** or **Needs changes**.
