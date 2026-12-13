---
name: record-decision
description: Write an architecture decision record for one contested decision, capturing the alternative that lost and why. Use when a decision has just been made that was genuinely contested, when the user says to record or write up a decision, when someone asks why the code is the way it is, or when an earlier decision changes.
---

Write one ADR for one decision. It records the choice made, the alternatives that lost, and
what that choice costs. It is not a summary of the discussion, and it is not a plan.

The ADR directory holds only the decisions in force today. Someone new to the project reads
all of it, so every file in it must still be true. Git keeps the history.

An ADR earns its place only when the decision was **contested**. If there was one reasonable
option, there is nothing to record. Say so and stop rather than filing an ADR that says the
obvious thing was chosen.

## Where it lives

`docs/adr/NNNN-kebab-title.md`, unless `docs/agents/dotclaude.md` says
otherwise. Number sequentially from the highest existing file; check first rather than
assuming the directory is empty. Never reuse the number of a deleted ADR.

## The format

```markdown
# NNNN. <The decision, as a statement>

Date: YYYY-MM-DD

## Context

What forced a choice. The constraint, the pressure, or the problem. Enough that a reader in a
year understands the situation without asking anyone.

## Decision

What was decided, in the active voice. "We route all writes through the outbox table."

## Alternatives

Each option that was seriously considered, and the specific reason it lost. One or two lines
each. An approach the project used before and dropped belongs here too: "We did X, and
dropped it because Y." An ADR with no alternatives is a note, not a decision record.

## Consequences

What this makes easy, what it makes hard, and what it locks in. Include the costs you accepted
knowingly. The consequences section is what a future reader checks against reality.
```

## Rules

- **When a decision changes, edit its ADR in place.** Rewrite the decision and its
  consequences, move the old approach into Alternatives with the reason it was dropped, and
  update the date. When the title changes, rename the file and keep its number. Never write a
  second ADR that supersedes the first.
- **When a decision no longer applies at all, delete its ADR.**
- **Record only decisions the user has made.** An open question belongs in a spec's `Open
  questions`, not in an ADR.
- **Record the losing option honestly.** A strawman alternative makes the record worthless,
  because the reader cannot tell whether the real objection was ever considered.
- **Title it as a statement, not a topic.** "Use Postgres for the event log", not "Database
  choice".
- **One decision per file.** Two decisions bundled together cannot be superseded separately.
- **Do not restate the design.** Reference the spec, the code, or `CONTEXT.md` by path.

Before drafting, call the Skill tool with "oliverjwroberts-dotclaude:technical-writing". When
the draft is done, call the Skill tool with "oliverjwroberts-dotclaude:unslop".

Show the user the ADR and its path. Before you edit or delete an existing ADR, say which one
and confirm.
