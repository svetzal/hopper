---
et_version: 1.8.0
---
# CLI Reference

Complete reference for all `et` commands, flags, and options.

## Global Options

| Flag | Purpose |
|------|---------|
| `--json` | Output in JSON format (always use for agent interactions) |
| `--format json\|table` | Explicit output format selection |
| `--verbose` | Show detailed output |
| `--quiet` | Suppress non-essential output |
| `--help` | Show help message |
| `--version` | Show version number |

### State Filtering (list commands)

| Flag | Behaviour |
|------|-----------|
| *(default)* | Show active items (excludes `deleted` and `discarded`) |
| `--state <state>` | Show only items in the specified state |
| `--all` | Show all items regardless of state |

### Tag Filtering (list commands)

```bash
--tag <tags>    # Comma-separated, OR matching
```

## Create Commands

New actors, goals, interactions, and journeys start in `plan`, including those created during `et jam`.

### Create Actor

```bash
et create actor --id <id> --name "<name>" --description "<description>" [options] --json
```

| Option | Required | Description |
|--------|----------|-------------|
| `--id` | Yes | Unique identifier |
| `--name` | Yes | Human-readable name |
| `--description` | Yes | Description of the actor's role and needs |
| `--goals` | No | Comma-separated goal IDs |
| `--tags` | No | Comma-separated tags |
| `--meta` | No | Metadata entry as `key=value` (repeatable) |
| `--meta-json` | No | Metadata as JSON object |

### Create Goal

```bash
et create goal --id <id> --description "<description>" [options] --json
```

| Option | Required | Description |
|--------|----------|-------------|
| `--id` | Yes | Unique identifier |
| `--description` | Yes | What the user wants to achieve |
| `--name` | No | Human-friendly display name (defaults to id) |
| `--actor` | No* | Actor who has this goal |
| `--success-criteria` | No | How we know the goal is achieved |
| `--replaces` | No | Earlier goal IDs, comma-separated |
| `--tags` | No | Comma-separated tags |
| `--meta` | No | Metadata entry as `key=value` (repeatable) |
| `--meta-json` | No | Metadata as JSON object |

*Goals without actors are flagged as warnings by `et validate`.

`--actor` is the compatible single-actor form. Goal reads expose the canonical
`actors` array, which may contain more than one actor ID. Goal reads also expose the direct `replaces` and `replaced_by` ID arrays.

### Create Interaction

```bash
et create interaction --id <id> --description "<description>" [options] --json
```

| Option | Required | Description |
|--------|----------|-------------|
| `--id` | Yes | Unique identifier |
| `--description` | Yes | What the interaction accomplishes |
| `--name` | No | Human-friendly display name (defaults to id) |
| `--performed-by` | No | Actor performing this action (defaults to "developer") |
| `--goal` | No* | Single goal this interaction supports |
| `--goals` | No* | Comma-separated goal IDs (multiple goals) |
| `--priority` | No | Priority level (integer, 0 = highest). Lower numbers = higher priority |
| `--tags` | No | Comma-separated tags |
| `--meta` | No | Metadata entry as `key=value` (repeatable) |
| `--meta-json` | No | Metadata as JSON object |

*Use `--goal` for a single goal or `--goals` for multiple. If both provided, `--goals` takes precedence. Interactions without goals are flagged as warnings by `et validate`.

### Create Journey

```bash
et create journey --id <id> --name "<name>" --actor <actor_id> --goal <goal_id> --steps <step1,step2,...> [options] --json
```

| Option | Required | Description |
|--------|----------|-------------|
| `--id` | Yes | Unique identifier |
| `--name` | No | Human-friendly display name (defaults to id) |
| `--actor` | Yes | Protagonist (who benefits from completing this journey) |
| `--goal` | Yes | Goal achieved at journey's end |
| `--steps` | Yes | Comma-separated interaction IDs in order |
| `--narrative` | No | Human-readable description of the flow |
| `--tags` | No | Comma-separated tags |
| `--meta` | No | Metadata entry as `key=value` (repeatable) |
| `--meta-json` | No | Metadata as JSON object |

## List Commands

### Tree View (no type specified)

```bash
et list [--json] [--state <state>] [--all] [--tag <tags>]
```

Shows hierarchical view: Actors -> Goals -> Interactions. Orphan goals and standalone interactions appear in special groups.

A shared goal appears under each associated actor with the same goal ID. An
unknown `--actor` filter is an error and never falls back to an unfiltered list.

### List by Type

```bash
et list actors [--format json] [--state <state>] [--all] [--tag <tags>]
et list goals [--format json] [--actor <id>] [--state <state>] [--all] [--tag <tags>]
et list interactions [--format json] [--goal <id>] [--stranded] [--state <state>] [--all] [--tag <tags>]
et list journeys [--format json] [--actor <id>] [--goal <id>] [--stranded] [--state <state>] [--all] [--tag <tags>]
```

Use `et list interactions --stranded --json` or `et list journeys --stranded --json` to find work whose goals are all superseded. The lists include completed work and exclude deleted and discarded work. The `superseded_goals` object maps each affected goal ID to its direct replacement IDs in states other than `deleted` or `discarded`.

### JSON Output Structure (Tree View)

```json
[
  {
    "type": "actor",
    "id": "customer",
    "description": "Customer",
    "tags": ["external"],
    "latest_verification": null,
    "children": [
      {
        "type": "goal",
        "id": "checkout",
        "description": "Complete purchase successfully",
        "state": "create",
        "tags": ["production"],
        "latest_verification": null,
        "children": [
          {
            "type": "interaction",
            "id": "add_to_cart",
            "description": "Add products to cart",
            "state": "plan",
            "latest_verification": null
          }
        ]
      }
    ]
  }
]
```

## Show Commands

```bash
et show actor <id> [--json]
et show goal <id> [--json]
et show interaction <id> [--json]
et show journey <id> [--json]
```

Returns full entity data including all fields, tags, metadata, and timestamps.

### JSON Output Example

```json
{
  "id": "complete_purchase",
  "description": "Successfully purchase products",
  "actor": "customer",
  "success_criteria": "Order confirmed, payment processed",
  "state": "create",
  "tags": ["production"],
  "meta": {"source": "discovery"},
  "latest_verification": null,
  "created_at": "2024-01-15T10:30:00.000Z",
  "updated_at": "2024-01-15T10:30:00.000Z"
}
```

## Verification Commands

```bash
et verify <type> <id> --result <confirmed|refuted|inconclusive> [--system <text>] [--revision <text>] [--note <text>] [--json]
et verifications <type> <id> [--json]
```

A verification records what someone observed when checking an actor, goal, interaction, or journey against a real system. The server records the authenticated identity and time. Verification history is append-only and entity state stays unchanged.

The latest `confirmed` result makes an entity verified. `et list <type> --unverified` includes entities with no verification and entities whose latest result is `refuted` or `inconclusive`. Both verification filters combine with tags, relationships, and state scope. Use `--state deleted`, `--state discarded`, or `--all` to include those states in a typed list. JSON entity reads expose `latest_verification`, which is `null` before the first observation.

`et verifications` displays all observations newest first.

## Publish a journey run

Read the journey first. Match real test checkpoints to its one-based step
positions and interaction IDs, including repeats. Use synthetic data and
review every image and label for secrets and personal details before upload.
Omit setup and teardown. Leave untested steps out. A passing check can have
no screenshot. Publishing replaces only the selected viewport's latest run.
Verification and lifecycle state stay unchanged.

Capture desktop (1280 × 800), tablet (768 × 1024) and mobile (390 × 844)
separately. Write one manifest per size with its own checks and screenshots.
Set `viewport_key` to `desktop`, `tablet` or `mobile`. Describe the browser
and actual dimensions in `viewport`. Generate one UUID per test execution
and reuse it as `execution_id` across sizes in that execution only.
Omitting these fields defaults to desktop and a fresh UUID.

```bash
et show journey checkout_flow --json
et runs publish checkout_flow evidence/run.json --json
et runs show checkout_flow --viewport desktop --json
```

Example `evidence/run.json` with one screenshot and a failed check.
Use the actual interaction IDs and results from the run.

```json
{
  "revision": "v2.0.0",
  "environment": "local",
  "viewport": "Chromium 1280x800",
  "viewport_key": "desktop",
  "execution_id": "41639ebc-6dc0-4b00-ae8e-1f87f18227ce",
  "steps": [
    {"position": 1, "interaction_id": "browse", "test": "Catalog loads", "result": "passed", "screenshot": "browse.png"},
    {"position": 3, "interaction_id": "pay", "test": "Receipt appears", "result": "failed"}
  ]
}
```

Use 1 to 60 checkpoints in increasing order. Set `result` to `passed`,
`failed` or `skipped`. Keep labels within 255 characters and the manifest
within 256,000 bytes. Use relative PNG paths inside the manifest directory.
The limit is 1,500,000 bytes per image and 5,000,000 bytes in total.
Both commands return the saved run metadata with a `web_url` for the owner
and a `has_image` flag per checkpoint. They never print screenshot data.

## Read a published screenplay

Use a publication when a product owner asks you to implement a published change.
Ordinary `et list` and `et show` read the working model, which can change during a run.

```bash
et publications list --json
et publications show latest --json
et publications show 3 --json
et publications report 3 --run-id build-1 --status running --summary "Checking pickup." --json
```

Pin the actual version number for the whole attempt. Read missed versions in order.
Check the owner's `summary`, `charter_warnings`, snapshot, changes and impacted
Journeys. Publication alone does not authorize planned work. Use `blocked` for
missing decisions and `running` when you resume. After `failed` or `completed`,
use a fresh run ID for a new attempt. Keep secrets and customer data out of
summaries.

Each `charter_warnings` entry (`item` as `type:id`, `name`, `reason`) is a
charter conflict the owner saw and published anyway. If one affects how you
implement an item, ask the owner. `intent` is a deprecated alias of `summary`.

If `charter_impact` is present, read the changed fields and review candidates.
Check items marked `named` or `linked` first. A candidate may still fit the
new charter. Ask about conflicts before changing the model or implementation.

To link screenshots, publish the Journey runs first. Add `--execution-id UUID`
to the report with the same execution UUID. If you include `--revision REV`,
use the revision you tested. Read the numbered publication again to check the report.

## History Command

```bash
et history <actor|goal|interaction|journey> <id> [--json]
```

Reads one entity’s recorded state transitions from oldest to newest. Each entry
includes the previous and new states, the triggering action, the authenticated
decision owner, and the server time. History stays readable after an entity is
deleted or discarded. An existing entity may have an empty history because
recording begins when this feature is deployed. Use `--json` for an array of
records or `[]` when the history is empty.

## Update Commands

**State behaviour:** Running `et update` on an entity in the `created` state automatically transitions it to `update`. A goal replacement-only edit preserves the current state and history. Updates are blocked on entities in `delete`, `deleted`, or `discarded` states.

### Common Tag and Metadata Options (All Entity Types)

| Option | Description |
|--------|-------------|
| `--tags <tag1,tag2>` | Replace all tags with this list |
| `--add-tags <tag1,tag2>` | Add tags to existing |
| `--remove-tags <tag1,tag2>` | Remove specific tags |
| `--meta key=value` | Add/update metadata entry (repeatable) |
| `--meta-json '{"key":"value"}'` | Merge keys. On update, use `--meta-json '{}'` to clear all existing keys |
| `--remove-meta key` | Remove metadata key (repeatable) |

### Update Actor

```bash
et update actor <id> [--name "<name>"] [--description "<desc>"] [--goals <goal1,goal2>] [tag/meta options] --json
```

Supplying `--goals` replaces the complete relationship set. Use `--goals ""`
to clear it. Omit the flag to preserve existing goals.

### Update Goal

```bash
et update goal <id> [--name "<name>"] [--description "<desc>"] [--actor <actor>] [--success-criteria "<criteria>"] [--replaces <id1,id2>] [tag/meta options] --json
```

`--actor` remains the compatible single-actor operation. It replaces the legacy
actor slot while preserving additional shared actors. Unrelated updates preserve
all existing canonical `actors`, including associations not represented by the
legacy singular field.

Round-trip payloads may contain both `actor` and `actors` when the singular ID
is a member of the array; the complete array is preserved. Conflicting fields,
unknown IDs, and IDs from another product reject the complete write atomically.

Supplying `--replaces` replaces the complete set. Pass `--replaces ""` to clear it or omit the flag to preserve it. A replacement-only update preserves the goal's state. Unknown or foreign-product goals, self-references, and cycles reject the complete write.

### Update Interaction

```bash
et update interaction <id> [--name "<name>"] [--description "<desc>"] [--performed-by <actor>] [--goal <goal>] [--goals <goal1,goal2>] [--priority <n>] [tag/meta options] --json
```

### Update Journey

```bash
et update journey <id> [--actor <actor>] [--goal <goal>] [--steps <step1,step2>] [--narrative "<narrative>"] [tag/meta options] --json
```

## Remove Commands

```bash
et remove actor <id> [--force] --json
et remove goal <id> [--force] --json
et remove interaction <id> [--force] --json
et remove journey <id> [--force] --json
```

Remove uses a **two-step** process:

1. **First call** transitions the entity to `delete` (intent to delete). This signals that the corresponding code should be removed.
2. **Second call** transitions the entity to `deleted` (reality confirmed). Use this after the code has been cleaned up.

### Reference Checking

Before removing, `et` checks if the entity is referenced by other entities:

- **Actors** referenced by: goals, interactions (performed_by), journeys
- **Goals** referenced by: actors (goals list), interactions, journeys
- **Interactions** referenced by: journeys (steps)
- **Journeys** not referenced by other entities

If references exist and `--force` is not used, removal is blocked:

```json
{
  "success": false,
  "error": "Entity is referenced by other entities",
  "references": [
    {"type": "goal", "id": "checkout", "field": "actors"},
    {"type": "interaction", "id": "add_to_cart", "field": "performed_by"}
  ],
  "hint": "Use --force to remove anyway"
}
```

**Warning:** Force removing leaves dangling references. Run `et validate` afterwards.

## Approve and Discard Commands

```bash
et approve <type> <id> [--json]
et discard <type> <id> [--json]
```

- `et approve` transitions an entity from `plan` to `create`. This signals intent to build.
- `et discard` transitions an entity from `plan` to `discarded`. Use this when a planned entity is no longer needed and no code was ever written.
- Both commands work on all four entity types.

## Close and Reopen Commands

```bash
et close <type> <id> [--json]
et reopen <type> <id> [--json]
```

- `et close` works on **all four entity types**. It transitions `create` to `created`, or `update` to `created`.
- `et reopen` works on **all four entity types**. It transitions `created` to `update`.
- If already in the target state, the command succeeds without error.
- All entity types share the same seven-state model. See [Entity Model](entity-model.md) for the full state machine.

## Validate Command

```bash
et validate [--json]
```

### What Gets Checked

| Entity | Errors (Must Fix) | Warnings (Should Review) |
|--------|-------------------|--------------------------|
| Actor | Referenced goals exist | Has at least one goal |
| Goal | Referenced actor exists | Has actor assigned; has supporting interactions |
| Interaction | Referenced goal(s) exist; performed_by actor exists | Has goal assigned; stranded work |
| Journey | Actor, goal, all steps exist | Journey actor is a member of the goal's actors; steps performed by journey's actor; stranded work |

### JSON Output

```json
{
  "valid": false,
  "issues": [
    {"type": "error", "entity": "goal", "id": "checkout", "message": "References non-existent actor 'missing'"},
    {"type": "warning", "entity": "interaction", "id": "orphan", "message": "Interaction is not linked to any goal"}
  ],
  "summary": {
    "actors": 2, "goals": 6, "interactions": 7, "journeys": 1,
    "errors": 1, "warnings": 1
  }
}
```

### Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Valid (no errors; warnings may exist) |
| 1 | Invalid (one or more errors) |

## Init Command

Install AI agent skill files into your project.

```bash
et init [--json]
```

Installs or updates 5 skill files in `.claude/skills/epilogue-tracker/`:

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill entry point with philosophy, setup, and workflow |
| `references/cli-reference.md` | Complete CLI command reference |
| `references/entity-model.md` | Entity types, fields, and relationships |
| `workflows/getting-started.md` | Step-by-step project bootstrap guide |
| `workflows/breaking-down-work.md` | How to decompose features, bugs, and tech debt |

Each file is stamped with the `et` version. Running `init` again after upgrading updates the files.

### JSON Output

```json
{
  "success": true,
  "message": "Skill files installed: 5 created",
  "version": "0.8.3",
  "files": [
    { "path": ".claude/skills/epilogue-tracker/SKILL.md", "action": "created" }
  ]
}
```

File actions: `created` (new), `updated` (content changed), `up-to-date` (no changes needed).

## Charter Command

View or update the product charter. The charter defines mission, audience, problem space, differentiators, and scope boundaries.

### Show Charter

```bash
et charter [--json]
```

Returns all charter fields. Empty fields are omitted.

### Set Charter Fields

```bash
et charter set [--mission "<text>"] [--target-audience "<text>"] [--problem-space "<text>"] [--differentiators "<text>"] [--out-of-scope "<text>"] [--json]
```

| Option | Description |
|--------|-------------|
| `--mission` | Core purpose of the product |
| `--target-audience` | Who the product serves |
| `--problem-space` | The problem being solved |
| `--differentiators` | What makes this product unique |
| `--out-of-scope` | What the product deliberately does not do |

Multiple fields can be set in a single command. Fields are merged with existing values. Unspecified fields are preserved.

### JSON Output

```json
{
  "success": true,
  "data": {
    "mission": "Help teams ship better software",
    "target_audience": "Product managers and technical cofounders",
    "problem_space": "Gap between knowing what to build and having it built",
    "differentiators": "Agent-consumable specification of product intent",
    "out_of_scope": "Not a task tracker, Kanban board, or ticketing system"
  }
}
```

## Generate Documentation

```bash
et docs --agents [--output <file>]
```

Generates agent onboarding documentation for projects using `et`.

## Jam Command

```bash
et jam
```

Jam can edit the product model as you talk. When scope is unclear, Jam can ask about the audience or purpose and propose one charter field for review. Compare the old and new wording. Review the listed actors, goals, interactions and journeys. A named item appears in the wording. A linked item has a relationship with a named item. Other items may also need review.

While you review a proposal, Jam can read the model. Only the terminal commands below resolve the proposal. If the charter has changed, request a new proposal.

### Prerequisites

| Variable | Required | Description |
|----------|----------|-------------|
| `OPENAI_API_KEY` | Yes | Set in `.et_env` or as an environment variable |
| `ET_LLM_MODEL` | No | LLM model to use (defaults to `gpt-4o`) |

### Session Commands

| Command | Purpose |
|---------|---------|
| `/explore` | Brainstorm with edits and charter proposals disabled |
| `/resume` | Resume editing without applying ideas from the discussion |
| `/save-charter` | Save only the reviewed field and resume editing |
| `/dismiss-charter` | Discard the proposal and resume editing |
| `/quit` | End the session and discard a pending proposal |
| `/exit` | End the session |

## Standard JSON Response Format

### Success

```json
{
  "success": true,
  "message": "Actor 'customer' created",
  "data": { /* full entity data */ }
}
```

### Error

```json
{
  "success": false,
  "error": "Entity with ID 'customer' already exists"
}
```

## ID Format Rules

- Letters, numbers, underscores, and hyphens only
- 1-100 characters
- No path separators or ".."
