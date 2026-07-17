# OpenSpec Monorepo Context

This file persists compact workflow context for a monorepo-aware OpenSpec setup.

Apply it additively over existing OpenSpec skills, `openspec/config.yaml`, and `openspec/project-rules.md`.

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
