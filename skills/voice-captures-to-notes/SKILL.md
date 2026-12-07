---
name: voice-captures-to-notes
description: Process voice-recorder transcripts into the notes vault and the task list, from a recorder's connector or from files dropped in the vault inbox. Use when the user says "process my transcripts", "pull my recordings", "file my captures", or a scheduled task requests transcript processing.
---

# Voice captures to notes

Turn raw voice captures into filed vault notes and tasks. Works two ways. Check in this order.

## Source A: the recorder's connector (preferred)

1. Look for the recorder's tools (search conversations, get a conversation, search action items). If they are absent, fall back to Source B.
2. Default window: captures since the last processing run (check the processing log below). Otherwise the last 48 hours. Always pass a tight date bound. An unbounded "recent" call returns full transcripts and overflows context.
3. If full transcripts are not available on the user's plan, work from search results and action items, and say so.
4. Known transcription problems, both of which have caused real damage: job numbers get transcribed as ordinary words, and speaker names get invented or merged. Cross-check any note built from a transcript against the live task for that project before letting it stand as fact.

## Source B: vault inbox drops

Text or markdown files in the vault's transcript inbox folder. Raw rule: originals are never edited.

## Per capture

1. **Classify:** meeting, idea, task dump, study thought or journal. Judge which area of the user's life it belongs to.
2. **Create the note** in the right folder, using the vault's frontmatter (`type`, `area`, `status` if it is a project, `created`). Sections: a context line (who, when, where if known), **Decisions**, **Action items**, **Notes** and a log. Link people and projects. Meeting notes point at their project's hub note so the hub's backlinks build the trail for that project.
3. **Action items:** offer to push them to the task list, with the area set. Anything about a bid is also offered to the bid pipeline. Confirm before creating anything. List them first.
4. **Archive the raw:** inbox files move to a Processed folder after their note exists. Move, never delete. For connector captures, record the capture id in the note's log.
5. **Trivial captures** (reminders, one-liners): no note, just the task offer. Do not manufacture notes for noise.

## Weekly synthesis mode

On "synthesize my week": read this week's transcript notes and deliver the synthesis in the reply: themes, decisions and dropped threads, with the source notes linked. Do not write a note for it by default. If the synthesis is worth keeping, offer to file it as a dated note in the area it most concerns.

## Processing log

Keep one log file in the transcript inbox: one dated line per run with captures processed, notes created and tasks pushed. This is how the next run knows where to start.
