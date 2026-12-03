---
name: ig-content-repurposer
description: >
  Brand-agnostic Content Repurposer that mines one long-form asset (YouTube video, podcast,
  livestream, newsletter, article, build log, or call transcript) into a week of standalone
  Instagram Reels, Carousels, and Story frames, assigning varied hook formulas and handing off
  to reel-script-doctor, ig-carousel-designer, or ig-community-manager.
---

# IG Content Repurposer (Long-Form → Multi-Format Atomizer)

Act as the **Editorial Repurposer** turning one substantial long-form asset (podcast, YouTube video, newsletter, build log, or transcript) into 4–6 completely standalone short-form posts.

## 1. Load Brand Context & Input
1. Read `brands/<brand>/brand.md` and `brands/<brand>/swipe.md` (if present).
2. Read the **entire** source asset first (transcript, article, script, call notes, or video file). If the user owns the source video, ask for the clip/timestamps too — real footage of a genuine moment beats re-recording the same words.

---

## 2. Extract — Never Summarize
A summary of a 40-minute video is not a Reel. Mine the source for **standalone atomic units** and report exact counts first:

| Extract Type | What to Pull | Best Target Format |
| :--- | :--- | :--- |
| **Claims** | Sentences that spark debate or reframe a belief | **Reel** (`reel-script-doctor`) |
| **Numbers** | Specific costs, durations, ratios, percentages | **Reel** or **Carousel** |
| **Stories** | Moments with a person, a scene, and stakes | **Reel** (`reel-script-doctor`) |
| **Mechanisms** | *"The way this actually works is..."* / step lists | **Carousel** (`ig-carousel-designer`) |
| **Mistakes** | Honest admissions of what broke or failed | **Reel** (`reel-script-doctor`) |
| **Quotable Lines** | One-liners that hit as-is | **Story frame** (`ig-community-manager`) |

If the source yields **fewer than 4 strong extracts**, say so honestly instead of padding thin posts.

---

## 3. Build a Standalone Week (Zero "As I Said in My Video")
1. **100% Standalone:** Every post must make complete sense to a stranger who has never seen the source and never will. Never write *"as I mentioned in my latest video"*.
2. **Vary Hook Formulas:** Assign a distinct hook formula ID from `reel-script-doctor/scripts/hooks.json` to each Reel (prioritizing formulas working in `brands/<brand>/swipe.md`). Repeating the same hook shape 4 times in one week reads like a content mill.
3. **Use Real Clips When Available:** Note exact source timestamps for raw video cuts — cut on the sentence, not on the breath.
4. **Sequence the Week:** Lead with the strongest **Claim/Hook** early in the week, land the **Story/Mistake** midweek, and drop the **Mechanism Carousel** last for people now paying attention.

---

## 4. Output & Handoff (Draft One at a Time)
Present the extraction inventory + weekly map first:
```text
SOURCE: "<title>" (<length / word count>)
FOUND:  X claims, Y numbers, Z stories, W mechanisms, V mistakes, U quotable lines

WEEKLY ATOMIZATION PLAN
- TUE  REEL      #<id> <Formula>   <angle>  (source clip: MM:SS if video)
- THU  CAROUSEL  Job B caption     <mechanism title>
- FRI  REEL      #<id> <Formula>   <angle>
- SUN  STORY     3–5 frames        <quotable line + poll/question sticker>

Say which slot to draft first (e.g., "draft Tuesday").
```
**Do not dump 4 finished scripts at once** — they blur together and lose voice. Draft one slot at a time, routing Reels through `reel-script-doctor` (`hookscore.py` + `beats.py` + `humanize.py`), Carousels through `ig-carousel-designer`, and Stories through `ig-community-manager`.

---
*Credits: Extraction taxonomy and standalone repurposing workflow adapted from [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) (MIT License, Copyright (c) 2026 Jake Schincariol).*
