# WritingWithAI — Humanize Skill

A Claude Code skill that reviews and rewrites your documents so they don't get flagged as AI-generated. Built from Wikipedia's comprehensive [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) reference.

## Installation

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated.

### Option A: Clone the whole project

```bash
git clone https://github.com/YOUR_USERNAME/WritingWithAI.git
cd WritingWithAI
claude
```

The skill is ready to use — Claude Code picks it up automatically from `.claude/skills/`.

### Option B: Copy the skill into an existing project

If you already have a project and just want the `/humanize` command:

```bash
# From inside your project root
mkdir -p .claude/skills/humanize/references

# Copy the two skill files
curl -sL https://raw.githubusercontent.com/YOUR_USERNAME/WritingWithAI/main/.claude/skills/humanize/SKILL.md \
  -o .claude/skills/humanize/SKILL.md

curl -sL https://raw.githubusercontent.com/YOUR_USERNAME/WritingWithAI/main/.claude/skills/humanize/references/word-lists.md \
  -o .claude/skills/humanize/references/word-lists.md
```

Optionally copy `CLAUDE.md` to your project root if you want the standing rule (Claude avoids AI patterns in all writing, not just when you call `/humanize`):

```bash
curl -sL https://raw.githubusercontent.com/YOUR_USERNAME/WritingWithAI/main/CLAUDE.md \
  -o CLAUDE.md
```

### Verify it works

Open Claude Code in the project directory and type `/`. You should see `humanize` in the autocomplete list. If not, make sure the files are in `.claude/skills/humanize/` relative to the directory you opened Claude Code in.

## Quick Start

1. Open this project in Claude Code.
2. Paste your text or give a file path, then run one of:

```
/humanize check       — Get a scorecard: human-likeness rating, flag counts, top fixes
/humanize review      — See your text annotated with inline flags (no rewriting)
/humanize rewrite     — Get a rewritten version that sounds human + change summary
/humanize update      — Pull the latest patterns from Wikipedia and refresh the word lists
```

## What It Catches

The skill checks for 16 categories of AI writing patterns:

| # | Category | Example |
|---|---|---|
| 1 | Flagged vocabulary | "delve," "crucial," "leverage," "multifaceted" |
| 2 | Significance inflation | "serves as a testament to," "pivotal role" |
| 3 | Copula avoidance | "functions as" instead of "is" |
| 4 | Negative parallelisms | "not just X, but also Y" overuse |
| 5 | Hedging disclaimers | "it's important to note that" |
| 6 | Chatbot residue | "I hope this helps," "Certainly!" |
| 7 | Superficial analysis | "fostering," "enhancing," "valuable insights" |
| 8 | Transition overuse | "Additionally," "Furthermore," "Moreover" |
| 9 | Formatting tells | Excessive em dashes, boldface, title-case headings |
| 10 | Rule of three | AI defaults to listing things in threes |
| 11 | Sentence uniformity | AI clusters sentence length between 8–20 words |
| 12 | Participle phrases | "Leveraging advanced techniques, the team…" |
| 13 | Document-specific | Resume, cover letter, and email patterns |
| 14 | Vague connection | "associated with," "in connection with" |
| 15 | Outline conclusions | "Despite these challenges," "Future Outlook" |
| 16 | Citation/URL red flags | Tracking params, placeholder URLs, broken links |

## Document Types

The skill has specific guidance for:

- **Resumes** — Flags "responsible for," ornate headings, present-participle bullets, and templated "Awards and Recognition" sections.
- **Cover letters** — Flags "I am writing to express my interest in" openers and stiff closings. Encourages contractions and a conversational tone.
- **Professional emails** — Flags "I hope this email finds you well" and "Please don't hesitate to reach out." Gets to the point.

The skill auto-detects document type from the text structure.

## Keeping It Current

AI writing patterns change as models evolve. Run `/humanize update` periodically — it fetches the latest version of the Wikipedia source page and updates the word lists with any new patterns, removes deprecated ones, and reports what changed.

## How It Works

The skill doesn't just flag problems — it gives concrete replacements:

| AI pattern | Human alternative |
|---|---|
| "delve into" | "look at," "dig into" |
| "crucial role" | "big part," "key part" |
| "leverage" | "use," "build on" |
| "serves as a testament to" | "shows," "proves" |
| "Additionally," | "And," "Also," or just start the sentence |
| "I am writing to express my interest in" | "I want to apply for" |
| "responsible for managing" | "managed" |

It also knows what NOT to fix. Constructions like "there is a," "in order to," sentence fragments, and contractions are markers of human writing — the skill preserves them.

## Project Structure

```
WritingWithAI/
├── README.md                          ← You are here
├── CLAUDE.md                          ← Standing rule: avoid AI patterns project-wide
├── .claude/
│   ├── settings.json
│   └── skills/
│       └── humanize/
│           ├── SKILL.md               ← Main skill (slash command logic)
│           └── references/
│               └── word-lists.md      ← Exhaustive flagged-word tables
└── drafts/                            ← Put your documents here (optional)
```

## Tips

- **Start with `/humanize check`** to see how your text scores before rewriting.
- **The standing rule in CLAUDE.md** means Claude avoids AI patterns in this project even without invoking `/humanize` — just asking Claude to write or edit here will apply the basics.
- **Put documents in the project root or `drafts/`** — the skill reads files from anywhere in the project.
- **After a rewrite, run `check` again** to verify the score improved.
