---
name: corrections-log
description: One command that logs what the AI generated next to the user's corrections, works out what to change, and applies it to future outputs. Use before generating content or after the user corrects one.
---

# Corrections Log

One command, one full cycle: **check** the log, **correct** your understanding from the user's fixes, **apply** it so the next output is better. Run all three steps every time this skill is used. Do not ask the user which step they want.

This works for any kind of output: posts, emails, captions, copy, summaries, code comments. It does not depend on any other skill, platform or workflow.

## Defaults

Use these unless the project's own instructions or the user say otherwise. Anything they specify wins; everything they leave out keeps its default.

| Setting | Default |
| --- | --- |
| Log file | `corrections.csv` in the root of the current project |
| Lessons file | `corrections-lessons.md` next to the log |
| Log columns | `date,context,generated,correction,note` |
| `date` | Day of generation, `YYYY-MM-DD`, user's local time |
| `context` | A short label for where the output is for, such as the platform, channel or document type. `General` when none is stated |
| What gets logged | Each finished output the user has seen. Not drafts or internal working text |
| One row | One finished output, even if it has several parts |
| Storage | Local only, never committed or shared |

If the project already has a corrections file with different columns or a different name, follow that file as it is. Do not restructure it.

## The columns

- `date`, `context`, `generated`: filled by you.
- `correction`: the user's fixed version.
- `note`: the user's reason for the change.

`correction` and `note` may be empty. An empty `correction` means nothing needed fixing: the user accepted `generated` as is. Treat those rows as examples of what already works.

## The cycle

### 1. Check
1. Open the log. If it does not exist, create it with the header line.
2. Bring it up to date with this conversation:
   - Any finished output you gave that is not in the log yet gets a new row with `date`, `context` and `generated`.
   - Any correction the user gave in chat goes into `correction` on the matching row, word for word, with their stated reason, if any, in `note`.
3. Read every row, including corrections the user typed into the file themselves.

### 2. Correct
For each row that has a `correction`, compare it with `generated` and work out what changed and, from `note`, why. Group what you find into lessons: short, plain instructions such as "Keep sentences under 15 words" or "Do not open with a question". Where rows disagree, the newer one wins. Rows with an empty `correction` show what to keep doing.

### 3. Apply
1. Rewrite the lessons file from scratch from the whole log, so it always matches the log exactly. Group lessons under a heading per `context`, with shared ones under `General`, and after each lesson give the number of rows that support it.
2. Follow those lessons for the rest of the conversation. If the user's request came with something to generate, generate it now with the lessons applied, then log it as in step 1.
3. Finish with a short report: rows added, corrections recorded, and the lessons that are new or changed since last time. If nothing changed, say so in one line.

## Outside the command

Whenever you are about to generate content in a project that has a lessons file, read it first and follow it, even if this skill was not called by name. If there is a log but no lessons file, run the cycle first.

## Limits

- Never fill `correction` or `note` with your own guesses, and never change `generated` once the row is written.
- The lessons file is yours to rewrite. The user's own instructions, skills and style guides are not: do not edit them. If a lesson looks like it belongs there, say so in the report and let the user decide.
- Where a lesson conflicts with the user's own written rules, their rules win. Mention the conflict in the report.

## File format

- In the log, wrap every field in double quotes. Inside a field, write a double quote as `""`.
- Line breaks inside a quoted field are fine.
- Add rows at the end. Do not reorder or delete rows unless the user asks.

## Keeping it local

- Before the first write in a git repository, make sure both files are ignored. For each one, if `git check-ignore <file>` prints nothing, add the file name to `.git/info/exclude`.
- Do not commit or push either file, and do not paste their contents into anything that leaves the machine.
- Where there is no file access, such as a chat without a project folder, run the same cycle inside the conversation: ask the user to paste their log, then show the rows and lessons you would write.
