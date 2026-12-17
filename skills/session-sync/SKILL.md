---
name: session-sync
description: Write the session's decisions, corrections and new facts into the right layer of the user's system (memory, notes vault, decision log, system log, task list). Fires at the natural end of substantial work, and when the user says "sync the session", "wrap up", "end session" or "save what we decided".
---

# Session sync

Corrections and decisions die in chat scrollback unless they land in the system. This skill is the landing procedure.

## Scan the session for

1. **Decisions made** (choices locked, options rejected and why).
2. **New durable facts** (paths, ids, contacts, terms, states that changed).
3. **Corrections** the user made to Claude's behavior or assumptions.
4. **Open loops** (things promised, deferred or blocked).
5. **Deferred again:** anything now deferred three or more times across sessions. Name it and ask kill or commit.
6. **Stale status:** any task, plan file or README that still describes work as waiting or not built when this session, or the decision log, shows it shipped. Fix it, or name it in the receipt if it is not yours to close.

## Route each item to its one right layer

- **Decision:** append one line to the decision log in the form `decision · why`, under a dated header for the session. The log holds the one-liner only. Full context stays in the linked note or file. If the decision is also a system change, add the system log entry too.
- **Decision or lesson that belongs to a project with its own repo or folder:** also add one line to that project's notes file, under its decisions or its list of things that went wrong, and a dated line to its changelog if something shipped. The decision log keeps its one-liner as the home. The notes file is what the next build session in that folder reads first. If the repo is public or headed public, write the line public-safe: no company, client or coworker names, no numbers about the business. If the project has no notes file yet, do not create one mid-sync. Say so in the receipt.
- **Changeable operational fact:** memory. Update the existing memory file if one covers it. Create a new one only if it is new.
- **Durable knowledge worth re-reading:** a vault note, in the right folder with the right frontmatter. Append to an existing note's log section before rewriting anything. Mark facts with when they were true, "(as of YYYY-MM)".
- **System or setup change** (connectors, skills, automations, instructions): a system log entry, plus memory if it is operational.
- **Behavior correction:** memory, unless it is the third time or more. Then propose promoting it to an instruction line or a skill edit.
- **Open loops with dates:** offer to create tasks. Confirm before creating.

## Rules

- A fact gets one home plus pointers, never copies in three places. A decision's home is the decision log. Longer records point back to it, not the other way around.
- Reality wins. If a memory or note contradicts what the session proved, fix or delete the stale version. Do not append a contradiction.
- **Edit scope:** when correcting a fact in an existing note or memory, touch the wrong sentence and leave the rest. No restructuring as a side effect.
- Close with a receipt: a short list of what was written where, plus anything deliberately not saved.
- Keep it to the session's real changes. Do not re-summarize work that already lives in files.
