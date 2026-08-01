# The Practical Ledger — production package

A 128-video curriculum in personal finance and economics, for a capable adult with no prior training.

## What is here

| File | What it is |
|---|---|
| `index.html` | Course home. The full 128-lesson map, grouped into eight modules. Every tick on the ledger strip links to a lesson. |
| `lesson-001.html` … `lesson-128.html` | One page per video: the brief, the stated lessons, the timed segment plan, the sources, and the narration script. |
| `style.css` | The visual identity. Loads Zilla Slab, Public Sans and IBM Plex Mono from Google Fonts. |
| `curriculum.md` | The whole curriculum as one readable document — a paragraph, the takeaways, the segment plan and the sources for all 128 videos. |
| `scripts.md` | The narration scripts as a plain read-aloud document. |
| `workbook.html` | Companion workbook: 50 printable sheets — every template the assignments ask for. |
| `instruments.html` | Ten working calculators: compounding, inflation, amortisation, rate stress, fee drag, savings rate, payoff order, withdrawal sustainability, rent versus buy, cost of ownership. Self-contained, nothing stored or sent. |
| `the-practical-ledger.html` | **The complete edition** — the entire book in one self-contained file, with the stylesheet inlined and all 128 chapters as internal anchors. Use this if you want the whole thing to work without any other file present. |

Open `index.html` in a browser. Everything is static — no build step, no server, no dependencies.

If chapter links do not resolve for you — which happens when files are opened in isolation rather
than from the same folder — open **`the-practical-ledger.html`** instead. It contains all 128
chapters in a single file and needs nothing else.

## How the book is set

The course is set as a book rather than a web page.

**`index.html` is the front matter** — a title page, the fore-edge (one mark per lesson, coloured by
module, every mark a link), and a full table of contents organised into eight parts.

**Each lesson is a chapter.** The page opens with the module, the chapter number and the title, then
gives the abstract, then a boxed summary of what the viewer takes away, then the narration.

**The narration is the main text**, set in a single column at a proper reading measure of about 66
characters. Each segment carries its timecode and title, then the director's intent for that segment
in italic, then the script itself. The first line of every chapter takes a drop cap.

**Stage directions sit in the outer margin.** Anything marked `On screen` is direction, not
narration — it is set as a marginal note beside the line it belongs to, so the narrator reads the
centre column and the director reads the margin. Below 980px the margin folds into the text column
as a ruled note.

Sources are set as endnotes at the foot of the chapter. A running head carries the module, the book
title and the chapter number; the pager at the foot moves to the previous or next chapter.

**Printing a chapter** gives a clean narrator's sheet: the print stylesheet drops the navigation and
colour, collapses the margin into the text column, removes the drop cap, and keeps segment headings
with the text that follows them.

**The workbook** collects the 50 templates the assignments reference — balance sheet, minimum viable
month, emergency fund sizing, amortisation schedule, debt payoff order, investment policy statement,
risk register, retirement budget, decision journal, and the twelve-section written plan. It prints
cleanly, one sheet per block, and each sheet names the lesson it belongs to. Sheets 17 and 21 feed
most of the others, so they are worth completing first.

### Typography

Set in **Literata** throughout — a typeface designed for long-form reading on screen — using its
optical sizing, with **IBM Plex Mono** reserved for figures, timecodes and chapter numbers. One text
family across every weight, as a book would use. Colour is functional only: a module accent, brass
for stage directions, and the intaglio ink and cool uncoated paper of the palette.

## Script status

**Complete. All 128 lessons carry a full, word-for-word narration script.**

| Module | | |
|---|---|---|
| 1 · The Machinery | 001–016 | ✔ |
| 2 · The Household Engine | 017–032 | ✔ |
| 3 · Borrowed Money | 033–048 | ✔ |
| 4 · Owning Things That Grow | 049–064 | ✔ |
| 5 · The Big Decisions | 065–080 | ✔ |
| 6 · Protection | 081–096 | ✔ |
| 7 · The Long Horizon | 097–112 | ✔ |
| 8 · The Human Factor | 113–128 | ✔ |

Scripts total roughly 124,000 words, averaging 970 per lesson (range 780–1,250), which lands at
about ten minutes once demonstrations and pauses are included. Every script follows the same
six-segment structure as the timed spine in `curriculum.md`, so the shooting order and the narration
always agree.

## Voice and house rules

These are the conventions the eight written scripts follow. Keeping them makes the remaining 120 consistent.

- **Open with a concrete thing, never a definition.** A folded sheet of paper, a €600 figure, a reconstructed phone call. The definition arrives after the audience wants it.
- **Numbers are worked on screen, slowly.** Never assert a result the viewer could not reproduce.
- **State the honest version.** Where the popular version of a fact is inflated — the early-saver comparison, the four percent rule, the graduate premium — give the real number and say why the common one is wrong. Credibility is the asset.
- **Give both sides where the evidence is contested**, and say which parts are contested.
- **No moralising.** Describe the mechanism, price the trade-off, let the viewer choose.
- **Close on one action.** Every lesson ends with a single assignment stated as a concrete verb, doable this week.
- Assume the viewer is intelligent and untrained. Never assume they are foolish.

## Structure

| Module | Lessons | |
|---|---|---|
| 1 · The Machinery | 001–016 | Money, inflation, interest, compounding, risk, the economy |
| 2 · The Household Engine | 017–032 | Balance sheet, budgeting, savings rate, banking, earning |
| 3 · Borrowed Money | 033–048 | Loans, credit, mortgages, leverage, getting out of debt |
| 4 · Owning Things That Grow | 049–064 | Asset classes, funds, fees, allocation, building a portfolio |
| 5 · The Big Decisions | 065–080 | Housing, cars, education, careers, business, family |
| 6 · Protection | 081–096 | Risk framework, insurance, tax, legal structures, advisers |
| 7 · The Long Horizon | 097–112 | Retirement, withdrawal, care, wills, incapacity, digital estate |
| 8 · The Human Factor | 113–128 | Behaviour, fraud, security, media, ethics, the written plan |

The course is a single arc: Module 1 builds the mental models, Modules 2–4 build the system, Module 5 spends the money, Modules 6–7 protect it, and Module 8 addresses the person operating all of it. Lesson 128 assembles everything into one written financial plan whose sections the viewer has been drafting since Lesson 17.

## Jurisdiction note

Content is written for a European reader with Spanish and UK specifics named where they differ, and US practice referenced for comparison. Anything tax-, benefit- or law-specific is flagged as varying by jurisdiction rather than stated universally. If the course is localised, Modules 3, 6 and 7 need the most rework; Modules 1, 4 and 8 travel almost unchanged.
