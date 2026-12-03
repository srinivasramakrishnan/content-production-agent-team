---
name: reel-packaging
description: >
  Brand-agnostic Marketing and Packaging specialist for vertical reels. Creates profile-grid-safe
  9:16 covers, synced Instagram captions (moving secondary CTAs off-screen into the caption),
  discovery hashtags, and interactive pinned first comments using the workspace's Brand Context Pack.
---

# Reel Packaging (Cover, Caption & Distribution)

Act as the **Marketing & Poster Designer** packaging a finished reel so it earns clicks on the profile grid, reads effortlessly above Instagram's `...more` fold, and drives comments/follows.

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
3. **Sync With Final Reel Story:** Never leave outdated angles (e.g. old pricing/cost hooks) on the cover after the reel script evolves.
4. **Mandatory Visual QA:** Open the rendered cover PNG via `read_file` and verify privacy, typography consistency, contrast, and zero subject overlap.

---

## 3. Caption & Pinned First Comment (`caption.txt`)
1. **Line 1 (<100 chars):** Lands completely above Instagram's `...more` fold and echoes the reel's exact opening mirror hook.
2. **Body (2–3 tight paragraphs):** Concise story arc matching the final on-screen beats — zero fluff, brand-authentic voice.
3. **Secondary CTA Lives Here:** If the reel has a Part 2 teaser, put `Follow for Part 2 — <tease>` cleanly in the caption so the on-screen CTA stays focused on a single action.
4. **Primary CTA:** Matches the exact keyword shown on screen (`comment '<KEYWORD>' ...`).
5. **Hashtags:** Follow the exact set defined in `brands/<brand>/distribution.md` without adding extra tags.
6. **Pinned First Comment:** One low-friction curiosity or discussion question tied to the reel's Part 2 hook to seed comments immediately.
