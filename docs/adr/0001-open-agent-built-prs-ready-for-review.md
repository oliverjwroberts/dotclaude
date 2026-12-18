# 0001. Open agent-built pull requests ready for review

Date: 2026-12-13

## Context

`implement` ends every run that started from a spec or a ticket by calling `raise-pr`, which
pushes the branch and opens a pull request. These runs often happen unattended, so no human
has read the diff when the PR appears. Before it opens, the run has already been reviewed by
`review-code` and its findings have been fixed ([0003](0003-fix-every-review-finding-except-choices-that-belong-to-the-user.md)).

## Decision

`raise-pr` opens every pull request ready for review, with `gh pr create` and no `--draft`.

## Alternatives

- **Open it as a draft, and let the user mark it ready.** We did this, and dropped it because
  the draft step added a manual action to every PR without adding a check. The agent review
  and the fix pass have already run by the time the PR opens. pstack and Matt Pocock's
  `implement-spec` both open ready.
- **Stop at the text and let the user open the PR**, as `draft-pr` did. Rejected because the
  user wants to come back to a PR ready for review. A block of text in a finished session
  does not meet that.

## Consequences

- CODEOWNERS and any review-request rules fire as soon as the PR opens, before the user has
  read it.
- Auto-merge rules in a repo can start on an agent-built PR. A repo that auto-merges on green
  CI needs a required human approval to keep a person in the loop.
- CI that runs only on ready PRs gives a signal straight away.
