---
required-reading:
  - "[[dev-knw-knap-architecture]]"
  - "[[dev-knw-knap-manifest]]"
  - "[[dev-knw-knap-cli]]"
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

# Knap (Flintknapping)

Package authoring toolkit for Flint: shards and modules. Everything you need to create, build, validate, and release them.

Knap treats shard authoring as a craft — "flintknapping" — shaping raw capability into polished, reusable tools. This shard provides the templates, workflows, and knowledge to author shards that follow Flint conventions.

## What Is a Shard

A shard is a self-contained unit of agent capabilities. Each shard focuses on one domain and provides:

- **Init file** — Context loaded when the agent needs this shard, in both modes; a `# Headless` section when the shard runs in headless Orbh sessions
- **Setup file** — One-time setup lifecycle instructions (required if `setup:` is declared)
- **Skills** — Atomic, single-purpose tasks (no human checkpoints)
- **Workflows** — Multi-stage tasks with human review points. One file serves both modes: a stage that differs in a headless Orbh session has a `> [!headless]` callout
- **Invocation files** — The machine contract of a workflow: inputs, steps, outputs, and behaviours (optional). See [[dev-knw-knap-invocations]]
- **Templates** — Structural guides for creating artifacts
- **Knowledge files** — Deep reference material on a topic
- **Scripts** — Deterministic Node.js operations auto-discovered from `scripts/*.js`
- **Types** — Artifact type definitions installed to `Mesh/Metadata/Types/`
- **Assets** — Non-markdown files (images, data, configs)
- **Install files** — System files, folder anchors, and note templates placed into the Flint. A shard installs no dashboard (NUU Flint Task 1375)
- **Migrations** — Upgrade scripts for bumping installed shard versions

## Source and Shard

A shard is a package with two entities:

| Entity | Folder | Id | Loaded by |
|--------|--------|----|-----------|
| The **source**: the files a person edits | `Shards/(Source Local) <Name>/` (no repository) or `Shards/(Source Remote) <Name>/` (a clone of a repository) | `shard.yaml#source.id` | `flint shard start-dev` |
| The **shard**: the built package | `Shards/<folder>/`: the name when the alias is the slug of the name, else the alias as a Title | `shard.yaml#id` | `flint shard start` |

The address is `@org/shard/<slug>` (the slug is `slugKey(name)`), for example `@nuucognition/shard/knap`; `@org/<slug>` is its short form, the package name (`@nuucognition/knap`). The manifest stores the package name in `shard.yaml#shard`. The words are in the glossary of the spec ([[(Spec) Flint Shards#Glossary]]). **Build** makes the shard from the source: `flint shard build <alias>`. A build of a clean Git source is a `snapshot` with the sha; a build of a local source or of a source with changes is `edited`. **Install** puts the selected package into a Flint. The lock state says what the install got: `published` when the hash of the build is the hash of the registry tag, `snapshot` with the sha of a known Git commit, or `edited` (no proof). The lock (`flint.json#shards[<id>]`) records the state of each shard; the NUU Shard Registry records the versions.

Source files are prefixed `dev-` (e.g., `dev-init-<sh>.md`). The build strips the prefix. Files in `install/` are the exception: they are literal payloads and carry no prefix in either folder.

## Shard Structure

```
Shards/(Source Remote) [Name]/     # or Shards/(Source Local) [Name]/
├── shard.yaml                # Manifest (required)
├── dev-init-<sh>.md          # Init (required), with a `# Headless` section when the shard runs headless
├── dev-setup-<sh>.md         # Setup lifecycle file (if setup: declared)
├── README.md                 # Documentation
├── skills/
│   └── dev-sk-<sh>-<name>.md
├── workflows/
│   ├── dev-wkfl-<sh>-<name>.md                 # both modes
│   └── dev-wkfl-<sh>-<name>.invocation.json   # optional
├── templates/
│   └── dev-tmp-<sh>-<name>-v<X.X>.md
├── knowledge/
│   └── dev-knw-<sh>-<name>.md
├── assets/
│   └── dev-ast-<sh>-<name>.<ext>
├── scripts/
│   └── dev-<name>.js
├── migrations/               # Optional
│   └── dev-mig-<sh>-<from>-to-<to>.md
└── install/                  # NOT prefixed
    └── *.md
```

For complete architecture details, see [[dev-knw-knap-architecture]].

## File Naming

All shard files use the shorthand (`<sh>`) as a namespace:

| File Type | Pattern | Example |
|-----------|---------|---------|
| Init | `init-<sh>.md` | `init-proj.md` |
| Setup | `setup-<sh>.md` | `setup-proj.md` |
| Skill | `sk-<sh>-<name>.md` | `sk-proj-create_task.md` |
| Workflow | `wkfl-<sh>-<name>.md` | `wkfl-proj-do_task.md` |
| Template | `tmp-<sh>-<name>-v<X.X>.md` | `tmp-proj-task-v0.1.md` |
| Knowledge | `knw-<sh>-<name>.md` | `knw-proj-lifecycle.md` |
| Asset | `ast-<sh>-<name>.<ext>` | `ast-proj-diagram.svg` |
| Migration | `mig-<sh>-<from>-to-<to>.md` | `mig-proj-1.0.0-to-1.1.0.md` |
| Install Payload | `inst-<sh>-<name>.md` (under `install/`, no `dev-` prefix) | `inst-mem-index.md` |
| Note Template | `otmp-<sh>-<name>.md` (under `install/`, no `dev-` prefix) | `otmp-proj-task.md` |
| Type Definition | `type-<sh>-<type>[_<subtype>].md` (under `install/`, no `dev-` prefix) | `type-proj-task.md` |
| Script | `<name>.js` (under `scripts/`; in the shard: `<name>.js`, in the source: `dev-<name>.js`) | `newtasknum.js` |

Source files add a `dev-` prefix (e.g., `dev-sk-proj-create_task.md`, `dev-ast-proj-diagram.svg`, `dev-mig-proj-1.0.0-to-1.1.0.md`). The only exception is `install/` — its contents are user-facing artifacts and carry no prefix.

## Modes

One workflow file serves both modes, and one init serves both modes. The mode (`interactive` or `headless`) comes from the Orbh session. A stage that differs in a headless session has a `> [!headless]` callout inside that stage, and the init has a `# Headless` section for the interface keys, the phase values, and the result delivery. The convention is in [[dev-knw-knap-architecture]] § Modes: One Workflow for Each Mode.

A headless workflow file (`hwkfl-<sh>-<name>.md`) and a headless init (`hinit-<sh>.md`) are removed (NUU Orbh Task 748). The CLI reads neither, and the health check gives a problem for each one: `removed: merge into <target> with wkfl-knap-migrate_headless_to_modes`.

- [[dev-wkfl-knap-migrate_headless_to_modes]]: merge the headless files of one shard source (`hwkfl-`, `hinit-`) into its normal files: `> [!headless]` callouts, one invocation file, and a `# Headless` section of the init.
- `flint shard knap check-modes <source folder>`: lists the headless files and the references that stay, and checks each invocation file: JSON, each `stage` heading, the quoting of tokens.

## Shard Manifest (shard.yaml)

The manifest defines identity (the package name `shard`, the shard id, the source id), dependencies, setup lifecycle, and installation behavior.

For the complete schema reference, see [[dev-knw-knap-manifest]].

```yaml
shard-spec: "0.4.0"
shard: "@nuucognition/shard-name"           # The package name, always quoted; the slug is the slug of the name
id: 00000000-0000-4000-8000-000000000000    # The shard id, minted by flint shard create — never edit
source:
  id: 00000000-0000-4000-8000-00000000000a  # The source id, minted by flint shard create — never edit
version: "1.0.0"
name: Shard Name
shorthand: sh
description: Use when a task does X         # One sentence that says when to use the shard
dependencies:
  "@nuucognition/flint": "^0.2"            # Always depend on Flint (core)
  "@nuucognition/notepad": "^1.0"          # A package name and a range
setup: full                                 # full | flint | local
types:
  - Task
install:
  - source: inst-sh-guide.md
    dest: Mesh/(System) Shard Name Guide.md
    mode: once
folders:
  - Mesh/Types/Tasks/
```

A source at `shard-spec: "0.3.0"` has `org:` in place of `shard:`, and it still parses. To upgrade it, run `flint migrate run` (the step `flint-0.6.0-to-0.7.0-s8` rewrites every source and its build; the Flint version stays `0.7.0`), then commit, then release.

## Authoring a Source

Before you create a shard, look for one that exists: `flint shard browse <word>` shows the shard registry and the shard sources of this machine. `flint shard create "<Name>"` makes a local source at `Shards/(Source Local) <Name>/`, mints the two ids, and builds the shard. Edit the source, then run `flint shard build <alias>` to make the shard again. `flint shard start` loads the build and prints a notice with `flint shard build <alias>` when the source changed after the build. `flint shard dev <alias> <url>` promotes the local source to a remote source; `flint shard release <alias>` tags a version and registers it. To edit a published shard, `flint shard clone @org/name` clones its source. After a change to a source, `flint shard broadcast <alias>` updates the shard in each Flint of this machine that installs it from this Flint.

To create a shard, use [[dev-wkfl-knap-create_shard]]. Run `flint shard start-dev knap` to see all available workflows and skills.

## Modules

A **module** is the other package kind: `@<org>/module/<slug>`, in `Modules/`, with the manifest `module.yaml` and the records in `[modules]` of `flint.toml`. A shard serves agents; a module serves the machine. Its code runs as a process (Python, Node.js, or an executable): a plan at `flint sync` that returns desired objects (cron schedules, stations) and own actions, commands under `flint module <name> <command>`, and an optional live process under the Flint server. Both kinds use one package core: the spec, the walk, the lock, Git sources, and the registry.

To create or change a module, use [[dev-wkfl-knap-knap_module]]. The contract for the author is [[dev-knw-knap-module]]; read it in full before you write module code. The templates are [[dev-tmp-knap-module_yaml-v0.1]], [[dev-tmp-knap-module_python-v0.1]], and [[dev-tmp-knap-module_typescript-v0.1]]. The `flint module` commands and the rules for a person who installs a module are in [[knw-f-cli_modules]].

## Shard CLI

`flint shard` is the only supported way to change shard state. Every authoring action — create, build, dev, clone, release, install, update, fork, rename, id, uninstall, run scripts, migrate — has a CLI command. A command names a shard by a `<ref>`: its alias, shorthand, address, or id; a former address or a former shorthand resolves with the note `moved: <old> is now <new>` ([[dev-knw-knap-cli]] § The Ref). A rename is `flint shard rename <alias> --name "<Name>"` (one manifest edit). A consumer that reads the source, a place, or a build heals at `flint sync`; a copy from the shard registry heals at `flint shard install` ([[(Spec) Flint Shards . Rename]] § Every Consumer). Always use the CLI; do not edit `flint.json#shards` or `.flint/shards.json`, do not write `id`, `source.id`, `formerNames`, or `of` by hand, and do not rename folders by hand.

For the full command surface, the package spec `@org/name[@version][#place]`, the resolution walk, the authoring flow, and anti-patterns, see [[dev-knw-knap-cli]].

## Note Templates

A shard can give note templates: human-facing templates for Templater, the template picker in Obsidian. A note template is not an agent template:

| Type | Prefix | Location | Audience |
|------|--------|----------|----------|
| Agent templates | `tmp-` | `templates/` of the build | Agents (bracket syntax, generation instructions) |
| Note templates | `otmp-` | `Shards/(Shards) Obsidian Templates/` | Humans (Templater syntax, pre-filled frontmatter) |

A note template uses Templater syntax. Templater resolves it each time a person makes a note from the template, so each note gets its own id and date:

- `<% crypto.randomUUID() %>` gives a new id.
- `<% tp.date.now("YYYY-MM-DD") %>` gives the date of today.

The install copies a note template byte for byte. It does not resolve `{{uuid}}` or `{{date}}` in a note template, and it adds no `#readonly` tag (a note made from the template would copy the tag). The record lists the file with the payload kind `note-template`. A health rule gives a warning for each unresolved `{{uuid}}` or `{{date}}` in a note template, in a source and in an installed copy.

The install always writes a note template with `force` semantics and a conflict check. It writes the file when the file is absent, or when the file has the new bytes or the recorded bytes. It keeps a changed copy and gives the next command `flint shard reinstall <alias> --replace-note-templates`. That command saves a backup of the changed copy, then writes the note template of the shard.

`flint shard type add <Name> --shard <ref> --note-template` scaffolds a note template in Templater syntax and its `install:` entry (`--obsidian` is a hidden alias of the flag). Declare a note template in `shard.yaml` with `mode: force`:

```yaml
install:
  - source: otmp-proj-task.md
    dest: "Shards/(Shards) Obsidian Templates/otmp-proj-task.md"
    mode: force
```
