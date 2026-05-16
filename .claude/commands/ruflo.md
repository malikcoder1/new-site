# Ruflo - Agent Orchestration Platform for Claude

Ruflo transforms Claude Code into a collaborative multi-agent AI system with swarm coordination, persistent memory, and enterprise-grade automation.

**Source:** https://github.com/ruvnet/ruflo

## Quick Start

```bash
# Initialize ruflo in this project
npx ruflo@latest init wizard

# Start the MCP server
npx ruflo@latest mcp start

# Run a SPARC workflow
npx ruflo@latest sparc run orchestrator "your task description"
```

## Core Commands

### SPARC Methodology
Run structured multi-phase development workflows:
```bash
npx ruflo@latest sparc run <mode> "<task>"
```

Available modes: `orchestrator`, `coder`, `architect`, `tdd`, `reviewer`, `researcher`, `analyzer`, `optimizer`, `debugger`, `tester`, `documenter`, `designer`, `innovator`, `devops`, `security-reviewer`, `memory-manager`, `workflow-manager`

### Swarm Coordination
Spawn multiple agents working in parallel:
```bash
npx ruflo@latest swarm "<task>" --agents 5 --strategy parallel
npx ruflo@latest swarm "<task>" --topology hierarchical
npx ruflo@latest swarm "<task>" --topology mesh
```

### Memory Operations
Persist knowledge across sessions:
```bash
npx ruflo@latest memory store "<key>" "<value>"
npx ruflo@latest memory query "<search>"
npx ruflo@latest memory export
```

### Agent Management
```bash
npx ruflo@latest agent spawn "<role>" "<task>"
npx ruflo@latest agent list
npx ruflo@latest agent status <id>
```

## SPARC Development Phases

1. **Specification** — Requirements analysis, user story mapping, constraint identification
2. **Pseudocode** — Logic planning with testing anchors before implementation
3. **Architecture** — System design, interface definitions, infrastructure planning
4. **Refinement** — TDD implementation (red → green → refactor cycles)
5. **Completion** — Integration, deployment, documentation

## Swarm Topologies

- **Hierarchical** — Coordinator delegates to specialized workers (best for complex projects)
- **Mesh** — Peer-to-peer communication between equal agents (best for collaborative work)
- **Adaptive** — Dynamically adjusts topology based on task requirements

## Common Workflows

### Feature Development
```
researcher → architect → coder (TDD) → reviewer → documenter
```

### Bug Investigation
```
analyzer → debugger → tester → reviewer
```

### Performance Enhancement
```
analyzer (profiling) → optimizer → coder → tester (benchmarks)
```

### Full Pipeline
```bash
npx ruflo@latest sparc pipeline "<feature description>"
```

## MCP Integration

When the MCP server is running, Claude has direct access to 40+ orchestration tools:
- `mcp__claude-flow__swarm_init` — Initialize a swarm
- `mcp__claude-flow__agent_spawn` — Spawn specialized agents
- `mcp__claude-flow__memory_store` — Persist data
- `mcp__claude-flow__task_create` — Create and track tasks

## Key Principles

- Execute concurrently: batch all related operations into single messages
- Use memory for cross-agent and cross-session knowledge sharing
- Keep files under 500 lines (modular design)
- Never hardcode secrets or environment values
- Start small: 3-5 agents before scaling to larger swarms

## Performance

- 84.8% SWE-Bench solve rate
- 2.8–4.4x speed improvement via parallel execution
- 30–50% token reduction through ReasoningBank retrieval
- Sub-millisecond pattern search via HNSW indexing

## Resources

- GitHub: https://github.com/ruvnet/ruflo
- User Guide: https://github.com/ruvnet/ruflo/blob/main/USERGUIDE.md
- Agents Reference: https://github.com/ruvnet/ruflo/blob/main/AGENTS.md
