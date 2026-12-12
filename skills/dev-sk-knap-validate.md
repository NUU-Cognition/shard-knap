---
description: "Validate shard structure and manifest integrity"
orbh-sessions:
  - "[[1fe72314-c531-4439-81fd-b8f136b7e2cc]]"
  - "[[ec13c5bf-9eab-4982-b35a-cffc13d48950]]"
orb:
  - "@v1/nuucognition/session/6c761530-e5c4-4863-a99e-95eb3e373085#flint/nuu-flint"
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start-dev knap` if you haven't already.

# Skill: Validate Shard

Validate that a shard follows Flint conventions and is structurally complete.

# Input

- Path to the shard directory (e.g., a source `Shards/(Source Remote) My Shard/` or `Shards/(Source Local) My Shard/`, or a shard `Shards/Projects/`)

# Actions

1. **Check shard.yaml.** Verify the manifest exists and contains all required fields:
   - [ ] `shard-spec` — `"0.4.0"` (current); `"0.3.0"`, `"0.2.0"`, or `"0.1.0"` is a warning (outdated spec; for `"0.3.0"`, run `flint migrate run`, then commit, then release); any other value is an error
   - [ ] `id` and `source.id` — uuids v4 or v7 (warning if absent: run `flint shard id <alias>` on the source)
   - [ ] `shard` — the package name, quoted: `"@<org>/<slug>"` (the full form `"@<org>/shard/<slug>"` also parses); the slug is `slugKey(name)` (error otherwise); at `"0.4.0"`, warning if absent: run `flint shard id <alias>`
   - [ ] `org` — at `"0.4.0"`, an error (the field is `shard`); below `"0.4.0"`, a kebab slug (warning if absent in a Flint with an org: run `flint shard id <alias>`), and the org of `shard` when both are present (error otherwise)
   - [ ] `formerNames`, `formerShorthands`, `of` — if present, written by the CLI (`rename`, `fork`); `formerNames[]` is `{ name, slug, at }`, `of` is `{ id, address? }`, `source.of` is `{ id }`
   - [ ] `version` — valid semver string (`major.minor.patch`)
   - [ ] `name` — the Display Name law (error otherwise: an empty name, a forbidden character such as `/`, a trailing dot); a name that is not Proper Case is a warning (the convention)
   - [ ] `shorthand` — lowercase-letters-only string (any length, pattern `^[a-z]+$`)
   - [ ] `description` — non-empty single-line string. A warning when it is not one sentence that says when to use the shard (the convention: `Use when a task …`, 12–20 words, at most 25 words and 200 characters; the shard index shows it: [[dev-knw-knap-manifest]] § `description`)
   - [ ] `dependencies` — if present, a map: each key is a package name (`@org/name` or `@org/shard/name`, no range, no place) and each value is an exact version, a caret range, a tilde range, or `""` (the list form is legacy input: a warning)
   - [ ] `setup` — if present, value is `full`, `flint`, or `local`
   - [ ] `types` — if present, each entry is `Type` or `Type.Subtype`, each word with a capital letter (multi-word names allowed)
   - [ ] `folders` — if present, each entry is a relative path from flint root
   - [ ] `install` — each entry has `source` and `dest`; `mode` is `once` or `force` (or legacy boolean flags)
   - [ ] No deprecated fields: `state`, `scripts`, `requires.cli`, `requires.workspace`, legacy `depends` (warn on each)

2. **Check init file.** Verify `init-<shorthand>.md` (or `dev-init-<shorthand>.md` in a source) exists and contains:
   - [ ] Shard name as heading
   - [ ] Description of the shard's purpose
   - [ ] `required-reading` YAML frontmatter listing knowledge files the agent must read (if the shard has knowledge files)
   - [ ] No hardcoded Skills/Workflows/Templates/Knowledge tables (discovered dynamically by `flint shard start`)

3. **Check the modes.** One init and one workflow file serve both modes ([[dev-knw-knap-architecture]] § Modes: One Workflow for Each Mode). For a quick check, run `flint shard knap check-modes <source folder>`: it lists the headless files and the references that stay, and checks each invocation file.
   - [ ] No `hwkfl-*` file, no `hwkfl-*.invocation.json`, and no `hinit-*.md` (with or without `dev-`). Each one is an **error**: the CLI does not read it, and the health check says `removed: merge into <target> with wkfl-knap-migrate_headless_to_modes`. Merge it with [[dev-wkfl-knap-migrate_headless_to_modes]].
   - [ ] No reference to `hstart`, `hstart-dev`, `--headless`, `[[hwkfl-`, or `[[hinit-` in a shard file (**error**: the commands refuse, and the files do not exist), except a history note (a release note, a migration entry) or a note that says the term is removed
   - [ ] When the shard runs in headless Orbh sessions (a workflow has a `> [!headless]` callout): the init has a `# Headless` section with `## Orbh Interface Keys` (and `### Phase Values`) and `## Result Delivery` that names `flint orbh session return` (warning otherwise)

4. **Check setup file.** If `shard.yaml` declares `setup`:
   - [ ] `setup-<shorthand>.md` (or `dev-setup-<shorthand>.md`) exists at the shard root
   - [ ] File has `# Setup` heading, `# Actions`, and `# Verification` sections
   - [ ] If `setup` is declared but setup file is missing — **error**, not warning
   - [ ] If setup file exists but `setup` is not declared in manifest — warning

5. **Check file naming and dev-prefix rules.** Verify all files follow naming conventions. In a source, `dev-` prefix rules apply per location — see [[dev-knw-knap-architecture#Dev Prefix Rules]]. Files may live in arbitrary subfolder groupings (e.g. `templates/containers/dev-tmp-<sh>-<name>.md`); subfolders are cosmetic and the filename convention still applies:
   - [ ] Skills: `dev-sk-<sh>-<name>.md` / built `sk-<sh>-<name>.md`
   - [ ] Workflows: `dev-wkfl-<sh>-<name>.md`, one file for both modes (a `dev-hwkfl-` file is removed: see step 3)
   - [ ] Templates: `dev-tmp-<sh>-<name>-v<X.X>.md`
   - [ ] Knowledge: `dev-knw-<sh>-<name>.md`
   - [ ] Assets: `dev-ast-<sh>-<name>.<ext>`
   - [ ] Scripts: `dev-<name>.js`
   - [ ] Migrations: `dev-mig-<sh>-<from>-to-<to>.md` (dev-prefix applies — migrations ship with the shard)
   - [ ] Note templates (in `install/`): `otmp-<sh>-<name>.md` — **no dev prefix**. Warning on `{{uuid}}` or `{{date}}` in a note template: use Templater syntax (`<% crypto.randomUUID() %>`, `<% tp.date.now("YYYY-MM-DD") %>`)
   - [ ] Type definitions (in `install/`): `type-<sh>-<type>[_<subtype>].md` — **no dev prefix**
   - [ ] System files (in `install/`): `inst-<sh>-<name>.md` — **no dev prefix**
   - [ ] **Error** on an `install:` entry whose `dest` is a `(Dashboard)` file — a shard installs no dashboard (NUU Flint Task 1375)
   - [ ] Shorthand matches `shard.yaml`
   - [ ] **Error** on any `install/dev-*` file — install payloads never have dev prefix

6. **Check description frontmatter.** For every skill, workflow, template, and knowledge file (and an old headless workflow that is not merged yet):
   - [ ] Has YAML frontmatter with a `description` field
   - [ ] Description is a non-empty single-line string

7. **Check skill structure.** For each skill file, verify:
   - [ ] Has `description` in YAML frontmatter
   - [ ] **First body line (immediately after closing frontmatter `---`) is the action banner, verbatim:** `> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.` — **error** if missing or altered
   - [ ] Next non-blank line is `Run \`flint shard start <shorthand>\` if you haven't already.` (or `start-dev` in a source)
   - [ ] Has `# Skill: [Name]` heading
   - [ ] Has `# Input`, `# Actions`, `# Output` sections

8. **Check workflow structure.** For each workflow file, verify:
   - [ ] Has `description` in YAML frontmatter
   - [ ] **First body line (immediately after closing frontmatter `---`) is the action banner, verbatim:** `> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.` — **error** if missing or altered
   - [ ] Next non-blank line is the shard context line `Run \`flint shard start <sh>\` if you haven't already.` (or `start-dev` in a source), in both modes
   - [ ] Has `# Workflow: [Name]` heading
   - [ ] Has staged actions (`## Stage N:`)
   - [ ] The normal text has at least one human checkpoint. The exception: a workflow that runs only in a headless session (a former `hwkfl-` file with no interactive partner). Its first line under the title says "This workflow runs in a headless Orbh session." It has no human checkpoint: it reports with the Orbh session keys, and it ends with `flint orbh session return`
   - [ ] Each `> [!headless]` callout is inside a stage: under the heading of that stage, after its normal text. A callout under the title (before `# Invocation`) MAY sum up the rules for all stages. A callout in a separate section at the end of the file is a warning: after a compaction, the agent reads only the stage that `read:` names
   - [ ] No stage heading is inside a callout
   - [ ] Has `# Output` section
   - [ ] If the workflow has an invocation file (`dev-wkfl-<sh>-<name>.invocation.json`): it parses as JSON, `workflow` is the stem with no `dev-` prefix, and each `stage` is the exact text of a heading of the workflow. For format `shard-invocation/0.3`, apply the checks of [[dev-knw-knap-invocations]] § Common Mistakes

9. **Check template structure.** For each template file, verify:
   - [ ] Has `description` in YAML frontmatter
   - [ ] Has `# Filename:` pattern
   - [ ] Has code-fenced template body
   - [ ] Template body frontmatter includes `id`, `tags`, `template` fields
   - [ ] Uses valid template syntax (`[instruction]`, `(continue)`, `/* */`)

10. **Check types and folders.**
    - [ ] Each `types[]` entry has a corresponding `install/type-<sh>-<snake_name>.md` source file
    - [ ] `types:` no longer implies artifact folder creation — folders must be declared explicitly in `folders:` if needed
    - [ ] `folders[]` entries are relative to flint root, not absolute
    - [ ] Destination for type files is `Mesh/Metadata/Types/(Type) <Name> [. <Subname>] (<Shard Display Name> Shard).md`
    - See [[knw-f-types]] for the complete convention

11. **Check scripts.**
    - [ ] Every `.js` file in `scripts/` follows the naming convention (`dev-<name>.js` in a source, `<name>.js` in the shard)
    - [ ] No `scripts:` field in `shard.yaml` (deprecated — scripts are auto-discovered from the folder)

12. **Check install files.** For each `shard.yaml` install entry:
    - [ ] `source` file exists in `install/` folder
    - [ ] `source` does NOT start with `dev-` (error)
    - [ ] `dest` path is relative to flint root
    - [ ] `mode` is `once` or `force` (or legacy `once: true` / `force: true`)

13. **Check migrations.** If `migrations/` exists:
    - [ ] All files start with `dev-` prefix in a source (error if not)
    - [ ] Files follow the `dev-mig-<sh>-<from>-to-<to>[-s<n>].md` ID format
    - [ ] An empty `migrations/` folder is valid

14. **Check cross-references.** Verify all internal `[[wikilinks]]` point to files that exist within the shard or are known knowledge files.

15. **Report.** Output a validation summary:
    - Pass/fail for each check
    - Warnings vs errors (warnings for spec version, Proper Case of the name, deprecated fields; errors for removed headless files and references, missing required fields, traversal, format, dev-prefix violations)
    - List of issues found
    - Suggestions for fixes

# Output

- Validation report with pass/fail status
- List of issues and suggested fixes
