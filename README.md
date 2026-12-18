# Short-video skills

Two agent skills for producing short vertical videos (TikTok, Reels, Shorts) with an AI coding agent.

| Skill | What it does |
| --- | --- |
| `skills/script-writer/` | Writes voice-over scripts: 10 ranked hooks first, payoff at the end, pattern interrupts, oral tone, CTA policy by channel size, word-count targets. |
| `skills/video-art-direction/` | Fill-in-the-blanks art-direction template: one fixed look per channel, "nothing static" motion rule, text budget, safe zones, SFX layering, voice-off silence cutting, export settings, pre-delivery checks. |

## Install
Copy the folders you want into your agent's skills directory (for Claude Code: `.claude/skills/`).
For the art direction, copy it once per channel (e.g. `da-mychannel/`) and fill in every `<...>`.

## Philosophy
- Rules come from real feedback on published videos, not theory.
- One channel, one look. Iterate inside the DA, don't reinvent it.
- Nothing static, nothing predictable.

## License
MIT, see `LICENSE`.
