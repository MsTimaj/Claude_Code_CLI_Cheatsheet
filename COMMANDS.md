# Every Claude Code Command Explained

Commands start with `/` and you type them directly in Claude Code. Think of them like menu options.

---

## Session Commands
*Control your conversation*

### `/clear`
**Wipes the entire conversation and starts fresh.** Use this when you're switching to a completely different task.

```
/clear
```
> Like closing a document and opening a blank one.

### `/compact`
**Compresses your conversation to free up memory.** Claude Code has a limited "memory window" - when it gets full, Claude forgets earlier parts of the conversation. Compacting summarizes what happened so Claude can keep going.

```
/compact
```

You can also tell it what to remember:
```
/compact keep the database changes we discussed
```
> Use this every 30-50 messages, or whenever Claude seems to forget things you already told it.

### `/resume`
**Pick up where you left off.** Opens a previous session.

```
/resume                    # Opens the most recent session
/resume my-project-name    # Opens a specific named session
```

### `/rename`
**Give your current session a name** so you can find it later with `/resume`.

```
/rename client-website-redesign
```

### `/rewind`
**Undo!** Takes the conversation back to an earlier point.

```
/rewind
```
> Also works with `Esc + Esc` (double-tap Escape).

### `/exit`
**Close Claude Code.**

```
/exit
```
> Same as pressing `Ctrl+D`.

### `/teleport`
**Resume a session from claude.ai** (the web version) in your terminal.

---

## Information Commands
*See what's happening*

### `/stats`
**See your usage history** - how much you've used Claude Code, your streak, favorite model.

### `/insights`
**Get a personalized report** analyzing your last 30 days. Claude reviews how you work and suggests ways to improve.

### `/cost`
**See token usage** for this session. Tokens are the "units" Claude uses to read and write.

### `/usage`
**Check your plan limits** - how much of your subscription you've used.

### `/context`
**See how full your memory window is** as a visual grid. When it's mostly full, use `/compact`.

### `/doctor`
**Health check.** Makes sure Claude Code is installed correctly and everything is working.

### `/debug`
**Troubleshoot problems** with your current session.

### `/help`
**General help.** Shows available commands and tips.

---

## Configuration Commands
*Customize how Claude Code works*

### `/init`
**Auto-generate a CLAUDE.md file** for your current project. This file tells Claude about your project so it makes better decisions.

```
/init
```
> Run this once in each project folder. It's like giving Claude a briefing document.

### `/memory`
**Edit your CLAUDE.md memory files** - the instructions Claude reads at the start of every session.

### `/config`
**Open the settings interface.**

### `/permissions`
**See and change what Claude is allowed to do** - which files it can edit, which commands it can run.

### `/hooks`
**Set up automated actions** that happen at specific moments (like auto-formatting code after every edit).

### `/agents`
**Create custom AI helpers** specialized for specific tasks (like a WordPress expert or a code reviewer).

### `/keybindings`
**Customize keyboard shortcuts.**

### `/mcp`
**Manage external tool connections** (GitHub, databases, Slack, etc.)

### `/theme`
**Change the color scheme.**

### `/statusline`
**Customize the info bar** at the bottom of Claude Code.

### `/terminal-setup`
**Install special key bindings** for your terminal (like Shift+Enter for new lines).

---

## Work Commands
*Control how Claude works*

### `/model`
**Switch AI models.** Use left/right arrow keys to adjust the "effort level" - how hard Claude thinks.

### `/fast`
**Toggle fast mode.** Same AI model but faster responses. Great for quick back-and-forth work.

### `/plan`
**Ask Claude to plan before coding.** Instead of jumping straight into code, Claude will outline its approach and ask for your approval first.

```
/plan
```
> Highly recommended for big tasks. Would you build a house without blueprints?

### `/vim`
**Enable vim-style text editing** in the input area. Only use this if you know what vim is.

### `/copy`
**Copy Claude's last response** to your clipboard.

### `/export`
**Save the conversation** to a file.

```
/export                    # Copy to clipboard
/export conversation.md    # Save to file
```

### `/tasks`
**List background tasks** that Claude is running.

### `/todos`
**List current TODO items** Claude is tracking.

### `/status`
**Show version, model, and account info.**
