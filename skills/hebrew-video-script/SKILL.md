---
name: hebrew-video-script
description: >-
  Write a Hebrew script for a short vertical video (Reels, TikTok, Shorts, 15-90 seconds) to be said out loud on camera, in natural spoken Israeli Hebrew. Use when the user asks for "תסריט לרילס", "תסריט לטיקטוק", "טקסט לסרטון", "מה להגיד בסרטון", "short video script in Hebrew". Not for full AI films (ai-video-directing) or avatar tutorial production (avatar-explainer).
user-invocable: true
argument-hint: '"topic" [--length 15s|30s|60s|90s] [--gender male|female] [--show-score]'
allowed-tools:
- Read
- Write
- AskUserQuestion
---

# Hebrew Short Video Script

## Type rules
- **Length by time:** about 2.5 spoken words per second. 30s ≈ 75 words, 60s ≈ 150 words. Default 45-60 seconds.
- **Hook in the first 3 seconds** (first sentence, under 10 words): a surprising claim, a question that hurts, or "ככה עושים X ב-Y שניות". No "היי לכולם", no introducing yourself.
- **Written for the ear, not the eye.** Spoken register: short sentences, one idea each. Words that are easy to say. No parentheses, no lists, no symbols, no abbreviations. Numbers written as they are said.
- **Spoken Hebrew is allowed and wanted:** "תקשיבו", "רגע", "שימו לב", "בקיצור". Keep it as the writer really talks.
- **Rhythm:** a beat change every 5-8 seconds (new point, new example, a question).
- **Ending:** one call to action that fits the video (follow, comment a word, save). Short.
- **Format:** plain lines, one line per spoken sentence. Add a short visual note in square brackets only where it helps the shot, e.g. [מראה את המסך]. Say which parts are on-screen text only if the user asks.
- Em-dash and other Tier 1 bans still apply.

## How to write it

1. Read `../../core/core.md` (relative to this skill's base directory) and follow its Generation Pipeline, Tier 1 bans and self-audit loop. Ignore its content-type detection: the type is fixed by this skill.
2. Read the layer references the pipeline uses, from `../../core/references/`.
3. The type rules above override the general register presets wherever they differ.
4. No topic given: ask with AskUserQuestion what to write about and for whom.
5. Output the text only, ready to copy. No intro, no explanation. A score block in Hebrew only if the user asked for `--show-score`.
