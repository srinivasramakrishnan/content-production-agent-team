# Content Production Agent Team

A team of 10 AI agent skills that run Instagram and short-form content production from start to finish. Each skill has one clear job, like a small creative team.

Works for any brand or niche. **Nothing gets auto-posted, auto-commented, or scraped.** The team researches, scripts, edits your timeline locally in the Instagram Edits app, checks your copy, and packages everything. You review and hit publish.

## What you can get out of this

- **Turn raw clips into a finished Reel in Instagram Edits.** Audit your footage, enforce privacy crops, cut a tight 15 to 22 second edit, place clean on-screen text, add light motion, pick and loop music cleanly under the 60 second limit, place sparse sound effects, and check rendered frames before you export.
- **Stop guessing what to make next.** Measure which of your past posts actually beat your own average, build a niche swipe file ranked by outlier multiple, and score your profile out of 100 so views actually turn into follows.
- **Write hooks and captions that sound human.** Test three hook formulas before you shoot, check spoken timing beat by beat, strip AI clichés and invisible characters, and preview the exact 125 characters Instagram shows before `... more`.
- **Ship more than Reels.** Turn step-by-step ideas into 1080x1350 Carousels, plan daily 3 to 7 frame Stories that start real DMs, and turn one long video, podcast, or newsletter into a full week of standalone posts.
- **Stay on top of comments and DMs.** Sort incoming comments by priority (and spot audience questions that should become your next Reel), draft thoughtful daily comments on other accounts, and write keyword-delivery or collab DMs without sounding like a bot.

## Meet the team (`skills/`)

| Team | Skill | What it helps you do |
| :--- | :--- | :--- |
| **Strategy** | `ig-growth-analyst` | Audit past posts, research niche outliers (`swipe.py`), and score your profile out of 100 (`rubric.json`). |
| **Strategy** | `reel-producer` | Plan your weekly posting mix, lock each post's single goal, plan Part 2 continuity, and run a final 5-point check before export. |
| **Video & Audio** | `reel-director` | Review raw clips, enforce framing and privacy rules, set pacing, and write a beat-by-beat Shot Sheet. |
| **Video & Audio** | `reel-script-doctor` | Draft spoken and on-screen copy using 26 hook formulas (`hooks.json`), score hooks (`hookscore.py`), check timing (`beats.py`), and strip AI tells (`humanize.py`, `detect.py`). |
| **Video & Audio** | `edits-video-editor` | Build the actual timeline in the Instagram Edits desktop app: clips, speed, transitions, typography, keyframes, and frame-by-frame visual checks. |
| **Video & Audio** | `edits-sound-designer` | Pick music from the Edits library, respect the 60 second licensed-audio cap, loop clean intros before vocals enter, align cuts to beats, and add sparse SFX last. |
| **Multi-Format** | `ig-carousel-designer` | Turn frameworks and checklists into 6 to 10 slide 1080x1350 swipe decks with a standalone Slide 2 and a screenshot-ready recap slide. |
| **Multi-Format** | `ig-content-repurposer` | Pull standalone claims, numbers, stories, and steps out of one long video, podcast, or article to build a week of posts. |
| **Packaging** | `reel-packaging` | Build profile-grid-safe 9:16 covers, write and lint captions (`caption.py`, 5-hashtag cap, search terms, single ask), add alt text, and draft the pinned first comment. |
| **Community** | `ig-community-manager` | Triage incoming comments (routing great questions back as Reel ideas), write daily outbound comments, draft keyword or collab DMs, and script daily Stories. |

## Built-in local checks (no API keys, no installs)

Six lightweight Python scripts run locally on your machine before you film or post:

- `hookscore.py` ranks hook options and catches weak openers (greetings, preambles, vague lines).
- `beats.py` times your script and flags long hooks, static beats over 4 seconds, and flat endings.
- `humanize.py` and `detect.py` remove invisible characters, em dashes, and stock AI phrases, then score how natural the draft reads.
- `caption.py` shows the exact 125 character feed preview, checks the 5 hashtag limit, verifies your search keywords, and ensures you only make one ask.
- `swipe.py` ranks niche reels by how far each beat its own account's median views and tags the hook formula used.

## Use it for any brand

Keep your brand voice, visual style, and rules in your own project folder so the skills stay reusable across accounts:

```text
brands/<your-brand>/
├── brand.md          # Audience, voice, words you use/avoid, contrarian takes, real proof, privacy rules
├── design-system.md  # Colors, fonts, safe zones, cover and carousel specs
├── strategy.md       # Strategy notes and past account insights
├── distribution.md   # CTAs, hashtags (max 5), disclosure rules
├── swipe.md          # Monthly niche swipe file (from ig-growth-analyst)
└── log.md            # Posted content and hook formula history
```

## Credits & License

This repository is licensed under the **[MIT License](LICENSE)** (Copyright (c) 2026 Srinivas Ramakrishnan).

It brings together two parts:

- **Original studio workflow & Edits MCP production:** The 10-role studio structure, `reel-director`, `edits-video-editor`, `edits-sound-designer`, privacy and frame-check gates, and swappable Brand Context Packs.
- **Vendored scripts & Instagram frameworks:** The six local Python tools (`hookscore.py`, `beats.py`, `humanize.py`, `detect.py`, `caption.py`, `swipe.py`), JSON configs (`hooks.json`, `slop.json`, `rubric.json`), and Instagram analytics, profile, carousel, repurposing, and community workflows are adapted from **[Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill)** by Jake Schincariol ([opusjake.ai](https://opusjake.ai)), used under the **MIT License**.

See [LICENSE](LICENSE) for this repository's MIT License and [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) for third-party copyright notices.
