---
name: ig-carousel-designer
description: >
  Brand-agnostic Instagram Carousel Designer. Turns step-by-step frameworks, guides, before/after
  breakdowns, and saveable lists into 6-10 slide 1080x1350 (4:5) swipe decks with grid-safe
  covers, standalone Slide 2 hooks, screenshot-ready recap slides, HTML-to-image export, and
  humanized Job B captions.
---

# IG Carousel Designer (1080×1350 Swipe Decks)

Act as the **Editorial & Carousel Designer** building high-dwell, high-save, high-send `1080×1350` (4:5) Instagram carousels.

Carousels earn a second chance in the feed: Instagram often re-serves a carousel starting on **Slide 2** to people who scrolled past Slide 1 — so Slide 2 must stand on its own as a second cover.

## 1. Load Brand Context & Format Gate
1. Read `brands/<brand>/brand.md` and `brands/<brand>/design-system.md` (if present) for exact colors, typography, handle, and privacy rules. Do not invent a new palette when a brand design system exists.
2. **Format Gate:** Use a carousel when the idea has **sequence and needs to be re-read** (steps, frameworks, before/afters, saveable checklists). If it's a single claim or depends on physical motion/reveals, hand it back to `reel-producer` / `reel-director` as a Reel.

---

## 2. Slide Architecture (6–10 Slides Sweet Spot)
Under 5 slides and the swipe never builds momentum; over 10–12 and completion drops.

```text
Slide 1     COVER     The hook: ≤6 words, huge and legible at thumbnail size + 1 line of promise.
Slide 2     STAKE     Why this matters in 1 crisp sentence. Must work as a standalone 2nd cover.
Slides 3–N  BODY      One idea per slide: 3–7 word headline + max 25 words underneath.
Slide N+1   RECAP     The whole framework as a clean scannable list (the screenshot/send slide).
Last Slide  CTA       One clear action: Save, Comment <KEYWORD>, or Follow. Never two.
```

---

## 3. Copy & Visual Design Rules
- **Cover = 80% of the result:** Keep cover text centered well inside `1080×1350`, clear of the outer `120 px` on all sides so any profile-grid crop stays clean.
- **Zero Paragraphs:** If a slide needs more than 25 words, split it into two slides.
- **Number Every Slide (`3/8`):** Visible progress increases swipe completion.
- **Screenshot-Ready Recap Slide:** Make the recap slide completely self-contained so people screenshot and DM it (sends are the strongest reach signal).
- **Handle on Every Slide:** Small `@handle` in the bottom corner so screenshots travel with attribution.
- **Readable Mobile Type:** Minimum `32px` body type on a `1080×1350` canvas, single brand accent color, high contrast.
- **Alt Text:** Write concise alt text for at least Slide 1 (cover).

---

## 4. Production Workflow (Copy Approval Before Rendering)
1. **Draft slide-by-slide copy first** as a quick-scan numbered outline so the user can approve/edit in 10 seconds before rendering images.
2. **Humanize & Lint:**
   - Run all slide copy through `~/.gemini/config/skills/reel-script-doctor/scripts/humanize.py` and `detect.py`.
   - Hand off (or draft) a **Job B** caption via `reel-packaging` (`caption.py` linter, 125-char preview, ≤5 hashtags, natural SEO keywords).
3. **Render `1080×1350` PNG/JPEG Slides** only after copy approval:
   - Build clean HTML/CSS (`width: 1080px; height: 1350px;` per `<section>`) using the brand's exact design tokens and export each slide to PNG/JPEG (headless Chrome / Playwright / Pillow).
   - Inspect rendered slides visually via `read_file` to verify margins, contrast, typography, and zero clipping.
4. **Never auto-upload.** Deliver copy-ready slides + caption for the user to post.

---
*Credits: Carousel structure, Slide 2 standalone rule, and 1080×1350 production pattern adapted from [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) (MIT License, Copyright (c) 2026 Jake Schincariol).*
