# gh-cli-skill

A GitHub CLI skill for AI coding agents — replaces the GitHub MCP server with lightweight `gh` CLI commands.

## Why?

The GitHub MCP server (`gh mcp`) injects **41 tool descriptions** into every conversation, consuming ~8,000 tokens even when you don't use GitHub at all.

This skill replaces it with a single SKILL.md that:
- Loads **~50 tokens** in the skill index (just a one-line description)
- Only loads the full reference (~1,000 tokens) **when triggered**
- Covers all the same operations via `gh` CLI commands

## Installation

### Using npx skills CLI

```bash
npx skills add logicrw/gh-cli-skill --skill gh-cli --global
```

### Manual installation

Copy to your agent's skills directory:

```bash
# Claude Code
cp -r gh-cli ~/.claude/skills/

# Gemini CLI / Antigravity
cp -r gh-cli ~/.gemini/skills/

# Codex
cp -r gh-cli ~/.codex/skills/

# Every Code
cp -r gh-cli ~/.code/skills/
```

Then remove the GitHub MCP server from your config to stop the 41-tool injection.

## Prerequisites

- [GitHub CLI](https://cli.github.com/) (`gh`) installed and authenticated
- Run `gh auth status` to verify

## What's covered?

| Category | Operations |
|---|---|
| **Pull Requests** | list, view, create, merge, review, diff, checks, update-branch |
| **Issues** | list, view, create, comment, close, edit, search |
| **Repository** | view, files, branches, fork, create |
| **Search** | code, repos, issues, PRs |
| **Commits** | list, view, diff |
| **Releases** | list, view, create, tags |
| **API** | direct `gh api` for anything else |

## Token savings

| | GitHub MCP | gh-cli skill |
|---|---|---|
| Always loaded | ~8,000 tokens (41 tools) | ~50 tokens (1 line) |
| When using GitHub | 0 extra | ~1,000 tokens (SKILL.md) |
| **Net savings** | — | **~7,000 tokens/conversation** |

## License

MIT
