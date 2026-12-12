---
name: domain-model
description: Format and rules for docs/domain.md, the business model of the product (contexts, aggregates, entities, value objects, rules, events) with no technology in it. Used by the architect only.
---

# domain-model

Output: `docs/domain.md`. Used by the architect only.
The domain model says what the business things are and which rules always hold. `docs/architecture.md` says how they are built. `docs/schema.md` says how they are stored.

## Steps
### 1. Read
- The `APPROVED` stories, `docs/prd.md` Roles and Quality needs, and an existing `docs/domain.md`.
- Reverse-engineer: the models, classes, and validation in the code.

### 2. Find the contexts
- A context is a part of the business with its own words and rules: Catalog, Stock, Billing. Each context is a Unit: it is built in its own Bolts (`skills/task-breakdown`, step 1b).
- One context for a small product. Add one only when the same word means different things, or the parts change for different reasons.
- List the R-IDs of each context. Every approved story is in exactly one context.

### 3. Model each context
- Aggregate: a cluster changed as one unit. Name its root entity and what it owns.
- Entity: has an identity that lasts (a product, an order).
- Value object: defined only by its values (money, an address, a quantity).
- Rules: what must always be true, with the R-ID that says so.
- Events: only when another context or a job reacts to it.

### 4. Connect the contexts
- Name each link: which context uses what from another, by ID only.

### 5. Check
- Every noun with an identity in the stories is an entity or a value object.
- Every acceptance criterion that limits data is a rule.
- Nothing names a table, column, framework, endpoint, or screen.

## Format: `docs/domain.md`
Examples show shape only. Never copy their content.
```markdown
# Domain: StockBook

## Context: Catalog
- R-IDs: R-01
- Aggregate Product (root: Product)
  - Entity Product: name, price (Money), active
  - Rule: a product name is unique in the shop, ignoring case (R-01)
  - Rule: price is 0 or more (R-01)
- Value object Money: amount, currency

## Context: Stock
- R-IDs: R-02, R-03
- Aggregate StockItem (root: StockItem)
  - Entity StockItem: product ID, count
  - Entity StockChange: kind (in | out), quantity, by user ID, at time
  - Rule: count never goes below 0 (R-02)
  - Rule: count changes only through a StockChange (R-02)
- Event LowStock: count falls below the product's minimum -> Notifications (R-03)

## Links
- Stock uses Product ID from Catalog. It never changes a Product.

## Changed
- -
```
- Changed: `<date> <what> <why>`, one line per change after the first design.

## MUST
- Use the words of the stories.
- Give every rule its R-ID or `NFR-NN`.
- Keep it under 100 lines.

## NEVER
- Name a technology, table, column, endpoint, or screen.
- Add a context, aggregate, or event that no story needs.
