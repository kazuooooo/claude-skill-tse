# claude-skill-tse

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill for Technical Support Engineers. Investigate user bug reports, identify root causes, and generate investigation reports with customer response drafts.

## Features

- **Interactive setup** — Guided credential setup with selection UI for logs, database, and error tracking tools
- **READ-ONLY by design** — All access is strictly read-only to ensure safety
- **Structured investigation** — Follows a systematic flow: logs → data → source code
- **Report generation** — Produces internal investigation reports and customer response drafts
- **Credential management** — Stores credentials locally in Claude Code memory (`~/.claude/`), never sent externally

## Supported Tools

| Category | Tools |
|----------|-------|
| Logs | Google Cloud Logging, AWS CloudWatch, Datadog, and more |
| Database | PostgreSQL, MySQL, BigQuery, and more |
| Error Tracking | Sentry, Datadog, and more |

## Installation

### As a global skill (available in all projects)

```bash
mkdir -p ~/.claude/skills/tse
curl -o ~/.claude/skills/tse/SKILL.md \
  https://raw.githubusercontent.com/kazuooooo/claude-skill-tse/main/skills/tse/SKILL.md
```

### As a project skill (available to project members)

```bash
mkdir -p .claude/skills/tse
curl -o .claude/skills/tse/SKILL.md \
  https://raw.githubusercontent.com/kazuooooo/claude-skill-tse/main/skills/tse/SKILL.md
git add .claude/skills/tse/SKILL.md
git commit -m "Add TSE skill for Claude Code"
```

## Usage

In Claude Code, use phrases like:

- "investigate this bug"
- "user reported an error"
- "look into this issue"
- "debug this problem"

On first use, the skill will guide you through setting up credentials for your log, database, and error tracking tools.

## License

MIT
