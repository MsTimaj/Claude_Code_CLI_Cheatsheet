# Power User Tips

Practical tips that make a real difference in how much you get out of Claude Code.

---

## 1. Tell Claude What "Done" Looks Like

**Instead of:** "Write a login function"

**Say:** "Write a login function that validates email format and password length. Write tests for it. Run the tests and make sure they pass."

> When Claude knows the finish line, it delivers better results on the first try.

---

## 2. Use Plan Mode for Big Tasks

Before a major change, type `/plan`. Claude will outline its approach before writing any code. You can review, adjust, and approve before anything changes.

```
/plan
"Refactor the authentication system to use JWT tokens"
```

> Would you start building a house without blueprints? Same idea.

---

## 3. Manage Your Context Window

Claude has a limited memory (called the "context window"). In long sessions, earlier parts of the conversation get pushed out.

- Run `/compact` every 30-50 messages
- Run `/clear` when switching to a completely different task
- Run `/context` to see how full your memory is
- Use focused prompts instead of rambling conversations

> Think of it like a whiteboard. Eventually you run out of space and need to erase some things.

---

## 4. Name and Resume Sessions

```
/rename fixing-payment-bug
```

Tomorrow, pick up right where you left off:
```
/resume fixing-payment-bug
```

> Don't lose context between sessions. Name everything.

---

## 5. Use Fast Mode for Quick Iterations

Toggle `/fast` when you're going back and forth quickly - fixing small bugs, tweaking CSS, testing changes. Same AI model, faster responses.

---

## 6. Paste Screenshots

Press `Ctrl+V` to paste a screenshot directly into Claude Code. Claude can see images.

Great for:
- "Make my page look like this design"
- "Why does my app look broken? Here's a screenshot"
- "Read the text in this error popup"

---

## 7. Use @ to Reference Files

Instead of asking Claude to find a file:
```
Read @src/components/Header.tsx and add a dark mode toggle
```

The `@` tells Claude exactly which file you mean.

---

## 8. Background Long Tasks

If Claude is running tests or doing something that takes a while, press `Ctrl+B` to send it to the background. Keep typing your next message while it works.

Check on it with `/tasks`.

---

## 9. Create a CLAUDE.md for Every Project

Run `/init` in each project folder. This creates a file that tells Claude about your project - the tech stack, how to run tests, important rules.

> A 5-minute investment that makes every future session better.

---

## 10. Don't Fight Claude - Steer It

If Claude is going in the wrong direction:
- Press **Esc** to stop it
- Explain what's wrong and redirect
- If it keeps getting it wrong after 2 tries, use `/clear` and restart with a better prompt

> Bad: Correcting Claude 5 times on the same issue.
> Good: Stopping, clarifying, and trying again with better instructions.

---

## 11. Let Claude Run Multiple Tasks

Claude can spawn helper agents to do work in parallel. You don't need to do anything special - just give it a task and it'll decide if helpers would be useful.

But you can nudge it:
```
"Use a subagent to search for all API endpoints while you work on the new route"
```

---

## 12. Pipe Data Into Claude

From your terminal (before starting Claude):
```bash
cat error.log | claude -p "What's causing these errors?"
git diff | claude -p "Review these changes"
```

> Great for quick one-off questions without starting a full session.

---

## 13. Connect Your Tools

Set up MCP servers (see [MCP_GUIDE.md](MCP_GUIDE.md)) to give Claude access to:
- Your GitHub repos
- Your databases
- Your Slack workspace
- Real-time documentation

> The more tools Claude has, the more it can do without you copying and pasting.

---

## 14. Learn the Essential Shortcuts

You only need 5:

| Shortcut | What It Does |
|----------|-------------|
| **Esc** | Stop Claude |
| **Esc + Esc** | Undo |
| **Shift+Tab** | Switch permission mode |
| **Ctrl+B** | Background task |
| **Alt+P** | Switch model |

> See [SHORTCUTS.md](SHORTCUTS.md) for the full list.

---

## 15. Use Claude Autonomously (Advanced)

Start Claude with auto-accept permissions and give it a task list:

```bash
claude --permission-mode acceptEdits
```

Then:
```
"Read the project plan and work through all the tasks. Run tests after each change."
```

> **Caution:** Only do this in projects where you're comfortable with Claude making changes without asking. Always review the changes afterward with `git diff`.
