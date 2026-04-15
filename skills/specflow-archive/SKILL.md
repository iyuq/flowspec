---
name: specflow-archive
description: "Use when a PR has been merged or the human approves merge at Gate 4 in the specflow-review cycle"
---

# SpecFlow: Archive

Merge delta specs into living specs and archive the change folder, completing the spec lifecycle for a feature.

**Announce at start:** "I'm using the specflow-archive skill to merge deltas into living specs and archive this change."

## Prerequisites

Before starting, verify the merge is complete and artifacts are ready:

```
Check: Code has been merged (or merge approved at Gate 4)?
├── NO  → Merge not approved. Complete specflow-review first. Stop.
└── YES → Continue.

Check: openspec/changes/<feature-name>/ exists (not yet archived)?
├── NO  → Either already archived, or no change folder exists. Stop.
└── YES → Check contents:
    └── specs/ directory has delta spec files?
        ├── NO  → Nothing to merge into living specs. Flag to human.
        └── YES → All prerequisites met. Proceed.
```

If the change folder is already in `openspec/changes/archive/`, this feature has already been archived. Check if specflow-reflect has run — if not, invoke it.

## Inputs

- Real code: the post-merge state of the codebase (merged PR or approved implementation)
- Delta specs: `openspec/changes/<feature-name>/specs/` (ADDED, MODIFIED, REMOVED requirements)
- Living specs: `openspec/specs/` (the current source of truth for what the system should do)

## Checklist

You MUST complete these steps in order:

1. **Verify post-merge state**
2. **Merge delta specs into living specs**
3. **Archive the change folder**
4. **Commit**
5. **Invoke specflow-reflect**

## Process

### Step 1: Verify Post-Merge State

Before touching any specs, confirm that the merged code matches the final delta spec.

```
Verify post-merge state:
├── Run the full test suite
│   └── ALL tests must pass. If any fail → stop and fix before archiving.
├── Read the actual code that was merged
│   └── Walk through each delta spec requirement
│       and confirm the code implements it correctly
├── Compare code behavior to delta spec intent
│   ├── Every ADDED requirement → verify the code adds this behavior
│   ├── Every MODIFIED requirement → verify the code reflects the change
│   └── Every REMOVED requirement → verify the code no longer has this behavior
└── If mismatch detected:
    └── Flag to human before archiving. Do NOT proceed.
        "Mismatch found: [requirement] in delta spec does not match
         merged code. Please resolve before I archive."
```

Do NOT skip this step. Archiving locks the delta into the living spec permanently. A mismatch archived is a mismatch enshrined.

### Step 2: Merge Delta Specs into Living Specs

For each delta spec file in `openspec/changes/<feature-name>/specs/`:

```
For each delta spec file:
├── Identify the corresponding living spec in openspec/specs/
│   └── If no corresponding spec exists → create it
│
├── ADDED requirements
│   └── Append to the relevant section of the living spec
│       Use the same heading structure and RFC 2119 language
│       Place near related requirements for logical grouping
│
├── MODIFIED requirements
│   └── Find the original requirement in the living spec
│       Replace it with the updated version from the delta spec
│       Preserve surrounding context and formatting
│
└── REMOVED requirements
    └── Find the requirement in the living spec
        Delete it entirely (do not comment out, do not mark deprecated)
        If removal creates an empty section → remove the section heading too
```

After merging all delta spec files:

```
Validate merged spec consistency:
├── No duplicate requirements (same thing stated twice)
├── No contradictory requirements (A says MUST, B says MUST NOT)
├── Section structure is clean (no orphaned headings, no empty sections)
├── RFC 2119 language is consistent throughout
└── If inconsistency found → fix it inline and note what was fixed
```

### Step 3: Archive the Change Folder

Move the entire change folder to the archive with a date prefix:

```
Move: openspec/changes/<feature-name>/
  To: openspec/changes/archive/YYYY-MM-DD-<feature-name>/

Preserved contents:
├── proposal.md      — the design doc (point-in-time snapshot)
├── specs/           — the delta specs (what changed and why)
└── tasks.md         — the implementation plan (how it was built)
```

Use today's date for the `YYYY-MM-DD` prefix.

If the archive directory does not exist, create it:
```
mkdir -p openspec/changes/archive/
```

### Step 4: Commit

```bash
git add openspec/specs/ openspec/changes/
git commit -m "spec: archive <feature-name>, update living specs"
```

Replace `<feature-name>` with the actual feature name.

### Step 5: Invoke specflow-reflect

This step is NOT optional. After every archive, invoke `specflow-reflect`.

The reflect skill examines the cycle that just completed and captures lessons. It is the feedback loop that improves the process over time.

> "Archive complete. Invoking specflow-reflect to capture lessons from this cycle."

Invoke `specflow-reflect` immediately.

## Key Principle

After archive, living specs reflect reality. The delta specs have been folded in, the change folder is preserved in the archive for historical reference, and `openspec/specs/` is the single source of truth for what the system should do.

The next brainstorm cycle reads accurate, up-to-date specs. This is the "always updated docs" promise — specs never go stale because every merged change updates them as part of the workflow, not as an afterthought.

## After Archive

The ONLY next step is `specflow-reflect`. Do NOT invoke any other skill. Do NOT skip the reflect step.
