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
1. **Emotional Hero Frame > Desk/Laptop Shot:** Always choose a sharp, text-free, privacy-compliant frame of a **real smiling person or pet with the finished creation** over a laptop/desk shot whenever available. Keep the frame wide enough that the face is the hero.
2. **Profile Grid Cohesion vs. Collab Reel Styling:** Even when a collab (`@brandA × @brandB`) or diversification reel uses neutral black-pill styling *inside the video*, **keep the profile cover aligned with the channel's canonical design system** by default so the profile grid stays visually cohesive — only break grid color consistency if the user explicitly requests it.
3. **3:4 Grid Crop (`Y = 240–1680` on `1080×1920`):** Both the hero subject AND the entire text hierarchy must sit inside the 3:4 profile grid crop:
   - **Top Eyebrow Badge:** 3–6 uppercase words signaling the topic/category at thumbnail size.
   - **Bottom Headline:** 4–7 words stating the payoff or emotional hook (never overlapping the hero face or paws/hands).
   - **Subline:** 2–3 short metadata tags ending in `@handle` (or `@brandA × @brandB` for collabs).
4. **Sync With Final Story:** Never leave outdated angles (e.g., old pricing/cost hooks or old CTA hooks) on the cover after the script evolves.
5. **Alt Text:** Write 1 concise sentence of alt text for the cover (read by screen readers and Instagram indexing).
6. **Mandatory Visual QA:** Open the rendered cover PNG via `read_file` and verify privacy, contrast, typography consistency, and zero overlap with faces or hero objects.

---

## 3. Caption & Pinned First Comment (`caption.txt`)
1. **Pick Job A vs. Job B First:**
   - **Job A (Reel already carries the hook):** Do not fight the video with a competing hook. Line 1 echoes the reel's opening mirror or states the ask plainly, followed by concise context and natural search terms.
   - **Job B (Carousel / photo where caption is the content):** Line 1 *is* the hook — concrete, short, ending cleanly before the 125-char cut.
2. **Line 1 (<125 chars, ideally <100 chars):** Must land completely above Instagram's `... more` fold (verified via `caption.py`'s feed-preview box). Never open with a greeting, hashtag, or emoji.
3. **Body (2–4 tight paragraphs) + Natural Search Terms:** Instagram search indexes caption text more heavily than hashtags. Weave 2–3 natural search phrases into normal sentences (and pass them via `--keywords` to `caption.py`). Never paste raw URLs in captions (they aren't clickable).
4. **One Clear Primary Ask + Giveaway Completeness:**
   - Primary CTA must match the exact on-screen CTA word-for-word in intent.
   - If the post includes a giveaway, **explicitly state the winner date, selection method (e.g., at random), and shipping/fulfillment scope** (e.g., `US shipping on me`).
   - If the reel has a Part 2 teaser, place `Follow for Part 2 — <tease>` cleanly in the caption so the on-screen CTA stays single-purpose.
5. **Hashtags (Max 5 — Audience-Bridge `3 + 2` Split):** Instagram capped hashtags at **5 per post** (Dec 2025). Never use filler tags (`#viral`, `#fyp`, `#explorepage`, `#reels`) or burn a slot on the account's own handle. On crossover reels, **push back on rigid single-niche default hashtag sets** — argue for a **`3 + 2` split** (3 core craft tags + 2 topic/cultural discovery tags, e.g., `#3dprinting #3dprintedtoys #bambulab #vadivelu #tamilcinema`). If the brief specifies exact clean caption copy without hashtags, follow the brief verbatim.
6. **Lint & Humanize:** Run `humanize.py` + `detect.py` + `caption.py` (skip overwriting verbatim user-locked captions, just audit). Fix every `FAIL` and address every `WARN` explicitly before delivering.
7. **Pinned First Comment & AI Disclosure:** Always provide a ready-to-paste pinned first comment. When real physical objects were filmed (e.g., 3D prints made from an AI-reconstructed model), disclose the AI modeling step honestly in the pinned comment rather than misapplying a "Made with AI" media label unless photorealistic AI imagery/video is shown.

---

## 4. Packaging Self-Eval Gate (DO NOT DELIVER PACKAGE IF…)
Before handing off the cover and caption, verify every item passes:
- [ ] **Best Hero Cover:** Uses the strongest real-world emotional shot (not a laptop/desk shot when a real human/pet hero exists).
- [ ] **Grid-Safe & Face-Clear:** Entire cover hierarchy fits inside `Y = 240–1680` with zero text touching faces or hero subjects.
- [ ] **Palette Matches Intent:** No forced off-theme brand colors on a collab/diversification reel (neutral in-video pills + canonical grid cover when appropriate).
- [ ] **Cover-vs-Timeline Copy Sync:** Cover and build script carry **zero stale spec/cost hooks** from earlier drafts once the final cut shifts to story-first framing.
- [ ] **CTA & Giveaway Parity:** Caption CTA matches on-screen CTA; any giveaway includes winner date + selection method + shipping scope.
- [ ] **Pinned Comment Included:** Ready-to-paste pinned first comment (with honest workflow/AI disclosure if applicable) is delivered alongside `caption.txt`.

---
*Credits: `caption.py`, Job A/B caption framework, 125-char truncation check, and 5-hashtag SEO rules adapted from [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) (MIT License, Copyright (c) 2026 Jake Schincariol).*
