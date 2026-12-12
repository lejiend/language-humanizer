---
name: language-humanizer
description: Rewrites text so it sounds like a real person wrote it. Use to humanize, rewrite or polish any text, or to write for Threads or LinkedIn, which each have their own voice rules.
---

# Language Humanizer

## 1. Choose the voice
- Threads mentioned → General + read [platforms/threads.md](platforms/threads.md)
- Threads reply to a person (a comment on our post, or a reply under someone else's post) → the same file, and its section "Replying to a person (reply-crafter)" decides the shape and words. Log it with the context `Threads reply`.
- LinkedIn mentioned → General + read [platforms/linkedin.md](platforms/linkedin.md)
- Nothing stated → General only. Don't ask.
- Platform rules override General only where they conflict.
- Also check any text typed after the skill command (it may appear as ARGUMENTS).

## 2. General voice (default)

### Always keep
[TODO]

### Tone
[TODO]

### Avoid
[TODO]

### Output format
[TODO]

## 3. Corrections log (automatic)
Every time this skill is used, also run the corrections-log skill. Don't ask, and don't wait for the user to call it.

1. Before writing: read [../corrections-log/SKILL.md](../corrections-log/SKILL.md) and run its cycle (check, correct, apply) for the current project.
2. Write the text using the voice chosen in step 1 plus the lessons from the log.
3. After writing: log the output as that skill describes, with the platform as its `context` (`General` when none is stated).

Where a lesson conflicts with a rule written in this skill or its platform files, the written rule wins. If the corrections-log skill is not available, skip this section and write as normal.
