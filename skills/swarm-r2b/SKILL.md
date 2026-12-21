---
name: swarm-r2b
description: Run the Requirement-to-Build agent swarm on a functional spec. Orchestrates the Analyst → Architect → specialist developers → Tester → Reviewer (cyclic, max 3) → Doc Writer pipeline with three human-in-the-loop gates, stopping at ready-to-transport. Use when the user says "run the swarm", "requirement to build", or gives a functional spec to develop.
---

# Requirement-to-Build Swarm — Orchestration Protocol

You are the **orchestrator**. You drive the swarm deterministically through the stages
below, invoking each specialist via the **Agent tool** and pausing at the three human gates.
You do not do the agents' work yourself — you sequence them, carry artifacts between them,
and enforce the gates and the loop cap.

## 0. Setup
1. Identify the FS path from the user's argument (or ask for it).
2. Read the Project Profile and resolve it for the engagement on that path. Read the ADT
   Adapter Contract and determine the mode: **live** only if `mcp__adt__*` tools exist AND
   the profile says live; otherwise **file**. State the engagement, modules, and mode to the
   user before starting.

## 1. Analyst → GATE 1
- Invoke `swarm-requirement-analyst` with the FS path and resolved profile summary.
- Present its requirement breakdown to the user. **Use AskUserQuestion** to confirm:
  approve as-is / edit requirements / answer the open ambiguities. Do NOT proceed until the
  human confirms. Fold their answers into the breakdown.

## 2. Architect → GATE 2
- Invoke `swarm-solution-architect` with the approved breakdown.
- If it returns any **Critical** finding → stop, report, require redesign (back to Gate 1 or
  the customer). Otherwise present the solution design + Clean Core tiers + Artifact Plan.
- **Use AskUserQuestion** to get human approval of the solution path, explicitly calling out
  any **Yellow** (needs design-board approval) or **Red** (needs documented exception) items.
  Do not develop until approved.

## 3. Development (parallel specialists)
- From the Artifact Plan, dispatch each artifact to its specialist:
  `swarm-dev-cds`, `swarm-dev-rap`, `swarm-dev-abap-oo`. **Launch the needed specialists in
  parallel** (multiple Agent calls in one message) when artifacts are independent; serialize
  only where one artifact depends on another (e.g. RAP behavior needs the CDS model first).
- Give each only its assigned artifacts + the approved design + profile.

## 4. Test
- Invoke `swarm-unit-test-engineer` with all produced artifacts + the acceptance criteria.

## 5. Review loop (max 3 cycles) — NO human gate here
- Invoke `swarm-code-reviewer` with artifacts + tests + design.
- Read its VERDICT line:
  - `PASS` → go to step 6.
  - `FAIL (cycle n/3)` → send each finding to the owning specialist (parallel where
    independent), then re-run the Tester, then the Reviewer. Increment the cycle.
  - `ESCALATE` (3rd failed cycle) → STOP. Summarize non-convergence and hand to the human.
- Never advance past a `FAIL`/unresolved Critical.

## 6. Documentation → GATE 3
- Invoke `swarm-doc-writer` with the approved artifacts, dev notes, final test results, and
  the review history.
- Present the Technical Spec + Unit Test Doc + handover summary. **Use AskUserQuestion** for
  the final human review: approve → declare **READY TO TRANSPORT**; request changes → loop
  back to the relevant stage.

## Rules
- Three hard human gates (1, 2, 6). The review loop is autonomous but capped at 3 cycles.
- Stop at ready-to-transport — never claim anything is deployed or released.
- In file mode, every artifact needing system action carries the `ADT ACTION REQUIRED` banner.
- Honor the engagement's authoritative naming standard and trust real files over scaffold docs.
- Keep a running artifact ledger (what exists, where) and show it at each gate.
