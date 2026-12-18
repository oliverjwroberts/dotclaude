# dotclaude

My Claude Code skills and subagents, packaged as a plugin. The repo is public so I can install
it from any machine. It is built for me, but you are welcome to it.

Each skill does one job. Settle a decision, map a domain, write a spec, split it, build it,
review it. You chain them yourself.

## What you reach for, when

### Building a feature

```
/settle  →  /write-spec  →  /split-tickets  →  /implement
```

`/settle` interviews you in rounds until every branch of the decision is resolved. It is
optional, and it is the step I skip when I am in a hurry. That is the wrong instinct. Skipping
it means the spec records an idea that was never stress-tested, so use it whenever the request
has more than one reasonable reading.

`/write-spec` turns the conversation into a spec without interviewing you again.
`/split-tickets` cuts that spec into bounded tickets and the dependency graph between them.
`/implement` builds one ticket, a batch, or the whole spec on a branch. When the work is wide,
it groups the tickets into PRs, gives each ticket its own worktree and subagent, and merges
each finished ticket onto its PR's integration branch. A large ticket gets a PR of its own,
small tickets touching the same code share one, and a PR that needs another PR's code stacks
on it. It ends by calling the rest of the chain itself, once per PR. `/review-code` runs three parallel
axes over the diff. Every finding gets fixed, and one more reviewer checks the fixes. The PR
lists for you to decide only the Standards judgement calls that would change behaviour, change
an existing interface, or go against the ticket. `/commit` discovers the repo's commit
convention and splits the work into messages. `/raise-pr` pushes the branch and opens the PR
ready for review, so the run ends with something to review. The review runs the spec's
verification commands as well as reading the diff.

For a small change, collapse the middle: `/settle` then `/implement`. `/write-spec` and
`/split-tickets` earn their place once the work outlives one session or gets handed to someone
else.

### Fixing a bug

```
/diagnose  →  /implement (or a direct fix)  →  /review-code  →  /commit  →  /raise-pr
```

`/diagnose` gets to a red feedback loop first, then the root cause, then the smallest fix at
the cause. It stops at a proven cause. If the fix is bigger than the diagnosis or touches
several places, hand it to `/implement`; otherwise fix it in place and review.

`/commit` never pushes. `/raise-pr` pushes and opens a PR only when you ask it to raise one,
or when `/implement` finishes work that came from a spec or a ticket. Asked only for a
description, it returns the text. A fix that `/diagnose` hands to `/implement` stops at the
commit, unless the branch has an open PR. When you ask for a change to a PR that `/raise-pr`
opened, `/implement` pushes it to that PR and updates the description once the checks pass.
Merging the PR stays yours.

After a long search, run `/retro`. It reads the session for the moments that cost time and
proposes what would have prevented each: a check, a test, or a line of prose only when
nothing can enforce it. A structure change becomes a ticket. It applies only the fixes you
accept, and only in the current repo.

### Leaving it running

A fan-out runs unattended once you approve its frame, but only if nothing stops to ask you.
Run it in a permission mode that allows `git`, `gh`, and the repo's install and test
commands, such as auto mode or an allowlist in `.claude/settings.json`. In a run nobody is
watching, `/implement` skips its request for `/verify`, and the PR says so.

A fan-out records its approved frame and an append-only log in `<scratch>/implement/<run>/`,
and works out where it stands from that log and from git, never from memory. A todo item
points it back at the run after a compaction. After a restart, run `/implement` on the same
spec and it picks the run up.

### Landing in an unfamiliar repo

```
/map-domain  →  CONTEXT.md
```

`/map-domain` harvests the vocabulary actually in the code, finds the collisions, and writes
`CONTEXT.md`. Run it when you land in a repo whose terms you do not trust yet. Where a naming
collision turns out to be a real decision rather than an accident, `/record-decision` catches
it.

### Recording a decision

```
/settle  →  /record-decision
```

`/record-decision` writes one ADR for one contested decision, including the alternative that
lost. `/settle` calls it itself when a branch was genuinely contested. That moment, right as
the frontier empties, is the only time the losing option is still cheap to write down.

## Skills

Skills are namespaced `/oliverjwroberts-dotclaude:<name>`, but the bare name works too unless
something else has claimed it, so in practice you type `/settle`.

### The blocks

Model-invoked. You can type them, another skill can call them, or the model reaches for one
when a task fits.

| Skill              | Does                                          |
| :----------------- | :-------------------------------------------- |
| `/settle`          | Interviews you until the decision is resolved |
| `/map-domain`      | Writes `CONTEXT.md` from the code's own terms |
| `/record-decision` | One ADR for one contested decision            |
| `/write-spec`      | Synthesises a spec from this conversation     |
| `/split-tickets`   | Cuts a spec into bounded tickets              |
| `/implement`       | Builds a ticket, a batch, or a whole spec     |
| `/diagnose`        | Root cause, then the smallest fix at it       |
| `/review-code`     | Three parallel axes over a diff               |
| `/commit`          | Splits the work and writes the messages       |
| `/raise-pr`        | The PR title and body, opened for review      |

### The writing standards

Most of the blocks above call these; you rarely invoke them yourself. `/authoring-skill` is not
invoked at all. It carries `paths:` frontmatter, so it fires on its own whenever a `SKILL.md`
is edited.

| Skill                | Does                                             |
| :------------------- | :----------------------------------------------- |
| `/technical-writing` | Diátaxis modes plus sentence-level rules         |
| `/unslop`            | Cuts AI tells from prose                         |
| `/authoring-skill`   | House rules for skills, agents, and `CLAUDE.md`  |

### User-invoked

The model never fires these; you type them.

| Skill            | Does                                          |
| :--------------- | :-------------------------------------------- |
| `/setup`         | Sets a repo's artifact locations and tracker  |
| `/retro`         | Turns a session's friction into a fix         |

Anything user-invoked cannot be called by another skill, which is why the list is short.

## Subagents

Addressable directly as `@agent-<name>`, or dispatched by the skills.

| Agent         | Model / effort | Role                                                                        |
| :------------ | :------------- | :-------------------------------------------------------------------------- |
| `implementer` | opus / high    | Builds one ticket. Reports scope it deliberately left alone.                |
| `reviewer`    | opus / high    | Reviews one axis of a diff. Dispatched once per axis. Read-only.            |
| `scout`       | haiku / medium | Read-only locator. Returns `file:line` and a conclusion, never a file dump. |
| `critic`      | fable / high   | Attacks a plan for assumptions and failure modes. Proposes no fixes.        |

The discipline lives in the skills, not in these files. An agent definition holds only what a
skill cannot set: identity, tool grant, model and effort pins, and report format.

These files are the only source of truth for model and effort. No skill and no config file
overrides them. A fan-out uses another model only when you name one. Change a pin by editing
the agent here, or set effort for one session with `/effort`. The orchestrating session's model is not set by this plugin at all. Switch it with
`/model`.

`reviewer` is dispatched once per axis, so a single `/review-code` run costs three Opus
reviews, not one. `/implement` adds a fourth to check the fixes. It runs at high rather than
xhigh because Opus 5.5 already thinks more per turn than Opus 5 did at the same level, and Anthropic reserves xhigh for gains you have
measured. Cost is per completed task rather than per request, which is why `implementer` is
pinned to opus rather than something cheaper. A worker that needs three attempts is not cheap.

`critic` runs on Fable, the most capable model and twice Opus's price per token. It runs once
per `/settle`, so the price matters least there, and a different model from the one that
wrote the plan is a check in itself.

Every agent pins `effort`, because a subagent on a different model from the session does not
inherit the session's level. On Bedrock, Vertex, and Foundry, the `haiku` alias still
resolves to Haiku 4.5, which rejects `effort`. Claude Code warns and retries `scout` without
it, so nothing breaks, but each dispatch pays for an extra round-trip.

## Where things land

Defaults, all overridable with `/setup`:

| Setting | Default              |
| :------ | :------------------- |
| Context | `CONTEXT.md` at root |
| ADRs    | `docs/adr/`          |
| Specs   | `docs/specs/`        |
| Tickets | `docs/tickets/`      |
| Scratch | `.scratch/`          |
| Docs    | `docs/`              |

A fan-out puts its worktrees in `<scratch>/worktrees/<run>/`, and its frame, log, and
subagent reports in `<scratch>/implement/<run>/`.

`docs/` is committed, `.scratch/` is transient and gitignored. A ticket is committed because an
agent on another machine has to read it. A worktree, a worker's report, or a run's state is not,
because only the machine that ran it needs it.

Skills are stack-agnostic. They discover build and test commands from the repo rather than
assuming a toolchain.

## Install

```
/plugin marketplace add oliverjwroberts/dotclaude
/plugin install oliverjwroberts-dotclaude@oliverjwroberts-dotclaude
```

To load it in every session, in `~/.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "oliverjwroberts-dotclaude": {
      "source": { "source": "github", "repo": "oliverjwroberts/dotclaude" }
    }
  },
  "enabledPlugins": {
    "oliverjwroberts-dotclaude@oliverjwroberts-dotclaude": true
  }
}
```

Working on the plugin itself is in `CLAUDE.md`. Be aware that installing from a local checkout
replaces this registration rather than sitting alongside it.

## Inspired by

[mattpocock/skills](https://github.com/mattpocock/skills),
[pstack](https://github.com/cursor/plugins/tree/main/pstack),
[humanlayer/skills](https://github.com/humanlayer/skills), and
[ai-protocol](https://github.com/dnlbox/ai-protocol). Nothing here depends on those being
installed.
