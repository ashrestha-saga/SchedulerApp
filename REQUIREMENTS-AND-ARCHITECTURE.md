# OpsCron — Product Requirements & Architecture

**Product working name:** OpsCron (alternates: Chronos, JobDeck)  
**Status:** Requirements v1.1 (extends original build brief with AI + Canvas UX)  
**Audience:** Engineering, ops, implementing agents  
**Related:** `scheduler-app-build-prompt.md` (original engineering brief — still valid for core cron engine)

---

## 1. Executive summary

OpsCron is a **self-hosted ops control plane** that owns *when* HTTP jobs run. Target applications (DeviceCare first) stay dumb: they expose authenticated job endpoints; OpsCron stores schedules, secrets, history, and later **visual workflows** and **AI-assisted configuration**.

| Capability | Purpose |
|---|---|
| **HTTP Job Scheduler** | Cron-driven, durable, multi-project HTTP job runner (v1 core) |
| **Admin UX** | Projects, secrets, jobs, run history, dashboard |
| **AI Config Service** | Natural language → jobs / workflows / presets via API |
| **Canvas UX Service** | n8n-style visual flow editor + execution engine (phase after core) |

**One-sentence mission:** Build a standalone, UI- and AI-configurable HTTP scheduler with encrypted secrets, a reliable worker, DeviceCare presets, and a path to visual multi-step flows—without requiring code changes to onboard new apps.

---

## 2. Problem & context

### 2.1 Problem

DeviceCare (and future apps) expose cron-style HTTP endpoints but do **not** run in-process timers. Today this relies on ad-hoc Linux crontab: opaque, hard to audit, no UI, no shared history, painful across staging/prod.

### 2.2 DeviceCare jobs (first target)

Auth: `Authorization: Bearer <CRON_SECRET>` or header `x-cron-secret`.

| Job key | Method + path | Suggested cadence | Purpose |
|---|---|---|---|
| `due-dates` | `POST /api/jobs/due-dates` | Daily 06:00 | Duty due reminders |
| `dispatch-outbox` | `POST /api/jobs/dispatch-outbox` | Every 5–15 min | Retry failed dispatch / mail |
| `orders-poll` | `POST /api/jobs/orders/poll` | Every 15–60 min | Refresh shop order status (OXID) |
| `orders-expire` | `POST /api/jobs/orders/expire` | Every 15–60 min | Expire stale shop order intents |
| `notification-digest` | `POST /api/jobs/notification-digest` | Daily | Notification mail digest |
| `reports` | `POST /api/jobs/reports` | Daily | Render missing inspection PDFs |

**Planned later (UI-only add, no OpsCron code change):**  
`POST /api/jobs/due-date-assign` — auto-assign overdue / due-within-7-days duties.

### 2.3 Design principle

> Target apps own **business logic**. OpsCron owns **schedule, auth injection, observability, and (later) orchestration graphs**.

---

## 3. Goals & non-goals

### 3.1 Goals

1. Multi-**project** / multi-**target** (DeviceCare prod, staging, App B, …).
2. Fully configurable HTTP jobs from UI: URL, method, headers, body, cron, timezone, enabled, dry-run.
3. Encrypted secrets at rest; write-only in UI after save.
4. Durable run history (status, duration, response snippet, error).
5. Manual **Run now**.
6. Single-node reliable worker with locking (no double-fire).
7. DeviceCare import preset (six jobs).
8. Simple admin auth for the OpsCron UI.
9. **AI Config Service** — operators (and agents) create/update jobs and workflows from natural language or structured prompts.
10. **Canvas UX Service** — visual n8n-like workflow editor with step execution (phased after core scheduler).
11. Product-agnostic: second app onboarded without OpsCron code changes.

### 3.2 Non-goals (near-term)

| Item | When reconsidered |
|---|---|
| Replacing DeviceCare business logic | Never (out of product boundary) |
| Multi-region / multi-leader HA | After Postgres + advisory locks |
| Kubernetes operators | Optional later |
| Shell / non-HTTP targets in core v1 | Schema-ready; implement post-v1 |
| Full n8n parity (hundreds of integrations) | Never — HTTP-first + few node types |
| Training custom LLMs | Use external LLM APIs / Cursor agents only |
| Public multi-tenant SaaS | Self-hosted single-org first |

### 3.3 Product boundary vs n8n / Temporal

OpsCron is an **ops control plane for our apps’ job URLs**, not a general automation marketplace. Canvas workflows are **HTTP-orchestration graphs** (cron → HTTP → branch → HTTP), not a clone of every n8n connector.

---

## 4. Personas & jobs-to-be-done

| Persona | Needs |
|---|---|
| **Ops engineer** | Import DeviceCare, set secret, enable jobs, cut over from crontab, watch failures |
| **Developer** | Add a new endpoint job via UI or AI; dry-run; Run now against staging |
| **On-call** | Dashboard of failing jobs; last response snippet; worker heartbeat |
| **AI / Cursor agent** | Call APIs or AI Config Service to create jobs/flows from a brief |

---

## 5. Product pillars & release trains

```text
Train A — Core Scheduler     (P0–P3)   MUST SHIP FIRST
Train B — AI Config Service  (P4)      AFTER CRUD APIs stable
Train C — Canvas UX Service  (P5–P6)   AFTER single-job engine proven
Train D — Platform polish    (P7)      alerts, RBAC, Postgres HA docs
```

**Dependency rule:** Canvas and AI both consume the same **Job Executor** and **Secret Vault**. Never let Canvas bypass locking/history.

---

## 6. Detailed feature requirements

### 6.1 Authentication (OpsCron admin)

| ID | Requirement | Priority |
|---|---|---|
| AUTH-1 | Email + password login; password hashed (bcrypt/argon2) | P0 |
| AUTH-2 | httpOnly session cookie; `Secure` in production | P0 |
| AUTH-3 | Logout invalidates session | P0 |
| AUTH-4 | Seed first admin from `ADMIN_EMAIL` / `ADMIN_PASSWORD` on boot | P0 |
| AUTH-5 | Rate-limit login attempts | P1 |
| AUTH-6 | Single role `admin` in v1 | P0 |
| AUTH-7 | Future roles: `viewer` / `operator` / `admin` | P7 |

### 6.2 Projects (targets)

| ID | Requirement | Priority |
|---|---|---|
| PRJ-1 | Create / list / edit / delete projects | P1 |
| PRJ-2 | Fields: name, baseUrl, description, defaultHeadersJson | P1 |
| PRJ-3 | baseUrl used to resolve relative job paths | P1 |
| PRJ-4 | Confirm dialog on delete (cascade or block if jobs exist — document choice) | P1 |
| PRJ-5 | Multiple projects for same product (prod vs staging) | P1 |

### 6.3 Secrets vault

| ID | Requirement | Priority |
|---|---|---|
| SEC-1 | Secrets belong to a project; named (e.g. `CRON_SECRET`) | P1 |
| SEC-2 | Encrypt at rest with AES-GCM + `SCHEDULER_SECRET_KEY` (32+ bytes) | P0 |
| SEC-3 | Never return plaintext after create/update; UI shows `••••` + Replace | P1 |
| SEC-4 | Never log decrypted secrets or full Authorization headers | P0 |
| SEC-5 | Delete secret; jobs referencing it must clear binding or block delete | P1 |
| SEC-6 | Rotate: replace ciphertext without changing secret id (optional) | P4 |

### 6.4 Jobs (atomic HTTP schedules)

| ID | Requirement | Priority |
|---|---|---|
| JOB-1 | CRUD jobs per project; unique `(projectId, key)` | P1 |
| JOB-2 | Fields: key, name, description, method, path, urlOverride, headersJson, bodyJson, cronExpression, timezone, enabled, timeoutMs, dryRun | P1 |
| JOB-3 | Auth: optional secretId + authHeaderName + authScheme (`bearer` \| `raw-header`) | P1 |
| JOB-4 | Resolve URL = `urlOverride` ?? `baseUrl + path` | P1 |
| JOB-5 | Cron validation with clear error before save | P1 |
| JOB-6 | Default timezone `Europe/Berlin`; store run timestamps UTC | P1 |
| JOB-7 | Enable / disable toggle; disabled jobs never schedule-fire | P1 |
| JOB-8 | Optional `dryRun`: log intent, skip HTTP | P3 |
| JOB-9 | Methods: GET, POST, PUT, PATCH, DELETE (default POST) | P1 |
| JOB-10 | timeoutMs default 60000 | P1 |
| JOB-11 | Schema allows future `targetType` (`http` now; `shell` later) | P1 design |

### 6.5 Job runs & execution

| ID | Requirement | Priority |
|---|---|---|
| RUN-1 | Persist JobRun: trigger (`schedule` \| `manual` \| `ai` \| `workflow`), started/finished, ok, httpStatus, durationMs, responseSnippet (~4–8 KB), errorMessage | P2 |
| RUN-2 | **Run now** uses same executor as schedule; `trigger=manual` | P2 |
| RUN-3 | 4xx/5xx/network → `ok=false`; surface on dashboard | P2 |
| RUN-4 | Overlap policy v1: **skip if previous run still running** (`skipped_overlap`) | P2 |
| RUN-5 | Per-job lock via DB (`lockedUntil` / conditional UPDATE) | P2 |
| RUN-6 | Truncate response bodies; never store secrets from request headers | P2 |

### 6.6 Worker

| ID | Requirement | Priority |
|---|---|---|
| WRK-1 | Separate process: `npm run worker` | P2 |
| WRK-2 | Prefer DB-backed due check (wake ~30s) over timers-only | P2 |
| WRK-3 | Evaluate cron in job IANA timezone | P2 |
| WRK-4 | Update `SchedulerMeta.lastTickAt` each tick | P2 |
| WRK-5 | Optional leader lease row so only one worker fires | P2 |
| WRK-6 | Restart on failure (Docker/systemd `Restart=always`) | P3 |
| WRK-7 | UI warning if `lastTickAt` older than 2 minutes | P2 |

### 6.7 Dashboard & job detail UX

| ID | Requirement | Priority |
|---|---|---|
| UX-1 | Login screen | P1 |
| UX-2 | Projects list — create/edit base URL | P1 |
| UX-3 | Project detail — Secrets + Jobs tabs | P1 |
| UX-4 | Job editor — cron helper, timezone, auth binding, enable, dry-run | P1–P4 |
| UX-5 | Next 5 runs preview (human-readable) | P4 |
| UX-6 | Job detail — history table, Run now, last status badge | P2 |
| UX-7 | Global dashboard — failing jobs, upcoming runs, worker heartbeat | P2 |
| UX-8 | Status per job: `ok` / `fail` / `never run` / `disabled` / `skipped_overlap` | P2 |
| UX-9 | Failures visible without opening each job | P2 |
| UX-10 | Admin clarity over marketing; readable tables; good empty states | P1 |
| UX-11 | Presets screen / action: Import DeviceCare default jobs | P3 |

### 6.8 DeviceCare import preset

| ID | Requirement | Priority |
|---|---|---|
| PRE-1 | `POST /api/projects/[id]/import/devicecare` | P3 |
| PRE-2 | Ensure secret `CRON_SECRET` (prompt user to set value) | P3 |
| PRE-3 | Create six jobs with suggested crons (see §2.2 / build prompt table) | P3 |
| PRE-4 | Auth mode: Bearer from `CRON_SECRET` | P3 |
| PRE-5 | Enable jobs only if baseUrl + secret present (or create disabled) | P3 |
| PRE-6 | Idempotent-ish import: skip or update existing keys; document behavior | P3 |
| PRE-7 | DeviceCare logic **only** in preset module — nowhere else hard-coded | P3 |

### 6.9 Health & ops

| ID | Requirement | Priority |
|---|---|---|
| HLT-1 | `GET /api/health` — web up; optional worker freshness | P0 |
| HLT-2 | README: first boot, DeviceCare cutover from crontab, troubleshooting | P3 |
| HLT-3 | ARCHITECTURE.md: web vs worker, locking, encryption | P3 |
| HLT-4 | SQLite backup notes | P4 |
| HLT-5 | SSRF: allow only http/https; optional host allowlist | P4 |

---

## 7. AI Config Service — requirements

### 7.1 Purpose

Allow operators and external agents (Cursor, scripts, chat UI) to **create and modify schedules/workflows from natural language or structured intent**, always through the same validated domain APIs—never by writing DB rows ad hoc.

### 7.2 Capabilities

| ID | Requirement | Priority |
|---|---|---|
| AI-1 | **Intent API:** `POST /api/ai/configure` accepts `{ projectId, prompt, mode? }` | P4 |
| AI-2 | Modes: `job` (single HTTP job), `preset` (suggest/import), `workflow` (graph JSON, when Canvas exists) | P4 / P6 |
| AI-3 | Response: proposed **diff** (create/update/delete ops) + human summary; **dry preview** before apply | P4 |
| AI-4 | `POST /api/ai/configure/apply` applies a previously returned proposal (or `apply: true` with confirm token) | P4 |
| AI-5 | All proposals validated: cron syntax, URL policy, method enum, secret refs exist | P4 |
| AI-6 | AI never receives or echoes decrypted secret values; may reference secret **by name/id** | P4 |
| AI-7 | Audit: store AI proposals/applications (`AiAction` log: prompt hash, result, userId) | P4 |
| AI-8 | JobRun trigger value `ai` when Run now invoked via AI | P4 |
| AI-9 | Optional in-app **Assistant panel**: chat → proposal card → Apply / Discard | P4 |
| AI-10 | System prompt constrained to OpsCron schema + project context (job keys, baseUrl, secret names only) | P4 |
| AI-11 | Provider abstraction: OpenAI-compatible / Anthropic / “local stub” for tests | P4 |
| AI-12 | Feature flag `AI_ENABLED`; works offline with stub returning structured fixtures | P4 |
| AI-13 | Rate-limit AI endpoints; require admin session | P4 |
| AI-14 | “Explain this job / last failure” grounded on JobRun snippets (no secret leakage) | P4 |
| AI-15 | Agent-friendly OpenAPI or markdown tool schema for Cursor agents | P4 |

### 7.3 Example intents

```text
"Add DeviceCare due-dates daily at 6:00 Europe/Berlin using CRON_SECRET"
"Disable orders-poll on staging"
"Every 10 minutes hit dispatch-outbox; timeout 90s"
"Import DeviceCare defaults but leave reports disabled"
"Create a flow: due-dates then if HTTP 200 run notification-digest"  // P6
```

### 7.4 AI architecture

```text
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ Chat UI /   │────▶│ AI Config Service│────▶│ LLM provider    │
│ Cursor agent│     │ (prompt→proposal)│     │ (optional)      │
└─────────────┘     └────────┬─────────┘     └─────────────────┘
                             │ validate
                             ▼
                    ┌──────────────────┐
                    │ Domain APIs      │
                    │ Projects/Jobs/…  │
                    └──────────────────┘
```

**Rules:**

1. LLM outputs **structured JSON** matching a Zod/JSON Schema (`JobProposal`, `WorkflowProposal`).
2. Server validates and executes; LLM cannot call target apps directly.
3. Fail closed: invalid cron / SSRF URL / unknown secret → reject proposal.

### 7.5 Env (AI)

```bash
AI_ENABLED=true
AI_PROVIDER=openai|anthropic|stub
AI_API_KEY=...
AI_MODEL=...
```

---

## 8. Canvas UX Service — requirements

### 8.1 Purpose

Provide an **n8n-like visual canvas** for multi-step HTTP orchestration: schedule/manual trigger → HTTP nodes → branches → further HTTP calls, with full execution history per step.

**Ship after** single-job scheduler is production-reliable (Train C).

### 8.2 Scope (Canvas v1)

| In scope | Out of scope (Canvas v1) |
|---|---|
| Cron + manual triggers | 100+ SaaS connectors |
| HTTP Request nodes | Arbitrary code sandbox |
| IF / Switch on status or JSON path | Human-in-the-loop approvals |
| Set / Map fields between steps | Long-running wait days (keep Wait ≤ hours) |
| Visual editor (React Flow) | Multi-player collaborative editing |
| Per-step run highlighting | Sub-workflow nesting (v2) |

### 8.3 Canvas domain model

| Entity | Fields (summary) |
|---|---|
| **Workflow** | id, projectId, key, name, description, enabled, timezone, graphVersion |
| **WorkflowNode** | id, workflowId, type, name, configJson, positionX, positionY |
| **WorkflowEdge** | id, workflowId, sourceNodeId, targetNodeId, sourceHandle?, conditionJson? |
| **WorkflowExecution** | id, workflowId, trigger, startedAt, finishedAt, ok, errorMessage |
| **WorkflowStepRun** | id, executionId, nodeId, ok, httpStatus, durationMs, inputSnippet, outputSnippet, errorMessage |

**Node types (Canvas v1):**

| Type | Config highlights |
|---|---|
| `trigger.cron` | cronExpression, timezone |
| `trigger.manual` | (none) |
| `http.request` | method, path/urlOverride, headers, body template, secretId, timeoutMs, dryRun |
| `logic.if` | expression on previous output (status / JSONPath) |
| `logic.switch` | multi-branch on expression |
| `data.set` | map/assign fields into context |
| `flow.wait` | delayMs (capped) |

**Expression context:** `{{steps.<nodeKey>.body}}`, `{{steps.<nodeKey>.status}}`, `{{project.baseUrl}}` — **no secret plaintext in templates**.

### 8.4 Canvas UX requirements

| ID | Requirement | Priority |
|---|---|---|
| CV-1 | Full-bleed canvas editor per workflow; left palette, right inspector | P5 |
| CV-2 | Drag nodes; connect edges; delete with confirm | P5 |
| CV-3 | Autosave graph JSON + explicit Save / Validate | P5 |
| CV-4 | Validate: single trigger, no cycles (v1), reachable HTTP nodes | P5 |
| CV-5 | Run workflow now; animate/highlight node status live or on refresh | P5 |
| CV-6 | Execution list + drill-into step IO snippets | P5 |
| CV-7 | Convert existing Job → single-node workflow (optional helper) | P6 |
| CV-8 | AI can emit WorkflowProposal graph JSON applied via AI Config | P6 |
| CV-9 | Disabled workflow: no schedule fires | P5 |
| CV-10 | Overlap: skip if execution still running for that workflow | P5 |
| CV-11 | Reuse Project secrets; same encryption rules | P5 |
| CV-12 | Keyboard: delete node, undo last graph edit (nice-to-have) | P6 |
| CV-13 | Empty state: “Start from DeviceCare chain template” | P6 |
| CV-14 | Admin visual language: clear nodes, no decorative clutter | P5 |

### 8.5 Canvas runtime

| ID | Requirement | Priority |
|---|---|---|
| CVE-1 | Shared HTTP executor with Jobs (one code path for fetch+auth+timeout) | P5 |
| CVE-2 | Persist execution + step runs durably; survive worker restart mid-flight where possible (at-least once; document) | P5 |
| CVE-3 | Pass context bag between nodes; truncate stored snippets | P5 |
| CVE-4 | Worker loads enabled workflows with cron triggers into due-check loop | P5 |
| CVE-5 | Feature flag `CANVAS_ENABLED` | P5 |

### 8.6 Tech choice (Canvas)

| Layer | Choice |
|---|---|
| Graph UI | **React Flow** (xyflow) inside Next.js App Router |
| Validation | Zod schemas for node configs |
| Layout | Manual positions stored; optional dagre auto-layout later |
| State | Server-authoritative graph; client optimistic optional |

### 8.7 Relationship to “Cursor Canvas”

**Cursor Canvas** (`.canvas.tsx` in the IDE) is for **analysis/docs beside chat**. It is **not** the product Canvas UX Service. Product canvas = OpsCron workflow editor for operators.

---

## 9. Architecture

### 9.1 System context

```text
                 ┌──────────────────────────────────────────┐
                 │                 OpsCron                  │
 Operators ─────▶│  Web (Next.js UI + API)                  │
 AI agents ─────▶│  AI Config Service                       │
                 │  Canvas UX Service (editor API + UI)     │
                 │           │                              │
                 │           ▼                              │
                 │     Prisma / SQLite (or Postgres)        │
                 │           ▲                              │
                 │  Worker ──┘  (due jobs + workflows)      │
                 └──────────────────┬───────────────────────┘
                                    │ HTTPS/HTTP + Bearer
                                    ▼
                    DeviceCare / App B / staging targets
```

### 9.2 Process model

| Process | Responsibility |
|---|---|
| **scheduler-web** | UI, REST API, AI Config, session auth, health |
| **scheduler-worker** | Tick loop, locks, job + workflow execution, `lastTickAt` |
| **db** | SQLite file volume (v1) or Postgres |

Deploy as Docker Compose sibling to DeviceCare or systemd units on the same host.

### 9.3 Logical modules (monorepo / single package)

```text
src/
  domain/           # pure types, cron helpers, URL resolve, validators
  crypto/           # AES-GCM secret box
  db/               # Prisma client
  auth/             # sessions
  executor/         # executeHttpJob() — shared by job + canvas HTTP nodes
  worker/           # tick, locks, due query, workflow runner
  ai/               # prompt → proposal → validate
  canvas/           # graph validate, topological/step walk
  presets/          # DeviceCare import only
  app/              # Next.js App Router (UI + route handlers)
```

### 9.4 Data model (core + extensions)

**Core (P0):** User, Project, Secret, Job, JobRun, SchedulerMeta  

**AI (P4):** AiAction (id, userId, projectId, promptSummary, proposalJson, status, createdAt)  

**Canvas (P5):** Workflow, WorkflowNode, WorkflowEdge, WorkflowExecution, WorkflowStepRun  

**Job extensions:** `dryRun`, optional `lockedUntil`, `lastRunAt`, `nextRunAt` (denormalized for due query)  

**Uniqueness:** `(projectId, job.key)`, `(projectId, workflow.key)`

### 9.5 Execution & locking

1. Worker tick → update `lastTickAt`.
2. Query enabled Jobs/Workflows where `nextRunAt <= now()` OR compute due from cron.
3. `UPDATE … SET lockedUntil = now()+lease WHERE id=? AND (lockedUntil IS NULL OR lockedUntil < now())`.
4. If lock acquired → create run/execution → execute → persist → set `nextRunAt` → clear lock.
5. If still running at next due → skip (`skipped_overlap`).

**Timestamps:** evaluate in job/workflow timezone; store UTC.

### 9.6 Secret encryption

- Key: `SCHEDULER_SECRET_KEY` (app-level).
- Algorithm: AES-256-GCM; store iv + auth tag + ciphertext.
- Decrypt only inside executor process memory for the duration of the request.
- AI and logs see **names/ids only**.

### 9.7 API surface

#### Core

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/auth/login` | Session |
| POST | `/api/auth/logout` | |
| GET/POST | `/api/projects` | List / create |
| GET/PATCH/DELETE | `/api/projects/[id]` | |
| GET/POST | `/api/projects/[id]/secrets` | |
| DELETE | `/api/secrets/[id]` | |
| GET/POST | `/api/projects/[id]/jobs` | |
| GET/PATCH/DELETE | `/api/jobs/[id]` | |
| POST | `/api/jobs/[id]/run` | Run now |
| GET | `/api/jobs/[id]/runs` | History |
| POST | `/api/projects/[id]/import/devicecare` | Preset |
| GET | `/api/health` | Health |

#### AI

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/ai/configure` | Prompt → proposal |
| POST | `/api/ai/configure/apply` | Apply proposal |
| GET | `/api/ai/actions` | Audit list |
| POST | `/api/ai/explain` | Explain job/run |

#### Canvas

| Method | Path | Purpose |
|---|---|---|
| GET/POST | `/api/projects/[id]/workflows` | List / create |
| GET/PATCH/DELETE | `/api/workflows/[id]` | |
| PUT | `/api/workflows/[id]/graph` | Replace nodes/edges |
| POST | `/api/workflows/[id]/validate` | |
| POST | `/api/workflows/[id]/run` | Run now |
| GET | `/api/workflows/[id]/executions` | |
| GET | `/api/executions/[id]` | Steps detail |

All mutating routes: session auth. Worker: DB only (no unauthenticated public fire).

### 9.8 Security architecture

| Control | Detail |
|---|---|
| Transport | Prefer private bind / VPN / SSH tunnel; HTTPS if exposed |
| SSRF | http/https only; optional allowlist hosts per project or global |
| Sessions | httpOnly, Secure, SameSite; `SESSION_SECRET` |
| Secrets | AES-GCM; write-only UI |
| AI | No secret values in prompts; validated apply path |
| Login | Rate limit |
| Audit | JobRun + AiAction + WorkflowExecution |

### 9.9 Deployment architecture

```text
services:
  scheduler-web:      # Next.js :3100
  scheduler-worker:   # node worker
  # volume: ./data/scheduler.db
```

```bash
DATABASE_URL=file:./data/scheduler.db
SCHEDULER_SECRET_KEY=...
SESSION_SECRET=...
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=...          # first boot only
PORT=3100
AI_ENABLED=false
CANVAS_ENABLED=false
```

Local DeviceCare from Docker: `http://host.docker.internal:3000` (document in README).

---

## 10. UX information architecture

```text
/login
/                           Dashboard (failing, upcoming, worker)
/projects                   Project list
/projects/[id]              Tabs: Jobs | Secrets | Workflows (if CANVAS) | Assistant (if AI)
/projects/[id]/jobs/[jobId] Job detail + runs
/projects/[id]/jobs/new     Job editor
/projects/[id]/workflows/[id]  Canvas editor (if CANVAS)
/settings                   Admin / allowlist / flags (later)
```

**UX rules:** one clear status per job; failures at a glance; confirm deletes; cron errors before save; never show secret values after save.

---

## 11. Implementation plan (updated)

| Phase | Train | Deliverable | Exit criteria |
|---|---|---|---|
| **P0** | A | Prisma schema (core), secret box, seed admin, health | Migrate DB; login seed works; encrypt/decrypt unit test |
| **P1** | A | Projects + secrets + jobs CRUD API + basic UI | Can create project, secret, job manually |
| **P2** | A | Worker + JobRun + Run now + dashboard | Scheduled + manual runs persist; heartbeat warning |
| **P3** | A | DeviceCare import + Docker/systemd + README + ARCHITECTURE | Six jobs imported; compose up; crontab cutover doc |
| **P4** | B + polish | AI Config Service + Assistant panel; next-run preview; SSRF allowlist; dryRun UX | NL → proposal → apply creates valid job; AI_ENABLED flag |
| **P5** | C | Canvas domain + React Flow editor + workflow worker | Cron workflow with 2 HTTP nodes + IF runs end-to-end |
| **P6** | C | AI→workflow proposals; templates; Job→workflow helper | Prompt creates multi-step flow; DeviceCare chain template |
| **P7** | D | Alerts (fail N times), RBAC, Postgres HA docs, JSON export | Documented; optional features flagged |

### 11.1 Build order within P0–P3 (core)

1. Scaffold Next.js + TS + Tailwind + Prisma  
2. Schema + migrations  
3. Crypto + auth + admin seed  
4. API routes  
5. Minimal UI  
6. Shared `executeHttpJob`  
7. Worker + locks  
8. Dashboard  
9. DeviceCare preset + deploy docs  

### 11.2 Build order for AI (P4)

1. Zod proposal schemas  
2. Stub provider (deterministic fixtures)  
3. `/api/ai/configure` + apply + AiAction audit  
4. Wire real provider behind flag  
5. Assistant panel UI  
6. Publish agent tool schema in repo (`agents/opscron-tools.md`)  

### 11.3 Build order for Canvas (P5–P6)

1. Schema Workflow* tables  
2. Graph validate + step runner (HTTP + IF)  
3. Worker integration  
4. React Flow editor shell  
5. Inspector + run/execution views  
6. AI workflow proposals + templates  

---

## 12. Acceptance criteria

### 12.1 Core (must for production cutover)

- [ ] Create project with DeviceCare base URL  
- [ ] Store `CRON_SECRET` encrypted; bind to jobs  
- [ ] Import creates all six DeviceCare jobs with sensible crons  
- [ ] Worker fires enabled job on schedule; JobRun created  
- [ ] Run now → `trigger=manual`  
- [ ] Failed HTTP marks fail and surfaces on dashboard  
- [ ] Disable stops scheduled fires  
- [ ] Overlap skipped; no parallel double-fire  
- [ ] Second product as new project — no code change  
- [ ] README: architecture, env, DeviceCare cutover, troubleshooting  

### 12.2 AI (P4)

- [ ] Prompt creates a valid job proposal without exposing secrets  
- [ ] Apply persists job; invalid cron rejected  
- [ ] AiAction audit row written  
- [ ] Works with `AI_PROVIDER=stub` without external API  
- [ ] Feature flag disables all AI routes cleanly  

### 12.3 Canvas (P5+)

- [ ] Create workflow with cron trigger + ≥2 HTTP nodes + IF  
- [ ] Scheduled and manual executions create step runs  
- [ ] Overlap skip for in-flight workflow  
- [ ] Canvas editor save/load graph; validate errors shown  
- [ ] HTTP nodes use same secret encryption + executor as Jobs  
- [ ] `CANVAS_ENABLED=false` hides UI and skips workflow ticks  

---

## 13. Non-functional requirements

| Area | Target |
|---|---|
| Reliability | Single-node; no lost schedules across restart beyond one tick window |
| Performance | Support hundreds of jobs; tick under a few seconds on SQLite v1 |
| Durability | All runs in DB; response snippets truncated |
| Security | Secrets encrypted; admin auth; SSRF controls |
| Operability | Health + heartbeat; Restart=always; clear logs (no secrets) |
| Maintainability | Boring code; DeviceCare only in preset module |
| Extensibility | Schema ready for shell targets, RBAC, Postgres |

---

## 14. Future extensions (design for, don’t build yet)

- DeviceCare `due-date-assign` job (UI-only)  
- Slack/email alert when job fails N times  
- Multi-user RBAC  
- Postgres + multi-instance workers with advisory locks  
- Shell/webhook chain steps beyond HTTP  
- Export/import jobs & workflows as JSON (GitOps)  
- Human-in-the-loop canvas nodes  
- Sub-workflows  

---

## 15. Documentation deliverables

| Doc | Content |
|---|---|
| `README.md` | Runbooks: first boot, import DeviceCare, crontab cutover, AI/Canvas flags |
| `ARCHITECTURE.md` | Web vs worker, locking, encryption, AI/Canvas boundaries |
| `REQUIREMENTS-AND-ARCHITECTURE.md` | This document (source of truth for scope) |
| `scheduler-app-build-prompt.md` | Original brief (core engine); keep aligned |
| `agents/opscron-tools.md` | Tool/API schema for Cursor agents (P4) |
| Cursor Canvas `opscron-architecture-plan` | Visual plan / architecture overview beside chat |

---

## 16. Decisions log

| Decision | Choice | Rationale |
|---|---|---|
| Product name | **OpsCron** (working) | Clear ops intent |
| Stack | Next.js App Router + Prisma + SQLite + Tailwind | Fast self-host beside DeviceCare |
| Cron library | **croner** (preferred) | Explicit IANA timezones |
| Overlap | Skip | Simplest safe v1 |
| Due detection | DB-backed poll ~30s | Restart-friendly |
| AI | Proposal/apply gated; stub provider | Safe, testable |
| Canvas | Phased after core; React Flow | Avoid blocking DeviceCare cutover |
| DeviceCare coupling | Preset module only | Product-agnostic |

---

## 17. Explicit instructions for implementing agents

1. Create as a **new repository/folder** — do not embed inside DeviceCare.  
2. Implement **P0→P3 before P4/P5**; keep core domain model stable.  
3. Prefer boring, readable code over framework sprawl.  
4. Shared **executor** for Jobs and Canvas HTTP nodes.  
5. Do not hard-code DeviceCare beyond the **import preset**.  
6. Include optional per-job `dryRun`.  
7. Gate AI and Canvas behind env flags.  
8. Never log or return decrypted secrets.  
9. When testing against DeviceCare locally, document `host.docker.internal` / host networking.  
10. Treat this document + the original build prompt as the contract; if they conflict on core cron behavior, prefer the build prompt; if they conflict on AI/Canvas, prefer **this** document.

---

## 18. Summary

OpsCron ships in three capability layers on one architecture:

1. **Core** — multi-project HTTP cron control plane with encrypted secrets and durable history (DeviceCare-ready).  
2. **AI Config Service** — natural language → validated proposals → same APIs (agent-friendly).  
3. **Canvas UX Service** — n8n-style HTTP workflow graphs with shared execution, locking, and secrets.

Cut over DeviceCare crontab after **P3**. Enable AI and Canvas when ops needs orchestration beyond single HTTP jobs.
