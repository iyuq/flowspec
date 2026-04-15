---
name: specflow
description: "Use when starting any conversation in a project that uses OpenSpec living specs (openspec/ directory exists or will be created). Establishes the SpecFlow lifecycle and helps detect where you are in an active cycle."
---

# SpecFlow: Lifecycle Guide

This skill establishes how the SpecFlow skill suite works. Load it at session start for any project using OpenSpec living specifications.

<SUBAGENT-STOP>
If you were dispatched as a subagent to execute a specific task, skip this skill.
</SUBAGENT-STOP>

## When to Use SpecFlow vs Raw Superpowers

SpecFlow **replaces** the Superpowers brainstorming → writing-plans pipeline when the project uses OpenSpec living specs. It adds spec-awareness on top of Superpowers' execution engine.

```
Project has openspec/ directory (or will create one)?
├── YES → Use SpecFlow skills for the lifecycle
│         (SpecFlow delegates to Superpowers for TDD, debugging, verification)
└── NO  → Use raw Superpowers skills directly
```

**SpecFlow skills that replace Superpowers equivalents:**

| SpecFlow skill | Replaces | Why |
|---|---|---|
| `specflow-brainstorm` | `superpowers:brainstorming` | Adds delta spec generation, drift detection, spec-aware design |
| `specflow-plan` | `superpowers:writing-plans` | Adds confidence gating with objective prerequisites, spec coverage mapping |

**SpecFlow skills with no Superpowers equivalent (new logic):**
- `specflow-review` — PR comment triage with spec awareness
- `specflow-archive` — delta merge into living specs
- `specflow-reflect` — curated improvement suggestions

**Superpowers skills used unchanged during SpecFlow execution:**
- `superpowers:test-driven-development` — red-green-refactor per task
- `superpowers:systematic-debugging` — when tests fail unexpectedly
- `superpowers:verification-before-completion` — before any "done" claim
- `superpowers:dispatching-parallel-agents` — when tasks are independent
- `superpowers:using-git-worktrees` — isolated workspace for feature work
- `superpowers:executing-plans` / `superpowers:subagent-driven-development` — plan execution engines

## The Lifecycle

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

Each gate requires human approval. Skills produce artifacts that the next skill consumes.

## Detecting Where You Are in a Cycle

When entering a conversation, check for existing artifacts to determine the current state:

```
Check: Does openspec/ directory exist at all?
├── NO  → Project not initialized. Run specflow-init first.
└── YES → Continue to cycle detection below.

Check: Does openspec/changes/<feature-name>/ exist?
│
├── NO  → No active cycle. New work starts with specflow-brainstorm.
│
└── YES → Check contents:
    │
    ├── Has proposal.md but NO tasks.md?
    │   └── Design approved, needs planning → specflow-plan
    │
    ├── Has tasks.md, but implementation is incomplete?
    │   └── Plan exists, needs execution → specflow-implement
    │
    ├── Implementation complete on branch, no PR yet?
    │   └── Ready for review → specflow-review
    │
    ├── PR exists with unresolved comments?
    │   └── In review loop → specflow-review (Step 2)
    │
    ├── PR merged or merge approved at Gate 4?
    │   └── Needs archiving → specflow-archive
    │
    └── Folder already in archive/?
        └── Check openspec/improvements/ for reflection output.
            ├── Reflection exists → Cycle complete.
            └── No reflection → specflow-reflect
```

When resuming a paused cycle ("Keep Branch" from Gate 4), read the existing artifacts and route to the appropriate skill. The change folder and branch remain intact.

## Cold Start

If the project has no `openspec/` directory yet, run `specflow-init` to bootstrap:

- Creates the directory structure (delegates to OpenSpec CLI if available)
- Scans the codebase and generates `openspec/PROJECT_INVENTORY.md`
- Suggests 2-3 starter tasks for the first `specflow-brainstorm` cycle

Alternatively, the directory structure can emerge naturally from the first cycle without init — `specflow-brainstorm` handles missing directories gracefully. But `specflow-init` provides a better starting experience with the project inventory.

## Skill Priority

When multiple skills could apply, SpecFlow skills take precedence over their Superpowers equivalents:

```
0. specflow-init            — first-time setup (before any cycle)
1. specflow-brainstorm   — before any new feature/change (replaces superpowers:brainstorming)
2. specflow-plan         — only after Gate 1 approval
3. specflow-implement    — only after Gate 2 approval (or auto-proceed)
4. specflow-review       — only after Gate 3 approval, or when PR comments arrive
5. specflow-archive      — only after Gate 4 merge decision
6. specflow-reflect      — only after archive completes (mandatory)
```

Superpowers process skills (TDD, debugging, verification) are used **within** specflow-implement, not as alternatives to the SpecFlow lifecycle.
