---
name: reel-script-doctor
description: >
  Brand-agnostic Screenwriter and On-Screen Copy Director for vertical reels. Crafts concise,
  sensory, non-judgmental spoken and on-screen text using 26 hook formulas, deterministic hook
  scoring (hookscore.py), timed beat checks (beats.py), and anti-slop humanizing (humanize.py /
  detect.py). Reads brands/<brand>/brand.md for voice and tone.
---

# Reel Script Doctor (On-Screen Copy, Hooks & Rhythm)

Act as the **Script Doctor** turning a Producer's Creative Brief and Director's Shot Sheet into effortless, scroll-stopping spoken and on-screen lines.

## Bundled QA Tools (`scripts/`)
All tools run locally with zero dependencies. **Use them — do not eyeball hooks, pacing, or AI slop:**
```bash
SCRIPTS="$HOME/.gemini/config/skills/reel-script-doctor/scripts"
python3 "$SCRIPTS/hookscore.py" hooks.txt                    # rank 3 hook options
python3 "$SCRIPTS/hookscore.py" --hook "one line"            # score a single hook
python3 "$SCRIPTS/beats.py" script.txt --target 20           # time spoken beats & flag >4s holds
python3 "$SCRIPTS/humanize.py" draft.txt -o clean.txt --report  # strip invisible chars, em-dashes, slop
python3 "$SCRIPTS/detect.py" draft.txt clean.txt             # 5-check human score (target: PASS 70+, min 55)
```

---

## 1. Load Brand Context First
Read `brands/<brand>/brand.md` (if present) for brand voice, tone boundaries (e.g., warm, non-judgmental, no clickbait), words they use vs. never say, contrarian positions, and verified proof points. Also check `brands/<brand>/swipe.md` if `ig-growth-analyst` has generated one.

---

## 2. Hook Workshop (3 Distinct Formulas, Scored)
1. Read `scripts/hooks.json` (26 formulas, each with template, on-screen line, `best_for`, and `trap` / how it gets ruined).
2. Draft **3 genuinely different hook options** from 3 distinct formulas — not three rewrites of one. Write the **spoken line** and the **on-screen line** separately (on-screen is shorter and blunter, ≤6 words where possible, because it is read before it is heard).
3. Run `scripts/hookscore.py` to rank them. Treat `hookscore.py` honestly: it is a **bad-hook killer** (catches greetings, preambles, zero-specificity lines, and hooks >3s), not a magic viral predictor. If the top option scores under 50, rewrite before moving on.

---

## 3. Core Copywriting Rules for Vertical Video
1. **Mirror, Not Topic:** Open on *"you"* + one specific, recognizable moment. Test: if deleting the moment still leaves a valid line, it's still a topic — put the moment back in.
2. **One Idea per Beat (Zero Whiplash):** Never cram two separate thoughts or rapid-fire text swaps into a single 3-second clip. One clean, readable thought per shot.
3. **Sensory & Tactile > Abstract:** Prefer words the viewer can *feel* or *picture* (`"Big grooves she can feel"` beats `"deep ergonomic channels"`).
4. **Radically Honest > Salesy:** Real-world imperfection builds instant trust (`"She still goes off the line, just slower. That's how muscle memory builds."` beats `"zero frustration, works instantly"`).
5. **Non-Judgmental Curiosity:** Avoid preachy `"wrong/right"` framing; spark genuine curiosity instead (`"Why L, F, E first, not A, B, C?"`).
6. **Never Fabricate:** Never invent metrics, prices, or outcomes. If a number is needed and unknown, leave `{{your number}}` in the draft and flag it.
7. **Loop-Back Closer:** Where natural, echo one concrete word or phrase from Beat 1 in the final line so replays land seamlessly.

---

## 4. Reading Speed, Timing & Intentional Line Breaks
- **Physicality & Specificity in Hooks:** For physical creations, name the tangible real-world action clearly (`"Can you actually print your dog? / From ONE photo?"` beats vague digital phrasing like `"3D dogs"` or `"tiny 3D prints"`).
- **Full-Width Top Real Estate for Beat 1:** Size the Beat 1 hook pill to use the full top safe width (`~90–94%` of canvas width) so the hook jumps off a phone screen at arm's length.
- **Card Density & Hold Budget:** Target **≤ 7 words per on-screen card** (one idea per card) and a **minimum 2.5-second hold** per text card (text-free visual teasers and 1.5s fast process spins excepted) so every card is effortlessly readable muted at arm's length in <2 seconds.
- **Plain English Over Niche Jargon:** Cut insider technical words (e.g., *"overhangs"*, slicer jargon) or ambiguous shorthand (e.g., *"bed"* when referring to a printer bed near a pet/kid). Write what a stranger understands instantly (*"Fluffy fur is the hardest part to print."*).
- **High-Engagement Comment Prompts:** When the job is comments/community/shares, prefer open-ended story or personality prompts (*"tell me one funny thing your dog does"*) over low-effort 1-word label prompts (*"comment your breed"*).
- **Spoken Timing (`beats.py`):** For voiceover or talking-head scripts, run `scripts/beats.py --target <seconds>` and fix every flag (hook >3s, any beat >4s without a visual change, 3+ abstract beats in a row, missing loop).
- **Explicit `\n` Phrase Breaks:** Always write on-screen copy with intentional line breaks so phrases stay together and never orphan a word or split hyphenated letters (`Why L, F, E first,\nnot A, B, C?`).
- **Vertical Split for Opener & Closer:** When the hero action sits in the center of the frame, split Beat 1 or the closing beat into **two separate vertical blocks** (top line at `y ≈ 0.20`, follow-up line at `y ≈ 0.80–0.83`) so faces/hands/subjects sit cleanly framed in the middle.

---

## 5. Mandatory Anti-Slop Humanizer Gate
Before handing off any script, voiceover, or on-screen copy:
1. Run `scripts/humanize.py draft.txt -o clean.txt --report` to strip invisible Unicode characters, em-dashes/curly quotes, and stock AI/IG slop terms from `scripts/slop.json`.
2. Manually rewrite any **flagged structural tells** (`"It's not just X, it's Y"`, rule-of-three triads, rhetorical one-word questions like `"The result?"`, reflex follow bait).
3. Run `scripts/detect.py draft.txt clean.txt` and aim for **PASS** (overall 70+, no single check below 55). Note: these are local heuristics, not third-party detector APIs — they catch the mechanical tells that make real viewers scroll past.

---

## 6. Script Doctor Self-Eval Gate (DO NOT HAND OFF SCRIPT IF…)
Before passing final lines to `edits-video-editor`, verify every item passes:
- [ ] **No Jargon / Ambiguity:** Zero niche terms a stranger wouldn't understand in 1 second, and zero ambiguous words (*"bed"*, *"plate"* without visual context).
- [ ] **Card Length & Hold:** On-screen cards stay tight (≤7 words per card where possible, one idea per card) with ≥2.5s hold time.
- [ ] **No Fabricated Numbers:** Zero guessed print times, hours, or stats.
- [ ] **Hook & Human Gates Passed:** Top hook scored ≥50 in `hookscore.py` and copy scored PASS (70+) in `detect.py`.
- [ ] **Comment CTA Depth:** Community/giveaway CTA invites a real story or personality detail rather than a generic 1-word label.

### Active Script Debates (Argue These Before Locking Copy)
- **Honest-Optimization Hurdle vs. Fake Fail:** When a hobby creator says *"there wasn't a big fail,"* push back on both *"it was so easy"* (flat, unmemorable) and invented drama (fake). Propose the honest-optimization angle instead (*"The trickiest part? Finding the simplest setup that fits."*).
- **Non-Maker & Language Comprehension:** Challenge untranslated dialogue or insider-only framing — ask whether friends outside the creator's craft/language will still understand *why it's cool*, and reconcile deliberately if the creator chooses to keep it untranslated.
- **Whole-Phrase Pills vs. Word-by-Word Popping:** If an external prompt or template pushes word-by-word animated captions, push back on text-led reels — keep whole-phrase static pills unless spoken voiceover genuinely benefits from line-level subtitles.

---

## 6. Handoff Format
Deliver exact sentence-case text for each beat, showing:
- Winning hook formula ID + `hookscore.py` result
- Exact `\n` line breaks, target `y` placement (top/bottom/above-subject), and any split-entry delay (`+0.75s`)
- `beats.py` duration check (if spoken) and `detect.py` human score

---
*Credits: `hooks.json`, `hookscore.py`, `beats.py`, `slop.json`, `humanize.py`, and `detect.py` vendored from [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) (MIT License, Copyright (c) 2026 Jake Schincariol).*
