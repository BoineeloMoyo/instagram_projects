# 10 MCP Servers Every Dev Should Know

![10 MCP servers connected to your agent](assets/hero.svg)

> Your AI agent is only as useful as what it can reach.
> These ten connect it to your browser, your codebase, your tickets, your containers and your network.

⭐ Star this repo so you can find it again.

---

## TL;DR

| # | Server | Superpower | Runs | Official? | Needs |
|---|--------|-----------|------|-----------|-------|
| 1 | [Chrome DevTools](#1-chrome-devtools-mcp) | Debug a live browser: console, network, perf | 💻 Local | ✅ Google | Node.js, Chrome |
| 2 | [Serena](#2-serena) | Symbol-level navigation + editing | 💻 Local | ✅ Oraios | uv |
| 3 | [Semble](#3-semble) | Semantic code search, far fewer tokens | 💻 Local | ✅ MinishLab | uv |
| 4 | [code-review-graph](#4-code-review-graph) | Knowledge graph + blast radius | 💻 Local | Community | Python 3.10+ |
| 5 | [Linear](#5-linear) | Read and update issues from your editor | ☁️ Hosted | ✅ Linear | OAuth |
| 6 | [Filesystem](#6-filesystem) | Scoped, read-only-capable file access | 💻 Local | ✅ MCP reference | Node.js |
| 7 | [Portainer](#7-portainer) | Docker + Kubernetes by chat | 💻 Local → your Portainer | ✅ Portainer | uv, API key |
| 8 | [Synapse](#8-synapse) | Homelab ops: Docker + SSH across hosts | 💻 Local → your hosts | Community | SSH access |
| 9 | [Tailscale](#9-tailscale) | Devices, ACLs and keys of your tailnet | 💻 Local → Tailscale API | Community | API key |
| 10 | [Sequential Thinking](#10-sequential-thinking) | Step-by-step reasoning tool | 💻 Local | ✅ MCP reference | Node.js 24+ |

---

## How to connect any MCP to Claude Code

![Connect an MCP server to Claude Code in 4 steps](assets/connect-claude-code.svg)

```bash
# Local server (stdio): everything after -- is the command that starts it
claude mcp add <name> -- <command> [args...]

# Remote server (HTTP)
claude mcp add --transport http <name> <url>

# Useful extras
claude mcp add --scope user ...     # available in every project
claude mcp add --scope project ...  # writes .mcp.json, shareable with your team
claude mcp add -e API_KEY=xxx ...   # pass environment variables
claude mcp list                     # see what's connected
claude mcp remove <name>            # uninstall
```

Inside a session, type **`/mcp`** to check status or sign in to OAuth servers.

---

## 1. Chrome DevTools MCP

**What it does:** Your agent gets real DevTools on a live Chrome window. It can read console errors, inspect network requests, record performance traces, click through flows and take screenshots. Instead of you describing a bug, it sees the bug.

🔗 [github.com/ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)

```bash
claude mcp add chrome-devtools --scope user -- npx -y chrome-devtools-mcp@latest

# or as a Claude Code plugin (MCP + skills)
/plugin marketplace add ChromeDevTools/chrome-devtools-mcp
/plugin install chrome-devtools-mcp@chrome-devtools-plugins
```

Try: *"Open localhost:3000, check the console and the LCP, and fix what's slow."*
Useful flags: `--headless`, `--isolated` (throwaway profile), `--autoConnect` (attach to an already-running Chrome).

---

## 2. Serena

**What it does:** IDE-level code understanding through language servers. It can find symbols, definitions and references, and edit code symbol by symbol instead of with fragile text search. Best on large codebases.

🔗 [github.com/oraios/serena](https://github.com/oraios/serena)

```bash
uv tool install -p 3.13 serena-agent
serena init
claude mcp add --scope user serena -- serena start-mcp-server --context claude-code --project-from-cwd
```

> ⚠️ Serena's docs say not to install it from MCP marketplaces. Use the commands above.

---

## 3. Semble

**What it does:** Local semantic code search. Ask "where is auth handled?" and get only the relevant snippets instead of having the agent grep and read whole files. It runs on CPU with no API keys or GPU, and your code stays on your machine.

🔗 [github.com/MinishLab/semble](https://github.com/MinishLab/semble)

```bash
uv tool install semble
semble install --agent claude --type mcp subagent --yes
```

---

## 4. code-review-graph

**What it does:** Builds a Tree-sitter knowledge graph of your repo (functions, imports, calls, tests) and updates it incrementally. Ask "what breaks if I change this?" and get the blast radius before you push.

🔗 [github.com/tirth8205/code-review-graph](https://github.com/tirth8205/code-review-graph)

```bash
pip install code-review-graph
code-review-graph install    # auto-detects Claude Code, Cursor, Codex and more
code-review-graph build      # parse your codebase
```

---

## 5. Linear

**What it does:** Linear's official hosted server. Your agent reads the ticket, writes the code, then updates the status and comments on the issue, all without leaving the terminal. Ticket to PR in one loop.

🔗 [linear.app/docs/mcp](https://linear.app/docs/mcp)

```bash
claude mcp add --transport http linear-server https://mcp.linear.app/mcp
# then run /mcp in a session to sign in with OAuth
```

Try: *"Pick up ENG-412, implement it, and move it to In Review."*

---

## 6. Filesystem

**What it does:** The official reference server for file operations: read, write, move, search and directory trees, locked to the folders you allow. Claude Code already has file tools, so this one shines in **Claude Desktop, ChatGPT and custom agents**, or when you want to give access to folders **read-only**.

🔗 [github.com/modelcontextprotocol/servers (filesystem)](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem)

```bash
claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem ~/projects ~/notes

# read-only
claude mcp add docs -- npx -y @modelcontextprotocol/server-filesystem --read-only ~/docs
```

---

## 7. Portainer

**What it does:** The official Portainer server, generated from the Portainer API. Ask "why is my API container restarting?" and your agent lists environments, inspects containers and stacks, reads logs and troubleshoots Docker and Kubernetes.

🔗 [github.com/portainer/portainer-mcp](https://github.com/portainer/portainer-mcp)

```bash
# Portainer → My Account → Access tokens → create a key
claude mcp add portainer \
  -e PORTAINER_URL=https://portainer.example.com \
  -e PORTAINER_API_KEY=ptr_xxxxxxxxxxxxxxxx \
  -- uvx --from "mcp-portainer~=2.45.0" mcp-portainer
```

> Match the MCP minor version to your Portainer version (2.45.x ↔ 2.45.x). Use `PORTAINER_TLS_VERIFY=0` for self-signed certs.

---

## 8. Synapse

**What it does:** Built for homelabbers and self-hosters. **flux** manages Docker and Compose across your hosts (lifecycle, logs, prune). **scout** reads files, processes, disk usage, ZFS and logs over SSH. It picks up hosts automatically from `~/.ssh/config`.

🔗 [github.com/jmagar/synapse2](https://github.com/jmagar/synapse2)

```bash
claude mcp add synapse -- npx -y @dinglebear/synapse mcp

# or install the CLI permanently
npm i -g @dinglebear/synapse
```

> synapse2 is the Rust rewrite of the original synapse-mcp and has the same flux and scout tools. Start with read-only calls like `scout nodes`, and keep confirmations on, because flux can stop and prune containers.

---

## 9. Tailscale

**What it does:** Manage your tailnet in plain English. List devices, check who's online, review ACLs and rotate auth keys. It's read-only by default, and writes have to be enabled explicitly.

🔗 [github.com/HexSleeves/tailscale-mcp](https://github.com/HexSleeves/tailscale-mcp) *(community, not by Tailscale)*

```bash
# Tailscale admin console → Settings → Keys → generate an API key
claude mcp add tailscale \
  -e TAILSCALE_API_KEY=tskey-api-... \
  -e TAILSCALE_TAILNET=- \
  -- npx -y @hexsleeves/tailscale-mcp-server

# allow write operations
#   -e TAILSCALE_ALLOWED_TOOL_RISK=write
```

---

## 10. Sequential Thinking

**What it does:** The official MCP reference server for structured reasoning. The agent breaks a problem into steps, revises earlier thoughts and branches when it's stuck. Great for gnarly debugging, and the best server to read if you want to learn how MCP works.

🔗 [github.com/modelcontextprotocol/servers (sequentialthinking)](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking)

```bash
claude mcp add sequential-thinking -- npx -y @modelcontextprotocol/server-sequential-thinking
```

---

## Using another agent?

The same server works everywhere. Only the config location changes.

| Agent | Where it goes |
|-------|---------------|
| **Cursor** | `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project) |
| **Claude Desktop** | `claude_desktop_config.json` |
| **VS Code (Copilot)** | `.vscode/mcp.json` (uses `"servers"` instead of `"mcpServers"`) |
| **Codex CLI** | `codex mcp add <name> -- <command> [args...]` |

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest"]
    },
    "linear": {
      "url": "https://mcp.linear.app/mcp"
    }
  }
}
```

---

## 🔒 Before you install anything

- [ ] **Read the repo.** An MCP server runs code on your machine with your permissions.
- [ ] **Start read-only** for infrastructure (Portainer, Synapse, Tailscale), then unlock writes when you trust it.
- [ ] **Keep confirmations on** for anything that deletes, prunes, deploys or changes ACLs.
- [ ] **Keep secrets out of git.** Use `-e` flags or env vars, never a committed `.mcp.json`.
- [ ] **Start with 2 or 3 servers.** Every server adds tool descriptions to your context window.

---

Which one are you installing first? Tag **[@codewithboi](https://instagram.com/codewithboi)**.

*Install commands checked against each project's official docs (November 2026).*
