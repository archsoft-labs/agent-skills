# Agent Skills

A community collection of **agents**, **skills** and **commands** for AI coding
agents (Claude Code and compatible tools).

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Structure

```text
.
├── agents/      # Subagents (task specialisation)
├── commands/    # Reusable slash commands
├── skills/      # Skills in the agentskills.io format
└── LICENSE
```

## Contents

### Skills

| Skill | Description |
|---|---|
| [python-venv-setup](skills/python-venv-setup/SKILL.md) | Creates a `.venv` at the project root and installs packages from `requirements.txt`. |
| [translating-content](skills/translating-content/SKILL.md) | Translates content (HTML, Markdown, plain text, JSON...) into any language while preserving structure and formatting. |

### Commands

| Command | Description |
|---|---|
| [git/squash-history](commands/git/squash-history.md) | Rewrites the entire repository history into a single commit and force pushes. ⚠️ Destructive. |

### Agents

_Empty for now — contributions welcome._

## Installation

Copy or symlink the desired item into your agent's corresponding directory
(`~/.claude/skills`, `~/.claude/commands`, etc.):

```bash
cp -R skills/<skill-name> ~/.claude/skills/<skill-name>
cp commands/<command>.md ~/.claude/commands/<command>.md
```

## Contributing

Contributions are welcome from the community.

1. Follow the existing conventions (`SKILL.md` with `name` + `description`
   frontmatter; commands with `description` + `allowed-tools`).
2. Validate skills with `npx --yes skills-ref validate ./skills/<skill-name>`.
3. Open a pull request with examples and expected behaviour.

## License

[MIT](LICENSE)
