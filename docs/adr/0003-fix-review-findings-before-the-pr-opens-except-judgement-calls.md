# 0003. Fix review findings before the PR opens, except Standards judgement calls

Date: 2026-12-14

## Context

At the end of a run, `implement` calls `review-code` on the combined change. The question is
what happens to the findings when the user may not be in the session. pstack's `interrogate`
says "Do NOT auto-apply changes." In practice the user asked for every finding to be fixed in
nearly every run, and filed the occasional large one as a ticket.

Current models follow a reviewer's length or severity limit literally and report less.
Anthropic's model migration notes for Opus 4.7 and later say to have a review report every
finding and to filter in a separate step. The
reviewer now reports every finding it can anchor. The Standards axis labels each one as a
hard violation of a documented standard or as a judgement call, which covers its baseline of
code smells unless the repo documents the same rule.

## Decision

One implementer fixes every Correctness and Spec finding, and every Standards hard violation,
before `raise-pr` runs. Standards judgement calls are not fixed. The PR body lists them under
"For you to decide", each anchored to `file:line`. A finding too large for the fix pass
becomes a ticket, linked under "Not in this PR".

## Alternatives

- **Fix every finding.** We did this while the reviewer's report had a 400-word limit, which
  kept minor findings out. With every finding reported, it would turn each style judgement
  into a commit in a PR nobody watched being built.
- **Show the findings and fix only the approved ones.** Rejected because it stalls an
  unattended run before the PR opens, and the user approved nearly all of them.
- **Open the PR with the findings listed and fix nothing**, the `interrogate` stance.
  Rejected because it leaves the user a round of fixes they would have approved anyway.

## Consequences

- An unattended run still reaches an open PR without waiting on the user.
- False positives on the Correctness and Spec axes get fixed along with real findings. The
  user reviews the fix commit in the PR rather than the finding.
- Style calls reach a human as suggestions instead of landing in the diff.
- "Hard violation" depends on the repo documenting its standards. A repo with no documented
  standards gets no Standards fixes at all.
- "Too large" is the implementer's judgment. A wrong call leaves a big change in the PR, or
  files a ticket for something that fit.
