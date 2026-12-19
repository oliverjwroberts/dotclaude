# Building a spec across subagents

Read this when more than one ticket runs in a batch, or when resuming a batch. The tickets are
grouped into pull requests, and each PR builds on its own integration branch. Each ticket
builds in its own worktree, branched from its PR's integration branch as it stands when that
ticket is dispatched. A ticket therefore starts with its blockers' code already merged.

Do not use the Agent tool's `isolation: "worktree"`. It branches from `origin/<default>`, so
a ticket would start without its blockers' code and without anything not yet pushed. Create
the worktrees yourself.

## Frame it

Write down, and show the user:

- **Done condition.** The commands that prove the batch works, each with the result that
  counts as a pass. Take them from the spec's Verification section. Say which part of the
  spec no command checks.
- **The graph.** Which tickets are blocked by which.
- **The PRs.** Group the tickets into pull requests. A PR holds the tickets a reviewer reads
  as one change. A large ticket, or one that stands apart, gets a PR of its own. Small
  tickets that touch the same code share one. A spec small enough to review in one sitting is
  one PR. Name each PR with a short slug.
- **The stack.** A PR stacks on another PR when one of its tickets is blocked by a ticket in
  that PR. Otherwise it branches from the starting branch. A PR stacks on at most one PR, so
  a ticket's blockers must sit in its own PR or in the PRs below it in the stack. When a
  ticket is blocked from two separate PRs, combine them or stack one on the other, and say
  which.
- **N.** The most workers that run at once. Only as many as the graph allows, and no more
  than about six, where aggregation quality drops faster than throughput improves.
- **Shared code.** Anything two or more tickets would each build or copy, such as a component,
  a helper, or a test fixture. Put those tickets in one PR with the shared piece built first.
  When they belong in separate PRs, propose a ticket for the shared piece that blocks them.
  Once the user approves the frame, file that ticket and add its number to their "Blocked by"
  lines.
- **Shared resources.** The ports, databases, and container project names that the repo's
  checks use, and the setting that gives each worker its own. For a check that cannot be split,
  such as an end-to-end suite on fixed ports, give a command that runs it under a lock.
- **Agent per ticket.** `implementer` for building, `scout` for pure investigation, `critic`
  for adversarial design work. Each agent file pins its own model, so pass no `model` when you
  dispatch. When the user names a model in this conversation, write it here as their choice and
  pass it for every ticket and fix pass.
- **The run name.** The spec's slug. Add a numeric suffix, and say so, when
  `<scratch>/implement/<slug>/` exists or `git branch -a` already has a branch containing
  the slug. The scratch directory is `.scratch/` unless `docs/agents/dotclaude.md` names
  another.
- **Branches.** The starting branch, which is the current branch. One integration branch per
  PR, `<run>-<pr>`. One branch per ticket attempt, `<run>-<ticket>-<attempt>`. Put the prefix
  the repo's branches already use in front of each, such as `feat/`. Below, `<run>-<pr>` and
  the other patterns stand for the full names in `frame.md`, prefix included.
- **Uncommitted changes.** Any that `git status` shows, other than the spec and ticket files.
  They do not reach any worktree, so ask whether the user wants them committed first.
- **The ending.** Each PR is reviewed, fixed, and opened once all its tickets have merged or
  blocked. Then the done condition runs once on all the PRs merged together.

Show the frame and wait for approval. Approval covers the run up to the open PRs and
nothing past it.

## Record the run

Git records which branches exist and which tickets merged. The run directory,
`<scratch>/implement/<run>/`, records the rest:

- `frame.md`: the approved frame, with every branch name. Write it once, when the user
  approves, and never edit it.
- `log.md`: one line per event. Append only. Never edit or delete a line.
- `<ticket>-<attempt>.md`: each worker's report.
- `<pr>-review.md`: what the close-out review found, and what happened to each finding.
- `<pr>-fix-<n>.md`: each fix pass's report.

```markdown
<YYYY-MM-DD HH:MM> prepared <pr>
<YYYY-MM-DD HH:MM> dispatched <ticket> attempt <n>
<YYYY-MM-DD HH:MM> started <ticket> attempt <n>
<YYYY-MM-DD HH:MM> abandoned <ticket> attempt <n>
<YYYY-MM-DD HH:MM> failed <ticket> attempt <n>: <reason>
<YYYY-MM-DD HH:MM> blocked <ticket>: <reason>
<YYYY-MM-DD HH:MM> closed <pr>: <PR URL, or "not opened" and the reason>
<YYYY-MM-DD HH:MM> decided <what, and why>
```

When the user approves the frame, add one item to the todo list: "Fan-out `<run>`: after a
compaction, reread `<absolute path to this FANOUT.md>` and `<scratch>/implement/<run>/`."
Add it once.

## Work out the state

Run this after every event, and on resume. Derive everything from git and the run directory,
never from memory.

An attempt is live from its `started` line until its report file exists or the log fails or
abandons it. An attempt with a `dispatched` line and no `started` line never ran, so append
an `abandoned` line for it. A ticket's status is the first of these that holds:

1. `merged`: `git -C <integration worktree> log --merges --format=%s <run>-<pr>` names one of
   its branches.
2. `BLOCKED`: the log has a `blocked` line for it, it has two `failed` lines, or one of its
   blockers is `BLOCKED`. When the two `failed` lines are new, append the `blocked` line.
3. `reported`: one of its attempts has a report file and no `failed` line. Handle it as in
   "Merge a report".
4. `running`: one of its attempts is live.
5. `ready`: every blocker is `merged` and its PR is `building`.
6. `waiting`: anything else.

A PR's status is the first of these that holds:

1. `closed`: the log has a `closed` line for it.
2. `complete`: it is `building`, and every one of its tickets is `merged` or `BLOCKED`.
3. `building`: the log has a `prepared` line for it.
4. `waiting`: anything else.

Then act, in this order:

1. Remove the worktree and branch of every attempt of a `merged` ticket that still has them.
2. Prepare every `waiting` PR that branches from the starting branch, or whose PR below it is
   `closed`.
3. When a PR is `complete` and nothing is `running`, close it out, then work out the state
   again. While a PR is `complete`, dispatch nothing, so its checks run with no worker
   beside them.
4. Otherwise, dispatch `ready` tickets until N are `running`.
5. When nothing is `running` and every PR is `closed`, finish.

## Resume

Resume, rather than start again, when you are given a run directory, when a todo item names
one, or when `<scratch>/implement/` holds a run for this spec with a PR that is not `closed`.
A resumed run needs no new approval.

Read `frame.md`, then decide which attempts are still live:

- **When the todo item brought you back after a compaction**, every live attempt is still
  running. Its completion still arrives.
- **On any other resume**, including a fresh `/implement` call and `claude --resume`, assume
  no earlier worker survives. Append an `abandoned` line for every live attempt. An abandoned
  attempt is not a failure, and its ticket gets a fresh attempt.

Then work out the state, say which run you resumed and where it stands, and act on it. Only
one session drives a run. When the user may still have it running elsewhere, ask first.

## Prepare a PR

1. When its worktree does not exist, create it from its base, the starting branch or the
   integration branch of the PR below it:
   `git worktree add -b <run>-<pr> <scratch>/worktrees/<run>/<pr> <base>`. When the branch
   already exists, run `git worktree add <scratch>/worktrees/<run>/<pr> <run>-<pr>` instead.
2. When the tickets are files rather than GitHub issues and the base is the starting branch,
   copy the spec and the ticket files from the user's checkout into the worktree, and commit
   them there, unless that commit already exists.
3. Run the repo's install step in the worktree, using its locked or frozen form where the
   repo has one. Gitignored directories such as `node_modules` are absent from a new worktree.
4. Append the `prepared` line.

Pass `-C <worktree>` to every `git` command for the batch, naming the worktree the command
acts on, during a close-out too. The user's own checkout is never touched. Use absolute paths in everything you hand a
worker.

## Dispatch a ticket

1. Append the `dispatched` line. The attempt number is one more than the ticket's existing
   `dispatched` lines.
2. Create its worktree from its PR's integration tip:
   `git worktree add -b <run>-<ticket>-<attempt> <scratch>/worktrees/<run>/<ticket>-<attempt> <run>-<pr>`.
3. Write the brief: the ticket verbatim, with this header above it.

   ```markdown
   Worktree: <absolute path>. Work only inside it.
   Branch: <run>-<ticket>-<attempt>
   Issue: #<N>, or none
   Report: <absolute path>/<ticket>-<attempt>.md
   Environment: <this worker's settings from the frame's Shared resources, or none>
   Locked check: <the lock command from the frame, or none>
   Run the repo's install step before building. Run narrow checks only. Do not start the
   app, run end-to-end tests, or bind a port, except through the locked check when the
   ticket's How to verify needs it. Run it in the background, because it may wait for the
   lock, and leave nothing running after it.
   ```

4. Dispatch an `implementer` with the brief, the description `<run> <ticket> attempt <n>`,
   and `run_in_background: true`. The description is how `/retro` finds this worker's
   transcript later. When the call
   succeeds, append the `started` line. When it fails, append a `failed` line.

## Merge a report

Read the report file. Do not paste it into the conversation. When a worker's completion
arrives and its report file does not exist, append `failed <ticket> attempt <n>: no report`
and stop.

When the worker stopped because the ticket contradicts the code, names something that does
not exist, or cannot pass for a reason outside its scope, append a `blocked` line and stop. A
fresh attempt would stop the same way.

Otherwise the attempt passes only when all of these hold:

- The report names the branch and head SHA, and `git -C <ticket worktree> rev-parse HEAD`
  matches.
- The worker reports that it built and verified, with no failed check.
- The branch has at least one commit ahead of the integration branch:
  `git -C <integration worktree> rev-list --count <run>-<pr>..<ticket branch>` is above zero.

When any of them fails, append a `failed` line and stop. Otherwise merge, in the integration
worktree:

1. Make sure `git -C <integration worktree> status --porcelain` is empty. Nothing is written
   there by hand, so restore any change with
   `git -C <integration worktree> restore .` and `git -C <integration worktree> clean -fd`.
2. Run `git -C <integration worktree> merge --no-ff <ticket branch>`.
3. When the merge conflicts, run `git -C <integration worktree> merge --abort` and append a
   `blocked` line. Do not resolve the conflict. A conflict means the split was wrong, and
   that is the user's decision. Independent tickets carry on.

Keep a blocked ticket's worktree and branch so the user can inspect them. Remove a worktree
with `git worktree remove --force`, and a branch with `git branch -D`.

## Close out a PR

1. When the repo is on GitHub and `gh pr view <run>-<pr> --json url,state` shows an open PR,
   append the `closed` line with its URL and stop. A close-out that ran before a crash got
   that far.
2. When no ticket in the PR merged, append `closed <pr>: not opened, nothing merged` and stop.
3. `cd` into the integration worktree, so `commit` and `run` act on this PR's code.
4. Follow section 4 of `SKILL.md` on the integration branch, with these inputs:
   - The base is the integration branch of the PR below. With no PR below, it is the
     starting branch. When the PR below opened no PR, use that PR's own base instead.
   - When the PR below has already merged, run `git -C <integration worktree> fetch`, then
     `git -C <integration worktree> rebase --onto origin/<its base> <run>-<below> <run>-<pr>`,
     and use its base. A squash merge leaves the lower PR's commits on this branch, and the
     rebase drops them. When the rebase conflicts, run `rebase --abort`, keep the PR below as
     the base, and say in the PR body that it needs a rebase.
   - Where the change has something you can run, call the Skill tool with "run" before the
     review.
   - When section 4 asks for a screenshot of the final commit, save it in the run directory. A
     fan-out has no "before" screenshot.
   - `review-code` gets the branch, the base, the worktree, the PR's merged tickets as its
     spec, and the commands from those tickets' "How to verify" sections plus the repo's full
     test command. A blocked ticket is not part of this PR.
   - Before the fix pass, write `<pr>-review.md`: the SHA the review covered, the findings
     going to the fix pass, the choices left for the user, and the URL of each ticket filed.
     When a restarted close-out finds that file, do not review or file again. With no
     `<pr>-fix-1.md`, dispatch the fix pass and tell it to check the commits since that SHA for
     work already done. With `<pr>-fix-1.md`, go on to "Review the fixes" from that SHA. With
     `<pr>-fix-2.md`, run the commands on the final commit and raise the PR.
   - Dispatch each fix pass with the description `<run> <pr> fix <n>`. Its brief opens with this
     header. A `cd` here does not move a subagent.

     ```markdown
     Worktree: <integration worktree, absolute path>. Work only inside it.
     Branch: <run>-<pr>
     Report: <absolute path to the run directory>/<pr>-fix-<n>.md
     No other worker is running. Run any check you need, the app included.
     ```
   - An ADR takes its number from the highest across the starting branch and every
     integration branch in the run.
   - `raise-pr` gets the branch and the base, the PR below it, which tickets merged, which
     are blocked, which findings became tickets, which choices were left for the
     user, what was left out of scope, which checks ran, whether a second fix pass went
     unreviewed, the path of each screenshot, and that the spec spans several PRs when it does.
5. When `raise-pr` returns, whether or not it opened a PR, append the `closed` line.
6. `cd` back to the user's checkout.

## Finish

1. Check the done condition on all the PRs together. Create a worktree on a new branch,
   `<run>-combined`, from the starting branch, and run the repo's install step in it. Merge
   every PR that merged a ticket, lowest in each stack first. When a merge conflicts only in
   files that a repo command writes in full from other sources, such as a generated API client,
   rerun that command and finish the merge with `git commit --no-edit`. A lockfile or a
   migration does not count. Report that those two PRs will conflict on GitHub, and name the
   command that resolves it. On any other conflict, run
   `git -C <combined worktree> merge --abort`, report that the two PRs collide, and leave that
   PR out. Then run the done condition's commands. Fix nothing else.
2. Remove that worktree and its branch, and every integration worktree. Then run
   `git worktree prune`. List the worktrees left for blocked tickets.
3. Leave the run directory in place. It records the run for whoever asks what happened.
4. When a ticket blocked or an attempt failed, tell the user that `/retro <run directory>`
   looks for what would have prevented it.

## Collapse the reports

Normalise every ticket to one status:

| Status    | Meaning                                   |
| :-------- | :---------------------------------------- |
| `DONE`    | Built, verified, and merged.              |
| `ISSUES`  | Merged, but something needs attention.    |
| `BLOCKED` | Not merged. The work is not done.         |

Then report in the format below, which replaces the one in section 5 of `SKILL.md`. Section 5's
other rules still apply.

```markdown
## Result

<Two or three sentences answering the done condition, from the combined check. This is the
part that gets read.>

## PRs

| PR  | Stacks on | URL | Status |
| :-- | :-------- | :-- | :----- |

## Tickets

| Ticket | PR  | Status | Headline |
| :----- | :-- | :----- | :------- |
| 001    | api | DONE   | ...      |

## Out of scope

<Everything the workers found and deliberately left alone, worst first. Each with the ticket
that found it.>

## Gaps

<Anything BLOCKED and why, any PR not opened and why, and any spec requirement no ticket
covered. Omit the heading if there are none.>
```

One line per row. A headline is a claim, not a summary of what the worker did.

## Fidelity

- **A dropout is a finding.** A worker that fails, times out, or returns nothing gets its row
  and names the gap. Never silently report N-1 as N.
- **Confidence carries through unchanged.** Where a worker said "possibly", the report says
  "possibly".
- **A finding you do not understand** goes in as the worker stated it, marked unverified.

Before writing the final report, call the Skill tool with
"oliverjwroberts-dotclaude:unslop".
