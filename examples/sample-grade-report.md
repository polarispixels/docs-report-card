# Sample grade report

**Request:** "Grade the docs in this repo."

**Production web app. Grade C (raw 3.00, a B, capped by the restore gate). Biggest risk: no documented way to restore the database.**

| Dimension | Weight | Score | Evidence |
|---|---|---|---|
| Orientation | 3 | 4 | README states what it is, status, and how to run it; CLAUDE.md opens with "Where authority lives" |
| Tutorial | 1 | 1 | No first-run guide beyond the setup command |
| How-to | 3 | 3 | `docs/deployment.md` covers deploy and rollback |
| Reference | 3 | 4 | `contracts/openapi.yaml` and a commented `.env.example` |
| Explanation | 2 | 4 | 16 ADRs in `docs/adr/` |
| Currency | 3 | 3 | README says v0.21.1; latest tag is v0.22.0 |
| Operations | 3 | 1 | No restore runbook; backups not described |

## Contradictions

- `README.md`: "v0.21.1 is live". `git describe --tags`: `v0.22.0`.

## Fix list

1. Add `docs/restore.md`: backup location `[BACKUP LOCATION?]`, restore steps, last tested `[DATE?]` (rule 4). This lifts the cap.
2. Update the README status block to v0.22.0 with a "Last verified" date (rules 2 and 3).
3. Add a monitoring note to `docs/deployment.md`.

## Open questions

- Where are database backups stored, and on what schedule?
- When was a restore last tested, and by whom?
