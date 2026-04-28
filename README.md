# OpenSpec Monorepo Logic Guide

This document explains how the `opsx-monorepo-creation` skill family sets up and verifies OpenSpec for monorepo projects.

The goal is simple: keep OpenSpec's normal workflow intact while adding enough monorepo context for agents to choose the right project, route archives correctly, and preserve decisions across future sessions.

## What This Skill Family Does

The main skill configures a repository so OpenSpec can understand multiple projects from one selected `openspec/` root.

It works by maintaining:

- `openspec/config.yaml`: the source of truth for project IDs, paths, focus areas, and archive behavior.
- `openspec/project-rules.md`: persistent rules for how agents should use OpenSpec in the monorepo.
- optional `context.md`: a compact flow reminder for future agents.
- optional examples under `examples/`: reusable shapes for config and project rules.

It does not replace OpenSpec. It adds monorepo logic around the existing OpenSpec flow.

## Recommended Process

1. Run `opsx-monorepo-creation`.
   This creates or updates the generic monorepo structure in `openspec/config.yaml` and creates `openspec/project-rules.md` when needed.

2. Run `opsx-monorepo-update`.
   This replaces generic values with real project facts from the repository: actual project names, paths, tech stack, conventions, and archive behavior.

3. Optionally run `opsx-flow-update`.
   This creates or updates `context.md` with a compact explanation of the OpenSpec monorepo flow. It is optional but recommended for long-running projects and multi-agent work.

4. Run `opsx-monorepo-check`.
   This verifies the setup and explains how the configured OpenSpec monorepo logic should be used.

## Skill Map

| Skill | Path | Purpose |
| --- | --- | --- |
| Main setup | `opsx-monorepo-creation/SKILL.md` | Create or update generic OpenSpec monorepo support. |
| Project-specific update | `skills/opsx-monorepo-update/SKILL.md` | Replace generic config data with accurate repository facts. |
| Flow context | `skills/opsx-mr-flow-update/SKILL.md` | Create or update optional `context.md` workflow notes. |
| Verification | `skills/opsx-monorepo-check/SKILL.md` | Audit, verify, and explain the OpenSpec monorepo setup. |
| Examples | `examples/` | Provide reusable example shapes for generated files. |

## Glossary

| Term | Meaning |
| --- | --- |
| OpenSpec root | The selected `openspec/` directory that owns the config, specs, changes, and archive flow for the current work. |
| `config.yaml` | The OpenSpec configuration file. In this workflow, it is the source of truth for monorepo project metadata. |
| `project-rules.md` | A persistent rule file that tells agents how to apply OpenSpec behavior in this repository. |
| `context.md` | An optional compact reminder file for future agents. It summarizes the OpenSpec monorepo flow. |
| Monorepo | A repository or workspace containing multiple projects, apps, services, packages, or shared infrastructure areas. |
| Project ID | A short stable identifier such as `api`, `web`, `admin`, `packages`, or `shared`. It is used for task prefixes and change metadata. |
| Project path | The path to a project relative to the selected OpenSpec root. |
| Focus | Keywords that describe a project's scope. Agents use this to classify tasks, designs, and archive shards. |
| Archive path | The configured destination for completed changes. It is relative to the selected OpenSpec root. |
| Transversal change | A change that affects more than one project or a shared contract between projects. |
| Shared project | A configured project scope for cross-project work, infrastructure, CI/CD, release logic, or shared contracts. |
| Sharding | Splitting a transversal archived change into per-project artifact folders. |
| Artifact | An OpenSpec file such as `proposal.md`, `design.md`, `tasks.md`, or a spec delta. |
| `.openspec.yaml` | Per-change metadata file. This workflow uses it to persist `project_id`. |
| CLI-driven flow | The normal OpenSpec process driven by commands such as `openspec status --json` and `openspec instructions --json`. |

## Source Of Truth

`openspec/config.yaml` is the source of truth.

It should define:

- `schema`
- `monorepo.projects`
- each project `id`
- each project `path`
- each project `label`
- each project `focus`
- optional `archive_path`
- optional `description`
- useful `context`
- per-artifact `rules`

Project paths are relative to the selected OpenSpec root, not always the workspace root.

## OpenSpec Root Selection

The skills should not assume the root is always `./openspec`.

They should support:

- root-level `openspec/`
- nested `project-name/openspec/`
- one project owning OpenSpec for sibling projects
- multiple OpenSpec roots, where the user must choose if ambiguous

When the user names a path like `project-name-repo/openspec`, that path should be used.

## Project Rules

`openspec/project-rules.md` preserves operational behavior for agents.

It should tell agents to:

- read `openspec/config.yaml` before OpenSpec work
- detect configured projects dynamically
- ask for project scope when unclear
- persist `project_id` in change metadata
- detect transversal changes
- ask whether to shard transversal archives
- resolve archive paths by priority
- preserve required OpenSpec CLI steps

The required OpenSpec mechanics are:

- `openspec status --json`
- `openspec instructions --json`
- CLI-driven artifact generation and dependency ordering

## New Change Flow

When creating a new OpenSpec change:

1. Read `openspec/config.yaml`.
2. Detect configured project IDs.
3. Infer the project only when the user request clearly maps to one configured project.
4. Ask the user when scope is unclear.
5. Use the shared/transversal project when the change affects multiple projects.
6. Persist `project_id` in `openspec/changes/<change>/.openspec.yaml`.
7. Continue the normal OpenSpec artifact flow.

## Archive Flow

When archiving a change:

1. Read the change metadata and artifacts.
2. Detect whether it is project-specific or transversal.
3. If transversal, ask whether to shard per project or archive as one piece.
4. If sharding, split `tasks.md` and `design.md` by project and duplicate `proposal.md`.
5. Resolve archive destination by priority:
   - project `archive_path`
   - existing `<project.path>/openspec/changes/archive`
   - user-provided destination

## Existing Files

The skills should preserve existing meaningful content.

If `project-rules.md` already contains context, ask whether to preserve and append/update or replace it.

If `context.md` already contains context, ask whether to append, replace, or write the OpenSpec flow somewhere else.

Empty files, placeholders, `TODO`, `TBD`, or template-only files can be replaced.

## Verification

Use `opsx-monorepo-check` after setup or updates.

It should report:

- selected OpenSpec root
- configured projects
- path validity
- archive routing behavior
- presence and quality of `project-rules.md`
- optional `context.md` status
- whether setup is ready, usable with warnings, or needs setup
- recommended fixes

## Expected User Outcome

After the full process, users should know:

- which OpenSpec root is active
- which project IDs are available
- when to choose each project
- how transversal changes are handled
- where archives go
- which files preserve the monorepo rules
- which optional follow-up steps are still recommended
