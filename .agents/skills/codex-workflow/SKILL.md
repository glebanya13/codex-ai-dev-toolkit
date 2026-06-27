---
name: codex-workflow
description: Development conventions and maintenance workflow for the Codex AI Dev Toolkit.
---

# Codex Workflow

Use this skill when maintaining this toolkit repository or adapting it into a
target project.

## When to Activate

- Updating `.codex/` configuration, rules, or agent roles
- Updating `.agents/skills/` content or manifests
- Preparing this toolkit to be copied into another repository
- Reviewing whether instructions are generic, current, and internally
  consistent

## Maintenance Rules

- Keep toolkit instructions generic unless a file is explicitly a target-project
  example.
- Prefer Codex terminology: `AGENTS.md`, skills, MCP servers, and multi-agent
  roles.
- Avoid stale source-project references, old product names, and unavailable
  agent names.
- Keep each skill self-contained: `SKILL.md` for instructions and
  `agents/openai.yaml` for interface metadata.
- Keep role names consistent across `.codex/config.toml`,
  `.codex/agents/*.toml`, and documentation.

## Reuse Workflow

When copying the toolkit into another project:

1. Copy `.agents/`, `.codex/`, and `AGENTS.md`.
2. Rewrite `AGENTS.md` for the target project's real structure, commands, and
   technology stack.
3. Remove unused MCP servers and skills.
4. Confirm credentials and local tools required by `.codex/config.toml`.
5. Run a text search for stale source-project names before committing.

## Verification

For this repository, verification is mostly documentation consistency:

- `find .codex .agents -maxdepth 3 -type f | sort`
- `rg -n "<old project name>|<old agent name>|<old path>" .`
- Review changed Markdown and TOML files manually.

If the toolkit is copied into an application repository, use that repository's
own build, lint, typecheck, and test commands.
