# Agent Instructions

This file is the source of truth for any coding agent. working in this repo. Read it before touching code before generating code first Must always read the file name INSTRUCTION_GENERATE_CODE.md before touch/generate code.


Stack is locked unless explicitly changed. Don't propose alternatives without a stated reason. For all the requirement stacks you refer to the different folder for the backend We have different stacks and also for the front end we have different libraries to instal

## Repo layout

```text
OmniChannel/
├── AGENTS.md           # this file
├── INSTRUCTION_GENERATE_CODE.md # instructions before generate code agent
├── README.md
├── data/               # local corpus + download script (payloads gitignored)
├── docs/               # specs, briefs, design notes
├── backend/            # FastAPI service (see backend/AGENTS.md)
└── frontend/           # React SPA (see frontend/AGENTS.md)
``` 

## Dependency policy

1. Never add a dependency without asking Dave first.
2. Every dependency must earn its place. If only a small function is needed, propose implementing that function locally instead.
3. Never run uv add, pip install, or pnpm add without explicit approval.
4. When proposing a package, give the exact pinned version and one sentence explaining why it is better than local code.
5. Pin direct dependencies exactly and commit backend/uv.lock and frontend/pnpm-lock.yaml.
6. Keep [tool.uv] add-bounds = "exact" and exclude-newer = "7 days" in backend/pyproject.toml.
7. Keep savePrefix: "", minimumReleaseAge: 10080, and minimumReleaseAgeStrict: true in frontend/pnpm-workspace.yaml.
8. Install with uv sync --locked and pnpm install --frozen-lockfile.
9. Commands that must only run the existing backend environment use uv run --locked --no-sync.
10. A cooldown exception requires explicit approval, a package/version-specific scope, and an adjacent explanation.

Before adding a runtime dep, answer in the commit message:

1. What exactly does it do that we can't write in <30 lines of clear code?
2. How often does it get used?
3. What's its maintenance / transitive-dep footprint?

Per-stack specifics live in `backend/AGENTS.md` and `frontend/AGENTS.md`.

## Configuration

A single settings module is the source of truth for environment per service (`backend/app/config.py`, `frontend/lib/env.ts`). Do not call `os.getenv` / read `process.env` directly in app code. Do not call `load_dotenv` anywhere. If a third-party SDK reads env vars directly, mirror them in the settings module — don't sprinkle `setdefault` elsewhere.

Fail fast on startup if required config is missing. No silent fallbacks that hide real config errors.

## Code style (universal)

- **Small, obvious functions.** A 15-line function with clear names beats a three-class abstraction.
- **No premature abstraction.** Three similar lines is better than a badly-named base class. Extract when there's a third caller, not a hypothetical one.
- **No error handling for cases that can't happen.** Trust internal callers and framework guarantees. Validate only at boundaries: HTTP input, external APIs, DB writes, untrusted parsing.
- **No backwards-compat shims** unless explicitly asked for.
- **No feature flags** added speculatively.
- **Comments:** explain *why* when non-obvious, never *what*. Remove stale TODOs.
- **Keep files focused.** Prefer small modules.