# OpenSpec Monorepo Protocol

> IMPORTANT
> Augment existing OpenSpec behavior. Do not replace it.
> Treat `openspec/config.yaml` as the source of truth for monorepo project metadata.

## Scope

Use these rules for repositories where one OpenSpec root manages more than one project, package, service, app, or shared infrastructure area.

Supported shapes include:

- One repository with root `openspec/` and nested projects such as `apps/*`, `services/*`, and `packages/*`.
- A workspace folder where one project contains `openspec/` and manages sibling projects.
- A single product repo with separate backend, frontend, admin, worker, library, or infrastructure areas.
- A transitional repo where only some projects have archive folders and others require user confirmation.

## Step 1: Select The OpenSpec Root

Before reading or writing files:

1. Locate the intended `openspec/` directory.
2. If the user names a path like `project-name-repo/openspec`, use that OpenSpec root.
3. If multiple OpenSpec roots exist and the user did not specify one, inspect the repository layout.
4. If ambiguity remains, ask which OpenSpec root should be updated.

All relative paths in `config.yaml` are relative to the selected OpenSpec root.

## Step 2: Read Configuration

Before executing OpenSpec propose, new-change, apply, verify, sync, or archive work:

1. Read `openspec/config.yaml`.
2. Detect whether `monorepo.projects` exists.
3. Read each configured project's `id`, `path`, `label`, `focus`, optional `archive_path`, and optional `description`.
4. Do not hardcode IDs such as `api` or `app`; use whatever IDs are configured.

## Step 3: Create Or Propose A Change

When creating a change:

1. Infer `project_id` only when the user request clearly maps to one configured project.
2. If the scope is unclear and more than one project exists, ask which configured project the change is for.
3. If the change intentionally affects multiple projects, use the configured transversal/shared project when one exists.
4. Persist the selected project ID in `openspec/changes/<change-name>/.openspec.yaml`.

Example:

```yaml
project_id: web
created_at: 2026-04-24T10:30:00Z
status: proposed
```

## Step 4: Detect Transversal Changes

Treat a change as transversal when any of these are true:

- `.openspec.yaml` uses the configured shared/transversal project ID.
- Artifacts mention multiple configured project IDs, paths, labels, or focus keywords.
- Implementation requires coordinated edits across multiple apps, services, packages, or infrastructure areas.
- The change alters a shared contract such as API schemas, generated clients, shared types, environment variables, CI pipelines, or deployment workflows.

If transversal scope is detected, ask whether to shard by project or archive as one piece.

## Step 5: Shard When Requested

When the user chooses sharding:

1. Create one shard per affected project.
2. Filter `tasks.md` and `design.md` using project IDs, task prefixes, labels, paths, and focus keywords.
3. Duplicate `proposal.md` into each shard to preserve the overall decision context.
4. Write a shard-specific `.openspec.yaml` with that shard's `project_id`.
5. Keep unmatched cross-project notes in a `shared` shard when a shared project exists, or ask where they belong.

Example archive shape:

```text
openspec/changes/archive/
  2026-04-24-cross-project-change/
    web/
      proposal.md
      design.md
      tasks.md
      .openspec.yaml
    api/
      proposal.md
      design.md
      tasks.md
      .openspec.yaml
    shared/
      proposal.md
      design.md
      tasks.md
      .openspec.yaml
```

## Step 6: Resolve Archive Paths

Resolve archive destinations in this exact order:

1. Use the affected project's `archive_path` from `openspec/config.yaml` when present.
2. If no `archive_path` exists, check whether `<project.path>/openspec/changes/archive` exists.
3. If neither rule resolves a destination, ask the user where to archive that project's change or shard.

Do not create archive paths in sibling projects unless the user approves or the repo convention clearly requires it.

## Step 7: Preserve OpenSpec Mechanics

Do not remove, simplify, or skip:

- `openspec status --json`
- `openspec instructions --json`
- CLI-driven artifact generation
- CLI-driven dependency or status checks

Monorepo intelligence is additive:

- Read config before existing OpenSpec steps.
- Ask project scope questions only when needed.
- Add `project_id` metadata without deleting existing metadata.
- Extend archive behavior with dynamic routing and optional sharding.
- Preserve normal OpenSpec validation and artifact flow.

## Step 8: Maintain Rule Persistence

Keep these rules available across context resets:

- Prefer `openspec/project-rules.md` as the project-local rule source.
- If another agent environment has a compact rules file, mirror only the compact operational rules there.
- If `project-rules.md` already contains meaningful context, ask before replacing it.

## Compliance Checklist

- Selected the correct OpenSpec root.
- Read `openspec/config.yaml`.
- Used configured project IDs dynamically.
- Persisted `project_id` for new changes.
- Detected multi-project or shared impact.
- Asked about sharding when transversal.
- Resolved archive paths by priority.
- Preserved required OpenSpec CLI steps.
