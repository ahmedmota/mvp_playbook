# MVP Playbook Generator v3 (Ticket-Based Kanban)

Welcome to the AI-Native Software Factory. 

This repository contains a set of 5 Playbooks (Skills) designed to turn a single AI developer (like Claude Code) into a disciplined engineering team. 

Unlike traditional AI prompting that leads to context collapse and "cascading bugs," this v3 architecture treats the AI as a rigid assembly line. It breaks massive product ideas into atomic tickets, enforces strict safety gates, runs feasibility checks on third-party APIs, and manages long-term AI memory using **gstack** and **ECC** toolkits.

---

## 🛠 Prerequisites: Installing `gstack` & `ECC`

Before running any playbooks, you must install the `gstack` and `ECC` skills directly into your Claude Code environment. This architecture heavily relies on the slash commands and autonomous agents provided by these tools.

To install them, follow the instructions in their respective repositories:
*   [gstack (by Garry Tan)](https://github.com/garrytan/gstack)
*   [ECC (by Affaan-M)](https://github.com/affaan-m/ECC)

Once installed, Claude Code will recognize gstack commands like `/plan-ceo-review` and `/review`, and ECC agents like `build-error-resolver`.

---

## ⚡ The `gstack` & `ECC` Command Mapping

To run this pipeline effectively, you need to understand exactly which commands the AI will execute during each phase. The final `CLAUDE.md` constitution forces the AI to use these tools autonomously.

> **Command names verified against current gstack (June 2026).** gstack ships these 13 skills: `/plan-ceo-review`, `/plan-eng-review`, `/plan-design-review`, `/design-consultation`, `/review`, `/ship`, `/browse`, `/qa`, `/qa-only`, `/qa-design-review`, `/setup-browser-cookies`, `/retro`, `/document-release`. Session memory, the "read code first" discipline, and continuous learning are **ECC** capabilities (ECC advertises memory + research-first + skills), not gstack commands — confirm their exact ECC invocations after install.

### Strategy / Research Playbook Commands
| Tool | Command | Playbook Triggered | What it does |
| :--- | :--- | :--- | :--- |
| **gstack** | `/plan-ceo-review` | `research-playbook` | **Ideation Gate:** Pressure-tests your startup idea in founder mode — challenges assumptions and finds the real product hiding inside the request before you are allowed to build. |

### The Execution Loop (Kanban) Commands
| Tool | Command | Playbook Triggered | What it does |
| :--- | :--- | :--- | :--- |
| **ECC** | `memory` (restore) | `CLAUDE.md` (Daily) | Loads the previous session's memory and decisions so the AI starts with zero ramp-up time. |
| **ECC** | `search-first` | `CLAUDE.md` (Daily) | **The Iron Law support:** Read existing code AND fetch the current docs/changelogs for libraries (e.g., Next.js 14) before writing code, instead of hallucinating outdated syntax. |
| **ECC** | `tdd-workflow` | `CLAUDE.md` (Daily) | Enforces Test-Driven Development. The AI must write a failing test before writing the feature code for a ticket. |
| **ECC** | `build-error-resolver` | `CLAUDE.md` (Daily) | If the AI gets stuck on a build error for >15 mins, it delegates the stack trace to this specialized agent. (Has a 3-strike anti-burn rule). |
| **ECC** | `memory` (save) | `CLAUDE.md` (Daily) | Saves the active session memory to disk at the end of every ticket. |

### Milestone & Ritual Gates
| Tool | Command | Playbook Triggered | What it does |
| :--- | :--- | :--- | :--- |
| **ECC** | `refactor-cleaner` | `CLAUDE.md` (Milestone Gate) | Runs after every 5 tickets. Scans the codebase, finds duplicated logic created during the fast ticket phase, and consolidates it. |
| **ECC** | `coding-standards` | `CLAUDE.md` (Milestone Gate) | Enforces formatting and styling consistency across the new code. |
| **gstack** | `/retro` | `CLAUDE.md` (Friday Ritual) | The AI reviews its own commits for the week to identify technical debt and areas where it struggled. |
| **ECC** | `continuous-learning-v2` | `CLAUDE.md` (Friday Ritual) | Extracts lessons from the retro and updates the permanent rules in `CLAUDE.md` based on human feedback (e.g., permanently remembers "stop using Redux"). |
| **gstack** | `/document-release` | `CLAUDE.md` (Friday Ritual) | Updates README/ARCHITECTURE/docs to match what shipped that week, and logs decisions. |

### The Release Gate
| Tool | Command | Playbook Triggered | What it does |
| :--- | :--- | :--- | :--- |
| **gstack** | `/review` | `CLAUDE.md` (Release Gate) | Paranoid staff-engineer pass — hunts race conditions, trust-boundary bugs, and other issues that pass CI but blow up in production. |
| **ECC** | `security-review` | `CLAUDE.md` (Release Gate) | Supplements `/review` by checking specifically for injection flaws, auth bypasses, and hardcoded secrets. |
| **gstack** | `/qa <staging-url>` | `CLAUDE.md` (Release Gate) | Runs an automated QA pass against the staging URL before the final deploy. |
| **gstack** | `/ship` | `CLAUDE.md` (Release Gate) | Syncs main, runs tests, opens the PR, and lands the release. |

---

## The 5-Phase Pipeline

To use this system, you run these playbooks in order:

1. **Strategy (`research-playbook.skill`)**: 
   * **What it does:** Challenges your startup assumptions using `/plan-ceo-review`.
   * **Output:** `research.md` (Verdict: BUILD, PIVOT, or STOP).

2. **Definition (`brd-prd-playbook.skill`)**: 
   * **What it does:** Translates validated research into Business and Product Requirements. Objectively scores tech stacks and forces an **API Alternatives Matrix** so you aren't boxed into default tutorial libraries.
   * **Output:** `BRD.md` and `PRD.md`.

3. **Architecture (`architecture-playbook.skill`)**: 
   * **What it does:** The "Missing Link". Runs a **Feasibility Spike** to test third-party APIs (like Reddit or financial data) *before* locking down exact data structures to prevent AI hallucinations during coding.
   * **Output:** `TRD.md` (Technical Requirements Document with Schema and API JSON).

4. **Slicing (`user-story-playbook.skill`)**: 
   * **What it does:** Slices the PRD/TRD into atomic Kanban tickets grouped by Milestones.
   * **Output:** Generates files inside `/tickets/todo/` (e.g., `TKT-001-setup-auth.md`).

5. **Execution (`code-builder-playbook.skill`)**: 
   * **What it does:** Generates `CLAUDE.md`, the permanent Constitution that binds all the `gstack` and `ECC` commands into the Ticket Loop, Milestone Gates, and Weekly Rituals.
   * **Output:** `CLAUDE.md`.

---

## ▶️ How to Run It (use slash commands)

Each playbook is installed as a Claude Code skill, so the most reliable way to drive the pipeline is to **invoke each phase explicitly as a slash command**. This forces the right skill to load instead of relying on auto-detection — which can otherwise lose to Claude's default "let me just start planning" behavior and skip straight to tech-stack questions.

Run them in order, feeding each output into the next:

```
/research-playbook        <one-line description of your idea>
/brd-prd-playbook
/architecture-playbook
/user-story-playbook
/code-builder-playbook
```

Then start the build:

```
Start working on the tickets based on CLAUDE.md.
```

Anything you type after a command is passed in as context, so `/research-playbook an IDE like cmux for Windows` kicks off Phase 1 directly — no plan mode, no premature tech-stack questions.

> **Why slash commands over plain prompts?** A prompt like *"build me an X"* reads as a coding task, so Claude tends to jump into planning and skip validation. Typing `/research-playbook` explicitly loads that skill's instructions and runs the BUILD/PIVOT/STOP gate first. If you already have a BRD + PRD, you can jump straight to `/architecture-playbook` or `/code-builder-playbook`.

Confirm the skills are available by typing `/` in Claude Code and checking the autocomplete list, or run `/skills`.

---

## 🛠 Example Walkthrough: Building a Sentiment Analysis App

Here is exactly how the pipeline functions if you asked it to build an app tracking Reddit sentiment on stocks:

### 1. You trigger the Research Playbook
* **Prompt:** *"I want to build a stock sentiment tracker using Reddit data."*
* **Action:** The AI runs `gstack /plan-ceo-review` to validate your idea.
* **Output:** `research.md` (Verdict: BUILD).

### 2. You trigger the Definition Playbook
* **Action:** The AI generates an **API Alternatives Matrix**. It asks: *"Do you want to use `yfinance` (Free/Slow) or `OpenBB/Polygon` (Requires API Key/Fast)?"* You choose OpenBB.
* **Output:** `PRD.md` (Specifying Next.js, SQLite, OpenBB, and Reddit API).

### 3. You trigger the Architecture Playbook
* **Action:** The playbook forces a **Feasibility Spike**. It pauses and says: *"Let's test the Reddit API credentials first."* It writes a 20-line python script. It discovers Reddit API limits are too strict for your tier. You pivot the architecture to use an alternative scraping method *before* you've wasted 2 weeks building the app. 
* **Output:** `TRD.md` (Outputs the exact Schema reflecting the pivot).

### 4. You trigger the User Story Playbook
* **Action:** Slices the PRD into a Kanban board.
* **Output:** Creates `/tickets/todo/TKT-001-setup-nextjs.md`, `TKT-002-openbb-integration.md`, `TKT-003-scraper.md`. Grouped into **Milestone 1**.

### 5. You trigger the Code Builder Playbook
* **Output:** Generates `CLAUDE.md` (The Constitution) loaded with ECC and gstack triggers.

### 6. The Execution Loop Begins
You tell the AI: *"Start working on the tickets based on CLAUDE.md"*

1. AI restores the previous session from **ECC memory**.
2. AI grabs `TKT-001`. Uses ECC `search-first` to get the latest Next.js docs. Builds it. Tests it. Marks it DONE. Saves the session to **ECC memory**.
3. AI grabs `TKT-002`. Uses ECC `search-first` to read existing code and current docs before touching anything (the Iron Law). Integrates OpenBB. Marks it DONE.

### 7. The Milestone Gate
* Ticket 3 completes Milestone 1. 
* The AI **STOPS**. It runs `npm run test` across the whole app. It runs ECC `refactor-cleaner` to clean up the code. It prevents the AI from starting Milestone 2 if the database or scraping logic is broken.

### 8. Friday Rituals & Release
* On Friday, the AI runs **`gstack /retro`**, then uses ECC `continuous-learning-v2` to extract lessons and update its permanent rules, and **`gstack /document-release`** to keep docs in sync.
* When you are ready to launch, you trigger a Release. The AI runs **`gstack /review`** and ECC `security-review` to check for vulnerabilities, runs **`gstack /qa <staging-url>`**, then **`gstack /ship`** to land it.
