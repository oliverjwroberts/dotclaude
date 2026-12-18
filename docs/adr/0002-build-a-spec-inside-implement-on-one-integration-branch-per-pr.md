# 0002. Build a spec inside `implement`, on one integration branch per PR

Date: 2026-12-13

## Context

A spec usually splits into several tickets, and parallel implementers need somewhere to
collect their work. Matt Pocock's `implement-spec` (mattpocock/skills v1.3) uses a separate
skill, one integration branch, a worktree per ticket, and a merger subagent.

Claude Code's Agent tool offers `isolation: "worktree"`. Its base comes from the
`worktree.baseRef` setting, which defaults to `origin/<default-branch>`. A plugin cannot set
the base per call. A worktree from that base lacks every ticket merged so far, and anything
not yet pushed.

How many PRs a spec needs depends on its tickets. A spec of large tickets makes one PR too big
to review, and a spec of small ones makes a PR per ticket too small to be worth one.

## Decision

Whole-spec fan-out lives in `implement`. In the frame the user approves, the session groups
the tickets into PRs. A PR holds the tickets a reviewer reads as one change. A PR that needs
another PR's code stacks on it. Every other PR branches from the starting branch.

Each PR builds on its own integration branch. The session creates each ticket's worktree with
`git worktree add`, branched from its PR's integration branch tip when that ticket is
dispatched, and merges the finished ticket back in. As soon as every ticket in a PR has
merged or blocked, the session reviews the PR against its own tickets, fixes its findings,
and opens it. A stacked PR's integration branch is created from the PR below it once that PR
is closed out.

The session works out where the run stands from git and an append-only log, never from a
copy of the state it keeps up to date. Git records branches and merges. The log records the
rest: prepared PRs, dispatches, abandoned and failed attempts, blocks, and closed PRs. A
worker from an earlier session counts as gone, and its ticket gets a fresh attempt.

## Alternatives

- **One PR per spec.** We did this, and dropped it because a spec with large tickets made a
  PR too big to review, and the right count depends on the tickets.
- **One PR per ticket, always.** Rejected because small tickets make PRs too small to be worth
  a review each, and the reviewer loses the change they belong to.
- **A state file rewritten after every event.** Rejected because each write was a moment
  where a crash left git ahead of the file, and resuming from the stale copy merged, blocked,
  or dispatched the wrong thing.
- **A separate `implement-spec` skill**, as Matt ships it. Rejected because `implement`
  already routes by the size of the work. A second skill with an overlapping description
  competes with `implement` for the same triggers.
- **Agent `isolation: "worktree"`.** Rejected because a ticket dispatched after its blocker
  merges would start without the blocker's code. The plugin cannot change the base.
- **Sequential tickets in one worktree, parallel only on request.** This was the cheaper
  option and removes merges entirely. Rejected because the user wants independent tickets to
  run in parallel when the graph allows.

## Consequences

- A dependent ticket starts from code that already includes its blockers. A ticket in a
  stacked PR starts from reviewed code.
- A stacked PR's tickets wait until the PR below is closed out, so a deep stack runs less in
  parallel.
- No ticket is dispatched while a PR waits for its close-out, so the PR's full test run never
  shares a database or a port with a worker. Free worker slots sit idle meanwhile.
- Merging a lower PR with a squash or a rebase leaves the PR above it to be rebased by hand.
- Closing keywords in a PR merged into another PR's branch close nothing on GitHub.
- No PR runs the batch's done condition. It runs once at the end, on every PR merged together,
  and its result is reported, not fixed.
- A ticket can stack on only one PR, so a ticket blocked from two PRs forces those PRs to be
  combined or stacked.
- The session owns worktree creation, merging, and cleanup. That logic lives in the skill text
  with no code to test it.
- Each worktree needs the repo's own install step, because gitignored directories such as
  `node_modules` are absent.
- Parallel workers can collide on ports and databases. They run narrow checks, and reach a
  check on shared ports only through a lock the frame names. App-level checks run once per PR,
  one PR at a time.
- The combined check regenerates files that conflict only because a command wrote them. GitHub
  cannot, so the report names the PRs that will conflict there.
- A merge conflict marks that ticket and its dependents `BLOCKED`. Independent tickets carry
  on, and the PR lists what is blocked.
