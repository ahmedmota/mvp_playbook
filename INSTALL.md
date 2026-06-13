# Install Guide — MVP Playbook Generator v3 (Ticket-Based)

This installs the 5 pipeline skills into Claude Code so they're auto-discovered.

> **Note:** There is no `claude skill install` command. Claude Code auto-discovers skills
> from a folder — each skill must be its own folder containing a `SKILL.md`.
> The `.skill` files in this repo are plain markdown, so they've already been converted
> into the correct `<skill-name>/SKILL.md` structure inside `_install_skills/`.

---

## Step 1 — Install the prerequisites (gstack + ECC)

These skills call `gstack` and `ECC` commands, so install those first:

- **gstack** — https://github.com/garrytan/gstack
- **ECC** — https://github.com/affaan-m/ECC

Clone each and place its skill folder(s) under your skills directory (same location as Step 2).

---

## Step 2 — Install the 5 pipeline skills

Skills live in **`C:\Users\HP\.claude\skills\`** (personal — available in every project),
or in **`.claude\skills\`** inside a specific repo if you only want them there.

Copy the prepared folders in. In **PowerShell**:

```powershell
# create the skills folder if it doesn't exist
mkdir "$env:USERPROFILE\.claude\skills" -Force

# copy all five skill folders into it
Copy-Item "C:\Users\HP\OneDrive\Documents\Claude\Projects\MVP_Playbook_Generator_ticket_based\_install_skills\*" `
          "$env:USERPROFILE\.claude\skills\" -Recurse -Force
```

After copying you should have:

```
C:\Users\HP\.claude\skills\
├── research-playbook\SKILL.md
├── brd-prd-playbook\SKILL.md
├── architecture-playbook\SKILL.md
├── user-story-playbook\SKILL.md
└── code-builder-playbook\SKILL.md
```

### Ubuntu / Linux (bash)

Skills live in **`~/.claude/skills/`** (personal), or `.claude/skills/` inside a repo for a project-only install.

```bash
# point this at wherever the repo lives on your machine
SRC="$HOME/MVP_Playbook_Generator_ticket_based/_install_skills"

# create the skills folder if it doesn't exist
mkdir -p ~/.claude/skills

# copy all five skill folders into it
cp -r "$SRC"/* ~/.claude/skills/

# verify
ls ~/.claude/skills/
```

You should end up with:

```
~/.claude/skills/
├── research-playbook/SKILL.md
├── brd-prd-playbook/SKILL.md
├── architecture-playbook/SKILL.md
├── user-story-playbook/SKILL.md
└── code-builder-playbook/SKILL.md
```

---

## Step 3 — Activate

Start a **new Claude Code session** (or run `/reload-plugins` in an active one).
No restart or enable step is needed — skills are auto-discovered from the folder.

Verify with `/skills`, or just say *"validate my MVP idea"* — the `research-playbook`
should trigger.

---

## Step 4 — Run the pipeline

Trigger each phase by describing what you want; feed each output into the next:

| # | Say this | Skill | Output |
|---|---|---|---|
| 1 | "I want to build [idea]." | research-playbook | `research.md` (BUILD / PIVOT / STOP) |
| 2 | "Turn my research into a BRD and PRD." | brd-prd-playbook | `BRD.md` + `PRD.md` |
| 3 | "Create the technical architecture." | architecture-playbook | `TRD.md` (+ Feasibility Spike) |
| 4 | "Break this into tickets." | user-story-playbook | `/tickets/todo/`, `in-progress/`, `done/` |
| 5 | "Generate my CLAUDE.md." | code-builder-playbook | `CLAUDE.md` (drop in repo root) |

Then: **"Start working on the tickets based on CLAUDE.md."**

Already have a BRD + PRD? Skip to step 3 or 5.

---

## Command mapping (verified June 2026)

The playbook was updated to match the **current** gstack command set. gstack ships these 13
skills: `/plan-ceo-review`, `/plan-eng-review`, `/plan-design-review`, `/design-consultation`,
`/review`, `/ship`, `/browse`, `/qa`, `/qa-only`, `/qa-design-review`, `/setup-browser-cookies`,
`/retro`, `/document-release`.

What the pipeline now uses:

| Pipeline step | Command |
| :--- | :--- |
| Idea validation | gstack `/plan-ceo-review` |
| Read-code-first (Iron Law) + fetch docs | ECC `search-first` |
| Session memory (restore/save) | ECC memory |
| TDD | ECC `tdd-workflow` |
| Stuck on build error | ECC `build-error-resolver` |
| Milestone cleanup | ECC `refactor-cleaner`, `coding-standards` |
| Friday retro | gstack `/retro` |
| Continuous learning | ECC `continuous-learning-v2` |
| Doc sync | gstack `/document-release` |
| Security/threat review | gstack `/review` + ECC `security-review` |
| Staging QA | gstack `/qa <staging-url>` |
| Deploy | gstack `/ship` |

> Memory and continuous-learning are ECC capabilities (ECC advertises memory + research-first +
> 200+ skills), not gstack commands. After installing ECC, confirm the exact invocation for its
> memory/save-restore feature and wire it into your `CLAUDE.md` if it differs.
