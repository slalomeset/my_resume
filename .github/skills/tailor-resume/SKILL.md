---
name: tailor-resume
description: Create an offer-specific resume copy in the application folder from the short resume and evidence map.
---

# Tailor Resume

## Inputs

- Application folder `cover_letter/applications/<company>-<role>/` with
  `offer.txt` and `evidence.md`. If `evidence.md` is missing, run
  `offer-analyze` first.

## Workflow

1. Copy `short/vladimir_sirghi_short.tex` to the application's `resume.tex`.
   Never edit either canonical resume.
2. Change the photo path to `../../../ressources/photo/cv_photo.jpg`.
3. Tailor naturally, using only evidence listed in `evidence.md`:
   - summary: role, seniority, specialization matched to the offer;
   - bullet ordering and selection within each role;
   - skills ordering and relevance.
4. Do not add offer keywords, tools, or responsibilities without evidence.
5. Record every new or reworded claim in `evidence.md`.
6. Run `confidentiality-check` on `resume.tex`, then `build-check`.

## Output

1. **Files created**
2. **Tailoring decisions** — what was reordered, emphasized, or removed
3. **Build status**
4. **Remaining decisions**
