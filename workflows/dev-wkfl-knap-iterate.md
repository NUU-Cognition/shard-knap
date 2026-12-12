---
description: "Iterate on an existing shard with improvements"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start-dev knap` if you haven't already.

# Workflow: Iterate on Shard

Add new capabilities to an existing shard — new skills, workflows, templates, knowledge files, or scripts.

# Input

- Target shard (path or name)
- What capability to add (skill, workflow, headless instructions for a workflow, template, knowledge, script, type, migration)
- Description of the new capability

# Actions

## Stage 1: Context

1. Read the target shard's `shard.yaml` and init file to understand current state
2. List existing files to see what's already there (and whether the shard uses subfolder groupings under `skills/`, `workflows/`, `templates/`, or `knowledge/` — if so, place the new file under the appropriate group)
3. Determine where the new capability fits:
   - Does it complement existing skills/workflows?
   - Does it introduce a new concept that needs knowledge documentation?
   - Does it create a new artifact type that needs a template?
   - Does it need an install file (a system file, a folder anchor, or a note template)? A shard installs no dashboard

Present the plan to the user. Once confirmed, progress to the next stage.

## Stage 2: Create

1. Create the new file(s) using the appropriate Knap template:
   - Skill → [[dev-tmp-knap-skill-v0.1]]
   - Workflow → [[dev-tmp-knap-workflow-v0.1]]
   - Headless instructions → no new file. Add a `> [!headless]` callout inside each stage of the `dev-wkfl-` file that differs in a headless session, and a `# Headless` section to the init when it has none ([[dev-knw-knap-architecture]] § Modes: One Workflow for Each Mode). An `hwkfl-` file is removed (the CLI does not read it)
   - Template → [[dev-tmp-knap-template-v0.1]]
   - Knowledge → [[dev-tmp-knap-knowledge-v0.1]]. At most 500 lines per file. When a knowledge file grows past 500 lines, split it into a map file (3–6 KB, with routes) and leaves ([[dev-knw-knap-architecture]] § Knowledge Files)
   - Script → [[dev-tmp-knap-script-v0.1]] as `scripts/dev-<name>.js` (auto-discovered; no manifest declaration)
   - Type → add to `shard.yaml` under `types:` AND create the source file at `install/type-<sh>-<type>.md` (no `dev-` prefix) using [[dev-tmp-knap-type-v0.1]]. Subtypes use underscore in the filename: `install/type-<sh>-<type>_<subtype>.md`
   - Migration → create `migrations/dev-mig-<sh>-<from>-to-<to>.md` (dev-prefix applies)

2. Follow naming conventions: `dev-<type>-<sh>-<name>.md` for shard-source files, bare names for `install/` files

3. Ensure the new file(s) reference the init file and any related shard files using `[[wikilinks]]`

4. If a new template is added, ensure it includes proper frontmatter with `template` field pointing to itself

Once created, progress to the next stage.

## Stage 3: Update Shard

1. Ensure the new file has `description` YAML frontmatter — `flint shard start` discovers capabilities dynamically from this field
2. If the capability introduces new concepts, explain them in the init file, and add a row to its Routes table for the new kind of action. Keep the init at most 22,000 B: move deep reference to a leaf, not into the init
3. Add the new file to `required-reading` only when it is a focused foundation file that each use of the shard needs (at most 25,000 B in total for the list). Never add a CLI reference or a schema encyclopedia. Else route to it from the Routes table
4. Update `README.md` if it exists
5. If `shard.yaml` needs changes (new install entries, new folders, new types, new dependencies, new setup scope, version bump), update it. Scripts, skills, workflows, templates, and knowledge are NOT declared in the manifest — they are auto-discovered.
6. Run [[dev-sk-knap-validate]] to verify everything is consistent
7. Check the sizes and the links: the init is at most 22,000 B, each knowledge file is at most 500 lines, and each `[[wikilink]]` to a shard file resolves

Confirm with the user that the iteration is complete.

# Output

- New capability file(s) created with `description` frontmatter
- Init file's Routes table updated; `required-reading` changed only for a foundation file
- Shard validates cleanly
