# Harness notes

How to point each AI harness at the skills in this repo. Add a section per
harness as you wire one up — this is meant to grow, not be exhaustive on day one.

## Claude Code

Claude Code looks for skills in `.claude/skills/<name>/SKILL.md` inside a
project, or `~/.claude/skills/<name>/` for ones available in every project.
Point it at this repo with a symlink rather than copying files, so edits here
show up everywhere immediately:

```sh
# PowerShell, as admin (or with Developer Mode enabled for symlinks)
New-Item -ItemType SymbolicLink -Path "$HOME\.claude\skills\<skill-name>" -Target "C:\git\skills\skills\<skill-name>"
```

```sh
# bash
ln -s /path/to/skills/skills/<skill-name> ~/.claude/skills/<skill-name>
```

## Cursor / Windsurf (rules files)

These tools read project rules from `.cursor/rules/` or `.windsurf/rules/`
rather than a `SKILL.md` convention. Either symlink the specific `SKILL.md`
files you want active into the project's rules directory, or maintain a
small generator script under `scripts/` in this repo that concatenates the
skills you want into one rules file — add it here once you set one up.

## Plain `AGENTS.md` agents

Some harnesses just read a single `AGENTS.md`/`CLAUDE.md` at the project
root. For those, link to (or inline a short pointer to) the relevant
`skills/<name>/SKILL.md` files from that root file rather than duplicating
instructions.

## Adding a new harness

Append a section above with: where that harness looks for instructions, and
the minimal wiring (symlink, import line, config key) that gets it reading
from `skills/` in this repo instead of a copy.
