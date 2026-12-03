# Content Production Agent Team

A brand-agnostic, studio-inspired team of **10 specialist AI agent skills** for end-to-end Instagram & short-form content production — combining **Instagram Edits MCP video/VFX/audio production**, **deterministic local Python QA scripts**, **multi-format creation** (Reels, Carousels, Stories, Repurposing), and **post-publish community conversion**.

Nothing is auto-posted, auto-commented, or scraped. Agents research, script, edit locally, lint, and package; humans approve and publish.

## Studio Org Chart (`skills/`)

### Strategy & Research
1. **`ig-growth-analyst`** — Quantitative post-mortems (`outlier multiple`, `sends/reach`, `hold@3s`), monthly niche outlier swipe files (`swipe.py`), and 100-point profile conversion audits (`rubric.json`).
2. **`reel-producer`** — Showrunner & Weekly Slate Planner: plans the weekly mix (*Proof / Teach / Opinion / Story / Offer*), locks each post's single-job Creative Brief, plans Part 2 continuity, and runs the 5-role pre-export audit.

### Video & Audio Production
3. **`reel-director`** — Director: audits raw clips, enforces brand framing & privacy rules, sets `15–22s` pacing, and writes the beat-by-beat Shot Sheet.
4. **`reel-script-doctor`** — Screenwriter: crafts concise, sensory spoken & on-screen copy using 26 hook formulas (`hooks.json`), deterministic hook scoring (`hookscore.py`), timed beat checks (`beats.py`), and anti-slop humanizing (`humanize.py` / `detect.py`).
5. **`edits-video-editor`** — Lead Editor & VFX Artist (Edits MCP): `~/Movies` staging, timeline assembly, restraint-first keyframes (Ease Out flips, `100→130→100%` punch-ins), brand typography (`animation: none`), and mandatory `captureFrame` visual QA.
6. **`edits-sound-designer`** — Music Supervisor & Sound Designer (Edits MCP): IG catalog search, 60s licensed-audio limit handling, seamless instrumental-intro looping before vocals enter, beat-density beat-cut alignment, and sparse SFX added last.

### Multi-Format Production
7. **`ig-carousel-designer`** — Builds 6–10 slide `1080×1350` (4:5) swipe decks with grid-safe covers, standalone Slide 2 hooks, ≤25 words/slide, screenshot-ready recap slides, and HTML-to-image export.
8. **`ig-content-repurposer`** — Mines long-form assets (YouTube videos, podcasts, newsletters, build logs, transcripts) into a week of standalone Reels, Carousels, and Story frames.

### Packaging & Community
9. **`reel-packaging`** — 3:4 profile-grid-safe covers, Job A / Job B captions linted with `caption.py` (125-char `... more` preview, 5-hashtag cap, natural SEO keywords, single ask), alt text, and pinned first comments.
10. **`ig-community-manager`** — Post-publish growth & conversion: incoming comment triage (routing `QUESTION → REEL` ideas back to `reel-producer`), daily outbound commenting across 9 types, keyword/warm/collab DMs (max 2 follow-ups), and daily 3–7 frame Stories with sticker DM funnels.

## Swappable Brand Context Packs

Keep brand identity, voice, colors, typography, privacy rules, verified proof, and strategy logs separate in your project workspace under `brands/<your-brand>/`:

```text
brands/<your-brand>/
├── brand.md          # Audience, voice, words used/never said, contrarian positions, verified proof, privacy rules
├── design-system.md  # Palette, fonts, safe zones, cover & carousel specs
├── strategy.md       # Strategy log pointer & account insights
├── distribution.md   # Funnels, hashtags (max 5), disclosure rules
├── swipe.md          # Monthly niche outlier swipe file (written by ig-growth-analyst)
└── log.md            # Posted reels & hook formula history (read by reel-producer & ig-growth-analyst)
```

## Credits & Attribution

This repository combines two bodies of work:
- **Original Studio Architecture & Edits MCP Pipeline:** Multi-role studio handoffs, `reel-director`, `edits-video-editor`, `edits-sound-designer`, privacy/visual QA gates, and swappable Brand Context Packs.
- **Vendored QA Scripts & Instagram Frameworks:** The zero-dependency Python QA scripts (`hookscore.py`, `beats.py`, `humanize.py`, `detect.py`, `caption.py`, `swipe.py`), JSON configs (`hooks.json`, `slop.json`, `rubric.json`), and Instagram analytics, profile, carousel, repurposing, and community workflows are vendored and adapted from **[Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill)** by Jake Schincariol ([opusjake.ai](https://opusjake.ai)), used under the **MIT License**.

See [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) for the full MIT license text and copyright notice.
