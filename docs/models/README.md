# Models as delivered (Phase 5)

Phase 5's [model-coverage mapping](../model-coverage.md) versions the design
requirements derived from these models, the architecture and milestone targets.
Its executable scenario manifest keeps incomplete checks visible. This is a
design-to-test mapping, not a claim that every proposed Phase 5 feature or updated
diagram has been delivered.

The Phase 2 models (Sections 3.2 and 7.1), redrawn to match the system as actually
delivered at the end of Phase 5 (Phase 4 changes are kept below for the record). Each `.mmd` file is the Mermaid source; each `.png` is its
render (mermaid-cli 11.4.2), checked by eye for overlaps and against the code for accuracy.

**Notation, shared by all three:** rounded boxes are states; plain boxes are components.
Everything drawn exists in the delivered system (the Phase 3 versions drew Phase 4 parts
dashed). Every diagram has a legend. An independent AI session (one that didn't draw them)
checked all three against the code on 2026-11-01; its findings were fixed before merge.

Added in Phase 6 (analysis models for the final report; no behavior changed):

| Model | What it shows | Files |
|---|---|---|
| Fault tree (Phase 6 Q7.2) | How the early-warning submission can fail to return a successful response within 1 s (REQ-17), with AND/OR gates; `FM-xx` labels match the FMEA in the Phase 6 report. | `fault-tree.*` |
| Data-flow diagram (Phase 6 Q9.1) | External entities, processes, data stores and flows of the deployed system, with trust boundaries TB-1 to TB-4 (dashed boxes), for the threat model. | `data-flow.*` |

| Model | Changed in Phase 5 | What changed and why | Files |
|---|---|---|---|
| A. Ticket lifecycle (state machine) | No | Phase 5 added no states or transitions. | `model-a-ticket-lifecycle.*` |
| B. Report status (state machine) | No | Unchanged. | `model-b-report-status.*` |
| C. Required fields per draft (table) | Yes | The early warning's member states may be exactly `["unknown"]`, which counts as filled in, because Art. 14(2)(a) asks for them only "where applicable" (Q9, contract 0.3.0). | `docs/spec.md` |
| D. Deadline examples (table) | No (wording) | The examples are unchanged; the fix time is now defined as the first corrective or mitigating measure (Q8), which changes no example. | `docs/spec.md` |
| E. Deployed tester run (state machine) | New | The behavioral model for Phase 5's tester changes: `ready` → `running` → `finished`, one running session at a time, a heartbeat, and recovery of a run cut off by a restart; failure paths dotted. | `model-e-tester-run.*` |
| Section 7.1 architecture and data flow (component diagram) | Yes | Adds what Phase 5 delivered: gzip in the middleware, the console's sign-in lockout (`SignInFailure` table) and in-place saves, the deployed tester's one-run rule, heartbeat and cleanup, kept database connections, and the Cloud Monitoring alert that emails Team 17 on any 5xx. | `architecture.*` |

| Model | Changed in Phase 4 | What changed and why | Files |
|---|---|---|---|
| A. Ticket lifecycle (state machine) | Yes | Recording the three reports and closing a reportable ticket as `resolved` are now delivered, so they're solid. The reportable state lists what can be read and recorded (all four drafts; the three reports once each, in order), and each closed state says whether drafts are readable (Q3). | `model-a-ticket-lifecycle.*` |
| B. Report status (state machine) | Yes | `submitted` and `submitted_late` are delivered. Adds `overdue` → `submitted` (a report recorded with a `submitted_at` at or before its due time) and the two-way `submitted` ↔ `submitted_late` transitions when a later edit moves the deadline (Q4, agreed with Team 21); Phase 2 drew the submitted states as final. Also adds the transitions for three cases an independent check found reachable but undrawn: a report can already be `overdue` at triage (Model D E1), a fix given at intake skips `awaiting_fix`, and clearing the fix sends an unrecorded final report back to `awaiting_fix`. | `model-b-report-status.*` |
| C. Required fields per draft (table) | No | Delivered exactly as specified; the tester checks every draft against the table. The early-warning fields are still stricter than Art. 14(2)(a); the pod agreed to allow "unknown" (Q9), which needs a contract change in Phase 5. | `docs/spec.md` |
| D. Deadline examples (table) | No | The delivered service reproduces E1 to E8 exactly (shared test file, `pod-k-shared/tests/`, checked by Team 21). | `docs/spec.md` |
| Section 7.1 architecture and data flow (component diagram) | Yes | Adds what Phase 4 delivered: draft, submission and close routes, the Model C draft builder and the submission, close and listing rules, the `ReportSubmission` table, and the console (`/console/`, Django sign-in instead of the bearer token, calling the ticket routes in-process). Also adds the course's cross-team testing interface (test setup and report, the deployed tester, its subprocess, and their session tables), which existed since Phase 3 but was missing from the Phase 3 drawing. Now has a legend. | `architecture.*` |

To re-render after an edit: `npx -p @mermaid-js/mermaid-cli@11.4.2 mmdc -i <file>.mmd -o <file>.png -b white -s 2`,
then look at the image before committing.
