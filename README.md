# Humanizer

**Make AI writing sound like you, in English and Vietnamese.**

Humanizer is one agent skill that rewrites AI-sounding text so it reads like the person who wrote it, without changing what it says. This repo joins three projects into one install: an English skill and two Vietnamese ones.

```bash
npx skills add KGBRecord/humanizer
```

[Examples](#examples) · [Use it](#use-it) · [Vietnamese](#vietnamese) · [Install](#install) · [What is in this repo](#what-is-in-this-repo) · [Gateway prompts](#gateway-prompts) · [The 26 patterns](#the-26-patterns) · [Limits](#evidence-and-limits)

**No terminal?** [Open the prompt](SKILL.md), copy it into your chat and paste your draft underneath.

## Where it comes from

| Part | Project | Version | License |
|---|---|---|---|
| English skill, packaging (`SKILL.md`) | [blader/humanizer](https://github.com/blader/humanizer) | 5.0.0 | MIT, Siqi Chen |
| Vietnamese patterns, modes, scanner, fact check (`vi/viet-nhu-nguoi/`) | [anhnx000/viet-nhu-nguoi](https://github.com/anhnx000/viet-nhu-nguoi) | 2.28.1, commit `7a1c2fe` | MIT, anhnx000 |
| Vietnamese guides, preservation rules, pattern catalog (`vi/humanizer-vi/`) | [longhang2004/vietnamese-humanizer](https://github.com/longhang2004/vietnamese-humanizer) | 0.8.0, commit `1e01e71` | MIT, Vietnamese Writing Skills contributors |

This repo is a fork of `blader/humanizer`. English behavior is upstream's. The Vietnamese files are copied unchanged. [NOTICE.md](NOTICE.md) lists every change and keeps each license.

## Examples

![Before: 🚀 We’re thrilled to unveil Undo Send! It’s not just a 10-second safety net. It’s a game-changer that empowers you to send with confidence. After: I kept sending emails that said “see attached” with nothing attached, so I built Undo Send. It gives you 10 seconds to take an email back.](assets/undo-send.svg)

### English

A customer waiting on a refund wants to know when the money will show up. A friend watering your tomatoes probably knows how you talk. Humanizer edits for the person on the other end.

| Draft | Rewrite |
|---|---|
| An erroneous duplicate charge was refunded today. Processing may take three business days. | I’m sorry we charged you twice. We refunded the extra charge today, but it may take three business days to show up. |
| I truly appreciate your invaluable assistance in watering the tomatoes during our absence. The first ripe one is yours. | Thanks for watering the tomatoes while we were away. The first ripe one’s yours. |
| Offline access is a game changer, empowering you to stay productive wherever life takes you. Your changes sync automatically on reconnection. | You can now edit documents offline, and your changes sync when you reconnect. |
| Absolute cell references remain invariant when formulas are copied. | When you copy a formula, an absolute reference like `$A$1` keeps pointing to cell A1. |
| Great question! We're thrilled to announce that the library now opens on Sundays. I hope this helps! | The library now opens on Sundays. |

And sometimes the original says it best.

> I’m glad we moved. I still miss the stupid radiator.

### Vietnamese

| Draft | Rewrite |
|---|---|
| Đây không chỉ là một bản cập nhật, mà là một cuộc cách mạng trong cách đội ngũ làm việc. | Bản cập nhật này đổi cách đội duyệt code: review giờ chạy song song thay vì tuần tự. |
| Câu hỏi rất hay! Dưới đây là tổng quan về Cách mạng Pháp. Cách mạng bắt đầu năm 1789 khi khủng hoảng tài chính và thiếu lương thực gây bất ổn. Hy vọng điều này hữu ích! | Cách mạng Pháp bắt đầu năm 1789 khi khủng hoảng tài chính và thiếu lương thực gây bất ổn. |
| Việc áp dụng AI một cách hiệu quả giúp cho việc quản lý dự án trở nên dễ dàng hơn. | Dùng AI đúng chỗ thì quản lý dự án dễ hơn. |
| Nhóm sẽ tiến hành thực hiện việc rà soát tài liệu nhằm mục đích đưa ra sự hỗ trợ cho khách hàng. | Nhóm sẽ rà tài liệu để hỗ trợ khách hàng. |

The Vietnamese pairs come from [viet-nhu-nguoi](https://github.com/anhnx000/viet-nhu-nguoi).

## Use it

Give your agent a draft and a little context about who is writing.

```text
Humanize this as a casual note from me, the developer. I kept sending
emails that said “see attached” with no attachment. Lead with that.

🚀 We’re thrilled to unveil Undo Send! It’s not just a 10-second safety net.
It’s a game-changer that empowers you to send with confidence.
```

| What you want | What to ask |
|---|---|
| Just the rewrite | `Humanize this:` followed by the text |
| The rewrite and a short explanation | `Humanize this and show the edits.` |
| Feedback only | `Review this for AI writing patterns. Don't rewrite it.` In Vietnamese: `Chỉ nhận xét` or `soi giọng AI` |
| A file edit | `Humanize the prose in docs/launch-post.md.` |
| Your own voice | Add two or three paragraphs you wrote in the same genre (below) |

You can also use `/humanizer` in clients that support skill shortcuts. Ask in the language of your text. When editing files, Humanizer reads each one in full, preserves code, data, metadata and link targets, and reports how much it covered.

To write in your own voice, give it a sample. The sample guides rhythm, punctuation and word choice. The draft supplies the story.

```text
Humanize this in my voice.

Writing sample:
[paste something you wrote]

Draft:
[paste the text to edit]
```

Humanizer starts by asking who is reading. The same update about a faster export reads differently for release notes (“Exporting a 2 GB file now takes 11 minutes, down from 14.”) and for a personal essay (“The export dropped from 14 minutes to 11. On Tuesday I used those three minutes to ring my dad back. He was still at the post office.”). If that call was in your draft, it belongs in the essay.

## Vietnamese

Paste Vietnamese text or ask in Vietnamese. Humanizer then edits it as Vietnamese. The English word lists do not carry over.

| | English | Vietnamese |
|---|---|---|
| Patterns | 26, in [SKILL.md](SKILL.md) | 68 in [viet-nhu-nguoi](vi/viet-nhu-nguoi/references/patterns.md), plus a 22-entry catalog in [humanizer-vi](vi/humanizer-vi/patterns/humanizer.yml) |
| Adding facts | May add a true detail the draft lacks | Never adds a fact, example or feeling you did not give |
| Kept exactly | Quotes, claims, numbers, dates, hedges | The same, plus negations: `có thể` stays `có thể`, `chưa` stays `chưa` |
| Address terms | Not an issue | One pair from start to end. No `tôi` to `em`, no `ạ`, `nhé` or `nha` as seasoning |
| Casual messages | Left alone when they read well | The same |
| Extra tells | | Translationese (`được... bởi`, stacks of `việc` and `sự`), English glosses in brackets, borrowed `bạn` and `của bạn` |
| Guides by kind of writing | | Office, business, marketing, technical, social, plain, chat, slides, speech |

The two sources disagree on one thing: the English skill allows adding a true detail, and both Vietnamese projects forbid it. Vietnamese follows the stricter rule. [vi/README.md](vi/README.md) says which file to open for each kind of request, maps each English pattern to its Vietnamese one, and lists every other disagreement.

### Scan and compare

Two scripts from viet-nhu-nguoi work on Vietnamese or English files. Run them from the repo root.

```bash
python3 -I vi/viet-nhu-nguoi/scripts/scan.py draft.md
python3 -I vi/viet-nhu-nguoi/scripts/check_facts.py original.md edited.md
```

`scan.py` counts surface tells and prints a score. The score measures a habit of writing by template, not the chance that an AI wrote the text. Add `--max N` to exit with code 1 above a score, or `--json` for machine output. `check_facts.py` reports numbers, dates and other facts that were lost or added between two versions, and exits with code 1 when they differ.

## Install

```bash
npx skills add KGBRecord/humanizer
```

### Claude Code

```text
/plugin marketplace add KGBRecord/humanizer
/plugin install humanizer@humanizer
```

The plugin requires Claude Code 2.1.142 or newer. On older versions, run `npx skills add KGBRecord/humanizer --global --agent claude-code`.

### Codex

```bash
npx skills add KGBRecord/humanizer --global --agent codex
```

To use the Codex marketplace instead of the standalone skill:

```bash
codex plugin marketplace add KGBRecord/humanizer
codex plugin add humanizer@humanizer
```

### Cursor

```bash
npx skills add KGBRecord/humanizer --global --agent cursor
```

### GitHub CLI

```bash
gh skill preview KGBRecord/humanizer humanizer
gh skill install KGBRecord/humanizer humanizer
```

This repo has no tagged releases, so GitHub CLI installs the default branch. Pin a tag or commit with `--pin`. Add `--scope user` to install across projects.

### pi

```bash
pi install git:github.com/KGBRecord/humanizer
```

Add `-l` for the current project. Run `pi update --extensions` for updates.

### Claude.ai and Claude Desktop

[Download the ZIP](https://github.com/KGBRecord/humanizer/archive/refs/heads/main.zip) or choose **Code → Download ZIP**. Upload it as a skill in Settings.

### Other agents

```bash
npx skills add KGBRecord/humanizer --global --agent '*'
```

This installs Humanizer for every agent the Skills CLI supports. Omit `--global` to install in the current project. You can also copy [SKILL.md](SKILL.md) into your agent’s skill folder.

### What each install includes

The GitHub CLI install and the ZIP carry only the root skill. They include the Vietnamese rules from `SKILL.md` but not the `vi/` folder. The other installs take the whole repo, so the scripts and guides are there too.

## What is in this repo

| Path | What it is |
|---|---|
| [SKILL.md](SKILL.md) | The skill. Editing steps, the 26 English patterns and the Vietnamese section. About 4,000 words; the validator caps it at 5,500 |
| `skills/humanizer/SKILL.md` | A byte-for-byte copy for GitHub CLI |
| [vi/](vi/README.md) | The Vietnamese pack: routing table, English-to-Vietnamese pattern map, and the two vendored projects |
| `vi/viet-nhu-nguoi/` | 68 patterns, modes for drafting, editing, chat, slides and speech, `scan.py`, `check_facts.py` |
| `vi/humanizer-vi/` | Guides by kind of writing, preservation rules, review template, pattern catalog |
| [prompts/](prompts/README.md) | Four short system prompts for gateways |
| [NOTICE.md](NOTICE.md) | Sources, commits, licenses and what changed |
| [tests/edits.md](tests/edits.md) | Manual checks for edits, English and Vietnamese |
| `scripts/validate-package.py` | Package checks |
| `.claude-plugin/`, `.cursor-plugin/`, `.codex-plugin/`, `agents/`, `package.json` | Plugin and package manifests |
| [AGENTS.md](AGENTS.md) | Rules for changing the repo |

## Gateway prompts

A skill loads on demand. Some tools, such as an LLM gateway, instead add one fixed prompt to every request. [prompts/](prompts/README.md) has short versions for that use.

| File | Language | Level | Words |
|---|---|---|---|
| `en-lite.txt` | English | The five strongest tells and chatbot filler | 96 |
| `en-full.txt` | English | All pattern families | 236 |
| `vi-lite.txt` | Vietnamese | Chatbot filler, staged openers, fake contrasts, empty closers | 157 |
| `vi-full.txt` | Vietnamese | Adds rhythm, inflation, translationese, formatting and address terms | 463 |

Pick the file by the language of the user’s latest message. Each prompt is one paragraph of 500 words or fewer, because it costs tokens on every request. The Vietnamese prompts never tell the model to add facts.

[KGBRecord/9router](https://github.com/KGBRecord/9router) uses them. It copies the files into its source with `npm run humanizer:sync` and never fetches them at run time.

## The 26 patterns

The first five are good places to start. A single word or punctuation mark tells you little about who wrote a sentence. The examples below illustrate edits, with full instructions and exceptions in [SKILL.md](SKILL.md).

These are the English patterns. Vietnamese has 68; [vi/README.md](vi/README.md) maps each English pattern to its Vietnamese one.

### A. Staging instead of stating

| # | Pattern | Before | After |
|---|---|---|---|
| 1 | **Not X but Y** | It’s more than a new key. It’s a milestone. I finally have my own place. | This key opens the first place I’ve ever had to myself. |
| 2 | **One-line closers and dramatic fragments** | The printer jammed. Again. And again. Three times in ten minutes. | The printer jammed three times in ten minutes. |
| 3 | **Sayings that sound deep** | Trust is the currency of remote work. We rely on each other across time zones. | If I promise you a draft by the time you wake up in London, you should be able to read it over breakfast. |
| 4 | **Staged run-up before the point** | Here's what you need to know. The last ferry leaves at noon. | Catch the noon ferry. It's the last one of the day. |
| 5 | **Arguing with no one** | Don't get me wrong, I just want a refund. | Could you refund me, please? |

### B. Rhythm by rule

| # | Pattern | Before | After |
|---|---|---|---|
| 6 | **Forced triads** | The workshop offers connection, collaboration and peer feedback. | Bring a draft. You’ll read someone else’s work, and they’ll read yours. |
| 7 | **Repeated sentence openings** | She checked the address. She checked the door number. She knocked. | She checked the address against the number on the door before she knocked. |
| 8 | **Dashes as the universal connector** | It rained — the tent leaked — we left. | We left when the tent started leaking in the rain. |
| 9 | **Stacked qualifiers** | It could potentially cost more if we go over 50 seats. | Once we go over 50 seats, we might have to pay more. |
| 10 | **Hyphenated pairs everywhere** | The process is well-documented. | The process is well documented. |
| 11 | **Passive voice and missing subjects** | Your application was rejected by the board. A new application may be submitted in May. | The board turned down your application. You can apply again in May. |

### C. Inflation and borrowed authority

| # | Pattern | Before | After |
|---|---|---|---|
| 12 | **Overused AI words** | Let's delve into the intricate pricing landscape. Plans start at $9 per seat. | Plans start at $9 per person. For a team of five, that’s $45. |
| 13 | **Inflated significance** | Our second shop marks a pivotal moment for customers who used to cross town to reach us. | You used to cross town to shop with us. Now we’re opening our second shop in your neighborhood. |
| 14 | **Vague connection or association** | My association with the family bakery began at ten, folding boxes. | At ten, I folded boxes in the family bakery. |
| 15 | **Shallow -ing phrases** | The last bus now leaves at 11:15, accommodating workers whose shifts end at 11. | If you finish work at 11, you’ve got 15 minutes to catch the last bus. It leaves at 11:15. |
| 16 | **Sales language** | Our charming inn enjoys an unbeatable location opposite the ferry terminal. | When you step out of the ferry terminal, look across the street. That’s our inn. |
| 17 | **Borrowed authority** | Experts say our bill is confusing. Seven of ten testers missed the due date. | We asked ten people to read the bill. Seven of them missed the due date. |
| 18 | **Avoiding is, are, and has** | The inn boasts six rooms. | The inn has six rooms. |

### D. Formatting by rule

| # | Pattern | Before | After |
|---|---|---|---|
| 19 | **Bold as decoration** | Your **link** will **expire** in **24 hours**. The **host** can replace it. | Your link works for 24 hours. If it expires, ask the host to send you a new one. |
| 20 | **Decorative headings** | 🚀 Our Exciting Editor Launch Timeline | When you can start using the new editor |
| 21 | **Curly quotation marks** | Click “Save”, then "Close". | Click "Save", then "Close". |

### E. Leftovers from the chat and the draft

| # | Pattern | Before | After |
|---|---|---|---|
| 22 | **Chatbot residue** | Great question! The shop opens Friday. I hope this helps. | The shop opens Friday. |
| 23 | **Knowledge-limit disclaimers and guesses** | Little is known about her childhood, suggesting she values privacy. | The sources don't describe her childhood. |
| 24 | **A heading repeated in the first sentence** | **Uptime** · Uptime matters. We guarantee 99.9% uptime per 30-day month. | **Uptime** · We guarantee 99.9% uptime. That allows about 43 minutes of downtime in a 30-day month. |
| 25 | **Writing about the document instead of its subject** | The table below presents seasonal fares. July is twice the price of May. | July fares are double May’s. A $50 ticket in May would cost $100 in July. |

### F. Writing for the wrong reader

| # | Pattern | Before | After |
|---|---|---|---|
| 26 | **Re-explaining what the reader knows** | As you know, entry requires a permit. Apply 48 hours before your Friday noon arrival. | Apply by noon on Wednesday. You need a permit to get in, and applications close 48 hours before you arrive at noon on Friday. |

## Full example

<details>
<summary>An email about a delayed order</summary>

**Before**

> We understand how important timely delivery is to you, and we sincerely apologize for any inconvenience this may have caused. Due to an unexpected delay at our warehouse, your order, originally scheduled to arrive on Friday, will now arrive on Monday.
>
> Your satisfaction is our top priority. If the updated delivery date no longer meets your needs, please don't hesitate to reach out to us by replying to this email by noon tomorrow to request a full refund.

**After**

> I’m sorry your order will be late. It got held up at our warehouse and will arrive on Monday instead of Friday.
>
> If Monday is too late, reply to this email by noon tomorrow and we’ll give you a full refund.

</details>

## Evidence and limits

- In a [community blind comparison](https://github.com/blader/humanizer/issues/229) of upstream Humanizer on English text, AI judges preferred an earlier rewrite to the original in 16 of 16 comparisons. All the judges came from one model family. The study also found that detectors still flagged most of the output.
- Nobody has measured the Vietnamese rules in this repo. They come from the two Vietnamese projects, and this repo has not run their benchmarks.
- The gateway prompts are condensed from the full material. Whether they improve real model output is untested here. The Vietnamese ones use about twice the tokens of an English prompt with the same word count; that is an estimate.
- Tools that detect the language from letters can miss Vietnamese typed without accents.
- Humanizer edits for human readers. It doesn't aim to bypass AI detectors, and it won't promise to.

## Change it

```bash
python3 scripts/validate-package.py
npx --yes skills@1.5.20 add . --list
```

- After editing the root `SKILL.md`, run `cp SKILL.md skills/humanizer/SKILL.md`.
- Keep `SKILL.md` and this README in sync: the validator checks the 26 pattern names, the version and the word count.
- Do not edit files under `vi/`. Copy changes from the source project, and record them in [NOTICE.md](NOTICE.md).
- Each vendored `SKILL.md` is named `CORE.md` so the repo keeps one skill entry point.
- [tests/edits.md](tests/edits.md) lists manual checks. Run them on the current and the proposed skill before changing a rule.
- Read [AGENTS.md](AGENTS.md) before a larger change.

## Sources

- [blader/humanizer](https://github.com/blader/humanizer), the English skill this repo builds on.
- [anhnx000/viet-nhu-nguoi](https://github.com/anhnx000/viet-nhu-nguoi) and [longhang2004/vietnamese-humanizer](https://github.com/longhang2004/vietnamese-humanizer), the Vietnamese projects.
- [Wikipedia’s Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), maintained by [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup).
- [El Attar et al.](https://arxiv.org/abs/2606.04177) studied which signals vary by model and subject.
- [Rallapalli et al.](https://aclanthology.org/2026.findings-emnlp.1375/) compared style across eight genres and eleven models.

## Version history

[Changelog](CHANGELOG.md)

## License

[MIT](LICENSE). The Vietnamese projects keep their own MIT licenses; see [NOTICE.md](NOTICE.md).
