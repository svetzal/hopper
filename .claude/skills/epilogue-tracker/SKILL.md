---
name: epilogue-tracker
description: Use Epilogue Tracker (et) for user-centric product planning with the Screenplay Pattern. Use this skill whenever the user mentions actors, goals, interactions, journeys, the Screenplay Pattern, product planning, work breakdown, who benefits from work, product charter, any et CLI commands, or installing a downloaded et_env or .et_env file. Also use when the user asks about structuring work around user needs rather than tasks.
metadata:
  version: "1.8.0"
  author: Stacey Vetzal
et_version: 1.8.0
---

# Epilogue Tracker - Product Planning with the Screenplay Pattern

Epilogue Tracker (`et`) is a CLI tool that serves as the control layer between product intent and implementation. It maintains a living screenplay of actors, goals, and interactions that agents translate directly into working software. The screenplay is the specification. Technology decisions belong in agent guidance (AGENTS.md files), never in work items.

## Philosophy

Work matters when it helps real people achieve their goals. The Screenplay Pattern organises work around:

- **Actors** - Real people who use your product (not team roles)
- **Goals** - What those people want to achieve (not product milestones)
- **Interactions** - How your product helps them get there (not tasks)
- **Journeys** - The complete path from need to satisfaction (not sprints)

**The Three Questions** - Before starting any work, ask:

1. **Which user (actor) benefits from this?**
2. **What goal of theirs does this support?**
3. **What interaction describes how this helps them?**

If you cannot answer these, the work may not be justified.

**The Epilogue** - In storytelling, the epilogue shows how things turned out for the characters. In Epilogue Tracker, when an actor achieves their goal, the story has a satisfying ending. The true definition of "done" is real people helped, not tasks completed.

**Not a task tracker.** Epilogue Tracker deliberately has no stories, estimates, boards, velocity, or sprint planning. It specifies intent and delegates to agentic workers. The product charter's out-of-scope field makes these boundaries explicit for each product.

## Setup

### .et_env Configuration

When the user says "I just downloaded the et_env file for this project", install it for them.
The file grants read and write access to the product. Never display its contents, ask the user
to paste them, or commit the file.

1. Use the path the user supplied or look in Downloads for `et_env`, `et_env.txt` or `.et_env`, including
   browser-numbered copies. Check filenames only. If several files match, ask which one to use.
   If none match, ask for the path. Never guess by date.
2. Before placing the file, run `git ls-files -- .et_env` in the project root if it uses Git.
   If Git tracks the file, stop and tell the user. Otherwise, add `.et_env` to the project's
   `.gitignore` if needed. Run `git check-ignore .et_env` and require it to print `.et_env`.
   `et init` installs instructions only. It does not set up Git ignores.
3. Install the downloaded file as `.et_env` in the project root with owner-only access
   (mode `600` on macOS and Linux). Never overwrite an existing file or follow a symlink.
   If the project already has a connection, ask before replacing it.
4. Run `et list --json` there. Check the exit status and stderr for connection warnings.
   Check for the expected actor or goal. Resolve warnings or unexpected results before
   changing the model. Report what you found without exposing the token.

### Install Skill Files

Run `et init` to install (or update) the AI agent skill files into `.claude/skills/epilogue-tracker/`. This is how these skill files you are reading were installed. Run it again after upgrading `et` to get updated documentation.

```bash
et init [--json]
```

### Critical: Working Directory

The `et` CLI reads `.et_env` from the current working directory only. It does **not** walk up the directory tree.

**You MUST run `et` from the project root directory where `.et_env` lives.**

If `et list` or `et show` reports HTTP 401, ask the user for a fresh download to replace the invalid or expired token. For HTTP 403, check product access. Both errors exit with status 1. On an unexpected empty result, check the project directory and any connection warning on stderr.

### JSON Output

**Always use `--json` for agent interactions.** This ensures consistent, parseable output:

```bash
et list --json
et create actor --id "customer" --name "Customer" --description "An online shopper" --json
```

## Product Charter

The charter defines the product's mission, audience, problem space, differentiators, and explicit boundaries. Read it first when encountering a new project. It shapes which actors matter, what goals are in scope, and what work is not justified.

```bash
# Read the charter
et charter --json

# Set or update charter fields
et charter set --mission "Help teams ship better software" --json
et charter set --target-audience "Product managers and technical cofounders" --json
et charter set --problem-space "Gap between knowing what to build and having it built" --json
et charter set --differentiators "Agent-consumable specification of product intent" --json
et charter set --out-of-scope "Not a task tracker, Kanban board, or ticketing system" --json
```

**Charter fields:**

| Field | Flag | Purpose |
|-------|------|---------|
| Mission | `--mission` | Core purpose of the product |
| Target Audience | `--target-audience` | Who the product serves (these become your actors) |
| Problem Space | `--problem-space` | The problem being solved |
| Differentiators | `--differentiators` | What makes this product unique |
| Out of Scope | `--out-of-scope` | What the product deliberately does not do |

The charter's target audience directly informs which actors to create. Its out-of-scope field helps you reject work that falls outside product boundaries. When unsure whether work is justified, consult the charter.

If a missing detail affects a decision, ask one question about the person or problem. Watch for a gradual shift in audience or incentives. For example, ranking meals by sponsorship could conflict with helping diners choose. Ask whether to explore the idea separately, return to the original goal or change the charter. Pause related edits until the owner decides. Continue routine work that fits. Never turn brainstorming into a charter update without the owner's explicit decision.

## Entity Model

| Type | Purpose | Has State |
|------|---------|-----------|
| **Actor** | A user role - the "who" | Yes (seven-state lifecycle) |
| **Goal** | What the user wants to achieve - the "why" | Yes (seven-state lifecycle) |
| **Interaction** | How your product helps them - the "how" | Yes (seven-state lifecycle), has priority |
| **Journey** | The complete path to satisfaction - the "script" | Yes (seven-state lifecycle) |

All entity types share the same seven states: `plan` (default), `create`, `created`, `update`, `delete`, `deleted`, `discarded`. See [references/entity-model.md](references/entity-model.md) for the full state machine.

### Relationships

```
Actor ──has──▶ Goals ◀──supports── Interactions
  │               ▲                     │
  │               │                     │
  └───────────────┼─────────────────────┘
                  │
              Journey
        (ties Actor + Goal +
         ordered Interactions)
```

### Key Rules

- **Goals are always user goals.** "Log in securely without remembering passwords" not "Implement OAuth."
- **Goals can be shared.** Multiple actors may pursue one goal with one stable goal ID.
- **Goals can replace earlier goals.** When actors want a different outcome, create a new goal with `--replaces <id1,id2>`. Find affected work with `et list interactions --stranded` and `et list journeys --stranded`.
- **Interactions always tie to goals.** If you cannot link work to a user goal, question the work.
- **Journey actors are protagonists.** The journey's actor is who benefits, even if individual steps are performed by different actors.
- **Technology decisions stay out of entities.** Architecture, patterns, and constraints belong in AGENTS.md or coding standards, not in goals or interactions.
- **Validate regularly.** Run `et validate --json` to catch broken references and orphan entities so that you can raise that with the user.

### Naming Entities

Every entity has an `--id` (machine-readable, snake_case) and most support a `--name` (human-friendly display name). Always provide `--name` when creating goals, interactions, and journeys. The name appears in listings and reports, making the model readable by people. For actors, `--name` is required.

| Entity | `--name` | Example ID | Example Name |
|--------|----------|------------|--------------|
| Actor | Required | `online_shopper` | "Online Shopper" |
| Goal | Optional (defaults to id) | `fast_checkout` | "Fast Checkout" |
| Interaction | Optional (defaults to id) | `express_payment` | "Express Payment" |
| Journey | Optional (defaults to id) | `checkout_flow` | "Checkout Flow" |

## Core Workflow

1. **Read the charter** (first time, or when unsure about scope):

   ```bash
   et charter --json
   ```

2. **Review outstanding work:**

   ```bash
   et list --json
   ```

3. **Identify or create the Actor** who benefits:

   ```bash
   et show actor customer --json
   # If not found:
   et create actor --id "customer" --name "Customer" --description "An online shopper" --json
   ```

4. **Identify or create the Goal** this work supports:

   ```bash
   et list goals --actor customer --format json
   # If not found:
   et create goal --id "fast_checkout" --name "Fast Checkout" --description "Complete purchase quickly and confidently" --actor "customer" --json
   ```

5. **Create the Interaction** describing how this helps:

   ```bash
   et create interaction --id "express_payment" --name "Express Payment" --description "One-click payment using saved details" --performed-by "customer" --goal "fast_checkout" --priority 1 --json
   ```

6. **Approve for implementation:**

   ```bash
   et approve interaction express_payment --json
   et approve goal fast_checkout --json
   ```

7. **Do the work** - implement the feature, fix the bug, refactor the code.

8. **Close completed items** (transitions to `created`):

   ```bash
   et close interaction express_payment --json
   et close goal fast_checkout --json
   ```

9. **Validate:**

   ```bash
   et validate --json
   ```

## Essential Commands

### Create Entities

New actors, goals, interactions, and journeys start in `plan`, including those created during `et jam`.

```bash
# Actor (required: --id, --name, --description)
et create actor --id "customer" --name "Customer" --description "End user seeking to accomplish tasks efficiently" --json

# Goal (required: --id, --description; always provide --name)
et create goal --id "checkout" --name "Checkout" --description "Complete purchase successfully" --actor "customer" --success-criteria "Order placed, payment processed, confirmation received" --json

# Interaction (required: --id, --description; always provide --name)
et create interaction --id "add_to_cart" --name "Add to Cart" --description "Add products to shopping cart" --performed-by "customer" --goal "checkout" --priority 1 --json

# Journey (required: --id, --actor, --goal, --steps; always provide --name or --narrative)
et create journey --id "checkout_flow" --name "Checkout Flow" --actor "customer" --goal "checkout" --steps "browse,add_to_cart,pay" --narrative "Customer finds products, builds cart, completes purchase" --json
```

### List Entities

```bash
et list --json                                    # Tree view of all work
et list actors --format json                      # All actors
et list goals --format json --actor customer      # Goals for actor
et list interactions --format json --goal checkout # Interactions for goal
et list journeys --format json                    # All journeys

# State filtering
et list goals --format json                       # Outstanding goals
et list goals --format json --state create        # Specific state only
et list goals --format json --all                 # All with state

# Tag filtering
et list goals --format json --tag "production"    # Single tag
et list goals --format json --tag "legacy,new"    # Multiple tags (OR matching)
```

### Show Entity Details

```bash
et show actor customer --json
et show goal checkout --json
et show interaction add_to_cart --json
et show journey checkout_flow --json
```

### Verify Entities

A verification records what someone observed when checking an actor, goal, interaction, or journey against a real system. The server records the authenticated identity and time. Verification history is append-only and entity state stays unchanged.

The latest `confirmed` result makes an entity verified. `et list <type> --unverified` includes entities with no verification and entities whose latest result is `refuted` or `inconclusive`. Both verification filters combine with tags, relationships, and state scope. Use `--state deleted`, `--state discarded`, or `--all` to include those states in a typed list. JSON entity reads expose `latest_verification`, which is `null` before the first observation.

```bash
et verify goal checkout --result confirmed --system production --revision a1b2c3d --note "Completed checkout and received the confirmation email"
et verifications goal checkout --json
et list goals --state created --unverified
```

### Publish a journey run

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

See [the CLI reference](references/cli-reference.md#publish-a-journey-run)
for the manifest. Return the saved `web_url` to the owner. Call out any
missing screens, failed checks and steps the suite did not exercise.

### Read a published screenplay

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

### Read State History

```bash
et history goal checkout --json
```

Use `et history <type> <id>` to see who changed an actor, goal, interaction, or
journey’s state, when it changed, and what triggered the change. Results are
ordered oldest first, including for deleted or discarded entities.
### Update Entities

```bash
et update goal checkout --success-criteria "Updated criteria" --json
et update interaction add_to_cart --description "Updated description" --json
et update actor customer --add-tags "premium" --meta "tier=gold" --json
et update actor customer --goals "checkout,track_order" --json  # replaces all goals
et update actor customer --goals "" --json                      # clears all goals
```

Omitting `--goals` preserves the actor's current goal relationships. Goal
responses use the canonical `actors` array. The legacy goal `actor` field is a
compatible single-actor input. A round-trip payload where `actor` is included in
`actors` is accepted and preserves the full array. A payload where `actor`
conflicts with `actors` fails instead of silently discarding associations.
Unknown IDs and IDs belonging to another product fail the complete write. No
relationship or accompanying field is changed.

### Remove Entities

```bash
et remove interaction old_step --json            # Warns if referenced
et remove interaction old_step --force --json    # Force removal
```

### Approve and Discard

```bash
et approve goal checkout --json                  # plan -> create
et approve interaction add_to_cart --json        # plan -> create
et approve actor customer --json                 # plan -> create
et discard goal unused --json                    # plan -> discarded
```

### Close and Reopen

```bash
et close goal checkout --json                    # create/update -> created
et close interaction add_to_cart --json          # create/update -> created
et close actor customer --json                   # Works on all entity types
et reopen goal checkout --json                   # created -> update
```

### Validate

```bash
et validate --json
```

Returns errors (broken references, must fix) and warnings (orphan entities, should review). Exit code 1 if errors exist.

### Jam Session

```bash
et jam
```

Jam can edit the product model as you talk. Set `OPENAI_API_KEY` in the environment or in `.et_env`. Set `ET_LLM_MODEL` to override the default model.

Use `/explore` to brainstorm without changes or charter proposals. Type `/resume` to edit again. Tell Jam which ideas you want to keep. It does not replay the discussion.

Jam can propose one charter field at a time. Compare the old and new wording. Check the actors, goals, interactions and journeys that may need review. Jam stays read-only until you type `/save-charter` or `/dismiss-charter`. Saving changes only that field. If the charter has changed, review a fresh proposal. Use `/quit` or `/exit` to leave without saving a pending proposal.

## Challenging Work Without User Goals

Before any work, apply the Three Questions. Check the product charter's out-of-scope field to confirm the work belongs in this product at all. Then reframe technical tasks as user outcomes:

| Task-Focused (Bad) | User-Focused (Good) |
|---------------------|---------------------|
| "Add database indexes" | "Browse products without delays" |
| "Implement 2FA" | "Feel confident my account is protected" |
| "Refactor checkout module" | "Complete purchase quickly and confidently" |
| "Add caching layer" | "Experience fast, responsive page loads" |

**When work seems purely technical**, trace it to the user:

- Why add indexes? Queries are slow. Why does that matter? Pages load slowly. Who is affected? Customers browsing products. **User goal found.**

**When no user can be identified:**

- Internal tooling? Your users might be developers or ops teams. They are valid actors.
- Pure tech debt with no user impact? Consider waiting until it blocks user value.
- "Nice to have"? If no user needs it, consider skipping it.
- Falls outside the charter's scope? Flag it to the user rather than creating entities for it.

For detailed examples of decomposing features, bugs, and tech debt, see [workflows/breaking-down-work.md](workflows/breaking-down-work.md).

## ID Format

Entity IDs must:

- Contain only letters, numbers, underscores, and hyphens
- Be 1-100 characters long
- Not contain path separators or ".."

## Tags and Metadata

All entity types support tags and metadata for categorisation and filtering:

```bash
# Tags: categorise and filter
et create goal --id "checkout" --name "Checkout" --description "..." --tags "external,production" --json
et update goal checkout --add-tags "priority" --json
et update goal checkout --remove-tags "external" --json
et list goals --format json --tag "production"

# Metadata: arbitrary key-value pairs
et create actor --id "admin" --name "Admin" --description "..." --meta "login_hint=admin@example.com" --json
et update actor admin --meta-json '{"role":"superuser"}' --json
et update actor admin --remove-meta "old_key" --json
```

On update, a nonempty JSON object merges with stored metadata. Use
`--remove-meta` once per unwanted key. To clear all existing keys, pass
`--meta-json '{}'`. Check the result with `et show <type> <id> --json`.

## Supporting Files

For deeper reference, consult these files as needed:

- **Complete CLI reference** (every command, flag, and option): [references/cli-reference.md](references/cli-reference.md)
- **Entity model detail** (fields, relationships, validation rules): [references/entity-model.md](references/entity-model.md)
- **Getting started in a new project**: [workflows/getting-started.md](workflows/getting-started.md)
- **Breaking down features, bugs, and tech debt**: [workflows/breaking-down-work.md](workflows/breaking-down-work.md)
