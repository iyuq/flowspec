# SpecFlow

A Claude Code skill suite that bridges [OpenSpec](https://github.com/Fission-AI/OpenSpec)'s living documentation with [Superpowers](https://github.com/obra/superpowers)' disciplined execution workflow.

## Problem

AI coding assistants face two gaps that existing frameworks solve independently:

1. **Context decay.** Specs and design docs become stale the moment code changes. OpenSpec solves this with living specifications that evolve through delta-and-archive cycles.
2. **Execution discipline.** Without enforced workflow (TDD, systematic debugging, verification), AI produces code that "looks right" but breaks subtly. Superpowers solves this with rigid skill-based process enforcement.

Neither framework covers both. SpecFlow bridges them.

## How It Works

SpecFlow is a suite of 8 skills that form a lifecycle. Each skill owns a specific phase, delegates unchanged work to existing frameworks, and adds new logic only where gaps exist.

```
specflow-init          Set up SpecFlow on an existing project
       |
specflow-brainstorm    Design + delta spec generation (replaces superpowers:brainstorming)
       |
  [ Gate 1 ]           Human approves design
       |
specflow-plan          Implementation plan with confidence gating (replaces superpowers:writing-plans)
       |
  [ Gate 2 ]           Auto-proceed if confidence >= 9, else human review
       |
specflow-implement     TDD execution via Superpowers delegation (full + patch modes)
       |
  [ Gate 3 ]           Human approves implementation
       |
specflow-review        PR creation + comment triage with 5 routing paths
       |
  [ Gate 4 ]           Human decides: merge / keep / discard
       |
specflow-archive       Merge delta specs into living specs
       |
specflow-reflect       Curated improvement suggestions
```

A meta-guidance skill (`specflow`) ties these together with lifecycle detection and routing.

## Installation

SpecFlow is a Claude Code plugin. Install it by adding the plugin to your Claude Code configuration:

```bash
claude plugin add /path/to/specflow
```

### Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI or desktop app
- [Superpowers](https://github.com/obra/superpowers) plugin installed (SpecFlow delegates TDD, debugging, and verification to Superpowers skills)
- [OpenSpec](https://github.com/Fission-AI/OpenSpec) CLI (optional but recommended for full scaffolding support)

## Quick Start

### New project (first time)

```
1. Run specflow-init to bootstrap
   - Creates openspec/ directory structure
   - Scans codebase, generates PROJECT_INVENTORY.md
   - Suggests starter tasks

2. Pick a starter task and run specflow-brainstorm
   - Reads code + inventory, asks 0-7 clarifying questions
   - Produces design doc + delta spec
   - Human approves at Gate 1

3. The lifecycle flows automatically from there
   plan -> implement -> review -> archive -> reflect
```

### Existing project with OpenSpec specs

If the project already has `openspec/specs/`, SpecFlow skills work immediately. The `specflow-brainstorm` skill reads existing living specs and detects drift against code.

## Skills

| Skill | Trigger | What It Does |
|---|---|---|
| `specflow` | Session start | Meta-guidance: lifecycle detection, Superpowers disambiguation |
| `specflow-init` | First-time setup | Scaffolds `openspec/`, generates project inventory, suggests starter tasks |
| `specflow-brainstorm` | New feature or change | Reads code + specs, generates design doc + delta spec |
| `specflow-plan` | After Gate 1 | Writes TDD implementation plan, confidence-gated human review |
| `specflow-implement` | After Gate 2 | Delegates to Superpowers for TDD execution (full + patch modes) |
| `specflow-review` | After Gate 3 | Creates PR, triages review comments with 5 routing paths |
| `specflow-archive` | After Gate 4 (merge) | Merges delta specs into living specs, archives change folder |
| `specflow-reflect` | After archive | Analyzes cycle, generates curated improvement suggestions |

## Source of Truth Hierarchy

```
1. Code        — what actually exists and runs (current reality)
2. Living specs — what the system should do (approved intent)
3. Design docs  — what we decided and why (point-in-time snapshots)
```

When code and specs disagree, the disagreement is either a **bug** (code is wrong) or **drift** (spec is stale). Drift is detected and healed naturally as a side effect of every feature cycle.

## What SpecFlow Owns vs Delegates

| SpecFlow (new logic) | Superpowers (delegated) | OpenSpec (delegated) |
|---|---|---|
| Spec-aware brainstorming | TDD | Living spec storage |
| Delta spec generation | Systematic debugging | Delta merge on archive |
| Confidence-based plan gating | Verification before completion | Spec format & conventions |
| PR comment triage + spec updates | Subagent-driven development | Change folder structure |
| Reflection pipeline | Dispatching parallel agents | |
| Cycle orchestration | Git worktree management | |

## Project Structure

```
specflow/
├── package.json                     # Plugin manifest
├── skills/
│   ├── specflow/SKILL.md            # Meta-guidance (lifecycle detection)
│   ├── specflow-init/SKILL.md       # Bootstrap / first-time setup
│   ├── specflow-brainstorm/SKILL.md # Design + delta spec
│   ├── specflow-plan/SKILL.md       # Implementation planning
│   ├── specflow-implement/SKILL.md  # TDD execution
│   ├── specflow-review/SKILL.md     # PR + comment triage
│   ├── specflow-archive/SKILL.md    # Delta merge into living specs
│   └── specflow-reflect/SKILL.md    # Improvement suggestions
├── docs/
│   └── superpowers/
│       ├── specs/                   # Design specifications
│       └── plans/                   # Implementation plans
└── references/                      # Git submodules (read-only)
    ├── OpenSpec/
    └── superpowers/
```

## Design Documents

- [SpecFlow Design Spec](docs/superpowers/specs/2026-04-14-specflow-design.md) — full lifecycle design with diagrams
- [SpecFlow Init Design Spec](docs/superpowers/specs/2026-04-15-specflow-init-design.md) — bootstrap/init skill design

## License

MIT
