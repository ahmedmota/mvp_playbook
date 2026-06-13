---
name: code-builder-playbook
description: Generates CLAUDE.md, the permanent project Constitution that dictates the daily Ticket Loop, gstack rituals, and exact ECC skill triggers. Run AFTER user-story-playbook.
---

# Code Builder Playbook (v3)

Generates `CLAUDE.md`, the strict rulebook the AI must follow during execution. It enforces Milestone Gates, Friday Rituals, the Iron Law, and the strategic integration of ECC skills to prevent token burning and technical debt.

**Input:** `BRD.md` + `PRD.md` + `TRD.md`
**Output:** `CLAUDE.md`

## Step 1: Detect Stack & Select ECC Skills
Before writing anything, read the **Tech Stack** table in `PRD.md` and the directory structure in `TRD.md` to detect the project's stack profile (language, framework, runtime, testing tool, deployment target).

Then **filter the ECC skills to that stack** — include only the agents that actually apply, and explicitly list the ones you excluded so the choice is auditable. Do not paste skills that are irrelevant to the stack (a Python project must NOT be told to run `typescript-reviewer`).

Use this mapping as a guide (include a skill only if its trigger condition is met):

| ECC skill | Include when… |
| :--- | :--- |
| `search-first` | Always (fetches current docs for any stack). |
| `tdd-workflow` | Always (the project has a test runner). |
| `build-error-resolver` | Always (any compiled/bundled build step exists). |
| `typescript-reviewer` | Stack uses TypeScript. Exclude for plain JS, Python, Go, etc. |
| `refactor-cleaner` | Always (runs at Milestone Gates). |
| `coding-standards` | Always (enforces a unified style). |
| `continuous-learning-v2` | Always (Friday ritual). |
| `security-review` | Always at the Release Gate; emphasize if the app handles auth, payments, or user data. |

If ECC adds stack-specific agents not in this table (e.g., a Python or Rust reviewer), include the one matching the detected language in place of `typescript-reviewer`.

## Step 2: Write CLAUDE.md
Generate `CLAUDE.md` using the following structure. Wherever an ECC skill appears, include it **only if Step 1 selected it for this stack**, and substitute the stack-appropriate reviewer agent for `{stack-reviewer}`. Begin the file with the filtered skill list from Step 1 so it is explicit:

```markdown
# CLAUDE.md — {Project Name} Constitution

This file is the project's absolute source of truth. Read it at the start of every session.
Prerequisites: `gstack` and `ECC` must be installed.

## 0. Active ECC Skills (filtered to this stack)
**Detected stack:** {language / framework / runtime}
**Included:** {list the ECC skills selected in Step 1}
**Excluded (not relevant to this stack):** {list excluded skills + one-line reason, e.g. "typescript-reviewer — project is Python"}


```markdown
# CLAUDE.md — {Project Name} Constitution

This file is the project's absolute source of truth. Read it at the start of every session.
Prerequisites: `gstack` and `ECC` must be installed.

## 1. Context & Tech Stack
{Copy Executive Summary from BRD.md}
{Copy Tech Stack from PRD.md}

## 2. The Daily Execution Loop (Kanban)
Follow this loop strictly for every ticket:
1. Restore the previous session from **ECC memory** (zero ramp-up).
2. Pick the lowest numbered ticket from `/tickets/todo/`. Move it to `/tickets/in-progress/`.
3. **THE IRON LAW:** Read and build a mental model of the existing code before touching it.
   *   *ECC Integration:* Trigger `search-first` to read current code AND fetch current docs/examples before writing any code. Prevents hallucinating outdated APIs.
4. Build the acceptance criteria.
   *   *ECC Integration:* Use `tdd-workflow` to write failing tests *before* writing the feature code.
5. Write and run local tests for *this specific ticket only*.
   *   *ECC Integration:* If a build or type error blocks you for more than 15 minutes, trigger `build-error-resolver` (and `{stack-reviewer}` if a stack-specific reviewer was selected in Step 1) to unblock you autonomously.
   *   *Anti-Token-Burn Rule:* If the ECC agent fails to fix the error after 3 attempts, STOP and ask the human for help.
6. Commit atomically. Mark ticket `DONE` (move to `/tickets/done/`).
7. Save the session to **ECC memory**.

## 3. The Milestone Gate (Safety Check)
When all tickets in a Milestone are DONE, you MUST STOP.
Before pulling tickets for the next Milestone, you must:
1. Run a full regression sweep across the entire project (`npm run test`, etc.). Fix any cascading bugs immediately.
2. *ECC Integration:* Run `refactor-cleaner` to automatically detect and delete duplicated utility functions or dead code created during the Milestone.
3. *ECC Integration:* Run `coding-standards` to ensure all new code adheres to the project's unified style (e.g., standardizing on `fetch` instead of mixed `axios`/`fetch` usage).

## 4. Weekly Rituals (Every Friday)
Regardless of ticket progress, execute these rituals on Fridays to manage technical debt and long-term memory:
1. Run `gstack /retro` to analyze the week's commits and surface friction.
2. *ECC Integration:* Run `continuous-learning-v2` to extract patterns into persistent memory and update permanent rules in this Constitution based on human feedback (e.g., "Stop using Redux").
3. Run `gstack /document-release` to keep README/ARCHITECTURE/docs in sync, and log any major architectural choices made this week to `/docs/decisions.md`.

## 5. Release Gate (Manual Trigger)
Execute this only when the human triggers a production release:
1. Run `gstack /review` (paranoid staff-engineer pass: race conditions, trust boundaries, production-only bugs).
2. *ECC Int