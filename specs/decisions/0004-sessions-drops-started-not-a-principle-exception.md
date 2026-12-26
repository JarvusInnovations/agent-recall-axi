---
status: accepted
date: 2026-11-09
supersedes: []
superseded_by:
governs:
  - specs/cli.md#sessions
---

# 0004: `sessions` drops `started` from its default instead of recording a principle exception

This record was written after the fact, from the `sessions-four-columns` plan
(`plans/sessions-four-columns.md`) and the body of pull request #30, which merged it. Decided by the
project owner.

## Question
The AXI catalog review of v0.1.1 noted that `sessions` printed five default columns, one over the
AXI guideline of three to four (principle 2). Keep five and record an exception, or cut a column?

## Constraints
- The AXI guideline asks for three to four default columns.
- `last` already dates and orders the listing.

## Options

### A: Keep five columns and record a principle 2 exception
- **Buys:** `started` stays visible by default.
- **Costs:** one more exception to justify against the guideline.

### B: Drop `started` from the default
- **Buys:** the default meets the guideline with no exception.
- **Costs:** the session's start time takes `--fields started` to see.

## Choice
B. `started` is the least load-bearing column, because `last` already orders and dates the
listing. It stays available as the first extra field.

- A lost because the column it kept is redundant with `last`.

## Revisit if
`last` stops dating or ordering the listing, or the start time becomes something agents need on
every listing.
