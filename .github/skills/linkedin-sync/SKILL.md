---
name: linkedin-sync
description: Generate LinkedIn profile text (headline, About, experience, skills) consistent with the canonical short resume.
---

# LinkedIn Sync

Produce copy-ready LinkedIn text from the resume. LinkedIn is public, so apply
the confidentiality rules strictly.

## Inputs

- Source: `short/vladimir_sirghi_short.tex` by default; the detailed source only
  to verify facts.
- Optional: sections to update (default: all), target role focus, language.
- Optional: current LinkedIn text pasted by the user, to compare against.

## Workflow

1. Read the source resume; extract titles, dates, companies, locations,
   achievements, and skills.
2. If current LinkedIn text is provided, list mismatches (titles, dates,
   missing roles, outdated skills) before rewriting.
3. Write each section within LinkedIn limits:
   - **Headline** (≤ 220 characters): title + specialization + key domains;
   - **About** (≤ 2,600 characters): first-person, 3-4 short paragraphs —
     current focus, core expertise, selected achievements, what you are looking for
     (only if the user states it);
   - **Experience** (≤ 2,000 characters per role): 1-line role summary plus
     3-5 bullets, using `•` and plain text;
   - **Skills**: up to 10 suggested priority skills; ask the user to pin the top 3.
4. Convert LaTeX to plain text: remove macros, unescape `\%`, `\&`, and
   `\enquote{}`; no Markdown formatting in copy-ready text.
5. Keep titles, dates, and companies identical to the resume. Do not add claims
   that are not in the resume.
6. Run the `confidentiality-check` rules on all output.
7. Do not edit resume sources. Save to `linkedin/profile.md` only if the user asks.

## Output

1. **Mismatches** (if current LinkedIn text was provided)
2. **Copy-ready sections**: each in its own code block with its character count
3. **Confidentiality verdict**
4. **Remaining decisions**: e.g. open-to-work wording, language, featured links
