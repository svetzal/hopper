---
et_version: 1.8.0
---
# Getting Started with et

If the user has already downloaded `et_env`, follow [Setup](../SKILL.md#setup) to install
it for them. If the project already has a connection, verify it in step 1.

If the user needs a connection file, have them open [My Products](https://app.epiloguetracker.ca),
select **Details** for their product, then **API Tokens** and **+ New Token**.
They can name the token, select **Create** and choose **Download .et_env**.
Follow [Setup](../SKILL.md#setup) to install the download without exposing its contents.

If skill files are not present in `.claude/skills/epilogue-tracker/`, run:

```bash
et init
```

This installs the skill files that teach AI coding assistants how to use the Screenplay Pattern and the `et` CLI. Run `et init` again after upgrading `et` to keep them current.

## Step 1: Verify Connection and Read the Charter

```bash
et list --json
```

Check the exit status and stderr first. HTTP 401 or 403 exits with status 1.
Ask for a fresh download for 401 or check product access for 403.
A connection warning can accompany an empty result. Resolve it before
making changes. An empty tree on a successful connection can also mean
that no active work matches the view. Use `et list --all --json` to include
completed work.

Then read the product charter to understand the product's purpose and boundaries:

```bash
et charter --json
```

The charter tells you who the product serves (target audience), what problem it solves, and what is explicitly out of scope. If the charter is empty, work with the user to define it before creating entities. The charter's target audience directly shapes which actors you create.

```bash
# Example: setting the charter for an e-commerce platform
et charter set --mission "Connect shoppers with sellers for seamless online commerce" \
  --target-audience "Online shoppers, merchants, and support staff" \
  --problem-space "Friction in online buying and selling" \
  --out-of-scope "Physical retail, wholesale, B2B procurement" --json
```

## Step 2: Identify Your Actors

Ask: **Who are the real people using this product?** Look at the charter's target audience for guidance.

Create 2-4 distinct user roles. Focus on roles with genuinely different needs.

```bash
# Example: an e-commerce platform
et create actor --id "shopper" --name "Shopper" \
  --description "Customer browsing and purchasing products" --json

et create actor --id "seller" --name "Seller" \
  --description "Merchant listing products and fulfilling orders" --json

et create actor --id "support_agent" --name "Support Agent" \
  --description "Staff member resolving customer and seller issues" --json
```

**Avoid:** Internal team roles (developer, QA, project manager) unless they are genuinely your product's users.

**Exception:** Tools built for developers can have developer actors. A CI/CD tool's actor might be `developer` or `devops_engineer`.

## Step 3: Define User Goals

For each actor, ask: **What do they want to achieve?**

Write from the user's perspective. Include success criteria when possible.

```bash
# Shopper goals
et create goal --id "find_products" --name "Find Products" \
  --description "Find products that match my needs quickly" \
  --actor "shopper" \
  --success-criteria "Relevant products found within seconds" --json

et create goal --id "complete_purchase" --name "Complete Purchase" \
  --description "Purchase products and receive confirmation" \
  --actor "shopper" \
  --success-criteria "Order placed, payment processed, confirmation received" --json

# Seller goals
et create goal --id "manage_inventory" --name "Manage Inventory" \
  --description "Keep product listings accurate and up to date" \
  --actor "seller" \
  --success-criteria "All listings reflect current stock and pricing" --json
```

**Test your goals:** Can you complete the sentence "The user wants to..."? If not, it is probably a product goal, not a user goal.

## Step 4: Map Existing Work to Interactions

Review your current backlog or task list. For each item, apply the Three Questions:

1. Which actor benefits?
2. What goal does it support?
3. How does it help them?

```bash
# Task: "Add search filters" -> supports shopper finding products
et create interaction --id "filter_search_results" --name "Filter Search Results" \
  --description "Filter search results by category, price, and rating" \
  --performed-by "shopper" \
  --goal "find_products" --json

# Task: "Implement checkout flow" -> supports shopper completing purchase
et create interaction --id "checkout_flow" --name "Checkout Flow" \
  --description "Complete purchase with payment and shipping details" \
  --performed-by "shopper" \
  --goal "complete_purchase" --json

# Task: "Add inventory dashboard" -> supports seller managing inventory
et create interaction --id "inventory_dashboard" --name "Inventory Dashboard" \
  --description "View and update product stock levels from a central dashboard" \
  --performed-by "seller" \
  --goal "manage_inventory" --json
```

**If a task does not map to any user goal**, either:

- Find the user need (trace technical work to the user it ultimately serves)
- Question whether the work is justified right now

## Step 5: Validate

Check that all relationships are correct:

```bash
et validate --json
```

**Fix errors** (broken references):

```bash
# Example: goal references non-existent actor
et update goal orphan_goal --actor correct_actor --json
```

**Review warnings** (potential issues):

```bash
# Example: interaction not linked to a goal
et update interaction unlinked_task --goal relevant_goal --json
# Or remove if not needed
et remove interaction unlinked_task --json
```

## Step 6: Ongoing Workflow

Once bootstrapped, follow this cycle for all new work:

1. **Before new work:** Check `et list --json`, find or create the goal
2. **Create interactions** for each piece of work tied to a goal
3. **Optionally create journeys** for complete user flows
4. **Before implementation:** Run `et approve interaction <id> --json` and `et approve goal <id> --json` for the planned work you are taking on.
5. **After completing work:** Run `et close interaction <id> --json` and `et close goal <id> --json` when achieved.
6. **Periodically:** Run `et validate --json` to catch drift.

### Reviewing Progress

```bash
# What's active?
et list --json

# What's been completed?
et list goals --format json --state created

# Everything at a glance
et list --all --json
```

### Creating Journeys (Optional)

When you have a complete user flow, document it as a journey:

```bash
et create journey --id "shopping_flow" --name "Shopping Flow" \
  --actor "shopper" \
  --goal "complete_purchase" \
  --steps "filter_search_results,checkout_flow" \
  --narrative "Shopper finds products using filters, then completes purchase" --json
```

Journeys are optional but valuable for documenting how actors achieve their goals step by step.

For a shared goal, the journey protagonist must be one of the actor IDs in the
goal's canonical `actors` array.
