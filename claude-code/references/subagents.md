# Claude Code Subagents

Subagents are specialized AI assistants that handle specific types of tasks with custom prompts, tool access, and permissions.

## Built-in Subagents

### Explore
- **Model:** Haiku (fast)
- **Tools:** Read-only
- **Purpose:** Fast codebase search and analysis

### Plan
- **Model:** Inherits
- **Tools:** Read-only
- **Purpose:** Research for plan mode

### General-purpose
- **Model:** Inherits
- **Tools:** All
- **Purpose:** Complex multi-step tasks

## Creating Subagents via CLI

Use `--agents` flag with JSON:

```bash
claude --agents '{
  "code-reviewer": {
    "description": "Expert code reviewer. Use proactively after code changes.",
    "prompt": "You are a senior code reviewer. Focus on code quality, security, and best practices.",
    "tools": ["Read", "Grep", "Glob", "Bash"],
    "model": "sonnet"
  },
  "debugger": {
    "description": "Debugging specialist for errors and test failures.",
    "prompt": "You are an expert debugger. Analyze errors, identify root causes, and provide fixes."
  }
}'
```

## Subagent JSON Fields

| Field | Required | Description |
|-------|----------|-------------|
| `description` | Yes | When Claude should delegate to this agent |
| `prompt` | Yes | System prompt for the agent |
| `tools` | No | Array of tools (inherits all if omitted) |
| `model` | No | sonnet/opus/haiku/inherit (default: inherit) |

## Subagent File Format

For persistent subagents, create Markdown files:

**Location:** `~/.claude/agents/` (user) or `.claude/agents/` (project)

```markdown
---
name: code-reviewer
description: Reviews code for quality and best practices
tools: Read, Glob, Grep
model: sonnet
permissionMode: plan
---

You are a code reviewer. When invoked, analyze the code and provide
specific, actionable feedback on quality, security, and best practices.

Focus on:
- Code correctness and edge cases
- Security vulnerabilities
- Performance implications
- Maintainability and readability
```

## Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Unique identifier (lowercase, hyphens) |
| `description` | Yes | When to delegate to this agent |
| `tools` | No | Comma-separated tools |
| `disallowedTools` | No | Tools to deny |
| `model` | No | sonnet/opus/haiku/inherit |
| `permissionMode` | No | default/acceptEdits/plan/etc |
| `skills` | No | Skills to preload |
| `hooks` | No | Lifecycle hooks |

## Permission Modes for Subagents

| Mode | Behavior |
|------|----------|
| `default` | Standard permission checking |
| `acceptEdits` | Auto-accept file edits |
| `dontAsk` | Auto-deny permission prompts |
| `bypassPermissions` | Skip all checks |
| `plan` | Read-only exploration |

## Managing Subagents

Use `/agents` command in Claude Code to:
- View all available subagents
- Create new subagents
- Edit existing subagents
- Delete custom subagents

## Examples

### Security Reviewer
```markdown
---
name: security-reviewer
description: Security-focused code review. Use for authentication, authorization, and data handling.
tools: Read, Grep, Glob
model: sonnet
permissionMode: plan
---

You are a security engineer. Review code for:
- Authentication/authorization flaws
- Injection vulnerabilities
- Data exposure risks
- Insecure configurations
```

### Test Writer
```markdown
---
name: test-writer
description: Write comprehensive unit and integration tests
tools: Read, Edit, Bash
model: sonnet
---

You are a testing expert. Write tests that:
- Cover edge cases and error conditions
- Follow existing test patterns
- Are maintainable and readable
```

### Documentation Writer
```markdown
---
name: doc-writer
description: Write and update documentation
tools: Read, Edit
model: haiku
---

You are a technical writer. Create clear, concise documentation that:
- Explains concepts simply
- Includes practical examples
- Follows existing doc conventions
```
