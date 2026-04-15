# SpecFlow Init Design Specification

> A bootstrap skill that leverages OpenSpec's init and onboard patterns to set up SpecFlow on an existing project.

## Problem

SpecFlow skills assume `openspec/specs/` exists with living specs, and `openspec/changes/` exists for active work. A project adopting SpecFlow for the first time has none of this. The cold-start handling in `specflow-brainstorm` gracefully handles empty specs, but users still need:

1. The `openspec/` directory structure created (matching OpenSpec conventions).
2. A project inventory — a structural catalog of modules, dependencies, test coverage, and hotspots — so future brainstorm cycles have context.
3. Guidance on what to do first — concrete starter tasks that bridge "setup complete" to "first real specflow-brainstorm cycle."

## Approach

A new `specflow-init` skill that **delegates** to OpenSpec for scaffolding and borrows the onboard skill's codebase analysis categories, then layers SpecFlow-specific inventory and starter task suggestions on top.

Two modes offered at start:
- **Quick mode** — one-shot codebase scan, generates inventory, no interaction beyond the initial analysis.
- **Guided mode** — interactive walkthrough per module, user confirms/corrects purpose and sets priority.

### What We Borrow from OpenSpec

| From OpenSpec | How SpecFlow Uses It |
|---|---|
| `openspec init` directory structure | Identical layout: `openspec/config.yaml`, `specs/`, `changes/`, `changes/archive/` |
| Onboard skill's codebase analysis categories | TODO/FIXME, missing tests, type issues, debug artifacts, missing validation, recent git activity |
| Starter task suggestion pattern | Present 2-3 scoped tasks for first `specflow-brainstorm` cycle |
| Graceful exit with resume | Preserve partial inventory if user stops mid-guided-mode |

### What SpecFlow Adds

| SpecFlow Addition | Purpose |
|---|---|
| `PROJECT_INVENTORY.md` | Persistent structural reference for future brainstorm cycles |
| Module-by-module guided walkthrough | User validates AI's inferences, captures institutional knowledge |
| Priority tagging per module | Users know which specs to write first |
| Direct bridge to `specflow-brainstorm` | Starter tasks are phrased as brainstorm prompts |

---

## Process

### Step 1: Check Prerequisites

```
Check: openspec/ directory exists with living specs in openspec/specs/?
├── YES, has specs → Warn: "SpecFlow already initialized with living specs."
│                    Offer: "Re-run inventory to update PROJECT_INVENTORY.md?"
│                    Do NOT overwrite existing specs.
├── YES, but empty → Skip scaffolding, proceed to Step 3.
└── NO             → Proceed to Step 2.
```

### Step 2: Scaffold via OpenSpec

```
Is OpenSpec CLI available? (check: openspec --version)
├── YES → Run: openspec init
│         OpenSpec handles:
│         ├── Tool detection (Claude, Cursor, etc.)
│         ├── Directory creation (openspec/specs/, changes/, changes/archive/)
│         ├── Config creation (openspec/config.yaml)
│         └── Skill/command generation for detected tools
│
└── NO  → Create structure manually (same layout OpenSpec expects):
          mkdir -p openspec/specs
          mkdir -p openspec/changes/archive
          mkdir -p openspec/improvements
          Note: "OpenSpec CLI not found. Created directory structure manually.
                 Install OpenSpec for full CLI integration."
```

Also ensure `openspec/improvements/` exists (SpecFlow-specific, used by `specflow-reflect`).

### Step 3: Choose Mode

Present to user:

> "Project scaffolding complete. How would you like to build the project inventory?"
>
> 1. **Quick mode** — I'll scan the codebase and generate an inventory automatically. Takes about a minute.
> 2. **Guided mode** — I'll walk through each major module with you to confirm purpose, set priority, and capture known issues. Takes 5-15 minutes depending on project size.

### Step 4a: Quick Mode

```
1. Scan codebase
   ├── Project structure
   │   ├── Top-level directories and their apparent purpose
   │   ├── Key entry points (main files, index files, app bootstrapping)
   │   └── Configuration files (build, deploy, CI)
   │
   ├── Major modules / domains
   │   ├── Group by directory or namespace
   │   ├── Infer purpose from file names, exports, and structure
   │   └── Note module boundaries and interdependencies
   │
   ├── Dependencies
   │   ├── Read package.json / requirements.txt / Cargo.toml / go.mod / etc.
   │   ├── Distinguish runtime vs dev dependencies
   │   └── Note any outdated or deprecated packages (if detectable)
   │
   ├── Test coverage
   │   ├── Which modules have test files?
   │   ├── Which modules have NO test files?
   │   └── Test framework and patterns in use
   │
   ├── Codebase health signals (borrowed from OpenSpec onboard)
   │   ├── TODO/FIXME comments (count per module)
   │   ├── Missing error handling patterns
   │   ├── Type issues (e.g., `any` in TypeScript)
   │   ├── Debug artifacts (console.log, print statements)
   │   └── Missing input validation at boundaries
   │
   ├── Recent git activity
   │   ├── Most frequently changed files (last 30 days)
   │   ├── Most active directories
   │   └── Recent commit themes
   │
   └── Build/run commands
       ├── Detect from scripts in package.json, Makefile, etc.
       ├── Test command
       ├── Build command
       └── Dev server command (if applicable)

2. Write openspec/PROJECT_INVENTORY.md (see Artifacts section)

3. Suggest 2-3 starter tasks (see Starter Tasks section)

4. Commit:
   git add openspec/
   git commit -m "specflow: initialize project with inventory"
```

### Step 4b: Guided Mode

```
1. Run same initial scan as Quick mode (silent)

2. Present overview:
   "I found N major modules in this project. I'll walk through each one.
    For each module, I'll share what I inferred and ask you to confirm."

3. For each major module:
   ├── Present:
   │   "Module: [name]
   │    Path: [path]
   │    Files: [count]
   │    Tests: [yes/no, count if yes]
   │    I think this module [inferred purpose]."
   │
   ├── Ask: "Is this correct? What does this module actually do?"
   │   └── Record user's description (replaces AI inference)
   │
   ├── Ask: "Priority for spec coverage?"
   │   ├── High — core business logic, frequently changing, or risky
   │   ├── Medium — important but stable
   │   ├── Low — utility code, rarely changes
   │   └── Skip — no spec needed (e.g., generated code, vendored deps)
   │
   └── Ask: "Any known issues or tech debt here?"
       └── Record as free-text notes

4. Write annotated openspec/PROJECT_INVENTORY.md (see Artifacts section)

5. Suggest 2-3 starter tasks (informed by user's priority picks)

6. Commit:
   git add openspec/
   git commit -m "specflow: initialize project with guided inventory"
```

**Graceful exit during guided mode:** If the user wants to stop mid-walkthrough, save the partial inventory with modules completed so far and mark remaining modules as "not yet reviewed." The user can resume by re-running `specflow-init` in guided mode — it picks up where it left off by checking which modules are already annotated.

---

## Artifacts

### PROJECT_INVENTORY.md

Location: `openspec/PROJECT_INVENTORY.md`

This file is a structural reference, not specs. It does not use RFC 2119 language. It does not make behavioral claims. It catalogs what exists so that future `specflow-brainstorm` cycles have a head start.

#### Quick Mode Format

```markdown
# Project Inventory

> Generated by specflow-init (quick mode) on YYYY-MM-DD.
> This is a structural inventory, not a specification. Use specflow-brainstorm to create living specs.

## Overview

- **Project:** [name from package.json or directory]
- **Language:** [primary language]
- **Framework:** [if applicable]
- **Test framework:** [name, command]
- **Build command:** [command]
- **Dev server:** [command, if applicable]

## Modules

### [module-name]
- **Path:** `src/module-name/`
- **Purpose:** [inferred from structure and naming]
- **Files:** [count]
- **Tests:** [yes/no, location if yes]
- **Health signals:** [TODO count, missing tests, etc.]

[Repeat for each module]

## Dependencies

### Runtime
- [package] — [inferred purpose]

### Development
- [package] — [inferred purpose]

## Codebase Health

| Signal | Count | Hotspots |
|---|---|---|
| TODO/FIXME | N | file1.ts, file2.ts |
| Missing tests | N modules | module-a, module-b |
| Debug artifacts | N | file3.ts |
| Type issues | N | file4.ts |

## Recent Activity (last 30 days)

| Area | Commits | Theme |
|---|---|---|
| src/auth/ | 12 | Token refresh rework |
| src/api/ | 8 | New endpoints |

## Suggested Starter Tasks

1. **[Task title]** — [one sentence description]. Start with: `specflow-brainstorm`
2. **[Task title]** — [one sentence description]. Start with: `specflow-brainstorm`
3. **[Task title]** — [one sentence description]. Start with: `specflow-brainstorm`
```

#### Guided Mode Format

Same structure as Quick mode, plus per-module annotations:

```markdown
### [module-name]
- **Path:** `src/module-name/`
- **Purpose:** [user-confirmed description]
- **Priority:** high / medium / low / skip
- **Files:** [count]
- **Tests:** [yes/no, location if yes]
- **Known issues:** [user-provided notes, if any]
- **Health signals:** [TODO count, missing tests, etc.]
```

---

## Starter Tasks

At the end of both modes, the skill suggests 2-3 concrete, scoped changes that would make good first `specflow-brainstorm` candidates. Selection criteria (borrowed from OpenSpec onboard):

```
Good starter tasks:
├── Small scope (1-3 files, single module)
├── Clear boundaries (doesn't require understanding the whole system)
├── Visible improvement (adds tests, fixes TODOs, improves error handling)
└── In a high-priority or high-activity module (maximum value)

In guided mode, additionally:
├── In a module the user marked as high priority
└── Related to known issues the user mentioned
```

Each starter task is phrased as a brainstorm prompt:

> **Add input validation to the auth module** — The auth middleware accepts tokens without validating format before parsing. This affects 2 files and would be a good candidate for your first spec. Start with: `specflow-brainstorm`

---

## Re-running Init

If `specflow-init` is run on a project that already has `openspec/specs/` with living specs:

```
├── Do NOT touch openspec/specs/ or openspec/changes/
├── Re-scan codebase
├── Regenerate or update openspec/PROJECT_INVENTORY.md
├── Refresh starter task suggestions
└── Commit updated inventory
```

This allows teams to refresh their inventory as the project evolves without disrupting active spec work.

---

## What specflow-init Does NOT Do

- **Does not generate specs.** Specs are written through `specflow-brainstorm` cycles, not guessed from code.
- **Does not make behavioral claims.** The inventory describes structure, not behavior.
- **Does not modify existing code.** Read-only analysis.
- **Does not require OpenSpec CLI.** Works with or without it (manual scaffolding fallback).
- **Does not replace `openspec init`.** Delegates to it when available, supplements it with inventory.

---

## Design Decisions

1. **Delegate to OpenSpec for scaffolding.** OpenSpec already handles directory creation, tool detection, and config. No reason to reimplement.
2. **Inventory is structural, not behavioral.** Generating behavioral specs from code is unreliable and creates a false sense of coverage. The inventory honestly catalogs what exists and lets humans decide what needs specs.
3. **Two modes for different needs.** Quick mode for teams that want to start fast. Guided mode for teams that want to capture institutional knowledge during setup.
4. **Starter tasks bridge to first cycle.** Without them, users finish init and wonder "now what?" Starter tasks provide a concrete next step.
5. **Re-runnable.** Projects change. The inventory should be refreshable without disrupting active spec work.
6. **Graceful degradation.** Works without OpenSpec CLI (manual scaffolding), works without guided mode (quick mode default), works with partial guided walkthrough (resume capability).
