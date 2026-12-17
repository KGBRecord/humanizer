# Vietnamese pack

Humanizer edits Vietnamese prose too. This folder holds the Vietnamese material, and the root `SKILL.md` points here.

The pack joins three lines of work. Each upstream file is kept as it was, with one change: each upstream `SKILL.md` is renamed `CORE.md`, so the repo keeps one skill entry point.

| Line | Where | Source | License |
|---|---|---|---|
| English patterns and workflow | `SKILL.md` (repo root) | [blader/humanizer](https://github.com/blader/humanizer) 5.0.0 | MIT, Siqi Chen |
| 68 patterns, modes, scanner, fact check | `vi/viet-nhu-nguoi/` | [anhnx000/viet-nhu-nguoi](https://github.com/anhnx000/viet-nhu-nguoi) 2.28.1 at `7a1c2fe` | MIT, anhnx000 (`LICENSE-humanizer` keeps Siqi Chen's notice) |
| Registers, preservation rules, pattern catalog | `vi/humanizer-vi/` | [longhang2004/vietnamese-humanizer](https://github.com/longhang2004/vietnamese-humanizer) `humanizer-vi` 0.8.0 at `1e01e71` | MIT, Vietnamese Writing Skills contributors |

`viet-nhu-nguoi` is already a Vietnamese port of the English patterns (its groups A to F follow the English ones). `humanizer-vi` takes a different route: a catalog of tells (`patterns/humanizer.yml`) and one reference per kind of writing.

## Which file to open

Open only the row that matches the request.

| Request | Open |
|---|---|
| Edit a draft | `viet-nhu-nguoi/references/edit.md`; for a file on disk also `edit-file.md` |
| Review only, "which parts sound AI" | `viet-nhu-nguoi/references/review.md`, or `humanizer-vi/assets/review-template.md` with `references/evaluation.md` |
| Write new text from facts | `viet-nhu-nguoi/references/draft.md` |
| Chat or message reply | `viet-nhu-nguoi/references/chat.md` (also `chat-group.md`, `chat-region.md`) and `humanizer-vi/references/conversational.md` |
| Slides, speaker notes | `viet-nhu-nguoi/references/slides.md` |
| Spoken text, meeting notes | `viet-nhu-nguoi/references/spoken.md` |
| A kind of writing (office, business, marketing, technical, social, plain) | `humanizer-vi/references/writing-profiles.md`, then the one file it names |
| Essay, commentary, review, humor | `humanizer-vi/references/commentary-essay-review.md`, `humor-and-satire.md` |
| Repeated contrasts, short staged sentences, summary endings | `humanizer-vi/references/formulaic-prose.md` |
| Translated or translation-like text | `viet-nhu-nguoi/references/vietnamese.md`, patterns 30 to 38 and 56 to 62 |
| A pattern by number | `viet-nhu-nguoi/references/patterns.md`, or `python3 -I vi/viet-nhu-nguoi/scripts/patterns.py 46` |
| What to keep exactly | `humanizer-vi/references/preservation-rules.md` |
| Scan a file for tells | `python3 -I vi/viet-nhu-nguoi/scripts/scan.py <file>` |
| Compare facts before and after | `python3 -I vi/viet-nhu-nguoi/scripts/check_facts.py <original> <edited>` |

Run the scripts from the repo root. A scan score counts surface tells. It is not a chance that an AI wrote the text.

## English pattern to Vietnamese pattern

Matched by title. The Vietnamese lines go further, so use `viet-nhu-nguoi/references/patterns.md` for the full list.

| English § | `viet-nhu-nguoi` mục | | English § | `viet-nhu-nguoi` mục |
|---|---|---|---|---|
| 1 Not X but Y | 1 | | 14 Vague connection | 18 |
| 2 One-line closers | 2 | | 15 Shallow -ing phrases | 15 |
| 3 Sayings that sound deep | 3 | | 16 Sales language | 16 |
| 4 Staged run-up | 4 | | 17 Borrowed authority | 17 |
| 5 Arguing with no one | 5 | | 18 Avoiding is, are, has | 19 |
| 6 Forced triads | 7 | | 19 Bold as decoration | 20 |
| 7 Repeated openings | 8 | | 20 Decorative headings | 21 |
| 8 Dashes | 9 | | 21 Curly quotation marks | 22 |
| 9 Stacked qualifiers | 10 | | 22 Chatbot residue | 23 |
| 10 Hyphenated pairs | none (English only) | | 23 Knowledge-limit disclaimers | 24 |
| 11 Passive voice | 30, 58 | | 24 Heading repeated | 25 |
| 12 Overused AI words | 13 | | 25 Writing about the document | 26 |
| 13 Inflated significance | 14 | | 26 Re-explaining | 28 |

Only in Vietnamese: rhetorical question (6), balanced-argument frame (11), even sentences (12), tool traces (27), link recaps (29), translationese (30 to 38, 56 to 62), pronouns (36), whole-piece tells (45 to 55), messages (63 to 66), and word swaps (67 to 68).

## When the sources disagree

| Topic | English `SKILL.md` | Vietnamese sources | Rule here |
|---|---|---|---|
| Adding facts | May add a true detail the draft lacks (since 4.0.0) | Both forbid it. `viet-nhu-nguoi` names this rule and rejects it | Vietnamese text gets no added facts, examples or feelings |
| Casual message that already reads well | Leave it alone | Same | Return it unchanged |
| Edit depth | Judge by the reader | `humanizer-vi` edits lightly by default; deeper only if the user allows | Light edit unless asked |
| Output | Finished text only | `humanizer-vi`: finished text. `viet-nhu-nguoi`: finished text, plus a note of two or three sentences when needed | Finished text first. Add a note of at most three sentences only when the author must decide something |
| AI detectors | Not a goal | Same | Never promise to beat a detector |
| Pattern names | Numbers 1 to 26 | Numbers 1 to 68, and `VI-HUM-*` ids in the catalog | Cite `viet-nhu-nguoi` numbers; keep `VI-HUM-*` for scripts |

## Not included

From `vietnamese-humanizer`: the `grammar-checker-vi`, `style-guide-vi` and `translationese-cleaner-vi` skills, the web app, the CLI, the benchmark cases and the other pattern files. From `viet-nhu-nguoi`: the evals, assets, examples and the install script. Take them from the source repos if you need them.

## Updating

Copy the changed files from the source repo, keep each `SKILL.md` renamed to `CORE.md`, then run `python3 scripts/validate-package.py`. Do not edit a vendored file here; send the change upstream or record it in `NOTICE.md`.

The GitHub CLI copy at `skills/humanizer/SKILL.md` contains only the root skill, so the `vi/` folder is not part of that install. The Vietnamese section of `SKILL.md` stands on its own for that case.
