# SpecFlow Init Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Implement the `specflow-init` skill that bootstraps SpecFlow on existing projects by delegating to OpenSpec for scaffolding, scanning the codebase for a structural inventory, and suggesting starter tasks.

**Architecture:** A single SKILL.md file following the existing SpecFlow skill pattern (YAML frontmatter + structured process). The skill has two user-selectable modes (Quick and Guided) that share a common codebase scan and inventory format. Two existing skills (`specflow` meta-guidance and `specflow-brainstorm`) are updated to reference the new init skill and its PROJECT_INVENTORY.md artifact.

**Tech Stack:** Markdown skill with YAML frontmatter, Claude Code plugin system.

---

## File Structure

```
skills/
├── specflow-init/
│   └── SKILL.md              # New: the init/bootstrap skill
├── specflow/
│   └── SKILL.md              # Modify: add init to lifecycle guide
└── specflow-brainstorm/
    └── SKILL.md              # Modify: reference PROJECT_INVENTORY.md in Step 1
```

---

### Task 1: Create the specflow-init skill

**Files:**
- Create: `skills/specflow-init/SKILL.md`

- [ ] **Step 1: Create skill directory**

```bash
mkdir -p skills/specflow-init
```

- [ ] **Step 2: Write the skill file**

Write to `skills/specflow-init/SKILL.md`:

````markdown
---
name: specflow-init
description: "Use when adopting SpecFlow on an existing project for the first time, or when refreshing the project inventory. Scaffolds the openspec/ directory structure and generates a structural inventory of the codebase."
---

# SpecFlow: Init

Bootstrap SpecFlow on an existing project. Delegates to OpenSpec for directory scaffolding, scans the codebase for a structural inventory, and suggests starter tasks for the first `specflow-brainstorm` cycle.

**Announce at start:** "I'm using the specflow-init skill to bootstrap SpecFlow for this project."

## Checklist

You MUST complete these steps in order:

1. **Check prerequisites**
2. **Scaffold directory structure**
3. **Choose mode (Quick or Guided)**
4. **Scan codebase**
5. **Write PROJECT_INVENTORY.md**
6. **Suggest starter tasks**
7. **Commit**

## Process

### Step 1: Check Prerequisites

```
Check: Does openspec/ directory exist?
│
├── YES, with specs in openspec/specs/?
│   └── SpecFlow already initialized.
│       Ask: "Living specs already exist. Would you like to refresh
│             the project inventory (PROJECT_INVENTORY.md)?"
│       ├── YES → Skip to Step 3 (mode choice). Do NOT touch specs/ or changes/.
│       └── NO  → Stop.
│
├── YES, but openspec/specs/ is empty or missing?
│   └── Partially initialized. Skip to Step 3.
│
└── NO
    └── Proceed to Step 2.
```

### Step 2: Scaffold Directory Structure

```
Check: Is OpenSpec CLI available?
Run: openspec --version

├── YES (command succeeds)
│   └── Run: openspec init
│       OpenSpec handles:
│       ├── Tool detection (Claude, Cursor, etc.)
│       ├── Directory creation (openspec/specs/, changes/, changes/archive/)
│       ├── Config creation (openspec/config.yaml)
│       └── Skill/command generation for detected tools
│
└── NO (command not found)
    └── Create structure manually:
        mkdir -p openspec/specs
        mkdir -p openspec/changes/archive
        mkdir -p openspec/improvements
        Tell user: "OpenSpec CLI not found. Created directory structure
                    manually. Install OpenSpec for full CLI integration."
```

Ensure `openspec/improvements/` exists regardless of path taken (SpecFlow-specific, used by `specflow-reflect`).

### Step 3: Choose Mode

Present to user:

> "Project scaffolding complete. How would you like to build the project inventory?
>
> 1. **Quick mode** — I'll scan the codebase and generate an inventory automatically.
> 2. **Guided mode** — I'll walk through each major module with you to confirm purpose, set priority, and capture known issues."

Wait for user's choice before proceeding.

### Step 4: Scan Codebase

Both modes start with the same scan. In Quick mode, results go directly to the inventory. In Guided mode, results are presented to the user for validation.

```
Scan the codebase:
│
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
├── Codebase health signals
│   ├── TODO/FIXME comments (count per module, top hotspots)
│   ├── Missing error handling patterns
│   ├── Type issues (e.g., `any` in TypeScript, untyped parameters)
│   ├── Debug artifacts (console.log, print statements, debugger)
│   └── Missing input validation at system boundaries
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
```

**If Guided mode:** After the scan, walk through each major module with the user:

```
For each module found:
│
├── Present:
│   "Module: [name]
│    Path: [path]
│    Files: [count]
│    Tests: [yes/no, count if yes]
│    I think this module [inferred purpose]."
│
├── Ask: "Is this correct? What does this module actually do?"
│   └── Record user's description (replaces AI inference if provided)
│
├── Ask: "Priority for spec coverage?
│         - High: core business logic, frequently changing, or risky
│         - Medium: important but stable
│         - Low: utility code, rarely changes
│         - Skip: no spec needed (generated code, vendored deps)"
│
└── Ask: "Any known issues or tech debt here?"
    └── Record as free-text notes (optional — user can say 'none')
```

**Graceful exit during guided mode:** If the user wants to stop mid-walkthrough:
- Save partial inventory with modules completed so far
- Mark remaining modules as `**Status:** not yet reviewed`
- Tell user: "Partial inventory saved. Re-run specflow-init in guided mode to continue where you left off."
- On re-entry: check which modules already have user annotations and skip them

### Step 5: Write PROJECT_INVENTORY.md

Save to: `openspec/PROJECT_INVENTORY.md`

**Quick mode format:**

```markdown
# Project Inventory

> Generated by specflow-init (quick mode) on YYYY-MM-DD.
> This is a structural inventory, not a specification.
> Use specflow-brainstorm to create living specs for modules listed here.

## Overview

- **Project:** [name from package.json or directory name]
- **Language:** [primary language]
- **Framework:** [if applicable]
- **Test framework:** [name, command to run]
- **Build command:** [command]
- **Dev server:** [command, if applicable]

## Modules

### [module-name]
- **Path:** `src/module-name/`
- **Purpose:** [inferred from structure and naming]
- **Files:** [count]
- **Tests:** [yes/no, location if yes]
- **Health signals:** [TODO count, missing tests, etc.]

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

1. **[Task title]** — [description]. Start with: `specflow-brainstorm`
2. **[Task title]** — [description]. Start with: `specflow-brainstorm`
3. **[Task title]** — [description]. Start with: `specflow-brainstorm`
```

**Guided mode format** — same as Quick mode, but each module entry includes:

```markdown
### [module-name]
- **Path:** `src/module-name/`
- **Purpose:** [user-confirmed description]
- **Priority:** high / medium / low / skip
- **Files:** [count]
- **Tests:** [yes/no, location if yes]
- **Known issues:** [user-provided notes, or "None noted"]
- **Health signals:** [TODO count, missing tests, etc.]
```

### Step 6: Suggest Starter Tasks

Select 2-3 concrete, scoped changes that would make good first `specflow-brainstorm` candidates.

```
Selection criteria:
├── Small scope (1-3 files, single module)
├── Clear boundaries (doesn't require understanding the whole system)
├── Visible improvement (adds tests, fixes TODOs, improves error handling)
├── In a high-activity or high-priority module
│
│ In guided mode, additionally:
├── In a module the user marked as high priority
└── Related to known issues the user mentioned
```

Present each starter task to the user:

> "Here are 2-3 good candidates for your first SpecFlow cycle:
>
> 1. **[Task title]** — [one sentence why this is a good first task]
> 2. **[Task title]** — [one sentence why this is a good first task]
> 3. **[Task title]** — [one sentence why this is a good first task]
>
> When you're ready, pick one and run `specflow-brainstorm` to start."

These starter tasks are also written into the PROJECT_INVENTORY.md.

### Step 7: Commit

```bash
git add openspec/
git commit -m "specflow: initialize project with inventory"
```

For guided mode:
```bash
git commit -m "specflow: initialize project with guided inventory"
```

## Re-running Init

When `specflow-init` is invoked on a project that already has living specs:

```
├── Do NOT touch openspec/specs/ or openspec/changes/
├── Re-scan codebase
├── Regenerate openspec/PROJECT_INVENTORY.md (overwrite previous)
├── Refresh starter task suggestions
└── Commit updated inventory
```

## After Init

The cycle is complete. Tell the user:

> "SpecFlow is initialized. Your project inventory is at `openspec/PROJECT_INVENTORY.md`.
> Pick a starter task and run `specflow-brainstorm` when you're ready to create your first living spec."

Do NOT automatically invoke any other skill. The user decides when to start their first brainstorm cycle.
````

- [ ] **Step 3: Verify frontmatter is correct**

```bash
head -4 skills/specflow-init/SKILL.md
```

Expected:
```
---
name: specflow-init
description: "Use when adopting SpecFlow on an existing project for the first time, or when refreshing the project inventory. Scaffolds the openspec/ directory structure and generates a structural inventory of the codebase."
---
```

- [ ] **Step 4: Commit**

```bash
git add skills/specflow-init/SKILL.md
git commit -m "feat: add specflow-init skill — bootstrap with codebase inventory"
```

---

### Task 2: Update specflow meta-guidance to include init

**Files:**
- Modify: `skills/specflow/SKILL.md`

The meta-guidance skill needs to reference `specflow-init` as the entry point for new projects and update the lifecycle diagram.

- [ ] **Step 1: Add specflow-init to the lifecycle section**

In `skills/specflow/SKILL.md`, find the `## The Lifecycle` section. Add `specflow-init` as the pre-lifecycle entry point. Replace the lifecycle diagram with one that includes init:

Find this block:
```
```dot
digraph lifecycle {
    rankdir=TB

    trigger [label="User request arrives" shape=doublecircle]
    detect [label="Detect cycle state\n(check artifacts)" shape=diamond]
```

Replace the entire dot diagram (from ````dot` to the closing ` ``` `) with:

```dot
digraph lifecycle {
    rankdir=TB

    trigger [label="User request arrives" shape=doublecircle]
    has_openspec [label="openspec/ exists?" shape=diamond]
    init [label="specflow-init" shape=box]
    detect [label="Detect cycle state\n(check artifacts)" shape=diamond]

    brainstorm [label="specflow-brainstorm" shape=box]
    gate1 [label="Gate 1\nHuman approves design" shape=diamond]
    plan [label="specflow-plan" shape=box]
    gate2 [label="Gate 2\nConditional\n(auto if confidence >= 9)" shape=diamond]
    implement [label="specflow-implement" shape=box]
    gate3 [label="Gate 3\nHuman approves impl" shape=diamond]
    review [label="specflow-review" shape=box]
    gate4 [label="Gate 4\nMerge / keep / discard" shape=diamond]
    archive [label="specflow-archive" shape=box]
    reflect [label="specflow-reflect" shape=box]
    done [label="Cycle complete" shape=doublecircle]

    trigger -> has_openspec
    has_openspec -> init [label="no"]
    has_openspec -> detect [label="yes"]
    init -> detect [label="scaffold +\ninventory done"]

    detect -> brainstorm [label="no artifacts"]
    detect -> plan [label="proposal.md exists,\nno tasks.md"]
    detect -> implement [label="tasks.md exists,\nwork incomplete"]
    detect -> review [label="impl complete\nor PR comments"]
    detect -> archive [label="merge approved"]
    detect -> reflect [label="archived,\nno reflection yet"]

    brainstorm -> gate1
    gate1 -> plan [label="approved"]
    gate1 -> brainstorm [label="revise"]
    plan -> gate2
    gate2 -> implement [label="proceed"]
    gate2 -> plan [label="revise"]
    implement -> gate3
    gate3 -> review [label="approved"]
    gate3 -> brainstorm [label="redesign"]
    gate3 -> plan [label="replan"]
    gate3 -> implement [label="code fix"]
    review -> gate4
    gate4 -> archive [label="merge"]
    gate4 -> done [label="keep / discard"]
    archive -> reflect
    reflect -> done
}
```

- [ ] **Step 2: Add specflow-init to the "Detecting Where You Are" section**

In `skills/specflow/SKILL.md`, find the detection tree that starts with:

```
Check: Does openspec/changes/<feature-name>/ exist?
```

Add a pre-check before it:

```
Check: Does openspec/ directory exist at all?
├── NO  → Project not initialized. Run specflow-init first.
└── YES → Continue to cycle detection below.
```

- [ ] **Step 3: Update Cold Start section to reference init**

In `skills/specflow/SKILL.md`, find the `## Cold Start` section. Update it to mention `specflow-init` as the recommended path:

Replace the current Cold Start section content (after the heading) with:

```markdown
If the project has no `openspec/` directory yet, run `specflow-init` to bootstrap:

- Creates the directory structure (delegates to OpenSpec CLI if available)
- Scans the codebase and generates `openspec/PROJECT_INVENTORY.md`
- Suggests 2-3 starter tasks for the first `specflow-brainstorm` cycle

Alternatively, the directory structure can emerge naturally from the first cycle without init — `specflow-brainstorm` handles missing directories gracefully. But `specflow-init` provides a better starting experience with the project inventory.
```

- [ ] **Step 4: Add specflow-init to the Skill Priority list**

In `skills/specflow/SKILL.md`, find the skill priority list. Add init at the top:

```
0. specflow-init            — first-time setup (before any cycle)
1. specflow-brainstorm      — before any new feature/change (replaces superpowers:brainstorming)
```

- [ ] **Step 5: Commit**

```bash
git add skills/specflow/SKILL.md
git commit -m "feat: update lifecycle guide to include specflow-init"
```

---

### Task 3: Update specflow-brainstorm to reference PROJECT_INVENTORY.md

**Files:**
- Modify: `skills/specflow-brainstorm/SKILL.md`

The brainstorm skill's Step 1 (Load Context from Real Code) should reference the project inventory when available, giving the AI a head start on understanding the codebase.

- [ ] **Step 1: Add inventory reference to Step 1**

In `skills/specflow-brainstorm/SKILL.md`, find Step 1's code block:

```
Read REAL CODE first:
├── Project structure (directories, key files)
```

Add a line before `Project structure`:

```
Read REAL CODE first:
├── Project inventory (openspec/PROJECT_INVENTORY.md, if it exists — gives module map, priorities, and health signals)
├── Project structure (directories, key files)
```

- [ ] **Step 2: Commit**

```bash
git add skills/specflow-brainstorm/SKILL.md
git commit -m "feat: specflow-brainstorm reads project inventory for context"
```

---

### Task 4: Final verification

**Files:**
- Verify: all skill files have correct frontmatter and cross-references

- [ ] **Step 1: Verify all skill files exist**

```bash
ls skills/*/SKILL.md | sort
```

Expected (8 skills now):
```
skills/specflow-archive/SKILL.md
skills/specflow-brainstorm/SKILL.md
skills/specflow-implement/SKILL.md
skills/specflow-init/SKILL.md
skills/specflow-plan/SKILL.md
skills/specflow-reflect/SKILL.md
skills/specflow-review/SKILL.md
skills/specflow/SKILL.md
```

- [ ] **Step 2: Verify all frontmatter names match directory names**

```bash
for f in skills/*/SKILL.md; do
  dir=$(basename $(dirname "$f"))
  name=$(head -3 "$f" | grep "^name:" | sed 's/name: //')
  echo "$dir -> $name"
  if [ "$dir" != "$name" ]; then
    echo "  MISMATCH!"
  fi
done
```

Expected: all match, no mismatches.

- [ ] **Step 3: Verify specflow-init is referenced in meta-guidance**

```bash
grep -c "specflow-init" skills/specflow/SKILL.md
```

Expected: multiple references (lifecycle diagram, detection tree, cold start, priority list).

- [ ] **Step 4: Verify specflow-brainstorm references PROJECT_INVENTORY.md**

```bash
grep "PROJECT_INVENTORY" skills/specflow-brainstorm/SKILL.md
```

Expected: at least one reference in Step 1.

- [ ] **Step 5: Verify clean working tree**

```bash
git status
git log --oneline -5
```

Expected: clean working tree with 3 new commits from this plan.
