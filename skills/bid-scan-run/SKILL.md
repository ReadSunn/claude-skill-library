---
name: bid-scan-run
description: Run the bid scanner and route what it finds. Use when the user says "run the scan", "check for new bids", "weekly update", "full scan" or "scan for new projects". Two modes: a weekly update (incremental, fast) and a full scan (every project, one to two hours).
---

# Bid scan run

One skill, one canonical copy of the scanner.

## System facts

- **Canonical scripts:** the scanner and the report builder live in one folder on the user's machine. A second copy of the scripts sits in a cloud synced folder.
- **Secrets** live only in one config file in the user profile, outside anything synced. Both scripts load it first and print that credentials came from the secure config. A warning about a legacy config means the secure file is missing. Stop and tell the user.
- Never copy, create or restore a config file inside the synced folder, and never print secret values.
- Two models are used inside: a small one for tier 1 triage and a large one for tier 2 analysis.

## Step 0, always: parity check (scripts only)

Compare hashes of the canonical scripts against the synced copies. If they differ, canonical wins: back up the synced copy with a dated suffix, copy canonical over it, and report the drift. Never run a drifted copy. Leave the config file out of this check.

## Step 1: run, from canonical

- **Weekly update** (default): incremental. Only projects that are new since the last run.
- **Full scan** (on request, or if the last run is more than three weeks old; confirm first because it takes one to two hours): re-reads everything and sets a new baseline.
- Stream progress. Do not kill a long tier 2 phase.

## Step 2: sanity check the output

**Broken key signature:** every project flagged and none relevant means an auth failure that looks like results, because tier 1 flags when it is unsure. If you see it, stop. Check the key in the secure config by length and prefix only, never print it, and do not report the results as real.

## Step 3: route results

1. Brief: new projects found, how many were flagged as relevant, and which ones survive the fit gate (work a small crew can do itself).
2. For each survivor, offer to log it with the bid-note skill (vault note plus pipeline entry, confirm first).
3. Anything due inside 10 business days goes at the top.

## Notes

- Run from the machine that has the scanner and the secure config. If the files are unreachable, say so. Do not try to rebuild the scan in a browser.
- The report builder emails the briefing to everyone on the recipients list, partners included.
- More feeds are planned for a second version. Do not improvise them into this run.
