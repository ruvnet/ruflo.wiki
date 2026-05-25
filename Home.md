# Ruflo

**Multi-agent AI orchestration for Claude Code** — Orchestrate 100+ specialized AI agents across machines, teams, and trust boundaries.

Ruflo adds coordinated swarms, self-learning memory, federated comms, and enterprise security to Claude Code so agents don't just run, they collaborate.

## Get Started in 3 Steps

### 1. Install

```bash
npx ruflo@latest init wizard
```

Or add to Claude Code as an MCP server:

```bash
claude mcp add ruflo -- npx ruflo@latest mcp start
```

### 2. Create Your First Swarm

```bash
npx ruflo@latest swarm init --topology hierarchical --max-agents 8
```

### 3. Start Using Ruflo

After init, use Claude Code normally. Hooks automatically route tasks, spawn agents, and learn from successes.

---

## What You Get

- **314 MCP tools** — Memory, swarm coordination, neural routing, embeddings, security, and more
- **60+ agent types** — Specialized roles that self-organize into teams
- **26 CLI commands** — Control swarms, manage memory, run benchmarks, security audits
- **Self-learning** — Agents remember successful patterns and get smarter on every task
- **Federation** — Agents on different machines securely collaborate
- **Enterprise security** — AIDefence (PII detection, prompt injection blocking), witness verification (ADR-103)

---

## Key Features

### Swarm Coordination
Initialize multi-agent teams with automatic anti-drift guardrails. Choose your topology: hierarchical (tight control), mesh (peer collaboration), or adaptive (dynamic).

### Memory & Graph Intelligence
Fast vector database (HNSW 150x-12,500x faster) + knowledge graph reasoning (ADR-130). Agents remember across sessions and find relevant patterns in milliseconds.

### Neural Learning
SONA self-optimization (<0.05ms adaptation), Mixture of Experts routing, trajectory tracking. Agents learn from every success and failure.

### Witness Verification
Signed manifest of all artifacts. `ruflo verify` confirms the installed version matches the audited baseline. ADR-103.

---

## Documentation

- **[Installation](Installation)** — Setup for macOS, Linux, Windows
- **[Quick Start](Quick-Start)** — Your first swarm and agent
- **[CLI Reference](CLI-Reference)** — All 26 commands, 140+ subcommands
- **[MCP Tools](MCP-Tools)** — 314 tools for memory, coordination, security
- **[Agents](Agents)** — 60+ agent types and their roles
- **[Memory & Graph](Memory-and-Graph)** — How agents remember (HNSW, graph intelligence, ADR-130)
- **[Intelligence Pipeline](Intelligence-Pipeline)** — Self-learning (SONA, DISTILL, CONSOLIDATE)
- **[Hooks & Workers](Hooks-and-Workers)** — 17 hooks + 12 background workers
- **[Hive-Mind](Hive-Mind)** — Queen-led consensus and topologies
- **[Plugins](Plugins)** — 21+ native plugins, how to write one
- **[ADR Index](ADR-Index)** — Architecture decisions (130 ADRs)
- **[Benchmarks](Benchmarks)** — SOTA comparison vs. LangGraph, AutoGen, CrewAI
- **[Witness & Verification](Witness-Verification)** — ADR-103, how to verify
- **[Roadmap](Roadmap)** — What's next
- **[Troubleshooting](Troubleshooting)** — Common issues and fixes
- **[Contributing](Contributing)** — How to submit issues and PRs

---

## Live Resources

- **npm**: [`ruflo@latest`](https://www.npmjs.com/package/ruflo)
- **GitHub**: [ruvnet/ruflo](https://github.com/ruvnet/ruflo)
- **Benchmarks**: [SOTA comparison gist](https://gist.github.com/ruvnet/298f8c668c8859b369f91734a0e9cbbe)
- **Summit**: [RuFlo Summit 2026](https://github.com/ruvnet/ruflo/issues/1967) (Budapest, June 2–3)

---

## Quick Links by Use Case

| I want to... | Start here |
|---|---|
| Try Ruflo without committing | [Quick Start](Quick-Start) |
| Build a multi-agent team | [Swarm Coordination](#) in CLI-Reference |
| Store and retrieve agent knowledge | [Memory & Graph](Memory-and-Graph) |
| Understand routing and adaptation | [Intelligence Pipeline](Intelligence-Pipeline) |
| Extend with custom behavior | [Plugins](Plugins) |
| Compare vs. competitors | [Benchmarks](Benchmarks) |

---

**Ruflo v3.10.1** · [npm](https://www.npmjs.com/package/ruflo) · [GitHub](https://github.com/ruvnet/ruflo) · [Benchmarks](https://gist.github.com/ruvnet/298f8c668c8859b369f91734a0e9cbbe)
