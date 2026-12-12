---
description: "Complete shard.yaml schema reference — the package name (shard), the two ids (id, source.id), formerNames, of, the dependency map, install modes, setup lifecycle, scripts, types"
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

# Knowledge: Shard Manifest (shard.yaml)

Complete reference for the `shard.yaml` manifest file — the configuration that defines a shard's identity, dependencies, runtime requirements, and installation behavior.

The manifest lives in the **source** (`Shards/(Source Local) <Name>/` or `Shards/(Source Remote) <Name>/`). The **build** carries a copy of it. So the shard names itself, and the build carries its provenance. The words are the words of the glossary of the spec: [[(Spec) Flint Shards#Glossary]].

## Full Schema

```yaml
# Required fields
shard-spec: "0.4.0"                  # Shard spec version (conformance level)
shard: "@nuucognition/shard-name"    # The package name, always quoted. The slug is slugKey(name). The address is @nuucognition/shard/shard-name. No org: "@/shard-name"
id: 00000000-0000-4000-8000-000000000000  # The shard id (uuid v4 or v7). `flint shard create` mints it. Optional for the parser.
source:                              # The source block
  id: 00000000-0000-4000-8000-00000000000a  # The source id. `flint shard create` mints it.
version: "1.0.0"                     # Semantic versioning (major.minor.patch)
name: Shard Name                     # The Display Name law; Proper Case is the convention
shorthand: sh                        # lowercase-letters-only identifier (any length)
description: Use when a task does X  # One sentence that says when to use the shard

# Optional fields — written by the CLI, never by hand
formerNames:                         # One line per rename of the name (flint shard rename --name)
  - name: Old Name
    slug: old-name
    at: 2026-09-23T01:19:42.168Z
formerShorthands: [osh]              # One entry per rename of the shorthand (flint shard rename --shorthand)
of:                                  # The origin of a fork (flint shard fork); source.of names the origin source
  id: 00000000-0000-4000-8000-000000000001
  address: "@nuucognition/shard/notepad"

# Optional fields
dependencies:                        # A map from package name to range
  "@nuucognition/flint": "^0.2"     # caret range
  "@nuucognition/notepad": "~1.1.3" # tilde range; "1.1.3" is an exact version; "" is any version

setup: full                          # Setup scope: full | flint | local

types:                               # Artifact types managed by the shard
  - Task                             # Installs type definition to Mesh/Metadata/Types/
  - Note.Concept                     # Subtype with dot separator

folders:                             # Directories to create in flint root
  - Mesh/Types/Tasks/               # Artifact storage folder

install:                                      # Files to install into the workspace (never a dashboard)
  - source: inst-proj-guide.md                # inst-<sh>-<name>.md in install/
    dest: Mesh/(System) Projects Guide.md      # literal target filename in dest
    mode: once                                 # Install only if not present (default)
  - source: inst-proj-init.md
    dest: Mesh/(System) Init.md
    mode: force                                # Overwrite on every install/sync
```

## Field Reference

### `shard-spec` (required)

Declares which version of the shard packaging specification this shard follows. Currently `"0.4.0"`.

All shards must include this field. It allows tooling to handle backwards compatibility when the spec evolves.

**Spec versions:**
- `"0.1.0"` — Original spec. Init files contained hardcoded Skills/Workflows/Templates/Knowledge tables. Skill/workflow files started with `Ensure you have [[init-<sh>]] in context before continuing.`
- `"0.2.0"` — Progressive disclosure. Init files strip discovery tables and declare `required-reading` in YAML frontmatter. Every skill/workflow/template/knowledge file has `description` YAML frontmatter. Skill/workflow context lines use `Run `flint shard start <shorthand>` if you haven't already.` — `flint shard start` assembles the manifest dynamically.
- `"0.3.0"` — The shard is a package. The manifest carries the shard `id`, the `org`, and the `source` block with the source id, and the CLI writes `formerNames`, `formerShorthands`, and `of`. `dependencies` is a map from package name to range.
- `"0.4.0"` — The package name. The field `shard` holds the package name `"@<org>/<slug>"` and replaces the field `org`. `org:` is a parse error.

A `"0.3.0"`, `"0.2.0"`, or `"0.1.0"` manifest still parses. A `"0.4.0"` manifest without `shard`, `id`, or `source` is valid; `flint shard status <alias> --health` reports them as missing with the next command `flint shard id <alias>`. `flint sync` gives an `outdated-spec` notice for a source below the current spec (a notice: sync never changes a source). To go from `0.3.0` to `0.4.0`, run `flint migrate run` (the step `flint-0.6.0-to-0.7.0-s8` rewrites every source and its build; the Flint version stays `0.7.0`), then commit, then release. To go from `0.2.0` to `0.4.0`, set `shard-spec: "0.4.0"` and run `flint shard id <alias>`. To go from `0.1.0` to `0.2.0` first, use the [[dev-wkfl-knap-migrate_shard_spec_0.1.0_to_0.2.0]] workflow; it invokes the `prefix-shard` script for the `dev-` filename pass.

### `id` (expected from spec `0.3.0`)

The **shard id**: the stable identity of the shard (the built package). A uuid v4 (v7 is accepted), stored in lowercase. The parser accepts a manifest with no `id`, but a shard without one gets only a held id in each Flint (see below). The id never changes. A title rename and a shorthand rename keep it. The lock of every Flint (`flint.json#shards[<id>]`) keys the shard by it, and the registry keeps the record by it.

- `flint shard create` mints the shard id and the source id.
- `flint shard id <alias>` fills an absent shard id, source id, and `shard` (the org of the Flint and the slug of the name) into a source. On a `0.3.0` manifest it fills `org` in place of `shard`. It fills only absent values. On a remote source that is dirty or on a work branch it prints a notice and the next command `flint shard push <alias>`.
- A shard that is only a build never mints an id. `flint shard id` refuses it with `not-a-source`.
- A clone never mints: the ids come with the files.
- An installed package with no id gets a **held id**: the Flint mints one, keeps it in `flint.json#shards[<id>]` with `held: { binding: { request, hash } }`, and never writes it into the package. `flint shard list` marks it `(held)`. The held id retires into the real id when the registry answers `resolve?hash=` with a record, or when a later install of the same package carries an id: the held record gets `mergedInto: <package id>`.

### `shard` (expected from spec `0.4.0`)

The **package name** of the shard in the short form `"@<org>/<slug>"`, for example `shard: "@nuucognition/knap"`. It is the same string that `flint.toml` (`source = "@nuucognition/knap"`), the dependency map, and the `flint shard` commands use. The address is the full form `@<org>/shard/<slug>`. The short form is valid on input in a shard context (`[shards]`, `dependencies`, `flint shard` commands). The parser also accepts the full form in `shard`; the CLI always writes the short form.

- Always quote the value. YAML reserves `@` as an indicator, and a plain scalar cannot start with it: `shard: @nuucognition/knap` does not parse.
- The slug MUST be `slugKey(name)`. A mismatch is a manifest error: `Invalid "shard": the slug "x" is not the slug of the name "Y" ("y")`. The name stays the Display Name. The slug is stored twice, and this rule guards the copy.
- `"@/<slug>"` means no org: the package resolves in this machine only, as `@/shard/<slug>`.
- The org of the package is the first segment of `shard`. The org of the Flint stays in `flint.json#org`.
- `flint shard create` and `flint shard fork` write the org of the Flint (`flint.json#org`) and the slug of the name, or `"@/<slug>"` in a Flint with no org. They write no `org`.
- `flint shard id <alias>` fills an absent `shard` on a `0.4.0` manifest. A present value stays.
- `flint shard rename <alias> --name "<New Name>"` edits two lines: `name` and `shard` (the new slug, the same org). On a `0.3.0` manifest with no `shard:` line, it edits `name` only. `flint shard rename --shorthand` does not change `shard`.
- `flint shard release` refuses a source with no `shard`, with the next command `flint shard id <alias>`.

The org is not a GitHub owner. GitHub is a location of the source, which the registry records.

**`org` (spec `0.3.0` and below).** A manifest below `0.4.0` stores the org slug in the field `org` (for example `org: nuucognition`). An absent or empty `org` means no org. `org:` parses at `0.3.0`, `0.2.0`, and `0.1.0` forever, because every published version of every shard keeps it. At `0.4.0`, `org:` is a parse error: `Invalid "org": the field is "shard" since spec 0.4.0 (shard: "@<org>/<slug>")`. A manifest below `0.4.0` can also carry `shard`; when `org` and `shard` name different orgs, the manifest does not parse. On a `0.3.0` manifest, `flint shard id <alias>` fills an absent `org` and writes no `shard`. To upgrade, run `flint migrate run` (the step `flint-0.6.0-to-0.7.0-s8` rewrites every source and its build; the Flint version stays `0.7.0`), then commit, then release.

### `source` (expected from spec `0.3.0`)

`{ id, of? }`: the block of the source. `id` is the **source id**: the id of the files that a person edits. A source always has an id, also a local source.

- `flint shard create` mints it with the shard id.
- `flint shard dev` promotes a local source to a repository and keeps the source id.
- `flint shard clone` never mints: the id comes with the files.
- `flint shard fork` mints a new source id and writes `source.of: { id: <origin source id> }`.

The build copies the block, so the lock and the registry can name the source of each version.

### `formerNames` (optional, CLI-written)

A list of `{ name, slug, at }`, oldest first. `flint shard rename <alias> --name "<New Name>"` appends one line with the old name, its slug (`slugKey`), and the ISO time. The lock keeps a copy; `flint shard release` sends it to the registry. A former name resolves as a ref only in its address form (`@org/<former slug>` or `@org/shard/<former slug>`), with a `moved` note; a bare former slug is `not-found` ([[dev-knw-knap-cli]] § The Ref). A consumer that reads the source, a place, or a build heals on `flint sync`; a copy from the shard registry heals on `flint shard install` ([[(Spec) Flint Shards . Rename]] § Every Consumer). Do not write it by hand.

### `formerShorthands` (optional, CLI-written)

A list of shorthands, oldest first. `flint shard rename <alias> --shorthand <new>` appends the old shorthand. A former shorthand still resolves, with a `moved` note. An empty list is absent.

### `of` (optional, CLI-written)

`{ id, address? }`: the shard that this shard was forked from. `flint shard fork` writes it. The `id` is the truth; `address` is a cache of the package address at the time of the fork. A fork always has a new shard id and a new source id of its own, and records `of` on each:

```yaml
shard-spec: "0.4.0"
shard: "@nuucognition/notepad-nathan"
id: 7948fa19-469b-4ce4-ba22-888554530bd2
name: Notepad Nathan
shorthand: ntpn
source:
  id: f406afc5-cd8f-4460-8859-68000f4ec616
  of:
    id: 5b1c9e02-7a41-4c11-9d7e-0f3a2b6c8d10
of:
  id: 76d64e3e-3c05-4391-a39e-22001fb2e20a
  address: "@nuucognition/shard/notepad"
```

### `version` (required)

Semantic version string. Format: `major.minor.patch`

- **major**: Breaking changes to the shard's interface (renamed files, removed skills, changed template structure)
- **minor**: New capabilities added (new skills, workflows, templates)
- **patch**: Bug fixes, documentation improvements

Start at `"1.0.0"` for first release. Use `"0.1.0"` for development/pre-release shards.

### `name` (required)

The name of the shard. It follows the **Display Name law** of `@nuucognition/entity`, the law of the name of a Flint. `flint shard create`, `rename --name`, `fork --name`, and the manifest parser apply it:

- Allowed: the core characters `A-Z a-z 0-9`, the structural characters (space and `-`), and the volatile characters `' ’ , . ! & + ; @`. Every other character is forbidden, for example `/ # { } ( ) [ ] " : ? * < > |`.
- At least one letter or digit; no trailing dot; no trailing space; never ` . `.
- The slug is `slugKey(name)`, the one fold of a shard name: lowercase, drop the volatile characters, join the parts with `-`. `Meeting Notes` gives `meeting-notes`; `R&D Tools` gives `rd-tools`.
- Proper Case (`Meeting Notes`) is the convention. `flint shard status <alias> --health` warns `name is not Proper Case: "<name>" (the convention; the name is valid)`; it never refuses.

The address is `@<org>/shard/<slug>`: `name: Notepad` with `shard: "@nuucognition/notepad"` is `@nuucognition/shard/notepad`. The slug of `shard` MUST be the slug of the name. A rename (`flint shard rename --name`) therefore edits `name` and `shard` and moves the address; the id does not change. The build folder is the name when the alias of the shard in the Flint is the slug of the name, else the alias as a Title. The type files keep the name in their qualifier `(<Name> Shard)` also when the alias differs. The rule is stated once in [[(Spec) Flint Shards . Manifest]] § The Name.

Examples: `Projects`, `Living Documents`, `OrbCode`, `Knap`, `R&D Tools`

### `shorthand` (required)

A lowercase-letters-only identifier used as the namespace prefix in every file name:

- `init-<sh>.md`
- `sk-<sh>-name.md`
- `wkfl-<sh>-name.md`
- `tmp-<sh>-name.md`
- `knw-<sh>-name.md`

**Rules:**
- Lowercase letters only (pattern: `/^[a-z]+$/`)
- Any length (one character is fine — Flint shard uses `f`)
- MUST be unique in one Flint. An install whose shorthand another shard uses is refused before any write: `the shorthand <sh> is used by <alias>`.

Pick the shortest unambiguous form: short shorthands compose well into long filenames. Examples in the wild: `f`, `proj`, `inc`, `ld`, `ntpd`, `orbc`, `knap`.

### `description` (required)

One sentence that says when to use the shard. 12–20 words is the recommendation (at most 25 words and 200 characters); no command checks the length. Keep the discovery and safety terms: the names of the artifacts, the commands, and the risks.

The shard index (`.flint/shard-index.md`) shows the description of each shard of a Flint, beside its shorthand and its name. An agent reads the index before a task and loads only the shards whose line matches the task. Thus the description decides if an agent loads the shard. `flint shard start` also prints it, and `flint shard browse <query>` searches it.

- Say when to use the shard, not what its files are: `Use when a task …`. For a shard that each session loads: `Load at the start of each session: …`.
- Name the things that the task touches (the artifacts, the commands, the tools).
- Write one line, with no line break. Quote the value when it has a colon and a space.

```yaml
description: "Use to create, change, check, or release a shard or module: templates, manifest rules, module contract, and commands."
```

### `dependencies` (optional)

A map from a package name to a range. A dependency names a shard, never a source.

```yaml
dependencies:
  "@nuucognition/flint": "^0.2"     # Core — almost always required
  "@nuucognition/notepad": "~1.1.3"
  "@nuucognition/plan": ""          # any version
```

| Part | Form |
|------|------|
| Key | A package name: the short form `@org/name` or the full form `@org/shard/name`. The key has no range and no place. |
| Value | A range: an exact version `1.1.3`, a caret range `^1.1`, or a tilde range `~1.1.3`. `""` is any version. Nothing else parses (not `*`, `1.x`, or `>=1`). |

**Rules:**
- A key that does not parse, a key with a range or a place, a value that is not a range, and one package named twice are manifest errors (`manifest-error`).
- A dependency is satisfied by a shard record of this Flint with that address and a version inside the range. When the lock of the dependent names the id of the dependency, the id is checked too.
- Install is transitive by default. The CLI plans every missing dependency before any write, prints one line per package with the spec that it resolves (`will install <Name> from <spec> (needed by <Name>)`), then installs them in order and the shard last. `--no-deps` installs the shard alone and prints the missing dependencies.
- A cycle is refused, and the reason names the chain.
- A missing dependency is a not-current line in `flint sync` with the next command `flint shard install '@org/name@<range>'`. A present dependency outside its range is a not-current line (`dependency-out-of-range`) with the same next command.
- `flint shard status <alias>` shows the state of each dependency, for example `@nuucognition/shard/plan@^0.4 satisfied by plan (<id>)`.

> **Legacy input.** The list form of spec `0.3.0` before the package model (`- { source: NUU-Cognition/shard-flint, id?, version? }`, where `version` is a floor) and the older `depends:` list still parse. New manifests use the map. The step `s5` of the Flint migration `flint-0.6.0-to-0.7.0` rewrites a list into the map when every entry names a shard of the Flint whose source is there; an entry with no floor becomes `""`, and a floor `x.y.z` becomes `^x.y.z` only when that shard is inside it. Else the list stays, with a warning.

### `setup` (optional)

Declares that the shard requires one-time setup and on which layer the flag lives.

```yaml
setup: full     # The Flint layer and the local layer
setup: flint    # The Flint layer only
setup: local    # The local layer only
```

| Value | Flint layer (`flint.json#shards[<id>].setup`, committed) | Local layer (`.flint/shards.json` `shards[<id>].setup`, this machine) |
|-------|------|------|
| `full` | Yes | Yes |
| `flint` | Yes | No |
| `local` | No | Yes |
| *(omitted)* | No | No |

A layer holds one of `required`, `not-required`, `completed`, or `none` (the layer is not declared).

When `setup` is declared:
- A companion `dev-setup-<sh>.md` file must exist at the shard root (installed as `setup-<sh>.md`). The installer refuses to install a shard that declares `setup` but has no setup file.
- The install writes `required` into each declared layer of the record. There are no state files.
- `flint shard start` reads both layers from the records. When a layer is `required`, it prints `FORCE SETUP`, the setup file, and the banner `SETUP REQUIRED`, and exits 1. The init content is withheld until the layer is `completed`.

**Inspecting and transitioning state — `flint shard setup`:**

```bash
flint shard setup <alias>                          # show the state of both layers
flint shard setup <alias> --complete               # mark all manifest-declared layers as completed
flint shard setup <alias> --complete --scope flint # only the Flint layer
flint shard setup <alias> --complete --scope local # only the local layer
flint shard setup <alias> --complete --scope both  # both, regardless of manifest scope
flint shard setup <alias> --reset                  # back to required (force a re-setup pass)
```

The default `--scope` is derived from `manifest.setup`: `full` → both layers, `flint` → the Flint layer, `local` → the local layer. The command prints the state after the change. A layer with no record prints `(no record)`.

**Note:** The `setup` field in `shard.yaml` declares the scope. The `setup` field of a record tracks the state (`required`, `not-required`, `completed`, `none`). These are different fields with the same name.

### `types` (optional)

Artifact types the shard manages. Each entry installs a type definition file from `install/` to `Mesh/Metadata/Types/` with a shard-qualified destination name.

```yaml
types:
  - Task                      # → (Type) Task (Projects Shard).md
  - Report                    # → (Type) Report (Reports Shard).md
  - Note.Concept              # → (Type) Note . Concept (Flint Shard).md
```

Naming rules (parser-enforced):

- Each word with a capital letter; letters, numbers, and spaces only on each segment.
- Format: `Type`, `Multi Word Type`, or `Type.Subtype` (one level of nesting).
- Pattern: `/^[A-Z][A-Za-z0-9]*(?: [A-Z][A-Za-z0-9]*)*(?:\.[A-Z][A-Za-z0-9]*(?: [A-Z][A-Za-z0-9]*)*)?$/`

**Source / destination resolution, the two-separator asymmetry, and install behaviour are documented authoritatively in [[dev-knw-knap-architecture]] § Type Installation.** In short: source filenames use `_` (`type-<sh>-<lower_snake>.md`), destination paths keep the type name with ` . ` for subtypes, and authors never write a separate `install:` entry for types.

`types:` does **not** create artifact storage folders. Use `folders:` for that. See [[knw-f-types]] for the artifact-side conventions of types in the Mesh.

### `folders` (optional)

Plain directory paths (from flint root) to create during installation. Created empty if they don't exist. Use for artifact storage folders and any other folders the shard needs.

Do not declare an archive folder (NUU Flint Task 1362). An archived artifact stays in its folder with the status `archived`. `Mesh/Archive/` is gone: the flat section `Mesh/Sections/(Section) Archive/` holds the old archive files, and no shard moves a new file there.

```yaml
folders:
  - Mesh/Types/Tasks/             # Artifact storage
```

Since `types:` only installs type definition files, shards that need artifact storage folders must declare them explicitly here.

### `install` (optional)

Array of file mappings. Each entry copies a file from the shard's `install/` folder to a destination in the flint root.

```yaml
install:
  - source: inst-proj-guide.md
    dest: Mesh/(System) Projects Guide.md
    mode: once
```

**Fields:**

| Field | Type | Default | Purpose |
|-------|------|---------|---------|
| `source` | string | required | Filename in `install/` folder. Must be `inst-<sh>-<name>.md` or `otmp-<sh>-<name>.md`. No `dev-` prefix — install files are user-facing artifacts. |
| `dest` | string | required | Destination path from flint root — this is where the literal target filename (e.g. `(System) Flint Init.md`) lives |
| `mode` | `once` \| `force` | `once` | Overwrite behavior |

**Source naming convention:** the `source` file inside `install/` is shard-namespaced (`inst-<sh>-<name>.md` for general payloads, `otmp-<sh>-<name>.md` for note templates). The user-facing filename — e.g. `(System) Flint Init.md` or `(Memory) INDEX.md` — appears only in `dest`. This keeps the `install/` folder self-describing (every file clearly belongs to this shard) and keeps target naming at the workspace layer.

**No dashboard.** A shard installs no `(Dashboard)` file (NUU Flint Task 1375). An `install:` entry holds a system file, a folder anchor, or a note template. A dashboard is a note that a person makes. When a new version of a shard drops an entry, its install deletes the payload when the payload has no change, and keeps a changed copy (NUU Flint Task 1371).

Type definition files (`type-<sh>-<type>.md`) also live in `install/` but are **not** declared under `install:` — they are driven by the `types:` field and resolved automatically.

**Install modes:**
- `once` (default) — Install only if the destination doesn't exist. Users may customize it and the shard won't overwrite their changes.
- `force` — Overwrite on every install and sync. Use for files that must stay in sync with the shard.
- A note template (`otmp-`) always installs with `force` semantics and a conflict check: a changed copy stays, and the next command is `flint shard reinstall <alias> --replace-note-templates`. Declare it with `mode: force`.

> **Backward compat:** Legacy boolean fields `once: true` and `force: true` are still accepted and resolved to the equivalent `mode` value. New manifests should use `mode`.

### `repos` (optional)

External git repositories the shard expects to be cloned into the workspace at install time. Each entry pins a remote at an immutable ref (SHA or tag). Repos are cloned into the workspace repo folder of the Flint — `Workspace/Repos/<Name>/` — so multiple shards can share the same clone without nesting. Git ignores `Workspace/Repos/`.

```yaml
repos:
  - name: My Helper Tool                            # each word with a capital letter
    remote: NUU-Cognition/my-helper-tool            # owner/repo
    ref: v1.4.0                                     # tag, or 40-char SHA
  - name: Vendor Sdk
    remote: vendor-org/sdk
    ref: 9f3c1d4e7a8b2c6d5e4f3a2b1c0d9e8f7a6b5c4d   # SHA pin
```

**Fields (all required per entry):**

| Field | Type | Purpose |
|-------|------|---------|
| `name` | string | The repo name, each word with a capital letter. Becomes the folder name under `Workspace/Repos/`. Must be unique workspace-wide. |
| `remote` | string | Git remote in `owner/repo` form. The installer clones `https://github.com/<owner>/<repo>.git`. |
| `ref` | string | Immutable ref — a tag or a 40-char SHA. Branch names (`main`, `master`, `develop`, `development`, `trunk`, `HEAD`) are rejected at parse time. |

**Convergence semantics (every install / `flint shard pull`):**

| State | Action |
|-------|--------|
| Folder missing | `git clone` then detached `git checkout <ref>` |
| Folder present, pin matches HEAD | No-op |
| Folder present, pin differs | `git fetch --tags --prune origin` then detached `git checkout <ref>` (no reset, no stash) |
| Working tree dirty | Refuse and report — never auto-stash, never auto-discard |

The installer never runs `git reset --hard`. Local edits inside a clone are preserved between installs; the installer only converges with `git fetch` and a detached `git checkout`.

**Cross-shard sharing:**

Multiple shards may declare the same `name` so long as `remote` and `ref` agree. Two shards declaring the same `name` with conflicting `remote` or `ref` is a hard error (the installer reports the conflict, listing every shard that contributed a declaration).

**Pinning:**

Resolved SHAs are persisted in `flint.json#repos[<Name>] = { remote, ref, sha }`. The lockfile is the source of truth for which clones are present. Refcount-style cleanup: when no shard or source still declares a given `name`, the next install removes the lockfile entry (the on-disk folder is left in place — the user may delete it manually).

**Failure modes (every category is reported, never silently skipped):**

| Category | Trigger |
|----------|---------|
| `permission` | `git clone` denied (private repo, missing credentials) |
| `network` | Clone or fetch failed due to DNS / connection / timeout |
| `bad-ref` | Pinned ref does not exist in the remote |
| `dirty-tree` | Working tree has uncommitted changes that would conflict with the Git checkout |
| `conflict` | Two shards declare the same `name` with disagreeing `remote`/`ref` |

The installer collects all failures and reports them together — one bad repo does not abort the others.

## Auto-Discovered (No Declaration Needed)

Some things are not declared in `shard.yaml` — they are discovered at runtime from the filesystem:

| Concern | Where discovered | Command name / Resolution |
|---------|------------------|---------------------------|
| Scripts | `scripts/*.js` (auto-walks the folder) | Command stem = filename (dev prefix stripped). `dev-new-task-number.js` → `flint shard <sh> new-task-number` |
| Skills | `skills/**` (recursive) | Discovery + `description` frontmatter read by `flint shard start` |
| Workflows | `workflows/**` (recursive) | Discovery + `description` frontmatter |
| Templates | `templates/**` (recursive) | Discovery + `description` frontmatter |
| Knowledge | `knowledge/**` (recursive) | Discovery + `description` frontmatter |
| Headless files (removed) | `hinit-<sh>.md`, `hwkfl-*` files | Not read (NUU Orbh Task 748). The health check gives a `removed: merge into …` problem. One workflow and one init serve both modes: see [[dev-knw-knap-architecture]] § Modes: One Workflow for Each Mode |
| Invocation files | `workflows/wkfl-<sh>-<name>.invocation.json`, beside the Markdown workflow | Discovery by file name. `flint shard start` lists each one under `## Invocations` with its `flint shard invoke` command. Format: [[dev-knw-knap-invocations]] |

Only things with no filesystem signature of their own need explicit declaration: `types` (what type name a file represents), `folders` (paths outside `Mesh/Metadata/Types/`), `install` (source→dest mapping), `dependencies`, and `setup` scope.

## YAML Quoting Guide

YAML is permissive about unquoted strings. Leaving strings unquoted keeps manifests clean. Quote only when needed:

**Do NOT need quotes:**
- Plain strings with spaces: `name: My Shard`, `description: Use when a task creates, plans, or tracks the tasks of a project`
- Paths with parentheses: `dest: Mesh/(System) Projects Guide.md`, `dest: Mesh/Metadata/Types/(Type) Task (Projects Shard).md`
- Enum-like values: `setup: full`, `mode: once`, `state: active`
- Plain identifiers: `shorthand: proj`

**DO need quotes:**
- Version numbers: `version: "1.0.0"` — otherwise YAML may interpret `1.0` as a float (`1.0.0` parses fine as a string, but `"1.0.0"` is defensive and consistent)
- `shard-spec: "0.4.0"` — same reason
- `shard: "@nuucognition/knap"` — the value starts with `@`
- Strings that look like booleans or keywords: `"yes"`, `"no"`, `"true"`, `"false"`, `"null"`, `"on"`, `"off"`
- Strings starting with YAML metacharacters: `{`, `}`, `[`, `]`, `,`, `&`, `*`, `!`, `|`, `>`, `'`, `"`, `%`, `@`, `` ` ``, `#`
- Strings starting or ending with whitespace (rare)
- Anything containing a colon followed by a space (`: `), for example a description `"Use when a task …: the rules and the templates"`

**Convention:** use double quotes when quoting is needed. Single quotes are allowed but mix poorly with apostrophes in descriptions.

Examples:

```yaml
name: Projects                                  # no quotes
description: Use when a task tracks a project   # no quotes
shorthand: proj                                 # no quotes
shard-spec: "0.4.0"                             # quoted (version string)
shard: "@nuucognition/projects"                 # quoted (starts with @)
version: "1.0.0"                                # quoted (version string)
setup: full                                     # no quotes (enum)
folders:
  - Mesh/Types/Tasks/                           # no quotes
install:
  - source: inst-proj-guide.md                  # inst-<sh>-<name> source
    dest: Mesh/(System) Projects Guide.md       # literal target name; no quotes (parens are fine)
    mode: once                                  # no quotes
```

## Deprecated Fields

The legacy `state: true` boolean, the `requires: { cli, workspace }` block, and `scripts:` declarations are predecessors of the `setup:` field and auto-discovery model. Their handling depends on the manifest's `shard-spec`:

| Field | On `shard-spec: "0.2.0"`, `"0.3.0"`, and `"0.4.0"` | On `shard-spec: "0.1.0"` |
|-------|--------------------------|--------------------------|
| `state: true` | **Hard error** (parser refuses the manifest) | Warning. Health checks treat `state: true` as `setup: full`. |
| `requires.cli` / `requires.workspace` | **Hard error** | Warning. |
| `scripts:` (explicit list) | **Hard error** | Warning. Scripts are auto-discovered from `scripts/*.js` regardless. |
| `repos:` (when paired with the above legacy fields) | Allowed at the modern slot — see [`repos`](#repos-optional). The error is in pairing it with `state:` / `requires:` on the same manifest. | n/a |

Migration path: bump `shard-spec` to `"0.2.0"`, delete the legacy blocks, add a `setup:` value, and ship a `dev-setup-<sh>.md` describing the steps that used to live under `requires:`. The [[dev-wkfl-knap-migrate_shard_spec_0.1.0_to_0.2.0]] workflow runs the full transition (the `prefix-shard` script handles the `dev-` filename pass).

## Install Placeholders

Files in the `install/` folder support these placeholders, resolved at install time:

| Placeholder | Resolved To | Example |
|-------------|-------------|---------|
| `{{uuid}}` | Random UUID v4 | `a1b2c3d4-e5f6-7890-abcd-ef1234567890` |
| `{{date}}` | Current date | `2026-04-14` |

Use them in system files that need a unique id or a date at install. A note template (`otmp-`) does not use them. The install copies a note template byte for byte, and Templater resolves its own syntax when a person makes a note: `<% crypto.randomUUID() %>` for the id, `<% tp.date.now("YYYY-MM-DD") %>` for the date. A health rule gives a warning for each `{{uuid}}` or `{{date}}` in a note template.

## Common Patterns

### Full Artifact Shard

```yaml
shard-spec: "0.4.0"
shard: "@nuucognition/projects"
id: 00000000-0000-4000-8000-000000000000
source:
  id: 00000000-0000-4000-8000-00000000000a
version: "1.0.0"
name: Projects
shorthand: proj
description: Use when a task creates, plans, or tracks the tasks of a project
dependencies:
  "@nuucognition/flint": "^0.2"
  "@nuucognition/notepad": "^1.0"
types:
  - Task
folders:
  - Mesh/Types/Tasks/
```

### Minimal Shard

```yaml
shard-spec: "0.4.0"
shard: "@nuucognition/living-documents"
id: 00000000-0000-4000-8000-000000000000
source:
  id: 00000000-0000-4000-8000-00000000000a
version: "1.0.0"
name: Living Documents
shorthand: ld
description: Use when a task marks a document as living or dead, or reads that state
dependencies:
  "@nuucognition/flint": "^0.2"
```

### Shard with Note Templates

```yaml
shard-spec: "0.4.0"
shard: "@nuucognition/projects"
id: 00000000-0000-4000-8000-000000000000
source:
  id: 00000000-0000-4000-8000-00000000000a
version: "1.0.0"
name: Projects
shorthand: proj
description: Use when a task creates, plans, or tracks the tasks of a project
dependencies:
  "@nuucognition/flint": "^0.2"
  "@nuucognition/notepad": "^1.0"
types:
  - Task
install:
  - source: otmp-proj-task.md
    dest: Shards/(Shards) Obsidian Templates/otmp-proj-task.md
    mode: force
```

### Shard with Setup

```yaml
shard-spec: "0.4.0"
shard: "@nuucognition/my-integration"
id: 00000000-0000-4000-8000-000000000000
source:
  id: 00000000-0000-4000-8000-00000000000a
version: "1.0.0"
name: My Integration
shorthand: mi
description: Use when a task reads or writes the records of the external service
dependencies:
  "@nuucognition/flint": "^0.2"
setup: full
```

Requires a companion `dev-setup-mi.md` (installed as `setup-mi.md`) describing credential configuration and other setup steps. If the shard needs scripts, drop them in `scripts/` — they're auto-discovered, no manifest declaration needed.

## Validation Rules

A valid `shard.yaml` must have:
- [ ] `shard-spec` — `"0.4.0"`, `"0.3.0"`, `"0.2.0"`, or `"0.1.0"` (an `outdated-spec` notice below `"0.4.0"`; any other value is refused)
- [ ] `id` and `source.id` — uuids v4 or v7 when present (expected from `"0.3.0"`; fill them with `flint shard id <alias>`)
- [ ] `shard` — a quoted package name, `"@<org>/<slug>"` or the full form `"@<org>/shard/<slug>"`, whose slug is `slugKey(name)` (expected from `"0.4.0"`; fill it with `flint shard id <alias>`)
- [ ] `org` — absent at `"0.4.0"` (a parse error there); below `"0.4.0"`, a kebab slug when present, and the org of `shard` when both are present
- [ ] `version` — valid semver string (`major.minor.patch`)
- [ ] `name` — passes the Display Name law (a warning if it is not Proper Case)
- [ ] `shorthand` — non-empty lowercase-letters-only string (any length; pattern `^[a-z]+$`)
- [ ] `description` — non-empty single-line string (the convention: one sentence that says when to use the shard)
- [ ] Every `dependencies` key is a package name (`@org/name` or `@org/shard/name`) with no range and no place
- [ ] Every `dependencies` value is an exact version, a caret range, a tilde range, or `""`
- [ ] All `types[]` entries match `Type` or `Type.Subtype`, each word with a capital letter
- [ ] All `install[].source` files exist in the `install/` folder
- [ ] All `install[].source` filenames start with `inst-<sh>-` or `otmp-<sh>-` (no literal target names)
- [ ] All `install[].dest` paths are relative to flint root
- [ ] `install[].mode` is `"once"` or `"force"` (legacy `once: true` / `force: true` still accepted)
- [ ] `setup` is `"full"`, `"flint"`, or `"local"` (if present)
- [ ] If `setup` is declared, `dev-setup-<sh>.md` must exist
- [ ] No circular dependencies
- [ ] All `repos[].name` have each word with a capital letter and are unique within the manifest
- [ ] All `repos[].remote` are `owner/repo` form
- [ ] All `repos[].ref` are tags or 40-char SHAs (branch names rejected: `main`, `master`, `develop`, `development`, `trunk`, `HEAD`)

Validation is permissive for the convention (a name that is not Proper Case) — it produces a warning, not an error. A name that breaks the Display Name law is an error. Missing required fields, type mismatches, and path traversal attempts produce errors. Legacy fields (`state`, `requires`, `scripts`) produce warnings on `shard-spec: "0.1.0"` and **hard errors** on `shard-spec: "0.2.0"` and above — see [Deprecated Fields](#deprecated-fields).
