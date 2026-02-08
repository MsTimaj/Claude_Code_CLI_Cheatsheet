# Configuration Guide

Claude Code stores its settings in simple files on your computer. Here's where everything lives and what you can customize.

---

## The Big Picture

Claude Code reads settings from several places. Think of it like layers - more specific settings override general ones.

```
Most specific (wins):
  Project local settings     .claude/settings.local.json    (just you, just this project)
  Project settings           .claude/settings.json          (your whole team)
  Global settings            ~/.claude/settings.json        (all your projects)
Least specific:
```

---

## Important Files

### ~/.claude/CLAUDE.md (Global Instructions)
**The most important file.** This is your personal instruction manual for Claude. Every session, across every project, Claude reads this first.

Put things like:
- Your name and role
- Coding preferences
- Rules Claude should always follow
- Your git email (so commits are attributed to you)

**Create it:**
```bash
claude
/memory
```

Or create the file manually at `~/.claude/CLAUDE.md`.

### Project CLAUDE.md (Per-Project Instructions)
Put a `CLAUDE.md` file in your project's root folder. Claude reads this when working in that project.

Put things like:
- How to build and test the project
- Architecture decisions
- Common gotchas

**Auto-generate one:**
```bash
cd your-project-folder
claude
/init
```

### ~/.claude/settings.json (Global Settings)
Controls behavior across all projects:

```json
{
  "enabledPlugins": {
    "frontend-design@claude-plugins-official": true
  },
  "autoUpdatesChannel": "latest"
}
```

### Project .claude/settings.json (Project Settings)
Same format as global settings but only applies to one project. Good for team-shared rules.

---

## Permission Rules

Control what Claude can and can't do:

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run build)",
      "Bash(npm run test *)",
      "Bash(git commit *)"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Bash(git push --force *)"
    ]
  }
}
```

**What this means:**
- `allow` = Claude does these without asking
- `deny` = Claude is blocked from doing these, period
- Everything else = Claude asks you first

### Wildcard Patterns
- `Bash(npm *)` = any npm command
- `Bash(git * main)` = any git command that mentions "main"
- `Read(./.env.*)` = reading any .env file

> **Order matters:** `deny` always wins over `allow`. If something matches both, it's blocked.

---

## Custom Agents

Create specialized AI helpers. Save as `~/.claude/agents/NAME.md`:

```markdown
---
name: code-reviewer
description: Reviews code for quality and bugs
tools: Read, Glob, Grep
model: sonnet
---

You are a code reviewer. Analyze code for:
- Bugs and logic errors
- Security vulnerabilities
- Performance issues
- Best practice violations
```

Claude will automatically delegate to this agent when the task matches the description.

**Create interactively:** `/agents` inside Claude Code.

---

## Custom Skills (Slash Commands)

Create your own `/commands`. Save as `.claude/skills/NAME/SKILL.md`:

```markdown
---
name: review
description: Review the current PR
---

1. Run git diff against the base branch
2. Analyze all changed files
3. List any bugs, security issues, or style problems
4. Summarize the changes in 2-3 sentences
```

Then use it: `/review`

---

## Plugins

Plugins add pre-built features. Manage them with:
```
/plugin              # Browse and install
/plugin list         # See what's installed
```

---

## Environment Variables

Set environment variables for Claude Code in settings:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

---

## Hooks (Automated Actions)

Hooks run automatically at specific moments. Example - auto-format code after every edit:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write"
          }
        ]
      }
    ]
  }
}
```

> Hooks are powerful but advanced. Use `/hooks` for interactive setup.

---

## File Location Quick Reference

| File | Location | Purpose |
|------|----------|---------|
| Global instructions | `~/.claude/CLAUDE.md` | Your personal rules for Claude |
| Global settings | `~/.claude/settings.json` | Behavior across all projects |
| Keyboard shortcuts | `~/.claude/keybindings.json` | Custom shortcuts |
| Custom agents | `~/.claude/agents/` | Specialized AI helpers |
| MCP servers | `~/.claude.json` | External tool connections |
| Project instructions | `./CLAUDE.md` | Project-specific rules |
| Project settings | `./.claude/settings.json` | Project-specific behavior |
| Project MCP servers | `./.mcp.json` | Project-specific tools |

> `~` means your home folder: `C:\Users\YourName` on Windows, `/home/yourname` on Linux, `/Users/yourname` on macOS.
