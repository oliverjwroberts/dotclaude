# 0003. Fix every review finding before the PR opens, except choices that belong to the user

Date: 2026-12-18

## Context

At the end of a run, `implement` calls `review-code` on the combined change. The question is
what happens to the findings when the user may not be in the session.

The reviewer reports every finding it can anchor, because current models follow a length or
severity limit literally and report less. The Standards axis labels each finding as a hard
violation of a documented standard or as a judgement call.

A retro over five fan-out runs in one project gave two facts. On 13 PRs the user asked for the
unfixed judgement calls to be fixed, which cost a second pass each time. One fix pass added a
bug that stopped the app loading data on older iPhones, and no step of the run reviewed it.

## Decision

One implementer fixes every finding before `raise-pr` runs, judgement calls included. Two kinds
are left out. A judgement call stays with the user when its fix would change what someone using
the software sees or does, change an interface that existed before the branch or that an
unmerged ticket names, or go against the ticket. The PR lists those under "For you to decide".
A finding too large for the fix pass becomes a ticket, linked under "Not in this PR".

One Correctness reviewer then checks the fix commits. What it finds gets one more fix pass, and
the PR says that nothing reviewed that second pass.

## Alternatives

- **Leave every Standards judgement call for the user.** We did this, to keep style calls out
  of a PR nobody watched being built. We dropped it because the user had them fixed on nearly
  every PR.
- **Show the findings and fix only the approved ones.** Rejected because it stalls an
  unattended run before the PR opens, and the user approved nearly all of them.
- **Open the PR with the findings listed and fix nothing**, the stance of pstack's
  `interrogate`. Rejected because it leaves the user a round of fixes they would have approved
  anyway.
- **Review the fixes on all three axes, or until a review finds nothing.** Rejected because of
  the cost. The harm seen so far was a correctness bug, and a loop has no fixed end.

## Consequences

- An unattended run still reaches an open PR without waiting on the user.
- False positives get fixed along with real findings. The user reviews the fix commit in the PR
  rather than the finding.
- PRs carry more refactoring commits, so two PRs from one starting branch are likelier to
  conflict.
- Each PR costs at least one more Opus review.
- The session decides which judgement calls belong to the user, before anyone has written the
  fix. A wrong call puts an unwanted change in the PR, or asks a question nobody needed.
- "Too large" is the session's judgment. A wrong call leaves a big change in the PR, or files a
  ticket for something that fit.
