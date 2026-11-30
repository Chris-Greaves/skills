---
name: example-skill
description: Template/placeholder skill demonstrating the repo's SKILL.md convention. Not meant to trigger on real requests — copy this directory as a starting point for a new skill.
---

# Example Skill

This is a template. Delete it once you've added your first real skill, or copy
its directory as a starting point:

```sh
cp -r skills/example-skill skills/my-new-skill
```

## What goes here

- The steps the agent should follow for this task, in the order they should
  happen.
- Any constraints or conventions specific to this skill (tone, output format,
  things to always/never do).
- Pointers to `scripts/` or `references/` files when a step needs a helper
  script or a longer reference doc rather than inline instructions.

## references/

Put longer background material here — things the agent should only read when
it needs the detail, not every time the skill loads.

## scripts/

Put helper scripts here — things the agent should run rather than reimplement
inline (a linter wrapper, a data-fetch script, a formatter).
