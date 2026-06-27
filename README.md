# Codex AI Dev Toolkit

Reusable AI-assisted development setup for Codex.

This folder is meant to be copied into other software projects when you want a
stronger Codex/AI-agent workflow: skills, review checklists, coding rules,
multi-agent roles, and MCP configuration.

## What Is Inside

### `.agents/skills`

Project-local skills used by Codex during development.

Most useful skills:

- `code-reviewer` - general code review checklist for correctness, security,
  maintainability, and missing tests.
- `typescript-reviewer` - TypeScript/JavaScript-specific review for type
  safety, async behavior, Node/web security, and idiomatic code.
- `security-review` - checklist for auth, secrets, user input, APIs, payment,
  and sensitive features.
- `tdd-workflow` - test-first development workflow.
- `verification-loop` - repeatable verification before finishing work.
- `frontend-patterns` - React/Next.js UI guidance.
- `backend-patterns` - Node/Next.js API and server-side patterns.
- `api-design` - REST API structure, pagination, errors, status codes.
- `documentation-lookup` - use current docs through Context7 instead of stale
  memory.
- `deep-research` - research workflow using search/documentation tools.

These skills are intentionally broad and can be reused in many TypeScript,
Next.js, Node.js, and full-stack projects.

### `.codex`

Codex configuration and project-local agent setup.

Important files:

- `.codex/config.toml` - MCP server config, sandbox defaults, profiles, and
  multi-agent role wiring.
- `.codex/agents/explorer.toml` - read-only codebase exploration role.
- `.codex/agents/reviewer.toml` - read-only review role.
- `.codex/agents/docs-researcher.toml` - documentation verification role.
- `.codex/rules/common/*` - general development rules.
- `.codex/rules/typescript/*` - TypeScript-specific rules.
- `.codex/AGENTS.md` - Codex-specific notes for the setup.

### `AGENTS.md`

Root instructions for AI agents working in a repository.

Use this as a template, not as a final file. Adapt it for each target project.

## How To Use In Another Project

Copy the files into the root of a target repository:

```bash
cp -R .agents .codex AGENTS.md /path/to/your/project/
```

Then edit the copied `AGENTS.md`:

- replace project name and folder structure;
- update build/test/dev commands;
- remove references to old source projects, products, clients, or domains;
- adjust the technology stack;
- update testing expectations to match the real project;
- keep only skills that make sense for that project.

## Things To Review Before Reuse

In `.codex/config.toml`:

- remove MCP servers you do not use;
- confirm whether `github`, `exa`, `context7`, `playwright`, `memory`, and
  `sequential-thinking` should be enabled;
- check sandbox and approval policy defaults;
- update notification command if `terminal-notifier` is not installed.

In `.codex/agents/*.toml`:

- confirm the configured model names are available in your Codex environment;
- keep roles read-only unless you intentionally want subagents to edit files.

In `.agents/skills/codex-workflow`:

- keep it when you want toolkit-specific maintenance conventions;
- rewrite it if the target project has its own workflow conventions.

## Recommended Minimal Set

For most TypeScript/Next.js projects, keep:

- `.agents/skills/code-reviewer`
- `.agents/skills/typescript-reviewer`
- `.agents/skills/security-review`
- `.agents/skills/tdd-workflow`
- `.agents/skills/verification-loop`
- `.agents/skills/documentation-lookup`
- `.agents/skills/frontend-patterns`
- `.agents/skills/backend-patterns`
- `.agents/skills/api-design`
- `.codex/agents`
- `.codex/rules`
- `.codex/config.toml`
- `AGENTS.md`

## Why This Is Useful

This setup gives AI coding sessions more structure:

- consistent review behavior;
- repeatable verification steps;
- better security hygiene;
- project-local coding standards;
- reusable specialist roles for exploration, review, and docs research;
- less reliance on ad hoc prompting in every session.

It is not tied to a specific source project as long as you update the
project-specific instructions before using it elsewhere.
