---
name: architecture-playbook
description: Locks down technical structures and verifies external APIs before coding begins to prevent AI hallucinations. Run AFTER brd-prd-playbook.
---

# Architecture Playbook (v3)

The "Missing Link." Reads the `PRD.md` and defines the exact database schemas, API contracts, and folder structures so the AI does not guess during execution. It also forces a "Feasibility Spike" for external APIs.

**Input:** `PRD.md`
**Output:** `TRD.md` (Technical Requirements Document)

## Step 0: The Feasibility Spike (API Audit)
Before defining the database or API contracts, you must verify that the external APIs required by the PRD are actually accessible.

1. Review the PRD for third-party dependencies (e.g., Reddit API, X/Twitter API, specific stock APIs).
2. **If dependencies exist:** Do NOT proceed to Step 1. Instead, instruct the user: 
   > "Before we lock down the architecture, we must run a Feasibility Spike. I am going to write a 20-line test script to connect to the {API Name}. Please provide your API keys (or set them in `.env`), and we will test the connection now."
3. Run the script. 
4. **If it fails (e.g., 403 Forbidden, API deprecated, massive rate limits):** STOP. Inform the user the API is blocked. Propose an architectural pivot (e.g., scraping, alternative API) and wait for approval.
5. **If it passes:** Proceed to Step 1.

## Step 1: Define Database Schema
Based on the PRD Milestones, generate the exact schema (e.g., Prisma schema, SQL tables, or Mongoose models).

## Step 2: Define API Contracts
List every required API endpoint (URL, Method).
Provide exact JSON Request and Response payloads for each.

## Step 3: Write TRD.md
Write the file containing the Schema, API Contracts, and target Directory Structure.
