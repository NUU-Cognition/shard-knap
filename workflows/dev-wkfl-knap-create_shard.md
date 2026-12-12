---
description: "Create a new shard from scratch"
orbh-sessions:
  - "[[1fe72314-c531-4439-81fd-b8f136b7e2cc]]"
  - "[[947c6566-a653-4887-8ff6-b3f35ac99628]]"
  - "[[ec13c5bf-9eab-4982-b35a-cffc13d48950]]"
orb:
  - "@v1/nuucognition/session/d1a30a4f-ff21-490b-b8b0-7e7d93daf93b#flint/nuu-flint"
  - "@v1/nuucognition/session/6c761530-e5c4-4863-a99e-95eb3e373085#flint/nuu-flint"
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
orbh-fleet:
  - flint-cleanup-1122
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start-dev knap` if you haven't already.

# Workflow: Create Shard

Scaffold a new shard: a local source and its build.

# Input

- Shard name and purpose
- Desired shorthand (lowercase letters only, any length — short is better)
- Dependencies (other shards this shard requires)
- What artifacts, skills, workflows, and templates it will provide
- Whether it needs setup (and at what scope)

# Actions

## Stage 1: Design

Confirm the shard design with the user:

1. **Look before you build** — run `flint shard browse <word>` for each main word of the purpose (what exists: the shard registry and the shard sources of this machine), and `flint shard list` (what this Flint has). When a shard already gives the capability, install it with the spec of its row, or change it with [[dev-wkfl-knap-iterate]]. Do not create a duplicate shard.
2. **Validate the shorthand** — must be lowercase letters only (any length) and not conflict with existing shards (check `flint shard list`; `flint shard create` refuses a taken shorthand with `shorthand-taken`)
3. **Define the domain** — what one thing does this shard do? A shard should have single responsibility.
4. **Write the description** — one sentence that says when to use the shard (`Use when a task …`), 12–20 words (at most 25 words and 200 characters). Keep the discovery and safety terms. The shard index shows it, and an agent reads it to decide if it loads the shard ([[dev-knw-knap-manifest]] § `description`).
5. **List capabilities:**
   - What artifacts does it manage? (What `(Type)` name, what subtypes, what template)
   - What skills does it provide? (Atomic tasks)
   - What workflows does it provide? (Multi-stage tasks)
   - What knowledge does it need? (Deep reference material)
   - Does it need install files? (System files, folder anchors, note templates. Never a dashboard: a shard installs no `(Dashboard)` file)
   - Does it need scripts? (Deterministic CLI operations)
   - Does it need folders created? (Artifact storage — declared in `folders:`; never an archive folder)
   - Does it need one-time setup? (Credentials, repo clones, builds — declared via `setup:` + `dev-setup-<sh>.md`)
6. **Identify dependencies** — which other shards must be installed first: a package name and a range for each (`"@nuucognition/notepad": "^1.0"`)

Present the design to the user for confirmation. Once confirmed, progress to the next stage.

## Stage 2: Scaffold

Use `flint shard create` to make a new local source at `Shards/(Source Local) [Name]/`. It is one command: it writes the folder, `shard.yaml`, `dev-init-<sh>.md`, `README.md`, and (if requested) the setup file; it **mints the shard id and the source id** into `shard.yaml` and writes the package name `shard: "@<org>/<slug>"` (the org of the Flint and the slug of the name); it writes the record `<alias> = { source = "@org/name", from = "source" }` into `flint.toml`; and it builds the shard at `Shards/[Name]/` with its lock record in `flint.json#shards[<id>]`. **Never hand-craft the folder** and never write an id by hand. Promote the source later to a remote source with `flint shard dev <alias> <github-url>` once a Git remote is ready, then release a version with `flint shard release <alias>`.

1. **Run the scaffold command:**
   ```bash
   flint shard create "<Title>" -s <sh> -d "<description>" [--setup [full|flint|local]] [--no-install]
   ```
   - `-d` gives the description: the one sentence of Stage 1 that says when to use the shard
   - `--setup` adds `dev-setup-<sh>.md` and declares `setup:` in `shard.yaml` (default scope `full`)
   - `--no-install` writes the source only (the record gets `use = "none"`); build it later with `flint shard build <alias>`
   - Without `-s`, a free shorthand is derived from the name — pass it explicitly when you want control
   - The output reports the created path and the next command (`flint shard start-dev <sh>`); `cd` is not needed
   - `shard.yaml` starts with `shard-spec: "0.4.0"`, `shard: "@<org>/<slug>"` (for example `shard: "@nuucognition/oracle"`; `"@/oracle"` in a Flint with no org), `id: <new uuid>`, and the `source` block with `id: <new uuid>`. Keep these lines. The slug of `shard` MUST stay the slug of the name: to change the name, run `flint shard rename <alias> --name "<New Name>"`, which edits both lines.

   ```
   $ flint shard create Oracle --shorthand orc
   Created Oracle.
   Path: Shards/(Source Local) Oracle
   done: source: Shards/(Source Local) Oracle (shorthand orc, address @nuucognition/shard/oracle)
   done: build: Shards/Oracle
   Next: flint shard start-dev orc
   ```

2. **Fill in the manifest.** Open the generated `shard.yaml` and edit per [[dev-tmp-knap-shard_yaml-v0.1]]:
   - Add `dependencies:` as a map from package name to range (almost always `"@nuucognition/flint": "^0.2"`)
   - Add `types:` for any artifact types the shard manages, or run `flint shard type add <Name> --shard <sh>` (it writes the type file, the template, the folder, and the `types:` entry, and builds the shard)
   - Add `folders:` for artifact storage paths. Do not add an archive folder: an archived artifact stays in its folder with the status `archived`
   - Add `install:` entries for system files or note templates (sources must be `inst-<sh>-…` or `otmp-<sh>-…`). Do not add a dashboard
   - Add `repos:` if external git clones are required
   - Do **not** declare scripts/skills/workflows/templates/knowledge — they are auto-discovered

3. **Flesh out the init.** Edit the generated `dev-init-<sh>.md` per [[dev-tmp-knap-init-v0.1]]. Write a rich, map-first init (at most 22,000 B): explain each core concept clearly, and add a Routes table (`Intent → First command → Mandatory read before action`) that names the knowledge leaf for each kind of action. Write `required-reading: []` when no file is mandatory for every use; else list only focused foundation files (at most 25,000 B in total). Never list a CLI reference or a schema encyclopedia there.

4. **Add a `# Headless` section to the init** (optional): when the shard will run in headless Orbh sessions, add a `# Headless` section to `dev-init-<sh>.md` per [[dev-tmp-knap-init-v0.1]]: the interface keys with the phase values, and the result delivery. Do not create a separate headless init: `dev-hinit-<sh>.md` is removed, and the CLI does not read it. See [[dev-knw-knap-architecture]] § Modes: One Workflow for Each Mode.

5. **Edit setup file** (if `--setup` was passed): the CLI created `dev-setup-<sh>.md`. Fill it in per [[dev-tmp-knap-setup-v0.1]] with the actual setup actions.

6. **Create capability files** in their respective subfolders. Each MUST declare `description:` frontmatter. The `flint shard create` scaffold leaves these empty — author them by hand using the listed template:
   - `skills/dev-sk-<sh>-<name>.md` — [[dev-tmp-knap-skill-v0.1]]
   - `workflows/dev-wkfl-<sh>-<name>.md` — [[dev-tmp-knap-workflow-v0.1]]. One file serves both modes. When the workflow runs in headless Orbh sessions, add a `> [!headless]` callout inside each stage that differs. Do not create a `dev-hwkfl-` file: it is removed, and the CLI does not read it.
   - `templates/dev-tmp-<sh>-<name>-v<X.X>.md` — [[dev-tmp-knap-template-v0.1]]
   - `knowledge/dev-knw-<sh>-<name>.md` — [[dev-tmp-knap-knowledge-v0.1]]. At most 500 lines each. A large reference is a map file (3–6 KB, with routes) and leaves `dev-knw-<sh>-<name>_<topic>.md` ([[dev-knw-knap-architecture]] § Knowledge Files).
   - `scripts/dev-<name>.js` — [[dev-tmp-knap-script-v0.1]]. Verify discovery with `flint shard scripts <sh>`.

7. **Add an invocation file to a workflow** (optional): when a workflow has stages that an agent must do in order, an input artifact, a value to return, a child workflow of another shard, or edits that a script can do at the open, at a step, or at the end of the session, add `workflows/dev-wkfl-<sh>-<name>.invocation.json` beside it. One invocation file serves both modes. Use the format `shard-invocation/0.3`, and copy each `stage` from the exact heading of the stage. A step only for a person gets `"modes": ["interactive"]`, and a step whose hint differs in a headless session gets a `next` object for each mode. Add a `# Invocation` section to the Markdown workflow. A skill and a short workflow with no steps get no invocation file. Read [[dev-knw-knap-invocations]] first.

8. **Create install payloads** (**no `dev-` prefix** inside `install/`):
   - General payloads: `install/inst-<sh>-<name>.md` (system files, folder anchors; never a dashboard) — declare under `install:` in `shard.yaml`
   - Note templates: `install/otmp-<sh>-<name>.md` — declare under `install:` with dest `Shards/(Shards) Obsidian Templates/otmp-<sh>-<name>.md` and `mode: force`. Use Templater syntax (`<% crypto.randomUUID() %>`, `<% tp.date.now("YYYY-MM-DD") %>`), not `{{uuid}}` or `{{date}}`
   - Type definitions: `install/type-<sh>-<type>[_<subtype>].md` per [[dev-tmp-knap-type-v0.1]] — auto-resolved via `types:`, do **not** add an `install:` entry

9. **Renames**: if you change your mind about the name or the shorthand, use `flint shard rename <alias> --name "<New Name>"` or `flint shard rename <alias> --shorthand <new-sh>` — never `mv` folders or files by hand. The id does not change. See [[dev-knw-knap-architecture]] § Renames.

10. Create or edit `README.md` with the shard overview and structure.

Once scaffold is complete, progress to the next stage.

## Stage 3: Verify

1. Run [[dev-sk-knap-validate]] on the new shard
2. Fix any issues found (particularly: missing `description` frontmatter, dev-prefix violations in `install/`, missing `dev-setup-<sh>.md` when `setup:` is declared)
3. Check the sizes and the links: the init is at most 22,000 B, the `required-reading` files are at most 25,000 B in total, each knowledge file is at most 500 lines, the `description` has 12–20 words, and each `[[wikilink]]` to a shard file resolves to a file of the source (`wc -c`, `wc -l`, and a search of the links)
4. Run `flint shard build <alias>` and `flint shard start <alias>`: the header shows the `Id`, the `Alias`, the `Address`, and the `State` (`edited` for a local source) of the new shard
5. Confirm with the user that the shard is ready for use
6. Inform the user the shard is ready for immediate use

# Output

- Complete shard scaffold with all planned files
- Validation passing
- Shard ready for use
