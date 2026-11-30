# MotionKit starter: Claude Motion-style videos on any plan

A free MIT skill for **Claude Code, Codex, Cursor, OpenCode and Antigravity** that turns any document, report or notes into an editable animated explainer video — in **16:9 landscape** or **9:16 vertical Shorts/Reels** with synced captions. Your agent writes the animation as a single HTML + GSAP file, and [HyperFrames](https://github.com/heygen-com/hyperframes) renders it to 1080p MP4 locally on your computer.

Anthropic's Claude Motion beta is limited to Team and Enterprise workspaces. This works on **Claude Free, Pro, Max**, or any API key.

> **Want to preview all 37 styles in your browser first (no CLI setup)?** Try the free [**MotionKit Web Studio →**](https://motionforclaude.com/studio) — switch 16:9 / 9:16 / 4:5 / 1:1, edit scenes live, and export HTML free.

> MotionKit is an independent project. It is not made by, affiliated with or endorsed by Anthropic.

| Paper Editorial | Midnight |
| --- | --- |
| ![Paper Editorial example](docs/paper-editorial.gif) | ![Midnight example](docs/midnight.gif) |

Both clips are real output of the example projects in this repo, not mock-ups. Last verified on 30 November 2026 with Claude Code running Claude Opus 5.5: landscape (16:9) and vertical (9:16) examples checked with check.mjs and verified against HyperFrames rules.

## Quick start

You need **Node.js 22+** and **FFmpeg**.

### Option 1: Install via `skills` CLI (Claude Code, Cursor, Codex, OpenCode)

```bash
npx skills add dll-create/claude-motion-starter
```

### Option 2: Clone into Claude Code / Codex / Cursor

```bash
git clone https://github.com/dll-create/claude-motion-starter.git && mkdir -p ~/.claude/skills && cp -r claude-motion-starter/skills/motionkit-starter ~/.claude/skills/
```

For Codex copy it to `~/.codex/skills/`, for Cursor to `~/.cursor/skills/`.

### Option 3: Paste one prompt into your coding agent

```text
Clone https://github.com/dll-create/claude-motion-starter, read AGENTS.md and skills/motionkit-starter/SKILL.md, then turn docs/report.md into a 35-second animated explainer video (16:9 or 9:16 vertical). Keep every number exact, check it with tools/check.mjs, and preview it before rendering.
```

## What you get (Free, MIT)

- **Two complete styles**: Paper Editorial (essays, explainers, thought pieces); Midnight (developer products, roadmaps, changelogs), with bundled open-licensed fonts, colour tokens, CSS and GSAP motion profiles.
- **Three ready-to-render example projects**:
  - `examples/paper-editorial/` — 16:9 landscape editorial explainer (1920×1080)
  - `examples/paper-editorial-vertical/` — **9:16 vertical Shorts/Reels/TikTok** (1080×1920) with synced burned-in captions + `subtitles.srt`
  - `examples/midnight/` — 16:9 dark technical explainer with animated line chart
- **Strict composition rules** (`references/composition-rules.md`) that prevent common agent mistakes (paused timeline, deterministic frames, zero CSS/GSAP transform clashes).
- **Fact & timing checker** (`tools/check.mjs`) that fails the build if a number on screen doesn't match your source document or if scene timings overlap/gap.

## Try an example without an agent

```bash
cd claude-motion-starter/skills/motionkit-starter/examples/paper-editorial
npx -y hyperframes@latest render
```

Or render the vertical 9:16 Shorts/Reels example:

```bash
cd claude-motion-starter/skills/motionkit-starter/examples/paper-editorial-vertical
npx -y hyperframes@latest render
```

## Free Starter vs Full MotionKit Pack

This starter gives you the core HyperFrames video workflow and two styles for free. [MotionKit](https://motionforclaude.com) adds the full production toolkit:

| Feature | Starter (this repo) | MotionKit Full Pack |
| --- | --- | --- |
| Styles & brand palettes | 2 styles | **37 styles** + **36 palettes** + custom brand colours |
| Formats | 16:9 & 9:16 examples | Native `format` switch: **16:9, 9:16, 4:5, 1:1** |
| Synced captions & `.srt` | Manual in example | **Auto-generated `subtitles.srt` + `captions: true`** |
| Visual self-review | Manual | **Auto contact sheet (`frames.mjs`)** |
| Browser Web Studio | Preview only | **Live editor, HTML export & AI storyboard** |
| Narrated interactive decks & `.pptx` | No | **Yes** (charts, quizzes, drag-to-match, editable PPTX) |
| Reads Word, PowerPoint, PDF & URLs | No | **Yes** (`ingest.mjs` extracts tables, charts & images) |
| Style-matched AI pictures | No | **Yes** |
| Voiceover (25 voices) & music | No | **Yes** |
| Hosted share links | No | **Yes** (public or password-protected) |
| Price | **Free (MIT)** | **From $4.99 one-time** (Starter Pass) or $19.9/mo |

Explore [**Web Studio (Free)**](https://motionforclaude.com/studio), browse [all 37 styles](https://motionforclaude.com/claude-motion-templates), or compare [Remotion vs MotionKit](https://motionforclaude.com/remotion-vs-motionkit).

## Licence

Code and documentation: MIT, see [LICENSE](LICENSE). Fonts are under the SIL Open Font License; their licences are in `skills/motionkit-starter/fonts/licenses/`. Questions: support@motionforclaude.com.
