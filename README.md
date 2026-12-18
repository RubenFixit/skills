# skills

Agent skills by RubenFixit. Each skill is a folder under `skills/` with a `SKILL.md` that follows the [Agent Skills](https://agentskills.io) format, so it works with Claude Code, Codex, GitHub Copilot, Cursor, and other agents that read `SKILL.md` skills.

## Skills

| Skill | Description |
|---|---|
| [cosmos-v4](skills/cosmos-v4/SKILL.md) | Conventions and pitfalls for Ball Aerospace COSMOS v4 Ruby scripts, Script Runner, Test Runner, and command and telemetry definitions. |
| [markdown-line-wrapping](skills/markdown-line-wrapping/SKILL.md) | Stops hard-wrap behavior in Markdown files, keeping each paragraph and list item on one source line. |

## Install

### skills CLI (any agent)

```
npx skills add rubenfixit/skills
```

Add `-g` to install for all projects instead of the current one, or `-s <skill-name>` to pick a single skill.

### skillshare

```
skillshare install github.com/RubenFixit/skills -s markdown-line-wrapping
skillshare sync
```

### Claude Code plugin marketplace

```
/plugin marketplace add RubenFixit/skills
/plugin install markdown-line-wrapping@rubenfixit-skills
```

### Manual

Copy a skill folder from `skills/` into your agent's skills directory, such as `~/.claude/skills/` for Claude Code or `~/.agents/skills/` for Codex and Copilot.

## License

[MIT](LICENSE)
