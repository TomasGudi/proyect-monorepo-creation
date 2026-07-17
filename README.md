# OPSX Monorepo Skill Guide

This skill family modernizes OpenSpec for monorepos and multi-project workspaces.

The intent is to keep OpenSpec's normal workflow intact while adding enough repository context for agents to choose the right project, persist project metadata, route archives, and preserve workflow decisions across future sessions.

## Workflow

1. Run `opsx-monorepo`.
   - Creates or repairs generic monorepo support in `openspec/config.yaml`.
   - Creates or updates `openspec/project-rules.md` when safe.
   - Preserves normal OpenSpec CLI mechanics.

2. Run `opsx-monorepo-update`.
   - Replaces generic/sample values with repository facts.
   - Uses manifests, docs, source layout, CI, Docker files, specs, and changes as evidence.

3. Optionally run `opsx-mr-flow-update`.
   - Creates or updates a compact `context.md` workflow reminder.
   - Useful for long-running projects, multi-agent work, or context compaction.

4. Run `opsx-monorepo-check`.
   - Audits the setup.
   - Explains available project IDs, archive behavior, warnings, and recommended fixes.
   - Does not edit unless explicitly asked.

## Files

| Path | Purpose |
| --- | --- |
| `SKILL.md` | Main `opsx-monorepo` setup, repair, and migration workflow. |
| `skills/opsx-monorepo-update/SKILL.md` | Project-specific accuracy pass for `config.yaml`, context, and rules. |
| `skills/opsx-mr-flow-update/SKILL.md` | Optional `context.md` workflow note writer. |
| `skills/opsx-monorepo-check/SKILL.md` | Read-only audit and explanation workflow. |
| `examples/config.yaml` | Template for monorepo project metadata and rules. |
| `examples/project-rules.md` | Template for persistent OpenSpec monorepo policy. |
| `examples/context.md` | Template for compact future-agent workflow context. |
| `references/topologies-and-migration.md` | Guidance for choosing ownership topology and migrating older setups. |

## Source Of Truth

`openspec/config.yaml` is the data source of truth.

It should define:

- `schema`
- `monorepo.projects`
- each project `id`
- each project `path`
- each project `label`
- each project `focus`
- optional `archive_path`
- optional `description`
- useful top-level `context`
- per-artifact `rules`

Project paths and archive paths are relative to the selected OpenSpec root.

## Required Behavior

Agents must preserve these OpenSpec mechanics:

- `openspec status --json`
- `openspec instructions --json`
- CLI-driven artifact generation
- CLI-driven dependency or status checks

The monorepo layer adds:

- OpenSpec root selection
- dynamic project detection from `config.yaml`
- project scope questions when ambiguous
- `project_id` persistence in `.openspec.yaml`
- transversal change detection
- optional archive sharding
- archive route priority

## New Change Flow

1. Read `openspec/config.yaml`.
2. Detect configured project IDs.
3. Infer the project only when the request clearly maps to one configured project.
4. Ask the user when scope is unclear.
5. Use the shared/transversal project when multiple projects are intentionally affected.
6. Persist `project_id` in `openspec/changes/<change>/.openspec.yaml`.
7. Continue the normal OpenSpec artifact flow.

## Archive Flow

1. Read change metadata and artifacts.
2. Detect whether the change is project-specific or transversal.
3. If transversal, ask whether to shard per project or archive as one piece.
4. If sharding, split `tasks.md` and `design.md` by project and duplicate `proposal.md`.
5. Resolve archive destination by priority:
   - project `archive_path`
   - existing `<project.path>/openspec/changes/archive`
   - user-provided destination

## Existing Files

Preserve meaningful existing content.

Ask before replacing `openspec/project-rules.md` or `context.md` when either file already contains project context, workflow decisions, or user-specific policy.

Empty files, placeholders, `TODO`, `TBD`, or template-only files can be replaced.
