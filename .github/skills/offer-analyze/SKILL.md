---
name: offer-analyze
description: Analyze a job offer and build a fact-grounded evidence map in the application folder.
---

# Offer Analyze

First step of any application. Produces `evidence.md` used by
`tailor-resume` and `cover-letter`.

## Inputs

- Offer text: `cover_letter/applications/<company>-<role>/offer.txt`, another
  text file, or pasted text. If pasted, save it to `offer.txt`
  (use `cover_letter/offer_template.txt` as the structure).

## Workflow

1. Create `cover_letter/applications/<company>-<role>/` if needed.
2. Extract: company and team, title, location, language, responsibilities,
   required and preferred skills, and implicit selection criteria.
3. Read both canonical resumes; use weekly notes only for role-relevant,
   generalized evidence.
4. Map each requirement to evidence with source file, section, and line.
5. Rate coverage: **Strong**, **Partial**, **Gap**.
6. List unknown application details: exact company name, recruiter, address,
   language, requested format, and which deliverables are wanted.

## `evidence.md` format

```markdown
# <Company> — <Role>

| Requirement | Evidence | Source | Coverage | To verify |
|---|---|---|---|---|

## Gaps
## Open questions
```

## Output

1. **Offer requirements**
2. **Verified matches**
3. **Gaps and unverified facts**
4. **Recommended deliverables**
