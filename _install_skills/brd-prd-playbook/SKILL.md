---
name: brd-prd-playbook
description: Converts validated MVP research into a Business Requirements Document (BRD) and Product Requirements Document (PRD). Run AFTER research-playbook.
---

# BRD/PRD Playbook (v3)

Reads `research.md` and converts it into a BRD and PRD. It objectively scores tech stacks and external APIs against actual demands rather than accepting user preferences blindly.

**Input:** `research.md`
**Output:** `BRD.md` + `PRD.md`

## Step 1: Validate research.md
If the verdict is `STOP` or `PIVOT`, halt and inform the user. If `BUILD`, proceed.

## Step 2: Tech Stack Evaluation
Evaluate the optimal tech stack based on the project demands (e.g., exclude microservices for simple MVPs). Propose the best option.

## Step 2.5: Third-Party API & Data Source Evaluation
Identify the core data sources required (e.g., Stock Data, Social Sentiment, AI Inference).
For every critical external data dependency, you MUST generate an "Alternatives Matrix" before selecting one. Do not default to the most common tutorial library (e.g., do not blindly default to `yfinance` without evaluating `OpenBB` or `Polygon.io`).

Present the matrix to the user for each data dependency:
*   **Option A (Free/Open):** {Tool name} — {Pros} — {Cons}
*   **Option B (API Key/Freemium):** {Tool name} — {Pros} — {Cons}
*   **Option C (Enterprise/Robust):** {Tool name} — {Pros} — {Cons}

Ask the user: "Are you willing to set up an API key, or do you require a strictly free/open-source dependency?" Wait for their answer before finalizing the PRD Tech Stack.

## Step 3: Write BRD.md
Must include:
- Executive Summary
- Business Objectives
- Success Metrics
- User Personas

## Step 4: Write PRD.md
Must include:
- Product Vision
- Tech Stack (The evaluated recommendation + selected API sources)
- **Milestones:** (NOT Time-Based Phases). Define logical groupings of features (e.g., "Milestone 1: Core Data & Auth").
- Out of Scope
