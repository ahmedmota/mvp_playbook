---
name: user-story-playbook
description: Slices the massive PRD and TRD into atomic, Kanban-style tickets. Run AFTER architecture-playbook.
---

# User Story Playbook (v3)

Reads the `PRD.md` and `TRD.md` and breaks the work down into granular, atomic tasks suitable for a Kanban workflow.

**Input:** `PRD.md` + `TRD.md`
**Output:** Files generated inside `/tickets/todo/`

## Step 1: Slice Features into Tickets
Break down every feature from the PRD into individual tickets.
Each ticket must be small enough to be completed in a single session.
*Crucial:* Frontend tickets must specify using hardcoded mock data if the backend ticket isn't complete yet.

## Step 2: Scaffold the Kanban board
Create the three Kanban folders the execution loop relies on: `/tickets/todo/`, `/tickets/in-progress/`, and `/tickets/done/`. (The Code Builder's execution loop moves tickets between these, so all three must exist up front.)

## Step 3: Generate Ticket Files
Create individual Markdown files in `/tickets/todo/` (e.g., `TKT-001-setup-db.md`, `TKT-002-login-ui.md`).

Ticket Format:
```
# TKT-00X: {Title}
**Milestone:** {Milestone Name}
**Status:** TODO

## Context
{Brief description based on PRD/TRD}

## Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2
```
