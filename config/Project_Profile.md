# Project Profile — the configurability layer

The **Project Profile** is the single config object that makes the swarm reusable across
engagements. It is resolved once per run from the active engagement's files and injected
into every agent. Swap the engagement → swap the profile → the same agents retarget. No
agent edits.

Every swarm agent MUST read this file first and resolve the profile for the engagement it
is working in (detected from the file path of the FS / artifacts under review).

---

## 1. Resolution rules (where values come from, in precedence order)

| Field | Source | Notes |
|-------|--------|-------|
| `engagement` | folder name on the path (`<CUSTOMER>/...`) | auto-detected |
| `sap_version` | `<CUSTOMER>/_Metadata.md` | |
| `active_modules` | `<CUSTOMER>/_Metadata.md`, verified against real scope | confirm against the actual requirement; metadata can be stale |
| `naming_standard` | the engagement's designated `Naming_Conventions.md` | use the authoritative copy the engagement designates |
| `code_standards` | baseline code-review guides + customer override guidelines | the customer override supersedes the baseline |
| `clean_core_policy` | `<CUSTOMER>/_Metadata.md` (default `strict`) | |
| `solution_hierarchy` | the project's governance (e.g. CLAUDE.md solution hierarchy) | |
| `compliance_gates` | `<CUSTOMER>/_Metadata.md` | engagement-defined mandatory protocols for sensitive domains (e.g. financial posting), applied before module design |
| `adt_adapter` | `ADT_Adapter_Contract.md` + runtime tool presence | `file` or `live` |

**Golden rule: trust the real artifacts over scaffold documentation.** Where a documented
path is empty or inconsistent with the actual files, fall back to the real artifact and
flag the discrepancy rather than guessing.

---

## 2. Schema

```yaml
engagement:         <string>
sap_version:        <string>
active_modules:     [<MODULE>, ...]          # drives domain ownership
naming_standard:    <path to the engagement's authoritative Naming_Conventions.md>
code_standards:
  baseline:         <path to baseline code-review guides>
  overrides:        <CUSTOMER>/_Standards/Code_Review_Guidelines.md
clean_core_policy:  strict | balanced
solution_hierarchy: <reference to the project's solution-preference hierarchy>
compliance_gates:   [<e.g. a mandatory domain compliance protocol>, ...]   # optional
adt_adapter:
  mode:             file | live
  endpoint:         <adt-host:port>
  tool_namespace:   mcp__adt__*
```

---

## 3. Example instance (placeholders — replace per engagement)

```yaml
engagement:         <CUSTOMER>
sap_version:        <e.g. S/4HANA 2023>
active_modules:     [<MODULE_A>, <MODULE_B>]
naming_standard:    <CUSTOMER>/Naming_Conventions.md
code_standards:
  baseline:         <project>/_Common/02_Code_Review_Guides/
  overrides:        <CUSTOMER>/_Standards/Code_Review_Guidelines.md
clean_core_policy:  strict
solution_hierarchy: project governance (10-level preference hierarchy)
compliance_gates:                # one entry per governed domain (see example below)
  - name:      revenue-recognition
    triggers:  [requirement touches revenue, billing, contracts, or financial posting]
    protocol:  <reference to the engagement's mandatory standard/checklist>
    checks:
      - validate against the engagement's required recognition model/steps
      - confirm the SAP standard engine is used (no custom posting logic)
      - record any exception for human approval before development
adt_adapter:
  mode:             file          # default; see ADT_Adapter_Contract.md
  endpoint:         <adt-host:port>
  tool_namespace:   mcp__adt__*
```

> Per-requirement override: if a specific requirement touches a sensitive domain that the
> engagement governs with a mandatory compliance protocol, enable that gate for the run and
> apply its checks before the general module design.

### Compliance gate shape

A gate is a small, declarative block the Solution Architect reads at Gate 2:

| Key | Meaning |
|-----|---------|
| `name` | identifier for the gate |
| `triggers` | conditions (from the Analyst's `sensitive_domain` flag) that activate it |
| `protocol` | pointer to the authoritative standard/checklist the engagement mandates |
| `checks` | the validations the Architect must pass **before** general module design |

Leave `compliance_gates: []` when the engagement mandates none. Add one block per governed
domain; the swarm applies every gate whose triggers match the requirement.
