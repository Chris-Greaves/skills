# Contributing

Guidelines for adding or editing skills in this repo.

## Adding a new skill

1. Copy `skills/example-skill` to `skills/<skill-name>` (kebab-case, named for
   the task it performs).
2. Write `SKILL.md`'s `description` as a trigger spec: what kind of request
   should cause a harness to load this skill. Be specific — this is what
   gets matched against, not a summary for humans.
3. Keep `SKILL.md` itself focused on the steps/constraints an agent needs.
   Move longer background material to `references/`, and any runnable helper
   to `scripts/`.
4. If a harness needs extra wiring to discover the skill (symlink, config
   entry), add or update the relevant section in `docs/harnesses.md`.

## Editing an existing skill

Edit `SKILL.md` (and its `scripts/`/`references/`) in place. Since harnesses
are wired to this repo via symlink rather than copies, changes take effect
everywhere the skill is used without any extra sync step.

## Removing a skill

Delete its directory under `skills/`, and remove any harness-specific wiring
pointing at it (symlinks, config entries) noted in `docs/harnesses.md`.
