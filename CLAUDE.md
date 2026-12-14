# Working in this repo

This repo is a Claude Code plugin marketplace containing one plugin,
`oliverjwroberts-dotclaude`. It ships skills (`skills/`) and subagents (`agents/`).
Everything here is markdown; there is no build step and no test suite.

When you create or edit a `SKILL.md` or a file under `agents/`, call the Skill tool with
`oliverjwroberts-dotclaude:authoring-skill` and follow it. That skill owns the writing rules:
body length, descriptions, the invocation axis, how one skill calls another, and how to write
`CLAUDE.md` itself. They are not repeated here.

## Rules every skill holds to

- **Zero setup.** No skill may hard-require `docs/agents/dotclaude.md`.
  Read it if present, fall back to the documented defaults if not.
- **Stack-agnostic.** Never hardcode `pytest`, `go test`, `pnpm`, or any other toolchain.
  Discover the repo's commands from its own files.
- **The skill is canonical.** Discipline lives in a `SKILL.md`. An agent file holds only what
  a skill cannot set: identity, tool grant, model pin, and report format. Two copies of a rule
  drift, and the skill is the one that gets maintained.
- **Reuse `/run` and `/verify`.** Claude Code ships both. `/run` is model-invoked, so a skill
  calls it through the Skill tool; `/verify` is user-invoked, so a skill tells the human to run
  it. Reviewing is deliberately not reused. `review-code` owns the whole review path, which is
  why the Standards and Spec axes exist alongside Correctness.

## Working on the plugin

Install from the local checkout so edits are testable before pushing:

```
/plugin marketplace add ./
/plugin install oliverjwroberts-dotclaude@oliverjwroberts-dotclaude
```

This replaces any registration of the same marketplace from the GitHub source rather than
sitting alongside it. Both take the name `oliverjwroberts-dotclaude` from
`.claude-plugin/marketplace.json`, and the last one added wins. Re-add the GitHub source to
switch back.

`SKILL.md` edits apply live. Changes under `agents/` need `/reload-plugins`, and a new skill
directory is safest with a restart. Check the manifests with `claude plugin validate .`.

## Conventions

- `.scratch/` is transient and gitignored. `docs/` is durable and committed. Tickets and
  specs go under `docs/`. A fan-out's worktrees, worker reports, frame, and log go under `.scratch/`.
- The artifact defaults live in `skills/setup/SKILL.md`, which is the one place they are
  configurable.
- Subagents live in `agents/` and pin their own `model` and `effort`.
- Send the design of a new skill, or of a change to how a skill dispatches, merges, or resumes
  work, to the `critic` agent before writing the files.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org):
  `type(scope): subject`, imperative mood, under 72 characters.
