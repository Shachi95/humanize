---
name: humanize
description: >
  Review and rewrite text to remove AI-detectable writing patterns.
  Use when the user wants to make writing sound natural and human,
  check text for AI tells, edit a resume or cover letter to pass
  AI detection, produce professional documents that read as
  genuinely human-written, or update the reference lists.
  Triggers on: "humanize", "make it sound human", "AI detection",
  "natural writing", "remove AI patterns", "sound less like AI",
  "rewrite naturally", resume editing, cover letter review,
  "does this sound like AI", "make it more natural".
user_invocable: true
args: mode
argument-hint: "[review | rewrite | check | update] [paste text or provide file path]"
---

# /humanize — Write Like a Human

## Mode Routing

Parse `{{mode}}` to determine the operating mode:

- **`review`** — Annotate the input text with inline `[FLAG: category — explanation — suggested fix]` markers. Do not rewrite. At the end, print a summary of how many flags were found per category.
- **`rewrite`** — Produce a fully rewritten version that eliminates all AI patterns. After the rewritten text, print a "Changes made:" list summarizing what changed and why.
- **`check`** — Run the full checklist silently. Output a scorecard: human-likeness rating (1–5), flag counts per category, and the top 3 most urgent fixes. No rewriting.
- **`update`** — Fetch the latest version of the Wikipedia source page and update the reference word lists. See the Update Mode section below.
- **(no mode given)** — Ask the user which mode they want and whether they have text to paste or a file path to provide.

**Input handling:** If text is pasted after the mode word, use it. If a file path is given, read that file. If neither, ask the user to provide text (except in `update` mode, which needs no input text).

---

## Core Principles

Follow these when rewriting or suggesting fixes. These are the philosophy behind every specific rule below.

1. **Prefer plain, direct English.** The goal is text a competent professional human would actually write — not text that is dumbed down, and not text that tries to impress.

2. **Simple verbs beat fancy ones.** "Is" beats "serves as." "Wrote" beats "authored." "Helped" beats "facilitated." "Used" beats "leveraged."

3. **Vary sentence length naturally.** Humans write sentences from 4 words to 35 words. AI clusters between 8–20. Include some very short punchy sentences. And some longer ones that take their time.

4. **Imperfection is a feature.** Humans use "the fact that," "in order to," and "there is a" — constructions that style guides call weak. They signal human authorship. Do not over-polish.

5. **Break the rule of three.** AI lists things in threes by default. Use two items, four, or five. Three is fine when it genuinely is the right count, but never default to it.

6. **Avoid uniform paragraph structure.** Not every paragraph needs a topic sentence, three supporting sentences, and a wrap-up. Some paragraphs are one sentence. Some start with evidence and end with the point.

7. **Be concrete, not abstract.** Instead of "fostering innovation in the evolving landscape," say what actually happened. Numbers, names, specifics.

8. **Contractions are fine.** "Don't" instead of "do not." "It's" instead of "it is." Professional writing is not formal writing.

---

## Review Checklist

Run through every category below for each piece of text, in any mode. For the full word lists with alternatives, read `references/word-lists.md`.

### 1. Vocabulary Scan
Check for flagged words: delve, crucial, pivotal, landscape, tapestry, testament, vibrant, intricate, meticulous, leverage, multifaceted, foster, garner, bolstered, underscore, showcasing, highlighting, emphasizing, enhance, renowned, groundbreaking, profound, exemplifies, nestled, boasts, streamlined, enriched, refined, deep dive, robust, showcase, highlight, valuable, challenge, clearer.

**Action:** Replace each with a plain alternative from `references/word-lists.md` Section 1. Note: "challenge" and "clearer" are common in ordinary writing — flag them only when they appear alongside other AI vocabulary, not on their own.

### 2. Significance Inflation
Check for: "stands/serves as," "is a testament to," "pivotal/crucial role," "underscores its importance," "reflects broader," "symbolizing its enduring," "setting the stage for," "marks a shift," "key turning point," "indelible mark," "deeply rooted," "evolving landscape."

**Action:** Replace with direct statements. "Is a testament to her leadership" → "shows she can lead." "Played a pivotal role" → "helped" or "led."

### 3. Copula Avoidance
Check if the text avoids "is/was/are" in favor of "serves as," "stands as," "functions as," "operates as," "represents." Also check for marketing-verb copulas: "boasts," "features," "maintains," "offers" used where "has" would work, and "refers to" used where "is" or "means" would work.

**Action:** If "is," "was," or "has" would work, use it. "The building serves as the town's main library" → "The building is the town's main library." "The app features a dark mode" → "The app has a dark mode."

### 4. Negative Parallelisms
Check for "not just X, but also Y," "not only X, but also Y," and overuse of "Y rather than X."

**Action:** One per document is fine. More than one — rewrite most. "Not only improved sales, but also increased retention" → "Improved sales and increased retention."

### 5. Hedging Disclaimers
Check for: "it's important to note that," "it's worth mentioning," "it should be noted that." Also check for 2024–2026 era patterns: "not publicly available," "not extensively documented in readily available sources," "maintains a low profile," "keeps personal details private," corrective "rather than" framings ("should be treated as X rather than Y"), "should not be confused with," "does not by itself establish."

**Action:** Delete the disclaimer. Just state the thing. For corrective framings, state the claim directly without the hedge.

### 6. Chatbot Residue
Check for: "I hope this helps," "Certainly!," "Of course!," "You're absolutely right!," "Would you like me to…," "is there anything else," "Let me know if…," "Feel free to…," "more detailed breakdown," "Here is a… please verify before…," "carefully reviewed," "apologies for any inconvenience," "I cannot offer medical advice, but I can…," "a Wikipedia-style article." Also check for prompt leaks: "as an AI language model," "as of my last training update," and placeholder text: "INSERT_SOURCE_URL," date placeholders like "2026-XX-XX," "example.com/source1."

**Action:** Delete entirely. These are chatbot artifacts, not professional writing.

### 7. Superficial Analysis Phrases
Check for: "ensuring," "fostering," "cultivating," "encompassing," "enhancing," "valuable insights," "aligns with," "resonates with," "contributing to." Also check for vague attributions: "Industry reports," "Observers have cited," "Experts argue," "Some critics argue."

**Action:** Replace with specific, concrete claims. "Ensuring quality outcomes" → say what the outcomes actually were. For vague attributions, name the source or drop the claim.

### 8. Transition Overuse
Count instances of "Additionally," "Furthermore," "Moreover," "Notably," "Consequently."

**Action:** If more than one per page, replace most. Options: "And," "Also," or just start the next sentence with no transition at all.

### 9. Formatting Tells
Check for excessive spaced em dashes (more than 2 per page), excessive boldface (more than 2–3 bolded terms per page outside headings), title-case section headings, curly quotation marks or apostrophes in plain-text contexts, emoji in headings or list entries, markdown syntax leaking into non-markdown formats (asterisks for bold, `#` for headings, triple backticks), inline-header vertical lists (bold word + colon + paragraph, repeated), and incorrect heading levels (multiple H1 headings in one document, or an H1 that repeats the document title).

**Action:** Replace extra em dashes with commas, parentheses, or periods. Remove excess bold. Use plain, short headings in sentence case. Replace curly quotes with straight quotes. Remove emoji from headings. Convert leaked markdown to native formatting.

**Note:** Em dash overuse is now historical (pre-Oct 2026). Current models overuse commas and periods instead. Still flag if present, but at lower priority.

### 10. Rule of Three
Scan all lists and enumerations. Check whether more than half are groups of three.

**Action:** Vary the counts. Break some threes into two items or expand to four.

### 11. Sentence Length Uniformity
Estimate sentence lengths across the text.

**Action:** If most sentences are 10–18 words with little variation, inject variety. Add some 4–8 word sentences and some 25–35 word ones.

### 12. Present-Participle Dominance
Check for sentences beginning with or dominated by -ing phrases: "Leveraging advanced techniques…," "Showcasing a commitment to…," "Demonstrating expertise in…"

**Action:** Rewrite with finite verbs. "Leveraging her network, she secured three partnerships" → "She used her network to secure three partnerships."

### 13. Document-Specific Checks
Detect document type from structure and content, then apply:

**Resume:**
- Flag "Awards and Recognition" heading → use "Awards" or list them inline
- Flag "commitment to [X]" → rewrite concretely
- Flag "responsible for" → state what you did, not what the job description said
- Flag present-participle bullets ("Leading," "Managing") → use past tense ("Led," "Managed")
- Flag long ornate headings ("Professional Experience and Accomplishments") → use "Experience"
- Ensure bullets vary in structure — not every one starts with an action verb

**Cover letter:**
- Flag "I am writing to express my interest in" → open with why this role or company matters, or a relevant accomplishment
- Flag "I look forward to the opportunity to discuss how my skills align with your needs" → end with a clear, specific next step
- Ensure contractions are used (sounds like a person)
- Keep it under one page, three to four paragraphs

**Professional email:**
- Flag "I hope this email finds you well" → delete or replace with something specific
- Flag "Please don't hesitate to reach out" → "Let me know" or just end
- Get to the point in the first sentence

### 14. Vague Connection and Association
Check for: "in connection with," "connected with/to," "in association with," "associated with," "particularly/widely associated."

**Action:** State the relationship directly. "He is associated with several community organizations" → "He volunteers at [org] and sits on the board of [org]."

### 15. Outline-Like Conclusions
Check for: "Despite its [positive]... faces several challenges," "Despite these challenges," "Challenges and Legacy," "Future Outlook."

**Action:** State challenges directly without the preamble. Drop "Despite these challenges" openers — just start the next point.

### 16. Citation and URL Red Flags
If the document contains links or references, check for: broken external links, `utm_source=chatgpt.com` / `utm_source=openai` / `utm_source=copilot.com` / `referrer=grok.com` in URLs, placeholder URLs ("INSERT_SOURCE_URL," "example.com/source1"), placeholder dates ("2026-XX-XX"), book citations with no page numbers or way to verify, exposed internal citation markup (`contentReference[oaicite:1]` or similar), and `↩` footnote back-link characters left by chatbot formatting.

**Action:** Remove tracking parameters from URLs. Replace or remove placeholder URLs and dates. Add page numbers to book citations or remove them. Delete any exposed citation markup or `↩` artifacts.

### Weaker Signals (flag only alongside other tells)

- **Lexical diversity / synonym swapping:** Excessive use of different synonyms for the same noun to avoid repetition — e.g. "the city," "the municipality," "the urban center," "the metropolis" all in one paragraph. This is a weak signal on its own (non-native speakers do it too). Flag when it appears alongside other AI vocabulary. See also `references/word-lists.md` Section 7 (Historical Indicators).
- **Writing style shift:** A sudden change in quality, tone, or vocabulary partway through a text — for example, plain writing that becomes polished and full of buzzwords. This can mean AI-written sections were pasted in. A weak signal on its own; look for it alongside other tells.

---

## Ineffective Indicators — Do NOT Flag

The Wikipedia source page explicitly says these are NOT reliable signs of AI writing. Flagging them causes false positives:

- **Perfect grammar** — many human writers produce clean prose
- **Mixed registers** — humans switch between formal and informal too
- **"Bland" or "robotic" prose** — some humans write plainly; blandness alone proves nothing
- **"Fancy" or academic prose** — academics, lawyers, and specialists write this way naturally
- **A single transition word** — one "Additionally" is normal; only density matters
- **Unsourced content** — humans write unsourced content constantly

---

## Replacement Strategy — Quick Reference

The 20 most common patterns with concrete fixes:

| AI pattern | Human alternative |
|---|---|
| "delve into" | "look at," "dig into," "explore" |
| "crucial role" | "big part," "key part" |
| "the evolving landscape of" | "how [X] is changing" or drop it |
| "serves as a testament to" | "shows," "proves," "is proof that" |
| "leverage" (verb) | "use," "build on" |
| "multifaceted approach" | "approach" (the word adds nothing) |
| "Additionally," | delete, or "And," "Also," |
| "It's important to note that" | delete — just state the thing |
| "Not only X, but also Y" | "X. It also Y." or "X, and Y." |
| "showcasing her commitment to" | "she also [did X]" |
| "I am writing to express my interest in" | "I want to apply for" or "The [role] caught my eye because" |
| "garnered recognition" | "won," "received," "got" |
| "bolstered by" | "backed by," "helped by" |
| "foster innovation" | "encourage new ideas" or be specific |
| "a vibrant community" | "an active community" or describe what makes it so |
| "in the heart of" | "in," "in central," "downtown" |
| "diverse array of" | "range of," "mix of" |
| "responsible for managing" | "managed" |
| "demonstrates expertise in" | "knows," "is experienced in," or show don't tell |
| "spearheaded initiatives" | "led," "started," "ran" |
| "deep dive into" | "close look at," "breakdown of" |
| "robust solution" | "solid solution," "reliable solution" |
| "associated with" | state the relationship directly |
| "Despite these challenges" | "Still," "Even so," or just start the next point |
| "not publicly available" | delete — say what IS known |
| "features a" / "boasts a" | "has" |
| "utm_source=chatgpt.com" in URLs | remove the tracking parameter |

---

## Preserving Human Voice

Do NOT "fix" these. They are markers of human writing. Keep or even introduce them:

- **"there is a" / "there are"** — humans use this constantly
- **"it has a"** — simple and direct
- **"one of the best"** — natural hedged superlative
- **"in order to"** — slightly wordy but very human
- **"the fact that"** — humans reach for this phrase all the time
- **"wrote" not "authored"** — plain verbs signal human
- **"got" not "obtained"** — informal but natural
- **Sentence fragments.** For emphasis. Keep them.
- **Starting with "And" or "But"** — conversational, human
- **Contractions** — don't, it's, won't, can't — keep or add
- **"I think" / "I believe"** — direct first-person opinion
- **Parenthetical asides** (like this one) — casual, human
- **Occasional passive voice** — humans mix active and passive
- **Imperfect transitions** — "Anyway," "So," "Thing is," in informal writing

---

## Output Formats

### Review mode output
```
[Original text with inline annotations]

Each flagged pattern marked with [FLAG: category — explanation — suggested fix]

---
Summary: X patterns found across Y categories.
Most flagged categories: [list top 3]
```

### Rewrite mode output
```
[Rewritten text]

---
Changes made:
- [Brief list of what changed and why, grouped by category]
Human-likeness improvement: before X/5 → after Y/5
```

### Check mode output
```
Human-likeness score: X/5

Category breakdown:
- Vocabulary: X flags
- Significance inflation: X flags
- Copula avoidance: X flags
- Negative parallelisms: X flags
- Hedging disclaimers: X flags
- Chatbot residue: X flags
- Superficial analysis: X flags
- Transition overuse: X flags
- Formatting: X flags
- Rule of three: X flags
- Sentence uniformity: X flags
- Participle phrases: X flags
- Document-specific: X flags
- Vague connection/association: X flags
- Outline conclusions: X flags
- Citation/URL red flags: X flags

Top 3 fixes (highest impact):
1. [Most impactful change with example from the text]
2. [Second]
3. [Third]
```

---

## Update Mode

When the user runs `/humanize update`:

1. Fetch the Wikipedia source page at: `https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing`
2. Read the current `references/word-lists.md` file.
3. Compare the page content against the current word lists:
   - Identify any **new** flagged words, phrases, or categories on the Wikipedia page that are not in word-lists.md.
   - Identify any items the Wikipedia page has **moved to "Historical indicators" or "Ineffective indicators"** — these should be marked as deprecated or removed from the active lists.
   - Identify any **new structural patterns or categories** added to the page.
4. Update `references/word-lists.md`:
   - Add new entries to the appropriate section with plain alternatives.
   - Mark or remove deprecated entries.
   - Add new sections if the Wikipedia page has introduced new categories.
   - Update the "Last updated" date in the header.
5. If major new categories were added, update the Review Checklist in this SKILL.md file to include them.
6. Report to the user:
   - How many new items were added
   - How many items were deprecated/removed
   - Any new categories
   - A summary of the most notable changes
   - The date of the update
