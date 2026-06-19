# dogan-agentic-skills

A personal, growing archive of [Agent Skills](https://docs.anthropic.com/en/docs/claude-code/skills)
I use for agentic coding with Claude Code (and any `SKILL.md`-compatible agent).

Each skill is a small, portable convention — the kind of thing you'd otherwise
re-explain to the agent in every project. They're written to be **general across
projects**: the structure is fixed, and any project-specific vocabulary (commit
scopes, branch names) is meant to be adapted per repo.

## Skills

| Skill | What it does |
|-------|--------------|
| [`commit-style`](skills/commit-style/SKILL.md) | Conventional-Commit subject lines with scope tags, required commit bodies, explicit staging discipline, the no-AI-authorship rule, and PR-vs-direct-commit guidance. |

_More on the way (plan-tracking next)._

## Layout

```
.claude-plugin/
  marketplace.json      # makes this repo installable as a Claude Code plugin
skills/
  <skill-name>/
    SKILL.md            # one skill = one folder with a SKILL.md
README.md
LICENSE
```

Each `SKILL.md` has YAML frontmatter (`name`, `description`) followed by the
guidance body. The `description` is what the agent reads to decide when the skill
applies, so it leads with the trigger condition.

## Install

Add this repo as a marketplace, then install the plugin:

```
/plugin marketplace add ogutdgn/dogan-agentic-skills
/plugin install dogan-skills@dogan-agentic-skills
```

Or drop an individual skill folder into your project's `.claude/skills/` (or
`~/.claude/skills/` for global use).

## License

[MIT](LICENSE)
