# OmniChannel CRM — Implementation Checklist

Current state: setup skeleton only. No app code, no lockfiles, no `package.json`, and `docs/client-brief.md` is empty on disk.

**Order:** agree the contract first (Phase 1), then run backend (2A) and frontend (2B) in parallel. The backend is the source of truth for endpoints, schemas and WebSocket events — the frontend must never invent them (`frontend/AGENTS.md` §11.1).

**Legend:** `[brief]` = inferred from `backend/.env.example` (Gmail, OpenAI, poller, dashboard), not yet confirmed against the client brief.

> **Gap to close:** save `docs/client-brief.md` before Phase 4, then reconcile every `[brief]` item below.

---

## Phase 0 — Unblock the setup (before any code)

- [x] Save `docs/client-brief.md` with the actual client requirements; re-read before Phase 4.
- [ ] Ask Dave to approve each dependency before adding it (root `AGENTS.md` rule 1).
- [x] Resolve Python version mismatch: `AGENTS.md`/`backend/AGENTS.md` say 3.12+, `backend/pyproject.toml` and `.python-version` say 3.13. Align docs to config or change config.
- [ ] Create `frontend/.npmrc` with `savePrefix=""`, `minimumReleaseAge=10080`, `minimumReleaseAgeStrict=true` (referenced by `frontend/AGENTS.md` but missing).
- [ ] Provision Supabase (PostgreSQL + Auth) and Redis; keep only placeholders in `.env.example`.
- [ ] Fill the empty `frontend/.env.example` with `VITE_API_BASE_URL` and the public Supabase URL / anon key names (never a service-role key).
- [ ] Decide and document the REST base URL and WebSocket URL convention.

## Phase 1 — Shared contract (both tracks agree before building)

- [ ] Internal message schema shared by all channels: sender, recipient, channel, external IDs, body, timestamps, direction, delivery status.
- [ ] REST resource contract: contacts, identities, inboxes, conversations, messages, channel connections, auth/session.
- [ ] WebSocket event names and payload shapes, written from the backend implementation plan.
- [ ] Error/envelope format matching the frontend's typed `ApiError`.
- [ ] Tenant/account isolation rule and role model: Supabase JWT → user → account membership → authorization.
- [ ] Idempotency key rules for inbound webhooks and outbound retries.
- [ ] Record the contract in a single `docs/` file and link it from both tracks.

## Phase 2A — Backend track (modular monolith, FastAPI)

**Foundation**
- [ ] Add pinned dependencies to `backend/pyproject.toml`: FastAPI, Uvicorn, Pydantic, Pydantic Settings, SQLAlchemy, Alembic, asyncpg, HTTPX, Redis, Tenacity, Cryptography, Structlog, Supabase Auth, pytest, pytest-asyncio, Ruff, mypy.
- [ ] Set `[tool.uv] add-bounds = "exact"` and `exclude-newer = "7 days"`; generate and commit `backend/uv.lock`.
- [ ] Create `app/core/config.py` as the single settings source; mirror every `.env.example` key; fail fast on missing required values; no `os.getenv()` / `load_dotenv()` in app code.
- [ ] Add Structlog configuration, request IDs and explicit exception handling.
- [ ] Add app entrypoint, Uvicorn run command and a health endpoint.
- [ ] Create package layout: `app/api/`, `app/channels/`, `app/schemas/`, `app/models/`, `app/services/`, `app/repositories/`, `app/workers/`, `app/websockets/`, `app/core/`.

**Data layer**
- [ ] Initialise Alembic and create the first migration; never change schema without a migration.
- [ ] Models: account/tenant, user, contact, identity, inbox, conversation, message, channel connection.
- [ ] Encrypt stored channel credentials with Cryptography.
- [ ] Constraints and dedupe for contacts, conversations and messages.
- [ ] Tenant isolation enforced in repositories; authorization enforced in services.
- [ ] Transactions around writes that must succeed or fail together.

**Core domain**
- [ ] Normalization of platform payloads into the shared message schema.
- [ ] Contact and conversation resolution from normalized messages.
- [ ] Platform-agnostic message service: list, send, status update.
- [ ] Delivery-status tracking that core logic can read without knowing the channel.

**Channel adapters** (one per platform, inside `app/channels/`)
- [ ] WhatsApp adapter — webhook validation, parse, normalize, send, errors, delivery status.
- [ ] Facebook Messenger adapter — same five responsibilities.
- [ ] Instagram adapter — same five responsibilities.
- [ ] TikTok adapter — same five responsibilities.
- [ ] Website Chat adapter — same five responsibilities.
- [ ] `[brief]` Gmail adapter (polling) — confirm scope from brief before building.
- [ ] Verify no platform-specific field leaks into services or schemas.

**Realtime, jobs and security**
- [ ] Authenticated WebSocket endpoint in `app/websockets/`, scoped per tenant.
- [ ] Emit events on new messages and status changes.
- [ ] Redis-backed workers for polling and outbound delivery; Tenacity backoff, timeouts, rate-limit handling.
- [ ] Idempotency enforced on webhook ingestion and outbound retries.
- [ ] Supabase Auth JWT verification in FastAPI dependencies; authorization on every route.
- [ ] `[brief]` LLM classifier/agent using `CLASSIFIER_MODEL` / `AGENT_MODEL`.
- [ ] `[brief]` Dashboard basic auth using `DASHBOARD_USERNAME` / `DASHBOARD_PASSWORD`.

**Verification**
- [ ] Unit tests per module; mock external services at the service boundary; mark live tests `@pytest.mark.integration`.
- [ ] `uv sync --locked`
- [ ] `uv run --locked --no-sync pytest -m "not integration"`
- [ ] `uv run --locked --no-sync ruff check .` and `ruff format --check .`
- [ ] `uv run --locked --no-sync mypy .`

## Phase 2B — Frontend track (React SPA, in parallel)

**Foundation**
- [ ] Scaffold Vite + React + TypeScript in `frontend/` with strict mode; commit `pnpm-lock.yaml`.
- [ ] Install Tailwind CSS and initialise shadcn/ui; define tokens in `src/index.css`.
- [ ] Configure React Router and the `@/*` import alias.
- [ ] Add `src/lib/env.ts`; all env access goes through it.
- [ ] Add `src/lib/http.ts` and `src/lib/api.ts`: base URL, JSON, Supabase bearer injection, timeouts, typed `ApiError`.
- [ ] Add Supabase email auth; never expose private keys or pass tokens through props.

**Features**
- [ ] App shell: navigation, channel filter, account context.
- [ ] Unified inbox listing conversations across all connected channels.
- [ ] Conversation thread view with message history and status.
- [ ] Message composer sending through `api.post` only.
- [ ] Contact list, detail and create/edit.
- [ ] Agent dashboard (queues/counts, assignment).
- [ ] Settings page for channel connections.
- [ ] Native WebSocket client: connection lifecycle, auth, event validation, reconnect, error handling and UI updates.
- [ ] Loading, empty and error states; keyboard-accessible controls.

**Verification**
- [ ] No new HTTP client, no direct `import.meta.env`, no extra state library.
- [ ] `pnpm install --frozen-lockfile`
- [ ] `pnpm tsc --noEmit`
- [ ] `pnpm lint`
- [ ] `pnpm build`
- [ ] Manual browser check of affected screens (no frontend test framework per `frontend/AGENTS.md`).

## Phase 3 — Integration

- [ ] Replace any mocked data with the real API client calls.
- [ ] End-to-end happy path: inbound webhook → normalized message → inbox → agent reply → delivery status update.
- [ ] Verify tenant isolation with two accounts against both REST and WebSocket.
- [ ] Verify WebSocket reconnect after network drop.
- [ ] Confirm webhook replay does not create duplicate messages.
- [ ] Secret scan: no credentials in frontend code or committed files.

## Phase 4 — Client brief acceptance

- [ ] Map every client acceptance criterion to a checklist item or test; mark anything unimplemented.
- [ ] `[brief]` Confirm Gmail polling, LLM classification/agent behaviour and dashboard auth against the saved brief.
- [ ] Fill `README.md` with setup, environment, migration, run and verification commands.
- [ ] Final full verification: backend checks + `pnpm tsc --noEmit`, `pnpm lint`, `pnpm build`.

---

Skipped: feature design details that should come from `docs/client-brief.md`, and any dependency not yet approved by Dave. Risk: the checklist may miss brief-specific features until that file is saved and reconciled in Phase 4.
