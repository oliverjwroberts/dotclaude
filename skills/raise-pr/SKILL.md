---
name: raise-pr
description: Write a pull request's title and body in the repo's own PR convention, and open it ready for review when asked to raise it. Use when the user asks to raise, open, or create a PR, draft a PR description, fill in a PR template, or asks what to put in the pull request body.
argument-hint: "[open|update] [branch] [base]"
---

Write the title and body for a pull request covering the work on a branch. Open it only when
the mode below says to.

## Pick the mode

| Caller                                                               | Mode |
| :------------------------------------------------------------------- | :--- |
| The argument is `open`                                               | Open |
| The user typed `/raise-pr`, or asked in this message to raise, open, or create a PR | Open |
| The argument is `update`                                             | Update |
| Anything else, such as "write the PR description"                    | Text |

Decide from the argument and the current message only. An earlier run of `implement` in this
session does not make this call Open.

The branch is the one named in the argument, or the current branch when none is named. The
base is the second branch named, or the repo's default branch.

**Text mode never pushes and never runs `gh pr create`.** **Open mode opens the PR ready for
review, never as a draft.** It never requests reviewers beyond what the repo assigns on its
own, and never merges. Merging stays the user's call. **Update mode edits the body of a PR that
is already open, and never pushes.** For Update mode, skip to section 5.

## 1. Discover the convention

Do this before writing anything. The repo's own convention always wins.

| Look at | For |
| :-- | :-- |
| `.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE/` | The template to fill in. This one is binding |
| `CONTRIBUTING.md` | A stated rule about what a PR must say |
| `gh pr list --state merged --limit 20 --json title,body` | The shape actually in use |
| `git log -n 30 --format=%s` | The title convention, usually the commit convention |

Fill a template heading for heading. Do not add headings of your own to it, and do not delete
a heading you have nothing to say under; write "None" and move on. The one exception is a
"For you to decide" section, added after the template's last heading when `implement` passes
choices left for the user.

Say which convention you found and what you inferred it from.

## 2. Read the change

Find the default branch, `<default>`, with `git symbolic-ref --short refs/remotes/origin/HEAD`.
When that fails, use `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`. With no
remote, use whichever of `main` and `master` exists. Never assume `main`.

Then read `git log <base>..<branch>` and `git diff <base>...<branch> --stat`. When the log is
empty, there is nothing to raise. Say so and stop.

Where the commits or the branch name point at a spec, a ticket, an ADR, or an issue, read it.
Cite it by path or URL. Do not restate it; a restated copy goes stale the moment the original
changes.

When `implement` called you, take the run's result from it: which tickets merged, which are
blocked, which review findings became tickets, which choices were left for the
user, what was left out of scope, which checks ran, whether a second fix pass went unreviewed,
the path of each screenshot, and the PR this one stacks on. A stacked PR's body opens with
"Stacked on #N. Merge that first." and links it.

## 3. Write the body

With no template, read [LAYOUT.md](LAYOUT.md) and follow it. It holds the default layout and
the rules for each section.

Link the work, whatever the layout:

- When `docs/agents/dotclaude.md` says `Tracker: github`, write `Closes #N` for each ticket
  that merged and `Refs #N` for each ticket that did not. Write `Closes #N` for the spec only
  when every one of its tickets merged in this PR. When the spec spans several PRs, write
  `Refs #N` for it.
- Otherwise link the spec and tickets by path. Nothing closes automatically.

**Keep the body to 300 words**, code blocks included, with or without a template. It is a
briefing, and the diff and the commit messages hold the detail. Describe the change as it
stands now, for a reader who never saw the run. Leave out:

- How the work got here: review rounds, earlier versions, bugs fixed before the PR opened, and
  which commit fixed what.
- Decisions the user has already settled, and names or behaviour the diff shows.
- Sections that neither the layout nor the template has.

Write the draft to a file and check its length with `wc -w`. Over 300, cut the least useful detail and count again.
Never cut a check that failed or did not run, a one-way door, or a choice left for the user. Go
over the limit only when those alone do not fit.

Before drafting, call the Skill tool with "oliverjwroberts-dotclaude:technical-writing". When
the draft is done, call the Skill tool with "oliverjwroberts-dotclaude:unslop".

## 4. Hand it back

In Text mode, show the title and the body in one fenced block, ready to paste. List the path of
each screenshot below it. Say plainly that nothing has been pushed and no pull request has been
opened.

In Open mode:

1. Check that `git remote get-url origin` points at GitHub and that `gh auth status`
   succeeds. If either fails, fall back to Text mode and say which check failed.
2. Run `gh pr view <branch> --json url,state`. If an open PR already exists for the branch,
   do not create another and do not edit it. Show the text and the existing URL. Only Update
   mode changes an existing PR.
3. Write the body to a file in the scratch directory, `.scratch/` unless
   `docs/agents/dotclaude.md` names another.
4. Run `git push -u origin <branch>`, then
   `gh pr create --base <base> --head <branch> --title "<title>" --body-file <file>`.
5. When `gh pr create` fails, do not retry it. Say that the branch is pushed and no PR
   exists, quote the error, and show the text.
6. Add the screenshots, as section 6 says.
7. Show the PR URL, and say that no human has reviewed it yet.

## 5. Update an open PR

1. Run `gh pr view <branch> --json number,url,state,body`. When the PR is not open, say so and
   stop.
2. Edit the body it returned so that it describes the whole PR as it stands now. Replace what
   the new commits made untrue, and the evidence with the checks the caller passed. Remove each
   "For you to decide" item the user has settled. Remove an "after" screenshot the new commits
   made untrue, and keep the "before". Never append an account of the update. Keep text someone
   else added. The 300-word limit in section 3 applies to the result.
3. Call the Skill tool with "oliverjwroberts-dotclaude:unslop" for the text you changed.
4. Write the body to a file in the scratch directory, then run
   `gh pr edit <number> --body-file <file>`. Add `--title` only when the title no longer
   describes the change.
5. Add the screenshots, as section 6 says.
6. Show the PR URL and say what you changed in the body.

## 6. Add screenshots

Do this only when the caller passed screenshots, or this session took them, of a change the PR
makes. Add them after the PR exists, so that a failed upload cannot stop it from opening.

**Never upload a screenshot that shows a secret or a real person's data.** An upload cannot be
undone. Look at each image before you upload it.

1. Copy the body file to a second file. In the copy, reference each image by its absolute path,
   `![<what it shows>](<path>)`, where the layout or the template shows evidence. When a
   template has no place for evidence, skip this section and give the user the paths.
2. Run `gh pr edit <number> --body-file <second file> --attach <path>`, with one `--attach` per
   image. `gh` uploads each image and replaces its path in the body with the URL.
3. When that command fails, run `gh pr edit <number> --body-file <first file>`, because a
   partial failure leaves a local path in the PR. Quote the error, and give the user the paths.

Never commit an image to the repo to show it in a PR.
