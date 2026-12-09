---
name: hebrew-facebook-post
description: >-
  Write a Hebrew Facebook post that sounds like a real Israeli person, not AI: personal or business page, group post, launch, story, opinion or offer. Use when the user asks for "פוסט לפייסבוק", "פוסט לקבוצה", "פוסט לעמוד העסקי", "Facebook post in Hebrew". Not for LinkedIn (hebrew-linkedin-post) or Instagram captions unless asked.
user-invocable: true
argument-hint: '"topic" [--length short|medium|NUMBER] [--gender male|female] [--show-score]'
allowed-tools:
- Read
- Write
- AskUserQuestion
---

# Hebrew Facebook Post

## Type rules
- **Length:** default 80-200 words. Long story post only if asked (up to 400).
- **First line is the hook.** Facebook cuts after 2-3 lines ("עוד..."). The first line must make someone stop: a claim, a scene, a number, a confession. Never a greeting, never "רציתי לשתף".
- **Register:** social preset from `registers.md`, but adjust to the page: personal page = very casual; business page = casual and warm, slang light.
- **Layout:** short paragraphs of 1-3 lines, empty line between them. Readable on a phone.
- **Emoji:** 0-3, only where a person would actually put them. No emoji bullets.
- **Hashtags:** none by default, at most 2 if asked.
- **Ending:** one natural ending. A real question people can answer in a comment, or a plain call to action ("כתבו לי בפרטי"). Not both. No "מה דעתכם? 👇" cliché.
- **Soul:** one concrete detail from real life (a place, a client, a day, a number) is mandatory.

## How to write it

1. Read `../../core/core.md` (relative to this skill's base directory) and follow its Generation Pipeline, Tier 1 bans and self-audit loop. Ignore its content-type detection: the type is fixed by this skill.
2. Read the layer references the pipeline uses, from `../../core/references/`.
3. The type rules above override the general register presets wherever they differ.
4. No topic given: ask with AskUserQuestion what to write about and for whom.
5. Output the text only, ready to copy. No intro, no explanation. A score block in Hebrew only if the user asked for `--show-score`.
