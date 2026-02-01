# Claude Code CLI Flags Reference

Complete reference for all Claude Code command-line flags.

## Session & Conversation

| Flag | Description | Example |
|------|-------------|---------|
| `--continue, -c` | Continue most recent conversation | `claude -c` |
| `--resume, -r` | Resume specific session by ID or name | `claude -r auth-refactor` |
| `--fork-session` | Create new session when resuming | `claude --resume abc --fork-session` |
| `--session-id` | Use specific session UUID | `claude --session-id "550e..."` |
| `--from-pr` | Resume sessions linked to PR | `claude --from-pr 123` |

## Model & Output

| Flag | Description | Example |
|------|-------------|---------|
| `--model` | Set model (sonnet/opus or full name) | `claude --model opus` |
| `--output-format` | Output format: text/json/stream-json | `claude -p "q" --output-format json` |
| `--json-schema` | Get validated JSON output | `claude -p "q" --json-schema '{...}'` |
| `--verbose` | Show full turn-by-turn output | `claude --verbose` |

## Permissions & Tools

| Flag | Description | Example |
|------|-------------|---------|
| `--allowedTools` | Auto-approve specific tools | `--allowedTools "Read,Edit,Bash"` |
| `--disallowedTools` | Block specific tools | `--disallowedTools "WebFetch"` |
| `--tools` | Restrict available tools | `--tools "Bash,Edit,Read"` |
| `--permission-mode` | Set permission mode | `--permission-mode plan` |
| `--dangerously-skip-permissions` | Skip all permission prompts ⚠️ | Use with caution |

### Permission Modes

- `default` - Standard permission checking
- `acceptEdits` - Auto-accept file edits
- `plan` - Read-only exploration mode
- `bypassPermissions` - Skip all checks (dangerous)

## System Prompt

| Flag | Description | Example |
|------|-------------|---------|
| `--system-prompt` | Replace entire system prompt | `--system-prompt "You are..."` |
| `--system-prompt-file` | Load prompt from file | `--system-prompt-file ./prompt.txt` |
| `--append-system-prompt` | Append to default prompt | `--append-system-prompt "Use TypeScript"` |
| `--append-system-prompt-file` | Append from file | `--append-system-prompt-file ./rules.txt` |

## Limits & Budget

| Flag | Description | Example |
|------|-------------|---------|
| `--max-turns` | Limit agentic turns (headless) | `--max-turns 5` |
| `--max-budget-usd` | Limit API spend (headless) | `--max-budget-usd 10.00` |
| `--timeout` | Session timeout | `--timeout 300` |

## Working Directories

| Flag | Description | Example |
|------|-------------|---------|
| `--add-dir` | Add additional working directories | `--add-dir ../lib ../apps` |

## MCP & Plugins

| Flag | Description | Example |
|------|-------------|---------|
| `--mcp-config` | Load MCP servers from JSON | `--mcp-config ./mcp.json` |
| `--strict-mcp-config` | Only use specified MCP config | `--strict-mcp-config` |
| `--plugin-dir` | Load plugins from directory | `--plugin-dir ./my-plugins` |

## Subagents

| Flag | Description | Example |
|------|-------------|---------|
| `--agents` | Define custom subagents as JSON | See subagents section |
| `--agent` | Use specific agent for session | `--agent my-custom-agent` |

## Special Modes

| Flag | Description | Example |
|------|-------------|---------|
| `--print, -p` | Headless mode (run and exit) | `claude -p "query"` |
| `--remote` | Create web session on claude.ai | `claude --remote "Fix bug"` |
| `--teleport` | Resume web session locally | `claude --teleport` |
| `--chrome` | Enable Chrome browser integration | `claude --chrome` |
| `--ide` | Connect to IDE on startup | `claude --ide` |
| `--init` | Run initialization hooks | `claude --init` |

## Debugging

| Flag | Description | Example |
|------|-------------|---------|
| `--debug` | Enable debug mode | `--debug "api,mcp"` |
| `--verbose` | Show detailed output | `claude --verbose` |
