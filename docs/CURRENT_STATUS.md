# Korako Yolawani — Current Public Status

**Observed:** 2026-12-03 (Europe/Ljubljana)  
**Product state:** active prototype / reliability validation  
**Production-ready:** no  
**Latest merged public commit:** `f8874de` (2026-10-27) — tagline alignment, public-evidence check passed

This page is a sanitized status. It does not authorize a merge, a deploy, outreach, paid spend, or a runtime start.

## What stands

- The public tagline on `main` remains **A More Human Tomorrow.**
- The public trust and evidence harness is unchanged since the last merged proof work. A passing public-evidence check shows the harness still runs. It does not show a live product, a customer outcome, or a measured time saving.
- The canonical implementation stays private. This repository is the diligence surface, not the running system.
- Governance still separates prepared, executed, and verified. A draft pull request is not a merged claim.

## What is not verified

The active product gate remains **M1 — one voice, one session, one state machine**.

M1 is **not verified done**.

- The published physical voice acceptance count remains **0 of 10**.
- On 2026-11-21 an attempt to start the approved local runtime did not complete. Windows Smart App Control blocked an unsigned local speech component. No Windows security exception was added, and the start was not repeated.
- That start was not retested on 2026-12-03. No listener, session, or live voice pass is claimed for this date.
- Customer demand, revenue, and business results remain untested.

## Drafts left unmerged

These public drafts were open on 2026-12-03 and are not part of `main`:

| Draft | Why it stays a draft |
| --- | --- |
| #18 companion vision (2026-11-07) | Wording review. Checks passed. Not merged. |
| #17 status + Devil Mode (2026-10-01) | Written before the 20–27 October `main` edits. Stale if merged as-is. |
| #13–#15 | Older September and 1 October proposals. Merging them would republish claims that later `main` already superseded or never accepted. |

Private development lines were not updated by this change. Unmerged private candidates stay unmerged until a separate review accepts them.

## Boundary

```text
PUBLICLY VISIBLE != COMPLETE PRODUCT
PUBLICLY REPRODUCED != PRODUCTION READY
PREPARED != EXECUTED != VERIFIED
```

No machine names, local paths, credentials, or private operational logs belong in this repository.
