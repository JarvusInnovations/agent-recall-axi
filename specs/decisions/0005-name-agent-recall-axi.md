---
status: accepted
date: 2026-11-09
supersedes: []
superseded_by:
governs:
  - specs/architecture.md
---

# 0005: The tool is named `agent-recall-axi`

This record was written after the fact, from the `agent-recall-axi` plan
(`plans/agent-recall-axi.md`) and the body of pull request #32, which merged it. Decided by the
project owner.

## Question
The tool was `agent-session-axi`. Its job is agent memory across a large, disorganized set of
sessions, and the name was about to spread through the AXI catalog entry and installed hooks.
What should it be called?

## Constraints
- AXI catalog names read as `<service>-axi`.
- Renaming gets harder once the catalog entry merges and the name is in installed hooks.

## Options

### A: Keep `agent-session-axi`
- **Buys:** no rename.
- **Costs:** the name does not say the tool's job is memory.

### B: `recall-axi`
- **Buys:** a short name that says memory.
- **Costs:** read as `<service>-axi`, it suggests a wrapper for the Recall.ai API.

### C: `agent-recall-axi`
- **Buys:** says memory, without naming another service.
- **Costs:** a rename of the package, bin, skill, hook marker, env var, cache dir and repository.

## Choice
C, so the name says the tool's job before the catalog entry spreads it.

- A lost because the name did not say what the tool is for.
- B lost because catalog readers would take it for a Recall.ai wrapper.

The pull request also decided against an in-tool migration from the former name: the only
installs were on the maintainer's own machines and were moved by hand.

## Revisit if
The tool's job stops being memory across sessions, or a service named Recall stops being the
obvious reading of `recall-axi`.
