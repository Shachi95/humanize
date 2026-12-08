# Humanize

A Claude Code skill that reviews and rewrites documents so they read as human-written and pass AI-detection tools. Based on Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).

## Installation

You need [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and authenticated.

### Option A: Clone this project

```bash
git clone https://github.com/Shachi95/humanize.git
cd humanize
claude
```

Claude Code picks up the skill automatically from `.claude/skills/`.

### Option B: Add to an existing project

If you already have a project and just want the `/humanize` command:

```bash
# From your project root
mkdir -p .claude/skills/humanize/references

curl -sL https://raw.githubusercontent.com/Shachi95/humanize/main/.claude/skills/humanize/SKILL.md \
  -o .claude/skills/humanize/SKILL.md

curl -sL https://raw.githubusercontent.com/Shachi95/humanize/main/.claude/skills/humanize/references/word-lists.md \
  -o .claude/skills/humanize/references/word-lists.md
```

Optionally copy `CLAUDE.md` to get the standing rule (Claude avoids AI patterns in all writing, not just when you call `/humanize`):

```bash
curl -sL https://raw.githubusercontent.com/Shachi95/humanize/main/CLAUDE.md \
  -o CLAUDE.md
```

### Verify

Open Claude Code in the project directory and type `/`. You should see `humanize` in the list.

## Where it runs

The skill works anywhere Claude Code runs:

| Interface | How to open |
|---|---|
| **Desktop app** (Mac / Windows) | Open the app, select this project folder, type `/humanize` |
| **VS Code / JetBrains** | Open the project, then open the Claude Code panel |
| **Terminal** | `cd humanize && claude` |
| **Web** | [claude.ai/code](https://claude.ai/code) — open the project from your browser |

Same commands, same results in all of them.

## Quick start

Open this project in Claude Code and run one of:

```
/humanize check       — Scorecard: human-likeness rating, flag counts, top fixes
/humanize review      — Annotated flags inline (no rewriting)
/humanize rewrite     — Rewritten version + change summary
/humanize update      — Refresh word lists from Wikipedia
```

You can also just paste text and ask Claude to clean it up. The standing rule in `CLAUDE.md` means Claude avoids AI patterns in this project even without the slash command.

## What it catches

16 categories of AI writing patterns:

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
| 10 | Rule of three | AI defaults to groups of three |
| 11 | Sentence uniformity | Sentences clustered between 8-20 words |
| 12 | Participle phrases | "Leveraging advanced techniques, the team..." |
| 13 | Document-specific | Resume, cover letter, and email patterns |
| 14 | Vague connection | "associated with," "in connection with" |
| 15 | Outline conclusions | "Despite these challenges," "Future Outlook" |
| 16 | Citation/URL red flags | Tracking params, placeholder URLs, broken links |

## Document types

The skill auto-detects document type and applies specific checks:

- **Resumes** — Flags "responsible for," ornate headings, present-participle bullets, templated "Awards and Recognition" sections
- **Cover letters** — Flags "I am writing to express my interest in" openers and stiff closings
- **Professional emails** — Flags "I hope this email finds you well" and "Please don't hesitate to reach out"

## How it works

It doesn't just flag problems — it gives concrete replacements:

| AI pattern | Human alternative |
|---|---|
| "delve into" | "look at," "dig into" |
| "crucial role" | "big part," "key part" |
| "leverage" | "use," "build on" |
| "serves as a testament to" | "shows," "proves" |
| "Additionally," | "And," "Also," or just start the sentence |
| "I am writing to express my interest in" | "I want to apply for" |
| "responsible for managing" | "managed" |

It also knows what NOT to fix. Things like "there is a," "in order to," sentence fragments, and contractions are human writing markers. The skill keeps them.

## Keeping it current

AI writing patterns change as models evolve. Run `/humanize update` to fetch the latest Wikipedia source page and refresh the word lists. It adds new patterns, removes deprecated ones, and reports what changed.

## Project structure

```
humanize/
├── README.md
├── CLAUDE.md                          ← Standing rule: avoid AI patterns project-wide
├── LICENSE
└── .claude/
    └── skills/
        └── humanize/
            ├── SKILL.md               ← Skill logic and review checklist
            └── references/
                └── word-lists.md      ← Flagged words, phrases, and alternatives
```

## Tips

- Start with `/humanize check` to see how your text scores before rewriting.
- After a rewrite, run `check` again to verify the score improved.
- Put documents in the project root or a `drafts/` folder. The skill reads files from anywhere in the project.
- The `CLAUDE.md` standing rule means Claude avoids AI patterns here even without `/humanize`.

## License

MIT
