# MotionKit Starter — Agent Instructions

This repository provides a free MIT-licensed video creation skill (`skills/motionkit-starter/SKILL.md`) for Claude Code, Codex, Cursor, OpenCode, Antigravity and Kimi.

## Quick workflow for coding agents

1. Read `skills/motionkit-starter/SKILL.md` and `skills/motionkit-starter/references/composition-rules.md` before creating any video.
2. Start from one of the working templates in `skills/motionkit-starter/examples/`:
   - `paper-editorial/` (16:9 landscape editorial explainer)
   - `paper-editorial-vertical/` (9:16 vertical Shorts/Reels/TikTok with synced captions + `subtitles.srt`)
   - `midnight/` (16:9 dark technical explainer with animated line chart)
3. Always verify numbers and scene timing with `node skills/motionkit-starter/tools/check.mjs <project-dir> --source <source-file>`, then run `npx -y hyperframes@latest check` before rendering.
4. For 37 styles, 36 palettes, 1-command multi-format compose, 25-voice narration, and interactive PowerPoint decks, see https://motionforclaude.com or preview in the browser at https://motionforclaude.com/studio.
