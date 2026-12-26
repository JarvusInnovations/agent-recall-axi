---
status: accepted
date: 2026-11-09
supersedes: []
superseded_by:
governs:
  - specs/cli.md#search-phrase
---

# 0006: The cross-session verb is `search`, not `recall`

This record was written after the fact, from the `agent-recall-axi` plan
(`plans/agent-recall-axi.md`) and the body of pull request #32, which merged it. Decided by the
project owner.

## Question
With the tool renamed to `agent-recall-axi` (record 0005), what should the cross-session memory
verb, until then `recall`, be called?

## Constraints
- The verb should be the one an agent guesses first.
- Agents and docs that remember `recall` should not be left guessing.

## Options

### A: Keep `recall`
- **Buys:** no verb rename; matches the library function name.
- **Costs:** the call reads `agent-recall-axi recall`, and it is not the verb agents guess first.

### B: `search`
- **Buys:** the verb agents guess first, and no `agent-recall-axi recall` stutter.
- **Costs:** a rename; a remembered `recall` needs a redirect.

## Choice
B, because `search` is the verb agents guess first and it avoids `agent-recall-axi recall`. A typed
`recall` fails with a targeted hint carrying the corrected call. The library function keeps the
name `recall`, which matches the package name.

- A lost on both counts above.

## Revisit if
Agents are seen reaching for a different verb first.
