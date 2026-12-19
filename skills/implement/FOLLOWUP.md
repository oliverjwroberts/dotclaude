# Change an open pull request

Read this when the user asks for a change to a pull request that is already open, including
"fix those" after a review of it.

## What the request approves

When `raise-pr` opened the PR, the user's request approves pushing the change to that PR's
branch and updating its body. Do not ask again before the push. It approves nothing for any
other PR, and never a merge.

Ask before you push when any of these holds:

- The user could mean more than one open PR.
- Neither this conversation nor a `closed` line in a run's `log.md` shows that `raise-pr`
  opened the PR.
- The PR has auto-merge on, so a push could land it.
- The user asked to see the change first.

## Steps

1. Run `gh pr view <PR> --json state,autoMergeRequest,headRefName,baseRefName`. When the PR is
   not open, say so, build the change on a new branch from the PR's base, stop at the commit,
   and ask whether to raise a PR for it.
2. Run `git fetch`, then get onto the PR's branch. When the current checkout is on another
   branch, leave it alone. Create a worktree with
   `git worktree add <scratch>/worktrees/<branch> <branch>` and run the repo's install step in
   it. When the branch is behind `origin`, fast-forward it. When the two have diverged, stop
   and ask.
3. Note the head SHA. Build the change as section 3 of [SKILL.md](SKILL.md) says, and commit it.
4. Run the repo's full test command and the checks the PR body lists. When code changed, follow
   "Review the fixes" in section 4 of `SKILL.md` from the SHA you noted.
5. When a check fails, do not push. Report the failure.
6. Repeat step 1's command, because the PR may have merged while you worked. When it is still
   open, run `git push origin <branch>`. Never force a push. When the push is rejected, stop
   and report it.
7. Call the Skill tool with "oliverjwroberts-dotclaude:raise-pr" and the argument
   `update <branch>`. Pass it what changed, which checks ran, which findings were left for the
   user, and whether a second fix pass went unreviewed. When the change alters something the
   user can see, and you can run the app and take a screenshot, capture the view on the final
   commit first. Save it in the scratch directory of the user's checkout, and pass its path.
8. Run `gh pr list --base <branch>`. When PRs stack on this one, name them and ask once whether
   to merge the change up into them and push.
9. Remove any worktree you created in step 2.
10. Report as section 5 of `SKILL.md` says.
