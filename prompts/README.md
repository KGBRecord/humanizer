# Gateway prompts

Short system prompts for tools that add one fixed prompt to every request, such as an LLM gateway. They are condensed from `SKILL.md` and the Vietnamese pack. A skill loads on demand; these are sent every time, so each word costs tokens on every request.

| File | Language | Level |
|---|---|---|
| `en-lite.txt` | English | The five strongest tells and chatbot filler |
| `en-full.txt` | English | All pattern families |
| `vi-lite.txt` | Vietnamese | Chatbot filler, staged openers, fake contrasts, empty closers |
| `vi-full.txt` | Vietnamese | Adds rhythm, inflation, translationese, formatting and address terms |

Each file is one plain-text paragraph. A consumer picks the file by the language of the user's latest message.

## Rules for editing

- Keep each file at 500 words or fewer. The validator checks it.
- Keep the scope sentence: prose only, and code, commands, paths, URLs, quotes, names, numbers, negations and hedges stay exact.
- The Vietnamese files must not tell the model to add facts. See "When the sources disagree" in `vi/README.md`.
- Keep the first words `Humanizer` (English) and `Humanizer tiếng Việt` (Vietnamese). Consumers use them to see whether a prompt was injected.
- Use phrases that appear in `SKILL.md` or in `vi/viet-nhu-nguoi/references/patterns.md`.

## Consumers

[KGBRecord/9router](https://github.com/KGBRecord/9router) copies these files into `open-sse/rtk/humanizerPrompts.js` with `scripts/syncHumanizerPrompts.mjs`. It never fetches them at run time.
