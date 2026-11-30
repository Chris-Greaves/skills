# Default Epic template

Use this when no project template and no specific tool were named in Step 1. It's
deliberately lighter than SAFe's Epic Hypothesis Statement and heavier than a bare
GitHub tracking issue — a lowest-common-denominator shape that works unmodified in
a plain agile backlog and adapts cleanly if the Epic later gets imported into a
heavier tool.

## Blank

```markdown
# <Epic title — names the outcome, not the solution>

## Problem / opportunity
<Who's affected, what's broken or missing today, and why it matters now.>

## Outcome
We believe that <solving this problem / building this capability> will achieve
<the outcome>, which we'll know is true when <leading indicator(s)>.

## Scope
<What's included — the boundary of what this Epic covers.>

## Out of scope
<What's explicitly not covered, so it isn't quietly assumed in later or quietly
left out.>

## Constraints
<Non-functional requirements or hard limits this work must respect: performance,
security, compliance, compatibility, deadlines — only if they actually apply.>

## Acceptance criteria
<How we'll know the Epic itself is done — tied to the outcome above, not to a
checklist of child stories.>

## Owner
<name>

## Status
idea | scoped & ready | in progress | done

## Open questions
<Anything still unresolved. Leave this section in rather than silently guessing.>
```

## Worked example

```markdown
# Let returning customers reorder in one step

## Problem / opportunity
Returning customers currently have to rebuild their cart from scratch every time
they reorder the same handful of items. Support tickets show this is the #1
complaint from our repeat-purchase segment, and our data shows repeat customers
convert at half the rate of their first purchase.

## Outcome
We believe that letting a customer reorder a past order in one step will raise
repeat-purchase conversion, which we'll know is true if repeat-purchase
conversion rises and reorder-related support tickets drop over the following
two sprints.

## Scope
- Reordering a past order from order history
- Handling items that are now out of stock or discontinued at reorder time
- Carrying forward any order-level discounts that still apply

## Out of scope
- Editing quantities or items before reordering (that's just the existing cart)
- Subscriptions / recurring orders
- Reordering from a wishlist rather than a past order

## Constraints
- Must work on the existing order-history page; no new navigation entry point

## Acceptance criteria
A returning customer can go from "view a past order" to "item(s) in cart" in one
action, with out-of-stock items clearly called out rather than silently dropped.

## Owner
Priya (Growth)

## Status
scoped & ready

## Open questions
- Do discontinued items get swapped for a suggested replacement, or just flagged?
  Needs a product decision before stories are cut.
```
