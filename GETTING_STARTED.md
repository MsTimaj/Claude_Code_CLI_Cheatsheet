# Getting Started with Claude Code

A step-by-step guide for absolute beginners. No terminal experience needed.

---

## What You Need Before Starting

1. **A computer** running Windows, macOS, or Linux
2. **Node.js** - the platform that runs Claude Code
3. **An Anthropic account** - with a Claude subscription (Pro, Max, or Team)

---

## Step 1: Install Node.js

Node.js is the engine that runs Claude Code. Think of it like needing a DVD player to play DVDs.

1. Go to [nodejs.org](https://nodejs.org/)
2. Download the **LTS** version (the green button)
3. Run the installer, click Next through everything
4. Restart your terminal after installing

**Check it worked:**
```bash
node --version
```
You should see something like `v20.x.x`. If you get an error, restart your computer and try again.

---

## Step 2: Install Claude Code

Open your terminal:
- **Windows:** Search for "PowerShell" in the Start menu
- **macOS:** Open "Terminal" from Applications > Utilities
- **Linux:** Open your terminal app

Then type:
```bash
npm install -g @anthropic-ai/claude-code
```

> `npm` is a package manager that comes with Node.js. The `-g` means "install globally" so you can use it from any folder.

**Check it worked:**
```bash
claude --version
```

---

## Step 3: Log In

Run Claude Code for the first time:
```bash
claude
```

A link will appear in your terminal. Click it (or copy-paste it into your browser). Log in with your Anthropic account. Once you approve the connection, your terminal will say you're authenticated.

---

## Step 4: Your First Conversation

Now you can talk to Claude. Just type in plain English:

```
What can you help me with?
```

Try these starter prompts:
- `"List the files in this folder and tell me what they do"`
- `"Create a simple HTML page that says Hello World"`
- `"Explain what this project is about"` (if you're in a project folder)

---

## Step 5: Navigate to Your Project

Claude Code works best when you run it **inside your project folder**. It can see and edit the files there.

```bash
# Windows example
cd C:\Users\YourName\Projects\my-website

# macOS/Linux example
cd ~/Projects/my-website

# Then start Claude
claude
```

---

## Understanding the Interface

When Claude Code is running, you'll see:

- **Your prompt area** at the bottom - type here
- **Claude's responses** above - including code, explanations, and actions taken
- **Permission prompts** - Claude asks before editing files or running commands

### Key Things to Know
- Press **Enter** to send a message
- Press **Esc** to stop Claude if it's running too long
- Press **Ctrl+D** to exit Claude Code
- Claude **asks permission** before changing anything (by default)

---

## Common First Questions

### "How do I get Claude to edit my files?"
Just ask: `"Fix the typo in index.html"` or `"Add a dark mode toggle to the sidebar"`. Claude will read the file, make changes, and show you what it did. You'll be asked to approve the changes.

### "Can Claude break my code?"
Claude asks permission before making changes. You can always say no. If something goes wrong, press `Esc + Esc` to undo.

### "How do I stop Claude?"
- **Esc** = Stop the current response (safe, keeps conversation)
- **Ctrl+C** = Hard stop (interrupts everything)
- **Ctrl+D** = Exit Claude Code completely

### "Why is Claude asking me to approve things?"
That's the permission system keeping you safe. Claude won't edit files or run commands without your OK. You can change this behavior if you want (see [CONFIGURATION.md](CONFIGURATION.md)).

### "Can I use Claude Code in VS Code?"
Yes! Claude Code works in any terminal, including the VS Code integrated terminal. Just open the terminal panel (Ctrl+`) and type `claude`.

---

## Next Steps

- Learn the [Commands](COMMANDS.md) - know what's available
- Learn the [Shortcuts](SHORTCUTS.md) - work faster
- Set up [MCP Servers](MCP_GUIDE.md) - connect Claude to GitHub, databases, etc.
- Read the [Tips](TIPS.md) - get more out of every session
