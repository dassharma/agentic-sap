# ADT Adapter Contract — file mode ⇄ live (MCP) mode

The swarm never talks to SAP directly. It talks to an **adapter** with two interchangeable
modes. Every agent that touches SAP objects obeys this contract, so switching from file to
live requires **no agent changes** — only that the MCP tools appear.

---

## Mode selection (the switch)

An agent resolves mode at runtime:

1. If tools matching `mcp__adt__*` are present in the session **and**
   `Project_Profile.adt_adapter.mode == live` → **LIVE mode**.
2. Otherwise → **FILE mode** (default; no live SAP connection required).

Agents must state which mode they are operating in at the top of their output.

---

## Operation mapping

| Logical operation | LIVE mode | FILE mode |
|-------------------|-----------|-----------|
| **Lookup** object / signature / where-used | `mcp__adt__search`, `mcp__adt__get_object` | Read exports/artifacts under `<CUSTOMER>/` and `04_Engineering/` |
| **Read source** | `mcp__adt__get_source` | Read the `.ddls` / `.abap` / `.bdef` files |
| **Create** object | `mcp__adt__create_object` | Write a new source file to `04_Engineering/` |
| **Modify** object | `mcp__adt__update_source` | Edit the source file in `04_Engineering/` |
| **Activate** | `mcp__adt__activate` | N/A — note "requires human activation in ADT" |
| **Run unit tests** | `mcp__adt__run_unit_tests` | Write the test class + an "expected results" note; mark "run pending in ADT" |
| **Assemble transport** | `mcp__adt__transport_*` | Out of scope (swarm stops at ready-to-transport) |

> The `mcp__adt__*` names above are the **expected** contract. When a real bridge is
> connected, confirm its actual tool names and update this table once; agents reference the
> operations, not hard-coded tool names beyond this file.

---

## FILE-mode conventions

- **Inputs**: FS from `01_Requirements/` or `02_Architecture/`; existing objects from
  `04_Engineering/` and any engagement sample artifacts.
- **Outputs**: all generated source → `<CUSTOMER>/04_Engineering/<requirement-id>/`.
- Every file-mode artifact that would need system activation/test-execution carries a
  banner: `-- ADT ACTION REQUIRED: activate / run unit tests in <system>`.

---

## To unlock LIVE mode

The bridge owner must expose, at minimum: object read, create, update, activate, run unit
tests. Transport assembly is optional (the swarm stops at ready-to-transport). Once up:
1. Confirm tool names vs the table above.
2. Set `Project_Profile.adt_adapter.mode: live` and `endpoint` to the bridge host:port.
3. Re-run — agents auto-detect and switch. No other change.
