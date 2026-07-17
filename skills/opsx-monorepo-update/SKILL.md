---
name: opsx-monorepo-update
description: Replace generic OpenSpec monorepo placeholders with accurate project-specific context. Use after `opsx-monorepo` has created or repaired `openspec/config.yaml` and `openspec/project-rules.md`, when Codex needs to inspect the actual repository structure, package metadata, docs, OpenSpec specs, and source layout to make `openspec/config.yaml` accurate for the current project.
---

# OPSX Monorepo Update

Use this skill as the evidence pass after the generic `opsx-monorepo` setup exists.

## Purpose

Replace generic `openspec/config.yaml` values with facts from the current repository.

Focus on accuracy for:

- `monorepo.projects[*].id`
- `monorepo.projects[*].path`
- `monorepo.projects[*].label`
- `monorepo.projects[*].focus`
- `monorepo.projects[*].archive_path`
- `monorepo.projects[*].description`
- top-level `context`
- per-artifact `rules`
- examples in `openspec/project-rules.md` when they conflict with configured IDs

## Workflow

1. Locate the OpenSpec root.
   - Prefer the `openspec/` directory that contains the target `config.yaml`.
   - If multiple OpenSpec roots exist, inspect the user's requested path and repository layout before choosing.
   - If ambiguous, ask which OpenSpec root should be updated.

2. Read existing context before editing.
   - Read `openspec/config.yaml`.
   - Read `openspec/project-rules.md` if it exists.
   - Inspect nearby project docs such as `README.md`, `CLAUDE.md`, `.agents/`, package files, lockfiles, Docker files, and CI config.
   - Inspect existing `openspec/specs/**/spec.md` and active `openspec/changes/**` only as needed to infer project boundaries.

3. Identify real projects.
   - Use folder structure, package manifests, framework config, source layout, and deployment files.
   - Prefer existing project names used by the repo over invented labels.
   - Include a `shared` project only when there is real shared infrastructure, cross-project workflow, or recurring transversal change scope.
   - Do not keep sample projects such as `api`, `app`, `web`, or `admin` unless they match the actual repo.

4. Replace generic project metadata.
   - Replace placeholder descriptions like `Backend service` or `Frontend application`.
   - Replace generic focus values like `Backend, API, Database` with concrete technologies and domains found in the repo.
   - Keep `archive_path` only when it is intentionally configured or clearly matches an existing archive folder.
   - Use paths relative to the OpenSpec root location, not necessarily the workspace root.

5. Update top-level `context`.
   - Describe the real monorepo structure.
   - List the actual technology stack, runtime versions, framework versions, storage/database/auth/deployment details when discoverable.
   - Record project conventions that matter for future OpenSpec work: test commands, formatting, commit scopes, deployment constraints, and integration boundaries.
   - Remove generic boilerplate that is no longer accurate.

6. Update `rules`.
   - Keep general OpenSpec monorepo rules from the main skill.
   - Add project-specific artifact guidance only when it is factual and useful.
   - Ensure `tasks` rules require project-scoped task prefixes that match configured project IDs.
   - Preserve unrelated existing rules unless they conflict with the real project context.

7. Keep `project-rules.md` aligned.
   - If `project-rules.md` contains generic project examples that now conflict with `config.yaml`, update those examples to refer to configured project IDs generically or accurately.
   - Preserve the rule that `config.yaml` is the source of truth.
   - Preserve OpenSpec mechanics: `openspec status --json`, `openspec instructions --json`, and CLI-driven artifact generation.

8. Validate.
   - Confirm `openspec/config.yaml` is valid YAML when a parser is available.
   - Confirm every `monorepo.projects[*].path` exists or is intentionally future-facing and documented.
   - Confirm every `archive_path`, when present, is relative to the OpenSpec root.
   - Confirm `context` no longer contains stale generic sample data.
   - Summarize the concrete facts used and any assumptions left for the user.

## Accuracy Heuristics

- Package managers and lockfiles identify project boundaries.
- Framework config files identify project roles.
- Docker Compose, CI, deployment, and environment files often reveal runtime services and integration points.
- Existing OpenSpec specs reveal capability names, but source code and package metadata should carry more weight for stack details.
- Prefer "unknown, ask user" over writing confident but unsupported metadata.

## Editing Constraints

- Do not rewrite the whole config if a targeted YAML edit is enough.
- Do not delete user-specific comments or rules unless they are demonstrably stale.
- Do not invent version numbers or deployment details.
- Do not change normal OpenSpec folder structure except to fix missing required folders requested by the user.
- Do not archive, sync, or apply OpenSpec changes as part of this context update unless the user explicitly asks.
