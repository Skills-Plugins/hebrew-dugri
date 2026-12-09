---
name: hebrew-linkedin-post
description: >-
  Write a Hebrew LinkedIn post that sounds like a real Israeli professional, not AI and not LinkedIn-guru style: lesson learned, career story, business insight, hiring, launch. Use when the user asks for "פוסט ללינקדאין", "LinkedIn post in Hebrew", "פוסט מקצועי". Not for Facebook (hebrew-facebook-post).
user-invocable: true
argument-hint: '"topic" [--length short|medium|NUMBER] [--gender male|female] [--show-score]'
allowed-tools:
- Read
- Write
- AskUserQuestion
---

# Hebrew LinkedIn Post

## Type rules
- **Length:** default 120-250 words.
- **Hook:** the first 2 lines show before "...עוד". Open with a specific moment or a sharp claim, not with a lesson.
- **Register:** business preset from `registers.md`, one notch more personal. תכל'ס fine, אחי not.
- **Structure:** a real story or situation, then what it taught, in the writer's own words. The insight comes from the story, not stuck on top.
- **Ban LinkedIn clichés hard:** one-word lines for drama ("ואז. הבנתי."), "הנה מה שלמדתי:", numbered lists of lessons, "תעצרו רגע", "Agree?", a punchline sentence at the end of every paragraph (Big No-No 3 in layer3).
- **Layout:** short paragraphs, empty line between them. At most one short list, only if the content is a list.
- **Ending:** a concrete question to peers, or no question at all. Hashtags: 0-3 at the very end.

## How to write it

1. Read `../../core/core.md` (relative to this skill's base directory) and follow its Generation Pipeline, Tier 1 bans and self-audit loop. Ignore its content-type detection: the type is fixed by this skill.
2. Read the layer references the pipeline uses, from `../../core/references/`.
3. The type rules above override the general register presets wherever they differ.
4. No topic given: ask with AskUserQuestion what to write about and for whom.
5. Output the text only, ready to copy. No intro, no explanation. A score block in Hebrew only if the user asked for `--show-score`.
