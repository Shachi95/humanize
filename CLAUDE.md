# WritingWithAI

This project is a workspace for producing professional documents — resumes, cover letters, emails, and other writing — that read as genuinely human-written and pass AI-detection scrutiny.

## Standing Rule

When writing or editing any document in this project, always avoid vocabulary, sentence structures, and formatting patterns that AI-detection tools flag. Prefer plain, direct English. Use simple verbs. Vary sentence length naturally. Do not over-polish — slight imperfections signal human authorship.

This applies to all writing assistance in this project, not only when `/humanize` is invoked.

## Primary Workflow

1. Draft or paste text into the project.
2. Run `/humanize check` for a quick scorecard.
3. Run `/humanize rewrite` to get a human-sounding version.
4. Run `/humanize review` to see annotated flags without rewriting.
5. Run `/humanize update` periodically to refresh the word lists from the latest Wikipedia source.

## File Conventions

- Documents go in the project root or a `drafts/` subdirectory.
- Output files keep their original name — no special suffixes.
