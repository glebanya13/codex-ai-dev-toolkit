# Agent Orchestration

## Available Skills

Project-local skills are located in `.agents/skills/`. Each skill has `SKILL.md` (instructions) and `agents/openai.yaml` (Codex manifest).

| Skill | Purpose | When to Use |
|-------|---------|-------------|
| tdd-workflow | Test-driven development with 80%+ coverage | New features, bug fixes |
| verification-loop | Build, test, lint, typecheck, security pass | Before commits / PRs |
| security-review | Security checklist and vulnerability review | Sensitive code, auth, payment, secrets |
| code-reviewer | General code review (quality, security, maintainability) | After writing/modifying code |
| typescript-reviewer | TypeScript/JS review (type safety, async, Node security) | TypeScript/JS code changes |
| api-design | REST API design patterns | Designing new endpoints/resources |
| backend-patterns | Node/Express patterns, DB, caching | Backend architecture decisions |
| frontend-patterns | React/Next.js patterns | Frontend architecture decisions |
| nextjs-turbopack | Next.js 16+ and Turbopack guidance | Target projects using Next.js |
| documentation-lookup | Up-to-date library docs via Context7 MCP | Looking up library APIs |
| coding-standards | Cross-project coding conventions | General reviews |
| strategic-compact | Context window management | Long sessions, large refactors |
| deep-research | Multi-source cited research | External research tasks |
| agent-introspection-debugging | Self-debugging for AI agent failures | Agent loops/drift/stuck runs |
| codex-workflow | Toolkit maintenance conventions | Maintaining or adapting this toolkit |

## Multi-Agent Roles (Codex)

Defined in `.codex/agents/`. Invoke via `/agent` inside Codex CLI.

| Role | Purpose | Sandbox |
|------|---------|---------|
| explorer | Read-only codebase evidence gathering before edits | read-only |
| reviewer | Correctness, security, missing-tests review | read-only |
| docs-researcher | API/release-note verification | read-only |

## Immediate Skill/Agent Usage

No user prompt needed — pull these in proactively:
1. New feature / bug fix → load **tdd-workflow** skill (write tests first)
2. Code just written/modified → run **verification-loop** + invoke **reviewer** agent
3. Sensitive code (auth, secrets, user input, payments) → load **security-review** skill
4. Library API question → use **documentation-lookup** (Context7 MCP)
5. Before edits in unfamiliar code → invoke **explorer** agent for evidence first

## Parallel Multi-Agent Execution

Use parallel multi-agent execution for independent operations when the current
Codex environment exposes multi-agent tools:

```markdown
# GOOD: Parallel execution
Launch 3 agents in parallel:
1. Agent 1: Security analysis of auth module
2. Agent 2: Performance review of cache system
3. Agent 3: Type checking of utilities

# BAD: Sequential when unnecessary
First agent 1, then agent 2, then agent 3
```

## Multi-Perspective Analysis

For complex problems, use split role sub-agents:
- Factual reviewer
- Senior engineer
- Security expert
- Consistency reviewer
- Redundancy checker
