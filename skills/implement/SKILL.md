---
name: implement
description: Build the work described by a ticket, a batch of tickets, or a spec, in this session or across dispatched subagents, and end with a PR ready for review. Use when a plan is agreed and it is time to write the code, when the user says to build it, implement it, ship it, or hand it to agents, when tickets exist and need executing, or when the user asks for a change to a pull request that is already open.
---

Build exactly what the ticket or spec describes, and nothing else.

The same process holds whether there is one piece of work or ten. What changes is who does
it: you, or subagents you dispatch.

## If you are a subagent

You were dispatched with one ticket. Build it in the worktree and on the branch your brief
names, and work only inside that worktree. Commit with the Skill tool call
"oliverjwroberts-dotclaude:commit", then report.

**Never push, merge, call `review-code`, or call `raise-pr`.** The session that dispatched you
owns those. Never dispatch a subagent of your own. Where this skill says to dispatch `scout`
or `critic`, do that search or that critique yourself. Skip sections 4 and 5.

## 1. Read the work

Read the ticket or spec in full before touching anything. Read `CONTEXT.md` and `CLAUDE.md`
if the repo has them. Find the repo's own commands for installing, building, testing, and
typechecking from `package.json`, `Makefile`, `pyproject.toml`, `go.mod`, CI config, or the
README. Never assume a toolchain.

Given a spec with no tickets and more than one piece of work in it, call the Skill tool with
"oliverjwroberts-dotclaude:split-tickets" first.

## 2. Decide who builds

| Situation                              | Do this                                  |
| :------------------------------------- | :--------------------------------------- |
| One ticket, small                      | Build it here                            |
| One ticket, large or well isolated     | Dispatch one `implementer`               |
| A spec with tickets, or several tickets | Read [FANOUT.md](FANOUT.md) and follow it |
| A change to a PR that is already open  | Read [FOLLOWUP.md](FOLLOWUP.md) and follow it instead of section 4 |
| A batch that stopped, or a todo item naming a fan-out run | Read the Resume section of [FANOUT.md](FANOUT.md) |

**Gate before dispatching more than one subagent.** Show the frame in FANOUT.md and wait for
approval. A parallel fan-out is expensive and cannot be un-spent. One subagent on an approved
ticket is a normal step and needs no gate.

**Work on a branch, every run.** When the current branch is the repo's default branch,
create one named after the ticket or the spec, following the branch names already in
`git branch -a`. When the current branch is not the default, build on it. A fan-out skips
this step. Its integration branches, one per PR, are the run's branches.

## 3. Build

- **Work in small, verifiable steps.** Each one leaves the repo working. Run the narrow check
  often; run the full suite once at the end.
- **Find the seam before writing.** Locate the modules this touches and anything already
  doing something similar. Dispatch `scout` when you expect that search to cross more than a
  handful of files, or once it already has. Reuse beats new code. Say what you reused.
- **Design the interface first.** Name the data shape, the signatures, and the module boundary
  before writing a body. Where the design is contested or expensive to undo, send it to
  `critic` before you build.
- **Capture a visible change.** When the change alters something the user can see, and you can
  run the app and take a screenshot, capture the view before the first edit or dispatch. Save it
  in the scratch directory, `.scratch/` unless `docs/agents/dotclaude.md` names another, and
  never commit it. Subagents, fan-outs, and follow-ups skip this step.
- **Match the surrounding code.** Its naming, error handling, and idioms are the spec for
  style.
- **Comment only what the code cannot show.** That is a reason, a constraint, or a quirk of a
  dependency. Name another file or a document only when the two must change together. Where the
  repo documents a comment rule, or gives every similar declaration a doc comment, do the same.
- **Test-first where the repo has a suite and the change is testable.** Write the failing test,
  then the code. Where there is no harness, or the change is not unit-testable, say so and
  state how you verified it instead. Do not claim a discipline you did not follow.
- **Take a mock's behaviour from the real dependency.** Use a recorded response, its docs or
  types, or a contract test. A mock that returns, raises, or writes something the real
  dependency never would makes the test pass against a world that does not exist.
- **Verify before reporting.** A change you have not run is not done.
- **Tests passing is not the same as the change working.** Where the change has something you
  can run, call the Skill tool with "run". Where the change deserves a harder look and the
  user is watching, ask them to run `/verify`; it is user-invoked, so you cannot fire it
  yourself. A fan-out is built to run unattended, so in a fan-out, or when the user said they
  would be away, skip the request. Record that `/verify` was not run. An inconclusive check is a failure, not a pass.

## Behaviour-preserving changes

When the work is restructuring rather than new behaviour, four extra rules bind:

- **Get the safety net green first.** Existing tests, a characterisation test you write now, or
  a recorded before-and-after comparison. Record it passing _before_ touching anything. A
  restructure without this is a rewrite.
- **Map the blast radius.** Find every caller, every test, and every document that names
  what you are moving. Dispatch `scout` when you expect that search to cross more than a
  handful of files, or once it already has.
- **Never mix a behaviour change into a structural commit.** Find a bug mid-restructure, stop,
  note it, and decide separately whether to fix it.
- **Migrate callers, then delete.** Add the new shape, move the callers, remove the old one.
  Leaving both is how a codebase ends up with two of everything.

## Scope discipline

The ticket's non-scope is binding. When you find something outside it that matters, a bug, a
missing test, a bad abstraction, **report it, do not fix it**. Widening scope is the most
expensive thing you can do here, because whoever wrote the ticket planned around its edges.

Moving existing code somewhere shared, so that the ticket can reuse it, is in scope. The
exception is a fan-out worker whose ticket does not let it change that code. A move there can
break a ticket running beside it, so copy the code instead and report it under Out of scope as
`Copied: <from> to <to>`. The fix pass removes the copy once no worker is running.

Stop and report rather than guessing when the ticket contradicts the code, a named file does
not exist, or verification cannot pass for a reason outside your scope.

## 4. Close out

- **Never report a task done because an agent said so.** Check what it actually changed.
- **Say plainly if something failed, was blocked, or could not be verified.** An inconclusive
  check is a failure, not a pass.
- **Record decisions the tickets did not settle.** Where an agent had to make a contested call,
  call the Skill tool with "oliverjwroberts-dotclaude:record-decision" rather than letting it
  evaporate into a report nobody rereads.

In the steps below, the base is the branch the run started from, or the default branch when
this run created the branch from it. In a fan-out, it is the base FANOUT.md gives the PR.

Then, in order:

1. **Commit** anything still uncommitted. Call the Skill tool with
   "oliverjwroberts-dotclaude:commit".
2. **Review the combined change.** Call the Skill tool with
   "oliverjwroberts-dotclaude:review-code" on the branch and its base. Pass the commands in
   the "How to verify" sections of the tickets in this change, and the repo's full test
   command, so the review runs them.
3. **Fix the findings.** Note the head SHA. Then dispatch one `implementer` whose brief names
   the worktree and branch to work in, every copy a worker reported, and every finding except
   the two kinds below. Do not call `implement` again for it. Commit the fixes.
   - **A choice left for the user.** Leave out a Standards judgement call when its fix would
     change what someone using the software sees or does, change an interface that existed
     before this branch or that an unmerged ticket names, or go against the ticket. Decide this
     yourself, before you write the brief. List these in the PR when step 5 raises one, and
     otherwise in your report to the user. Fix every other judgement call and every hard
     violation.
   - **A finding too large for one fix pass.** It becomes a ticket in the format of
     [TICKET.md](../split-tickets/TICKET.md), filed in the tracker.
4. **Review the fixes.** When the fix pass changed code, call the Skill tool with
   "oliverjwroberts-dotclaude:review-code" for the Correctness axis only, on the commits since
   the SHA you noted, with the same commands. When it finds something, fix it in one more
   `implementer` pass, then run the commands yourself on the final commit. Nothing reviews that
   second pass, so the PR says so.
5. **Raise the PR**, only when the work came from a spec or a ticket, the branch has commits
   ahead of its base, and the branch has no open PR. Call the Skill tool with
   "oliverjwroberts-dotclaude:raise-pr" and the argument `open <branch> <base>`. Pass it
   which tickets merged, which are blocked, which findings became tickets, which choices were
   left for the user, what was left out of scope, which checks ran, and whether a second fix
   pass went unreviewed. When the change alters something the user can see, and you can run the
   app and take a screenshot, capture the view on the final commit first. Pass the path of each
   screenshot.

A fix that `review-code` or `diagnose` asked for, on a branch with no open PR, stops after
step 1. The skill that asked for the fix owns its review. Say that nothing has been pushed.

## 5. Report

Report once per run, after everything else. Say what works now and give the PR URL, in one or
two sentences. Then give only the lines that apply:

```markdown
- **Needs you:** <each choice, failed check, blocked ticket, or manual step>
- **Not verified:** <what did not run, and why>
- **Out of scope:** <everything found and left alone, one line each>
```

- When the PR body lists an item, give the count and point at the PR.
- With no PR, name the checks that ran.
- Leave out findings already fixed and how the work went.
- Never drop an item to make the report shorter. Out-of-scope items are the ones most often
  lost.
