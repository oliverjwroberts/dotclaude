---
name: review-code
description: Review changes since a fixed point along three parallel axes and report them side by side. The axes are Correctness, Standards, and Spec. Use when the user asks to review a branch, a PR, work in progress, or "review since X", or after a change is built and before it is merged.
---

Review a diff along three axes, run in parallel, reported separately. Findings, not fixes:
this skill never edits code.

## 1. Fix the range

Establish exactly what is under review before dispatching anything, and say what you chose.

| The user said  | Range                                                                            |
| :------------- | :------------------------------------------------------------------------------- |
| Nothing        | Uncommitted work: `git diff HEAD`, plus untracked files                          |
| A branch or PR | Merge-base with its base: `git diff $(git merge-base <base> <branch>)..<branch>` |
| "since X"      | `git diff --merge-base X`, plus untracked files, where X is the commit, tag, or branch named |

`<branch>` is the branch named, or `HEAD` for the current one. `<base>` is the base the caller
named, or `<default>` when none was named.

List untracked files with `git ls-files --others --exclude-standard`. `git diff` never shows
them, and a new file is often the largest part of a change.

Find the default branch, `<default>`, with `git symbolic-ref --short refs/remotes/origin/HEAD`.
When that fails, use `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`. With no
remote, use whichever of `main` and `master` exists. Never assume `main`.

An empty diff is a finding, not a silent pass. Say so and stop.

When the caller passes a worktree, run every command there, and give it to every reviewer to
read files and run commands in. When the caller passes verification commands, they go to the
Correctness reviewer to run.

When the caller names the axes it wants, run only those.

## 2. Find the spec

When the caller passes tickets, they are the spec. Do not widen the review to the spec they
came from, because other tickets of that spec belong to other changes.

Otherwise look for what this change was supposed to do: a path the user gave, a ticket or issue
referenced in the commit messages, or a file in the Specs, Tickets, or Scratch directory.
Read those from `docs/agents/dotclaude.md` if it exists; the defaults are `docs/specs/`,
`docs/tickets/`, and `.scratch/`. If there is none, say so and run two axes rather than
inventing one.

## 3. Dispatch

Read [AXES.md](AXES.md) and send one brief per axis, **three** unless the caller named fewer,
to the `reviewer` agent in a single message so they run concurrently. Each brief carries the
range, the untracked files when the range includes them, the repo's documented standards where
relevant, the spec path where one exists, and exactly one axis definition from `AXES.md`.

One axis per agent. An agent given two axes will let the louder one mask the quieter one,
which is the whole reason they are separate.

## 4. Report

One heading per axis that ran, in this order:

```markdown
## Correctness

<Findings, worst first. Each anchored to file:line with the hunk quoted.>

## Standards

<Findings. Each marked as a hard violation of a documented standard, or a judgement call.>

## Spec

<Findings, each quoting the spec line it comes from. Or: "No spec found; axis skipped.">
```

End with one line per axis: how many findings, and the worst one.

## Rules

- **Never merge or rerank across axes.** A change can follow every convention while
  implementing the wrong thing, or do exactly what was asked while being broken. Keeping the
  axes apart is what stops one masking another.
- **Do not pick an overall winner.** One verdict per axis.
- **Anchor every finding to `file:line`** and quote the hunk. An unanchored finding cannot be
  acted on.
- **A dropped axis is reported, not hidden.** If an agent fails or returns nothing, say which
  axis has no coverage. An axis the caller left out is not dropped.
- **Report, do not fix.** The person who owns the change chooses what to do about each
  finding. Where they ask for fixes, call the Skill tool with
  "oliverjwroberts-dotclaude:implement" afterwards.

Before writing the final report, call the Skill tool with
"oliverjwroberts-dotclaude:unslop".
