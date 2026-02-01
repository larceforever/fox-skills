# Claude Code Settings

Settings can be configured in `settings.json` files at different scopes.

## Configuration Scopes (Priority Order)

| Scope | Location | Shared? |
|-------|----------|---------|
| Managed | System-level | Yes (by IT) |
| CLI args | Command line | No (session only) |
| Local | `.claude/settings.local.json` | No (gitignored) |
| Project | `.claude/settings.json` | Yes (git) |
| User | `~/.claude/settings.json` | No |

## settings.json Structure

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(git commit *)"
    ],
    "deny": [
      "Bash(curl *)",
      "Read(./.env)"
    ],
    "defaultMode": "acceptEdits"
  },
  "env": {
    "NODE_ENV": "development"
  },
  "model": "claude-sonnet-4-5-20250929",
  "hooks": {
    "PreToolUse": [...]
  }
}
```

## Permission Rules

### Allow Rules
```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(git diff *)",
      "Read(./src/**)"
    ]
  }
}
```

### Deny Rules
```json
{
  "permissions": {
    "deny": [
      "WebFetch",
      "Bash(curl *)",
      "Read(./.env)",
      "Read(./secrets/**)"
    ]
  }
}
```

### Rule Syntax

| Pattern | Matches |
|---------|---------|
| `Bash` | All Bash commands |
| `Bash(npm run *)` | Commands starting with "npm run" |
| `Read(./.env)` | Specific file |
| `Read(./secrets/**)` | Directory recursively |
| `WebFetch(domain:example.com)` | Specific domain |

## Key Settings

| Key | Description |
|-----|-------------|
| `model` | Default model to use |
| `permissions.allow` | Auto-approve these tools |
| `permissions.deny` | Block these tools |
| `permissions.defaultMode` | Default permission mode |
| `env` | Environment variables |
| `hooks` | Lifecycle hooks |
| `cleanupPeriodDays` | Session retention (default: 30) |
| `language` | Preferred response language |

## Environment Variables

Set in `settings.json`:
```json
{
  "env": {
    "CLAUDE_CODE_ENABLE_TELEMETRY": "1",
    "NODE_ENV": "development"
  }
}
```

Or via shell:
```bash
export MAX_THINKING_TOKENS=10000
claude
```

## Hooks

Configure lifecycle hooks:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "./validate.sh" }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "./lint.sh" }
        ]
      }
    ]
  }
}
```

### Hook Events

| Event | When |
|-------|------|
| `PreToolUse` | Before tool execution |
| `PostToolUse` | After tool execution |
| `SubagentStart` | When subagent begins |
| `SubagentStop` | When subagent ends |

## Sandbox Settings

```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true,
    "excludedCommands": ["git", "docker"],
    "network": {
      "allowedDomains": ["github.com", "*.npmjs.org"]
    }
  }
}
```

## MCP Servers

Configure in `.mcp.json`:

```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

## Project CLAUDE.md

Create `CLAUDE.md` in your project root to provide context:

```markdown
# Project Guidelines

## Stack
- Next.js 14 with App Router
- TypeScript strict mode
- Tailwind CSS

## Conventions
- Use `pnpm` for package management
- Run `pnpm test` before committing
- Follow conventional commits

## Important Files
- `src/lib/` - Shared utilities
- `src/app/` - App router pages
```

CLAUDE.md is automatically loaded when Claude Code starts in that directory.
