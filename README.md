# Claude Code CLI Cheat Sheet

**The ultimate beginner-friendly guide to Claude Code CLI** - Anthropic's AI coding assistant that lives in your terminal.

Whether you just installed Claude Code or you've been using it for months and want to unlock its full potential, this guide breaks everything down in **plain English** with clear examples.

---

## What Is Claude Code?

Claude Code is Anthropic's official command-line tool that lets you talk to Claude AI directly in your terminal. Instead of copy-pasting code back and forth with a chatbot, Claude Code can:

- Read and edit your files directly
- Run commands in your terminal
- Search your entire codebase
- Create pull requests on GitHub
- Work autonomously on tasks while you step away
- Connect to databases, APIs, and external tools

Think of it as having a senior developer sitting next to you who can actually touch your code.

---

## What's In This Repo

| File | What You'll Find |
|------|-----------------|
| [COMMANDS.md](COMMANDS.md) | Every slash command explained with examples |
| [SHORTCUTS.md](SHORTCUTS.md) | Keyboard shortcuts that save you time |
| [TOOLS.md](TOOLS.md) | What Claude Code can actually do (built-in tools) |
| [MCP_GUIDE.md](MCP_GUIDE.md) | How to connect Claude to GitHub, databases, Slack, and more |
| [CONFIGURATION.md](CONFIGURATION.md) | Where settings live and how to customize everything |
| [GETTING_STARTED.md](GETTING_STARTED.md) | First-time setup guide for absolute beginners |
| [TIPS.md](TIPS.md) | Power user tips to get the most out of Claude Code |
| [cheatsheet.html](cheatsheet.html) | A polished visual version you can open in your browser |

---

## Quick Start (2 Minutes)

### 1. Install
```bash
npm install -g @anthropic-ai/claude-code
```
> You need [Node.js](https://nodejs.org/) installed first. Download the LTS version if you don't have it.

### 2. Run
```bash
claude
```

### 3. Log In
Follow the link that appears in your terminal to authenticate with your Anthropic account.

### 4. Start Talking
Just type what you want in plain English:
```
"Read my project files and explain what this app does"
"Fix the bug in the login page"
"Create a new React component for the sidebar"
```

That's it. You're using Claude Code.

---

## The 10 Commands You'll Use Every Day

| Command | What It Does |
|---------|-------------|
| `/compact` | Frees up memory when conversations get long ([what a context window is](https://mstimaj.com/decoder/what-is-a-context-window/)) |
| `/clear` | Fresh start - wipes the conversation |
| `/resume` | Pick up where you left off in a previous session |
| `/cost` | See how many [tokens](https://mstimaj.com/decoder/what-is-a-token-in-ai/) you've used |
| `/model` | Switch between AI models |
| `/fast` | Toggle faster responses |
| `/plan` | Have Claude plan before coding (good for big tasks) |
| `/copy` | Copy Claude's last response to your clipboard |
| `/stats` | See your usage history and streaks |
| `/help` | When in doubt |

> See [COMMANDS.md](COMMANDS.md) for the complete list with detailed explanations.

---

## Not Sure What a Word Means?

This sheet assumes you already know what a terminal, a token or a context window is. If you do
not, that is normal, and guessing gets expensive fast.

**[The Decoder](https://mstimaj.com/decoder/)** defines one AI term per page in plain English,
with the real numbers checked and dated. Free, no account, nothing to install.

---

## Safety First

Some commands can modify or delete your files. Here are the rules:

- **Claude always asks permission** before editing files or running commands (unless you change this)
- **Use `Esc` to stop Claude** if it's doing something you didn't expect
- **Use `Esc + Esc` to undo** and go back to a previous state
- **Never run `--dangerously-skip-permissions`** unless you fully understand what Claude is about to do and you're in a safe environment
- **Never paste API keys or passwords** into the chat

---

## Contributing

Found an error? Have a tip to add? PRs welcome! This is a community resource.

---

## About

Created by [Fatima Jalloh](https://mstimaj.com) ([@mstimaj](https://github.com/MsTimaj)) - Tech & AI Consultant. Mstimaj = Miss Tima J.

Built with Claude Code, naturally.

## License

[MIT](LICENSE) - Use it however you want.
