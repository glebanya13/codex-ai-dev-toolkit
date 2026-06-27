# Repository Guidelines

## Project Purpose

This repository is a reusable Codex/AI development toolkit, not an application
runtime. It contains project-local Codex configuration, agent roles, engineering
rules, and reusable skills that can be copied into other software projects.

Use this repository as the source template for AI-assisted development setup.
When copied into a target project, adapt this `AGENTS.md` to that project's real
stack, commands, folder structure, and testing workflow.

## Project Structure

- `.agents/skills/`: reusable Codex skills. Each skill lives in its own folder
  and uses `SKILL.md` as the main instruction file.
- `.codex/config.toml`: project-local Codex configuration, MCP server setup,
  sandbox defaults, and multi-agent wiring.
- `.codex/agents/`: project-local multi-agent role definitions.
- `.codex/rules/common/`: general engineering rules for coding, review,
  security, testing, workflow, and Git.
- `.codex/rules/typescript/`: TypeScript-specific engineering rules.
- `.codex/AGENTS.md`: Codex-specific notes that supplement this root file.
- `README.md`: human-facing overview and copy/reuse instructions.

This toolkit intentionally has no `src/`, `package.json`, app server, or
top-level build pipeline of its own.

## Working With This Repository

There is no application build or test command at the repository root. For normal
maintenance:

- Edit Markdown, TOML, and skill files directly.
- Keep instructions generic unless a file is explicitly project-specific.
- Check paths after edits with `find .codex .agents -maxdepth 3 -type f`.
- Review changed text with `git diff` before committing.

If you add scripts or package-managed tooling later, document the exact commands
here and in `README.md`.

## Coding And Documentation Style

Use clear, portable instructions that work across projects. Prefer concise
Markdown with concrete paths, command examples, and explicit trigger conditions.

For files in this repository:

- Use 2-space indentation for Markdown lists and TOML examples when indentation
  is needed.
- Keep file and folder names lowercase unless an existing convention requires
  otherwise.
- Use ASCII punctuation unless preserving an existing non-ASCII phrase.
- Avoid referring to a specific product, client, or old source repository unless
  the reference is intentionally part of migration notes.

## Skill Library

Available skills under `.agents/skills/`:

- `agent-introspection-debugging`
- `api-design`
- `backend-patterns`
- `code-reviewer`
- `coding-standards`
- `deep-research`
- `documentation-lookup`
- `codex-workflow`
- `frontend-patterns`
- `nextjs-turbopack`
- `security-review`
- `strategic-compact`
- `tdd-workflow`
- `typescript-reviewer`
- `verification-loop`

Load relevant skills proactively when working in a target project. For this
toolkit repository itself, prefer the smallest applicable skill set and avoid
pretending there is an app runtime to test.

## Engineering Rules

Read these before non-trivial edits:

**Common:**

- `.codex/rules/common/agents.md`
- `.codex/rules/common/code-review.md`
- `.codex/rules/common/coding-style.md`
- `.codex/rules/common/development-workflow.md`
- `.codex/rules/common/git-workflow.md`
- `.codex/rules/common/patterns.md`
- `.codex/rules/common/security.md`
- `.codex/rules/common/testing.md`

**TypeScript-specific:**

- `.codex/rules/typescript/coding-style.md`
- `.codex/rules/typescript/patterns.md`
- `.codex/rules/typescript/security.md`
- `.codex/rules/typescript/testing.md`

TypeScript rules apply to target projects and to any future TypeScript tooling
added to this toolkit. They do not imply this repository currently has a
TypeScript application.

## Multi-Agent Roles

Role definitions live in `.codex/agents/`:

- `explorer`: read-only codebase evidence gathering before edits.
- `reviewer`: read-only correctness, security, and missing-tests review.
- `docs-researcher`: read-only API and release-note verification.

See `.codex/AGENTS.md` for Codex CLI details and MCP server notes.

## Reuse Checklist

When copying this toolkit into another repository:

- Update this `AGENTS.md` for the target repository's real structure.
- Replace build, test, lint, and development commands with real commands.
- Remove stale references to old products, domains, routes, or frameworks.
- Keep only the skills and MCP servers that make sense for that project.
- Confirm `.codex/config.toml` does not require unavailable credentials.
- Review `.agents/skills/codex-workflow` before keeping it.

## Commit And Pull Request Guidelines

Use short conventional-style commit subjects such as `feat: ...`, `fix: ...`,
`docs: ...`, `refactor: ...`, and `maint: ...`. Keep commits focused.

For PRs, include a concise summary, note any changes to Codex configuration or
MCP requirements, and mention whether copied templates need follow-up changes in
target projects.
