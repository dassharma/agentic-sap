# ADR — Requirement-to-Build Agent Swarm

**Status:** Template / reference architecture
**Scope:** Reusable capability, configurable per engagement via the Project Profile.
**Phase covered:** SAP Activate *Realize* — "Requirement → Build", stopping at *ready-to-transport*.

---

## 1. Context

An agent swarm that takes a Functional Specification through requirement analysis,
feasibility, Clean-Core-compliant development, unit testing, a cyclic code-review loop, and
documentation — handing a reviewed, tested, documented artifact to a human for final
sign-off. Actual transport release stays manual.

The swarm thinks like a **senior ABAP developer/architect**, enforces **Clean Core** and the
project's **solution-preference hierarchy**, and is **reusable**: the same agents retarget to
any engagement by swapping a configuration profile (modules, naming, standards, SAP version).

## 2. Decisions

| # | Decision | Rationale |
|---|----------|-----------|
| D1 | Staged pipeline, not an open swarm | Determinism, auditability, bounded cost |
| D2 | **Three** human-in-the-loop gates | Requirement sign-off, solution/Clean-Core sign-off, pre-transport sign-off |
| D3 | Developer split into **specialists** (CDS / RAP / ABAP-OO) | Parallelism on multi-artifact requirements; deeper per-domain expertise |
| D4 | Bounded dev⇄review loop, **max 3 cycles**, then escalate to human | Prevents token burn; non-convergence is itself a signal |
| D5 | **Stop at ready-to-transport** | No automated release to downstream systems |
| D6 | SAP access via a **pluggable adapter** (ADT MCP) | Runs file-based by default; gains live capability when a bridge is present, no redesign |
| D7 | **Project Profile** config injected into every agent | Makes the swarm reusable/configurable |

## 3. Architecture

### 3.1 Layers

```
Layer 0  PROJECT PROFILE   modules · naming · standards · Clean Core · hierarchy · compliance · ADT target
Layer 1  ORCHESTRATOR      skill: pipeline · state · HITL pauses · loop control
Layer 2  THE SWARM         Analyst → Architect → Developers ⇄ Reviewer → Tester → Doc Writer
Layer 3  TOOLS/GROUNDING   ADT MCP adapter · file artifacts · code-review guides · templates
```

### 3.2 Agent roster

| # | Agent | Responsibility | Output |
|---|-------|----------------|--------|
| 1 | Requirement Analyst | Split FS into atomic requirements; acceptance criteria; module/domain ownership; flag ambiguity | Requirement list + gaps → **Gate 1** |
| 2 | Solution Architect | Feasibility; solution hierarchy; Clean Core tiering (Green/Yellow/Red); engagement compliance gates | Solution design + verdict → **Gate 2** |
| 3a | CDS Developer | CDS views / annotations / analytics | Source |
| 3b | RAP Developer | Behavior defs, business objects, services | Source |
| 3c | ABAP-OO Developer | Classes, interfaces, enhancement implementations | Source |
| 4 | Unit Test Engineer | Unit tests to acceptance criteria; run if adapter allows | Test classes + results |
| 5 | Code Reviewer | Review vs baseline + customer standards + Clean Core; severity-classified findings | Findings + pass/fail |
| 6 | Documentation Writer | Technical Spec + Unit Test doc from templates | TS + UT docs → **Gate 3** |

Specialist developers (3a–3c) run in parallel when a requirement spans multiple artifact types.

### 3.3 Control flow

```
FS → [Analyst] → requirements ──╴GATE 1 (human: requirements correct?)╶──┐
                                                                         ▼
                                   [Architect] → solution + Clean Core tier
                                                 ╴GATE 2 (human: approve path, Yellow/Red?)╶
                                                                         ▼ approved
        ┌───────▶ [CDS dev | RAP dev | ABAP-OO dev]  (parallel) → code
        │                 │
        │            [Tester] → unit tests
        │                 │
        │            [Reviewer] → findings + verdict
        │                 │
        │   pass? ────────┴──── fail & cycles<3 ──┐ (loop back with findings)
        │     │                                   │
        └─────┼──────────────────────────────────┘
              ▼ pass  (or 3 cycles hit → escalate to human)
         [Doc Writer] → TS + UT docs
              │
         ╴GATE 3 (human: final review)╶ → READY TO TRANSPORT  (manual release)
```

## 4. Configurability

A single **Project Profile** (see `config/Project_Profile.md`), resolved once per run and
injected into every agent, lets the same swarm serve any engagement. Swap the profile →
retarget with zero agent rewrites.

## 5. SAP access adapter

A pluggable adapter (`config/ADT_Adapter_Contract.md`) with two modes:
- **file** (default) — reads FS/exports, writes code + tests + docs as files; human applies
  and activates them. Fully functional as a proposal engine.
- **live** — same agents gain create / modify / activate / run-unit-tests via `mcp__adt__*`
  tools when an ADT MCP bridge is present. Autonomy boundary = which operations the bridge exposes.

## 6. Consequences

**Positive:** deterministic, auditable, Clean-Core-enforced; reusable via profile; degrades
gracefully without live SAP; human control at the three decision points.
**Negative / risks:** full autonomy gated on ADT MCP availability; the quality of the
Architect gate is the main driver of downstream rework.
