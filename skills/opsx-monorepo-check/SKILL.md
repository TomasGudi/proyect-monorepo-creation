---
name: opsx-monorepo-check
description: Check, verify, and explain how OpenSpec and monorepo logic are configured in a project. Use when agent need to audit an existing OpenSpec setup, validate `openspec/config.yaml`, `openspec/project-rules.md`, optional `context.md`, project paths, archive routing, sharding rules, and explain how the monorepo OpenSpec workflow should be used. This skill is read-only unless the user explicitly asks for fixes.
---

# OPSX Monorepo Check

Use this skill to audit and explain OpenSpec monorepo behavior in a repository.

Default stance: inspect and report. Do not edit files unless the user explicitly asks for remediation.

## Goals

- Verify that OpenSpec exists and has the expected folder structure.
- Verify that monorepo metadata in `openspec/config.yaml` is valid and useful.
- Verify that persistent rules exist in `openspec/project-rules.md` and optionally `context.md`.
- Verify that configured project paths and archive routing make sense.
- Explain how the user should use OpenSpec with the configured monorepo logic.
- Identify gaps, stale generic data, risky assumptions, and recommended next steps.

## Workflow

1. Select the OpenSpec root.
   - If the user provides a path like `project-name/openspec`, use it.
   - If exactly one `openspec/` directory exists, use it.
   - If multiple exist, inspect layout and ask when ambiguous.
   - Report the selected root clearly.

2. Check required OpenSpec files and folders.
   - `openspec/config.yaml`
   - `openspec/specs/`
   - `openspec/changes/`
   - `openspec/project-rules.md`
   - optional `context.md` at the repo/workspace root or user-selected context location

3. Read and validate `openspec/config.yaml`.
   - Confirm `schema` exists.
   - Confirm `monorepo.projects` exists when monorepo behavior is expected.
   - Confirm each project has `id`, `path`, `label`, `focus`, and useful `description`.
   - Confirm project IDs are unique and suitable for task prefixes.
   - Confirm paths are relative to the selected OpenSpec root and point to existing locations unless intentionally future-facing.
   - Confirm `archive_path`, when present, is relative to the selected OpenSpec root.
   - Flag generic placeholders such as `Backend service`, `Frontend application`, `TODO`, `TBD`, or sample-only values.

4. Check project rules.
   - Confirm `project-rules.md` says to read `config.yaml` before OpenSpec work.
   - Confirm it preserves normal OpenSpec mechanics:
     - `openspec status --json`
     - `openspec instructions --json`
     - CLI-driven artifact generation
   - Confirm it defines project selection for propose/new-change.
   - Confirm it defines `project_id` persistence in `.openspec.yaml`.
   - Confirm it defines transversal detection, sharding, and archive route priority.

5. Check optional flow context.
   - Look for `context.md` at the repository/workspace root and any user-provided destination.
   - Confirm it summarizes the OpenSpec monorepo flow if present.
   - If missing, report it as optional but recommended, not as a hard failure.
   - If stale or contradictory, flag the conflict and identify which file should be source of truth.

6. Check active and archived changes when useful.
   - Inspect `openspec/changes/*/.openspec.yaml` for `project_id`.
   - Inspect task prefixes in active changes when present.
   - Confirm archived changes follow configured routing when practical.
   - Do not require every old archive to match new rules if the rules were added later; report legacy drift separately.

7. Explain usage.
   - Explain which project IDs are available.
   - Explain when the user should choose each project.
   - Explain how a new change should be created.
   - Explain how a transversal change should be archived.
   - Explain where archives will go based on configured priority.

## Report Format

Return a concise audit report with these sections:

- `Status`: overall health such as `Ready`, `Usable with warnings`, or `Needs setup`.
- `OpenSpec Root`: selected root and why.
- `Configured Projects`: table or concise list of IDs, paths, labels, archive behavior, and detected issues.
- `Checks`: pass/warn/fail results for config, rules, context, paths, project metadata, and archive routing.
- `How To Use`: short operational instructions for propose/new-change and archive-change.
- `Recommended Fixes`: ordered fixes, with file paths and whether each is required or optional.

## Status Criteria

Use `Ready` when:

- `config.yaml` exists and has valid monorepo projects.
- Project paths are clear.
- Project rules preserve OpenSpec mechanics and define monorepo behavior.
- Archive routing is deterministic or asks the user where needed.

Use `Usable with warnings` when:

- Core behavior is present, but optional context is missing.
- Some descriptions or focus values are generic.
- Some archive paths require user confirmation.
- Legacy changes lack `project_id` but new workflow is clear.

Use `Needs setup` when:

- No usable OpenSpec root is found.
- `config.yaml` is missing or cannot identify projects.
- Project paths are mostly invalid.
- Required OpenSpec mechanics are contradicted or missing from rules.

## Remediation Boundary

Do not modify files during this check unless the user explicitly asks for fixes.

If fixes are requested, prefer using these skills in order:

1. `skills/monorepo-context-creation/SKILL.md` for generic setup.
2. `skills/monorepo-context-creation/monorepo-context-update/SKILL.md` for project-specific config accuracy.
3. `skills/monorepo-context-creation/openspec-update-flow/SKILL.md` for optional `context.md` persistence.

## Important Source Of Truth

- `openspec/config.yaml` is the data source of truth.
- `openspec/project-rules.md` is the project-local operational policy.
- `context.md` is an optional compact reminder.
- Existing OpenSpec CLI behavior remains authoritative for command flow and artifact generation.
