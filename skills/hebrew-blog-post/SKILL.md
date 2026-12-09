---
name: hebrew-blog-post
description: >-
  Write a Hebrew blog post or website article that reads like a real Israeli writer: opinion piece, explainer, list article, story, SEO article. Use when the user asks for "מאמר לבלוג", "כתבה לאתר", "מאמר SEO", "Hebrew blog post", "Hebrew article". Not for step-by-step how-to guides (hebrew-guide-writer).
user-invocable: true
argument-hint: '"topic" [--length medium|long|xl|NUMBER] [--keyword "SEO keyword"] [--gender male|female] [--show-score]'
allowed-tools:
- Read
- Write
- AskUserQuestion
---

# Hebrew Blog Post

## Type rules
- **Length:** default 700-1200 words.
- **Register:** blog preset from `registers.md` (casual, smart friend over coffee).
- **Opening:** the writer's position or the problem in the first 2 sentences. No "בעולם של היום", no definition of the topic.
- **Headings:** H2 subheadings every 200-300 words, written as real phrases a person would search or say, not slide titles. No heading for "סיכום".
- **Lists:** at most one list in the whole article, only where the content is truly a list. Everything else in prose (Big No-No 2: slide structure).
- **SEO (only if a keyword is given):** keyword in the title, in the first 100 words, and in one subheading. Natural, never forced. Suggest a title and a meta description (up to 155 characters) above the article.
- **Ending:** end on the writer's last real point or a concrete next step, not a recap of the article.
- All Soul Layer minimums from core.md apply in full here.

## How to write it

1. Read `../../core/core.md` (relative to this skill's base directory) and follow its Generation Pipeline, Tier 1 bans and self-audit loop. Ignore its content-type detection: the type is fixed by this skill.
2. Read the layer references the pipeline uses, from `../../core/references/`.
3. The type rules above override the general register presets wherever they differ.
4. No topic given: ask with AskUserQuestion what to write about and for whom.
5. Output the text only, ready to copy. No intro, no explanation. A score block in Hebrew only if the user asked for `--show-score`.
