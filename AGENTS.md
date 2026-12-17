# AGENTS.md — Bindery

Instructions for coding agents working in this repository. `README.md` is for humans; this file is
the working contract. Where this file and Foreman disagree, Foreman wins (see "Planning record").

## What this is

Self-hosted document archive. It OCRs and indexes at the **page** level, decomposes bundled PDFs into
their real constituent documents without modifying originals, and classifies with Claude against a
taxonomy it already knows. Answers questions with citations.

- **Success criterion:** find the DD-214 in under 10 seconds.
- **Kill criterion:** loss of trust in the automated filing.
- **Stack:** Python 3.13 · FastAPI · SQLAlchemy 2.0 (async) · Alembic · PostgreSQL 16 (`pg_trgm`,
  `pgvector`) · OCRmyPDF 17 + Tesseract 5 · React 19 + Vite + Tailwind v4 (dark-first) · Docker
  Compose · Cloudflare Tunnel (Access removed 2026-08-30, ADR-008) · Claude Opus 5 behind an
  `AIProvider` adapter.
- **No Redis.** The job queue is Postgres `SELECT … FOR UPDATE SKIP LOCKED`; the `job` table is the
  observability surface.
- **Pipeline (design):** `ingest → normalize (OCR) → page → segment → embed → classify → rules → file → mirror`.
  Every stage persists its output and is independently replayable, keyed on
  `(source_file_id, stage, prompt_version)` — re-classify without re-OCR, re-segment without
  re-ingest. Do not break this.
- **Pipeline (today):** `watched folder | upload → normalize → page → segment → embed → classify → rules`.
  `file` and `mirror` are deliberately absent from `STAGES` (`worker/stages/__init__.py`), so a job
  naming one dead-letters instead of silently succeeding. Filing happens at the end of `rules`.
- Public repository, Apache-2.0 (ADR-014). The archive it serves is private; the code is not.

## Planning record

- Foreman project **`BND`** is the source of truth for requirements, phases, tasks, ADRs, risks,
  findings, glossary, UX flows, test strategy (ADR-009). Cite by human ID (`BND-REQ-058`,
  `BND-ADR-014`, `BND-T-23.5`). Read the project's brief before starting work.
- Which phases are built lives in Foreman only; do not copy phase lists or counts into this repo —
  every copy has gone stale.
- The Obsidian vault (`D3 Cloud Vault/Bindery/…`, still referenced in some comments) is a read-only
  archive of the state before the 2026-09-20 cutover. Nothing in it is current.

## Setup

Prerequisites: Docker with Compose v2, `make`. Node 22 and npm only for host-side web work (CI and
`infra/Dockerfile.web` use Node 22; there is no `.nvmrc`). Python 3.13 only if running CI's lint
steps on the host.

1. `cp .env.example .env` — fill in secrets (ask the user; see Environment) and set `HOST_DATA_ROOT`.
2. `make build`
3. `make up`
4. `make migrate` — migrations are explicit, never on container boot.
5. `make seed-forms` — loads the known-form registry from `api/forms/seed/*.yaml`.
6. Claim the install: `docker compose --env-file .env -f infra/docker-compose.yml logs api | grep 'bindery setup'`
   gives the setup code (one use, expires in a day; reprint with
   `docker compose --env-file .env -f infra/docker-compose.yml exec api python -m api.cli setup-code`).
   The browser walks Claim → Secure (TOTP) → recovery codes → administrator. Scripted accounts
   instead: `make create-user email=… library=… [owner=1]`.

**Verify:**

```bash
make ps     # every service up; no row may show a host->container port mapping (REQ-104)
make test   # full suite against the throwaway bindery_test database
```

**Reaching the app locally.** There is no host port by invariant, so `http://localhost:8080` reaches
nothing. `make tunnel` adds Cloudflare ingress (needs `CLOUDFLARE_TUNNEL_TOKEN`). Without a tunnel,
the sanctioned way in is a socat sidecar plus the Vite dev server on the host (`node_modules` is
built for the host platform, hence the overridable proxy target in `web/vite.config.ts`):

```bash
docker run -d --name bindery-apiproxy --network infra_default \
  -p 127.0.0.1:8000:8000 alpine/socat \
  tcp-listen:8000,fork,reuseaddr tcp-connect:api:8000
cd web && BINDERY_API=http://127.0.0.1:8000 npm run dev
```

## Environment

Names only. `.env` lives at the repo root and is gitignored; `.env.example` is the template.
`api/config.py` (pydantic-settings) reads them. **Never invent a value for a secret — ask the user.**

| Variable | Req. | Purpose / source |
|---|---|---|
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | yes | Postgres container; compose builds the test DB URL as `${POSTGRES_DB}_test`. Password: ask the user |
| `DATABASE_URL` | yes | asyncpg URL; the api refuses to start if it still contains `change-me` |
| `JWT_SECRET` | yes | Signs every session and derives the key protecting stored AWS/Anthropic credentials (`api/settings_store.py`). Api refuses to start on the placeholder or <16 chars. Ask the user (`openssl rand -base64 48`) |
| `JWT_ACCESS_TTL_MINUTES`, `JWT_REFRESH_TTL_DAYS` | no | Browser session lifetimes. Native access tokens are capped at 15 min in code (`NATIVE_ACCESS_TTL_MINUTES` in `api/auth/tokens.py`, a constant, not an env var) |
| `COOKIE_SECURE` | no | `false` only for plain-HTTP local work; production is always behind TLS |
| `HOST_DATA_ROOT` | yes | Host path bind-mounted at `/data` (compose only; relative paths resolve from `infra/`) |
| `DATA_ROOT`, `INBOX_ROOT` | no | In-container paths (`/data`, `/data/inbox`); do not change |
| `WORKER_CONCURRENCY`, `OCR_LANGUAGES`, `OCR_DESKEW`, `OCR_CLEAN` | no | Pipeline tuning |
| `ANTHROPIC_API_KEY` | no | Empty = classification defers; retrieval still works (designed, REQ-055). Ask the user; never commit |
| `BINDERY_MODEL`, `BINDERY_PROMPT_VERSION` | no | Model (closed set in `api/models.py`) and prompt version; both overridable in Settings |
| `NOTIFY_WEBHOOK_URL` | no | Push endpoint (ntfy, Pushover, Gotify, Slack hook). Empty = notifications off, a supported state |
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `OFFSITE_BUCKET`, `OFFSITE_REGION`, `OFFSITE_KMS_KEY_ID` | no | Offsite replication (ADR-010). Settings is the source of truth; env is the fallback. Ask the user |
| `OIDC_ISSUER`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`, `SSO_MODE`, `OIDC_REDIRECT_URI` | no | Sign in with D3 Auth. `SSO_MODE` defaults `off`; Settings is the source of truth. Redirect URI derives from the request when unset |
| `RELAY_ALLOW_LOOPBACK_HTTP` | no | CI's mock push relay only; production relays are always https |
| `CLOUDFLARE_TUNNEL_TOKEN` | tunnel | Token-mode tunnel (`tunnel` profile only). Ask the user |
| `BINDERY_HOSTNAME` | tunnel | Public hostname behind the tunnel |
| `BINDERY_EMAIL`, `BINDERY_PASSWORD`, `BINDERY_URL` | e2e / screenshots | Account the Playwright and screenshot services sign in as; `BINDERY_PASSWORD` must be in `.env` or the environment for `make screenshots` |
| `BINDERY_BACKUP_ROOT` | no | Backup destination; defaults to `<DATA_ROOT>/backups` |
| `WORKER_HEARTBEAT_PATH` | no | Worker heartbeat file; defaults to `/tmp/bindery-worker.heartbeat` (the compose healthcheck reads that path) |
| `BINDERY_API` | host dev | Vite dev-server proxy target (`web/vite.config.ts`) |
| `OCR_REPORT_DIR` | CI | Where the OCR accuracy test writes its Markdown report |
| `BINDERY_COMMIT`, `BINDERY_BUILT_AT`, `BINDERY_REF` | build | Image build args, reported by `/api/version`; set by CI |

`BINDERY_USE_BATCH_FOR_BACKLOG` is in `.env.example` but nothing in `api/`, `worker/` or `scripts/`
reads it (unverified whether it is planned or dead).

## Commands

The compose file lives in `infra/`, so every raw invocation needs `--env-file .env`; the Makefile
exists only to carry that flag. Use it. `make help` lists every target from its `##` comments.

| Task | Command |
|---|---|
| Start / stop | `make up` / `make down` (`make tunnel` adds ingress) |
| Migrate | `make migrate`; new migration: `make revision m="add foo"` |
| Unit tests | `make test` (CI: `python -m pytest` on the host, `-m 'not live_api and not slow'` by default) |
| One test file | `docker compose --env-file .env -f infra/docker-compose.yml --profile test run --rm test python -m pytest tests/test_permission_boundary.py` |
| Slow / OCR suites | `make test-pipeline`; CI runs `test-worker python -m pytest -m slow` |
| OCR accuracy | `make ocr-report` |
| e2e | `make e2e` (needs `make up`; Playwright in the `e2e` service) |
| Python lint | `ruff check api worker tests` (CI lint step; ruff is in the `dev` extra) |
| Typecheck | `make typecheck` (= `python scripts/typecheck.py`); refresh: `python scripts/typecheck.py --update` inside the `test` service |
| API contract | `make contract` (= `python scripts/check_api_contract.py`) |
| Web lint + types | `make lint-web` (= `npm run lint && npm run typecheck` in `web/`) |
| Web unit tests | `cd web && npm test` (vitest) |
| Web build | `cd web && npm run build` (`tsc -b && vite build`) |
| Docs screenshots | `make screenshots` (needs `make up`) |
| Lock deps | `make lock` — run whenever `pyproject.toml` changes, same commit, read the diff |
| Ops | `make backup`, `make drill b=<dir>`, `make drill-offsite`, `make integrity`, `make export`, `make mirror`, `make lifecycle-check`, `make enqueue-stage stage=…`, `make reread-text [dry=1] [file=<id>]`, `make reprocess prompt=v1`, `make psql`, `make shell`, `make logs` |

Tests run **inside the stack**, not on the host: no published ports, so the database is unreachable
from outside. `make test` uses the `dev` target of `Dockerfile.api` and a separate `bindery_test`
database. `make typecheck` / `make contract` run in the `test` service with `--no-deps`.

## Definition of done

Mirror `.github/workflows/build.yml`. A change is done when all of these pass:

Gates run in series, cheapest first: a lint error should not cost a full e2e run. Anything cheap
and database-free belongs in `lint`, not a later gate.

1. **lint** — `ruff check api worker tests`; `python scripts/check_api_contract.py`;
   `python scripts/typecheck.py`; `pip-audit --strict --no-deps -r requirements.lock`; `npm audit
   --audit-level=high` (warns, does not fail, only when the registry is unreachable); `npm run lint`
   (eslint `--max-warnings 0` + `d3-check-usage src`); `npm run typecheck` (app + e2e specs);
   `npm test` (vitest).
2. **unit** — `python -m pytest` against a pgvector Postgres.
3. **integration** — `pytest -m slow` in the **worker** image, where the OCR toolchain lives; the
   synthetic OCR figure goes on the job summary.
4. **e2e** — real compose stack: build, migrate explicitly, `seed-forms`, seed, Playwright, then a
   backup and the restore drill (plus a negative drill that must fail).
5. **conformance** — the D3 App contract suite, when **contract-suite** (the fetch probe) can pull
   it; otherwise skipped, never green.
6. **images** — `main` only, after e2e.

Also: a new screen needs a guide and screenshot (`tests/test_docs.py`); a new GET route under `/api`
needs a leak-suite entry; a migration needs the right `Shipyard-Migration:` trailer; a
`pyproject.toml` change needs `make lock` in the same commit.

## Layout

```
api/        FastAPI app — REST, auth, storage, search, blobs. Also everything BOTH processes need
            (config, models, session, queue, blob store, ingest), because both images carry it.
worker/     Pipeline entrypoint (runner.py), stages/, ingest adapters, ai/prompts/ (versioned)
web/        React 19 + Vite; src/api.ts (wire client), src/features/, e2e/ (Playwright)
web/public/help/guides.json   in-app documentation, gated by tests/test_docs.py
alembic/versions/             migrations (NNNN_name.py)
infra/      docker-compose.yml (+ .staging.yml), Dockerfile.{api,worker,web}, nginx.conf,
            zimaos/ (CasaOS manifest, backup cron), aws/ (bucket + lifecycle policy), bindery.d3auth.json
tests/      unit, integration, leak suite, synthetic corpus; tests/corpus/ = harness only
scripts/    typecheck + contract gates, restore drill, screenshot capture, demo seeding, shipyard labels
docs/       operator runbooks: zimaos-deploy, backup-and-restore, offsite-replication, access-setup
```

Do not hand-edit:
- `requirements.lock` — regenerate with `make lock` (reads a built image; never resolves from PyPI).
- `scripts/mypy-baseline.json` — `python scripts/typecheck.py --update`, then read the diff.
- Documentation screenshots and their manifest — `make screenshots`.
- Image labels `dev.d3cloud.shipyard.schema` / `.migration` — computed by `scripts/shipyard-labels.sh`.
- `tests/corpus/*` — real records, never committed (see Rules).

## Rules — never do

- **Never modify an original.** Content-addressed, immutable, write-once. Exports are derivative.
- **Never add an unattended destructive code path** (REQ-090). Revoke or tombstone instead. If
  `tests/test_no_destructive_paths.py` fails, fix the code; never loosen its pattern list.
- **Never add a `ports:` key** to any compose file or `infra/zimaos/bindery.zimaos.yaml` (REQ-104).
  Ingress is the Cloudflare Tunnel only.
- **Never run migrations on container boot** (invariant 10, REQ-114).
- **Never deploy by hand.** Production deploys through **Shipyard**, never SSH: no `sed` on a compose
  file, no `docker compose pull/up` on the host. Hand deploys are drift and Shipyard refuses the next
  deploy until resolved. Deploys are a person's (or an approved agent's) choice of commit — never
  deploy without the user asking.
- **Never commit anything under `tests/corpus/`** except the harness (`*.py`, `README.md`). It holds
  real personal records (a DD-214, VA medical records, financial statements). If you are typing
  `git add -f` there, stop. Never commit a document, screenshot or log excerpt from the real archive.
- **Never commit secrets** — `.env`, `.env.*`, `/.deploy/` (filled manifests), `*.pem`,
  `infra/cloudflared/*.json` are gitignored for that reason. Never paste a Shipyard token into the repo.
- **Never make a live Claude API call in the default test run.** Tests use recorded responses; the
  `live_api` marker is excluded by default.
- **Never construct an Anthropic client outside `api/ai_client.py`** (`tests/test_one_ai_adapter.py`).
- **Never import `worker/` from `api/`** (`tests/test_layering.py`).
- **Never let the gate read the model's confidence**, and never put a clock, randomness or DB read
  inside `decide()`.
- **Never add a polling timer to a screen** — use `useLiveQuery`.
- **Never "simplify" a workflow `uses:` back to a tag.** Every action is pinned to a 40-hex SHA with
  the version in a trailing comment; a test asserts it and Dependabot bumps them weekly.
- **Never use YAML merge keys in workflows.** Actions refuses the whole file with no line number.
- **Never reinstate Cloudflare Access** (ADR-008; it broke scoped API tokens, R-15).
- **Bindery must never delete an S3 object** (invariant 3, ADR-010).
- **Never pin an image to `:latest`** in compose or the ZimaOS manifest. `:main` is the deliberate
  deploy channel (moves only when this repo's pipeline publishes it); `:sha-<commit>` is rollback.

## Invariants (breaking one is a bug, not a tradeoff)

1. Originals are never modified.
2. A document is a page range over a source file — `(source_file_id, page_start, page_end)`. Bundles
   are sliced virtually; there is no separate segment table.
3. Nothing is ever automatically deleted. Two named exemptions carry out a person's own decision
   later — the vault sweep (ADR-012) and the purge ending a deleted account's grace period
   (BND-ADR-015) — and `tests/test_no_destructive_paths.py` holds each to its file and declared callers.
4. Library is the access boundary. Every document belongs to exactly one. Filtering happens at the
   repository layer, never at call sites.
5. Auto-file gating reads structural signals, not the model's self-reported confidence (known-form
   matches, `existing_ids`-only tags, pre-existing correspondents, labelled dates, rule hits).
6. Reused taxonomy resolves by ID and never passes through normalization or translation.
   `existing_ids` and `new_names` are separate response fields.
7. Retrieval never depends on the Claude API. A document ingested during an outage is OCR'd, paged
   and searchable — only classification defers.
8. Nothing fails silently. Every failed document surfaces somewhere a human will see it.
9. No published host ports. Since 2026-08-30 the tunnel is the *only* thing in front of the app, so
   Bindery's login page faces the open internet and `api/auth/throttle.py` is load-bearing.
10. Migrations are applied explicitly, never on container boot.

**Governing principle — auditable automation:** automate by default; make every automated decision
cheap to inspect and one click to reverse. For every feature touching AI output: provenance on every
AI-written field (prompt version, model, confidence, source snippet and page); append-only audit on
all mutations, human and machine; undo for every automated action, including un-filing and
un-segmenting; confidence surfaced in the UI, not only used at the gate.

## Conventions

- **Commits:** imperative sentence subject; task work is prefixed with the Foreman ID
  (`BND-T-23.5: …`), otherwise a scope like `docs:`, `ci:`, `test:`, `web:`. Body explains why.
  A commit that changes the schema carries a `Shipyard-Migration:` trailer (see Deployment); recent
  commits also write `Shipyard-Migration: none` explicitly. Branches are
  named for the task or scope (`bnd-t-23.7`, `ci/…`, `docs/…`, `ocr/…`, `fix/…`); work lands on
  `main` through PRs.
- **Adapter pattern** for every external service (AI, notifications, future cloud replication).
- **`api/ai_client.py` is the only place an Anthropic client is constructed**, and the only
  definition of what an API exception means. In `api/` so the pipeline stage and the request a
  person waits on share one swap point (ADR-003: sending OCR text of medical, identity and financial
  records off the network is an accepted trade, and the adapter is the reversal path).
- **Audit logging on all mutations** — ecosystem standard, and here the trust surface.
- **Prompt files are versioned** (`worker/ai/prompts/classify_v1.md`); the version is written to
  every classification row.
- **Permission scoping lives in `api/db/repository.py`**; no call site implements its own check.
- **Enum columns use `pg_enum()` from `api/db/base.py`**, which persists member *values*. Plain
  `sa.Enum(SomeEnum)` writes *names* and will not match the lowercase types the migrations create.
- **Layering:** `worker/` may import `api/`; `api/` must never import `worker/`.
- **Python style:** ruff, line length 100, rules `E F I B UP RUF` (B008 ignored for FastAPI
  `Depends()`); see `pyproject.toml`. Dependency versions live only in `requirements.lock`; every pip
  install passes `-c requirements.lock`. `pyproject.toml` lists packages, not versions, except the
  few whose observable behaviour the code parses (e.g. `ocrmypdf>=17.11.0,<18`, `anthropic` major).
- **Type checking is a ratchet, not strict.** `make typecheck` runs mypy over `api/` and `worker/`
  and compares against `scripts/mypy-baseline.json`; CI's lint job runs the same. A file may not
  *gain* an error. A run finding fewer says so loudly and passes — refresh the baseline then, or it
  keeps room for a regression. Not strict on purpose: `disallow_untyped_defs` across 30k lines of
  SQLAlchemy models yields a number nobody burns down, and a gate red on arrival gets switched off.
  The environment is part of the answer: baseline and gate run with base + `dev` groups and no
  `worker` extra (the compose `test` service and CI's lint runner); anywhere else the diff is the
  environment. Tighten a `[tool.mypy]` flag once the baseline reaches zero, not before. (History:
  CR-089 — mypy sat unused for eleven phases.)
- **The wire contract is checked, not trusted.** `api/schemas.py` and `web/src/api.ts` are two
  hand-written halves of the same JSON. `tsc --noEmit` proves the client agrees with itself;
  `make contract` proves every field the client reads exists on the server (CR-059: a renamed field
  once reached the Why panel as `undefined`). A new interface must pair with a model, be added to
  `ALIASES`, or be listed in `UNPAIRED` with a reason.
- **Test services bind-mount the source** (`api/`, `worker/`, `tests/`, `infra/`, `alembic/`,
  `scripts/`, `docs/`, `web/src`, `web/public`, `pyproject.toml`, `requirements.lock`, `README.md`,
  `Makefile`, `CLAUDE.md`, `.git`, `.github`; see `infra/docker-compose.yml`). Without the mounts the
  suite runs the source baked into the image and reports a stale green. Anything a test reads that is
  not mounted needs `make build` before `make test` sees a change.
- **Tests:** a new GET route under `/api` goes in `EVERY_READ_PATH` in
  `tests/test_permission_boundary.py`, or in `NOT_LIBRARY_SCOPED` with a reason. Tests that fail
  sign-ins on purpose send their own `CF-Connecting-IP`, or they throttle every later test.
  Markers: `slow` (OCR / large index) and `live_api` are excluded from the default run.
- **Documentation is part of the change.** `web/public/help/guides.json` is the user-facing docs;
  `tests/test_docs.py` fails the build on a screen without a guide, a guide for a removed screen, a
  missing screenshot, or a screenshot older than the code it shows (compared by commit, not pixels).
  Recapture with `make up` then `make screenshots`. Screenshots come only from
  `scripts/seed-demo.py`'s invented documents (the People cast is Mum, Dad and Sister) — never the
  real archive. Its PDFs are generated, not committed, and carry real selectable text.

## Design rules by area

### Classification
- The gate never reads model confidence; it is stored and displayed (REQ-065) but not an input to
  `decide()` (`worker/classify/gate.py`). Re-read R-02 before being tempted.
- Gate decisions are a pure function of stored signals; `gate.replay()` re-derives any past decision,
  which makes recalibration possible after the fact.
- `existing_ids` resolve by id only — no normalisation, no fuzzy match — and are re-validated against
  the document's library *after* the call. An unresolvable id zeroes the gate score.
- Taxonomy (`tag`, `correspondent`, `document_type`) belongs to exactly one library; the column is
  NOT NULL (migration 0032), and the leak suite asserts it at the database.
- Provenance is written in the same transaction as the values it justifies. A classification
  without evidence is a bug.
- Only ambiguous seams reach the model; heuristics settle the easy ones (R-06).
- Embeddings are local and lexical (ADR-007); `make enqueue-stage stage=embed` is cheap.

### Segmentation
- Segments are superseded, never deleted: live rows have `superseded_at IS NULL`. Undo (REQ-037) is a
  flag flip; the exclusion constraint is partial. Same pattern for `document_tag.removed_at`.
- A segmentation is a whole-file operation: submit the complete cover; retire old ranges before
  inserting new ones or the exclusion constraint rejects them.
- A cover must be gapless. The DB refuses overlaps; `api/segments.validate` refuses gaps.
- Heuristics propose, they do not decide. No confident boundary → one document spanning every page.
  The segment stage refuses to touch a file a human has already segmented.
- Known-form matching re-runs whenever boundaries move.

### Trust, export, resilience (Phase 6) — runbook `docs/backup-and-restore.md`
- Backup order: integrity check → `pg_dump` → copy blobs. `run_backup` refuses over a failing
  integrity check unless forced. Run `make integrity` before a backup, never after.
- The export (`api/export/archive_export.py`) must work with the stack stopped: semantic folder tree
  plus a self-contained `index.html` — no scripts, external assets or absolute paths (tested).
- The mirror is the one place that deletes files; safe because every entry is a hardlink to an
  immutable 0444 blob and the tree is regenerated from the DB. REQ-090 covers originals and records,
  not tidying a derived index.
- The restore drill is the deliverable: `make drill b=<dir>` restores into a throwaway container and
  searches for the DD-214. Run it after every schema migration.
- The worker audits the offsite bucket's lifecycle rules hourly (`_refresh_lifecycle_audit` in
  `worker/runner.py`, `offsite.check_lifecycle`). A rule that would delete `blobs/` or `vault/` is a
  critical alert; an unreadable configuration is a warning. It reports and never acts.
  `make lifecycle-check` is the same audit on demand (R-21, CR-099).
- Bundles never become one file per document — not in the export, not in the mirror.

### Household and libraries (Phase 7, ADR-005)
- `api/db/scope.py` is the boundary: `Depends(current_scope)` hands routes pre-filtered queries.
  `require_visible` / `require_write` return **404, not 403**, for an invisible library.
- `tests/test_permission_boundary.py` is the leak suite (three users, three libraries, a parametrised
  sweep over every read path). Its route-coverage guard enumerates the OpenAPI schema and asserts it
  examined a non-zero number of routes.
- A move is file-scoped and defers `fk_document_source_file_library` for its transaction
  (`api/moves.py`, migration 0009). Cross-library tags are revoked, never deleted, and named in the
  audit `before`.

### Ask, health, hardening (Phase 8)
- An uncited answer is discarded, not shown with a caveat (`api/ask.py`). Citations index into the
  exact blocks sent. Retrieval is Postgres, so `/api/ask` returns matching pages with no key.
- Question retrieval runs precise-then-broad: content words ANDed, then the four most selective ORed.
- The health panel separates queue depth, failures and stalls; the stall monitor runs in the worker.
- Notifications dedupe per alert code on a six-hour cooldown and clear on resolve; a failed webhook is
  logged and never propagates.
- API tokens are re-intersected with their creator's memberships on every request; only the hash is
  stored; the secret is shown once.
- Measured at 100K pages: search p95 15 ms (budget 300), palette p95 15 ms (budget 100), ask
  retrieval 41 ms. The `continuation sheet` case (~650–800 ms) is deliberately not gated.

### UI
- Page padding lives once in `Shell`'s `<main>`. Screens choose their own `mx-auto max-w-*` but never
  repeat the gutter.
- `repository.visible_jobs` reaches a job by *either* key (`source_file` or `document_id`); joining
  only through `source_file` hid every classification failure.
- Kit components carry no margin; space entry layouts from the parent grid.
- Real-time: **no polling timers.** Transport is Postgres `LISTEN`/`NOTIFY` (`api/events.py`,
  `api/routers/live.py`, `web/src/live/LiveProvider.tsx`). Publish in the same session as the
  mutation (`pg_notify` fires on commit, is discarded on rollback). Payloads are hints (topic +
  library); clients refetch. `useLiveQuery(topics, load)` is the only sanctioned client pattern —
  refetch on mount, on a hint, and only while pushes are unavailable on a slow fallback timer.

### AI review, models, diagnostics
- `api/reclassify.py`: adding documents first and a key later is the normal path, and re-running AI
  review must be reachable without a shell on the host. Keep **"never
  attempted"** (arrived before a key) and **"gave up"** (dead-lettered) reported separately.
  "Waiting" means `review_state == PENDING_CLASSIFICATION`, never merely "no classification row" — a
  document filed by rule or by hand is finished; re-running AI over it overwrites a person's work.
- `api/models.py` is the closed model set (Opus 5 / Sonnet 5 / Haiku 4.5): a typo'd id would dead-
  letter every classification hours later, and spend is costed at the rates of the model that ran.
  An unrecognised model is costed at the top rate.
- `api/eventlog.py` is a `logging.Handler` persisting every log line to `event_log`. `emit` never
  raises or blocks (bounded queue; overflow is counted and reported through the log). The drain owns
  its session so a log row never rolls back with the failure it describes. `eventlog.bind()` tags
  lines with job, file, stage and library. Log level matches the *outcome* (retryable = warning,
  dead-letter = error). Not pruned.

### OCR, rescan, replay
- ocrmypdf skips vector-content pages and exits 0; `normalize` re-runs with `--force-ocr` when the
  extracted word count is zero.
- Stage cascades use `requeue_stage`, never `enqueue` (`enqueue` is idempotent and will not disturb an
  existing job — fatal for a replay).
- `GET /api/files/{id}/text` is the raw extraction, verbatim.
- OCR uses `--pdf-renderer sandwich`; the sidecar is not the stored text. Page text, word boxes and
  the index come from pdftotext over the normalized PDF — test what *they* hold (BND-T-006 ligature
  loss). A digital PDF passed with `--skip-text` can still lose ligatures in the PDF/A rewrite; a
  separate open defect.
- `make reread-text` (`worker/reread.py`) replays normalize → page → embed with the cascade off and
  restores the file's state; a full rescan would re-segment and unfile everything. Vaulted files are
  skipped. Run `dry=1` first, then one `file=<id>`.
- `worker/stages/normalize.py` branches on OCRmyPDF exit codes and stderr text — keep the major
  bound in `pyproject.toml`.

### Formats
- Scans/photos (`.pdf .jpg .jpeg .png .tif .tiff .heic .heif`) go to OCR; photos get EXIF read into
  `media_metadata` first.
- Videos (anything ffprobe reads) are not OCR'd or classified: `normalize` probes, writes a poster,
  creates one filed document whose page text is the metadata, cascades nothing. ffmpeg and Pillow are
  worker-only. Browser-playable formats stream via `/files/{id}/original` (Range honoured).
- Office docs (Word, Excel, PowerPoint, OpenDocument, RTF, CSV, TXT, MD, saved web pages) are rendered
  to PDF by headless LibreOffice (`worker/convert.py`) and travel the ordinary path — no second
  implementation of paging, viewing, citation or export. The PDF is a derived artifact beside the
  blob; an export still hands back the .xlsx.
- `.html` is supported because a saved order confirmation or pay statement is archive material.
  Generated docs (e.g. a Javadoc tree) are HTML too, so pointing the importer at a code folder picks
  them up — a folder-choice problem, not a format problem.
- `convert.CONVERTIBLE` and `walker.SUPPORTED` (`api/backlog/walker.py`) must stay in step;
  `tests/test_ocr_escalation.py` asserts it and that scanned and office sets never overlap.
- Excluded on purpose: `.one`/`.onetoc2` (no converter works — a gap to report), `.psd .indd .skp`,
  `.zip .gz .rar` (unpacking is its own decision), code/build output/3D/game data/audio/binaries.
  Video was on that list until Phase 18. The list came from auditing a real 80,000-file archive;
  verify any addition against a real file.

### Private vault (Phase 16, ADR-012) — `api/vault/`
- `api/vault/store.py` is one of two files allowed to delete (the other: `api/account_purge.py`).
  Seal order: encrypt → write → **read back from disk** → compare hash → only then unlink. The
  read-back fails closed (a flipped bit fails the AEAD tag).
- The plaintext removal and the unseal restore both run under `blobs.lock_for_removal` and re-ask
  whether another library holds the hash (BND-T-23.6/23.7; `tests/test_vault_seal_race.py`,
  `tests/test_vault_unseal_race.py`).
- `api/vault/boundary.py` is the single definition of what is hidden, imported by `scope.py` and
  `repository.py`. A vaulted document is hidden whether the vault is open or shut; every new route
  must apply the boundary (the leak suite runs locked *and* unlocked).
- Vault objects are not content-addressed (`secrets.token_hex(32)`) and live outside `blobs/`.
  `copy_blobs` and `sync_blobs` cannot see them, so each has its own vault path. Chunked 1 MiB
  AES-GCM (ADR-013), each chunk bound by associated data to the document, position and file shape;
  a range request decrypts only its chunks; the 423 for a locked vault comes before any chunk is
  touched. v1 objects stay readable and are re-sealed on next unlock under the seal's ordering rule.
- The pepper is in the local backup, never offsite (it only stops a stolen database from being enough
  to attack a six-digit PIN; losing it costs the PIN, never data).
- Backup, offsite, export and the restore drill all know a vaulted document has no plaintext
  original; keep it that way or a healthy archive reports as corrupt.
- Search decrypts and scans in memory — no Postgres index (it would write plaintext to disk).
- A vault-bound import is sealed by the api (`api/vault/sweep.py`, every 15 s, while the owner's
  vault is open), never the worker — the key never leaves the api process. Refused up front if the
  vault is shut at creation. "Finished and waiting" is a named state.
- The unlock session lives in the api *process*: `docker exec … python -c "sessions.is_unlocked(...)"`
  always answers False. Ask `GET /api/vault` instead.

### Corrections (Phase 17) — `api/editing.py`, `api/field_source.py`
- `field_source` (provenance of *authority*, per field) is what makes a correction survive AI
  re-review; `field_provenance` is provenance of *evidence*. Design against the silent revert.
- Absent is not null in a PATCH; a no-op is not recorded.
- Creating taxonomy is explicit (`create_correspondent`, `create_tags`), never a fall-through.
- Undo restores from the manifest the edit recorded, never inferred from timestamps.
- `field_source` rows are released (`released_at`), never deleted.

### Media and inbox (Phase 18)
- `media_metadata` is what the file said about itself; a capture date fills `document_date` (source
  `file`) when nothing else has. A vaulted picture's metadata moves into `sealed_meta`.
- The watched folder reads `/data/inbox/<library-slug>/` only; a file at the inbox root is ignored by
  the watcher (Import's inbox preset finds it).

### Front door and first-run (Phase 19) — `api/first_run.py`, `api/routers/setup.py`, `web/src/features/entry/`
- The setup code prints to **stdout, never `logging`** (eventlog persists logs to a readable table).
  At rest it is an HMAC keyed on `JWT_SECRET`, expires in a day, cleared at claim.
- Admin is granted only via `accounts.grant_admin`, which refuses without TOTP (REQ-156).
  `setup_owner_user_id` resumes an abandoned setup at Secure.
- `create-user` makes an ordinary account unless given `--owner`.
- Codes are canonicalised before hashing (`canonical_recovery_code`, `canonical_reset_code`).
- A recovery code retires the authenticator it stood in for (REQ-210): clears the TOTP secret,
  supersedes remaining codes, revokes admin; the next sign-in lands on Secure and hands rights back.
  `check_second_factor` returns which factor answered. A setup owner is recorded only when no
  administrator is left; otherwise the way back is enrolment from Settings and another admin
  re-granting.

### Sign in with D3 Auth (Phase 20) — `api/oidc.py`, `api/routers/oidc.py`
- Off until configured; `optional` by intent. Sign-in ends in an ordinary session via `issue_session`.
- Identity is `(iss, sub)`, never email. An existing address is refused ("connect it from Settings").
- PKCE verifier, state and nonce live in a signed short-lived cookie scoped to the callback, never a
  table keyed on `state` (login-CSRF, D3 Auth finding F-12).
- JIT provisioning needs a role (the provider is deny-by-default; no role provisions nothing); `admin` does not make an administrator until Bindery TOTP is
  enrolled (REQ-156). Back-channel logout is idempotent by `jti` in Postgres, not in the process; a
  repeat answers 200.
- Disconnecting tombstones (`unlinked_at`) and is named `disconnect`, because the destructive-paths
  guard reads `unlink` call sites by name.
- The client is pinned to a commit of the provider repo as a source archive, deliberately absent from
  `requirements.lock`, and must keep shipping `py.typed`.
- Behind TLS: nginx must forward `X-Forwarded-Proto` *and* uvicorn runs with
  `--proxy-headers --forwarded-allow-ips '*'`, or redirect URIs go out as `http://` and are refused.
- Configured in Settings (`web/src/features/settings/D3AuthProvider.tsx`), admin-only at both ends;
  the server refuses `optional`/`required` unless issuer, client id and secret all exist after the
  write. Register with `infra/bindery.d3auth.json`, values from the provider's connection sheet.

### Native app contract (Phase 22 / BND-P-23) — `api/routers/native.py`
D3 Constellation reaches Bindery through `D3Cloud-io/d3-app-contract` (CON-ADR-003).
- `GET /.well-known/d3-app.json` — manifest, routed by an exact `location` in `infra/nginx.conf`;
  endpoint URLs come from the request origin.
- `POST /api/auth/native/signin` (password → `202 {next: "totp", challenge}` or a session; then
  `{challenge, totp | recoveryCode}`); challenge is a 5-minute signed JWT (`typ: native-challenge`).
  Throttle, audit and `retire_after_recovery` are shared with `api/routers/auth.py`.
- `refresh`, `revoke`, `me` — JSON, never cookies. A native session is an ordinary `refresh_token`
  row with `device_name`/`device_platform` (migration 0033); access tokens ≤ 15 minutes.
- A rotated token presented again (`replaced_by_id` set) ends every session (`refresh_reused`); one
  revoked without a successor answers `session_revoked` and ends nothing else.
- Refusals are problem+json (`api/problems.py`): `invalid_credentials`, `invalid_code`, `throttled`
  (+`retryAfter`), `refresh_reused`, `session_revoked`.
- D3 Auth bearer tokens (`api/auth/d3auth_bearer.py`): JWKS cached ten minutes, refetched once for an
  unknown `kid`; checks `iss`, `aud` = this origin, time (60 s leeway); mapped by `(issuer, subject)`
  link. Unlinked → `identity_not_linked`; `POST /api/auth/native/link` links once. Tests replace
  `d3auth_bearer.fetch_jwks`.
- Invites: `POST /api/auth/native/invite` → enrol challenge (15-minute JWT, `typ: native-enrol`) →
  session + `recoveryCodes`, spent via `accounts.accept` (library, name, quota from the invitation;
  audited `account_created` with `client: native`). The authenticator is trusted only once a code
  proves it; a wrong code leaves the challenge valid, an enrolled account makes it dead. The throttle
  key is the web join page's. Unknown/used/withdrawn/expired are one
  answer, `410 invite_invalid`; weak password is `422 weak_password`. Admin link is `/invite/<token>`;
  `/join/<token>` and `/invite?token=` still work (`web/src/lib/invite.ts`).
- Account deletion (BND-ADR-015): `POST /api/auth/native/delete-account` with a native session or
  D3 Auth token only (an API token or browser session is `401 session_revoked`). Order: who → body → confirmation vs host name (422) → throttle → current TOTP,
  burned (`401 invalid_code`) → `account_deletion.last_owner` (`409 last_owner`: the only standing
  administrator, or the only owner of a library somebody else belongs to) → `schedule`. The code is
  checked before the owner rule on purpose. `202 {graceUntil}` seven days out; the account is disabled
  at once and every session, API token and push registration ends. An admin's **Restore** during the
  grace period cancels it (`accounts.restore` clears `delete_after`; a purged tombstone refuses).
- The purge (`api/account_purge.py`, worker's hourly `_account_purge`) is the second REQ-090
  exemption: per account, one transaction; sole-member libraries and the account's own vault go;
  membership decides (`library.kind` is not consulted); shared libraries keep every document,
  including ones it added; credentials, links and memberships go; `app_user` stays as a tombstone
  (`deleted-<id>@deleted.invalid`, `deleted_at`) because attribution and audit point at it. Files go after commit; a
  blob is unlinked only when no row anywhere holds its hash. Never the offsite bucket.
  `purge_due(session, now=…)` takes a test clock; re-read with `populate_existing`.
- The blob lock (BND-T-23.5): `blobs.store_stream(..., session=)` takes the shared `blobs.hold`
  advisory lock until the caller's transaction ends; removal takes `blobs.lock_for_removal`
  (exclusive), re-asks, and unlinks before releasing — one blob per purge transaction, so it never
  waits while holding one; shared, so two ingests never wait on each other. `session` is required so
  a new ingest door cannot skip the hold. `tests/test_blob_release_race.py`.
- People screen shows "Deleting on <date> — Restore cancels it" from `delete_after`.
- "Open in D3 Constellation" (`web/src/components/OpenInConstellation.tsx`): Apple user agents only,
  `d3constellation://<host>/bindery/document/<id>?page=<n>`.
- Conformance suite: `ghcr.io/d3cloud-io/d3-app-conformance:contract-1`. CI seeds the main account
  as the **only administrator**, a disposable ordinary account with TOTP, and an invite, and passes
  `--main-is-last-owner --invite-token … --delete-email … --delete-password … --delete-totp-secret …
  --destructive` (see the `conformance` job). Locally, from the contract checkout:
  `node conformance/cli.mjs --base http://127.0.0.1:<port> --allow-http --product bindery --email … --relay-listen 18555`
  against a fresh database.

## Deployment and release

- Push to `main` runs CI; the `images` job publishes `ghcr.io/d3cloud-io/bindery/{api,worker,web}`
  tagged `:main`, `:latest` and `:sha-<commit>`. **Nothing auto-deploys.** CI also runs weekly
  (schedule) to re-audit and rebuild images against current base packages.
- Production deploys only through **Shipyard**: a SHA on `main`, image workflow green, ahead of live.
  Shipyard takes a backup, runs `alembic upgrade head` as a one-shot of the new image, swaps by
  digest, checks `/api/health` (`version`, `schema`) and rolls back if they disagree. Shipyard never
  queues (`locked` = wait); a refusal names the gate and the fix — read it, do not retry blindly.
- **`Shipyard-Migration:` trailer** on the HEAD commit sets `dev.d3cloud.shipyard.migration`:
  `expand`, `contract`, or absent (= `none`). `expand`/`none` roll back freely. `contract` marks a
  release that drops or renames something an older image reads — never auto-rolled back; put it on
  the commit that lands the destructive migration. A failed `contract` release is stopped on the new
  image; a restore is a person's decision.
- `dev.d3cloud.shipyard.schema` is the alembic head at that commit (the revision no other
  `down_revision` points at), not hand-set.
- Every Dockerfile's shipped stage is `runtime`; api and worker also have a `dev` stage with pytest
  and the full tree. CI must keep `target: runtime`.
- `GET /api/health` (unauthenticated) returns `version` and `schema`; `GET /api/version` adds the
  worker build and whether services agree.
- The ZimaOS host pulls `:main`; rolling back by hand means pinning a `:sha-` tag. Read the labels
  locally the way CI computes them: `scripts/shipyard-labels.sh migration|schema`.
- Self-hosting without Shipyard: `docs/zimaos-deploy.md` (`infra/zimaos/bindery.zimaos.yaml` is the
  CasaOS manifest). Migration rehearsal: `infra/docker-compose.staging.yml`.

## Gotchas

- **`make test` after editing a non-mounted file** reads the stale image copy; `make build` first.
- **No host port**, so `localhost:8080` reaches nothing — use the socat recipe or `make tunnel`.
- **Screenshots must run inside the compose network** (`make screenshots`): the session cookie is
  `Secure`, so a browser on plain `http://web` silently drops it and sits on the login form;
  `localhost` is the one origin Chrome trusts without TLS.
- **nginx WebSocket upgrade** (`proxy_http_version 1.1`, `Upgrade`, `Connection`) is required; the
  Vite dev server proxies WebSockets natively, so a break shows only in the deployed stack.
- **`npm audit`** is the one lint step that makes a live network call; registry outages warn, advisories fail.
- **`soffice` exits 0 on several failures** — trust only the output file's existence; each
  conversion needs its own `-env:UserInstallation`; spreadsheets export via `calc_pdf_Export`.
- **ocrmypdf exits 0 on skipped vector pages** — handled by the zero-word-count `--force-ocr` retry.
- **ZimaOS host quirks** (read-only root, split `HOME`) break SSH keys and registry pulls in ways that
  look unrelated — read `docs/zimaos-deploy.md` §1 before touching the host.
- **Worker `relation "library" does not exist` at startup** = migrations not applied yet; it recovers.
- **Everything works, nothing classifies** = no `ANTHROPIC_API_KEY`; expected.

## Current state and open debt

- Deployed on the ZimaOS host at `bindery.d3cloud.io` since 2026-08-28 (`docs/zimaos-deploy.md`).
- **R-01 OCR accuracy has never been measured on the real corpus.** Phase 3 was built with its entry
  gate open, so `REQ-058` (auto-file precision ≥ 95%) is unscored and the gate's weights are reasoned,
  not calibrated. It also gates Phase 2's `REQ-035` boundary F1. Because the gate is a pure function
  of stored signals, past decisions can be re-derived once a figure exists.
- **Synthetic corpus** (`tests/synthetic_corpus.py`, BND-T-005) is scored on every push: 90.2% word
  accuracy in stored order, 98.0% with reading order forgiven since BND-T-006 (82.0% / 94.4% at
  first). Gate: `tests/synthetic_corpus_baseline.json` — a fixture may not gain errors; lower its
  number when it loses them. This does **not** clear R-01.
- **R-01 itself:** `make ocr-report` against hand-corrected fixtures in a working copy's
  `tests/corpus/<name>/` (T-1.12, still open — add them, keep them untracked). On runners it is a
  declared skip that `scripts/ci_test_summary.py` reports by name, never a pass.
- **T-1.13** — the Brother Scan-to-SMB spike; needs the scanner.
- **No live Claude API call has ever been made.** Prompt quality, cost per document and cache hit
  rate are unmeasured.

## Related

- Foreman project **`BND`** (plan of record).
- `D3Cloud-io/shipyard` — deploy tool. `D3Cloud-io/d3-app-contract` — native app contract and
  conformance suite. D3 Auth (`matdemers1/d3-auth`, pinned client in `pyproject.toml`; reference
  relying party). `@d3cloud/ui` design system (`matdemers1/d3-design-system`, checked by
  `npm run lint:system`).
