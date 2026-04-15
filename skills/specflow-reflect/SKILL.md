---
name: specflow-reflect
description: "Use immediately after specflow-archive completes — this is mandatory, never skipped. Do not use independently."
---

# SpecFlow: Reflect

Analyze the completed development cycle and generate curated improvement suggestions. This is the final skill in every SpecFlow cycle — it always runs after archive, not optional.

**Announce at start:** "I'm using the specflow-reflect skill to analyze this cycle and generate improvement suggestions."

<HARD-GATE>
NEVER auto-apply improvement suggestions to any skill, workflow, or process file. Suggestions are proposals for human evaluation only. They are saved as pending review and never acted upon automatically.
</HARD-GATE>

## Prerequisites

Before starting, verify the archive is complete:

```
Check: openspec/changes/archive/YYYY-MM-DD-<feature-name>/ exists?
├── NO  → Archive not complete. Run specflow-archive first. Stop.
└── YES → Check contents:
    ├── proposal.md exists?  → Design decisions for analysis.
    ├── specs/ exists?       → Delta specs for coverage review.
    └── tasks.md exists?     → Plan for comparison with actual execution.
    If any are missing → archive is incomplete. Flag to human.

Check: openspec/improvements/YYYY-MM-DD-<feature-name>.md already exists?
├── YES → Reflection already completed for this feature. Stop.
└── NO  → Proceed with reflection.
```

## Inputs

- Archived change folder: `openspec/changes/archive/YYYY-MM-DD-<feature-name>/`
- Git history for the feature branch (commits, PR comments, review rounds)
- Conversation history (where AI struggled, what got revised, how many review cycles)
- Real code (final state vs. what was originally planned in proposal.md and tasks.md)

## Checklist

You MUST complete these steps in order:

1. **Analyze the cycle**
2. **Generate improvement suggestions**
3. **Apply high bar filter**
4. **Save surviving suggestions**

## Process

### Step 1: Analyze the Cycle

Read the archived change folder, git history, and conversation context. Build a complete picture of how the cycle went.

**What went well?**

```
├── Questions that saved time
│   └── Brainstorm questions that prevented wrong-direction implementation
├── Design decisions that survived
│   └── Choices from proposal.md that made it to final code unchanged
├── Tasks that completed without revision
│   └── Plan tasks that executed cleanly on the first attempt
├── Accurate confidence assessments
│   └── Plan confidence scores that matched actual execution difficulty
└── Clean review cycles
    └── PRs that passed review with zero or minimal comments
```

**What went badly?**

```
├── Questions AI should have asked but didn't
│   └── Missing questions that led to rework or wrong assumptions
├── Questions AI asked but could have self-answered
│   └── Questions where the answer was in the code, specs, or git history
├── Design decisions overturned
│   └── Choices from proposal.md that were rejected or significantly revised
├── Plan steps that were wrong or incomplete
│   └── Tasks that needed rewriting, reordering, or were missing entirely
├── PR comments revealing missed requirements
│   └── Review feedback that caught things the spec or plan should have covered
├── Spec drift discovered late
│   └── Disagreements between code and specs found during implementation
│       rather than during brainstorm's Step 2
└── Any other friction points
    └── Build failures, dependency issues, test gaps, scope creep
```

**For each problem identified:** determine the root cause. Not the symptom ("test failed") but the actual cause ("delta spec omitted the error case for empty input, so no test was written for it").

### Step 2: Generate Improvement Suggestions

For each problem from Step 1, draft a concrete improvement suggestion. Each suggestion MUST be:

- **Specific** — not "be more careful" or "read code more thoroughly"
- **Actionable** — a concrete process change that can be described precisely
- **Justified** — grounded in evidence from THIS cycle, not hypothetical scenarios

**Format each suggestion as:**

```
### Suggestion: [Short title]

**What:** [Precise description of the process change]

**Why:** [What problem this would solve]

**Evidence:** [Specific reference to what happened in THIS cycle —
             name the file, commit, PR comment, or conversation moment]

**Impact:** [high / medium / low]
  - High: Would have prevented significant rework (multi-task redo, design reversal)
  - Medium: Would have saved meaningful time (one task redo, extra review cycle)
  - Low: Would have been a minor convenience
```

### Step 3: Apply High Bar Filter

Every suggestion must pass ALL THREE of these tests. If it fails any one, discard it.

```
For each suggestion:
├── Test 1: Would this have prevented a REAL problem?
│   └── The problem must have actually happened in this cycle.
│       Hypothetical problems ("this could have gone wrong") do not count.
│       FAIL → discard.
│
├── Test 2: Is this generalizable?
│   └── Would this apply to future cycles, not just this one-off situation?
│       If the problem was caused by unique circumstances unlikely to recur,
│       the suggestion is not worth codifying.
│       FAIL → discard.
│
└── Test 3: Is this NOT already covered by existing process?
    └── Check the existing specflow skills and superpowers skills.
        If the existing process already handles this and the problem was
        just a failure to follow it, the fix is adherence, not a new rule.
        FAIL → discard.
```

**Be harsh.** Most cycles produce 0-2 surviving suggestions. That is correct. A cycle that produces zero suggestions is a sign that the process worked well, not that the analysis was lazy. Do not lower the bar to produce output.

Log each discarded suggestion and which test it failed, so the reasoning is transparent.

### Step 4: Save Surviving Suggestions

If any suggestions survive the filter:

**Save to:** `openspec/improvements/YYYY-MM-DD-<feature-name>.md`

```markdown
---
status: pending human review
feature: <feature-name>
date: YYYY-MM-DD
cycle-archive: openspec/changes/archive/YYYY-MM-DD-<feature-name>/
---

# Improvement Suggestions: <feature-name>

## Cycle Summary

[2-3 sentences: what was built, how many review rounds, overall assessment]

## Surviving Suggestions

[Each suggestion in the format from Step 2, numbered]

## Discarded Suggestions

[Each discarded suggestion with one line: title + which filter test it failed]
```

Mark as: `status: pending human review`

Suggestions are NOT auto-applied to any skill or workflow.

Commit the file:

```bash
git add openspec/improvements/YYYY-MM-DD-<feature-name>.md
git commit -m "reflect: improvement suggestions for <feature-name>"
```

If zero suggestions survive the filter, save a minimal file noting that the cycle produced no actionable improvements (this is a valid and expected outcome), and commit it.

## What Happens Next

The cycle is complete. Human reviews the suggestions independently, on their own timeline.

```
Human reviews each suggestion:
├── Accept → becomes a new feature request, enters triage
│   └── Eventually flows through brainstorm → plan → implement like any other change
├── Reject → delete the suggestion (or the whole file if all rejected)
│   └── No action needed. The process is fine as-is.
└── Defer → leave for later review
    └── Suggestions accumulate in openspec/improvements/ until reviewed
```

Do NOT prompt the human to review immediately. Do NOT follow up. The file exists; they will find it. The cycle is done.
