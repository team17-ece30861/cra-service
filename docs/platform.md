# Platform

This doc covers how the service is hosted, deployed, rolled back, and kept cheap, plus
the known limitations evaluators should expect. The API contract is
[`openapi.yaml`](../openapi.yaml). Local setup is in the [README](../README.md).

## Architecture

```mermaid
flowchart LR
    client["Client<br/>(Team 21, instructors,<br/>our tests)"]
    gha["GitHub Actions<br/>(Workload Identity Federation)"]

    subgraph gcp["Google Cloud, us-central1"]
        ar["Artifact Registry<br/>cra-service-ENV:SHA"]
        sm["Secret Manager<br/>ENV-database-url<br/>ENV-django-secret-key<br/>API tokens, one per client"]
        cr["Cloud Run service<br/>team17-ENV<br/>(Django + gunicorn)"]
        mig["Cloud Run job<br/>team17-ENV-migrate<br/>(manage.py migrate)"]
    end

    neon[("Neon Postgres<br/>(pooled endpoint, TLS)")]

    client -- "HTTPS, Bearer token" --> cr
    cr -- "pooled connection, TLS" --> neon
    sm -- "secrets as env vars" --> cr
    gha -- "build and push image" --> ar
    ar -- "image" --> mig
    ar -- "image" --> cr
    sm -.-> mig
    mig -. "migrations, before each deploy" .-> neon
```

`ENV` is `dev` or `prod`. Each environment has its own copy of every box inside Google
Cloud, and its own Neon project.

| Component | What it does here |
|---|---|
| **Cloud Run** | Runs the Django container (gunicorn, 2 workers) as `team17-dev` and `team17-prod`. 1 vCPU, 512 MiB, request timeout 1800 s (raised from 600 s on 2026-11-01 so a full deployed-tester run fits), concurrency 80. Min 0 and max 1 instances. CPU is allocated only while a request is in flight (`--cpu-throttling`). Cloud Run terminates HTTPS. Ingress is public (`--allow-unauthenticated`) and the app itself enforces the bearer token. Each service runs as its own `ENV-runtime@` service account. API responses are gzipped when the client sends `Accept-Encoding: gzip` (`cra_service/compression.py`; `GET /tickets` with 1,000 tickets goes from about 1.7 MB to about 80 KB); clients that don't ask get the same bytes as before, and console pages are never compressed. |
| **Neon** | Postgres, one Neon project per environment. `DATABASE_URL` is the **pooled** connection string with `sslmode=require`. The pooler runs in transaction mode, so Django disables server-side cursors and prepared statements and relies on no session state. Each gunicorn worker keeps its connection for 300 s (`DB_CONN_MAX_AGE`, set in the `Dockerfile`; local `runserver` keeps 0) with health checks and a 10 s connect timeout; `cra_service/settings.py` explains why that is safe with the pooler. Reads skip the request transaction, and `GET /health` never opens a connection. |
| **Secret Manager** | Holds `ENV-database-url`, `ENV-django-secret-key`, and one API token secret per client (see [API tokens](#api-tokens)). The deploy passes them to the service (the migrate job gets only the first two) with `--set-secrets ...:latest`. Cloud Run reads the value when an instance starts, so redeploy after rotating a secret. Nothing secret lives in the repo or in GitHub. |
| **Artifact Registry** | Docker repository `team17`. Images are `cra-service-dev` and `cra-service-prod`, each tagged with the commit SHA. The cleanup policy in [`deploy/cleanup.json`](../deploy/cleanup.json) keeps the 2 most recent images per environment and deletes any others older than 7 days. |
| **GitHub Actions + WIF** | The deploy job exchanges its GitHub OIDC token through Workload Identity Federation (`GCP_WIF_PROVIDER`) to act as the deployer service account (`GCP_DEPLOY_SA`). There are no service account keys. Only the deploy job gets `id-token: write`. |

GitHub repository variables (not secrets) used by the workflows:

| Variable | Use |
|---|---|
| `GCP_PROJECT_ID`, `GCP_REGION` | Target project and region. |
| `GCP_WIF_PROVIDER`, `GCP_DEPLOY_SA` | Keyless auth from Actions to Google Cloud. |
| `DEV_HOST`, `PROD_HOST` | The exact hostname Django accepts for Launchpad and Orbit (`ALLOWED_HOSTS`). Use the hostname from `gcloud run services describe team17-ENV --format='value(status.url)'`, without `https://`. |

## Deployments

| Nickname | Cloud Run service | Who uses it | How it deploys |
|---|---|---|---|
| **Launchpad** | `team17-dev` | The team, for development and our own test runs. | Automatically on every push to `main`, after tests pass (`ci.yml`). |
| **Orbit** | `team17-prod` | **The evaluation deployment.** Team 21 and the instructors test against it. Its URL (`https://` + `PROD_HOST`) is the one to publish in the shared pod file. | Manually only: Actions → **Launch to Orbit** → Run workflow on `main` → type `ORBIT` (`orbit.yml`). Other branches are refused. |

The current URLs are in the [README](../README.md#deployments). If a hostname ever
changes, update the repository variable and the README together.

The two deployments share nothing at runtime: separate Cloud Run services, Neon
projects, secrets, runtime service accounts, and image packages. Data written to
Launchpad never shows up on Orbit.

## API tokens

Every request except `GET /health` needs `Authorization: Bearer <token>`. Each client
has its own token, so one can be rotated or revoked without affecting the others, and
the access log shows which client made each request.

- The service accepts every environment variable named `API_TOKEN_<NAME>`. A request is
  authorized if its token matches any of them. The check uses `hmac.compare_digest`
  and compares against every token. Empty values are ignored. If no token is set, every
  request except `GET /health` gets 401.
- The client name is `<NAME>` in lowercase (`API_TOKEN_TEAM21` is `team21`). The
  middleware stores it as `request.client_name`. Gunicorn's access log writes it where
  the combined log format has the user field (`gunicorn.conf.py`), and writes `-` when no
  token matched. Tokens and request bodies are never logged.

  ```
  169.254.1.1 - team21 [05/Oct/2026:19:27:49 +0000] "GET /test/clock HTTP/1.1" 200 31 "-" "python-requests/2.32.3"
  ```

- `API_TOKEN` still works, as client `default`, so older local `.env` files keep
  working. `API_TOKEN_DEFAULT` takes precedence over it. Deploys don't set it.

The deploy maps each variable to a Secret Manager secret, in the "Resolve allowed host
and token secrets" step of `.github/workflows/deploy.yml`:

| Deployment | Variable | Secret | Client |
|---|---|---|---|
| Orbit (`team17-prod`) | `API_TOKEN_TEAM17` | `prod-api-token-team17` | Team 17 |
| | `API_TOKEN_TEAM21` | `prod-api-token-team21` | Team 21 |
| | `API_TOKEN_STAFF` | `prod-api-token-staff` | Instructors |
| Launchpad (`team17-dev`) | `API_TOKEN_TEAM17` | `dev-api-token` | Team 17 |

To read a token: `gcloud secrets versions access latest --secret=SECRET`.

### Rotating a token

Rotate a client's token if it leaks or someone who had it leaves. Other clients are
not affected. Existing instances keep cached tokens; new instances read `latest` at
startup, so a cold start can change the accepted token before redeployment. Different
instances may temporarily accept different versions. Tell the client before starting
and coordinate the handoff without an active deployed-tester run.

```bash
SECRET=prod-api-token-team21    # the client's secret, from the table above

# 1. Add a new version. printf adds no trailing newline (the service strips one anyway).
printf '%s' "$(openssl rand -hex 32)" | gcloud secrets versions add "$SECRET" --data-file=-

# 2. Note the previous version's number, to destroy in step 5.
gcloud secrets versions list "$SECRET"
```

3. **Redeploy** a replacement revision that reads the new version: **Launch to Orbit** for a
   `prod-` secret, or re-run the latest CI run on `main` for `dev-api-token`. If traffic
   is pinned (see [Rolling back](#rolling-back)), the new revision gets no traffic. The
   pinned revision picks up the new token only as its instances restart. Follow the
   [operations guide's pinned-traffic procedure](operations.md#rotate-an-api-token):
   fix or revert on `main`, validate on Launchpad and, for Orbit, have Quincy launch
   that code there. Move traffic to the verified ready revision. Only Quincy launches Orbit,
   including recovery and rotation; agents never launch it. Do not unpin to an unfixed
   latest revision or treat the old revision's `/health` result as a new-revision check.
4. **Send the client the new token** privately, never in an issue, PR, or shared
   channel: `gcloud secrets versions access latest --secret="$SECRET"`.
5. **Verify traffic and both tokens before retiring the old version.** Confirm traffic
   has finished moving to the verified replacement, the new token works and the old
   token receives 401, following the operations guide. Set `HOST` from `PROD_HOST` or
   `DEV_HOST`, and capture `NEW_TOKEN` privately before the check below. Only after all
   checks pass, retire the old version:

   ```bash
   NEW_TOKEN=$(gcloud secrets versions access latest --secret="$SECRET")
   curl -fsS -H "Authorization: Bearer $NEW_TOKEN" "https://$HOST/test/clock"
   gcloud secrets versions destroy OLD_VERSION --secret="$SECRET"
   ```

   Disabling or destroying a secret version does not invalidate values already cached
   in running instances.

   Destroy only the old version. If a mapped secret has no version the service can
   read, new instances fail to start. Destroy rather than disable: Secret Manager bills
   disabled versions the same as enabled ones (only 6 active versions are free per
   billing account), and a destroyed version can't come back. Disable first and destroy
   a day later if you want a way back.

### Adding or removing a client

To add a client, create its secret, let the runtime service account read it, and map
it in `deploy.yml`:

```bash
printf '%s' "$(openssl rand -hex 32)" | gcloud secrets create prod-api-token-NAME \
  --replication-policy=automatic --data-file=-
gcloud secrets add-iam-policy-binding prod-api-token-NAME \
  --member="serviceAccount:prod-runtime@$PROJECT_ID.iam.gserviceaccount.com" \
  --role=roles/secretmanager.secretAccessor
```

Then add `API_TOKEN_NAME=prod-api-token-NAME:latest` to the environment's
`TOKEN_SECRETS` in `deploy.yml`, merge, and deploy. Create the secret first: the
deploy fails if a mapped secret is missing or unreadable (see
[How deploys work](#how-deploys-work), step 6). To remove a client, delete its mapping
and deploy. Its token stops working on that deploy.

## How deploys work

Both environments go through the same steps: `test.yml`, then the reusable
`.github/workflows/deploy.yml`.

1. **Test.** Ruff lint and format check, `makemigrations --check`, `manage.py check`,
   and `pytest` against a Postgres 18 service container.
2. **Resolve the allowed host and token secrets.** Picks `DEV_HOST` or `PROD_HOST`, and
   the environment's API token secrets (see [API tokens](#api-tokens)). If the host
   variable is empty, the deploy stops here, before anything is built.
3. **Authenticate** to Google Cloud through Workload Identity Federation.
4. **Build and push** the image as `cra-service-ENV:<commit SHA>`.
5. **Migrate.** Points the Cloud Run job `team17-ENV-migrate` at the new image and runs
   `python manage.py migrate --noinput` with `--wait` (no retries, 5 minute timeout).
   If it fails, the deploy stops and the running service is untouched.
6. **Deploy** a new revision of `team17-ENV` with the new image, secrets, and
   `DJANGO_DEBUG=false,ALLOWED_HOSTS=<host>`. `--set-secrets` replaces the service's
   whole secret list, so a token mapping removed from `deploy.yml` stops working on this
   deploy. If a mapped secret doesn't exist or the runtime service account can't read
   it, this step fails (after migrations) and the running revision keeps serving. The
   new revision takes
   100% of traffic as soon as it is ready, unless traffic is pinned (see
   [Rolling back](#rolling-back)).
7. **Smoke test.** `GET /health` on the service URL, up to 10 tries 5 seconds apart. The
   URL Cloud Run reports is the same hostname as `DEV_HOST`/`PROD_HOST`, so a wrong host
   variable fails here with a 400. This step runs after traffic has moved, so if it
   fails, the broken revision is already serving. Roll back.

Only one deploy per environment runs at a time, and a running deploy is never
cancelled. GitHub keeps at most one waiting run per environment, so a newer run
replaces an older one that is still waiting.

### Migrations

- Migrations never run at container startup. They run only in the migrate job, before
  the new revision is deployed.
- For a short window, the **old** revision serves requests against the **new** schema.
  Every migration therefore has to work with the code from the previous release: add
  tables and nullable columns first, and drop or rename only in a later release.
- Django applies each migration in its own transaction on Postgres. If one fails, that
  migration is rolled back, but earlier ones from the same run stay applied.
- To see what happened in a migrate run:
  `gcloud run jobs executions list --job team17-ENV-migrate --region us-central1`,
  then open the execution's logs in the Cloud Console.

## Rolling back

Cloud Run keeps every revision. Rolling back means sending all traffic to an earlier
one. It takes seconds and doesn't rebuild anything.

```bash
SERVICE=team17-prod          # or team17-dev
REGION=us-central1

# 1. Find the last good revision (newest first).
gcloud run revisions list --service "$SERVICE" --region "$REGION"

# 2. Send all traffic to it.
gcloud run services update-traffic "$SERVICE" --region "$REGION" \
  --to-revisions REVISION_NAME=100

# 3. Confirm. Use PROD_HOST or DEV_HOST from the repository variables.
curl -fsS "https://$HOST/health"
```

Before you rely on a rollback, check the following.

- **Traffic stays pinned.** After step 2, new deploys still create revisions, but those
  revisions get **no traffic**. The deploy's smoke test still passes because it reaches
  the pinned old revision. Once the fix is merged and deployed, run:

  ```bash
  gcloud run services update-traffic "$SERVICE" --region "$REGION" --to-latest
  ```

  Don't run this before the fix is deployed: until then, the latest revision is the
  broken one.
- **The database is not rolled back.** The old revision runs against the current schema.
  Confirm the target schema remains compatible before reversing anything. The migrate
  job's image may have changed since the failed release; verify that it contains the
  migrations being reversed and their dependencies. Follow the
  [operations guide's app-specific plan and rollback](operations.md#roll-back), choosing
  `core`, `console` or `tester` and a target migration, and reviewing dependent apps
  before execution. Reversing a migration that dropped data does not bring the data back.
- **Old images expire.** The cleanup policy keeps only the 2 most recent images per
  environment, so the previous deploy is normally still available. For anything older,
  check that the revision's image still exists before relying on it:

  ```bash
  IMAGE=$(gcloud run revisions describe REVISION_NAME --region "$REGION" \
    --format='value(spec.containers[0].image)')
  gcloud artifacts docker images describe "$IMAGE"
  ```

- **A revert keeps `main` and Orbit in sync.** For a lasting fix, revert the bad commit
  on `main`. Launchpad redeploys automatically. Then launch to Orbit and run
  `--to-latest` if traffic was pinned. For Orbit, the usual sequence is: pin traffic
  first (fast), then revert, redeploy, and unpin.

## Deployed tester

Our tester runs inside the service at `/tester/test/*` (the course's cross-team testing
interface), as a pytest subprocess that sees only the target's token. Its OpenAPI
description is [`docs/interface/tester.yaml`](interface/tester.yaml).

- **Allowed targets:** this service itself, plus the hosts in `TESTER_ALLOWED_HOSTS`
  (default in `cra_service/settings.py`: Team 21's old and new hosts). Hosts match
  exactly; anything else gets 400, so the tester can't send requests or tokens elsewhere.
- **Tokens for other teams:** the `tester-target-tokens` secret, a JSON object mapping a
  target hostname to the bearer token that team issued us. When a team moves to a new
  host, add a key for it (same token if theirs didn't change) in a new secret version,
  then destroy the old version. Running services read it when an instance starts.
- **Time limits:** a run happens inside one HTTP request. The suite gets 1,680 s
  (`tester/runner.py`), inside Cloud Run's and gunicorn's 1,800 s request timeouts. A full
  run took about 12 minutes on Launchpad on 2026-11-01. A run holds one of the two
  gunicorn workers for its whole length; a second run is refused (run rules below). A caller whose
  connection drops (some networks cut a connection that's been silent for minutes) can
  still fetch the report with `GET /tester/test/report?session_id=...` once the run ends.
  Seen on 2026-11-01: during a deployed-tester run against Orbit, the caller's connection
  dropped at 540 s, the run finished at 655 s (222 of 222), and the report was fetched
  afterwards.
- **Run rules** (`tester/sessions.py`): one run at a time across both workers. While a
  session is running, a run for another session and a new setup get 409; the check and
  the claim happen under a table lock (`LOCK TABLE ... IN EXCLUSIVE MODE`) in one short
  transaction. The running worker refreshes the session's `heartbeat_at` every 30 s and
  saves the planned tests and the outcomes recorded so far. A session with no heartbeat
  for 3 minutes, or running longer than the suite limit plus 5 minutes, was cut off by a
  restart: the next setup, run, or report request stores its report (recorded outcomes
  kept, the running test `error`, the rest `skip`) and frees the slot. Heartbeats use the
  database's time, not `core.clock`, because the suite fixes that clock when it targets
  this service. After each run (also after an abort) the tester calls the target's
  `DELETE /test/clock` and then `POST /test/reset`, best effort, before freeing the slot;
  a failure is logged as `target cleanup incomplete` and doesn't change the report.
  If a heartbeat finds the session already recovered (no beat got through for 3
  minutes), it stops the suite, and the run stores nothing and doesn't clean up. After
  the suite, the run opens a fresh database connection, since the old one may have been
  dropped during the run.
- **Time budget of one run request** (gunicorn and Cloud Run stop it at 1,800 s): listing
  the tests up to 60 s, the suite up to 1,680 s, the coverage read up to 30 s, cleanup up
  to 2 x 10 s, and stopping the heartbeat up to 10 s. Two rare extras can push past 1,800 s:
  recovering a cut-off session with no saved test list (one left over from before
  heartbeats, or one cut off in its first seconds) lists the tests again, up to 60 s, at
  the start of the request that finds it (setup, run or report); and a tester crash lists
  them again for its report, up to 60 s. Recovery otherwise uses the saved list and
  doesn't run pytest. A request stopped at 1,800 s leaves its session running; it is
  recovered 3 minutes later.
- **Deploys and runs:** don't deploy Launchpad (merge to `main`) or launch Orbit while a
  deployed-tester run is going. The new revision replaces the instance and cuts the run
  off. A run started on a revision from before heartbeats (before PR #112) has no
  heartbeat and is taken for cut off as soon as the new revision sees it.

## Console accounts

The console at `/console/` signs people in with Django's built-in accounts and sessions,
not the API token. Each person gets their own account in each environment's database
(Launchpad and Orbit have separate databases), created with `python manage.py createsuperuser` (or
`User.objects.create_user` in `python manage.py shell`) run with that environment's
`DATABASE_URL`. The signed-in username becomes
`X-Actor` in the audit log. Sessions last 12 hours, and the session and CSRF cookies are
only sent to `/console/`.

**Sign-in lockout** (`console/lockout.py`, PR #109): five failed sign-ins for one username
within 15 minutes lock that username for 15 minutes from the fifth failure, whether or not
the account exists. Timing uses real time, never the test clock. The lock ends by itself;
`POST /test/reset` doesn't clear it. To clear it early, run this with that environment's
`DATABASE_URL`:

```bash
python manage.py shell -c "from console.lockout import username_key; \
from console.models import SignInFailure; \
SignInFailure.objects.filter(username=username_key('USERNAME')).delete()"
```

## Container images

Every deploy pushes one image to Artifact Registry (`team17`, packages `cra-service-dev`
and `cra-service-prod`), tagged with its commit. Each push is an index plus two parts (the
platform image and a build attestation) that show up as untagged entries. The cleanup
policy in `deploy/cleanup.json` keeps the 2 newest images per package and deletes the rest
once they're 7 days old, so storage stays small without manual work. If you ever prune by
hand, delete the tagged index and its two parts together, and never the parts of an image
you keep (the running revisions use them). The reported repository size updates slowly
and counts layers shared between images once.

## End of the course

When the project is over and grading no longer needs the services (ask the course staff
first), delete the billable resources so nothing keeps charging: all Secret Manager
secrets (deleting a secret removes its versions), the `team17` Artifact Registry repository,
the Cloud Run services `team17-dev` and `team17-prod` and their migrate jobs, and the Neon
project (billed separately by Neon). Then check Billing → Reports for anything left.

## Cost controls

| Control | Setting |
|---|---|
| **Max 1 instance** | `--max-instances 1` on both services, so Cloud Run never scales out. |
| **Scale to zero** | `--min-instances 0` and `--cpu-throttling`: no instance runs while idle, and CPU is billed only while a request is in flight. |
| **$10 Cloud Run spend cap** | A Cloud Billing spend cap budget of $10 per month on Cloud Run (confirmed by Quincy, 2026-12-10). Once enforced, new Cloud Run usage pauses for the rest of the month (requests already running finish); it lifts on the 1st or by hand, and enforcement isn't instant, so a small overage is billed. It doesn't cover Secret Manager, Artifact Registry or Neon. See the [operations recovery procedure](operations.md#lift-the-spend-cap). |
| **$1 alert budget** | A budget alert fires at $1 of spend, long before the cap. |
| **5xx email alert** | Cloud Monitoring policies "Team 17: server errors on team17-prod" and "... on team17-dev" email the platform owner when a service returns any 5xx in a 5-minute window (`run.googleapis.com/request_count`, `response_code_class="5xx"`); the incident closes after 30 minutes without server errors. Created and updated by `scripts/create_5xx_alert.sh EMAIL` (PR #118); rerunning it updates the policies in place. Read the error in Cloud Logging with `severity>=ERROR` for that service. |
| **Image cleanup** | Artifact Registry policy (`deploy/cleanup.json`): keep the 2 newest images per environment, delete the rest once they're 7 days old. See [Container images](#container-images). |
| **Neon Free plan** | Each environment's Neon project is on the Free plan (confirmed by Quincy, 2026-12-10): 1 GB of storage, 100 CU-hours and 5 GB of egress per project per month, and the compute suspends after 5 minutes idle (can't be turned off). Running out of CU-hours or egress suspends the database until next month. |
| **Neon stays asleep** | `GET /health` and the deploy smoke test never touch the database, so health checks don't keep Neon's compute running. |

## Known limitations

- **Cold start.** With min instances 0, the first request after a period of idle takes
  a few seconds while Cloud Run starts an instance. The first database query after idle
  can add more time if Neon's compute has also suspended.
- **Single instance, shared state.** Each deployment is one instance and one database,
  and every client shares it: the same tickets, the same fixed clock, the same reset.
  - Run test suites **serially**, one at a time per deployment. Before running against
    Orbit, coordinate with Team 21 and the instructors.
  - `POST /test/reset` clears **everything**: every ticket, report, and audit entry, for
    every client. It does **not** release a fixed clock. Call `DELETE /test/clock` for
    real time.
  - Throughput is low: 2 gunicorn workers on one instance handle 2 requests at a time,
    and the rest wait in a queue. Any request that takes longer than 30 minutes times
    out. A deployed-tester run holds one worker for its whole length (up to about 28
    minutes); the tester refuses a second run while one is going.
- **`/health` doesn't check the database.** A 200 means the container is up and Django
  loaded. It doesn't mean Neon is reachable or migrations are applied. The deploy smoke
  test has the same limit.
- **Cost controls can interrupt Orbit.** Confirm which control is enforced before
  recovery. Google's built-in spend-cap budgets resume paused usage next budget period
  or after manual lifting; custom shutdown automation can differ. Live settings are
  not captured here; Quincy checks them using the
  [operations guide](operations.md#lift-the-spend-cap).
- **One hostname per service.** Django accepts only the hostname in `DEV_HOST`/
  `PROD_HOST`. Cloud Run also gives each service a second URL of the form
  `https://team17-ENV-<project number>.us-central1.run.app`. That URL reaches the same
  service but gets a 400. Share only the `status.url` hostname. A new hostname (a custom
  domain, a recreated service) needs the repository variable updated and a redeploy.
- **Open interpretations of `openapi.yaml`.** Where the contract is silent or ambiguous,
  the service behaves as follows:

  | Question | What the service does |
  |---|---|
  | Does reset release a fixed clock? | No. Reset deletes tickets, reports, and audit entries only. |
  | Where does 405 fit in the error precedence? | After 401. With a valid token, a wrong method returns 405 even for an unknown ticket ID (`PUT /tickets/{unknown}/audit` → 405, not 404). |
  | Does 413 apply to routes without a request body? | Yes, in Django, to every request, including `/close`, `/test/reset`, and `GET /health`. When deployed, a `GET` with any body never reaches Django: Google's front end rejects it (HTTP/2: stream reset; HTTP/1.1: Google's HTML 400). Checked on Launchpad 2026-10-18. |
  | Which requests are public? | Only `GET /health`, read literally. `HEAD /health`, `/docs`, `/openapi.json`, and `/admin/` all need the token, so `HEAD`-based uptime checks get 401. |
  | Path parameter that fails validation? | 404, matching "unknown types return 404". |
  | Whitespace-only `X-Actor`? | Treated as empty (400). The value is stripped. |
  | Timestamp edge cases? | Lowercase `t`/`z` and `-00:00` are accepted. A space separator, the leap second `:60`, and values that overflow when converted to UTC return 400. Fractional seconds are truncated, never rounded. |
  | How is `errors[].field` written? | A dotted path with `[n]` for list items (`product.affected_versions[1]`). Whole-body and JSON errors use `body`, the header uses `X-Actor`, and query errors use the parameter name. |
  | Body sent to a route that defines none? | Ignored, not rejected. |
  | Chunked body with no `Content-Length`? | Deployed: accepted. A chunked HTTP/1.1 body and a streamed HTTP/2 body both returned 201 on Launchpad (2026-10-18). Talking to Django directly (local `runserver`), it's treated as absent (400 `required`) and not checked against the 413 limit. |
  | Which server URL? | The `servers` entries in `openapi.yaml` are placeholders. The real Orbit URL is `https://` + `PROD_HOST`, and it belongs in the shared pod file. |
