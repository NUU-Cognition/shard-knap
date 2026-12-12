---
description: "Shard init file structure: a rich, map-first init with a routes table, a short required-reading list, and a size ceiling"
orb:
  - "@v1/nuucognition/session/6b600277-f169-41a0-b5ec-d89519a6cb1e#flint/nuu-orbh"
---

# Naming and Placement

| | |
|---|---|
| Dev source path | `dev-init-<sh>.md` (at the shard root) |
| Installed path | `init-<sh>.md` (the installer strips `dev-`) |
| Wikilink form | dev source: `[[dev-init-<sh>]]` → installer strips to `[[init-<sh>]]` (see [[dev-knw-knap-architecture]] § Cross-Reference Links) |
| Modes | One init for both modes. A headless session loads it with `flint shard start <sh>` and reads its `# Headless` section. A separate `dev-hinit-<sh>.md` is removed: the CLI does not read it. Merge it into the `# Headless` section ([[dev-wkfl-knap-migrate_headless_to_modes]]) |

**Every shard MUST have an init file.** This is the entry point agents load when they need the shard's capabilities. `flint shard start <name>` returns the init body plus a dynamically-assembled manifest of skills, workflows, templates, and knowledge files.

**Write a rich, map-first init.** The init explains the core concepts of the shard clearly and completely: its domain, its models, its lifecycle, and its rules. It then routes the agent to the right knowledge leaf for each action. It does not hold the deep reference itself.

# Size and Shape

| Part | Rule |
|---|---|
| The init file | At most 22,000 B. Explain each core concept clearly. Cut fluff, duplicate prose, removed-feature history, and giant inline CLI or schema dumps. |
| `required-reading` | `required-reading: []` when no file is mandatory for every use of the shard. Else only focused conceptual foundation files, at most 25,000 B in total. Never put a CLI reference or a schema encyclopedia (50 KB or more) in it. |
| Routes | A table `Intent → First command → Mandatory read before action` that names the knowledge leaf for each kind of action. |
| Knowledge leaves | At most 500 lines each (4–12 KB is the aim). Split a large reference file into a map file and leaves. See [[dev-knw-knap-architecture]] § Knowledge Files. |

Keep each operational rule and each recovery procedure. When you move a rule out of the init, move it into a leaf first, then remove it from the init, and link the leaf from the Routes table.

In shard-spec 0.2.0, the init file does **not** contain discovery sections (Skills, Workflows, Templates, Knowledge tables). Those are assembled by `flint shard start` from each file's `description:` frontmatter.

The init file provides:
- Required-reading list (YAML frontmatter, Obsidian wikilinks): `[]` when no file is mandatory for every use, else only focused foundation files.
- Core domain concepts and models.
- Lifecycle / state diagrams (if applicable).
- Script and CLI references (if applicable): the few commands of the core concepts, not the full reference. A shard installs no dashboard, so the init names none.
- Any domain-specific rules or conventions.
- A Routes table: for each kind of action, the first command and the knowledge leaf to read before the action.
- A `# Headless` section (only when the shard runs in headless Orbh sessions): the interface keys, the phase values, and the result delivery.

```markdown
---
required-reading: []
---

/* or, only when a foundation file is mandatory for every use of the shard: */

---
required-reading:
  - "[[dev-knw-[shorthand]-[name]]]"
---

/* required-reading: list of Obsidian-style wikilinks pointing at files the agent
   must read after loading this init. In a DEV source write them with the dev-
   prefix — "[[dev-knw-<sh>-<name>]]" — so the link resolves to the real dev file
   in Obsidian; the installer strips it to "[[knw-<sh>-<name>]]" on install. Use
   wikilinks anywhere a shard file references another shard file — never raw paths.
   Write `required-reading: []` when no file is mandatory for every use. List only
   focused conceptual foundation files (at most 25,000 B in total). Never list a CLI
   reference or a schema encyclopedia: route to it from the Routes table. See knw-knap-architecture
   § Cross-Reference Links. Legacy relative-path form is still parsed but should
   not be used. */

# [Shard Name]

[1-2 sentence description of what this shard provides and its core purpose]

## [Core Concept or Model]

[Explain the fundamental concept this shard works with. Include diagrams, tables, or state machines as needed.]

/* If the shard manages artifacts with status/lifecycle: */

## Lifecycle

\`\`\`
[state] → [state] → [state]
\`\`\`

| Status | Meaning |
|--------|---------|
| `[status]` | [what this status means] |
| (continue) |

## Scripts

/* If the shard provides scripts */

| Script | Command | Output |
|--------|---------|--------|
| [Name] | `flint shard [shorthand] [name]` | [what it outputs] |
| (continue) |

## Routes

/* Required. One row for each kind of action. The agent runs the first command and
   reads the leaf before the action. Name leaves of at most 500 lines, not a large file. */

| Intent | First command | Mandatory read before action |
|--------|---------------|------------------------------|
| [kind of action] | `[first command]` | `[[dev-knw-[shorthand]-[leaf]]]` |
| (continue) |

/* Only when the shard runs in headless Orbh sessions. One init serves both modes:
   a headless session loads this init with `flint shard start [shorthand]` and reads
   this section. The workflows carry their differences in `> [!headless]` callouts
   inside their stages, so this section has no table of headless workflows. */

# Headless

[1-2 sentences: a headless or subagent Orbh session has no person at the terminal. It loads this init with `flint shard start [shorthand]`. Name what does not change (the lifecycle, the templates), and say: follow the `> [!headless]` callouts of each workflow.]

/* Optional: what replaces each person gate. */
## Interaction Model

| Interactive | Headless |
|-------------|----------|
| [What the workflow does with a person, for example "Present the findings to the person"] | [What a headless session does in its place, for example "Set the interface keys"] |
| (continue) |

## Orbh Interface Keys

Report progress with `flint orbh session set <key> <value>`. [Say who reads the keys.]

| Key | Type | Description | When to update |
|-----|------|-------------|----------------|
| `phase` | string | The current phase of the work | At each change of phase |
| `[key]` | [type] | [description] | [when] |
| (continue) |

### Phase Values

**[Workflow name]:**

| Phase | Meaning |
|-------|---------|
| `[phase]` | [what the session does in this phase] |
| (continue) |

/* Optional: the format of the `progress` key. */
### Progress Format

[Example values of `progress`, for example "3/5 requirements"]

/* Optional: when the shard makes Mesh artifacts. */
## Artifact Tracking

When you create or change a Mesh artifact, track it: `flint orbh artifact "[path of the artifact]"`.

## Result Delivery

Each headless workflow ends with `flint orbh session return --finish "<result>"`. [Say what the result contains, with one example.] A subagent puts a blocker and its question in the result.
```

/* Note: Skills, Workflows, Templates, and Knowledge tables are NOT included in the init file.
   These are discovered dynamically by `flint shard start` from file description frontmatter.
   
   Each skill/workflow/knowledge/template file must have YAML frontmatter with a `description` field:
   ---
   description: "One-line description"
   ---
*/

## Design Guidelines

- Lead with the shard's core concept — what domain does it cover?
- Explain the core concepts richly and clearly. Cut only fluff, duplicate prose, removed-feature history, and giant CLI or schema dumps
- Keep the init focused on domain knowledge that can't be derived from file scanning
- State/lifecycle diagrams are valuable — they help agents understand artifact transitions
- Route to knowledge leaves for deep reference with the Routes table: `[[knw-<sh>-<name>]]`
- Keep the init at most 22,000 B — discovery sections are handled by `flint shard start`
- Keep `required-reading` short: `[]`, or focused foundation files of at most 25,000 B in total
- Before you remove a rule from the init, put it in a leaf. Then check that each wikilink resolves
- Add the `# Headless` section only when the shard runs in headless Orbh sessions. It needs `## Orbh Interface Keys` (with `### Phase Values`) and `## Result Delivery` (with `flint orbh session return --finish`). See [[dev-knw-knap-architecture]] § Modes: One Workflow for Each Mode
