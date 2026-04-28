---
name: opsx-mr-flow-update
description: Create or update a `context.md` file that persists OpenSpec monorepo workflow context. Use after `opsx-monorepo-creation` and the project-specific context update when Codex should add an optional but recommended flow note explaining how OpenSpec propose, new-change, archive, sharding, routing, and CLI-preserving behavior should work with monorepo logic. Handles existing `context.md` files and alternate user-selected destinations.
---

# OpenSpec monorepo flow update skill

Use this skill to create a persistent `context.md` flow note for OpenSpec monorepo behavior.

This step is optional but highly recommended after using the main `opsx-monorepo-creation` skill because it gives future agents a compact workflow reminder outside `config.yaml` and `project-rules.md`.

## Core Rules

- Keep `context.md` additive. Do not replace OpenSpec skills, CLI behavior, or existing project rules.
- Base the flow on the selected OpenSpec root and `openspec/config.yaml`.
- Prefer generic language unless the repository has already been inspected and project facts are known.
- Never overwrite an existing meaningful `context.md` without asking the user.
- If the user wants this extra context somewhere else, write or update that destination instead of root `context.md`.

## Destination Selection

1. Ask or infer where the user wants the flow context.
   - Default destination: `context.md` at the repository or workspace root that owns the selected OpenSpec root.
   - Accept alternate destinations such as `openspec/context.md`, `.agents/context.md`, `.atl/context.md`, or a user-provided path.

2. If `context.md` does not exist, create it.

3. If `context.md` exists and is empty or placeholder-only, replace it.

4. If `context.md` exists and contains meaningful context, ask:
   - `context.md already contains context. Should I preserve it and append the OpenSpec monorepo flow, replace it, or write the flow somewhere else?`

5. If the user chooses preserve, append a clearly named section such as:
   - `## OpenSpec Monorepo Flow`

## Context To Gather

Before writing the file:

- Read `openspec/config.yaml`.
- Read `openspec/project-rules.md` if present.
- Identify configured project IDs and paths.
- Identify whether a shared/transversal project exists.
- Identify archive path behavior from `archive_path` and existing archive folders.
- If available, read project-specific context produced by `monorepo-context-update`.

## Generated `context.md` Shape

Use this structure as the default. Adapt details to the repository when known.

```markdown
# OpenSpec Monorepo Context

This file persists OpenSpec workflow context for a monorepo-aware setup. Apply it additively over existing OpenSpec skills and project rules.

## Golden Rule

- Augment existing OpenSpec behavior.
- Do not remove CLI-driven logic.
- Resolve project IDs, paths, and archive routes dynamically from `openspec/config.yaml`.
- Never hardcode project IDs or archive destinations when config provides them.

## OpenSpec Root

- Selected OpenSpec root: `<path-to-openspec>`.
- Config source of truth: `<path-to-openspec>/config.yaml`.
- Project rules: `<path-to-openspec>/project-rules.md`.

## Monorepo Scope

- Projects are defined in `monorepo.projects`.
- Each project can define `id`, `path`, `label`, `focus`, optional `archive_path`, and optional `description`.
- Use configured IDs for task prefixes and `project_id` metadata.

## Required Preflight

1. Read `openspec/config.yaml`.
2. Detect `monorepo.projects`.
3. Enumerate configured projects.
4. Use paths relative to the selected OpenSpec root.

## New Change / Propose Flow

1. Infer project scope only when the user request clearly maps to one configured project.
2. If scope is unclear and multiple projects exist, ask which project the change is for.
3. If multiple projects are affected, use the configured shared/transversal project when present.
4. Run the normal OpenSpec creation flow.
5. Persist `project_id` in `openspec/changes/<change>/.openspec.yaml` without deleting existing metadata.

## Archive Flow

1. Read change metadata and artifacts.
2. Detect transversal scope from `project_id`, task prefixes, labels, paths, and focus keywords.
3. If transversal, ask whether to shard by project or archive as one piece.
4. If sharding, filter `tasks.md` and `design.md` by project and duplicate `proposal.md` for each shard.
5. Resolve archive paths in priority order:
   - project `archive_path`
   - existing `<project.path>/openspec/changes/archive`
   - user-provided destination

## Technical Immutability

Do not remove, simplify, or skip:

- `openspec status --json`
- `openspec instructions --json`
- CLI-driven artifact generation and dependency ordering

## Operational Checklist

- Selected the correct OpenSpec root.
- Read `openspec/config.yaml`.
- Used configured project IDs dynamically.
- Persisted `project_id`.
- Asked about sharding for transversal changes.
- Resolved archive routing by configured priority.
- Preserved normal OpenSpec CLI behavior.
```

## Editing Guidance

- Keep the generated file short enough to survive context compaction usefully.
- Prefer stable workflow rules over long project documentation.
- Link to `openspec/project-rules.md` for detailed policy when it exists.
- Link to `openspec/config.yaml` as the data source of truth.
- Avoid duplicating full config content in `context.md`; summarize it.

## Validation

After writing or updating the destination:

- Confirm the file exists at the chosen path.
- Confirm existing meaningful context was preserved when requested.
- Confirm references to `openspec/config.yaml` and `openspec/project-rules.md` match the selected OpenSpec root.
- Report whether this was created, appended, replaced, or written to an alternate path.
