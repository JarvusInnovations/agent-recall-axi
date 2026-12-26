---
status: accepted
date: 2026-11-08
supersedes: []
superseded_by:
governs:
  - specs/architecture.md
---

# 0001: Offset-table checkpoints carry classification state instead of scanning back

This record was written after the fact, from the `pan` plan (`plans/pan.md`) and the body of
pull request #11, which merged it. Decided by the project owner.

## Question
A read that starts partway through a session file (the pan verbs, `show`, `--before`) needs the
context that classifying a line depends on: calls still waiting for a result, the tool behind each
tool-use id, the turn and window in effect. Where does a read seeded from the line-offset table get
that context?

## Constraints
- A read started at a checkpoint must classify exactly as a scan from the file start would.
- A table extended across appends must equal one built cold.
- Session files can be long, so a backward scan has no fixed bound.

## Options

### A: Scan back to the enclosing turn start
The plan's original approach: checkpoints hold byte offsets, and a read rebuilds context for tool
links by scanning back from the seek point to the start of the enclosing turn.
- **Buys:** a checkpoint that holds only an offset. The sources record no other advantage.
- **Costs:** an unbounded backward scan before each seeded read.

### B: Each checkpoint records the classification state at its line
Pending calls (id, tool, files), the compaction waiting for its summary, the turn and window in
effect, the last event, and cumulative per-kind counts.
- **Buys:** a read seeded from a checkpoint classifies exactly as a scan from the file start, with
  no backward scan. The cumulative counts let `--before` pick its start checkpoint without
  scanning, so one forward read serves both directions.
- **Costs:** the table holds more than offsets, and that state must be complete. Review found the
  first version dropped the tool-use id to tool map.

## Choice
B, for exact classification from any checkpoint with no unbounded backward scan, and because the
cumulative counts let one forward read serve both directions.

- A lost because it needs an unbounded backward scan before every seeded read.

Consequences recorded in the pull request: the whole tool-use map is persisted once per table as a
seq-stamped log, which moved the table format from version 1 to 2; the table records its format
version and the package version and is discarded on a mismatch, so a classifier change cannot
leave a stale table in use. `show` of a compaction still scans from the file start.

## Revisit if
The sources name no condition. The choice rests on a checkpoint carrying the whole classification
context; it is worth reopening if classification comes to depend on state that cannot be carried
in a checkpoint.
