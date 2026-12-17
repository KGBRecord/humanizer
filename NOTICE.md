# Notice

This fork joins three MIT-licensed projects. Each keeps its own license and copyright line.

| Part | Project | Copyright | License file |
|---|---|---|---|
| `SKILL.md`, `README.md`, `scripts/`, packaging | [blader/humanizer](https://github.com/blader/humanizer) | 2025 Siqi Chen | `LICENSE` |
| `vi/viet-nhu-nguoi/` | [anhnx000/viet-nhu-nguoi](https://github.com/anhnx000/viet-nhu-nguoi) at `7a1c2fe` | 2026 anhnx000 | `vi/viet-nhu-nguoi/LICENSE`, `vi/viet-nhu-nguoi/LICENSE-humanizer` |
| `vi/humanizer-vi/` | [longhang2004/vietnamese-humanizer](https://github.com/longhang2004/vietnamese-humanizer) at `1e01e71` | 2026 Vietnamese Writing Skills contributors | `vi/humanizer-vi/LICENSE` |

`viet-nhu-nguoi` asks that copies keep its credit link. Keep the link above with any copy of `vi/viet-nhu-nguoi/`.

## Changes from the sources

- Each upstream `SKILL.md` is renamed `CORE.md`. Nothing else in the vendored files is edited.
- `prompts/` is new. It holds short system prompts condensed from all three projects, for gateways that inject one prompt per request.
- The root `SKILL.md` gained a Vietnamese section, and `scripts/validate-package.py` gained checks for the new files.
