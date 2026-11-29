# Resume Repository — Shared Rules

These rules apply to every agent and skill in this repository.

## Layout

| Path | Purpose |
|---|---|
| `short/vladimir_sirghi_short.tex` | Canonical short resume (default source) |
| `detailed/vladimir_sirghi_detailed.tex` | Canonical detailed resume |
| `cover_letter/cover_letter_template.tex` | Cover letter template |
| `cover_letter/offer_template.txt` | Job offer template |
| `cover_letter/applications/<company>-<role>/` | One folder per application (`offer.txt`, `evidence.md`, `resume.tex`, `letter.tex`) |
| `ressources/photo/cv_photo.jpg` | Resume photo |
| `~/work/week_status/2026-W*.txt` | Weekly status notes (raw evidence, confidential) |

Application folder names use lowercase ASCII words separated by hyphens, for
example `vat-system-engineer`.

## Build

- Short: `latexmk -pdf -interaction=nonstopmode -outdir=short short/vladimir_sirghi_short.tex` (task `Build Short Resume`)
- Detailed: `latexmk -pdf -interaction=nonstopmode -outdir=detailed detailed/vladimir_sirghi_detailed.tex` (task `Build Detailed Resume`)
- Application: `latexmk -pdf -interaction=nonstopmode resume.tex` / `letter.tex` from the application folder
- Verify with `pdfinfo <file>.pdf` (page count) and `pdftotext -layout <file>.pdf -` (layout, searchable text).
- Never edit generated PDFs directly.

## Layout constraints

- The short resume must stay at **2 pages**. A hard `\newpage` precedes the
  earlier STMicroelectronics Test Engineer entry; if page 1 overflows by one
  line, the output jumps to 3 pages. Shorten wrapping bullets rather than
  removing content.
- A cover letter is one page unless the user asks otherwise.
- A pre-existing 0.28pt overfull hbox in the skills table is known and harmless.

## Factuality

- Never invent employers, dates, degrees, certifications, technologies,
  products, achievements, or metrics.
- Use only facts from the canonical resumes, the weekly notes, or explicit user input.
- Prefer omission over an unsupported claim; ask when a missing fact matters.
- Do not add offer keywords without supporting evidence.

## Confidentiality

Weekly notes describe internal work. Before any note-derived content reaches a
resume or letter, generalize it to a capability. Never include:

- internal project, product, tool, repository, or team code names;
- release counts, version numbers, silicon revision names (e.g. cut numbers), or part numbers;
- internal metrics, test results, yields, or ratios;
- specific defect root causes or partner/customer names;
- unreleased product features or schedules.

Acceptable: public technology names (UWB, RISC-V, HTOL, ISO 26262), generic
activities ("debugged boot configuration during silicon bring-up"), and public
tools (PlotJuggler, CMocka, Jenkins).

## Writing conventions

- Present tense for the current role; past tense for previous roles and the
  completed Verification Lead sub-role.
- Strong, concise, parallel bullets; STAR/CAR pattern for key achievements.
- Use `\enquote{}` for quotes; escape `%`, `_`, `&`, `$`, `#`.
- Preserve existing macros (`\companyNameAndLocationHeading`,
  `\titleAndDateHeading`, `\bulletItem`, etc.) and document structure.
- Keep short and detailed sources distinct; never copy changes between them unless asked.
- Preserve personal-information consent choices (phone is commented out; keep
  photo, GitHub, location as they are).
