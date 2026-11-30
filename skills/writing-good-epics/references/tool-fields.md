# Real Epic fields, by tool

Ground the Epic in whichever of these the user actually named — don't invent a
field a tool doesn't have, and don't skip a field it requires.

## Jira (Software)

- **Epic Name** — short label, exists only on the Epic issue type.
- **Summary**, **Description** — same fields every issue type has.
- **Parent** (modern) / **Epic Link** (legacy, on the child issue) — connects
  stories up to this Epic.
- **Epic Status** — To Do / In Progress / Done. Often hidden by default; worth
  asking the user to surface it rather than tracking status only in prose.
- **Epic Color** — board/backlog visual grouping only, no semantic content.
- Only *Advanced Roadmaps* (Jira Premium/Enterprise) adds an **Initiative** level
  above Epic. Base Jira has nothing above Epic — don't invent one.

## SAFe

SAFe expects materially more rigor than the other tools here — this is the one
case where the default template's lighter "Outcome" section should be expanded
into the full **Epic Hypothesis Statement**:

- Epic description
- **Business Outcome Hypothesis** — the benefit if the hypothesis is true
- **Leading Indicators** — early metrics proving/disproving it before full delivery
- **Non-Functional Requirements**
- An **MVP**, scoped specifically to test the hypothesis cheaply, not to ship a
  minimal version of a pre-decided solution
- A two-page **Lean Business Case** (alternatives, cost estimate, customer
  validation) and a Go/No-go decision, before the Epic is considered ready
- A named **Epic Owner**, responsible for the above end to end
- Status tracked on the **Portfolio Kanban**: Funnel → Reviewing → Analyzing →
  Portfolio Backlog ("Ready") → Implementing → Done
- Epics sit below **Strategic Themes** and above **Capability/Feature → Story**

## Azure DevOps

- **Title** (the only field required on any work item type)
- **Description**
- **Acceptance Criteria** — its own dedicated field, separate from Description
- **Assigned To**, **State**, **Reason**, **Area Path**, **Iteration Path**
- Links down to **Feature**, which links down to the process template's
  requirement-tier type (User Story / Product Backlog Item / Issue / Requirement
  depending on process), which links down to **Task**
- Nothing formal sits above Epic by default; Area Path / Iteration Path group
  orthogonally, not hierarchically

## Linear

Linear has no "Epic" term — map onto its **Project**:

- A Project groups issues around "a clear outcome or planned completion date"
- Carries its own status, start/target date, and **Milestones** for breaking the
  timeline into checkpoints
- An issue belongs to at most one Project at a time
- Multiple Projects can roll up into a workspace-level **Initiative**

## GitHub

GitHub has no "Epic" type either — use a **parent issue with sub-issues** (or a
Markdown tasklist on older setups):

- The parent issue is an ordinary issue: title, body, labels, assignees,
  milestone, project fields
- Up to 100 sub-issues per parent, up to 8 levels of nesting
- No dedicated outcome/hypothesis/acceptance-criteria field — write those into
  the issue body using the default template's sections
