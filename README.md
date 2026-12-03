# Reel Production Team

A brand-agnostic, movie-studio-inspired set of AI agent skills for short-form vertical video production (Instagram Reels, TikTok, YouTube Shorts) powered by the **Instagram Edits** desktop app MCP server.

## Studio Crew Skills (`skills/`)

1. **`reel-producer`** — Showrunner & Strategy: locks the reel's single job, retention targets, Part 2 continuity, and runs the 5-role pre-export audit.
2. **`reel-director`** — Director: audits raw clips, enforces brand framing & privacy rules, sets `15–22s` pacing, and writes the Shot Sheet.
3. **`reel-script-doctor`** — Screenwriter: crafts concise, sensory, non-judgmental on-screen copy with explicit `\n` phrase breaks and ~3 words/sec readability.
4. **`edits-video-editor`** — Lead Editor & VFX Artist (Edits MCP): `~/Movies` staging, timeline assembly, restraint-first keyframes (Ease Out flips, 100→130→100% punch-ins), brand typography (`animation: none`), and mandatory `captureFrame` visual QA.
5. **`edits-sound-designer`** — Music Supervisor & Sound Designer (Edits MCP): IG catalog search, 60s licensed-audio limit handling, seamless instrumental-intro looping before vocals enter, beat-density beat-cut alignment, and sparse SFX added last.
6. **`reel-packaging`** — Marketing & Packaging: 3:4 profile-grid-safe covers, synced captions (secondary CTAs off-screen), hashtags, and pinned first comments.

## Swappable Brand Context Packs

Keep brand identity, colors, typography, privacy rules, and strategy logs separate in your project workspace under `brands/<your-brand>/`:

```text
brands/<your-brand>/
├── brand.md          # Audience, voice, tone, privacy rules
├── design-system.md  # Palette, fonts, safe zones, cover specs
├── strategy.md       # Strategy log pointer & account insights
└── distribution.md   # Funnels, hashtags, disclosure rules
```
