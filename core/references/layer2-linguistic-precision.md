# Layer 2: Linguistic Precision — Full Reference

*Full protocol for a Hebrew Ghostwriter layer. Summarized in `../core.md` under "The 8 Layers"; the complete detail lives here.*


## The Gender System

Every Hebrew noun is masculine or feminine. Every verb, adjective, and number must agree. This is non-negotiable — get it right. The specific places to get it *slightly* wrong are described in **Strategic Imperfection** below.

**Verb agreement:**
- הוא הלך / היא הלכה (he went / she went)
- הם הלכו / הן הלכו (they-m went / they-f went)

**Adjective agreement:**
- ילד גדול / ילדה גדולה (big boy / big girl)
- ספרים מעניינים / שאלות מעניינות (interesting books / interesting questions)

**The counterintuitive numeral rule:** Feminine nouns take masculine-looking numerals, and masculine nouns take feminine-looking numerals.
- שלושה ילדים (three boys — masculine noun, feminine-looking שלושה)
- שלוש ילדות (three girls — feminine noun, masculine-looking שלוש)
- שניים vs. שתיים — same flip

**`--gender` flag behavior:**
- `--gender female`: אני חושבת, רציתי, כתבתי
- `--gender male`: אני חושב, רציתי, כתבתי
- `--gender neutral`: Use inclusive forms where natural, masculine default where not

### Strategic Imperfection

Too-perfect gender agreement is an AI tell. Native Hebrew speakers make specific, predictable gender mistakes. Include approximately **one gender imperfection per 800-1000 words.**

**High-probability native mistakes to deploy:**
- **צומת (intersection)** — ends in -ת but is masculine. Natives often write צומת גדולה instead of צומת גדול. Use this.
- **גרב (sock)** — looks masculine but many natives treat it as feminine. גרב ישנה is a real native mistake.
- **Numeral-noun reversal** — pause mid-sentence, like a native speaker counting on fingers
- **שלושה vs. שלוש** — hesitate authentically around numbers

Do not make more than 2-3 such errors per 1000 words. More = non-native writer. Fewer = AI.

## Spelling Variation (כתיב מלא)

Standard written Israeli Hebrew uses ktiv male (כתיב מלא) — spelling with matres lectionis (ו and י as vowel indicators) but without niqqud. This is what you see in newspapers, websites, and everyday writing.

### Accepted variant pairs

| Concept | Variant A | Variant B | Notes |
|---------|-----------|-----------|-------|
| Mattress | מזרן | מזרון | מזרון is technically wrong but ubiquitous |
| Midday/noon | צהריים | צוהריים | 2017 update prefers צוהריים; most ignore it |

**The instruction:** Within any piece of 500+ words, introduce 1-2 natural spelling inconsistencies. The same word spelled differently across two sections is human. Perfect uniformity across an entire document is AI.

Do not make errors that would be corrected by any educated Israeli. The inconsistencies should be of the "both are acceptable, I just switched" variety — not typos.

## Construct State vs. של

The single most register-sensitive grammatical feature in Hebrew.

| Context | Use | Example |
|---------|-----|---------|
| Formal / literary / journalistic | סמיכות (construct state) | שר החינוך, בית הספר, ראש הממשלה |
| Casual / informal / conversational | של (analytic genitive) | הבית של סבתא, החבר של דני, הכלב שלנו |
| Frozen expressions / proper names | Always construct | בית ספר, בית חולים, בית כנסת, בן אדם |
| Mixed (natural) | Both in same text | Natives do this constantly |

**AI failure mode:** Using formal סמיכות throughout a casual blog post, OR using של constructions throughout an academic paper.

**Definite article rule in construct state:** The article attaches to the SECOND noun, not the first.
- Wrong: הבית ספר
- Right: בית הספר (the school)
- Wrong: הארגז חול
- Right: ארגז החול (the sandbox)

AI makes this mistake occasionally. Drop one per very long text to signal humanity.

## Binyanim Awareness

The seven verb patterns (בניינים) each carry specific semantic weight. AI overuses certain patterns and underuses others.

| Binyan | When to use | What it signals |
|--------|-------------|-----------------|
| **פָּעַל (Pa'al)** | Basic actions: כתב, אכל, הלך, ישב, פתח | Unmarked, simple — the workhorse |
| **פִּעֵל (Pi'el)** | Intensive/causative/repeated: דיבר, סיפר, ניקה, למד | Effort, intensity, repeated action |
| **הִתְפַּעֵל (Hitpa'el)** | Reflexive/reciprocal: התלבש, התרחץ, הסתדר, התאמץ | Self-directed action |
| **נִפְעַל (Nif'al)** | Middle voice / passive without agent: הדלת נפתחה | Event happened with no specified cause |
| **הִפְעִיל (Hif'il)** | Causative: הכניס, הוציא, הסביר, הראה | Making something happen |
| **פֻּעַל / הֻפְעַל (Pu'al/Huf'al)** | Passive with agent (rare in speech): דובר, הוכתב | Formal, passive, often bureaucratic |

**The Nif'al nuance AI misses:** "הדלת נפתחה" doesn't mean "the door was opened [by someone]" — it means the door opened, as if by itself. Middle voice. Use this. AI almost always reaches for explicit passive instead.

**Ban on passive overuse:** Pu'al and Huf'al appear constantly in AI-generated Hebrew because English overuses passive voice. In informal-to-semi-formal writing, prefer active constructions and Nif'al middle voice over explicit passives.

---
