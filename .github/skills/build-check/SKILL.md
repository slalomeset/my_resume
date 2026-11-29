---
name: build-check
description: Build a resume or cover letter with latexmk and verify errors, warnings, page count, and searchable text.
---

# Build Check

## Inputs

- Target: `short`, `detailed`, or an application file (`resume.tex`, `letter.tex`).

## Workflow

1. Build with the command for the target from `.github/copilot-instructions.md`.
2. Inspect the `.log`:
   - errors (`^!`) — fix the source and rebuild;
   - new overfull/underfull boxes, undefined references, missing files.
3. Check page count with `pdfinfo`:
   - short resume: 2 pages;
   - cover letter: 1 page;
   - detailed and tailored resumes: report the count.
4. Check `pdftotext -layout` output: text is searchable, headings are
   readable, and no bullet spills onto its own page.
5. Confirm that only intended generated files changed (`git status --short`).

## Output

| Target | Result | Pages | New warnings |
|---|---|---|---|

Never report success after a failed build.
