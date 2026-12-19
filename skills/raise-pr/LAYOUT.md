# The default PR layout

Use this when the repo has no PR template. Drop any section with nothing in it rather than
padding it. Every bullet is one sentence, two at most. The whole body fits in 300 words.

````markdown
## Summary

<one or two sentences, then one small visual or up to four bullets>

## Evidence

- **Before:** <failing test, output, or screenshot>
  **After:** <passing test, output, or screenshot>
- **Passed:** <every check that passed, on one line>
- **Failed or not run:** <each such check, and why>

## Merge danger

**Door:** <one-way or two-way>. <one sentence: how reverting undoes it, or why it cannot>

**Blast radius:** <one word>. <one sentence: what it can break, and what that rests on>

## Not in this PR

- <blocked ticket, filed ticket, or deliberate omission, each with its link>

## For you to decide

- <`file:line`: a choice the review left for you, the change it suggests, and what it affects>

<Closes #N, Refs #N, or links to the spec and tickets>
````

The title follows the repo's commit convention: imperative, under 72 characters, saying what
changes.

## Summary

Skip the preamble. Pick the one view that makes the key point clear, and place it next to the
sentence it supports. Keep only the calls, files, and boundaries the reviewer needs.

| The change is mostly | Show it as |
| :-- | :-- |
| Logic or an algorithm | Pseudocode |
| Runtime control flow | A call tree |
| UI structure | A component tree, with the state and module boundaries that matter |
| File responsibility or a broad refactor | A shallow file tree with a comment per entry |
| Interaction between components | A Mermaid sequence diagram |
| States and the moves between them | A Mermaid state diagram |
| A data model or schema | A Mermaid entity-relationship diagram of the changed tables and columns only |
| A change to a shape that already exists | A `diff` block of that shape: the tree, the call stack, or the control flow |

A diff-sketch of a call tree looks like this:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
```

Show the whole block only when most of it is new or when the reviewer needs the exact target
shape. Use one visual, of about 12 lines at most. It replaces the prose that would say the same
thing. Use the vocabulary in `CONTEXT.md` if the repo has one.

## Evidence

Show that the change works, as a before and an after. Give the one or two results that prove
it, not a list of every test. A check passes or it does not, so leave out test counts, SHAs,
and reruns.

- Screenshots are the strongest evidence for a visual change. Put the before and the after side
  by side in a two-column table. With only an after, show that.
- Otherwise use execution: the test that failed and now passes, named or sketched in
  pseudocode, or the command and its output.
- When a second fix pass went unreviewed, say so under "Failed or not run".
- Say plainly what you did not run. Where `/verify` was not run, say so. Never claim a check
  you did not run.

## Merge danger

A two-way door can be undone by reverting the PR, with nothing lost. A one-way door cannot,
because it is a destructive action or a decision that is hard to reverse, such as a data
migration, a deleted public API, or a sent message. The body says which, in plain words, so a
reviewer who has not met the term still knows what it means.

The blast radius is everything the change can break: consumers of an API, layout, mobile
views, other services, data. Consider them all, then name the one that matters.

Each claim says what it rests on. In order of strength:

1. You said so. This is worthless on its own.
2. You pointed at the line that makes it true.
3. You showed that the bad case cannot happen.
4. You ran it.

Name the one fact the claim depends on, and prove it in the same sentence. A blast-radius
claim that only sounds right is worthless.

## Not in this PR

List what a reviewer might otherwise report as a miss, one line each:

- Tickets that ended `BLOCKED`, with the reason.
- Review findings too large to fix in this PR, linked to the ticket that now holds each one.
- Anything found and deliberately left alone.

## For you to decide

List every choice the run left for the user, worst first, one bullet each, anchored to
`file:line` with the change it suggests. Say what that change would affect: behaviour, an
interface, or the ticket. Check each anchor against the branch as it now stands, because the fix
pass may have moved the line. Leave the section out when there are none.
