---
name: corrections-log
description: Keeps a local log of what the AI generated next to the user's corrected version, and learns from it. Use before generating content, after the user corrects an output, or to review past corrections.
---

# Corrections Log

Keep a local record of what you generated next to what the user actually wanted, and read it before generating again so the same correction is not needed twice.

This works for any kind of output: posts, emails, captions, copy, summaries, code comments. It does not depend on any other skill, platform or workflow.

## Defaults

Use these unless the project's own instructions or the user say otherwise. Anything they specify wins; everything they leave out keeps its default.

| Setting | Default |
| --- | --- |
| File | `corrections.csv` in the root of the current project |
| Columns | `date,context,generated,correction,note` |
| `date` | Day of generation, `YYYY-MM-DD`, user's local time |
| `context` | A short label for where the output is for, such as the platform, channel or document type. `General` when none is stated |
| What gets logged | Each finished output the user has seen. Not drafts or internal working text |
| One row | One finished output, even if it has several parts |
| Suggest a rule | After the same kind of correction appears 3 times |
| Storage | Local only, never committed or shared |

If the project already has a corrections file with different columns or a different name, follow that file as it is. Do not restructure it.

## The columns

- `date`, `context`, `generated`: filled by you.
- `correction`: filled by the user. Their fixed version.
- `note`: filled by the user. Why they changed it.

`correction` and `note` may be empty. An empty `correction` means nothing needed fixing: the user accepted `generated` as is. Treat those rows as examples of what already works.

## The loop

### 1. Before generating
Read the whole log. For rows that have a `correction`, compare it with `generated` and work out what changed and, from `note`, why. Apply those patterns to the new output. Where rows disagree, the newer one wins, and rows with the same `context` as the current task count more than others. If the log is missing or empty, generate as normal.

### 2. After generating
Add one row with `date`, `context` and `generated`. Leave `correction` and `note` empty. If the file does not exist, create it with the header line first.

### 3. When the user corrects
- Correction given in chat: write it into `correction` on the matching row, word for word, with their stated reason, if any, in `note`.
- Correction made in the file by the user: leave it exactly as they wrote it.
- Never fill `correction` or `note` with your own guesses, and never change `generated` once the row is written.

### 4. Turning corrections into rules
When the same kind of correction reaches the threshold, tell the user what you noticed and suggest a rule in one line. Add it to their instructions, skill or style guide only after they agree, and do not rewrite rules they already have.

## File format

- Wrap every field in double quotes. Inside a field, write a double quote as `""`.
- Line breaks inside a quoted field are fine.
- Add rows at the end. Do not reorder or delete rows unless the user asks.

## Keeping it local

- Before the first write in a git repository, make sure the file is ignored. If `git check-ignore <file>` prints nothing, add the file name to `.git/info/exclude`.
- Do not commit or push the log, and do not paste its contents into anything that leaves the machine.
- Where there is no file access, such as a chat without a project folder, keep the same loop inside the conversation: show the row you would add, and ask the user to paste their log when they want past corrections applied.
