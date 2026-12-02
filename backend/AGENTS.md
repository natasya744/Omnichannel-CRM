# Backend — Agent Instructions

## 1. Project Context

This is the backend of **OmniChannel CRM**, built with Python 3.12+ and FastAPI.

**Architecture:** Modular monolith with channel-specific adapters.

**Database:** PostgreSQL (Supabase-hosted).

The backend owns:
- REST APIs and webhook endpoints.
- Contacts, identities, inboxes, conversations, and messages.
- Channel integrations and message delivery.
- Authentication and authorization.
- Background jobs, retries, and real-time events.
- Database operations and business logic.

## 2. Core Stack

- FastAPI — API framework.
- Uvicorn — ASGI server.
- Pydantic — validation and serialization.
- Pydantic Settings — configuration.
- SQLAlchemy — database ORM.
- Alembic — database migrations.
- asyncpg — asynchronous PostgreSQL driver.
- HTTPX — asynchronous external API client.
- Redis — caching and task infrastructure.
- Tenacity — controlled retries.
- Cryptography — sensitive credential encryption.
- Structlog — structured logging.
- Supabase Auth — user authentication.

Use existing dependencies whenever possible. Do not install additional libraries without a clear technical requirement.

## 3. Architecture Rules

Follow a modular monolith architecture.

Keep responsibilities separated:

- `api/` — HTTP routes and webhook endpoints.
- `channels/` — platform-specific integrations and adapters.
- `schemas/` — request, response, and internal data contracts.
- `models/` — database models.
- `services/` — business logic.
- `repositories/` — database access.
- `workers/` — background processing.
- `websockets/` — real-time communication.
- `core/` — configuration, security, and shared infrastructure.

Follow existing repository conventions. Do not create duplicate modules or restructure the project without a concrete reason.

## 4. Channel Integration

Supported integration targets include:
- WhatsApp
- Facebook Messenger
- Instagram
- TikTok
- Website Chat

Do not assume every platform API is available or authorized.

Each channel must have its own adapter responsible for:
- Receiving and validating webhooks.
- Parsing platform-specific payloads.
- Normalizing incoming messages.
- Sending outgoing messages.
- Handling platform-specific errors and delivery statuses.

**Critical rule:** Channel-specific payloads must never leak into core business logic.

All adapters must translate platform data into shared internal schemas before calling the message service.

Core services must remain independent of individual messaging platforms.

Never invent API endpoints, credentials, webhook formats, permissions, or platform capabilities. Inspect official documentation and existing integration code first.

## 5. Database & Data Integrity

- Use SQLAlchemy for database operations.
- Use Alembic for schema migrations.
- Never modify production schema without a migration.
- Preserve existing relationships and data constraints.
- Use transactions for operations that must succeed or fail together.
- Enforce tenant/account isolation and authorization.
- Use idempotency for webhook processing and outbound message retries.
- Prevent duplicate contacts, conversations, and messages where applicable.

Never assume database fields or relationships exist. Inspect the actual models and migrations first.

## 6. Code Standards

- Use type hints for public functions and module-level interfaces.
- Use `async def` for request handlers and I/O service functions.
- Use asynchronous I/O for network and database operations.
- Never block the event loop with synchronous network or database calls.
- Keep functions focused and modules maintainable.
- Validate external input at system boundaries using Pydantic.
- Validate external API responses when parsing them.
- Trust internal typed interfaces; avoid unnecessary repeated validation.
- Handle errors explicitly. Never silently swallow exceptions.

## 7. Configuration & Security

`app.config.settings` is the single source of truth for application configuration.

Rules:
- Never call `os.getenv()` inside application code.
- Never call `load_dotenv()` inside application code.
- Add environment variables through the central configuration module.
- Mirror environment variables in `config.py` only when a third-party SDK requires direct environment access.
- Fail fast at startup when required configuration is missing.
- Never hardcode credentials, API keys, or secrets.
- Encrypt stored integration credentials.
- Verify Supabase Auth tokens in FastAPI.
- Enforce authorization on the backend; authentication alone is not authorization.

## 8. Background Jobs & Reliability

Use Redis and background workers when asynchronous processing requires them.

Use Celery only when a dedicated worker or task queue is justified.

For external API operations:
- Apply controlled timeouts.
- Retry only transient failures.
- Use exponential backoff where appropriate.
- Respect platform rate limits.
- Use idempotency to prevent duplicate operations.
- Log failures and delivery status.

Never retry non-idempotent operations blindly.

## 9. Testing & Code Quality

Use:
- pytest
- pytest-asyncio
- Ruff
- mypy

Testing rules:
- Prefer unit tests over integration tests.
- Mock external dependencies at service boundaries.
- Keep the fast test suite independent of networks and live databases.
- Mark integration tests with `@pytest.mark.integration`.
- Integration tests may require real service credentials.
- Keep tests organized by the module being tested.

Run:

```bash
pytest -m "not integration"
ruff check .
ruff format --check .
mypy .
```

Do not claim tests pass unless they have actually been executed.

## 10. Non-Negotiable Rules

1. Inspect existing code before modifying or creating files.
2. Never invent endpoints, schemas, database fields, API behavior, or dependencies.
3. Never bypass the service and repository boundaries without a justified architectural reason.
4. Keep channel-specific logic inside channel adapters.
5. Never expose secrets or credentials.
6. Never bypass authentication, authorization, or tenant isolation.
7. Never modify database schemas without Alembic migrations.
8. Do not introduce unnecessary abstractions or dependencies.
9. Preserve existing functionality unless a change explicitly requires otherwise.
10. If information is missing, investigate or identify the gap instead of guessing.
11. os.getenv / load_dotenv in modules.

## 11. Core Message Architecture

All messaging channels must follow the same internal processing flow.

```text
Incoming Platform Webhook
          |
          v
   Channel Adapter
          |
          v
 Payload Validation
          |
          v
 Message Normalization
          |
          v
    Message Service
          |
          v
 Contact / Conversation
       Resolution
          |
          v
    Repository Layer
          |
          v
       Database
          |
          v
    Real-Time Events
          |
          v
     Frontend Inbox
```

For outgoing messages, follow the reverse responsibility flow:

```text
Frontend Request
       |
       v
    FastAPI
       |
       v
 Message Service
       |
       v
 Channel Adapter
       |
       v
 External Platform API
       |
       v
 Delivery Status Update
```

**Core architectural principle:** The message service must not need to know whether a message originated from WhatsApp, Facebook, Instagram, TikTok, or website chat.