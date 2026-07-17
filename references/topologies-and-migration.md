# OpenSpec Topologies And Migration

Read this reference when choosing an OpenSpec ownership model or migrating repositories configured by an older version of `opsx-monorepo`.

## Topology Decision Table

| Shape | Use When | Tradeoff |
| --- | --- | --- |
| Single OpenSpec root | One planning surface should coordinate all apps, services, packages, and shared infrastructure. | Simple global view; requires disciplined project IDs and archive routing. |
| Per-project OpenSpec roots | Projects have independent ownership, releases, and specs. | Strong local ownership; transversal initiatives need explicit coordination. |
| Hybrid | A coordinating root manages transversal initiatives while projects keep local roots. | Flexible; requires clear rules for which root owns each change. |
| Transitional | An older repo has partial OpenSpec adoption or inconsistent archive locations. | Allows gradual cleanup; audit reports should call out legacy drift separately. |

## Selection Rules

- Prefer the topology already used by the repository unless it creates clear operational problems.
- Prefer a single root when most changes cross project boundaries or when the team wants centralized planning.
- Prefer per-project roots when teams release independently and shared changes are rare.
- Prefer hybrid only when the repository already has a credible coordinating root or explicit transversal workflow.
- Ask the user before moving source-of-truth ownership between roots.

## Migration Workflow

1. Identify every `openspec/` directory.
2. Decide which root owns new changes.
3. Decide whether old changes remain legacy history or should be migrated.
4. Preserve existing specs, changes, archives, and project-specific rules unless the user approves cleanup.
5. Update the selected root's `openspec/config.yaml`.
6. Update or create `openspec/project-rules.md`.
7. Run `opsx-monorepo-update` to replace generic metadata with repository facts.
8. Run `opsx-monorepo-check` and report legacy drift separately from current workflow readiness.

## Centralized Root Guidance

Use one root `openspec/` for all projects when:

- The repository is one product with multiple deployable pieces.
- Most changes require coordination across apps, services, packages, or infrastructure.
- The user wants a single OpenSpec status view.
- Archive routing can be expressed by `monorepo.projects[*].archive_path`.

For transversal initiatives:

1. Record the overall scope in the selected root.
2. Use a configured `shared` or `transversal` project ID when present.
3. Ask whether to shard archives by project when the change is complete.

## Per-Project Root Guidance

Use separate roots when:

- Projects have independent owners.
- Specs and releases are maintained separately.
- Cross-project changes are uncommon.
- Each project already has mature OpenSpec history.

For transversal work:

1. Pick a coordinating root explicitly.
2. Reference affected project roots in `proposal.md` or `design.md`.
3. Avoid silently duplicating artifacts across roots unless the user asks for migration or sharding.

## Hybrid Guidance

Use hybrid mode only when both are true:

- Local project roots should remain authoritative for project-specific specs.
- A central root is needed for cross-project contracts, infrastructure, release, or migration initiatives.

Document ownership rules in `openspec/project-rules.md`:

- which changes belong in the central root
- which changes belong in project roots
- how cross-root archives are routed
- when the user must choose a root

## Legacy Drift

Legacy drift is not automatically a failure.

Report it separately when:

- archived changes lack `project_id`
- old archives live outside configured routes
- old project names differ from current project IDs
- generated sample text remains in historical files

Fix legacy drift only when the user asks for migration or cleanup.
