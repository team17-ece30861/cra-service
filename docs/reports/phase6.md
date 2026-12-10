# Phase 6 report: Team 17's answers

Answers for the Phase 6 document (final delivery). Each section matches an
`[ANSWER PLACEHOLDER]` in the Word document. Evidence for run results is in
[`docs/system.md`](../system.md) ("Recorded runs"). Citation numbers follow the reference
list in Q11 ([1] is the Cyber Resilience Act).

Links to code point at the final release commit `c875f14`. Links to documents point at
`a256611` (the head of `main`), which adds only documentation and test-tooling changes
on top of `c875f14` (no service code changed; see Q3.1).

## Cover

Team members and date: each teammate types their own name and Purdue username in the Word document (Quincy DeKlerk, Richard Lin, Ann Zuo).

Team identifier: 17 │ Pod identifier: K

Assigned regulation: Regulation (EU) 2024/2847, the Cyber Resilience Act (CRA) [1]

System name: Team 17 CRA Reporting Service (with its console, Ledger)

Team GitHub repository: https://github.com/team17-ece30861/cra-service

## Q1.1 Complete-system summary

**System purpose, users, and workflows:** Our service tracks actively exploited vulnerabilities through the CRA's Article 14 reporting workflow for a manufacturer, so a report that comes in at 5 PM on a Friday still gets its 24-hour early warning on time [1, Art. 14(1)-(2)]. Its users are the manufacturer's product security and compliance staff, who use it through the common HTTPS API or our console (Ledger, at `/console/`), plus Team 21 and the course staff, who test it through the same API and our deployed tester. The core workflow is: record an incoming vulnerability report as a ticket, triage it (actively exploited with an awareness time, or closed as not reportable), watch the three deadlines (early warning at awareness + 24 h, notification at + 72 h, final report 14 days after the first corrective or mitigating measure), read each report's draft with its missing fields, record when each report was actually submitted (which locks its content), and close the ticket once all three are recorded. Every change goes into an append-only audit log in the same transaction, reporter details only appear on the single-ticket read, and test controls (reset and a fixed clock) let any team run the shared suite, while submitting to ENISA or a CSIRT and deciding whether exploitation is real stay with people.

**Release and specification versions:** The final release is `c875f14` (https://github.com/team17-ece30861/cra-service/commit/c875f141587180c980fcd91bcc6547736a9795e3), running on our evaluation deployment (Orbit) since November 22, 2026 (revision `team17-prod-00012-wnv`), and it implements the pod spec in `pod-k-shared/spec.md` with interface contract `openapi.yaml` version 0.3.0, both at `pod-k-shared` commit `1d21fbe` (https://github.com/team17-ece30861/pod-k-shared/tree/1d21fbe), whose `openapi.yaml` is byte-for-byte our repository's copy (same Git blob, `c29b7dd`).

**Requirement ID → delivered / partial / missing → implementation or validation reference:**

All results below are from Orbit at `c875f14` on November 22, 2026 unless noted. "Deployed tester" means our 241-test suite (241 of 241 passed); "CI" means the 1,684-test suite at `c875f14` ([run 45046366880](https://github.com/team17-ece30861/cra-service/actions/runs/45046366880)). Test names are in Q4.2.

REQ-01 Intake → delivered → `core/tickets.py` (`submitTicket`); AC-01, AC-02 in the deployed tester; the 422 for a future fix time (Q7) in CI (`tests/test_contract_030.py`)

REQ-02 Reportable triage → delivered → `core/domain/triage.py`; AC-03, AC-04 in the deployed tester

REQ-03 Not-reportable triage → delivered → `core/domain/triage.py`; AC-05 in the deployed tester

REQ-04 Deadlines → delivered → `core/domain/deadlines.py`; AC-03 (Model D E1 to E5), AC-07 in the deployed tester; the pod's shared Model D file (E1 to E8) in CI

REQ-05 Obligation status → delivered → `core/domain/statuses.py`; AC-06 in the deployed tester

REQ-06 Updates → delivered → `core/tickets.py` (`updateTicket`); AC-07 in the deployed tester

REQ-07 Drafts → delivered → `core/domain/drafts.py`; AC-08 in the deployed tester

REQ-08 Submission recording → delivered → `core/domain/submissions.py`; AC-09 in the deployed tester; `["unknown"]` member states (Q9) in CI

REQ-09 Closure → delivered → `core/domain/closure.py`; AC-10 in the deployed tester

REQ-10 Listing → delivered → `core/domain/listing.py`; AC-11 in the deployed tester

REQ-11 Audit log → delivered → `core/models.py` (`AuditEntry`), written in `core/tickets.py`; AC-12 in the deployed tester

REQ-12 Errors → delivered → `cra_service/errors.py`, `cra_service/validation.py`; AC-02 in the deployed tester, AC-13 (683 generated malformed requests, 0 server errors) with `acceptance/malformed.py`

REQ-13 Time format → delivered → `cra_service/timestamps.py`; AC-14 in the deployed tester

REQ-14 Auth and HTTPS → delivered → `cra_service/middleware.py`; AC-15 in the deployed tester

REQ-15 Reporter confidentiality → delivered → `core/tickets.py`, `gunicorn.conf.py`; AC-16 in the deployed tester, plus a CI check that no log line contains the reporter string (`tests/test_privacy_api.py::TestLocalPrivacy`)

REQ-16 Test controls → delivered → `core/controls.py`, `core/clock.py`; AC-17 in the deployed tester

REQ-17 Performance → delivered → kept database connections and gzip (`cra_service/settings.py`, `cra_service/compression.py`); AC-18 with `acceptance/perf.py` (1,000 tickets, p95 736 ms against the 1 s target), measured warm (see Q1.2, GAP-02)

REQ-18 Persistence → delivered → Neon PostgreSQL, migrations run before each deploy; AC-19 recorded demo of `scripts/restart_demo.sh prod` (video: https://purdue0-my.sharepoint.com/:v:/g/personal/qdeklerk_purdue_edu/IQCXXwEfxLuSQ49vvVBqK75hAWZo_IIdPbXZwQyBD67BozA?e=eBzr8P)

No requirement is partial or missing. The known limits of these results (for example, what the 241 tests don't exercise) are in Q1.2 and Q4.2.

## Q1.2 Final scope, deviations, and known limitations

**Planned versus delivered scope:** Everything in the Phase 2 plan's three milestones (Section 6.1 to 6.3) was delivered: the deployed HTTPS service with intake, triage, deadlines, errors, auth and test controls in Phase 3 (REQ-01 to REQ-04, REQ-12 to REQ-14, REQ-16), the full reporting workflow in Phase 4 (REQ-05 to REQ-11, REQ-15), and performance, persistence, our own intake channel and a stable final version in Phase 5 (REQ-17, REQ-18). None of the scope cuts the plan allowed (Section 6.4) were needed. Two things differ from the plan as written: how we built it (below) and the cross-team demonstration, which was run in both directions but where Team 21's deployment still fails 8 of our 241 tests (GAP-08).

**Scope changes reported since Phase 2, if any:** There were no instructor-required scope changes and no change to the shared requirements' scope. Changes we reported in earlier phases:
- Technology change (reported in Phase 3): Django with Django Ninja on Google Cloud Run and Neon PostgreSQL instead of the planned FastAPI with SQLite and SQLAlchemy, decided October 4, 2026, because Cloud Run containers have no persistent disk, so SQLite couldn't meet REQ-18 ([decision log](https://github.com/team17-ece30861/cra-service/blob/a256611/docs/decisions.md)).
- Our own intake channel, which the shared spec leaves to each team, became a console for the manufacturer's security team and moved up from Phase 5 to Phase 4 (reported in Phase 4).
- Contract clarifications agreed with Team 21 (Q1 to Q6, Q10; contract 0.2.0) and four contract changes in 0.3.0 (Q7: a future fix time on submit is 422; Q8: the fix time means the first corrective or mitigating measure; Q9: member states may be `["unknown"]`; a 422 lists every rule problem). Team 21 agreed to Q7 and Q9 by email on November 1; Q8 and the 422 rule are Team 17's decisions because Team 21 didn't answer (reported in Phase 5).
These are changes, not incomplete work: each one is implemented and tested in the final release.

**Gap → affected requirement/workflow → user impact → workaround or remaining work:**

This is the final delivery, so no gap below has a scheduled fix. Each lists the workaround and what would close it.

GAP-01 Shared state (LIM-01) → REQ-16; `/test/reset`, `/test/clock` → all clients share one database and one test clock, so a reset by any token holder deletes everyone's tickets and two suites at once interfere → run one suite at a time (our deployed tester refuses a second run with 409) and finish with `POST /test/reset` and `DELETE /test/clock`; remaining work: disable the test controls in a real deployment (Q9.2)

GAP-02 Cold start (LIM-02) → REQ-17; every operation → the service scales to zero, so the first request after an idle period takes about 3 to 6 s plus about 1.5 s for the first database read, which breaks the 1 s target for that request; AC-18 passed only after a warm-up request → send `GET /health` and one authenticated read before timing anything; remaining work: keep one instance warm (Q7.3, proposed and untested)

GAP-03 Billing controls (LIM-03) → every operation → a billing control can stop the service, and a stopped service sends no alert → email Team 17; remaining work: an outside uptime check that notices a stopped service (the budget settings, a $10 monthly spend cap on Cloud Run, are now recorded in `docs/platform.md`) (Q5.2, RL-13)

GAP-04 Fix versus workaround (LIM-04) → REQ-04; `fix.available_at` → the system can't tell a fix from a workaround, so the final report deadline is only right if the user records whichever came first → record the workaround's time when it came first (Q8 wording in contract 0.3.0)

GAP-05 Empty lists in mixed updates (LIM-07) → REQ-11; `PATCH /tickets/{id}` → an update that changes a real field and also sends an empty list for a never-set list records that list in the audit entry, though no read shows a difference → leave unset lists out of updates

GAP-06 Tokens (LIM-08) → REQ-14; every protected operation → no rate limit, and tokens are long-lived and rotated by hand (runbook in `docs/operations.md`) → tell Team 17 if a token may have leaked

GAP-07 Health check (LIM-09) → `GET /health` → returns 200 even when the database is down, so it can't be used to detect a database outage → use an authenticated `GET /tickets`; remaining work: a readiness check that queries the database (Q7.1, FM-01)

GAP-08 Cross-team interoperability → REQ-12 error precedence, Q3 drafts of resolved tickets, AC-07 → Team 21's deployment fails 8 of our 241 tests, so a client written against the contract would get different answers from the two services in those cases → none from our side; the fix is Team 21's (Q6.2)

GAP-09 Validation coverage → the 10 design requirements that are only partly tested (Q4.2) → some behaviors have no automated test anywhere: rollback after a failure partway through a save, for intake, triage and update (X-05); a hand-written test of a missing `X-Actor` on triage, though the AC-13 generated requests probably cover it (X-03); clearing a fix time returning a pending or overdue final report to `awaiting_fix` (B-02); moving a deadline later on a recorded report (B-05); the old/new values in intake and triage audit entries, and immutability below the API, since AC-12 only checks that the API refuses edits with 405 (A-08); some error-precedence combinations, such as 401 with 413 on update and triage, and 400 versus 409 on update (X-04); receipt and audit times taken from a clock fixed with an offset (X-10); that the domain helpers never read the database or the clock (X-06); and, in our tester, distinct session IDs across setups, no runnable session after a failed setup, and system or unknown error sources on individual results (T-01, T-03) → these are untested, not known bugs; remaining work: add the tests and bind them in a new design version

GAP-10 Out-of-scope regulatory parts → Art. 14(3)-(4) severe incidents, submission through the single reporting platform (Art. 14(7), Art. 16), distribution of the user advisory (Art. 14(8)) [1] → staff submit and distribute manually and record the submission's reference in the ticket; remaining work: the parts listed in Q8.1

GAP-11 GET with a body (LIM-10) → every `GET` operation → Google's front end rejects a `GET` that carries a body before our code sees it, with a dropped connection or an HTML 400 instead of problem+json → don't send bodies on `GET`; nothing in our code can change it

Deviations from the shared specification: none known in the final release. GAP-08 is Team 21's deviation, not ours, and GAP-11 concerns a request the contract doesn't define (a `GET` with a body).

**Basis and coverage limits for any "no known gaps" conclusion:** We aren't claiming no gaps. For the narrower "no deviations from the contract" claim above, the basis is: every response in the 241-test run on Orbit was validated against `openapi.yaml`, 683 generated malformed requests got the documented error with no server error, and Team 21's published tester passed 17 of 17 against us. Its limit is that these suites check the cases they contain; behaviors in GAP-09 weren't exercised over HTTP, and the Q7/Q9 changes were checked in CI only (Q3.2).

## Q2.1 Completed specification and system models

**Artifact → location/version → purpose:**

Shared pod specification → https://github.com/team17-ece30861/pod-k-shared/blob/1d21fbe/spec.md (our copy: https://github.com/team17-ece30861/cra-service/blob/a256611/docs/spec.md) → requirements REQ-01 to REQ-18, acceptance criteria AC-01 to AC-19, Models A to D, and the pod's fixed assumptions

Interface contract → https://github.com/team17-ece30861/pod-k-shared/blob/1d21fbe/openapi.yaml, version 0.3.0 (identical to `openapi.yaml` in our repository at `c875f14`) → every operation, schema, status code and the error precedence

Model A: ticket lifecycle (state machine) → https://github.com/team17-ece30861/cra-service/blob/a256611/docs/models/model-a-ticket-lifecycle.png (Mermaid source `.mmd` beside it) → ticket states, transitions and the rejected changes

Model B: report status (state machine) → https://github.com/team17-ece30861/cra-service/blob/a256611/docs/models/model-b-report-status.png → the six statuses of each report and what moves between them

Model C: required fields per draft, and Model D: deadline examples E1 to E8 (tables) → pod `spec.md` above → which fields each report needs, and the exact expected deadlines both teams must return

Model E: deployed tester run (state machine) → https://github.com/team17-ece30861/cra-service/blob/a256611/docs/models/model-e-tester-run.png → sessions, the one-run rule, and recovery after a restart

Architecture and data flow (component diagram) → https://github.com/team17-ece30861/cra-service/blob/a256611/docs/models/architecture.png → components inside the service (middleware, API routes, domain rules, console, tester), the tables, and the external services they call

Deployment topology → https://github.com/team17-ece30861/cra-service/blob/a256611/docs/platform.md#architecture (Mermaid diagram that GitHub renders) and the [deployments table](https://github.com/team17-ece30861/cra-service/blob/a256611/docs/platform.md#deployments) → Cloud Run services, migrate jobs, Secret Manager, Artifact Registry, Neon, GitHub Actions, and which of these each environment has its own copy of

Information model → entity diagram in https://github.com/team17-ece30861/cra-service/blob/a256611/docs/system.md#data; tables defined in `core/models.py`, `tester/models.py`, `console/models.py` at `c875f14` → stored data, and what's derived on every read (deadlines and statuses are never stored)

Component dependencies → `requirements.txt` and `requirements-dev.txt` at `c875f14` (versions in Q3.1) → libraries the service and its tests depend on

Interface descriptions outside the pod contract → https://github.com/team17-ece30861/cra-service/blob/a256611/docs/interface/tester.yaml and `system.yaml` → our deployed tester and the course's `/test/setup` and `/test/report`

Design requirements and model coverage → https://github.com/team17-ece30861/cra-service/blob/a256611/docs/model-coverage.md and `acceptance/model_requirements.json` → 44 design requirements derived from the models, each with its fixed list of test scenarios (266 in all)

Fault tree → https://github.com/team17-ece30861/cra-service/blob/08b8cabb05462c6fd782087be94f90c85dfab326/docs/models/fault-tree.png → the reliability analysis in Q7.2

Data-flow diagram with trust boundaries → https://github.com/team17-ece30861/cra-service/blob/08b8cabb05462c6fd782087be94f90c85dfab326/docs/models/data-flow.png → the threat model in Q9.1

**Consistency check and supporting references:** We checked the models against the final implementation in three ways: our deployed tester measures it on every run against our own system, where each of the 44 design requirements has a frozen list of test scenarios, and 32 of 44 are fully covered by automated tests (20 through the deployed tester on Orbit at `c875f14`, 12 more only in CI), 10 partly, and the last 2 by the recorded performance run and restart demo (Q4.2); a fresh AI session that hadn't drawn the diagrams traced every element and arrow of Models A, B, E and the architecture diagram to the code at the end of Phase 5, and the drawings were fixed where they differed (commit `1f51f6c`); and the contract is checked mechanically, with every acceptance-suite response validated against `openapi.yaml` and `tests/test_interface_descriptions.py` checking real responses against `tester.yaml` and `system.yaml`. The service also reproduces Model D's E1 to E8 exactly (AC-03, AC-06, AC-14 and the pod's shared Model D file).

**Remaining mismatches, or none:** None between a model and the final release; two documents with stale wording (the November 19 evidence column in `docs/model-coverage.md`, and a "Phase 4" heading in `docs/models/README.md`) were fixed in #124 on December 10, 2026.

## Q2.2 Completed design and engineering records

**Document → location → coverage:** (all at https://github.com/team17-ece30861/cra-service/tree/a256611)

`README.md` → repository root → what the service is, the two deployments and their URLs, local setup, how to run tests and lint, configuration variables

`docs/system.md` → docs/ → the system as delivered: functionality, every interface, the models, validation results with dates ("Recorded runs"), and known limitations; published for Team 21 and the course staff as `pod-k-shared/team17/SYSTEM.md`

`docs/platform.md` → docs/ → how it's hosted and deployed: architecture and deployment topology, deploy pipeline steps, migrations, rollback, API tokens and rotation, the deployed tester's limits, console accounts, container images, cost controls, the end-of-course teardown, known limitations, and the platform decision log

`docs/operations.md` → docs/ → the on-call runbook: deploy (including the manual Orbit launch), migrations, rollback, token rotation, reading logs, recovering from a billing stop, test-environment safety, clearing a console lockout

`docs/decisions.md` → docs/ → the engineering decision record: every decision that changed scope, the contract, the architecture or ownership, with date, who decided and why

`docs/domain.md`, `docs/triage.md` → docs/ → the deadline, status, draft, submission, closure and triage rules as implemented in `core/domain/`

`docs/design.md` (with the screen prototype `docs/design/ledger-screens.html`) → docs/ → the console's design standards and the rule that every UI change is checked at 1280 px and 390 px

`docs/model-coverage.md`, `docs/models/` → docs/ → design requirements, their test mapping, and the models (Q2.1)

`acceptance/README.md` → acceptance/ → how to run the test runner, the malformed-request generator and the performance script, and how to read their reports (Q4.1)

`docs/plan.md`, `docs/handoff/` → docs/ → task status and owners for every phase, and each teammate's current state

`AGENTS.md`, `CLAUDE.md`, `.github/pull_request_template.md` → repository root → engineering rules every person and AI agent follows (clock, UTC, errors, logging, review before merge)

How to deploy is in `platform.md` ("How deploys work") and `operations.md` ("Deploy"). How to monitor health is in `operations.md` ("Health and metrics", added for Phase 6), which lists every signal and where to find it. Customer-facing: `GET /health` (process up), an authenticated `GET /tickets` (the full path, database included), Cloud Run's request count by status class and request latency (p50, p95, p99), and the Cloud Monitoring alert that emails the platform owner within 5 minutes of any 5xx [2]. Internal, to explain what clients see: the access log with the client name for every request (never the token), application error logs with stack traces but no request data, instance count and CPU and memory use against the 1 vCPU and 512 MiB limits, the migrate job's executions, deploy and smoke-test results in GitHub Actions, Neon's compute and storage use, and spend against the budgets.

**Updates since Phase 5, or reason none were needed:** No service code changed after the final release `c875f14`, so nothing that describes behavior needed to change. Documentation merged after it: #122 (November 22) recorded the final Orbit and cross-team results in `docs/system.md`, the plan and the handoffs; #123 (Richard, November 22) corrected the operations guide (token rotation with pinned traffic, migration rollback per app, who may launch Orbit, and the budget wording). #120 changed only test tooling (the malformed-request report no longer echoes response bodies). The Phase 6 documentation PR (#124) adds the fault tree and data-flow diagram (`docs/models/fault-tree.*`, `data-flow.*`), the "Health and metrics" section in `operations.md`, the confirmed spend cap and Neon plan in `platform.md` and `operations.md`, the status note in `model-coverage.md`, and this report; it changes no code.

**Remaining technical debt → maintenance consequence, or basis for none:**
- `/health` doesn't check the database (LIM-09) → monitoring can show the service as up during a database outage; whoever maintains it has to rely on the 5xx alert instead (Q7.1).
- A billing stop produces no error to alert on (the 5xx alert can't fire when nothing is served) → whoever maintains it finds out from users or the budget email, not from monitoring.
- Test controls are part of the production API by pod design → the same build can't be used for a real manufacturer without removing them.
- The console has two sheet systems and two toast mechanisms, left from building three pages in parallel → a change to dialogs or messages has to be made twice.
- The console's countdowns measure elapsed time with `performance.now()`, which can drift after a laptop sleeps → a countdown can be off until the page reloads.
- 24 of 44 design requirements have no bound scenario in the remote suite, so the tester's `coverage.model` stays at 20 of 44 even though CI fully covers 12 of those 24 (Q4.2) → the number can't rise without a new design version and checksum, and adding a binding means rerunning against a release.
- The malformed-request corpus depends on exact Schemathesis and Hypothesis versions and differs by operating system (664 on Linux, 683 on macOS) → upgrading either library changes the corpus, so results before and after aren't comparable.
- No type checker (Q4.4) → type errors are caught only by tests.

## Q3.1 Final implementation traceability

**Source / release:** https://github.com/team17-ece30861/cra-service at commit `c875f14` (https://github.com/team17-ece30861/cra-service/tree/c875f141587180c980fcd91bcc6547736a9795e3), deployed to Orbit as container image `cra-service-prod:c875f141587180c980fcd91bcc6547736a9795e3` by Launch to Orbit run https://github.com/team17-ece30861/cra-service/actions/runs/45047385320 (November 22, 2026, success). `main` has moved on to `a256611`, but the difference is documentation, the malformed-request script's reporting and one new test file (`git diff --stat c875f14 a256611`); no file the service runs changed. It realizes the pod spec as one Django service: the middleware enforces the contract's cross-cutting rules (token, `X-Actor`, 64 KB, error precedence), Django Ninja routes match `openapi.yaml`'s operations one to one, and every rule from the spec is a pure function in `core/domain/` with no database or clock access, so the same rules serve the API and the console.

**Core operation → requirement IDs → implementing modules:** (every route also passes through `cra_service/middleware.py` for REQ-14 and the 413 limit, and `cra_service/errors.py` for REQ-12)

`POST /tickets` (submitTicket) → REQ-01, REQ-12, REQ-13, REQ-14 → `core/tickets.py`, `core/schemas.py`, `cra_service/validation.py`, `cra_service/timestamps.py`, `core/clock.py`

`GET /tickets` (listTickets) → REQ-10, REQ-05, REQ-15 → `core/tickets.py`, `core/domain/listing.py`, `core/domain/statuses.py`

`GET /tickets/{id}` (getTicket) → REQ-04, REQ-05, REQ-15 → `core/tickets.py`, `core/domain/deadlines.py`, `core/domain/statuses.py`

`PATCH /tickets/{id}` (updateTicket) → REQ-06, REQ-04, REQ-11 → `core/tickets.py`, `core/domain/deadlines.py`, `core/models.py`

`POST /tickets/{id}/triage` (triageTicket) → REQ-02, REQ-03, REQ-04, REQ-11 → `core/tickets.py`, `core/domain/triage.py`

`GET /tickets/{id}/reports/{type}` (getDraft) → REQ-07, REQ-15 → `core/tickets.py`, `core/domain/drafts.py`

`POST /tickets/{id}/reports/{type}/submission` (recordSubmission) → REQ-08, REQ-05, REQ-11 → `core/tickets.py`, `core/domain/submissions.py`, `core/models.py` (`ReportSubmission`)

`POST /tickets/{id}/close` (closeTicket) → REQ-09, REQ-11 → `core/tickets.py`, `core/domain/closure.py`

`GET /tickets/{id}/audit` (getAuditLog) → REQ-11 → `core/tickets.py`, `core/models.py` (`AuditEntry`)

`POST /test/reset` (resetService) → REQ-16 → `core/controls.py` (`reset_service`, which empties every table in the `core` app in one transaction, except the fixed clock and the test sessions)

`GET /test/clock` (getClock) → REQ-16 → `core/controls.py` (`get_clock`), `core/clock.py` (`now`)

`PUT /test/clock` (setClock) → REQ-16 → `core/controls.py` (`set_clock`), `core/clock.py` (`fix`), `core/models.py` (`FixedClock`)

`DELETE /test/clock` (releaseClock) → REQ-16 → `core/controls.py` (`release_clock`), `core/clock.py` (`release`), `core/models.py` (`FixedClock`)

`GET /health` → none (public health check) → `cra_service/api.py`

Outside the pod contract: the course's `/test/setup` and `/test/report` (`core/controls.py`), our deployed tester `/tester/test/*` (`tester/api.py`, `tester/runner.py`, `tester/sessions.py`), and the console `/console/` (`console/`), which calls the same ticket routes in-process through `console/api_calls.py`.

**Major dependencies / versions or lockfile reference:** Python 3.12 (`python:3.12-slim` image), Django 5.2 [3], Django Ninja 1.x (`~=1.7`) [4], gunicorn 26.2 [5], psycopg 3.3, dj-database-url 3.1, WhiteNoise 6.12, and, for the deployed tester, pytest 8.4, PyYAML 6.0 and jsonschema 4. Development and CI add ruff 0.16, pytest-django 4.14, and exact pins Schemathesis 4.33.0 [6] and Hypothesis 6.170.14 for AC-13. Versions are compatible-release ranges (`~=`) in `requirements.txt` and `requirements-dev.txt` at `c875f14`; we don't keep a lockfile, so the exact versions are whatever the image build resolved on November 22 (see the technical debt list in Q2.2 for the AC-13 pins). Hosted services: Google Cloud Run, Secret Manager, Artifact Registry and Cloud Monitoring [7][8], and Neon PostgreSQL (server version 18 in CI) [9].

**Design choice → engineering record → changes in the final implementation, or unchanged:** Persistent storage in hosted PostgreSQL (Neon) instead of SQLite → decision log entry of October 4, 2026 in [`docs/decisions.md`](https://github.com/team17-ece30861/cra-service/blob/a256611/docs/decisions.md) (Cloud Run containers have no persistent disk, so SQLite couldn't meet REQ-18) → changed once since then, in Phase 5: each gunicorn worker now keeps its database connection for 300 s instead of opening one per request, with prepared statements kept off for Neon's transaction-mode pooler (decision log entry of November 22, 2026, PR #116). The reason was AC-18: opening a Neon connection cost about 190 ms per request, and the first run failed at p95 1.37 s; with kept connections a simple read took about 40 ms and AC-18 passed at p95 736 ms on Orbit. The storage choice itself is unchanged.

## Q3.2 Interface conformance

**Shared interface contract / version:** `openapi.yaml` version 0.3.0, https://github.com/team17-ece30861/pod-k-shared/blob/1d21fbe/openapi.yaml (identical to our copy at `c875f14`). Evidence below is from our deployed tester's run on Orbit at `c875f14` on November 22, 2026 (241 of 241 passed), which validates every response body against this file and records which status codes it observed; "CI" means the same cases plus CI-only tests in [run 45046366880](https://github.com/team17-ece30861/cra-service/actions/runs/45046366880). Limitations are in Q1.2 and full results in Q4.

`GET /health` → input: none; output conforms (`{"status": "ok"}`, not defined by the contract) → 200; no errors defined → no state effect → deployed tester (health and 401 exemption cases, AC-15) → unverified: whether it reflects database health (it doesn't, GAP-07)

`POST /tickets` → inputs and output conform; unknown and system-set fields return 400 → 201, 400, 401, 413 observed over HTTP; 422 (future fix time, Q7) in CI only → creates one ticket and one audit entry; failures store nothing (AC-02 checks the count) → AC-01, AC-02, AC-15 in the deployed tester; `tests/test_contract_030.py` → the 422 is CI-only because Team 21 hadn't deployed 0.3.0, so it's kept out of the cross-team suite

`GET /tickets` → filters and order conform → 200, 400, 401 observed → no state effect; reporter details never appear → AC-11, AC-16 → none known

`GET /tickets/{id}` → output conforms, the only response with reporter details → 200, 401, 404 observed → no state effect → AC-03, AC-06, AC-16 → none known

`PATCH /tickets/{id}` → nested merge, list replacement and `null` clearing conform → 200, 400, 401, 404, 409, 413, 422 observed → recalculates deadlines; one audit entry per change; a no-op adds none (Q6); failures change nothing → AC-07 (HTTP since Phase 5), AC-12 → GAP-05 (audit detail the contract leaves open); rollback after an internal failure mid-save untested (GAP-09)

`POST /tickets/{id}/triage` → conforms → 200, 400, 401, 404, 409, 413, 422 observed → `received` to `reportable` or `closed`; one audit entry → AC-03, AC-04, AC-05 → none known

`GET /tickets/{id}/reports/{type}` → all four drafts match Model C → 200, 401, 404, 409 observed → no state effect → AC-08, AC-16, closure cases (Q3 drafts of resolved tickets) → none known

`POST /tickets/{id}/reports/{type}/submission` → body optional; locked content conforms → 200, 400, 401, 404, 409, 413, 422 observed; 409 checked before 422 → stores one `ReportSubmission`, locks content, one audit entry → AC-06, AC-09; `["unknown"]` member states (Q9) in CI → Q9 is CI-only, for the same reason as Q7

`POST /tickets/{id}/close` → conforms → 200, 400, 401, 404, 409 observed → `reportable` to `closed` (`resolved`) atomically; one audit entry → AC-10 → none known

`GET /tickets/{id}/audit` → entries conform; other methods return 405 → 200, 401, 404, 405 observed → no state effect → AC-12 → that entries can't be changed directly in the database is untested (GAP-09)

`POST /test/reset` → conforms → 204, 401 observed → deletes tickets, reports and audit entries; keeps the clock and test sessions → AC-17 → none known

`GET /test/clock`, `PUT /test/clock`, `DELETE /test/clock` → conform → 200/204, 400, 401 observed → fixes or releases the clock that every worker reads → AC-17, the Phase 5 clock-release case → none known

Every operation also returned the documented problem+json error for 683 generated malformed requests (AC-13, Q4.2). Discrepancies between our service and the contract: none known. Behavior the contract leaves open is listed with what we do in https://github.com/team17-ece30861/cra-service/blob/a256611/docs/platform.md#known-limitations.

## Q4.1 Automated test runner and execution instructions

**Runner location / version:** Two forms of the same suite. (1) The command-line runner in `acceptance/` of our repository at `c875f14` (https://github.com/team17-ece30861/cra-service/tree/c875f14/acceptance), also published as a standalone copy in https://github.com/team17-ece30861/pod-k-shared/tree/1d21fbe/team17/tester (the same 241 tests plus #120's change to the malformed-request report, which only stops it echoing response bodies). (2) Our deployed tester, the same suite run inside our service, at https://team17-prod-7zneiwx4ba-uc.a.run.app/tester (release `c875f14`), which implements the course's Cross-team Testing Interface [10]; its OpenAPI description is `docs/interface/tester.yaml` (version 1.1.0).

**Prerequisites, setup commands, and procedure for obtaining test access if required:** Credentials are required. Every request except `GET /health` needs `Authorization: Bearer <token>`. Team 21 and the course staff each already have their own token for our evaluation deployment and our deployed tester, sent privately; a grader who doesn't have it should email Quincy DeKlerk through Purdue email, and we'll reply with a token the same way. No token is in this report or the repository. For the command-line runner you need Python 3.12 or later and a copy of the runner (Django and a database aren't needed):

```bash
git clone https://github.com/team17-ece30861/cra-service.git
cd cra-service && git checkout c875f14
python3 -m venv .venv-acceptance && source .venv-acceptance/bin/activate
pip install pytest PyYAML "jsonschema[format-nongpl]"
```

**Run command and target-URL configuration:** The target is set with the `CRA_BASE_URL` environment variable (or `--base-url`) and the token with `CRA_API_TOKEN`; no code changes are needed to point it at another team's service:

```bash
export CRA_BASE_URL=https://team17-prod-7zneiwx4ba-uc.a.run.app   # or any pod system's base URL
export CRA_API_TOKEN=<token>                                       # sent privately
python -m pytest -c acceptance/pytest.ini acceptance --allow-reset -v \
  --tested-version c875f14 --report results.json --operation-report operations.md
```

Required configuration variables: `CRA_BASE_URL`, `CRA_API_TOKEN`; optional `CRA_TESTED_VERSION`. For the deployed tester, the target is the `target_url` field: `POST /tester/test/setup` with `{"target_url": "<base URL>"}` returns a `session_id`, then `POST /tester/test/run` with `{"session_id": "<id>"}` runs the suite (7 minutes for the 241 tests against Orbit on November 22; it stops at 28 minutes), and `GET /tester/test/report?session_id=<id>` returns the report. Allowed targets are our own deployment and Team 21's; any other URL returns 400 so the tester can't send tokens elsewhere.

**Data preparation/reset, results interpretation, and conformance to the required output format:** No data preparation is needed. Every test starts with `POST /test/reset` and `PUT /test/clock`, so each starts from an empty service and a known time, and the runner refuses to start without `--allow-reset` because a reset deletes everyone's data on the target. Run one suite at a time against a deployment, and afterwards call `DELETE /test/clock` (our deployed tester does this and a reset for you). Results: pytest prints each test's outcome and a pass/fail/skip summary; `results.json` has the run times, target, version label, counts and each test's outcome (never the token or bodies); `operations.md` lists every contract operation with the status codes observed and whether success and error responses conformed. The deployed tester returns the course's report format [10]: `session_id`, `target_url`, `results` (one entry per planned test with `test_id`, `outcome` of `pass`, `fail`, `error` or `skip`, `message`, and a `source` of `tester`, `system`, `communication` or `unknown`), and `coverage` with `code`, `component` and `system` (each `covered`, `total`, `basis`), plus `model` only when the target is our own system; errors are problem details with `message` and `source`. Conformance to that format is checked in CI by `tests/test_test_interface.py`, `tests/test_tester_run_rules.py` and `tests/test_interface_descriptions.py`.

## Q4.2 Final functional and system validation

**Acceptance criterion → test IDs → normal/failure path → test level or system scope → result or gap:**

Test IDs are pytest test names in `acceptance/` at `c875f14` (`pytest -c acceptance/pytest.ini acceptance --collect-only` lists all 241). "System" means the test ran over HTTPS against the assembled, deployed system (Orbit: Google's front end, Cloud Run, gunicorn, Django, Neon). Every system test also runs in CI against the in-process app with PostgreSQL 18. Results are from Orbit at `c875f14` on November 22, 2026.

AC-01 → `test_ac01_intake_has_unique_ids_and_fixed_receipt_time` → normal → system → passed

AC-02 → `test_ac02_invalid_intake_preserves_ticket_count`, `test_ac02_malformed_intake_preserves_ticket_count` → failure (missing title, unknown source, client receipt time, invalid JSON, body over 64 KB) → system → passed

AC-03 → `test_ac03_model_d_exact_deadlines_and_statuses` → normal and boundary (E1 to E5) → system → passed

AC-04 → `test_ac04_rejected_triage_preserves_ticket[missing-awareness|future-awareness|missing-reason]`, `test_ac04_retriage_is_conflict_and_changes_nothing` → failure → system → passed

AC-05 → `test_ac05_closed_ticket_remains_readable_and_rejects_changes[not_actively_exploited|invalid]` → normal (closed, `not_applicable`) and failure (changes return 409) → system → passed

AC-06 → `test_ac06_steps_through_e6_and_records_on_time_and_late`, `test_ac06_a_report_recorded_exactly_at_its_due_time_is_on_time`, `test_ac06_moving_the_clock_back_does_not_change_a_recorded_status`, `test_ac06_draft_statuses_follow_current_clock_without_mutating_ticket` → normal and boundary → system → passed

AC-07 → `test_ac07_awareness_edit_recalculates_all_deadlines_and_records_audit`, `test_ac07_setting_fix_time_immediately_creates_final_deadline`, `test_ac07_rejected_edit_preserves_ticket_drafts_list_and_audit` (`acceptance/http_gap_cases.py`) → normal and failure → system → passed

AC-08 → `test_ac08_missing_fields_follow_each_ticket_update`, `test_ac08_complete_live_draft_matches_model_c` (4 types), `test_ac08_never_reportable_ticket_returns_409` (12 cases), `test_ac08_unknown_report_type_precedes_nonreportable_state`, `test_ac08_unknown_ticket_returns_404` → normal and failure (409 for never-reportable) → system → passed

AC-09 → `test_ac09_records_locked_content_and_one_audit_entry`, `test_ac09_submission_interval_is_inclusive`, `test_ac09_duplicate_precedes_missing_fields_and_future_time` and the rest of `submission_cases.py` (63 cases) → normal, boundary and failure → system → passed

AC-10 → `test_ac10_all_three_reports_allow_one_atomic_close_and_remain_readable`, `test_ac10_outstanding_reports_reject_closure_without_changes` (3 cases), `test_ac10_never_reportable_tickets_cannot_be_resolved`, `test_ac10_resolved_ticket_rejects_every_change` (7 cases) → normal and failure (409 with reports outstanding) → system → passed

AC-11 → `test_ac11_unfiltered_list_is_nearest_unmet_deadline_first`, `test_ac11_filters_return_exactly_the_expected_tickets_in_order` (10 filters), `test_ac11_status_filters_follow_recorded_reports`, `test_ac11_unknown_filter_values_are_rejected` (4 cases) → normal and failure (unknown filter 400) → system → passed

AC-12 → `test_ac12_scripted_lifecycle_has_exact_immutable_audit_sequence`, `test_audit_cannot_be_edited_or_deleted` (405), `test_q6_a_patch_that_changes_nothing_adds_no_audit_entry` → normal and failure → system → passed

AC-13 → `acceptance/malformed.py` (683 requests from Schemathesis, 133 fault categories) and `tests/test_malformed_requests.py` (664 in CI) → failure → system (separate tool, not in the 241) → passed: 0 server errors, 0 contract mismatches, data unchanged

AC-14 → `test_ac14_timestamps_are_normalized` (E7 offset, fraction truncation), `test_ac14_bad_timestamp_leaves_ticket_unchanged` (3 cases), `test_ac14_recorded_time_normalizes_offset_and_truncates_fractions` → normal and failure → system → passed

AC-15 → `test_ac15_every_protected_operation_rejects_unauthorized_requests`, `test_ac15_all_drafts_require_auth`, `test_ac15_actor_is_required_and_preserves_all_data` (missing, empty, blank), `test_ac15_plain_http_is_refused_or_redirected_to_https`, `test_ac15_health_is_public` → failure → system → passed

AC-16 → `test_ac16_reporter_appears_only_in_the_single_ticket_response`; log check in CI (`tests/test_privacy_api.py::TestLocalPrivacy`) → normal and failure (errors on the same ticket) → system, plus CI for logs → passed

AC-17 → `test_ac17_reset_deletes_tickets`, `test_ac17_clock_stays_fixed_and_controls_receipt` → normal → system → passed

AC-18 → `acceptance/perf.py` (1,000 tickets, 200 mixed requests one at a time, every status checked) → normal (p95) and failure (any unexpected status fails the run) → system (separate tool) → passed: p95 736 ms, p50 243 ms, max 1,750 ms

AC-19 → `scripts/restart_demo.sh prod`, recorded → normal → system (manual by design: the spec says "recorded demo", and a restart can't be triggered through the common interface) → passed: ticket, report and audit log byte-for-byte unchanged across a new revision

Every core operation has at least one normal and one failure test above (failure paths by operation: submit AC-02; list AC-11's unknown filters; single read `test_ac08_unknown_ticket_returns_404` and AC-15; update AC-07; triage AC-04; drafts AC-08; record AC-09; close AC-10; audit `test_audit_unknown_ticket_is_404_and_changes_nothing` and the 405 case; test controls `test_invalid_clock_update_preserves_clock` and AC-15). The Q7 and Q9 contract changes are tested in CI only (`tests/test_contract_030.py`).

**Release / environment / date / command:** Release `c875f14` on Orbit (https://team17-prod-7zneiwx4ba-uc.a.run.app, Cloud Run `team17-prod`, us-central1), November 22, 2026, all times Eastern:
- 12:13 to 12:20 PM: our deployed tester against Orbit itself, `POST /tester/test/setup` with `target_url` set to Orbit, then `POST /tester/test/run`
- 12:20 to 12:26 PM: `python -m acceptance.perf` (AC-18)
- 12:26 to 12:29 PM: `python -m acceptance.malformed` (AC-13)
- 1:14 PM: `scripts/restart_demo.sh prod` (AC-19, recorded)
- CI at `c875f14`: `pytest -q` in GitHub Actions with PostgreSQL 18, [run 45046366880](https://github.com/team17-ece30861/cra-service/actions/runs/45046366880)

**Passed / failed / skipped counts and run evidence:** Deployed tester: 241 run, 241 passed, 0 failed, 0 skipped (`coverage.system` 16 of 19 acceptance criteria, because AC-13, AC-18 and AC-19 have their own tools; `coverage.model` 20 of 44; counting CI as well, 32 of 44 are fully tested, explained below). AC-18: 200 requests, 0 unexpected, passed. AC-13: 683 requests, 0 failures. CI: 1,684 passed, 0 failed, 0 skipped. Evidence: https://github.com/team17-ece30861/cra-service/blob/a256611/docs/system.md#validation ("Recorded runs"). Our command-line run of the same suite from a team laptop at 1:33 PM passed 240 of 241; its one error was a TLS handshake timeout on the laptop during a test's setup, with no request reaching the service, and the same test passed in the deployed run.

**Failures, skips, and gaps → explanation → effect on conclusions:**
- Failures and skips: none in the final-release runs.
- Design-requirement coverage: 32 of 44 fully covered by automated tests, 10 partly, 2 by deployment evidence, none failing → The deployed tester's `coverage.model` is 20 of 44 because a design requirement counts there only when every scenario in its frozen list ran in the remote suite, and CI is excluded by design. The other 24 have no bound scenario, so no run could count them, and about 10 can't be reached through the remote interface at all (X-05 rollback after an injected failure, X-06 domain functions free of database and clock access, X-08 console internals, P-01 and P-02 the separate performance run and restart demo, and T-01 to T-05 the deployed tester's own behavior). Of those 24, CI fully covers 12 (A-04, B-03, C-02, X-01, X-07, X-08, X-09, I-01, I-02, T-02, T-04, T-05) and partly covers 10 (A-08, B-02, B-05, X-03, X-04, X-05, X-06, X-10, T-01, T-03; the missing pieces are listed in GAP-09), and P-01 and P-02 are checked on Orbit by the AC-18 performance run and the AC-19 restart demo. A-04, X-01, the HTTP half of X-07 and part of A-08 also ran and passed on Orbit but were never bound. At the scenario level, 141 of 266 (53%) are bound and were evaluated remotely. We checked the CI split test by test on December 10, 2026, counting a requirement as fully covered only when a CI test asserts every behavior in its description. → The 20 measures what the remote suite was set up to observe, not failures; raising it would need a new design version, an Orbit release and a full rerun, so we left the published release alone.
- Untested anywhere → rollback of intake, triage and update after a failure partway through a save (X-05); `X-Actor` checked on all five write routes (X-03); clearing a fix time returning a pending or overdue final report to `awaiting_fix` (B-02); the old/new values in intake and triage audit entries, and immutability below the API (A-08; AC-12 covers the API's 405). → These are untested, not known bugs. Our "delivered" claims for REQ-06, REQ-11 and REQ-14 rest on the tests above, not on these cases.
- AC-19 is a manual demo → it shows one restart, not every kind of failure (Q7).
- Q7 and Q9 are CI-only → their HTTP behavior on Orbit is inferred from CI running the same code, not observed.

## Q4.3 Regression validation

**Regression suite / earlier behavior covered:** The full CI suite (1,684 tests at `c875f14`) reruns every unit, integration and platform test from Phases 3 to 5 plus the whole portable acceptance suite (AC-01 to AC-17, the AC-07 HTTP cases and the generated AC-13 run) against PostgreSQL 18, and the same 241 acceptance tests run over HTTPS through our deployed tester; no earlier test was removed.

**Final-release run and evidence:** CI at `c875f14` passed 1,684 of 1,684 on November 22, 2026 ([run 45046366880](https://github.com/team17-ece30861/cra-service/actions/runs/45046366880)), and the deployed run on Orbit at `c875f14` passed 241 of 241 the same day (Q4.2).

**Failures or gaps / conclusion:** No regression failures in either run; the conclusion is limited by the untested behaviors in Q4.2 (GAP-09), where a regression wouldn't be caught.

## Q4.4 Static validation

**Tool/check → scope/configuration → final-release result/evidence → unresolved findings or limitations:**

Ruff lint → all Python in the repository except collected static files; rules E, F, I, B, UP (pycodestyle errors, Pyflakes, import order, bugbear, pyupgrade), line length 100, target Python 3.12 (`pyproject.toml`) → passed at `c875f14` ([CI run 45046366880](https://github.com/team17-ece30861/cra-service/actions/runs/45046366880), "Lint") → no unresolved findings; one inline suppression, with its reason (`acceptance/malformed.py`, rule B023, a closure that runs before the loop moves on)

Ruff format check → same files, `ruff format --check` → passed at `c875f14` (same run) → none

Missing-migrations check → `python manage.py makemigrations --check --dry-run` over every app → passed at `c875f14` (same run, "No missing migrations") → none; it checks that models and migrations match, not that a migration is backward compatible (that's a review rule in `docs/platform.md`)

Django system checks → `python manage.py check` (settings, models, URL configuration) → passed at `c875f14` (same run, "Django checks") → none; the deployment-security subset (`check --deploy`) isn't run in CI, and those settings are covered by review instead (Q9.2)

Contract validation → every response in the acceptance suite is checked against `openapi.yaml` with jsonschema → passed (Q4.2) → this is a dynamic check, listed here because it's how we validate the interface statically defined in the contract

Dependabot alerts → every dependency in `requirements*.txt` against GitHub's advisory database, on every push → 0 open alerts on December 10, 2026 (GitHub repository Security tab) → it only finds published advisories, and our ranges mean the installed versions are resolved at build time

GitHub secret scanning with push protection → every push to the repository → 0 alerts on December 10, 2026 → covers known token formats, not our own random API tokens, which is why tokens never leave Secret Manager (Q9)

Type checking → not used → not applicable by choice: the domain rules are small pure functions with exact-value tests (Model D), and Django Ninja validates every request and response schema at runtime; the cost is that type errors are caught only by tests (Q2.2 technical debt)

Security linting (for example Bandit) → not used → not applied; the security-relevant code paths (auth, privacy, logging, the tester's host allowlist) have targeted tests and independent review instead (Q9.2), which a linter wouldn't replace but could add to

Every check above blocks merging when it fails, and the Orbit launch reruns CI, so a failing check also blocks a release.

## Q5.1 Final deployment and operation

**Service URL / environment / deployed release:** https://team17-prod-7zneiwx4ba-uc.a.run.app (health: https://team17-prod-7zneiwx4ba-uc.a.run.app/health, console: `/console/`, deployed tester: `/tester`). Environment: Orbit, the evaluation deployment, Google Cloud Run service `team17-prod` in us-central1 [7] with its own Neon PostgreSQL project [9]. Release: `c875f14`, launched November 22, 2026 at 12:12 PM Eastern; serving revision `team17-prod-00012-wnv`, which the AC-19 restart demo created from the same image.

**Topology and configuration references:** Running components and external dependencies are drawn in https://github.com/team17-ece30861/cra-service/blob/a256611/docs/platform.md#architecture: Google's front end terminates HTTPS, and one Cloud Run instance runs gunicorn with two workers and the Django app, which reads secrets from Secret Manager [8], connects to Neon over TLS through its pooled endpoint, and is deployed by GitHub Actions through Workload Identity Federation after a migrate job runs, with Cloud Monitoring sending the 5xx alert [2]. The configuration is in `.github/workflows/deploy.yml` (1 vCPU, 512 MiB, 0 to 1 instances, concurrency 80, timeout 1,800 s), the `Dockerfile` (gunicorn command, `DB_CONN_MAX_AGE=300`) and `cra_service/settings.py`, all at `c875f14`.

**Startup or redeployment procedure:** Orbit changes only when Quincy runs Actions → Launch to Orbit on `main` and types `ORBIT`, which reruns the tests, builds the image tagged with the commit, runs migrations (stopping there if they fail, with the running service untouched), deploys a new revision and checks `GET /health` up to 10 times ([`platform.md` "How deploys work"](https://github.com/team17-ece30861/cra-service/blob/a256611/docs/platform.md#how-deploys-work), [`operations.md` "Deploy" and "Roll back"](https://github.com/team17-ece30861/cra-service/blob/a256611/docs/operations.md#deploy)); there's no manual startup, because Cloud Run starts an instance on the first request after idle.

**Health and diagnostics / deployment identity evidence:** An operator checks `GET /health` for the process and an authenticated `GET /tickets` for the full path, then Cloud Run's request metrics, Cloud Logging (`severity>=ERROR`), the migrate job's executions and the 5xx alert email, all listed in `operations.md` "Health and metrics". For identity, `gcloud run services describe team17-prod --region us-central1` (read-only, December 10, 2026) shows 100% of traffic on revision `team17-prod-00012-wnv` running image `cra-service-prod:c875f141587180c980fcd91bcc6547736a9795e3` (digest `sha256:9841078f…`), built and deployed by Launch to Orbit run https://github.com/team17-ece30861/cra-service/actions/runs/45047385320 (head SHA `c875f14`, success), and our deployed tester's report from Orbit records `c875f14` as the tested version.

## Q6.1 Shared contract and cross-team execution

**Pod teams / agreed specification version:** Pod K: Team 17 (us) and Team 21. Agreed specification: the pod spec and `openapi.yaml` version 0.3.0 in `pod-k-shared` at commit `1d21fbe`. Team 21 agreed to everything in 0.3.0 except Q8 and the 422 rule, which went unanswered (Q1.2).

**Suite owner/version → service team/release → date → passed/failed/skipped → evidence, or not run and blocker:**

Team 17 suite (241 tests, `c875f14`, run by our deployed tester) → Team 17, `c875f14` (Orbit) → November 22, 2026, 12:13 to 12:20 PM Eastern → 241 / 0 / 0 → `docs/system.md` "Recorded runs"; Q4.2

Team 17 suite (241 tests, `c875f14`, run by our deployed tester on Orbit) → Team 21, their deployment at https://team21-cra-reporting-service.onrender.com (release identifier not published by Team 21) → November 22, 2026, 1:52 to 2:00 PM Eastern → 233 / 8 / 0 → `docs/system.md` "Recorded runs" and `pod-k-shared/team17/SYSTEM.md`; Team 21's own `/test/report` reported 322 of 964 source lines covered

Team 21 suite (published tester, `pod-k-shared/team21/tester` version 0.4.2, last changed by Team 21 on November 1) → Team 17, `c875f14` (Orbit) → November 22, 2026, 12:30 PM Eastern → 17 / 0 / 0 (including 500 malformed requests for AC-13, no server errors) → `docs/system.md` "Recorded runs". Team 21 didn't run its tester against us this phase, so Team 17 ran Team 21's published tester itself, on our own machine, with our own token.

Team 21 suite → Team 21's own deployment → not run by Team 17 and not reported by Team 21 → Team 21 hasn't answered email or GitHub since November 1, 2026, so we don't have their result.

## Q6.2 Cross-team findings and disposition

**Finding → contract clause → cause/classification → disposition → retest evidence:**

F-1: Unknown ticket with a bad body returns 400 instead of 404 (4 tests) → `openapi.yaml` error precedence: 401, 413, 404, 400, 409, 422 → implementation (Team 21) → recorded for Team 21 in `pod-k-shared` (`team17/SYSTEM.md`, November 22); open → no retest: Team 21 hasn't published a fix

F-2: Reading a draft of a ticket closed as resolved returns 404 instead of 200 (3 tests) → pod answer Q3 in contract 0.2.0 (drafts of a resolved ticket stay readable, with the locked copy for each recorded report) → implementation (Team 21) → recorded for Team 21; open → no retest

F-3: Changing awareness without a reason returns 400 instead of 422 (1 test) → AC-07 and REQ-06 (a valid request that breaks a rule is 422) → implementation (Team 21) → recorded for Team 21; open → no retest

F-4 (earlier, Phase 4): whether a 422 must list every rule problem → REQ-12 → specification ambiguity → settled in contract 0.3.0 ("a 422 lists every business-rule problem found"), Team 17's decision after Team 21 didn't answer → retest: both teams already did this, and our suite's checks pass against both services on November 22

Team 21's tester found no mismatch in our service (17 of 17).

**Remaining interoperability limits / basis and limits of a no-mismatch conclusion:** F-1 to F-3 are still open, so a client written against the contract would get different status codes from the two services in those 8 cases. Beyond that, interoperability rests on the cases our 241 tests and Team 21's 17 tests contain: Team 21's suite has one test per acceptance criterion, so its 17 of 17 is a much thinner check than our 241, and neither suite exercises the Q7 and Q9 changes over HTTP because Team 21 hadn't deployed 0.3.0. We also can't name Team 21's tested release, because they don't publish one.

## Q7.1 Failure mode and effects analysis (FMEA)

**Scope / model references / exclusions and rationale:** The analysis covers the evaluation deployment (Orbit) as drawn in the deployment topology and architecture diagrams (Q2.1): Google's front end, the Cloud Run service and its one instance, gunicorn's two workers, the Django app, Neon PostgreSQL, Secret Manager, and the Cloud Billing controls, for the core workflow (submit, triage, update, read, record a submission, close). Excluded: the development deployment (it shares nothing with Orbit at runtime); GitHub Actions and Artifact Registry (they only matter during a release, which Quincy runs by hand and which stops before traffic moves if tests or migrations fail); Team 21's service (it only affects cross-testing); the console's browser code (it calls the same API, so its failures surface as API failures); and failures inside Google's or Neon's own infrastructure beyond "the dependency is unavailable", which we can't see or change. Severity, occurrence and detectability are qualitative (high, medium, low) and based on our runs and logs; where we haven't seen a mode happen, that's labeled.

**Component/dependency → failure mode → system/user effect → detection → existing or proposed mitigation:**

FM-01 Neon PostgreSQL → unreachable (Neon outage, network, credentials, or compute failing to wake) → every ticket operation returns 500; nothing is half-written because each change is one transaction; `/health` still returns 200 → the 5xx alert emails the platform owner within 5 minutes; Cloud Logging shows the connection error; `/health` doesn't → existing: transactions, 10 s connect timeout, connection health checks; proposed: a readiness endpoint that queries the database, and an uptime check on it

FM-02 Cloud Run instance → cold start after scale to zero (no instance running) → the first request after idle takes about 3 to 6 s, plus about 1.5 s if Neon's compute also suspended, so it misses the 1 s target (REQ-17) → only visible in the request latency log; nothing alerts → existing: documented warm-up (LIM-02); proposed: keep one instance running (Q7.3)

FM-03 gunicorn workers → both workers busy (a deployed-tester run holds one for up to 28 minutes; a slow request holds the other) → further requests wait in the socket queue, so latency grows with the queue; past 1,800 s Cloud Run returns 504 → latency log; the tester's 409 for a second run → existing: one tester run at a time, 64 KB request limit; proposed: run the tester in its own service, or threaded workers

FM-04 Cloud Run instance → memory over 512 MiB (most likely during a deployed-tester run, which starts a pytest subprocess in the same container) → Cloud Run stops the instance; in-flight requests fail and their transactions roll back; the tester run is recovered 3 minutes later from its saved outcomes → Cloud Run logs a memory-limit event; the 5xx alert fires only if the client got a 5xx → existing: transactions, tester heartbeat and recovery; proposed: measure peak memory during a tester run and alert on memory utilization. Not observed.

FM-05 Cloud Billing → a billing control stops the service, or billing is disabled → every request fails until the platform owner restores it; data in Neon isn't affected (separate account) → the $1 budget alert email, before any cap; a stopped service produces no 5xx, so the 5xx alert can't fire → existing: max 1 instance and scale to zero keep cost near zero, the recovery runbook in `operations.md`; proposed: record the live budget configuration and add an external uptime check. Not observed.

FM-06 Test controls → a reset by any token holder, by mistake or on purpose, or two suites at once → every ticket, recorded report and audit entry is deleted for every client; this is the compliance evidence REQ-18 is meant to keep → the access log records which client called `/test/reset`; nothing alerts → existing: per-client tokens, the deployed tester's one-run rule, the warning and `--allow-reset` flag in the runner; proposed: disable `/test/*` outside test windows or in any real deployment (Q9)

FM-07 Release → a release with a defect that the tests don't cover reaches Orbit → wrong answers or 500s on some operation → CI and the launch's test run; after deploy, only `/health` is checked, and the 5xx alert catches errors but not wrong answers → existing: independent review of every code change, CI, manual launch, rollback runbook; proposed: run the deployed tester against Orbit right after each launch as part of the launch (we did this by hand for each release)

**For each mode: severity / occurrence / detectability → basis or uncertainty:**
- FM-01: high / low / medium. All ticket work stops, but nothing is corrupted. We haven't seen a Neon outage on Orbit; the 5xx alert catches it within 5 minutes, but `/health` gives a false all-clear.
- FM-02: medium / high / low. One slow request per idle period, every time the service has been idle; seen on every first request in our runs. Nothing alerts, so detectability is poor, though the cause is well understood.
- FM-03: medium / medium (during test windows), low otherwise / low. Seen as 409s for a second tester run; queueing delay hasn't been measured. Uncertain how long normal requests wait while a tester run holds a worker.
- FM-04: high / low (uncertain) / medium. Never measured; the occurrence estimate is a guess based on the 1,000-ticket list being about 1.7 MB in memory and pytest running in the same container.
- FM-05: high / low / low. Max 1 instance and scale to zero keep usage small, and the service hasn't stopped during any of our runs; the spend cap is $10 a month (RL-13). Detection is the weak point: a paused service produces no 5xx.
- FM-06: high / low (in a real deployment), routine in testing / medium. Every test run does this on purpose; the risk is an unintended reset, which the access log would show only after the fact.
- FM-07: medium / low / medium. Every code change had review and CI; GAP-09 lists what the tests don't cover.

**Priority failure modes and rationale:** FM-01 first: it stops all ticket work and our health signal would say everything is fine. FM-06 second: it's the only mode that destroys compliance evidence, and any token holder can trigger it. FM-02 third: it's low severity but happens all the time and is the one path that breaks REQ-17 in normal use, which is why Q7.3 picks it.

## Q7.2 Fault-tree analysis (FTA)

**Representative request and successful completion:** `POST /tickets/{id}/reports/early_warning/submission` (recording that the 24-hour early warning was sent), because it's the most consequential write: it decides whether the report counts as `submitted` or `submitted_late` and locks the report's content. Successful completion: the client receives 200 with the locked report, the `ReportSubmission` row and its audit entry are committed in one transaction, and a following `GET` shows the report as recorded.

**N and its requirement reference or justification:** N = 1 second, from REQ-17 ("95% of requests finish within 1 second, measured by the test client") and its acceptance criterion AC-18 (p95 ≤ 1 s with 1,000 tickets stored).

**Fault tree:** https://github.com/team17-ece30861/cra-service/blob/08b8cabb05462c6fd782087be94f90c85dfab326/docs/models/fault-tree.png (Mermaid source: `docs/models/fault-tree.mmd` at the same commit). Summary of the tree:

Top event: the system can't produce a successful response to the request within 1 s. OR of:
1. Request never reaches the app. OR of: 1a Google front end or Cloud Run regional outage; 1b service stopped by a billing control (FM-05); 1c client's TLS connection fails or times out (seen once from a laptop on November 22).
2. Request reaches the app but no worker starts it within 1 s. OR of: 2a cold start (instance scaled to zero, AND the request is the first after idle) (FM-02); 2b both workers busy (a tester run holds one, AND another slow request holds the other) (FM-03); 2c instance restarted mid-request after exceeding 512 MiB (FM-04).
3. App can't complete the request. OR of: 3a database unavailable (Neon outage, OR credentials or network failure, OR connect timeout of 10 s) (FM-01); 3b database slow: Neon compute waking from suspend (about 1.5 s), OR a lock wait behind another change to the same ticket; 3c defect in the release (FM-07); 3d data missing because of a reset by a token holder (FM-06), which turns the request into a 404.
4. App answers in time but not successfully: the response is a 5xx caused by an unhandled exception (any of 3a to 3c surfacing as 500 rather than a slow response).

**Main assumptions, including relevant recovery mechanisms and shared dependencies:** One instance and one database serve every client (max 1 instance), so every branch is a single point of failure, and there is no redundancy that would turn an OR into an AND. The two AND gates are the only places where two things must happen together: a cold start needs both an idle period and a new request, and worker exhaustion needs both workers held at once. Recovery mechanisms don't help within 1 s: Cloud Run restarts a failed instance, but that takes a cold start; transactions guarantee a failed request changes nothing (so failures don't cascade into bad data), but they don't make the request succeed; the deployed tester's recovery only applies to tester runs. Google's front end, Cloud Run and Neon are shared by both of our deployments only in the sense of being the same providers; the deployments share no runtime resources. The client is assumed to retry nothing, which matches how AC-18 measures.

## Q7.3 Reliability decision and validation

**Failure path / failure or system effect addressed / related FMEA failure mode and effect, where relevant:** Branch 2a of the fault tree (cold start: the instance scaled to zero AND the request is the first after idle), which is FM-02 in the FMEA: the first request after every idle period takes about 3 to 6 s (more if Neon's compute also suspended), breaking REQ-17's 1 s target, and nothing detects it.

**Mitigation / mechanism / assumptions / tradeoffs:** Set Cloud Run's minimum instances to 1 on Orbit (`--min-instances 1` in `deploy.yml`), which removes the AND gate's first input because an instance is always running [11]. It assumes Cloud Run keeps that instance between requests; the tradeoffs are cost (the idle instance is billed continuously, which uses up the free allowance and moves spend toward the budget in RL-13) and that it does nothing for branch 3b, because Neon's Free plan suspends the database after 5 minutes idle and that can't be turned off [12]. Keeping Neon awake as well (a scheduled read every few minutes) would use about 180 CU-hours a month at 0.25 CU, more than the Free plan's 100, which would suspend the database for the rest of the month (RL-11), so that part needs a paid Neon plan.

**Implementation status / validation method / results or untested status:** Not implemented, and untested; we left Orbit unchanged after the final release because every reported result is tied to `c875f14`. To validate it, we'd measure the first request after 15, 30 and 60 minutes idle (10 times each, same client as AC-18) on the development deployment before and after the change, and compare those latencies with 1 s.

## Q5.2 Resource-limit inventory

Values come from our configuration at `c875f14` (`.github/workflows/deploy.yml`, `Dockerfile`, `cra_service/`, `tester/runner.py`) and provider documentation read on December 10, 2026. Each entry is labeled hard limit, soft quota, alert, budget, or unknown.

RL-01 Memory → Cloud Run instance (Django, both gunicorn workers and the deployed tester's pytest subprocess, plus the in-memory filesystem) → 512 MiB per instance (`--memory 512Mi`) → configuration `deploy.yml`; behavior [13][14] → hard limit, enforced by Cloud Run; no reset

RL-02 CPU → Cloud Run instance → 1 vCPU (`--cpu 1`), allocated only while a request is being handled (`--cpu-throttling`, request-based billing) → `deploy.yml`; [15] → hard limit, enforced by Cloud Run; no reset

RL-03 Instances → Cloud Run service `team17-prod` → maximum 1, minimum 0 (`--max-instances 1 --min-instances 0`) → `deploy.yml`; [11] → hard limit set by us, but Google documents that it "can be exceeded under normal operation a few times per week" and during a deploy old and new revisions overlap, so it's a strong cap rather than an absolute one; the project quota of 100 instances per region (soft quota, can be raised) doesn't bind [16]

RL-04 Concurrency → Cloud Run instance and gunicorn → Cloud Run sends up to 80 requests at once to the instance (`--concurrency 80`), and gunicorn handles 2 at a time (2 sync workers, `Dockerfile`; `sync` is gunicorn's default worker class); the rest wait in gunicorn's socket queue (default backlog 2,048 connections in gunicorn 26.2.0) [5] → `deploy.yml`, `Dockerfile`; [11] → hard limits; with the one instance holding 80 requests, a further request waits up to 10 s (or 3.5 times the average startup time) for capacity and then gets 429 [11]

RL-05 Request timeout (maximum runtime per request) → every request → 1,800 s, set the same in Cloud Run (`--timeout 1800`) and gunicorn (`--timeout 1800`); Cloud Run's own maximum is 3,600 s [17][16] → `deploy.yml`, `Dockerfile` → hard limit per request; nothing to reset

RL-06 Deployed tester run time → `/tester/test/run` → suite stopped at 1,680 s (`SUITE_TIMEOUT` in `tester/runner.py`), inside RL-05; a session with no heartbeat for 3 minutes is treated as cut off → `tester/runner.py`, `tester/sessions.py`, `docs/platform.md` "Deployed tester" → hard limit enforced by our code; one run at a time (409 for a second), freed when the run ends

RL-07 Migration job time → Cloud Run job `team17-prod-migrate` → 300 s per execution, no retries (`--task-timeout 300 --max-retries 0`) → `deploy.yml`; [18] → hard limit; per execution

RL-08 Request body size → every request → 64 KB (65,536 bytes, `MAX_BODY_BYTES` in `cra_service/middleware.py`), from the contract; Cloud Run's own HTTP/1 limit is 32 MiB [16] → `openapi.yaml`, `middleware.py` → hard limit enforced by our middleware (413 before any processing)

RL-09 Stored tickets → whole deployment → the pod spec limits a deployment to 1,000 tickets (REQ-17's scope); our code doesn't enforce it → `docs/spec.md` "Limits" → a specification assumption, not enforced: the 1,001st ticket is accepted, and performance beyond 1,000 is unmeasured

RL-10 Database storage → Neon project for Orbit (Free plan) → 1 GB per project [12] → Neon plan (confirmed by Quincy, December 10, 2026) → hard limit enforced by Neon (writes fail at the limit); storage doesn't reset

RL-11 Database compute time and transfer → Neon project for Orbit (Free plan) → 100 CU-hours per project per month (about 400 hours of a 0.25 CU compute) and 5 GB of egress per month; the compute suspends after 5 minutes idle, and that can't be turned off on this plan [12] → Neon plan → hard quota enforced by Neon; resets at the start of each monthly billing period

RL-12 Database connections → Neon pooler and compute → Neon's PgBouncer accepts up to 10,000 client connections in transaction mode, with a pool of 0.9 × the compute's `max_connections` (112 on a 0.25 CU compute) and a 120 s wait limit for a pooled connection [19]; we use at most 2 kept connections (one per worker, 300 s, `DB_CONN_MAX_AGE`) plus the tester's, with a 10 s connect timeout (`cra_service/settings.py`) → hard limits; per connection

RL-13 Cloud spending → Cloud Run in our Google Cloud project → a spend cap budget of $10 per month on Cloud Run, plus a $1 budget that only sends an alert email (confirmed by Quincy, December 10, 2026; recorded in `docs/platform.md` "Cost controls") [20][21] → Cloud Billing budget settings → the spend cap is enforced by Google Cloud Billing (a budget that pauses Cloud Run, not just an alert), but enforcement isn't instant and any overage is billed; the $1 budget is an alert only. It covers one service for one month and resets on the 1st. Secret Manager, Artifact Registry and Neon aren't covered by it (Neon's Free plan has its own limits, RL-10 and RL-11).

RL-14 Cloud Run free allowance → billing account → 180,000 vCPU-seconds, 360,000 GiB-seconds and 2 million requests per month free, then billed per use [22] → a billing discount, not a limit; resets monthly

RL-15 Secret Manager → project → secret payload up to 64 KiB (hard limit); 90,000 access requests per minute (soft quota) [23]; we read secrets only when an instance starts, so neither is close

RL-16 Request headers and HTTP method rules → Google's front end → no documented numeric header limit for a `run.app` URL (unknown) [13]; a `GET` with a body is rejected before it reaches us (observed, LIM-10)

**Required category not applicable or unresolved:** Memory (RL-01), storage (RL-10) and cloud time (RL-05 to RL-07 per request or job; RL-11 and RL-14 for monthly totals) are all addressed, and none is unresolved. Not applicable: an API rate limit or quota of our own, because we don't have one (LIM-08); and a total-runtime-hours quota on Cloud Run, because Cloud Run has none, so total runtime is limited by cost (RL-13, RL-14). The only unknown value is the header size limit in RL-16.

## Q5.3 Behavior at each limit and supporting evidence

RL-01 Memory → **at the limit:** Cloud Run terminates the instance and every request still running on it ends with 500 [13]; the next request starts a new instance (cold start). **Continue?** Yes, automatically after the restart, no extra charge beyond the cold start. **User / in-flight / data / recovery:** in-flight requests fail; their transactions never commit, so stored data is unchanged; a deployed-tester run in progress is recovered 3 minutes later with its saved outcomes and the rest skipped. **Evidence:** documentation and analysis. **Exercised?** Not exercised. A reduced-memory experiment (for example the image under `docker run --memory`) would show the mechanism but not our real peak use, which depends on the 1,000-ticket list and a tester run; we didn't run either measurement. **Conclusion:** expected behavior comes from Google's documentation plus our transaction design (tested in CI); our peak memory use is unmeasured, which is the main gap.

RL-02 CPU → **at the limit:** requests get slower; nothing fails. **Continue?** Yes, no extra charge (CPU size is fixed). **User / data:** slower responses only. **Evidence:** measurement: AC-18 on Orbit (200 requests one at a time, 1,000 tickets) had p95 736 ms with this CPU. **Exercised?** Only one request at a time; CPU saturation under concurrent load wasn't tested. **Conclusion:** sufficient for REQ-17's workload; unknown under concurrent load.

RL-03 Instances → **at the limit:** no second instance starts, so extra load queues on the one instance (RL-04). **Continue?** Yes. Google may briefly run more than one instance, which costs a little more but doesn't break anything because all state is in the database. **Evidence:** configuration and documentation [11]; observed indirectly: every run so far was served by one instance. **Exercised?** Scale-out pressure wasn't exercised. **Conclusion:** the cap holds cost down; throughput is limited by RL-04.

RL-04 Concurrency → **at the limit:** requests 3 and up wait in gunicorn's queue until a worker frees; past 80 concurrent requests on the instance, Cloud Run holds the request up to about 10 s and then returns 429 [11]. **Continue?** Yes once load drops; no charge for queued time beyond the instance's normal billing. **User / in-flight / data:** waiting requests see added latency or, at 1,800 s, a 504 (RL-05); nothing is half-written. **Evidence:** CI tests for the app-level rule (a second deployed-tester run gets 409, `tests/test_tester_run_rules.py::test_a_live_run_blocks_other_runs_and_setups`); gunicorn's worker setting and backlog default from gunicorn 26.2.0 [5]; documentation for the 429 [11]. **Exercised?** Queueing delay and the 429 weren't measured; doing so needs a load test against a shared deployment. **Conclusion:** two at a time is the real throughput limit; how long a normal request waits while a tester run holds a worker is unverified.

RL-05 Request timeout → **at the limit:** Cloud Run closes the connection and returns 504 [17]; gunicorn kills the worker at about the same time. **Continue?** Yes; gunicorn starts a replacement worker. **User / data:** the client gets 504; the request's transaction is rolled back when the worker dies, so nothing is stored. **Evidence:** configuration, documentation, and a related observation: on November 1 a caller's own connection dropped at 540 s during a tester run, and the run still finished at 655 s and stored its report. **Exercised?** Not exercised: no request in our workload has come near 1,800 s (the longest, a full tester run, took 7 to 11 minutes), and we didn't run a reduced-timeout experiment. **Conclusion:** expected behavior is documented; unverified on our stack.

RL-06 Tester run time → **at the limit:** the suite is stopped at 1,680 s, outcomes so far are kept, the running test is marked `error` and the rest `skip`, and cleanup runs. A restart mid-run is detected after 3 minutes without a heartbeat. **Continue?** Yes, and the next run can start. **Evidence:** measurement in CI with simulated runs: `tests/test_tester_run_rules.py` covers a run past its time limit, a run with no heartbeat, an aborted run and a crash (for example `test_a_run_past_its_time_limit_is_cut_off_despite_a_heartbeat`, `test_an_aborted_run_still_cleans_up`). These stand in for the real 1,680 s boundary, which we didn't wait out on a deployment. **Conclusion:** verified in CI, not on Orbit.

RL-07 Migration job → **at the limit:** the job attempt is stopped (SIGTERM, then SIGKILL after 10 s) [18], the deploy stops, and the running revision keeps serving the old code. **Continue?** Yes, on the old release. **Data:** Django runs each migration in its own transaction, so a migration that's cut off rolls back, but earlier migrations from the same run stay applied (`docs/platform.md` "Migrations"). **Evidence:** configuration, documentation, and the deploy workflow's ordering (migrate before deploy). **Exercised?** No migration has come close to 300 s. **Conclusion:** safe for the release process; unverified at the boundary.

RL-08 Body size → **at the limit:** a body over 64 KB gets 413 problem+json before any parsing, and nothing changes. **Continue?** Yes. **Evidence:** measurement: AC-02 (65,537-byte body) and the PATCH and triage 413 cases passed on Orbit at `c875f14`; AC-13's generated requests include oversized bodies. **Conclusion:** verified on the deployed system.

RL-09 1,000 tickets → **at the limit:** nothing happens at 1,000; the service keeps accepting tickets. **Continue?** Yes, but `GET /tickets` returns every ticket unpaged (about 1.7 MB uncompressed at 1,000), so latency and memory grow with the count. **Evidence:** measurement at the boundary: AC-18 with exactly 1,000 tickets passed (p95 736 ms, max 1,750 ms for a filtered list); `tests/test_query_counts.py` shows a fixed number of queries at 1,000. **Exercised?** Beyond 1,000: not exercised, because it's outside the spec. **Conclusion:** verified up to the spec's limit; beyond it is unverified and would eventually hit RL-01.

RL-10 Database storage → **at the limit:** reads keep working but writes fail [12], so every changing request returns 500 and changes nothing; the 5xx alert fires. **Continue?** No for writes, until data is deleted (for example, a test reset) or the plan is upgraded, which adds charges. **Evidence:** documentation and analysis; our data is small (1,000 tickets are about 1.7 MB as JSON, plus audit entries). **Exercised?** No: filling 1 GB on a shared deployment would mean writing far more than the spec's 1,000 tickets. **Conclusion:** very unlikely to be reached within the spec's limits; unverified.

RL-11 Database compute time → **at the limit:** Neon suspends the compute until the next billing period, and connections fail with SQLSTATE 53000 [12], so every ticket operation returns 500 while `/health` still returns 200 (FM-01). **Continue?** No, until the monthly reset or an upgrade to a paid plan (charges). Data isn't deleted. **Evidence:** documentation and analysis. **Exercised?** No. Because the compute suspends after 5 minutes idle, it only runs while we're using it; at 0.25 CU the allowance is about 400 hours a month, far more than our test runs use. **Conclusion:** unlikely at our usage, but it would cause a complete outage for the rest of the month, which is why Q7.3 doesn't keep Neon awake on this plan.

RL-12 Database connections → **at the limit:** a new pooled connection waits up to 120 s for a free server connection, then fails; our connect timeout fails a request after 10 s [19]. Both surface as 500 with nothing stored. **Continue?** Yes, once connections free. **Evidence:** configuration and analysis: with at most about 3 connections in use we're far below any pool size. **Exercised?** No. **Conclusion:** not a practical limit for one instance.

RL-13 Spending → **at the limit:** once Google enforces the $10 spend cap, new Cloud Run usage is paused for the rest of the month; requests already running finish and are billed [21]. What a client receives while it's paused isn't documented, so we don't know the exact response. **Continue?** No, until the cap lifts on the 1st of the next month or the platform owner lifts it by hand (which can take up to an hour to take effect) [21]; raising the cap means paying more. **User / data:** every request fails while paused; nothing in Neon is affected, and no in-flight request is cut off. **Evidence:** configuration (confirmed by Quincy) and documentation. **Exercised?** No: reaching it means spending $10, and pausing the evaluation deployment during grading. **Conclusion:** a hard stop by design; the recovery steps are in `docs/operations.md` ("Lift the spend cap"), and the client-visible response is unverified.

RL-14 Free allowance → **at the limit:** nothing changes for clients; usage beyond it is billed at Google's per-second rates [22]. **Continue?** Yes, with charges, until RL-13. **Evidence:** documentation. **Conclusion:** a cost boundary, not a functional one.

RL-15 Secret Manager → **at the limit:** a secret over 64 KiB can't be stored; an access quota hit would fail an instance start. **Continue?** Yes; our secrets are under 1 KB and read only at instance start. **Evidence:** documentation [23]. **Exercised?** No.

RL-16 Headers and GET bodies → **at the limit:** a `GET` with a body is rejected by Google's front end with a dropped HTTP/2 stream or an HTML 400, not problem+json. **Evidence:** measurement on Launchpad, October 18, 2026 (`docs/platform.md` "Known limitations"). The header size limit is unknown and not exercised.

## Q8.1 Regulatory compliance evidence

**Established obligations / Phase 1 and shared specification references:** Phase 1 (Q1.2) established two obligations: (1) vulnerability and incident reporting under Article 14 (early warning within 24 hours, notification within 72 hours, final report after a corrective or mitigating measure, and informing users) [1, Art. 14(1)-(2), (8)], and (2) handling vulnerabilities under Article 13 and Annex I, Part II (identify and document vulnerabilities, provide a contact point for reports, fix and disclose) [1, Art. 13; Annex I, Part II]. The shared specification turned these into REQ-01 to REQ-18, citing the provisions in Phase 2, Section 3.1 (copied in `docs/spec.md`). Article 14 applies from September 11, 2026, and the rest of the regulation, including Article 13 and Annex I, from December 11, 2027 [1, Art. 71(2)]. Our system is a record-keeping and deadline tool for the manufacturer: it helps them meet these obligations, and people still make the regulatory decisions.

**Obligation and regulatory provision → requirement → controls or design decisions that address this obligation → evidence → supported / partial / unresolved:**

Receive vulnerability reports through a contact point [1, Art. 13(17); Annex I, Part II(6)] → REQ-01, REQ-13 → intake over the API and the console, receipt time stamped by the server's clock (never the client's), unique ticket IDs → AC-01, AC-02, AC-14 on Orbit (Q4.2) → partial: the system records reports that staff receive, but there's no public form for outside reporters (the API needs a token and the console needs an account), so the manufacturer still needs its own public contact point

Decide whether a vulnerability is actively exploited and when the manufacturer became aware [1, Art. 3(42); Art. 14(1)] → REQ-02, REQ-03 → triage records a person's decision, awareness time and reason; the system never decides; awareness can't be in the future → AC-03 to AC-05 → supported (for the system's part; the decision stays with people)

Early warning within 24 hours of awareness, with member states where applicable [1, Art. 14(2)(a)] → REQ-04, REQ-05, REQ-07, REQ-08 → deadline at awareness + 24 h in exact UTC hours with no weekend adjustment; live status (`pending`, `overdue`); draft with missing fields; `["unknown"]` member states allowed (Q9); recording locks the content → AC-03, AC-06, AC-08, AC-09 on Orbit; Q9 in CI → supported

Vulnerability notification within 72 hours, with general information, corrective or mitigating measures and sensitivity [1, Art. 14(2)(b)] → REQ-04, REQ-05, REQ-07, REQ-08 → deadline at + 72 h; Model C requires the description, exploit, measures taken and for users, and TLP sensitivity; recording only after the early warning → AC-03, AC-08, AC-09 → supported (stricter than the regulation: every field is required even where it says "as available", so incomplete reports are flagged)

Final report within 14 days after a corrective or mitigating measure is available, with severity, impact, malicious actor where available, and the security update [1, Art. 14(2)(c)] → REQ-04, REQ-07, REQ-08, REQ-09 → deadline 14 days from the first corrective or mitigating measure (Q8 wording), or from awareness if that came first; Model C fields; the ticket closes only after all three reports are recorded → AC-03 (E4, E5), AC-07, AC-10 → supported, with LIM-04: the system can't tell a fix from a workaround, so the user has to record whichever came first

Keep evidence of what was reported and when, and document the vulnerability's handling [1, Art. 14(1)-(2); Annex I, Part II(1)] → REQ-08, REQ-11, REQ-18 → recorded reports locked with `submitted_at`, reference and actor; append-only audit log written in the same transaction as each change; data in PostgreSQL across restarts → AC-09, AC-12, AC-19 → partial: the audit log can't be edited through the API, but a test reset deletes it, and anyone with database credentials could change it (Q9)

Submit reports through the single reporting platform to the CSIRT and ENISA [1, Art. 14(7); Art. 16] → none (out of scope) → the system records an outside submission and its reference; it doesn't send anything → recording tested in AC-09 → unresolved (by design): there's no public API to submit to, so staff submit by hand

Inform impacted users and provide corrective measures [1, Art. 14(8); Annex I, Part II(4)] → REQ-07 → a user advisory draft built from the ticket (product, versions, description, what users should do, fixed versions), with reporter details excluded → AC-08, AC-16 → partial: the draft exists, but distributing it to users is manual

Protect the confidentiality of the reporter and limit personal data [1, Annex I, Part I(2)(e), (g)] → REQ-15 → reporter details only in the single-ticket read, never in lists, drafts, recorded reports, audit entries, errors or logs → AC-16 on Orbit, log test in CI → supported

Protect the system itself from unauthorized access [1, Annex I, Part I(2)(d)] → REQ-14 → bearer token on every operation but `/health`, HTTPS only, `X-Actor` on every change → AC-15 on Orbit → partial: see Q9 (self-asserted `X-Actor`, long-lived tokens, test controls in production)

Severe incidents [1, Art. 14(3)-(4)] → none (out of scope by pod agreement) → not supported → unresolved

Handle vulnerabilities: remediate without delay, provide security updates, and identify and document components (for example in a software bill of materials) [1, Art. 13; Annex I, Part II(1)-(2), (7)-(8)] → none (out of scope: the pod spec excludes "vulnerability detection, SBOM matching, deploying fixes") → the ticket records the fix's time, description and fixed versions, which feed the final report → AC-08 (final report fields) → unresolved for the system: these are the manufacturer's engineering processes, which the system only documents. They apply from December 11, 2027 [1, Art. 71(2)].

**Remaining gaps and their consequences:** The manufacturer still needs a public reporting channel, has to submit reports to the single reporting platform and send user advisories by hand, and has to use a different process for severe incidents. The audit trail is only as durable as the database and the test controls allow: a reset (or someone with database access) could destroy the evidence that the deadlines were met, so a real deployment must remove the test controls and restrict database access (Q9.2). The final report deadline is correct only if staff record the first corrective or mitigating measure, workaround or fix (LIM-04). If any of these go wrong, the consequence is a late or missing report under Article 14, which the system would otherwise have shown as `overdue`.

## Q9.1 Threat model and security controls

**Final data-flow diagram:** https://github.com/team17-ece30861/cra-service/blob/08b8cabb05462c6fd782087be94f90c85dfab326/docs/models/data-flow.png (Mermaid source: `docs/models/data-flow.mmd` at the same commit). It shows: external entities (API clients holding a token: Team 21, course staff, our scripts; console users' browsers; GitHub Actions; Team 21's service as a tester target), processes (Google's front end, gunicorn and the Django app: middleware, ticket routes, domain rules, console, course test interface, deployed tester and its pytest subprocess; the migrate job), data stores (Neon PostgreSQL; Secret Manager; Cloud Logging), the flows between them, and four trust boundaries: internet to Google Cloud, Cloud Run to Neon (over the internet, TLS), the app to Secret Manager (Google IAM), and GitHub to Google Cloud (Workload Identity Federation).

**Assets / entry points / trust boundaries / attacker capabilities:** Assets: ticket contents (details of actively exploited vulnerabilities before they're public, the most sensitive data we hold), reporter names and contacts, the audit log and locked reports (compliance evidence), the API tokens, the database URL and Django secret key, console accounts and sessions, and the service's availability around deadlines. Entry points: the public HTTPS API (`/tickets`, `/test/*`, `/test/setup` and `/test/report`, `/tester/*`, `/health`), the console (`/console/`), `/admin/` and `/docs` (both need the token), the deploy pipeline, and the tester's outbound requests. Attacker capabilities considered: (A1) anyone on the internet, with no token; (A2) a legitimate token holder (Team 21, course staff), who can call every API operation including the reset, or someone who has stolen a token; (A3) a console user with an account; (A4) a malicious or vulnerable dependency; (A5) someone with write access to the repository. Assumptions: Google Cloud, Neon and GitHub are trusted to enforce their own access controls, and the people who hold tokens and accounts don't share them.

**Threat → affected asset and path → security requirement → control or gap → rationale/assumptions:**

TH-01 Reading or changing tickets without a token (A1) → ticket contents, audit log; API → REQ-14 → control: every route except `GET /health` requires a bearer token, compared in constant time (`hmac.compare_digest`) against one token per client in Secret Manager; `/admin/` and `/docs` also need it → no token, no access, and constant-time comparison stops timing attacks; assumes tokens are long and random

TH-02 Stolen or leaked token (A2) → everything a client can reach → REQ-14 → partial control and gap (LIM-08): tokens are per client, so one can be revoked without affecting others and the access log names which client made each request; but tokens don't expire and there's no rate limit → per-client tokens limit the damage and make it traceable; rotation is manual (`docs/operations.md`)

TH-03 Deleting all compliance evidence through `/test/reset` (A2) → audit log, recorded reports; API → REQ-11, REQ-18 versus REQ-16 → gap: any token holder can delete everything, by pod design so cross-team tests can run → acceptable only for a test deployment; a real deployment must not expose test controls

TH-04 Writing a false name into the audit log (A2) → audit log attribution; `X-Actor` → REQ-11, REQ-14 → gap: `X-Actor` is whatever the client sends; the access log records which token was used, so the client (but not the person) is always known; the console sets it from the signed-in account → the contract makes `X-Actor` a header, so the service can't verify it

TH-05 Exposing reporter details (A1, A2) → reporter name and contact; lists, drafts, reports, errors, logs → REQ-15 → control: reporter fields are only serialized for the single-ticket read; access log format leaves out headers and bodies → keeps personal data where only someone reading that exact ticket sees it

TH-06 Injection or crash through malformed input (A1, A2) → database, availability; request bodies, paths, queries → REQ-12 → control: schema validation with unknown and system-set fields rejected (400), the Django ORM's parameterized queries, problem+json for every error → generated malformed requests found no 5xx

TH-07 Overloading the service (A1, A2) → availability; API → REQ-17 → partial control: 64 KB body limit (413 before parsing), max 1 instance caps cost; gap: no rate limit, and 2 workers are easy to tie up → acceptable for a course deployment with known clients; the 401 check is cheap, so unauthenticated floods mostly cost queue time

TH-08 Using the deployed tester to reach other hosts or leak tokens (A2) → tokens, other systems; `/tester/test/setup` `target_url` → REQ-14 → control: exact-match allowlist of target hosts (our own and Team 21's); anything else returns 400; the pytest subprocess only gets the token for that target → stops the tester being used as a proxy (server-side request forgery)

TH-09 Console attacks: guessing passwords, cross-site request forgery, session theft, cross-site scripting (A1, A3) → console accounts, tickets → REQ-14 (for the console) → control: Django's password hashing, sign-in lockout after 5 failures in 15 minutes, CSRF tokens, session and CSRF cookies marked Secure and limited to `/console/`, template auto-escaping, HSTS; console pages are never compressed (BREACH) → standard Django protections plus our lockout

TH-10 Secrets in the repository or logs (A1, A5) → tokens, database URL, secret key → REQ-14 → control: secrets only in Secret Manager, injected at deploy; GitHub secret scanning with push protection; logs never contain tokens or bodies; deploys use Workload Identity Federation with no stored service account key → nothing to find in the public repository

TH-11 Vulnerable or malicious dependency (A4) → everything → none in the spec → partial control: Dependabot alerts, compatible-release version ranges, CI before deploy; gap: no lockfile with hashes and no software bill of materials → finds published advisories, not new malicious releases

TH-12 Unreviewed change reaching the evaluation deployment (A5) → everything → none in the spec → control: every code change needs an independent review before merge, CI must pass, and only Quincy can launch Orbit, from `main` only → two checks between a bad change and Orbit

TH-13 Eavesdropping or tampering in transit (A1) → tokens, ticket contents → REQ-14 → control: HTTPS only (HTTP redirected), TLS to Neon (`sslmode=require`) → assumes Google's and Neon's TLS termination

TH-14 Changing data directly in the database (A5, or anyone with the database URL) → audit log, recorded reports → REQ-11 → gap: the API can't edit or delete audit entries (405), but the database itself has no protection beyond its credentials → the credentials are only in Secret Manager, readable by the runtime and migrate service accounts

## Q9.2 Security evidence and residual risk

**Control → validation method/scope → result/evidence → limitations:** (implemented and verified unless stated)

TH-01 token on every route → automated test over HTTPS: no token and a wrong token on every protected operation (AC-15), plus `tests/test_auth.py` in CI → passed on Orbit at `c875f14` (Q4.2) and in CI → checks the operations in the contract and the known extra routes, not every possible path

TH-02 per-client tokens and logging → CI tests (`tests/test_access_log.py::test_access_log_names_the_client_and_never_the_token`); manual rotation runbook reviewed in #123 → passed → token expiry and rate limiting not implemented (residual risk below)

TH-05 reporter confidentiality → AC-16 on Orbit (a unique string appears only in the single-ticket read, across every read and error on that ticket); CI checks that no log line contains it (`tests/test_privacy_api.py::TestLocalPrivacy`) → passed → covers our code's outputs; Google's own request logs record paths only, which carry no reporter data

TH-06 input validation → AC-13: 683 generated malformed requests on Orbit and 664 in CI, 0 server errors and data unchanged; AC-02 → passed → generated from the contract, so it tests what the contract describes, not every byte sequence

TH-07 body limit → AC-02 and the 413 cases on Orbit → passed → no rate-limit control to test (proposed only)

TH-08 tester allowlist → CI tests that an unapproved or invalid target gets 400 (`tests/test_test_interface.py::test_tester_setup_rejects_unapproved_targets`, `::test_tester_setup_rejects_invalid_urls`, `tests/test_errors.py::test_disallowed_host_is_a_problem`); code review of the subprocess getting only the target's token (`tester/runner.py`) → passed → tested in CI, not on Orbit

TH-09 console protections → CI tests for the lockout (`tests/test_console_lockout.py`), CSRF (`tests/test_console.py::test_sign_in_needs_the_csrf_token`), cookies limited to console paths (`::test_sessions_last_twelve_hours_and_stay_on_console_paths`) and escaping (`tests/test_console_pages.py::test_hostile_titles_and_products_are_escaped_everywhere`); independent agent review of each console PR (#91, #93, #94, #95) → passed → no penetration test or browser-based attack testing

TH-10 secrets → configuration check: `deploy.yml` maps every secret from Secret Manager; GitHub secret scanning reported 0 alerts on December 10, 2026; code review → passed → secret scanning doesn't recognize our own random token format

TH-11 dependencies → Dependabot: 0 open alerts on December 10, 2026 → passed → not run against the exact versions inside the deployed image

TH-12 change control → GitHub history: each code PR has an independent review comment and a passing CI run; Orbit launches only from `main` by Quincy (Launch to Orbit runs list) → followed for every Phase 4 and 5 code change → a process control, verified by record, not by a test

TH-13 transport security → AC-15's plain-HTTP case on Orbit (redirected with no data); configuration check of `sslmode=require` and HSTS in `cra_service/settings.py` → passed → HSTS is set to 1 hour, not a long-term value

Proposed or untested controls: readiness check (FM-01), token expiry and rate limiting (TH-02, TH-07), disabling test controls in production (TH-03), a lockfile with hashes (TH-11). None of these are implemented.

**Unresolved risk → consequence → proposed treatment:**
- TH-03 reset by any token holder → all compliance evidence for every client is deleted → remove `/test/*` from any real deployment, or allow it only for a dedicated test token.
- TH-02 and TH-07 long-lived tokens, no rate limit → a leaked token gives full access until we rotate it by hand, and a client can tie up both workers → expiring tokens and a per-client rate limit at the front end.
- TH-04 self-asserted `X-Actor` → the audit log can name the wrong person (the client is still known) → identify people by their own credentials (as the console does) instead of a header; needs a pod contract change.
- TH-11 supply chain → a compromised release of a dependency would be pulled into the next build → pin exact versions with hashes and generate a software bill of materials.
- TH-14 database-level tampering → evidence could be altered without a trace → restrict database roles so the app can't update or delete audit rows, or chain entries with hashes.

**Security conclusion:** The claims we can support with evidence from the final release are: no data without a token (AC-15), reporter details only where the spec allows (AC-16), no server errors or changes from malformed input (AC-13), the tester can't be pointed at other hosts (CI), and no secrets in the repository (scanning and configuration). These assume the token holders are the trusted clients we gave them to and that Google, Neon and GitHub enforce their own access controls. The main remaining uncertainty is that the security model is built for a shared test deployment: any token holder can wipe the data and claim any name in the audit log, which is acceptable for the course and not for a real manufacturer.

## Q10.1 Use, oversight, and retained work

**Tools/models and tasks, or explicit non-use:** Quincy used Claude Code (Anthropic's Claude models) for most of the platform, the console, tests, documentation, project planning and these reports. Richard and Ann used OpenAI Codex; Ann also used GitHub Copilot for documentation drafts. Delegated tasks: writing code and tests from behavior we agreed first, generating the console from our design prototype, drafting documentation and report text, running and summarizing test runs, tracing models against the code, and reviewing pull requests as an independent session. GenAI isn't part of the running system: no request is handled by a model, and no regulatory decision is made by one.

**Affected artifacts and extent of retained assistance:** Most of the code in `core/`, `cra_service/`, `console/`, `tester/` and `acceptance/`, the tests in `tests/`, the docs in `docs/`, the models' Mermaid sources, and the drafts of the Phase 3 to 6 reports were written with AI help and kept after review. Every agent works under the same written rules (`AGENTS.md` and `CLAUDE.md`: agree on behavior before code, stop at undecided choices, never claim untested results). People made the decisions: the contract and spec (with Team 21), the technology choice, the console's design, what to cut, when to release Orbit (only Quincy, by hand), and what goes in each report.

**Output → verification → acceptance/correction/rejection → human judgment:**
- The connection-reuse change for AC-18 (#116) → we measured it: p95 1.37 s before and 828 ms after on Launchpad, then 736 ms on Orbit; CI and an independent review → accepted → Quincy chose to keep connections for 300 s rather than add a connection pooler, after checking it was safe with Neon's transaction-mode pooler.
- The console's Edit Ticket sheet (#95) → an independent review session found it sent fields the user hadn't changed and could undo another person's edit → corrected (it now sends only real changes and returns 409 on a conflicting edit), then re-reviewed → Quincy decided a conflicting edit should be refused rather than silently merged.
- A Codex-generated test fixture for AC-13 left out the `errors` array the contract requires → caught when contract validation rejected it → corrected → Richard had it compared against the schema before rerunning.
- The Phase 4 models → a fresh session that hadn't drawn them found three report-status transitions the API can reach but the drawing missed, and the console missing from the architecture → corrected before publishing.
- Budget wording: the docs said a $10 cap "stops the service", which nothing in the repository showed → corrected by Richard's review (#123) to say the live setting needs confirming → we checked the real setting before writing RL-13 (Quincy confirmed a $10 monthly spend cap on December 10).

**If no correction/rejection occurred:** Not applicable; corrections are listed above.

## Q11.1 Sources and artifact references

[1] European Parliament and Council of the European Union. "Regulation (EU) 2024/2847 (Cyber Resilience Act)." October 23, 2024. https://eur-lex.europa.eu/eli/reg/2024/2847/oj. Accessed: 2026-12-10.

[2] Google Cloud. "Cloud Monitoring: alerting overview." https://docs.cloud.google.com/monitoring/alerts. Accessed: 2026-11-22.

[3] Django Software Foundation. "Django documentation." Version 5.2. https://docs.djangoproject.com/en/5.2/. Accessed: 2026-11-22.

[4] Django Ninja. "Django Ninja." Version 1.x. https://django-ninja.dev/. Accessed: 2026-11-22.

[5] Gunicorn. "gunicorn" package, version 26.2.0 (settings `workers`, `worker_class`, `backlog`, `timeout` in `gunicorn/config.py`, read from the installed package). https://pypi.org/project/gunicorn/26.2.0/. Accessed: 2026-12-10.

[6] Schemathesis. "Schemathesis documentation." Version 4.33. https://schemathesis.readthedocs.io/. Accessed: 2026-11-22.

[7] Google Cloud. "Cloud Run documentation." https://docs.cloud.google.com/run/docs. Accessed: 2026-11-22.

[8] Google Cloud. "Secret Manager documentation." https://docs.cloud.google.com/secret-manager/docs. Accessed: 2026-11-22.

[9] Neon. "Neon documentation." https://neon.com/docs. Accessed: 2026-11-22.

[10] ECE 30861 course staff. "Cross-team Testing Interface" (student-facing specification of the tester and system test endpoints and the suite report format). Distributed to teams October 18, 2026, with the own-system model coverage update in November 2026. Course materials. Accessed: 2026-12-10.

[11] Google Cloud. "About instance autoscaling in Cloud Run services." https://docs.cloud.google.com/run/docs/about-instance-autoscaling. Accessed: 2026-12-10.

[12] Neon. "Neon plans." https://neon.com/docs/introduction/plans. Accessed: 2026-12-10.

[13] Google Cloud. "Container runtime contract (Cloud Run)." https://docs.cloud.google.com/run/docs/container-contract. Accessed: 2026-12-10.

[14] Google Cloud. "Configure memory limits for services (Cloud Run)." https://docs.cloud.google.com/run/docs/configuring/services/memory-limits. Accessed: 2026-12-10.

[15] Google Cloud. "Billing settings for services (Cloud Run)." https://docs.cloud.google.com/run/docs/configuring/billing-settings. Accessed: 2026-12-10.

[16] Google Cloud. "Cloud Run quotas and limits." https://docs.cloud.google.com/run/quotas. Accessed: 2026-12-10.

[17] Google Cloud. "Configure request timeout for services (Cloud Run)." https://docs.cloud.google.com/run/docs/configuring/request-timeout. Accessed: 2026-12-10.

[18] Google Cloud. "Configure task timeout for jobs (Cloud Run)." https://docs.cloud.google.com/run/docs/configuring/task-timeout. Accessed: 2026-12-10.

[19] Neon. "Connection pooling." https://neon.com/docs/connect/connection-pooling. Accessed: 2026-12-10.

[20] Google Cloud. "Create, edit, or delete budgets and budget alerts." https://docs.cloud.google.com/billing/docs/how-to/budgets. Accessed: 2026-12-10.

[21] Google Cloud. "Spend cap budgets." https://docs.cloud.google.com/billing/docs/how-to/budgets-spend-caps. Accessed: 2026-12-10.

[22] Google Cloud. "Cloud Run pricing." https://cloud.google.com/run/pricing. Accessed: 2026-12-10.

[23] Google Cloud. "Secret Manager quotas and limits." https://docs.cloud.google.com/secret-manager/quotas. Accessed: 2026-12-10.
