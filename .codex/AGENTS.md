# Codex AI Dev Toolkit

This supplements the root `AGENTS.md` with Codex-specific guidance.

## Model Configuration

The project-local `.codex/config.toml` **does not pin** `model` or `model_provider` — Codex uses its current built-in default. Override per-session with `codex -m <model>` or pin in `~/.codex/config.toml` for global defaults.

Multi-agent role files (`.codex/agents/*.toml`) explicitly set `model = "gpt-5.4"`. The reviewer role uses high reasoning effort; explorer and docs-researcher use medium.

## Skills Discovery

Skills are auto-loaded from `.agents/skills/`. Each skill contains:

- `SKILL.md` — Detailed instructions and workflow
- `agents/openai.yaml` — Codex interface metadata

Available skills (15 — reusable development-toolkit set):

- agent-introspection-debugging — Debug agent behavior, routing, and prompt boundaries
- api-design — REST API design patterns for target projects
- backend-patterns — API design, database, caching for target projects
- code-reviewer — Expert code review for quality, security, and maintainability
- coding-standards — Universal coding standards
- deep-research — Multi-source research with Exa and optional Firecrawl MCPs
- documentation-lookup — Up-to-date library and framework docs via Context7 MCP
- codex-workflow — Development conventions and maintenance workflow for this toolkit
- frontend-patterns — React/Next.js patterns for target projects
- nextjs-turbopack — Next.js 16+ and Turbopack incremental bundling for target projects
- security-review — Comprehensive security checklist
- strategic-compact — Context management
- tdd-workflow — Test-driven development with 80%+ coverage
- typescript-reviewer — TypeScript/JavaScript review: type safety, async, security
- verification-loop — Build, test, lint, typecheck, security

## MCP Servers

Six MCP servers are defined project-local in `.codex/config.toml`:

| Server                | Auth / Notes                                                                               |
| --------------------- | ------------------------------------------------------------------------------------------ |
| `github`              | Token pulled via `gh auth token` at launch — no static secret in config                    |
| `context7`            | No auth needed; `@upstash/context7-mcp` package                                            |
| `exa`                 | Requires `EXA_API_KEY` in env (https://dashboard.exa.ai/api-keys); silent no-op without it |
| `memory`              | Local; `@modelcontextprotocol/server-memory`                                               |
| `playwright`          | Local; runs with `--extension`                                                             |
| `sequential-thinking` | Local; reasoning helper                                                                    |

Add heavier servers (Supabase, Firecrawl, Cloudflare etc.) to `~/.codex/config.toml` for global defaults, or uncomment the templates at the bottom of `.codex/config.toml` for project-local use.

## External Action Boundaries

Treat networked tools as read-only by default. Search, inspect, and draft freely within the user's requested scope, but require explicit user approval before posting, publishing, pushing, merging, opening paid jobs, dispatching remote agents, changing third-party resources, or modifying credentials.

When approval is ambiguous, produce a local plan or draft artifact instead of taking the external action. Preserve user config and private state unless the user specifically asks for a scoped change.

## Multi-Agent Support

Multi-agent workflows are **enabled** in this project (`[features] multi_agent = true` in `.codex/config.toml`). Three roles are configured:

| Role              | File                                 | Sandbox   | Purpose                                     |
| ----------------- | ------------------------------------ | --------- | ------------------------------------------- |
| `explorer`        | `.codex/agents/explorer.toml`        | read-only | Evidence gathering before edits             |
| `reviewer`        | `.codex/agents/reviewer.toml`        | read-only | Correctness, security, missing-tests review |
| `docs-researcher` | `.codex/agents/docs-researcher.toml` | read-only | API and release-note verification           |

Use `/agent <role>` inside Codex CLI to dispatch a child agent. Role limits: `max_threads = 6`, `max_depth = 1`.

## Security Enforcement

Security enforcement is instruction-based:

1. Always validate inputs at system boundaries
2. Never hardcode secrets — use environment variables (this project: `OPEN_AI_SECRET`, `OPEN_ROUTER_API_KEY`, `GOOGLE_API_KEY`, `XAI_API_KEY`, `ANTHROPIC_API_KEY`, JWT/cookie secrets)
3. Run `yarn audit` before committing
4. Review `git diff` before every push
5. Check `.codex/config.toml` sandbox defaults before copying this toolkit into a target project
