---
name: hebrew-rewrite
description: >-
  Rewrite existing text into natural Israeli Hebrew that does not read as AI. Input can be AI-sounding Hebrew, stiff human Hebrew, English to translate, or Heblish. Extracts the meaning and writes it fresh, keeping the original content type (post, email, article). Use when the user pastes text and says "תשכתב", "תעשה שזה יישמע אנושי", "תתרגם לעברית טבעית", "humanize Hebrew", "rewrite in Hebrew". Not for scanning only (use hebrew-ai-detect) or writing from a topic (use a content-type skill).
user-invocable: true
argument-hint: '"text to rewrite" [--show-score]'
allowed-tools:
- Read
- Write
- AskUserQuestion
---

# Hebrew Rewrite

Before writing, read `../../core/core.md` (relative to this skill's base directory) and follow it: Tier 1 bans, the 8 layers, the self-audit loop.
Read the layer references it points to from `../../core/references/`.

No text given: ask for it with AskUserQuestion.
Keep the content type of the input (Facebook post stays a post, email stays an email) and its approximate length, unless the user asks otherwise. If a content-type skill exists for it (hebrew-facebook-post, hebrew-linkedin-post, hebrew-video-script, hebrew-blog-post, hebrew-email), also apply that skill's type rules.

## When `--mode rewrite`

Input can be: AI-generated Hebrew, human Hebrew that needs improvement, English text to translate into natural Hebrew, transliterated Hebrew (Heblish), or a mix.

**Step 1: Identify source language.**
- Hebrew → humanize / improve
- English → translate + humanize simultaneously
- Transliterated Hebrew (Heblish) → convert + humanize
- Mixed → handle each section by its language

**Step 2: Extract core meaning.**
Strip all style from the input. What is actually being said? Write these as a numbered bullet list — plain Hebrew, no adjectives, no transitions, no structure. This is the meaning skeleton.

Example:
```
Input: "הפלטפורמה המתקדמת והחדשנית שלנו מציעה פתרונות מקיפים וייחודיים."
Extracted:
• הפלטפורמה שלנו פותרת בעיות של ארגונים
• הפתרון מקיף
• הבעיות מורכבות
```

**Step 3: Generate fresh Hebrew from the meaning bullets** using all 8 layers. **Do not look at the original text.** The output should share no sentence structure with the input. NEVER translate word-for-word. Extract meaning, then write fresh.

**Step 4: Run the self-audit loop** (Layer 6).

**Step 5: Output** the rewritten text. If `--show-score` is set, append the score block.

**Output:** the rewritten Hebrew text only. Score block (in Hebrew) only with `--show-score`.
