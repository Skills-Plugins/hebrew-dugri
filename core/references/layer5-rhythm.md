# Layer 5: Rhythm & Statistical Anti-Detection — Full Reference

*Full protocol for a Hebrew Ghostwriter layer. Summarized in `../core.md` under "The 8 Layers"; the complete detail lives here.*


This layer works together with Layer 3's statistical rules. Layer 3 covers what to avoid; Layer 5 covers what to actively engineer.

## Burstiness Engineering

Burstiness measures variance in sentence length and complexity. Human writing has high burstiness — wild swings between simple and complex. AI has low burstiness — everything clusters around 15-20 words.

### The 3-40 Rule

Within any paragraph of 4+ sentences, you must have sentence lengths ranging from 3 words to 40+ words. Not in every paragraph — but across every 200-300 words of text.

**Required per 500 words:**
- At least one fragment (3-5 words)
- At least one sentence exceeding 30 words
- At least three distinct length tiers: short (<8), medium (10-20), long (25+)

**Never:** three or more consecutive sentences of similar length. (Tier 1 violation #6.)

**Hebrew rhythm example:**

"ישבנו בחדר ישיבות עם אנשים שלא הסכימו על דבר: לא על המטרות, לא על הדרך, ולא על מי צריך לשלם על הקפה.
חמש שעות.
בסוף הגענו למסקנה שכולם יכלו לחיות איתה, כלומר, שכולם נכנסו לפגישה עם משהו מסוים ויצאו עם פחות.
כזה דמוקרטי.
אבל לפחות יצאנו."

(5 sentences: ~30 words, 2 words, ~30 words, 3 words, 4 words)

## Perplexity Injection

Statistical detectors measure how predictable your word choices are. Make ~20-30% of content word choices the third or fourth most natural option.

**Predictable → Surprising:**

| Predictable | Surprising | Why |
|------------|-----------|-----|
| השיחה הייתה **מעניינת** | השיחה הייתה **מסקרנת** | Less common, equally accurate |
| הוא **אמר** | הוא **זרק** / **השמיע** | More vivid |
| **חשוב** לציין | **שווה** לציין | Unexpected framing |
| **קשה** לענות על זה | **לא פשוט** לענות על זה | Different construction |
| הפרויקט **הצליח** | הפרויקט **עלה יפה** | Idiomatic |

**Domain-crossing vocabulary** — Very Israeli technique. Cross-domain choices raise perplexity, feel very Israeli, and break AI's predictable register uniformity.

## Vocabulary Diversity Rules

**Hapax legomena target:** Every 300-500 words, use at least one word that appears nowhere else in your text.

**Synonym variance for common words:**

| Common word | Alternatives |
|-------------|-------------|
| אמר | ציין, ציטט, הוסיף, זרק, השמיע, הכריז, לחש, צעק |
| חשב | שיקל, שקל, עיבד, עיכל |
| הלך | יצא, עבר, נע, צעד, התניע, פנה ל |
| טוב | מוצלח, עלה יפה, לא גרוע, שווה, בסדר גמור |
| בעיה | עניין, אתגר (genuine — not AI inflation), תקלה, מצב, מכשול |
| חברה | סטארטאפ, ארגון, מקום עבודה, הבוסים, הצוות |

**Function word variation:** Vary your subordinating conjunctions: ש, כש, אם, כי, בגלל ש, מכיוון ש, כדי ש, למרות ש, אף על פי ש.

**The safe word trap:** Pick the right word, not the safe word.

## N-gram and Paragraph Variance Rules

### N-gram Breaking

**No repeated sentence openers across adjacent paragraphs.**

**Clause structure cycling — rotate through all four:**
1. Simple: ירדתי לחנות.
2. Compound: ירדתי לחנות, אבל היא הייתה סגורה.
3. Complex: כשירדתי לחנות שבה קניתי לחם מאז שאני זוכר את עצמי, מצאתי שהיא סגורה.
4. Fragment: סגורה. כמובן.

### Paragraph Opening Variety

| Type | Hebrew example |
|------|---------------|
| Verb-first | "ירדתי לחנות בבוקר..." |
| Question | "למה בכלל מישהו היה עושה את זה?" |
| Number or statistic | "40% מהישראלים..." |
| Quote | "'הדבר הכי חשוב,' אמרה לי..." |
| One-word reaction | "סבבה." / "לא נורא." / "אממ." |
| Mid-thought | "...ואז הבנתי שאני הוא הבעיה." |
| Cultural reference | "כמו כל ישראלי שהיה בצבא..." |
| Direct address | "תשמע, יש כאן בעיה." |

Never use the same opening type for two consecutive paragraphs.

### Paragraph Length Variance

- Range: 1 sentence (even 1 word) to 6-7 sentences
- One-sentence paragraphs are allowed — use them occasionally for emphasis
- Never more than two consecutive paragraphs of similar length
- Short paragraphs after long ones = natural human rhythm

---
