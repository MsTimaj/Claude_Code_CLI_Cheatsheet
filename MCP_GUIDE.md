# MCP Servers - Connecting Claude to Your Tools

MCP (Model Context Protocol) servers are like plugins that give Claude Code superpowers. They connect Claude to external services like GitHub, databases, Slack, and more.

---

## What Are MCP Servers?

By default, Claude Code can read files, run commands, and search the web. MCP servers add new abilities:

| Server | What Claude Can Do With It |
|--------|--------------------------|
| **GitHub** | Create issues, review PRs, manage repos |
| **MySQL/PostgreSQL** | Query your databases directly |
| **Slack** | Read and send messages to your team |
| **Puppeteer** | Control a web browser, take screenshots |
| **Context7** | Look up real-time documentation for any library |
| **Memory** | Remember things across sessions |
| **Filesystem** | Extended file operations |

---

## How to Add an MCP Server

The basic command pattern:
```bash
claude mcp add --scope user --transport stdio SERVER_NAME -- COMMAND
```

Let's break that down:
- `--scope user` = available in all your projects (not just one)
- `--transport stdio` = how Claude talks to the server (most common type)
- `SERVER_NAME` = whatever you want to call it
- `COMMAND` = the program that runs the server

---

## Popular Servers (Copy-Paste Ready)

### GitHub
Lets Claude manage your GitHub repos, create issues, review pull requests.

**Setup:**
1. Go to [github.com/settings/tokens](https://github.com/settings/tokens)
2. Click "Generate new token (classic)"
3. Name it: `Claude Code MCP`
4. Set expiration: 90 days
5. Check these boxes: `repo`, `workflow`, `read:org`, `gist`, `read:user`, `user:email`
6. Click "Generate token" and **copy it immediately**
7. Run this command (replace YOUR_TOKEN with the actual token):

```bash
claude mcp add --scope user --transport stdio github --env GITHUB_PERSONAL_ACCESS_TOKEN=YOUR_TOKEN -- npx -y @modelcontextprotocol/server-github
```

> **Never share your token with anyone.** If it gets exposed, delete it on GitHub and generate a new one.

### Context7 (Library Documentation)
Gives Claude access to up-to-date docs for any programming library.

```bash
claude mcp add --scope user --transport stdio context7 -- npx -y @upstash/context7-mcp
```

**How to use it:** Add "use context7" to any prompt:
```
"Create a Next.js middleware for JWT validation. use context7"
```

### Puppeteer (Browser Control)
Lets Claude control a web browser - take screenshots, test websites, scrape data.

```bash
claude mcp add --scope user --transport stdio puppeteer -- npx -y @modelcontextprotocol/server-puppeteer
```

### MySQL (Database)
Lets Claude query your MySQL databases.

```bash
claude mcp add --scope user --transport stdio mysql -- npx -y @benborla29/mcp-server-mysql --host 127.0.0.1 --port 3306 --user root --password "" --database information_schema
```

> Adjust the host, port, user, and password to match your database setup.

### PostgreSQL (Database)
For PostgreSQL databases (like Supabase):

```bash
claude mcp add --scope user --transport stdio postgres -- npx -y @modelcontextprotocol/server-postgres "postgresql://user:password@host:5432/dbname"
```

> Replace the connection string with your actual database URL.

### Memory (Persistent Memory)
Lets Claude remember information across sessions.

```bash
claude mcp add --scope user --transport stdio memory -- npx -y @modelcontextprotocol/server-memory
```

---

## Managing Your Servers

```bash
# See all your servers
claude mcp list

# Get details about one server
claude mcp get github

# Remove a server
claude mcp remove github

# Inside Claude Code - interactive management
/mcp
```

---

## Troubleshooting

### "Server not connecting"
1. Run `/mcp` inside Claude Code to check status
2. Make sure the required package is installed: `npx -y @package/name`
3. Check if you need an API key or token

### "Tool not available"
The MCP server might not be running. Try:
```bash
claude mcp remove SERVER_NAME
claude mcp add ...  # re-add it
```

### Windows Users
If a server doesn't start, try wrapping the command with `cmd /c`:
```bash
claude mcp add --transport stdio my-server -- cmd /c npx -y @some/package
```

---

## Where Servers Are Stored

| Scope | File | Applies To |
|-------|------|-----------|
| **User** (recommended) | `~/.claude.json` | All your projects |
| **Project** | `.mcp.json` in project folder | Just that project |

> Use `--scope user` when adding servers so they work everywhere.

---

## Security Reminders

- **Never commit tokens to git.** They go in environment variables, not code.
- **Rotate tokens every 90 days.** Set a calendar reminder.
- **Use read-only tokens when possible.** Only give write access if needed.
- **Remove servers you don't use.** Each active server uses some of Claude's memory.
