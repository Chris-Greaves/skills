# Skills

A personal library of AI skills — reusable, packaged instructions for recurring tasks
(diagnosing bugs, writing PRs, reviewing code, etc.) — written once and usable across
multiple AI harnesses (Claude Code, Cursor, Windsurf, plain `AGENTS.md`-reading agents,
and anything else that can read a Markdown file).

## Structure

```
skills/
  <skill-name>/
    SKILL.md          # canonical definition: frontmatter + instructions
    scripts/           # optional: helper scripts the skill shells out to
    references/        # optional: longer reference docs loaded on demand
docs/
  harnesses.md          # how each harness discovers/loads skills from this repo
```

Each skill lives in its own directory under `skills/`, named in kebab-case
(`diagnosing-bugs`, `writing-prs`). The directory's `SKILL.md` is the single
source of truth for that skill — harness-specific wiring (symlinks, config
entries, etc.) should point at it rather than duplicating its content.

## SKILL.md format

```markdown
---
name: skill-name
description: One or two sentences on what this does and when to use it — this is what
  the harness matches against to decide whether to load the skill, so be specific about
  triggers.
---

# Skill Name

Instructions for the agent go here: the steps to follow, constraints to respect,
and pointers to anything in `scripts/` or `references/` it should use along the way.
```

This mirrors the Claude Code skill format (the most structured convention in
common use), which keeps most skills usable there unmodified. Harnesses that don't
understand the frontmatter can still read the file as plain Markdown instructions.

## Adding a skill

1. `skills/<skill-name>/SKILL.md` — name it for the task, not the tool, and write
   `description` as a trigger spec (what kind of request this should fire on).
2. Keep step-by-step instructions, checklists, or scripts in `references/` and
   `scripts/` rather than inlining everything into `SKILL.md` — link to them instead.
3. Note in `docs/harnesses.md` if a particular harness needs extra wiring to pick
   the skill up (a symlink, a registry entry, a config line).

## Using skills from this repo in a harness

See [`docs/harnesses.md`](docs/harnesses.md) for how to point each harness at
this repo's `skills/` directory.
