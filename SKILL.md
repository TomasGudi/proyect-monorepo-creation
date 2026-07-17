---
name: opsx-monorepo
description: Set up, update, audit, or repair OpenSpec monorepo workflow context. Use when Codex needs to initialize or inspect `openspec/`, maintain `openspec/config.yaml` as the source of truth for project metadata, preserve OpenSpec CLI behavior, route archives across projects, or coordinate the companion `opsx-monorepo-update`, `opsx-mr-flow-update`, and `opsx-monorepo-check` skills.
---

# OPSX Monorepo

Use this skill to make OpenSpec work predictably in a repository or workspace with more than one app, service, package, shared library, or infrastructure scope.

The workflow is additive. Keep normal OpenSpec commands, artifact generation, validation, and dependency ordering intact. Add only the monorepo context needed for project selection, change metadata, archive routing, and future-agent continuity.

## Skill Family

Use these files as one workflow:

1. `SKILL.md` (`opsx-monorepo`) - create, repair, or modernize the generic OpenSpec monorepo setup.
2. `skills/opsx-monorepo-update/SKILL.md` - replace generic values with facts from the actual repository.
3. `skills/opsx-mr-flow-update/SKILL.md` - optionally create or update a compact `context.md` workflow note.
4. `skills/opsx-monorepo-check/SKILL.md` - audit and explain the setup; read-only unless fixes are requested.

Read `README.md` for the human-facing overview.
Read `references/topologies-and-migration.md` when choosing an ownership model or migrating an older setup.
Use `examples/config.yaml`, `examples/project-rules.md`, and `examples/context.md` as templates, not as facts.

## Core Rules

- Treat `openspec/config.yaml` as the source of truth for monorepo project metadata.
- Preserve existing OpenSpec config, schema, rules, context, and comments where practical.
- Create `openspec/project-rules.md` only when it does not exist or contains no useful project context.
- If `openspec/project-rules.md` already contains meaningful context, ask the user whether to preserve and append/update or replace it.
- Keep monorepo logic additive. Do not remove normal OpenSpec behavior, artifact generation, or validation steps.
- Never hardcode project IDs, paths, or archive paths when the repository can be inspected or the user can provide them.
- Do not archive, apply, sync, or generate OpenSpec artifacts unless the user asked for that operation.

## Workflow

1. Establish the working root.
   - Prefer the OpenSpec root named by the user.
   - If exactly one `openspec/` directory exists, use it.
   - If multiple roots exist, inspect repository layout and ask when the owner is still ambiguous.
   - If no `openspec/` root exists, create the minimum structure only after the target repository/workspace root is clear: `openspec/`, `openspec/changes/`, and `openspec/specs/`.

2. Choose the topology.
   - Use a single root `openspec/` when one planning surface should manage all projects.
   - Use per-project roots when projects have independent release/spec lifecycles.
   - Use a hybrid only when one coordinating root is needed for transversal initiatives.
   - Read `references/topologies-and-migration.md` before migrating an older setup or changing ownership.

3. Ensure `openspec/config.yaml` exists.
   - If missing, create it with `schema: spec-driven`.
   - If present, modify it in place.
   - Use a YAML-aware edit when available. If not, make a conservative text edit and preserve unrelated content.

4. Detect projects from evidence.
   - Inspect package/workspace manifests, lockfiles, framework config, Docker/Compose files, CI, docs, source layout, and existing OpenSpec specs.
   - Ask the user for project metadata when detection is ambiguous.
   - For each project, capture `id`, `path`, `label`, `focus`, optional `archive_path`, and `description`.

5. Update `openspec/config.yaml`.
   - Add `monorepo.projects` if missing.
   - Merge new project entries without duplicating existing `id` values.
   - Preserve existing `context` and `rules` blocks.
   - If `context` exists, append a compact monorepo summary only when one is missing.
   - If `rules` exists, add only missing monorepo-oriented rules for proposal, design, and tasks.

6. Create or update `openspec/project-rules.md`.
   - If the file does not exist, create it.
   - If the file exists but is empty or placeholder-only, replace it with the generated rules.
   - If it contains meaningful context, stop and ask: `openspec/project-rules.md already contains context. Should I preserve it and append/update the monorepo rules, or replace it?`
   - Do not overwrite meaningful context without the user's explicit answer.

7. Preserve OpenSpec operation.
   - Ensure the monorepo rules say to keep `openspec status --json`, `openspec instructions --json`, and CLI-driven artifact generation intact.
   - Add project selection and `project_id` persistence rules for new changes.
   - Add archive routing and optional sharding rules for completed changes.
   - Keep all generated rules generic and based on `config.yaml`, not on a specific repository name.

8. Validate the result.
   - Confirm `openspec/config.yaml` parses as YAML if a YAML parser is available.
   - Confirm required folders exist.
   - Confirm `project-rules.md` exists when it should.
   - Summarize changed files and any user decisions that remain.

9. Hand off to companion skills.
   - Use `skills/opsx-monorepo-update/SKILL.md` when config still contains generic/sample values.
   - Treat that follow-up as the accuracy pass for replacing generic values in `openspec/config.yaml` with facts from the current repository.
   - Recommend `skills/opsx-mr-flow-update/SKILL.md` when the repository would benefit from a compact `context.md`.
   - Use `skills/opsx-monorepo-check/SKILL.md` after setup or repair to report readiness.

## `config.yaml` Target Shape

Use this shape as a guide. Preserve additional existing keys.
For a fuller template, read `examples/config.yaml`.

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
For a fuller template, read `examples/project-rules.md`.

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
