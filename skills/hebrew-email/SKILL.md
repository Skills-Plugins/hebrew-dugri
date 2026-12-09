---
name: hebrew-email
description: >-
  Write a Hebrew email or work message (WhatsApp to a client, reply to a lead, follow-up, quote, request, complaint, apology) that is short, direct and Israeli, not AI-polite. Use when the user asks for "מייל ל...", "הודעה ללקוח", "תנסח לי תשובה", "follow up בעברית", "Hebrew email". Not for marketing newsletters longer than 300 words (use hebrew-blog-post).
user-invocable: true
argument-hint: '"what the email should say and to whom" [--gender male|female] [--show-score]'
allowed-tools:
- Read
- Write
- AskUserQuestion
---

# Hebrew Email and Work Message

## Type rules
- **Length:** as short as the purpose allows. Default 40-120 words. WhatsApp message: 1-4 lines.
- **Register:** email preset from `registers.md`. Formal level follows the relationship: client you know = casual and warm; new lead or official body = polite but still direct.
- **Opening:** "היי [שם]," or "שלום [שם]," and straight to the point in the first sentence. No "מקווה שהכל טוב", no "רציתי לעדכן ש".
- **One email, one ask.** The request or the next step is stated plainly, with a date or a number when relevant.
- **Subject line:** for email, suggest one, up to 7 words, saying what it is about.
- **Ending:** a short thanks or "מחכה לתשובה" plus the name. No "בברכה חמה ולבבית".
- **Soul here is light:** one personal touch is enough. Do not add stories or opinions the email does not need.
- If details are missing (name, price, date), use clear placeholders like [שם] and say so in one line after the text.

## How to write it

1. Read `../../core/core.md` (relative to this skill's base directory) and follow its Generation Pipeline, Tier 1 bans and self-audit loop. Ignore its content-type detection: the type is fixed by this skill.
2. Read the layer references the pipeline uses, from `../../core/references/`.
3. The type rules above override the general register presets wherever they differ.
4. No topic given: ask with AskUserQuestion what to write about and for whom.
5. Output the text only, ready to copy. No intro, no explanation. A score block in Hebrew only if the user asked for `--show-score`.
