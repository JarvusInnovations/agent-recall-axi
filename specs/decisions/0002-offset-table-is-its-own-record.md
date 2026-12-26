---
status: accepted
date: 2026-11-08
supersedes: []
superseded_by:
governs:
  - specs/architecture.md
  - specs/behaviors/id-stability.md
---

# 0002: The line-offset table is its own self-identifying record

This record was written after the fact, from the `pan` plan (`plans/pan.md`) and the body of
pull request #11, which merged it. Decided by the project owner.

## Question
Where does the line-offset table live in the cache: inside the per-file identity record, or as a
separate record beside it?

## Constraints
- A stale table must never be used against a file that has changed.
- The table is large (around 100 KB) and is extended as files grow.

## Options

### A: Inside the identity record
- **Buys:** one record per file to read, write and invalidate.
- **Costs:** a ~100 KB record rewritten on every read, and the table and identity data written
  together.

### B: A separate record that carries its own identity
The table records its last-indexed seq, end offset, head hash and the last indexed line's offset,
length and hash, and lives beside the identity record.
- **Buys:** no rewrite of a ~100 KB record on every read, and no write races between the two
  records. The table can be discarded on its own identity, whatever the identity record says.
- **Costs:** two records per file, each checked against the file.

## Choice
B. Keeping the table separate avoids rewriting a ~100 KB record on every read and avoids write
races between the two records.

- A lost on those two costs.

## Revisit if
The sources name no condition. Worth reopening if the table stops being large enough for a
per-read rewrite to matter, or if the two records can no longer be written independently.
