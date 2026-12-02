# Frontend — Agent Instructions

## 1. Project Context

This is the frontend of **OmniChannel CRM**, a React single-page application (SPA).

Read `../AGENTS.md` for universal project rules. This file contains frontend-specific instructions only.

The frontend is responsible for:
- Unified inbox across connected communication channels.
- Conversation and message interfaces.
- Contact management.
- Agent dashboards and settings.
- Sending messages through the backend API.
- Displaying real-time updates.

## 2. Architecture & Stack

- **React + TypeScript:** UI development. TypeScript strict mode is required.
- **Vite:** Development server and build tool.
- **PNPM:** Package manager.
- **React Router:** Client-side navigation.
- **Tailwind CSS:** Styling.
- **shadcn/ui:** UI components and primitives.
- **Supabase Auth:** User authentication.
- **Native WebSocket API:** Real-time communication.

This is a plain React SPA, NOT Next.js.

Do not introduce SSR, server components, file-based routing, or a separate Node.js application server.

## 3. Package Management

Use PNPM exclusively.

```bash
pnpm install
pnpm add <package>
pnpm add -D <package>
pnpm remove <package>
pnpm dev
pnpm build
```

Rules:
- Keep `pnpm-lock.yaml` committed.
- Never use npm or Yarn.
- Do not introduce `package-lock.json` or `yarn.lock`.
- Respect the 7-day minimum package release age configured in `.npmrc`.
- Only override the release-age restriction when genuinely necessary and explain why.
- Check existing dependencies and browser APIs before installing new packages.

## 4. Backend Integration

The frontend communicates with the separate Python FastAPI backend through REST APIs and WebSockets.

**API base URL:** `VITE_API_BASE_URL`

Use the existing API client:

- `src/lib/http.ts`
- `src/lib/api.ts`

Always use the existing `api.get/post/put/patch/delete` methods from `@/lib/api` for HTTP requests.

The API client handles:
- Base URL configuration.
- JSON communication.
- Supabase bearer-token injection.
- Request timeouts.
- Typed `ApiError` responses.
- Network error identification.

Never create another HTTP client or call backend endpoints directly from components.

Never pass authentication tokens through component props.

## 5. Authentication & Environment

- Authentication uses Supabase email authentication.
- The API client automatically attaches the Supabase bearer token.
- Backend authorization remains the responsibility of the backend.
- Never expose Supabase service-role keys or private credentials in frontend code.

Access environment variables through:

`src/lib/env.ts`

Do not access `import.meta.env` directly inside components or other modules.

Only use the `VITE_` prefix for values intentionally exposed to the browser.

## 6. State & Data Management

| Requirement | Preferred approach |
|---|---|
| Server data | Existing API client and TanStack Query, if configured |
| Local component state | React `useState` / `useReducer` |
| Shared UI state | Existing state solution or React Context |
| Forms | Native forms and `FormData` first |
| Validation | Add a schema library when needed |

Do not introduce Zustand, Redux, Jotai, or another state library without a concrete requirement.

Do not duplicate server data across multiple state-management systems.

## 7. Styling & Components

- Use Tailwind CSS for styling.
- Use shadcn/ui for available UI primitives.
- Follow existing global design tokens in `src/index.css`.
- Keep imports consistent with the `@/*` alias.
- Do not introduce CSS Modules, styled-components, or Emotion.
- Do not recreate existing shadcn/ui components manually.

Add shadcn/ui components using:

```bash
pnpm dlx shadcn@latest add <component>
```

## 8. Code Quality

- TypeScript strict mode is mandatory.
- Avoid `any`; use `unknown` and narrow types.
- Keep components small and focused.
- Prefer composable functions over premature abstractions.
- Keep one component per file.
- Separate presentation from API communication and business logic.
- Follow existing naming and folder conventions.
- Inspect existing implementations before creating replacements.

## 9. Real-Time Communication

Use the browser's native WebSocket API to communicate with FastAPI.

The frontend must handle:
- Connection lifecycle.
- Authentication.
- Incoming event validation.
- Reconnection and error handling.
- UI updates when messages or conversation statuses change.

Do not use Socket.IO unless the backend explicitly implements a compatible Socket.IO server.

Never invent WebSocket endpoints, event names, or payload formats. Inspect the backend implementation or API contract first.

## 10. Testing & Verification

The project currently does not have an automated frontend test suite.

Do not introduce Vitest, Playwright, Cypress, or frontend test files unless project instructions explicitly change.

Verify changes using:

```bash
pnpm tsc --noEmit
pnpm lint
```

Also perform manual browser verification of affected functionality.

## 11. Non-Negotiable Rules

1. Never invent backend endpoints, database fields, WebSocket events, or API response structures.
2. Inspect existing code and backend contracts before implementing integrations.
3. Do not introduce dependencies without a clear technical reason.
4. Never bypass the shared API client.
5. Never expose private credentials in browser code.
6. Do not change established architecture without a concrete requirement.
7. If required information is missing, identify the gap instead of guessing.
8. Keep changes focused and consistent with the existing codebase.


