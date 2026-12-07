---
name: bid-note
description: Log a new bid opportunity as one vault note plus one pipeline entry, from a solicitation (pasted text, a URL, scanner output or an email). Use when the user says "log this bid", "new bid note", "add this to the pipeline" or "write up this opportunity".
---

# Bid note

One opportunity in, one vault note and one pipeline entry out.

## Inputs

Accept any of: pasted solicitation text, a URL (fetch it), a bid scanner result, a forwarded email. If key facts are missing after reading, ask once for the gaps (owner, due date, scope). Do not guess.

## Step 1: fit gate, before writing anything

Apply the company's bid-fit rule from the scanner's reference note: can a small crew with rented equipment realistically do this work itself? Large federal prime or sub programs that need engineer stamps, tank inspection certification, bonding or certified welders are a PASS.

State the verdict (PURSUE, STRETCH or PASS) with one sentence of reasoning. If PASS, ask whether to log it anyway as a thin note with stage set to Passed, or drop it.

## Step 2: vault note

Create `Bids/<Project Name>.md`:

```
---
type: project
area: company
status: active
created: YYYY-MM-DD
---
# <Project Name>
**Owner/GC:** · **Due:** · **Est. size:** · **Source:**
**Fit verdict:** PURSUE/STRETCH/PASS, <one line>

## Scope
<coating, painting and blasting scopes, surfaces, spec callouts, site and season constraints>

## Contacts
## Open questions
## Log
- YYYY-MM-DD: logged.
```

Link it to the scanner's reference note and to any related bids.

## Step 3: pipeline entry (confirm first)

Show the row, then on confirmation create it in the bid pipeline database: name, stage (default Evaluating), due date, owner or GC, estimated size, link or source. If there is a due date, also offer a task reminder about 5 business days before.

## Rules

- Never fabricate scope details or dates. Put unknowns in [brackets].
- Check both layers for a duplicate first (the Bids folder and the pipeline). Update the existing entry instead of making a second one.
- Bid math lives elsewhere. Estimating happens in the estimating tools, not in this note. This is intel and tracking.
