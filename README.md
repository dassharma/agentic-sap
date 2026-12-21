# Requirement-to-Build Agent Swarm — Reusable Template

A client-neutral, portable agent swarm that takes a Functional Specification through the
SAP Activate *Realize* phase ("Requirement → Build"), stopping at **ready-to-transport**.
Drop it into any SAP engagement and configure it with a Project Profile — no agent edits.

> This is an **example/template**. All identifiers are placeholders (`<CUSTOMER>`,
> `<MODULE>`, `<adt-host:port>`, …). Nothing here is tied to a specific client or module.

## What's in this package

```
_Agent_Swarm_Template/
  README.md                     ← you are here
  ADR_Agent_Swarm.md            ← architecture decision record (generic)
  agents/                       ← 8 subagent definitions
  skills/swarm-r2b/SKILL.md     ← the orchestrator (invokable)
  config/
    Project_Profile.md          ← the per-engagement config layer (schema + example)
    ADT_Adapter_Contract.md     ← file ⇄ live (MCP) switch
  templates/
    Technical_Spec_Template.md
    Unit_Test_Document_Template.md
```

## Install into a project

1. Copy `agents/*` → `<project-root>/.claude/agents/`
2. Copy `skills/swarm-r2b/` → `<project-root>/.claude/skills/swarm-r2b/`
3. Copy `config/*` and `templates/*` to a shared location in the project (e.g. a `_Common/`
   folder) and update the paths referenced in `Project_Profile.md` to match.
4. Fill in `Project_Profile.md` for the engagement (customer, SAP version, modules, naming
   standard, code standards, adapter mode).
5. Reload your Claude Code session so the agents and the `/swarm-r2b` skill are discovered.

## Run it

`/swarm-r2b <path-to-functional-spec>`  — or ask: "run the requirement-to-build swarm on <FS>".
Approve/adjust at each of the three human gates; collect artifacts under
`<CUSTOMER>/04_Engineering/<requirement-id>/` plus the generated TS/UT documents.

## Pipeline

```
FS → Analyst ─GATE1(human)→ Architect ─GATE2(human)→ [dev specialists, parallel]
     → Tester → Reviewer ⇄(≤3 cycles) → Doc Writer ─GATE3(human)→ READY TO TRANSPORT
```

## Modes

- **FILE mode (default):** writes code/tests/docs as files for a human to apply & activate.
- **LIVE mode:** set `Project_Profile.adt_adapter.mode: live` once an ADT MCP bridge exposes
  `mcp__adt__*` tools. Agents auto-detect and switch — no edits needed.
