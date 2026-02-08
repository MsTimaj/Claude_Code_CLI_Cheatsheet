# What Claude Code Can Actually Do

Claude Code comes with built-in tools that let it interact with your computer. Here's what each one does.

---

## File Tools

### Read
**Reads any file** on your computer - code, images, PDFs, even Jupyter notebooks.

> When Claude says "Let me read that file," this is what it's using.

### Edit
**Makes precise changes to files** by finding specific text and replacing it.

> Claude doesn't rewrite your whole file - it surgically changes just the parts that need updating.

### Write
**Creates new files** or completely replaces existing ones.

> Used when Claude needs to create something from scratch.

### Glob
**Finds files by name pattern.** Like searching for all `.js` files in your project.

Examples Claude might use:
- Find all `**/*.tsx` files (all TypeScript React files)
- Find `src/**/*.test.js` (all test files in the src folder)

### Grep
**Searches inside files** for specific text or patterns.

> When you say "find where the login function is defined," Claude uses this.

---

## Terminal Tools

### Bash
**Runs commands in your terminal** - installs packages, runs tests, starts servers, etc.

> This is why Claude asks permission before running commands. It has real access to your terminal.

> **Safety note:** Claude will always show you the command before running it (in Normal permission mode). Read it before approving.

---

## Web Tools

### WebSearch
**Searches the internet** for current information.

> Useful for finding documentation, recent updates, or solutions to errors.

### WebFetch
**Visits a URL** and reads the content.

> Claude can read web pages, documentation sites, and API responses.

---

## Advanced Tools

### Task
**Launches helper agents** to do work in parallel. Think of it like Claude hiring assistants:

| Helper | What It Does |
|--------|-------------|
| **Explore** | Quick file search (uses a fast, cheap model) |
| **Plan** | Research without making changes |
| **general-purpose** | Complex multi-step tasks |
| **Bash** | Terminal commands in a separate context |

> You'll see "Agent working..." when Claude delegates work. This is normal and efficient.

### NotebookEdit
**Edits Jupyter notebook cells** if you work with data science notebooks.

### Skill
**Runs custom commands** that you or your team have created.

---

## What Claude CANNOT Do

- Access the internet without WebSearch/WebFetch tools
- Run programs with a GUI (graphical interface)
- Access other computers on your network
- Send emails or messages on your behalf (unless connected via MCP)
- Remember previous sessions (unless you use `/resume`)

---

## How Permissions Work

Claude's tools are grouped by safety level:

| Level | Tools | Permission Needed? |
|-------|-------|-------------------|
| **Safe** | Read, Glob, Grep, WebSearch | No - Claude uses these freely |
| **Moderate** | Edit, Write, Bash | Yes - Claude asks you first |
| **External** | MCP tools (GitHub, databases) | Yes - Claude asks you first |

You control this with `Shift+Tab` to cycle modes, or `/permissions` to set specific rules.
