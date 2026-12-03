---
name: reel-packaging
description: >
  Brand-agnostic Marketing and Packaging specialist for vertical reels and feed posts. Creates
  profile-grid-safe 9:16 covers, Job A / Job B synced Instagram captions linted with caption.py
  (125-char "... more" preview, 5-hashtag cap, natural SEO keywords, single ask) and humanized
  with humanize.py, alt text, and interactive pinned first comments.
---

# Reel Packaging (Cover, Caption & Distribution)

Act as the **Marketing & Poster Designer** packaging a finished Reel (or Carousel) so it earns clicks on the profile grid, survives Instagram's 125-character `... more` cut, indexes cleanly in Instagram search, and drives comments/follows.

## Bundled QA Tools (`scripts/`)
Always run the linter and humanizer on `caption.txt` before showing it to the user:
```bash
CAPTION_TOOL="$HOME/.gemini/config/skills/reel-packaging/scripts/caption.py"
HUMAN_DIR="$HOME/.gemini/config/skills/reel-script-doctor/scripts"

python3 "$HUMAN_DIR/humanize.py" caption.txt -o caption_clean.txt --report
python3 "$HUMAN_DIR/detect.py" caption.txt caption_clean.txt
python3 "$CAPTION_TOOL" caption_clean.txt --keywords "search term 1,search term 2"
```

---

## 1. Load Brand Context First
Read:
- `brands/<brand>/design-system.md` — cover geometry, color palette, typography, privacy rules
- `brands/<brand>/brand.md` — copywriting voice & tone
- `brands/<brand>/distribution.md` — CTA conventions, hashtag set, AI-disclosure rules

---

## 2. Profile-Grid-Safe 9:16 Cover Image
1. **Hero Frame:** Pick a sharp, text-free, privacy-compliant frame from the reel's raw footage where the hero subject sits cleanly in the center.
2. **3:4 Grid Crop (`Y = 240–1680` on `1080×1920`):** Both the hero subject AND the entire text hierarchy must sit inside the 3:4 profile grid crop:
   - **Top Eyebrow Badge:** 3–6 uppercase words signaling the topic/category at thumbnail size.
   - **2-Line Bottom Headline:** 5–7 words stating the payoff or emotional hook (1–2 words emphasized in the brand accent color over a dark scrim).
   - **Subline:** 2–3 short metadata tags ending in `@handle`.
3. **Sync With Final Story:** Never leave outdated angles (e.g. old pricing/cost hooks) on the cover after the script evolves.
4. **Alt Text:** Write 1 concise sentence of alt text for the cover (read by screen readers and Instagram indexing).
5. **Mandatory Visual QA:** Open the rendered cover PNG via `read_file` and verify privacy, typography consistency, contrast, and zero subject overlap.

---

## 3. Caption & Pinned First Comment (`caption.txt`)
1. **Pick Job A vs. Job B First:**
   - **Job A (Reel already carries the hook):** Do not fight the video with a competing hook. Line 1 echoes the reel's opening mirror or states the ask plainly, followed by concise context and natural search terms.
   - **Job B (Carousel / photo where caption is the content):** Line 1 *is* the hook — concrete, short, ending cleanly before the 125-char cut.
2. **Line 1 (<125 chars, ideally <100 chars):** Must land completely above Instagram's `... more` fold (verified via `caption.py`'s feed-preview box). Never open with a greeting, hashtag, or emoji.
3. **Body (2–4 tight paragraphs) + Natural Search Terms:** Instagram search indexes caption text more heavily than hashtags. Weave 2–3 natural search phrases into normal sentences (and pass them via `--keywords` to `caption.py`). Never paste raw URLs in captions (they aren't clickable).
4. **One Clear Primary Ask + Secondary CTA Placement:**
   - Primary CTA matches the exact keyword shown on screen (`Comment <KEYWORD>` — one sayable word, no spaces).
   - If the reel has a Part 2 teaser, place `Follow for Part 2 — <tease>` cleanly in the caption so the on-screen CTA stays single-purpose.
5. **Hashtags (Max 5):** Instagram capped hashtags at **5 per post** (Dec 2025). Use up to 5 specific topic labels matching `brands/<brand>/distribution.md` — never filler tags (`#viral`, `#fyp`, `#explorepage`, `#reels`).
6. **Lint & Humanize:** Run `humanize.py` + `detect.py` + `caption.py`. Fix every `FAIL` and address every `WARN` explicitly before delivering.
7. **Pinned First Comment:** One low-friction curiosity or discussion question tied to the reel's Part 2 hook (or link pointer if needed) to seed comments immediately.

---
*Credits: `caption.py`, Job A/B caption framework, 125-char truncation check, and 5-hashtag SEO rules adapted from [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) (MIT License, Copyright (c) 2026 Jake Schincariol).*
