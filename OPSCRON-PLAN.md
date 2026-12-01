# OpsCron — Implementation Plan

**Product:** OpsCron  
**Repo:** [ashrestha-saga/SchedulerApp](https://github.com/ashrestha-saga/SchedulerApp)  
**Status:** Planning complete · implementation not started  
**Related docs:** `REQUIREMENTS-AND-ARCHITECTURE.md` (full requirements), `scheduler-app-build-prompt.md` (core engine brief)

---

## 1. Mission

Self-hosted ops control plane that owns *when* HTTP jobs run. Target apps (DeviceCare first) expose authenticated job endpoints; OpsCron stores schedules, secrets, history, and later AI-assisted config + visual workflows.

**Ship order:** Core scheduler (DeviceCare cutover) → AI Config → Canvas UX.

---

## 2. Decisions to lock before P0

| Decision | Options | Recommendation | Owner |
|---|---|---|---|
| Product name | OpsCron / Chronos / JobDeck | **OpsCron** | Locked in this plan |
| Database | SQLite vs Postgres | **SQLite** for v1 (same server as DeviceCare); schema Postgres-ready | Confirm |
| DeviceCare reachability | localhost / Docker / private IP | Document real `baseUrl` + Docker `host.docker.internal` if needed | Ops |
| Bootstrap secrets | Who sets keys | Generate `SCHEDULER_SECRET_KEY` + `SESSION_SECRET`; set `ADMIN_EMAIL` / `ADMIN_PASSWORD` on first boot | Ops |

---

## 3. Open product decisions (resolve during build)

| Topic | Options | Default if unset |
|---|---|---|
| Project delete | Cascade vs block if jobs/secrets exist | **Block** if children exist |
| DeviceCare import idempotency | Skip existing keys vs overwrite | **Skip** existing keys; create missing only |
| Due detection | Persist `nextRunAt` vs compute each tick | **Persist `nextRunAt`** after each run/edit |
| AI provider (P4) | OpenAI / Anthropic / stub-only | **Stub** until key provided; real provider behind flag |
| Canvas IF (P5) | HTTP status only vs JSONPath | **Status + simple JSONPath** |
| SSRF allowlist | Global vs per-project | **Global allowlist** env + optional per-project hosts |

---

## 4. Release trains

```text
Train A — Core Scheduler     P0–P3   MUST SHIP FIRST (DeviceCare cutover)
Train B — AI Config Service  P4      After CRUD APIs stable
Train C — Canvas UX Service  P5–P6   After single-job engine proven
Train D — Platform polish    P7      Alerts, RBAC, Postgres HA docs
```

---

## 5. Phase plan

| Phase | Train | Deliverable | Exit criteria |
|---|---|---|---|
| **P0** | A | Prisma schema, AES-GCM secret box, seed admin, health | Migrate DB; login seed; encrypt unit test |
| **P1** | A | Projects + secrets + jobs CRUD API + basic UI | Manual project/secret/job create works |
| **P2** | A | Worker + JobRun + Run now + dashboard | Schedule + manual runs persist; heartbeat warning |
| **P3** | A | DeviceCare import + Docker/systemd + README + ARCHITECTURE | Six jobs imported; compose up; crontab cutover doc |
| **P4** | B | AI Config Service + Assistant; next-run preview; SSRF; dryRun UX | NL → proposal → apply; `AI_ENABLED` flag |
| **P5** | C | Workflow domain + React Flow editor + workflow worker | Cron → HTTP → IF → HTTP end-to-end |
| **P6** | C | AI→workflow proposals; templates; Job→workflow helper | Prompt builds multi-step flow |
| **P7** | D | Alerts, RBAC, Postgres HA docs, JSON export | Documented; feature-flagged |

### P0–P3 build order (core)

1. Scaffold Next.js + TypeScript + Tailwind + Prisma  
2. Schema + migrations (User, Project, Secret, Job, JobRun, SchedulerMeta)  
3. Crypto + session auth + admin seed  
4. API routes  
5. Minimal admin UI  
6. Shared `executeHttpJob()`  
7. Worker + DB locks + overlap skip  
8. Dashboard  
9. DeviceCare preset + deploy docs  

---

## 6. Architecture (summary)

```text
Operators / AI agents
        │
        ▼
┌─────────────────────────────┐
│ scheduler-web (Next.js)     │  UI, REST, AI, Canvas editor
│           │                 │
│           ▼                 │
│     SQLite / Postgres       │
│           ▲                 │
│ scheduler-worker ───────────┘  due poll, locks, HTTP (+ workflows)
└─────────────┬───────────────┘
              │ Bearer / x-cron-secret
              ▼
     DeviceCare / other targets
```

| Piece | Role |
|---|---|
| **Web** | Login, CRUD, Run now, dashboard, AI proposals, Canvas UI |
| **Worker** | Tick ~30s, per-job lock, execute, JobRun / WorkflowExecution, `lastTickAt` |
| **Crypto** | AES-GCM secrets; never return plaintext after save |
| **Presets** | DeviceCare import only — no hard-coding elsewhere |

**Stack:** Next.js App Router, Prisma, SQLite (v1), Tailwind, `croner`, Docker Compose sibling to DeviceCare.

---

## 7. Capability pillars

### A — Core HTTP scheduler (P0–P3)

- Multi-project targets  
- Configurable jobs (URL, method, headers, body, cron, timezone, enable, dryRun)  
- Encrypted secrets; Run now; durable history  
- Overlap: skip if still running  
- DeviceCare six-job import  

### B — AI Config Service (P4)

- `POST /api/ai/configure` → validated proposal → apply via domain APIs  
- Modes: `job` / `preset` / `workflow` (after Canvas)  
- No plaintext secrets in prompts; `AiAction` audit  
- Stub provider + `AI_ENABLED` flag  
- Agent tool schema: `agents/opscron-tools.md`  

### C — Canvas UX Service (P5–P6)

- React Flow editor (n8n-like, HTTP-first — not Cursor IDE Canvas)  
- Nodes: `trigger.cron`, `trigger.manual`, `http.request`, `logic.if`, `logic.switch`, `data.set`, `flow.wait`  
- Shared HTTP executor with Jobs  
- `CANVAS_ENABLED` flag  

---

## 8. Gaps tracker

### Blocking / confirm before P0

- [ ] Confirm SQLite on DeviceCare server (or switch to Postgres)  
- [ ] Real DeviceCare `baseUrl` + network path for worker  
- [ ] Who generates/stores `SCHEDULER_SECRET_KEY` and admin password  

### Spec defaults (above) — still confirm

- [ ] Project delete = block if children  
- [ ] Import = skip existing keys  
- [ ] Persist `nextRunAt`  
- [ ] AI stub-first; Canvas IF = status + simple JSONPath  
- [ ] Global SSRF allowlist  

### Doc / repo (create during phases)

- [ ] Expand `README.md` into real runbook (P3)  
- [ ] Add `ARCHITECTURE.md` (P3)  
- [ ] Add `.gitignore`, Compose/systemd (P3)  
- [ ] Add `agents/opscron-tools.md` (P4)  
- [ ] Keep build prompt ↔ requirements aligned  

### Implementation (all open)

- [ ] P0 scaffold  
- [ ] P1 CRUD + UI  
- [ ] P2 worker + dashboard  
- [ ] P3 DeviceCare import + deploy  
- [ ] P4 AI  
- [ ] P5–P6 Canvas  
- [ ] P7 platform polish  

### Intentionally deferred (not gaps)

Multi-leader HA, full n8n connectors, RBAC, Slack alerts, shell targets — P7 / later.

---

## 9. Acceptance gates

### Core (cutover-ready after P3)

- Create project with DeviceCare base URL  
- Store encrypted `CRON_SECRET`; bind to jobs  
- Import creates six DeviceCare jobs  
- Worker schedule fire + Run now (`manual`)  
- Failures on dashboard; disable stops schedule  
- No parallel double-fire; second project with zero code change  
- README covers crontab cutover  

### AI (P4)

- Prompt → proposal → apply; invalid cron rejected  
- Stub works without external API; `AI_ENABLED=false` clean  

### Canvas (P5+)

- Workflow with ≥2 HTTP nodes + IF; step runs; overlap skip  
- `CANVAS_ENABLED=false` hides UI and ticks  

---

## 10. Env (target)

```bash
DATABASE_URL=file:./data/scheduler.db
SCHEDULER_SECRET_KEY=...
SESSION_SECRET=...
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=...          # first boot seed only
PORT=3100
AI_ENABLED=false
CANVAS_ENABLED=false
```

---

## 11. Next action

1. Confirm decisions in §2–§3 (or accept defaults).  
2. Start **P0**: Next.js + Prisma scaffold, secret box, admin seed, health.  
3. Do not start AI/Canvas until P3 exit criteria pass.

---

## 12. Doc map

| File | Role |
|---|---|
| `OPSCRON-PLAN.md` | This plan — phases, gaps, decisions |
| `REQUIREMENTS-AND-ARCHITECTURE.md` | Full requirements, APIs, feature IDs |
| `scheduler-app-build-prompt.md` | Original core engine brief |
| `README.md` | Runbook (expand at P3) |
| `ARCHITECTURE.md` | Web vs worker deep dive (add at P3) |
