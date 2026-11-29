---
name: cover-letter
description: Write a fact-grounded one-page LaTeX cover letter for a job offer in the application folder.
---

# Cover Letter

## Inputs

- Application folder `cover_letter/applications/<company>-<role>/` with
  `offer.txt` and `evidence.md`. If `evidence.md` is missing, run
  `offer-analyze` first.
- Recipient, language, and format if known; otherwise ask.

## Workflow

1. Draft an outline first and show it if the user has not approved one:
   - why this role;
   - why this company (only facts from the offer or the user);
   - 2-3 strongest verified matches from `evidence.md`;
   - concrete contribution to the role;
   - concise closing.
2. Write `letter.tex` from `cover_letter/cover_letter_template.tex`.
3. Keep personal details consistent with the resume and consent choices.
4. Writing rules:
   - lead with the role and the strongest direct match;
   - 2-3 evidence-based examples, not a full career summary;
   - no generic phrases, exaggerated enthusiasm, or keyword stuffing;
   - do not copy sentences from the offer;
   - do not invent company knowledge.
5. Run `confidentiality-check` on `letter.tex`, then `build-check` (one page).

## Output

1. **Files created**
2. **Evidence used** — claim → `evidence.md` row
3. **Build status**
4. **Remaining decisions**
