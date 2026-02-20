# CLAUDE.md — Smart-Home-AI

This file provides guidance for AI assistants (Claude and others) working in this repository. Read it fully before making any changes.

---

## Project Overview

**Smart-Home-AI** is an AI-powered smart home management platform. Its goal is to allow users to monitor, automate, and control smart home devices through natural language interactions and intelligent automation rules.

Core capabilities (planned/in progress):
- Natural language device control ("Turn off the living room lights at sunset")
- Sensor data ingestion and real-time dashboards
- AI-driven automation rules and anomaly detection
- Integration with standard smart home protocols (Matter, Zigbee, Z-Wave, MQTT)
- REST and WebSocket APIs for device communication
- User preference learning and proactive suggestions

---

## Repository Status

This repository is in early initialization. No source code exists yet. When adding code, follow the conventions and structure described below.

---

## Intended Architecture

```
Smart-Home-AI/
├── CLAUDE.md               # This file
├── README.md               # User-facing documentation
├── .env.example            # Environment variable template (never commit .env)
├── docker-compose.yml      # Local development environment
│
├── backend/                # Server-side application
│   ├── src/
│   │   ├── api/            # HTTP/WebSocket route handlers
│   │   ├── services/       # Business logic (device control, AI inference)
│   │   ├── models/         # Data models / ORM entities
│   │   ├── integrations/   # Third-party protocol adapters (MQTT, Zigbee, etc.)
│   │   └── config/         # Configuration loading and validation
│   ├── tests/
│   │   ├── unit/
│   │   └── integration/
│   └── package.json        # or pyproject.toml depending on chosen language
│
├── frontend/               # Web/mobile UI
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   └── lib/
│   └── package.json
│
├── ai/                     # AI/ML components
│   ├── prompts/            # System prompts and prompt templates
│   ├── agents/             # Autonomous agent definitions
│   └── models/             # Fine-tuned model configs or embeddings
│
├── infra/                  # Infrastructure as code
│   ├── terraform/
│   └── k8s/
│
└── docs/                   # Architecture decision records and API docs
    └── adr/
```

---

## Development Workflow

### Branch Naming

| Branch type | Pattern | Example |
|---|---|---|
| Feature | `feature/<short-description>` | `feature/mqtt-adapter` |
| Bug fix | `fix/<issue-id>-short-description` | `fix/42-device-offline-state` |
| AI-assisted | `claude/<session-id>` | `claude/claude-md-abc123` |
| Release | `release/<version>` | `release/1.2.0` |

**Never commit directly to `main`.** All changes go through pull requests.

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short summary>

[optional body]

[optional footer]
```

Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`

Examples:
```
feat(api): add device toggle endpoint
fix(mqtt): handle broker disconnect gracefully
docs(claude): add CLAUDE.md with project conventions
test(services): add unit tests for automation rule engine
```

### Pull Requests

- Title must follow the same Conventional Commits format as commits
- Include a description of what changed and why
- Link any related GitHub issues
- PRs must pass all CI checks before merging
- Require at least one human review for changes to `main`

---

## Commands

Once the project is set up, the following commands are expected to be standard. Update this section as the toolchain is established.

### Backend

```bash
# Install dependencies
npm install                # or: pip install -e ".[dev]"

# Start dev server
npm run dev                # or: uvicorn main:app --reload

# Run tests
npm test                   # or: pytest

# Lint and format
npm run lint               # or: ruff check . && ruff format --check .

# Type check
npm run typecheck          # or: pyright / mypy
```

### Frontend

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build

# Run tests
npm test

# Lint
npm run lint
```

### Docker (local environment)

```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Tear down
docker-compose down
```

---

## Code Conventions

### General

- Keep functions small and focused — each function should do one thing
- Prefer explicit over implicit; avoid clever one-liners that obscure intent
- All public APIs must be documented
- Never hardcode secrets, API keys, or environment-specific values — use `.env` files
- Validate all external input (user input, device data, API responses) at system boundaries

### Naming

| Construct | Convention | Example |
|---|---|---|
| Variables / functions | camelCase (JS/TS) or snake_case (Python) | `deviceStatus` / `device_status` |
| Classes | PascalCase | `DeviceController` |
| Constants | UPPER_SNAKE_CASE | `MAX_RETRY_ATTEMPTS` |
| Files | kebab-case (JS/TS) or snake_case (Python) | `device-service.ts` / `device_service.py` |
| Database tables | snake_case plural | `device_events` |
| Environment variables | UPPER_SNAKE_CASE | `MQTT_BROKER_URL` |

### Security

- Never log sensitive data (tokens, passwords, user PII)
- Sanitize all device names and user inputs before storing or displaying
- Use parameterized queries — never string-concatenate SQL
- Rotate secrets regularly; document secret rotation procedure in `docs/`
- Authentication tokens must be short-lived; use refresh token patterns

### Error Handling

- All async operations must have explicit error handling
- Errors should be logged with context (device ID, user ID, operation) but without PII
- User-facing error messages must be generic — do not expose internal stack traces
- Device communication errors should trigger retries with exponential backoff

### AI / LLM Integration

- Store all system prompts in `ai/prompts/` as versioned text files, not inline strings
- Never include user PII in prompts sent to external LLM APIs
- Log AI requests and responses (without PII) for debugging and audit
- Implement rate limiting on any user-facing AI endpoints
- Treat AI model output as untrusted input — validate before executing device commands

---

## Testing Standards

- **Unit tests**: Cover all service-layer business logic; mock external dependencies
- **Integration tests**: Cover API endpoints and database interactions using a real test database
- **Minimum coverage target**: 80% line coverage for `src/services/` and `src/api/`
- Test files live alongside source in `tests/` mirroring the `src/` structure
- Tests must pass in CI before any PR can be merged

---

## Environment Variables

Create a `.env` file from `.env.example`. Never commit `.env`.

Expected variables (update `.env.example` as new ones are added):

```env
# App
NODE_ENV=development
PORT=3000

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/smarthome

# MQTT Broker
MQTT_BROKER_URL=mqtt://localhost:1883
MQTT_USERNAME=
MQTT_PASSWORD=

# AI Provider
ANTHROPIC_API_KEY=sk-ant-...

# Auth
JWT_SECRET=
JWT_EXPIRY=15m
REFRESH_TOKEN_EXPIRY=7d
```

---

## CI/CD

CI pipeline (to be configured in `.github/workflows/`):

1. **On every pull request**: lint, typecheck, unit tests, integration tests
2. **On merge to `main`**: all PR checks + build Docker image + push to registry
3. **On version tag**: deploy to production environment

---

## AI Assistant Guidelines

When working in this repository as an AI assistant:

1. **Read before writing.** Always read existing files before modifying them. Do not assume file contents.
2. **Follow conventions.** Use the naming, commit, and code style described above.
3. **Minimal changes.** Only change what is necessary to complete the task. Do not refactor surrounding code unless asked.
4. **No secrets.** Never write API keys, passwords, or tokens into source files. Use environment variables.
5. **Test your work.** If tests exist, run them before committing. If adding new functionality, add tests.
6. **Update this file.** When new tooling, commands, or conventions are established, update CLAUDE.md accordingly.
7. **Commit messages.** Always use Conventional Commits format with a meaningful scope and summary.
8. **Branch discipline.** Work only on the branch designated for your session; never push to `main` directly.
9. **Document unknowns.** If you are unsure about the intended behavior of a system, add a comment or ask rather than guessing.
10. **Security first.** Flag any potential security issues immediately; do not implement workarounds that weaken security.

---

## Key Files to Know

| File | Purpose |
|---|---|
| `CLAUDE.md` | This file — AI assistant guidance |
| `README.md` | User-facing project documentation |
| `.env.example` | Environment variable reference |
| `docker-compose.yml` | Local development stack |
| `backend/src/api/` | HTTP/WebSocket route handlers |
| `backend/src/services/` | Core business logic |
| `ai/prompts/` | LLM system prompts (versioned) |
| `docs/adr/` | Architecture Decision Records |

---

*Last updated: 2026-02-20. Update this file whenever project structure, tooling, or conventions change.*
