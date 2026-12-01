# Build prompt — Configurable Job Scheduler (ops control plane)

Use this document as the **full product + engineering brief** for a **new standalone project** (separate repo / folder from DeviceCare). Copy this file into the new workspace and implement against it.

---

## 1. Mission

Build a **self-hosted Job Scheduler Admin** with a clean UX that:

1. Stores scheduled HTTP jobs in a database.
2. Fires them reliably on cron schedules (worker process).
3. Lets operators create / edit / enable / disable / “Run now” / inspect history via UI.
4. Works first for **DeviceCare** (`POST /api/jobs/*` + `CRON_SECRET`), but is **product-agnostic** so later apps can be registered as targets without code changes.

This app is an **ops control plane**. Target applications stay dumb: they only expose authenticated job endpoints. The scheduler owns *when*.

**Out of scope for v1:** full workflow engines (branching, human-in-the-loop), Kubernetes operators, multi-region HA. Keep it thin and reliable.

---

## 2. Context — DeviceCare jobs to support first

DeviceCare (already live on our own server) exposes cron-style HTTP endpoints. Auth: `Authorization: Bearer <CRON_SECRET>` or header `x-cron-secret`.

| Job key | Method + path | Suggested cadence | Purpose |
|---|---|---|---|
| `due-dates` | `POST /api/jobs/due-dates` | Daily (e.g. 06:00) | Duty due reminders (in-app) |
| `dispatch-outbox` | `POST /api/jobs/dispatch-outbox` | Every 5–15 min | Retry failed dispatch / mail |
| `orders-poll` | `POST /api/jobs/orders/poll` | Every 15–60 min | Refresh shop order status from OXID |
| `orders-expire` | `POST /api/jobs/orders/expire` | Every 15–60 min | Expire stale shop order intents |
| `notification-digest` | `POST /api/jobs/notification-digest` | Daily | Notification mail digest |
| `reports` | `POST /api/jobs/reports` | Daily | Render missing inspection PDFs |

**Future DeviceCare job (planned, not built yet):**  
`POST /api/jobs/due-date-assign` — auto-assign overdue / due-within-7-days duties to default contracted medtech partner + soft transmit / email via configured dispatch channel. Scheduler must be able to add this job later via UI only (no scheduler code change).

DeviceCare does **not** run an in-process timer. Something external must POST these URLs forever. This new app replaces ad-hoc Linux crontab with a configurable UX.

---

## 3. Goals & non-goals

### Goals

- Multi-**project** / multi-**target** (DeviceCare prod, DeviceCare staging, App B, …).
- Fully configurable jobs from UI: URL, method, headers, body, cron, timezone, enabled.
- Encrypted secrets (Bearer tokens) — write-only in UI after save.
- Durable run history (status, duration, response snippet, error).
- Manual **Run now**.
- Single-node reliable worker (locking so two ticks don’t double-fire).
- Seed / import presets for DeviceCare’s six jobs.
- Simple auth for the scheduler UI itself (at least one admin user).

### Non-goals (v1)

- Replacing DeviceCare business logic.
- Distributed multi-leader HA (document how to add later).
- Graph workflows, retries-with-backoff graphs, fan-out DAGs (optional later).
- Calling non-HTTP targets (shell scripts) in v1 — HTTP only; design schema so shell can be added later.

---

## 4. Suggested product name & stack

**Working name:** `Chronos` / `JobDeck` / `OpsCron` (pick one).

**Suggested stack** (adapt if you prefer; keep the domain model):

- **Next.js** (App Router) + TypeScript
- **Prisma** + SQLite (v1 single-server) or PostgreSQL (if you already run Postgres)
- **Tailwind + simple admin UI** (tables, forms, dialogs)
- Worker: same repo, separate entrypoint (`npm run worker`) **or** a `node` process started beside the web app via Docker Compose / systemd
- Scheduler library: `croner` or `node-cron` (evaluate timezone support carefully — prefer a library with explicit IANA timezones)
- Crypto: AES-GCM for secrets at rest (app-level `SCHEDULER_SECRET_KEY`)

Deploy target: **same server as DeviceCare** (Docker Compose sibling service or systemd units), callable over localhost or private network.

---

## 5. Domain model

### 5.1 Project (target application)

| Field | Notes |
|---|---|
| `id` | cuid |
| `name` | e.g. `DeviceCare Production` |
| `baseUrl` | e.g. `https://devicecare.example.com` or `http://127.0.0.1:3000` |
| `description` | optional |
| `defaultHeadersJson` | optional shared headers (without secrets) |
| `createdAt` / `updatedAt` | |

### 5.2 Secret

| Field | Notes |
|---|---|
| `id` | |
| `projectId` | FK |
| `name` | e.g. `CRON_SECRET` |
| `ciphertext` | encrypted value |
| `createdAt` / `updatedAt` | |
| Never return plaintext after create/update | UI shows `••••` + “Replace” |

### 5.3 Job

| Field | Notes |
|---|---|
| `id` | |
| `projectId` | FK |
| `key` | stable slug, unique per project (`due-dates`) |
| `name` | human label |
| `description` | optional |
| `method` | `GET` \| `POST` \| `PUT` \| `PATCH` \| `DELETE` (default POST) |
| `path` | e.g. `/api/jobs/due-dates` (joined with project `baseUrl`) **or** absolute `url` override |
| `urlOverride` | optional full URL if not using baseUrl+path |
| `headersJson` | non-secret headers |
| `secretId` | optional FK → inject as `Authorization: Bearer <secret>` (configurable header name) |
| `authHeaderName` | default `Authorization`; support `x-cron-secret` mode |
| `authScheme` | `bearer` \| `raw-header` |
| `bodyJson` | optional JSON body |
| `cronExpression` | e.g. `*/15 * * * *` |
| `timezone` | IANA, default `Europe/Berlin` |
| `enabled` | boolean |
| `timeoutMs` | default 60000 |
| `createdAt` / `updatedAt` | |
| Unique `(projectId, key)` | |

### 5.4 JobRun

| Field | Notes |
|---|---|
| `id` | |
| `jobId` | FK |
| `trigger` | `schedule` \| `manual` |
| `startedAt` / `finishedAt` | |
| `ok` | boolean |
| `httpStatus` | nullable |
| `durationMs` | |
| `responseSnippet` | truncate ~4–8 KB |
| `errorMessage` | |
| `lockedBy` / correlation id | optional |

### 5.5 SchedulerMeta (optional)

- Leader lock / lease row so only one worker fires schedules.
- `schemaVersion`, `lastTickAt`.

### 5.6 User (scheduler admin)

- Minimal: email + password hash, session cookie.
- v1: single role `admin` is enough.

---

## 6. Worker behavior

1. Boot worker → load enabled jobs → register cron timers **or** wake every 30s and query “due jobs”.
2. Prefer **DB-backed due check** over only in-memory timers so restarts don’t miss fire windows badly; at minimum persist runs and use a lease.
3. When due:
   - Acquire per-job lock (row lock / `UPDATE … WHERE locked_until < now()`).
   - Create `JobRun` (`trigger=schedule`).
   - Resolve URL = `urlOverride` ?? `baseUrl + path`.
   - Attach auth from linked secret.
   - `fetch` with timeout.
   - Store status, snippet, duration, ok/fail.
   - Release lock.
4. Overlap policy v1: **skip if previous run still running** for that job (log `skipped_overlap`).
5. Timezone: evaluate cron in job timezone, store timestamps UTC.

**Run now:** same execution path as schedule, `trigger=manual`.

---

## 7. UX requirements

### Screens

1. **Login**
2. **Projects list** — create / edit base URL
3. **Project detail** — secrets + jobs tabs
4. **Job editor** — cron helper (human readable next 5 runs), timezone, auth binding, enable toggle
5. **Job detail** — run history table, Run now, last status badge
6. **Global dashboard** — failing jobs, upcoming runs, worker heartbeat (`lastTickAt`)
7. **Presets** — “Import DeviceCare default jobs” (fills the six endpoints; user pastes base URL + CRON_SECRET)

### UX rules

- One clear status per job: `ok` / `fail` / `never run` / `disabled`.
- Failures visible without opening each job.
- Confirm dialog on delete.
- Cron validation with error message before save.
- Do not show secret values after save.

### Design note

Admin tool — prioritize clarity over marketing. Readable tables, good empty states, no decorative dashboard clutter.

---

## 8. API surface (scheduler app)

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/auth/login` | Session |
| `POST` | `/api/auth/logout` | |
| `GET/POST` | `/api/projects` | List / create |
| `GET/PATCH/DELETE` | `/api/projects/[id]` | |
| `GET/POST` | `/api/projects/[id]/secrets` | |
| `DELETE` | `/api/secrets/[id]` | |
| `GET/POST` | `/api/projects/[id]/jobs` | |
| `GET/PATCH/DELETE` | `/api/jobs/[id]` | |
| `POST` | `/api/jobs/[id]/run` | Run now |
| `GET` | `/api/jobs/[id]/runs` | History |
| `POST` | `/api/projects/[id]/import/devicecare` | Seed six DeviceCare jobs |
| `GET` | `/api/health` | Web + optional worker ping |

Protect all mutating routes with session auth. Worker uses internal DB access (no public “fire job” without auth).

---

## 9. Security

- `SCHEDULER_SECRET_KEY` (32+ bytes) encrypts project secrets at rest.
- Session cookie httpOnly, secure in production.
- SSRF caution: v1 allow only **http/https**; optionally restrict to private network / allowlist hosts in settings.
- Never log decrypted secrets or full `Authorization` headers.
- Rate-limit login.
- Production: require HTTPS for the admin UI if exposed beyond localhost; prefer VPN / SSH tunnel / bind to private interface.

---

## 10. DeviceCare preset (import)

When user imports DeviceCare preset for a project:

1. Ensure secret `CRON_SECRET` exists (prompt user to set value).
2. Create jobs (disabled until secret + baseUrl set, or enabled if both present):

| key | path | cron (suggest) | timezone |
|---|---|---|---|
| `due-dates` | `/api/jobs/due-dates` | `0 6 * * *` | `Europe/Berlin` |
| `dispatch-outbox` | `/api/jobs/dispatch-outbox` | `*/10 * * * *` | `Europe/Berlin` |
| `orders-poll` | `/api/jobs/orders/poll` | `*/30 * * * *` | `Europe/Berlin` |
| `orders-expire` | `/api/jobs/orders/expire` | `*/30 * * * *` | `Europe/Berlin` |
| `notification-digest` | `/api/jobs/notification-digest` | `0 7 * * *` | `Europe/Berlin` |
| `reports` | `/api/jobs/reports` | `0 8 * * *` | `Europe/Berlin` |

Auth mode for all: Bearer from `CRON_SECRET` secret.

Document that DeviceCare production requires `CRON_SECRET` env on the DeviceCare app to match.

---

## 11. Deployment (same server as DeviceCare)

Provide Docker Compose **or** systemd unit files:

```text
services:
  scheduler-web:   # Next.js UI + API
  scheduler-worker: # cron worker
  # db: sqlite volume or postgres
```

Env example:

```bash
DATABASE_URL=file:./data/scheduler.db
SCHEDULER_SECRET_KEY=...
SESSION_SECRET=...
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=...   # only for first boot seed
PORT=3100
```

Worker must restart on failure (`Restart=always`).

Health: UI shows warning if `lastTickAt` older than 2 minutes.

---

## 12. Acceptance criteria (v1)

- [ ] Can create a project with DeviceCare base URL.
- [ ] Can store `CRON_SECRET` encrypted and bind it to jobs.
- [ ] Import creates all six DeviceCare jobs with sensible crons.
- [ ] Worker fires an enabled job on schedule; `JobRun` row created.
- [ ] **Run now** produces a run with `trigger=manual`.
- [ ] Failed HTTP (4xx/5xx/network) marks run failed and surfaces on dashboard.
- [ ] Disabling a job stops future scheduled fires.
- [ ] Overlapping run is skipped or queued (document chosen policy); no duplicate parallel fire for same job.
- [ ] Second product can be added as another project with different jobs — no code change.
- [ ] README explains: architecture, env, how to point at DeviceCare, crontab migration (“disable OS cron after cutover”).

---

## 13. Implementation phases

| Phase | Deliverable |
|---|---|
| **P0** | Prisma schema, secret box, seed admin, health |
| **P1** | Projects + secrets + jobs CRUD API + basic UI |
| **P2** | Worker + JobRun + Run now + dashboard |
| **P3** | DeviceCare import preset + Docker/systemd |
| **P4** | Polish: next-run preview, overlap policy, SSRF allowlist, backup docs |

---

## 14. Future extensions (design for, don’t build yet)

- Job: `due-date-assign` auto-assign for DeviceCare.
- Slack/email alert when a job fails N times.
- Multi-user RBAC (`viewer` / `operator` / `admin`).
- Postgres + multi-instance worker with advisory locks.
- Optional shell/webhook chain steps.
- Export/import jobs as JSON for GitOps.

---

## 15. Explicit instructions to the implementing agent

1. Create this as a **new repository / folder** — do not embed inside the DeviceCare app codebase.
2. Implement P0→P3 in order; keep the domain model stable.
3. Prefer boring, readable code over frameworks-of-frameworks.
4. Write a root `README.md` with runbooks: first boot, import DeviceCare, cut over from crontab, troubleshooting failed runs.
5. Add a short `ARCHITECTURE.md`: web vs worker, locking, secret encryption.
6. Include a dry-run mode flag per job optional (`dryRun`: log only, do not HTTP) for safe testing.
7. When testing against DeviceCare locally: use `http://host.docker.internal:3000` or host networking as appropriate; document it.
8. Do not hard-code DeviceCare beyond the **import preset**.

---

## 16. One-sentence summary

**Build a standalone, UI-configurable HTTP cron scheduler that securely stores targets and secrets, runs a durable worker, ships with a DeviceCare job preset, and can onboard any future app’s job URLs without code changes.**
