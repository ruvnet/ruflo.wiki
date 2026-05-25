# Quick Start

Get your first swarm running in 5 minutes.

---

## 1. Initialize the Project

```bash
npx ruflo@latest init wizard
```

Follow the prompts. This creates:
- `.claude/` — Ruflo config
- `.claude-flow/` — Plugin settings
- `CLAUDE.md` — Agent definitions and hooks

---

## 2. Start the Daemon

```bash
npx ruflo@latest daemon start
```

This enables background workers and autonomous task loops.

---

## 3. Create Your First Swarm

Initialize a hierarchical swarm (recommended for learning):

```bash
npx ruflo@latest swarm init --topology hierarchical --max-agents 8 --strategy specialized
```

This creates a coordinated team with a central coordinator and 7 worker agents.

---

## 4. Spawn Your First Agent

```bash
npx ruflo@latest agent spawn -t coder --name my-coder
```

List all agents:

```bash
npx ruflo@latest agent list
```

---

## 5. Make Your First Memory Store

Store a pattern:

```bash
npx ruflo@latest memory store --key "auth-pattern" --value "JWT with refresh tokens" --namespace patterns
```

Search:

```bash
npx ruflo@latest memory search --query "authentication" --namespace patterns
```

---

## 6. Use in Claude Code

Open Claude Code and run a task:

```
@task
Analyze the src/auth module for security issues. Use the memory system to find relevant patterns.
```

Claude Code will:
1. Route the task via hooks
2. Spawn a researcher agent
3. Search memory for past authentication audits
4. Execute the analysis

---

## Common Commands

| Task | Command |
|------|---------|
| Check swarm status | `npx ruflo@latest swarm status` |
| List all agents | `npx ruflo@latest agent list` |
| Stop an agent | `npx ruflo@latest agent stop <agent-id>` |
| Search memory | `npx ruflo@latest memory search --query "..."` |
| View hooks | `npx ruflo@latest hooks list` |
| Run benchmarks | `npx ruflo@latest performance benchmark` |
| Security scan | `npx ruflo@latest security scan` |

---

## Next Steps

- [CLI Reference](CLI-Reference) — All 26 commands
- [MCP Tools](MCP-Tools) — 314 tools for advanced use
- [Agents](Agents) — 60+ agent types and roles
- [Memory & Graph](Memory-and-Graph) — Persistent knowledge
- [Benchmarks](Benchmarks) — See Ruflo in action

---

**Ruflo v3.10.1** · [GitHub](https://github.com/ruvnet/ruflo)
