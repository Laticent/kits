# Feybon — Claude Code plugin

Adds a `feybon-decks` skill that teaches Claude Code to author Feybon decks.
The skill costs about 100 tokens of context until a deck is actually being
written, which is the reason to install this rather than paste the catalog into
`CLAUDE.md`.

## Install

Copy `skills/feybon-decks/` — the `SKILL.md` and its `references/` — into your
project's `.claude/skills/`, or into `~/.claude/skills/` to have it everywhere.

```sh
cp -r skills/feybon-decks ~/.claude/skills/
```

`.claude-plugin/` here is this folder's own manifest pair. `/plugin marketplace add`
cannot read it where it publishes, under a branch folder, so the copy above is the
route that works today.
