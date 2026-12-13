# AI Video QC — Lite (Free)

A free, source-available `SKILL.md` that makes your AI agent run five visual defect checks on an AI-generated video and report what it finds, with timestamps.

AI video generators fail in visible ways: warped hands, faces that drift mid-clip, garbled on-screen text, rubbery movement, scenes that don't join up. This is a first pass that spots the obvious problems early — before you publish, and before you burn credits regenerating blind.

## The five checks

1. **Visual artifacts** — extra fingers, warped edges, shimmering textures, morphing objects
2. **Temporal consistency** — faces, colours, props and lighting that drift mid-clip
3. **Text distortion** — garbled, misspelled or melting on-screen text
4. **Unnatural movement** — jerky, rubbery or physically wrong motion
5. **Scene continuity** — confusing cuts, vanishing props, broken sequence logic

## Install

Copy `SKILL.md` into your agent's skills folder (for Claude: `~/.claude/skills/ai-video-qc-lite/SKILL.md`), start a new session, and ask:

> Run the ai-video-qc-lite check on this video: [file]. Give me the five-check report with timestamps.

No accounts, no API keys, no dependencies — it's one Markdown file. See `examples/sample-qc-report.md` for the exact output format.

## What Lite doesn't do

Lite is a first pass, not a full review: no script-to-screen matching, no framing or lip-sync checks, no audio/ending verification, and no pass/fail publish gate. The full AI Video QC Skill covers all of that: https://theskillsmith.gumroad.com/l/ai-video-qc-skill

## License

Free to use — including commercially — and to share with attribution, under the terms in [LICENSE](LICENSE). Please don't resell the file itself or include it in a paid bundle.

*Independent product, not affiliated with or endorsed by Anthropic.*
