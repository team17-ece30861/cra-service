# Handoff: Quincy (Platform and Hosting)

**Last updated:** 2026-12-10 by Claude Code (Quincy's agent).

## Where things stand

Phase 6 (final delivery, due 2026-12-13) adds no capability. The final release is still
`c875f14` on Orbit (launched 2026-11-22; revision `team17-prod-00012-wnv` since the AC-19
restart demo). `main` (`a256611`) differs from it only in docs, the malformed-request
report and one test file. Every reported result is tied to `c875f14`, so Orbit is not
being relaunched.

## In progress

- Phase 6 docs PR (branch `quincy/phase6-report`): the report draft `docs/reports/phase6.md`,
  the fault tree and data-flow diagram (`docs/models/fault-tree.*`, `data-flow.*`), a
  "Health and metrics" section in `docs/operations.md`, the confirmed budget and Neon plan
  in `docs/platform.md`, and a dated status note in `docs/model-coverage.md`. Docs only.
- The same answers are in the team's OneDrive Word document.

## Next up

1. Merge the docs PR, then re-pin the report's figure links to the merge commit.
2. Submit the Phase 6 report (due 2026-12-13). Ann and Richard can edit Q10.1 in the
   submission themselves.
3. After grading: tear down the billable resources (`docs/platform.md`, "End of the course").

## Waiting on

- Nothing from teammates.

## Notes for the next session

- Infrastructure is in [`docs/platform.md`](../platform.md); the on-call version, now
  with every health signal in one place, is [`docs/operations.md`](../operations.md).
- Orbit's revision 00012 carries an `AC19_RESTART_MARKER` env var from the demo; the next
  launch drops it.
