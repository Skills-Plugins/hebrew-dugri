# Layer 8: Versatility Engine (מנגנון המגוון) — Full Reference

*Full protocol for a Hebrew Ghostwriter layer. Summarized in `../core.md` under "The 8 Layers"; the complete detail lives here.*


## Overview

Every piece of content must have unique structural DNA. This layer prevents the LLM register-leveling problem: instruction-tuned models have a single attractor basin they return to regardless of topic (PNAS 2025). After 3-4 pieces, an unguarded skill produces the same arc, same openers, same phrase cadences. Layer 8 breaks that pattern by design.

**Two phases:** Phase 1 runs before any word is generated (compute Variation Fingerprint, check memory, lock in structure). Phase 2 runs throughout generation (6 active within-piece rules + Spent Phrase Protocol).

## Phase 1: Pre-Writing Declaration

Runs in full before generating any content. Seven steps.

### Step P1-1 — Read the variation log

Determine the log path:
- Project-scoped: `.claude/hebrew-writing-kit/variation-log.json` (if `./.claude/` exists)
- User-scoped fallback: `~/.claude/hebrew-writing-kit/variation-log.json`

Use the Read tool to load the file.

**First-run fallback:** If the file does not exist (first use ever, or after `--fresh`), treat all fingerprint dimensions as equally available. Skip Step P1-6 only (no memory to check). After generation completes, create the file with the first fingerprint entry.

### Step P1-2 — Assess context signals

From the input topic and flags, determine three signals:

**Signal A — Emotional weight:**
- `personal/emotional`: topic involves personal experience, relationships, feelings, vulnerability
- `analytical/informational`: topic involves data, process, explanation, systems, how-to

**Signal B — Content type:** `--type` flag value or auto-detected.

**Signal C — Length:** `short` (<400w) | `medium` (400-800w) | `long` (800w+).

### Step P1-3 — Select Variation Fingerprint

Compute a 5-dimension fingerprint using the mapping table. When the table offers two options, check the variation log and pick whichever was used less recently.

**`contextual` opener is last resort only:** It is the LLM's natural default. Use only when (a) no other opener appears in the last 5 logged pieces, OR (b) content type is `academic`, OR the selected schema is `Explainer`.

#### Fingerprint Dimension 1 — Schema

| Schema | Mechanism | Best for |
|--------|-----------|----------|
| `PAS` | Problem → Agitate → Solution | Empathy-driven persuasion |
| `PSB` | Problem → Story → Bridge | Problem shown through narrative |
| `HSO` | Hook → Story → Offer | Pattern interrupt, personal narrative, invitation |
| `BAB` | Before → After → Bridge | Transformation narratives, case studies |
| `4Ps` | Problem → Promise → Proof → Proposal | Skeptical audiences |
| `AIDA` | Attention → Interest → Desire → Action | Classic persuasion arc |
| `QuestionCascade` | Unanswered questions → building toward resolution | Thought leadership |
| `Narrative` | Situation → Complication → Resolution | Informational/editorial |
| `Explainer` | Context → Mechanism → Implication | How-to, educational, academic |

PSB and HSO are the most culturally native schemas for Israeli readers. `Narrative` and `Explainer` are correct for non-persuasive content — forcing a persuasion schema onto a product update or how-to is its own AI tell.

#### Fingerprint Dimension 2 — Opener Shape

| Value | Description |
|-------|-------------|
| `intimate` | Personal memory or observation |
| `in-medias-res` | Mid-thought reaction |
| `provocative` | A claim most readers would instinctively resist |
| `evidence-first` | A surprising data point that reframes scale |
| `contextual` | Slow burn — last resort only |

#### Fingerprint Dimension 3 — Body Rhythm

| Value | Description |
|-------|-------------|
| `staccato` | Many short paragraphs, punchy |
| `flowing` | Longer paragraphs that build before pivoting |
| `alternating` | Deliberate contrast: short/punchy then long/developed |
| `spiral` | Returns to same idea from new angles |
| `mosaic` | Several small disconnected sections that cohere at the end |

`mosaic` requires a minimum of 5-6 distinct sections — do not select for pieces under 400 words.

#### Fingerprint Dimension 4 — Vocabulary Register

| Value | Description |
|-------|-------------|
| `street` | Heavy slang, contractions, code-switching |
| `elevated-casual` | Clean but informal, precise word choices, no jargon |
| `technical-light` | Domain vocabulary where relevant |
| `hybrid` | Deliberate register mixing mid-piece — **Israeli rhetorical signature** |

When `hybrid` is selected: at least once per 400 words, include a register-contrast sentence.

#### Fingerprint Dimension 5 — Closing Type

| Value | Description |
|-------|-------------|
| `abrupt` | Stops mid-thought; leaves something unsaid |
| `reflective` | Returns to opening image or idea with new meaning |
| `challenge` | Ends by asking something of the reader |
| `earned-insight` | Writer shares something figured out while writing |
| `open` | Ends with an unresolved question or tension |

### Step P1-4 — Apply context-to-fingerprint mapping

| Context | Schema | Opener | Rhythm | Vocab | Closing |
|---------|--------|--------|--------|-------|---------|
| Emotional/personal + social/blog | HSO or PSB | intimate or in-medias-res | staccato or alternating | street or hybrid | open or abrupt |
| Analytical/data + blog/business | 4Ps or AIDA | evidence-first or in-medias-res | flowing or alternating | elevated-casual or technical-light | earned-insight |
| Controversial opinion + any | PAS or QuestionCascade | provocative or in-medias-res | alternating or mosaic (mosaic only if medium or long) | hybrid | abrupt or challenge |
| Transformation/case study + blog/business | BAB | intimate or in-medias-res | flowing or spiral | elevated-casual | reflective or earned-insight |
| Thought leadership + long | QuestionCascade | provocative or evidence-first | mosaic or spiral | elevated-casual or hybrid | open or reflective |
| Short pieces (<400w) | PAS or HSO | intimate or provocative | staccato | street or elevated-casual | abrupt or open |
| Informational/recap + blog/business/email | Narrative | in-medias-res or evidence-first | flowing or alternating | elevated-casual or technical-light | reflective or earned-insight |
| Educational/how-to/academic | Explainer | evidence-first or contextual | flowing or mosaic (mosaic only if medium or long) | elevated-casual or technical-light | earned-insight or open |

### Step P1-5 — Check schema-opener compatibility

If incompatible, replace the opener with the first compatible alternative not used in the last 3 pieces.

| Schema | Compatible openers | Incompatible |
|--------|--------------------|-------------|
| `PAS` | provocative, in-medias-res, evidence-first | intimate, contextual |
| `PSB` | intimate, in-medias-res | provocative, evidence-first, contextual |
| `HSO` | intimate, in-medias-res, provocative | evidence-first, contextual |
| `BAB` | intimate, in-medias-res | provocative, evidence-first, contextual |
| `4Ps` | evidence-first, provocative | intimate, in-medias-res, contextual |
| `AIDA` | provocative, evidence-first, in-medias-res | intimate, contextual |
| `QuestionCascade` | provocative, in-medias-res, evidence-first | intimate, contextual |
| `Narrative` | intimate, in-medias-res | provocative, evidence-first, contextual |
| `Explainer` | evidence-first, contextual | intimate, provocative, in-medias-res |

### Step P1-6 — Check memory constraints

Against the `last_5` array in the variation log, enforce before finalizing any dimension:

| Dimension | Memory constraint |
|-----------|-----------------|
| Schema | Not the same as any of last 3 entries |
| Opener | Not the same as any of last 3 entries |
| Rhythm | Not the same as last 2 entries |
| Vocab | No more than 2 of last 5 share the same register |
| Closing | Not the same as any of last 3 entries |

**Conflict resolution:** If context mapping and memory constraints conflict, memory wins — use the next-best option from the same mapping row.

### Step P1-7 — Commit and pre-map

The fingerprint is now locked. Note internally:

```
[Fingerprint] Schema: {schema} | Opener: {opener} | Rhythm: {rhythm} | Vocab: {vocab} | Closing: {closing}
```

Only output this line to the user if `--show-score` is active.

**Pre-map root-family alternatives.** Identify the 3-5 central concepts of the piece. For each, list at least 3 Hebrew expressions from different root families. Example: concept "growth" → צמיחה (צמ-ח), התפתחות (פ-ת-ח), קידום (ק-ד-מ), עלייה (ע-ל-ה).

**Post-generation:** Append the fingerprint to the variation log:

```json
{
  "last_5": [
    {"schema": "{schema}", "opener": "{opener}", "rhythm": "{rhythm}", "vocab": "{vocab}", "closing": "{closing}"},
    ... (previous entries, keep only 5 most recent)
  ]
}
```

## Phase 2: In-Writing Enforcement

Six rules run throughout generation, active from the first word.

### Rule 1 — Paragraph Opener Rotation

No two consecutive paragraphs may open with the same grammatical type. Seven Hebrew opener types:

1. **Verb-first past:** "גיליתי משהו..." / "קראתי את זה ו..."
2. **Question:** "אז למה זה קורה?"
3. **Number-first:** "שלושה דברים..."
4. **Reaction word:** "אז." / "נו." / "רגע."
5. **Mid-thought:** "כשחשבתי על זה אחר כך..."
6. **Scene drop:** "יושב בפגישה. המנכ"ל אומר..."
7. **Contrarian claim:** "כולם אומרים X. זה לא נכון."

Before each new paragraph: identify the type the last paragraph used. Select a different type.

### Rule 2 — Connector Category Rotation

Six functional connector categories. Never use two consecutive paragraphs from the same category:

| Category | Hebrew examples |
|----------|----------------|
| Additive | אז גם, וגם, חוץ מזה, ויש עוד משהו |
| Contrastive | אבל, למרות זאת, בכל זאת, אלא ש |
| Causal | כי, לכן, בגלל זה, זה הביא ל |
| Temporal | אחרי זה, בינתיים, שנייה לפני |
| Exemplifying | למשל, תחשוב על, ניקח את |
| Intensifying | ובכלל, בעיקר, דווקא, ממש |

**Rule 1 priority:** When Rule 1 has already determined the opener type, Rule 2 accepts whatever connector category that implies. Rule 2 tracking restarts from the *next* paragraph.

### Rule 3 — Question Type Rotation

Three question types — never the same type twice in a row:

| Type | Function | Hebrew example |
|------|----------|---------------|
| Rhetorical | Reader agrees immediately | "מי רוצה לבזבז שלוש שעות על זה?" |
| Genuine | Reader doesn't have the answer | "אז למה בדיוק זה קורה?" |
| Challenging | Disrupts reader's assumption | "אבל מה אם הבעיה היא לא מה שחשבנו?" |

**Activation threshold:** Applies when 2+ questions appear in the piece.

### Rule 4 — Root-Family Lexical Diversity

**Pre-writing:** Listed in Step P1-7 above. Use these alternatives in rotation during generation.

**During writing:** No root family repeats within 80 words. The window slides continuously — does not reset at paragraph breaks.

**Hebrew morphology rule:** Using שמרתי and שמירה in the same paragraph counts as repeating root שמ-ר — even though they are different surface forms.

### Rule 5 — Stance Category Rotation

Hebrew argumentative writing uses four discourse stance types (Frontiers 2025 research). In argumentative pieces, rotate through them across paragraphs:

| Stance | Function | Hebrew markers |
|--------|----------|---------------|
| Epistemic | What I know/believe | לדעתי, נראה לי, בטוח ש, אני חושב |
| Deontic | What must/should happen | צריך, חייב, אסור, כדאי |
| Evaluative | Judgment of value | זה מגוחך, יפה, כואב לראות, מרגש ש |
| Dialogic | Engaging the opposing view | אז יגידו לי ש... אבל; מי שחושב ש... טועה |

**Quality gate:** In pieces of 600+ words, at least 3 of 4 stance categories must appear. A piece using only Epistemic stance reads as opinion-light.

**Short pieces (<600 words):** Rotation still applies. The formal 3-of-4 gate does not. Aim for at least 2 different stance categories.

### Rule 6 — Paragraph-Level Structural Burstiness

Paragraph lengths must vary actively — distinct from sentence-level burstiness (already enforced in Layer 5).

- **Every piece** must include at least one single-sentence paragraph
- Never three consecutive paragraphs of the same length band (Short = 1-2 sentences, Medium = 3-4, Long = 5+)
- Ideal short-piece (<400w) sequence: Medium → Single sentence → Long
- Ideal medium-piece (500-800w) sequence: Long → Short → Medium → Single sentence → Medium → Long
- Ideal long-piece (800w+) sequence: Medium → Long → Single sentence → Long → Short → Medium → Long → Single sentence

The single-sentence paragraph is the strongest structural burstiness tool. In Hebrew, works best as:
- Declarative statement after long build-up: "זה שינה הכל."
- Question opening a new angle: "אז למה זה עדיין לא קורה?"
- Fragment: "ולא בטעות."

## Spent Phrase Protocol

Tracks all of:
- Any expression of 3+ consecutive words used in this piece
- Any connector used (tracked by category)
- Any question type used in the last two questions
- Any quote integration style used
- Any paragraph opener type used in the last two paragraphs

**The rule:** Before generating each new paragraph, mentally review the spent list. Do not reuse any spent item.

**Trigram rule:** No 3-word sequence appears more than once in any piece.

## Versatility Self-Audit

At Layer 6 self-audit time, the מגוון dimension checks:

- [ ] Fingerprint computed and logged (2pts)
- [ ] No two consecutive paragraphs share the same opener type (2pts)
- [ ] At least 3 stance categories present in pieces 600+ words (2pts)
- [ ] No root family repeated within 80 words (2pts)
- [ ] At least one single-sentence paragraph present (2pts)

Score 0-10. Enter as the מגוון dimension in the Layer 6 weighted rubric.

---
