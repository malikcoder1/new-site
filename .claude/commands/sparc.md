# SPARC - Structured Development Methodology

Run SPARC (Specification, Pseudocode, Architecture, Refinement, Completion) workflows via Ruflo.

## Usage

```bash
# Run a specific mode
npx ruflo@latest sparc run <mode> "<task description>"

# Run the full pipeline (all phases)
npx ruflo@latest sparc pipeline "<task description>"

# Run with background mode (CI/CD)
npx ruflo@latest sparc run <mode> "<task>" --non-interactive
```

## Modes

| Mode | Purpose |
|------|---------|
| `orchestrator` | Coordinate multi-agent task execution |
| `architect` | System design, microservices, DDD patterns |
| `coder` | Autonomous code generation (ES2022+, TypeScript) |
| `tdd` | Test-driven development (red→green→refactor, 90%+ coverage) |
| `reviewer` | Code quality, security, performance assessment |
| `researcher` | Deep information gathering and source evaluation |
| `analyzer` | Code and dependency analysis |
| `optimizer` | Algorithm and database performance tuning |
| `debugger` | Root cause analysis and fixes |
| `tester` | Comprehensive test suite creation |
| `documenter` | OpenAPI/Swagger and inline docs |
| `designer` | UI/UX with WCAG 2.1 accessibility |
| `security-reviewer` | Security scanning and threat modeling |
| `devops` | CI/CD, infrastructure, deployment |
| `memory-manager` | Knowledge persistence across agents |
| `workflow-manager` | Multi-phase pipeline coordination |
| `innovator` | Brainstorming and rapid prototyping |

## Examples

```bash
# Full feature development pipeline
npx ruflo@latest sparc pipeline "Add user authentication with JWT"

# Architecture design
npx ruflo@latest sparc run architect "Design a microservices API for e-commerce"

# TDD implementation
npx ruflo@latest sparc run tdd "Implement shopping cart with tests"

# Security audit
npx ruflo@latest sparc run security-reviewer "Audit authentication flow"

# Code review
npx ruflo@latest sparc run reviewer "Review the payment processing module"
```

## Workflow Patterns

**Feature development:** `researcher` → `architect` → `coder` (TDD) → `reviewer` → `documenter`

**Bug fix:** `analyzer` → `debugger` → `tester` → `reviewer`

**Refactor:** `analyzer` → `architect` → `coder` → `tester`

**Performance:** `analyzer` → `optimizer` → `coder` → `tester`
