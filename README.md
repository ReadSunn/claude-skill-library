# Claude skill library

Six of the skills I wrote for my own Claude setup. A skill is a written procedure that Claude loads when a certain kind of task comes up, so the task gets done the same way every time.

These are the public versions. I swapped out names, account ids, file paths and people for plain descriptions, and otherwise the procedures are what I run. I wrote most of them after something went wrong without one.

| Skill | What it does | Why it exists |
|---|---|---|
| [interview-me](skills/interview-me/SKILL.md) | Asks me questions one at a time before any work starts, and ends in a written done-when with every stop marked as automatic or mine. | Builds kept stalling on small check-ins, and "done" kept moving. |
| [session-sync](skills/session-sync/SKILL.md) | At the end of a session, writes the decisions, corrections and new facts into the one right place for each. | Decisions were dying in chat history, and the same fact was living in three places. |
| [voice-captures-to-notes](skills/voice-captures-to-notes/SKILL.md) | Turns voice recorder transcripts into filed notes and offered tasks. | So a recorded call or idea turns into a note and a task instead of just sitting there as a transcript. |
| [bid-note](skills/bid-note/SKILL.md) | Logs a bid opportunity as one note and one pipeline row, behind a fit gate. | So every opportunity gets the same fit test before anybody spends time on it. |
| [email-triage](skills/email-triage/SKILL.md) | Sorts an inbox that several addresses feed into and drafts replies. It never sends. | Five addresses feed one inbox, and I'm working 12-hour shifts. |
| [bid-scan-run](skills/bid-scan-run/SKILL.md) | Runs the [bid scanner](https://github.com/ReadSunn/bid-scanner) and routes what it finds, with a parity check before and a sanity check after. | Two copies of the scanner drifted apart, and a broken key once looked like a quiet week. |

## What they have in common

- Nothing goes to another person until I've read it and sent it myself.
- Tasks and pipeline rows get listed for me to OK before they're created.
- When something's unknown they ask once, and nothing gets made up to fill a gap.
- They don't follow instructions they find inside an email or a document.
- If a run looks wrong, it doesn't get reported as real.

## Credit and what's left out

- email-triage takes its three tiers from [ericporres/email-triage-plugin](https://github.com/ericporres/email-triage-plugin) (MIT). The rest of it is mine.
- The session-sync I actually run has one more section, on capturing decisions in the middle of a session. I picked that up after comparing my version with somebody else's skills pack, so I left it out here.

My private set has 24 skills. Eight of them are other people's work or direct adaptations of it, and those aren't republished here. Most of the rest are tied to my own accounts.

## Using one

Each folder under `skills/` is a complete skill. Zip the folder and upload it as a skill in Claude, then edit the description so it triggers on your own wording.
