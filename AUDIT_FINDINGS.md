# Audit & Review — MVP Playbook Generator v3 (Ticket-Based)

_Reviewed: 13 June 2026. Scope: 5 skill bundles + README.md + CASE_STUDY.md._

## Summary

The v3 pipeline is coherent and well-designed: a clean 5-phase chain (Research → BRD/PRD → Architecture → User Stories → Code Builder) with sensible interactive gates (verdict check, API Alternatives Matrix, Feasibility Spike, Milestone Gate). The skill chaining is correctly wired for auto-triggering. The main issues are **internal inconsistencies between the README's documented design and the Constitution the code-builder actually generates**, plus a few undeclared dependencies. None are fatal; most are quick fixes.

## What's solid

- **Prerequisites verified real and correctly attributed.** `gstack` is Garry Tan's repo (`/office-hours`, `/investigate`, `/context-restore`, `/context-save` confirmed present); `ECC` is affaan-m's "agent harness performance optimization system." Both links work.
- **Skill chaining is consistent.** Every skill's description declares run-BEFORE/AFTER correctly, so the phases trigger in order.
- **Gates are well-placed.** Verdict halt (BRD/PRD Step 1), API Matrix wait-for-answer, Feasibility Spike halt-on-403, and the 5-ticket Milestone Gate all map directly to the three problems in the case study.

## Findings (prioritized)

### High — design vs. generated artifact mismatches

1. **`code-builder` reads BRD.md but doesn't declare it as input.** Header says `Input: PRD.md + TRD.md`, but Step 1 instructs "Copy Executive Summary from **BRD.md**." If BRD.md is absent, the step breaks.
   _Fix:_ change declared input to `BRD.md + PRD.md + TRD.md`.

2. **`security-review` is promised in the README but missing from the generated Constitution.** README's Release Gate lists ECC `security-review` (injection/auth/secrets check) as a supplement to `/cso`. The actual `CLAUDE.md` template (Step 5) only runs `/cso`, `/qa`, `/land-and-deploy` — no `security-review`. The deliverable doesn't deliver what the docs advertise.
   _Fix:_ add `security-review` to `CLAUDE.md` Section 5.

3. **`gstack /qa staging-url` appears in the generated `CLAUDE.md` but nowhere in the README command mapping.** The mapping is meant to be the authoritative list of every command the AI runs; `/qa` is undocumented there (and its existence in gstack is unconfirmed — see #7).
   _Fix:_ either add `/qa` to the README Release Gate table or remove it from the Constitution.

### Medium — consistency / completeness

4. **`typescript-reviewer` agent is undocumented.** Referenced in `code-builder` Step 5 ("trigger the `build-error-resolver` or `typescript-reviewer` agents") but the README mapping only lists `build-error-resolver`.
   _Fix:_ add `typescript-reviewer` to the README mapping, or drop the reference.

5. **Ticket folder lifecycle is incomplete.** `user-story-playbook` creates only `/tickets/todo/`, but the execution loop moves tickets to `/tickets/in-progress/` and `/tickets/done/` — folders no skill creates.
   _Fix:_ have `user-story-playbook` scaffold all three subfolders (or add an explicit "create these folders" instruction to `CLAUDE.md` Step 2.2).

6. **README table heading is mislabeled.** The first command table is headed "Core Architecture Playbook Commands," but its only row is the research-playbook's `/office-hours`.
   _Fix:_ rename to "Strategy / Research Playbook Commands."

### Low — polish / risk notes

7. ~~**Command names not fully verified against current gstack/ECC.**~~ **RESOLVED (June 2026).** Verified against current gstack, which ships 13 skills — most of the playbook's assumed commands did NOT exist under those names. Remapped throughout: `/office-hours`→`/plan-ceo-review`, `/cso`→`/review`, `/land-and-deploy`→`/ship`; `/investigate`, `/context-save`, `/context-restore`, `/learn` reframed as ECC capabilities (research-first / memory / continuous-learning); `/retro` and `/qa` kept (they exist). See `INSTALL.md` for the full mapping table.

8. **No graceful degradation if gstack/ECC aren't installed.** `research-playbook` offers "(or simulate its methodology)," but the execution-phase `CLAUDE.md` hard-depends on both toolkits with no fallback path.
   _Fix:_ add a one-line fallback note to `CLAUDE.md`, or a preflight check that the prerequisites are installed.

## Suggested fix order

Do 1–3 first (they make the generated Constitution match the documented design), then 4–6 (doc/skill consistency), then 7–8 when convenient. I can apply any of these directly if you want — just say which.
