---
name: monorepo-context-creation
description: Create or update OpenSpec monorepo context in a repository. Use when Codex needs to inspect or initialize `openspec/`, modify `openspec/config.yaml` with monorepo project metadata, create `openspec/project-rules.md` only when missing or empty of useful context, and preserve the normal OpenSpec workflow while adding monorepo-aware rules.
---

# Monorepo Context Creation

Use this skill to make an existing or new OpenSpec setup monorepo-aware without replacing OpenSpec's own behavior.

## Core Rules

- Treat `openspec/config.yaml` as the source of truth for monorepo project metadata.
- Preserve existing OpenSpec config, schema, rules, context, and comments where practical.
- Create `openspec/project-rules.md` only when it does not exist or contains no useful project context.
- If `openspec/project-rules.md` already contains meaningful context, ask the user whether to preserve and append/update or replace it.
- Keep monorepo logic additive. Do not remove normal OpenSpec behavior, artifact generation, or validation steps.
- Never hardcode project IDs, paths, or archive paths when the repository can be inspected or the user can provide them.

## Workflow

1. Locate the OpenSpec root.
   - Prefer an existing `openspec/` directory in the current repo.
   - If multiple `openspec/` directories exist, identify the likely project root from the user's request and repository layout.
   - If no `openspec/` directory exists, create the minimal required structure: `openspec/`, `openspec/changes/`, and `openspec/specs/`.

2. Ensure `openspec/config.yaml` exists.
   - If missing, create it with `schema: spec-driven`.
   - If present, modify it in place.
   - Use a YAML-aware edit when available. If not, make a conservative text edit and preserve unrelated content.

3. Detect monorepo projects.
   - Inspect top-level folders and package files to identify likely projects.
   - Ask the user for project metadata when detection is ambiguous.
   - For each project, capture `id`, `path`, `label`, `focus`, optional `archive_path`, and `description`.

4. Update `openspec/config.yaml`.
   - Add `monorepo.projects` if missing.
   - Merge new project entries without duplicating existing `id` values.
   - Preserve existing `context` and `rules` blocks.
   - If `context` exists, append a compact monorepo summary only when one is missing.
   - If `rules` exists, add only missing monorepo-oriented rules for proposal, design, and tasks.

5. Create or update `openspec/project-rules.md`.
   - If the file does not exist, create it.
   - If the file exists but is empty or placeholder-only, replace it with the generated rules.
   - If it contains meaningful context, stop and ask: `openspec/project-rules.md already contains context. Should I preserve it and append/update the monorepo rules, or replace it?`
   - Do not overwrite meaningful context without the user's explicit answer.

6. Preserve OpenSpec operation.
   - Ensure the monorepo rules say to keep `openspec status --json`, `openspec instructions --json`, and CLI-driven artifact generation intact.
   - Add project selection and `project_id` persistence rules for new changes.
   - Add archive routing and optional sharding rules for completed changes.
   - Keep all generated rules generic and based on `config.yaml`, not on a specific repository name.

7. Validate the result.
   - Confirm `openspec/config.yaml` parses as YAML if a YAML parser is available.
   - Confirm required folders exist.
   - Confirm `project-rules.md` exists when it should.
   - Summarize changed files and any user decisions that remain.

8. Hand off to project-specific context update.
   - After the generic monorepo structure exists, use `skills/monorepo-context-creation/skills/opsx-monorepo-update/SKILL.md`.
   - Treat that follow-up as the accuracy pass for replacing generic values in `openspec/config.yaml` with facts from the current repository.

9. Recommend the optional OpenSpec flow context step.
   - After setup and project-specific context updates, recommend `skills/monorepo-context-creation/skills/opsx-mr-flow-update/SKILL.md`.
   - Use it to create or update a `context.md` file that persists the OpenSpec monorepo flow for future agents.
   - If `context.md` already contains meaningful context, ask whether to append, replace, or write the flow somewhere else.

## `config.yaml` Target Shape

Use this shape as a guide. Preserve additional existing keys.
For a fuller concrete example based on an existing monorepo setup, read `examples/config.yaml`.

```yaml
schema: spec-driven

monorepo:
  projects:
    - id: api
      path: .
      label: Backend API
      focus: Backend, API, Database
      archive_path: openspec/changes/archive
      description: Backend service
    - id: app
      path: ../app
      label: Frontend App
      focus: Frontend, UI, UX
      description: Frontend application

context: |
  Monorepo structure:
  - api: Backend API at .
  - app: Frontend App at ../app.

rules:
  proposal:
    - Identify project scope early.
    - For transversal changes, list affected projects.
  design:
    - Break down work by project when applicable.
  tasks:
    - Prefix tasks with project scope such as `[api]`, `[app]`, or `[shared]`.
```

## `project-rules.md` Required Content

Generated rules must include these ideas:
For a fuller concrete example based on an existing monorepo setup, read `examples/project-rules.md`.

- Always read `openspec/config.yaml` before OpenSpec propose, new-change, apply, verify, sync, or archive work.
- Detect `monorepo.projects` dynamically.
- For propose/new-change, infer scope when obvious; otherwise ask which configured project the change is for.
- Persist `project_id` in `openspec/changes/<change>/.openspec.yaml`.
- For archive-change, detect transversal scope from `.openspec.yaml`, artifacts, and project impact.
- If transversal, ask whether to shard per project or archive as one piece.
- If sharding, filter `tasks.md` and `design.md` by project `focus` and `label`, duplicate `proposal.md`, and write shard-specific `.openspec.yaml`.
- Resolve archive paths in this order: project `archive_path`, existing `<project.path>/openspec/changes/archive`, then user-provided destination.
- Keep `openspec status --json`, `openspec instructions --json`, and CLI-driven artifact generation intact.

## Placeholder Detection

Treat `project-rules.md` as safe to replace only when it is missing, empty, or clearly placeholder content such as `TODO`, `TBD`, `placeholder`, or generated template text with no project-specific or workflow-specific decisions.

When in doubt, ask before replacing.
