---
name: writing-good-epics
description: Quizzes the user about a piece of work and turns their answers into a well-formed software-development Epic — a large, outcome-framed body of work meant to be broken down into stories/tasks later. Use when the user asks to write, draft, scope, or turn notes/a ticket/a conversation into an Epic, or wants help planning a large feature or initiative at Epic level for Jira, Azure DevOps, Linear, GitHub, SAFe, or a plain agile backlog.
---

# Writing good Epics

An Epic describes a problem or a piece of functionality, not how to build it. Every
step below exists to keep the eventual Epic outcome-framed and to stop it filling in
before the work behind it is actually understood.

## Step 1 — Find the template

Before asking anything about the work itself, settle what the Epic will be written
into:

- Look for a template already in use: an existing Epic in the project, an issue
  template, a doc the user points at, or a tool they name (Jira, Azure DevOps,
  Linear, GitHub, SAFe). If one exists, use it instead of the default.
- If the user names a specific tool/framework but has no template of their own,
  load [`references/tool-fields.md`](references/tool-fields.md) and use that
  tool's real fields rather than inventing a schema it doesn't have.
- Otherwise, use the default template at
  [`references/epic-template.md`](references/epic-template.md).

Done when you know which template you're filling in, and why.

## Step 2 — Quiz the user

Work through what the Epic needs to say, one focused question (or a tight couple)
at a time — not a long form to fill in one go. Keep asking until every item in
**What makes an Epic good**, below, has a confident answer. A vague "I think I get
it" is not done; a specific answer to each item is.

Aim every question at the *problem* and the *outcome*: who's affected, what's
broken or missing, why it matters, how you'd know it worked. If the user answers
with an implementation idea instead — a specific design, library, or technical
approach — write it down under a running "options considered" note, thank them for
it, and ask the next question about the problem again. The Epic's scope section is
for what needs to be true when it's done, not for how to make it true; solutioning
this early in the backlog forecloses decisions the people building the stories
should still get to make.

## Step 3 — Draft and check

Fill in the chosen template with the answers from Step 2. Before showing it to the
user, check the draft itself against every item in **What makes an Epic good** —
not just that you asked about each one, but that the written Epic actually reads
that way. Fix anything that doesn't, then present the draft, named open questions
included rather than silently assumed, and offer to revise.

## What makes an Epic good

Calibrate rigor to the template from Step 1: a SAFe Epic is expected to carry a
funded hypothesis and business case; a GitHub tracking issue or a plain-agile Epic
is not, and forcing SAFe-level ceremony onto it is its own anti-pattern. Every
Epic, regardless of weight, should still satisfy all of these:

1. **States an outcome, not a bucket.** It names the problem or value being bet
   on, not a technical area ("checkout redesign" is a bucket; "let guests check
   out without creating an account" is an outcome).
2. **Single, bounded scope.** One primary outcome, sized to roughly a handful of
   sprints — not an open-ended program and not two unrelated goals wearing one
   title. Split it if either is true.
3. **Decomposable.** Written so it can be sliced into stories that each deliver
   value on their own (a vertical slice), not pre-split along technical layers
   like "backend," "frontend," "database."
4. **Has its own acceptance criteria.** States how the Epic's own success is
   recognized — tied to the outcome, not "all child stories are done."
5. **Has a named owner**, distinct from whoever ends up assigned individual
   stories.
6. **Has an explicit stage** — at minimum, idea / scoped-and-ready / in
   progress / done — so it's never ambiguous whether this is still being
   validated or already being built.
7. **Uses its target's real vocabulary.** If a tool or framework was named in
   Step 1, its fields and terms are used as that tool actually defines them, not
   an invented universal schema.
8. **Free of solutioning.** No prescribed architecture, technology, or design is
   baked into its scope or acceptance criteria — those live in the options-
   considered note from Step 2, if anywhere, not in the Epic.
