---
name: specflow-review
description: "Use when implementation has been human-approved at Gate 3 and you need to create a PR, or when new PR review comments arrive on a SpecFlow-managed PR"
---

# SpecFlow: Review

Create a PR from completed implementation, triage incoming review comments with category-specific routing, and gate the merge decision.

**Announce at start:** "I'm using the specflow-review skill to handle PR review."

## Prerequisites

Before starting, verify the implementation is ready for review:

```
Check: Feature branch has committed implementation?
├── NO  → Implementation incomplete. Run specflow-implement first. Stop.
└── YES → Continue.

Check: openspec/changes/<feature-name>/ has required artifacts?
├── proposal.md exists?     → Should exist from brainstorm.
├── specs/ has delta specs?  → Should exist from brainstorm.
└── tasks.md exists?         → Should exist from plan.
    If any are missing → something went wrong upstream. Flag to human.

Check: Tests pass on the feature branch?
├── NO  → Tests failing. Fix before creating PR. Route back to specflow-implement.
└── YES → All prerequisites met. Proceed.
```

If entering for PR comment triage (re-entry), prerequisites are already met — the PR exists. Proceed directly to Step 2.

## Inputs

- Completed implementation on feature branch
- Design doc: `openspec/changes/<feature-name>/proposal.md`
- Delta specs: `openspec/changes/<feature-name>/specs/`
- Actual diff (what changed vs. base branch)
- PR review comments (when re-entering for comment loop)

## Checklist

You MUST complete these steps in order:

1. **Create PR**
2. **PR Review Comment Loop** (re-enters when comments arrive)
3. **Gate 4 — Human decides merge/keep/discard**

## Process

### Step 1: Create PR

Generate the PR from the completed implementation.

```
1. Generate PR content
   ├── Read the design doc (proposal.md) for intent and context
   ├── Read the delta specs for requirement summary
   ├── Run git diff against base branch — read the actual diff
   ├── Generate title: concise, under 70 chars, describes the change
   └── Generate summary:
       ├── What changed and why (from design doc + diff)
       ├── Key implementation decisions
       ├── Reference delta spec in description:
       │   "Delta spec: openspec/changes/<feature-name>/specs/"
       └── Test coverage summary

2. Push and create PR
   ├── Push feature branch to remote
   ├── Create PR using gh pr create
   │   ├── Title from generated content
   │   ├── Body from generated summary
   │   └── Reference delta spec path in body
   └── Report PR URL to human
```

After PR creation, wait for review comments. The skill re-enters at Step 2 when comments arrive.

### Step 2: PR Review Comment Loop

For EACH incoming comment, follow this process: read actual code first, then triage.

```
For each comment:
├── 1. Read the actual code the comment references
│      Do NOT rely on memory or assumptions — read the file at the line range.
├── 2. Understand what the reviewer is asking for
│      Parse the comment for: what they want changed, why, and what evidence they cite.
├── 3. Verify the reviewer's claim against the code
│      Is their observation correct? Is their suggestion valid?
│      Never blindly agree — verify first.
└── 4. Triage into one of 5 categories (see below)
```

#### Comment Triage Flow

```
digraph comment_triage {
    rankdir=TB

    read_code [label="Read actual code\nat comment location"]
    verify [label="Verify reviewer's\nclaim against code"]
    triage [label="Triage category"]

    trivial [label="(a) Trivial fix\ntypo, style, naming,\nimport order"]
    code_fix [label="(b) Code-only fix\nnon-trivial logic,\nno spec impact"]
    spec_impact [label="(c) Spec impact\nchanges requirements"]
    design_flaw [label="(d) Design flaw\nwrong approach,\narchitectural issue"]
    disagree [label="(e) Disagree\nreviewer is incorrect"]

    fast_track [label="FAST-TRACK:\nfix directly,\nre-verify tests,\npush, respond"]
    implement_patch [label="Route to\nspecflow-implement\npatch mode"]
    assess_risk [label="Assess risk level"]
    flag_human [label="Flag to human:\n'Design change needed.\nRe-enter brainstorm?'"]
    respond_reasoning [label="Respond with\ntechnical reasoning,\ncite code evidence"]

    minor_risk [label="Minor + low risk:\nupdate delta spec,\nfix in review,\nre-verify, respond"]
    major_risk [label="Major OR high risk:\nupdate delta spec,\nroute to implement\npatch mode"]

    read_code -> verify -> triage

    triage -> trivial
    triage -> code_fix
    triage -> spec_impact
    triage -> design_flaw
    triage -> disagree

    trivial -> fast_track
    code_fix -> implement_patch
    spec_impact -> assess_risk
    design_flaw -> flag_human
    disagree -> respond_reasoning

    assess_risk -> minor_risk
    assess_risk -> major_risk

    fast_track -> returns_here [label="push + respond"]
    implement_patch -> returns_here [label="returns when done"]
    minor_risk -> returns_here [label="push + respond"]
    major_risk -> implement_patch
    flag_human -> triage_brainstorm [label="via triage"]

    returns_here [label="Back to\nreview loop"]
    triage_brainstorm [label="Route to\nspecflow-brainstorm"]
}
```

#### (a) Trivial Fix — FAST-TRACK

Typo, style, naming, import order — anything mechanical with zero logic impact.

```
1. Fix directly in the code
2. Re-verify tests pass (run the test suite)
3. Commit and push
4. Respond to the PR comment confirming the fix
```

No routing to `specflow-implement`. No Gate 3 round-trip. Fast-track keeps the review loop tight.

#### (b) Code-Only Fix

Non-trivial logic change that does NOT affect any spec requirement. Examples: refactored algorithm, improved error handling, better edge case coverage.

```
1. Route to specflow-implement in PATCH MODE
   ├── Pass: the specific PR comment describing the issue
   ├── Pass: the relevant code context
   └── Scope: defined by the comment, not a full tasks.md
2. specflow-implement executes TDD fix and returns here
3. Push the fix
4. Respond to the PR comment confirming the fix
```

#### (c) Spec Impact

The comment reveals a change that affects requirements — something the delta spec should reflect.

**First: assess risk level.** Complexity is assessed by risk, not just line count.

The following are ALWAYS "major" regardless of how few lines change:
- Public API change (signatures, contracts, return types)
- Concurrency changes (locking, async flow, race condition fixes)
- Security changes (auth, input validation, encryption, access control)
- Data migration (schema changes, data transformation)
- Multi-file architectural changes (new patterns, restructured modules)

```
IF minor + low risk:
   ├── Update delta spec immediately
   │   └── Add/modify entries in openspec/changes/<feature-name>/specs/
   ├── Fix directly in review (like trivial, but with spec update)
   ├── Re-verify tests pass
   ├── Push
   └── Respond to PR comment, note the spec update

IF major OR high risk:
   ├── Update delta spec immediately
   │   └── Add/modify entries in openspec/changes/<feature-name>/specs/
   ├── Route to specflow-implement in PATCH MODE
   │   ├── Pass: the PR comment + updated delta spec
   │   └── specflow-implement executes TDD fix and returns here
   ├── Push the fix
   └── Respond to PR comment, note the spec update
```

#### (d) Design Flaw

The reviewer identifies a fundamental problem — wrong approach, architectural issue, incorrect abstraction, missing consideration that invalidates the design.

```
1. Do NOT silently fix this in review
2. Flag to human:
   "Design change needed: [describe the flaw].
    This requires rethinking the approach, not a patch.
    Re-enter brainstorm?"
3. Route to specflow-brainstorm via triage
   ├── The previous design doc + delta spec carry forward as context
   └── The reviewer's feedback is input to the next brainstorm cycle
```

Design-level disagreements route through triage, not silently fixed in the review loop.

#### (e) Disagree

After reading the actual code and verifying, you conclude the reviewer's suggestion is incorrect, would introduce a bug, or is based on a misunderstanding.

```
1. NEVER blindly agree with a reviewer
2. Respond with:
   ├── Technical reasoning for why the current code is correct
   ├── Cite specific code evidence (file paths, line numbers, test results)
   ├── If relevant, reference the delta spec requirement being satisfied
   └── Be respectful but firm — "I believe the current approach is correct
       because [evidence]. Here's why the suggested change would [problem]."
3. Let the reviewer respond — they may have context you lack
```

### Step 3: Gate 4 — Human Decides

After all review comments have been addressed and the reviewer is satisfied (or after the initial PR if no comments), present the merge decision to the human.

```
Present options:
├── "All review feedback addressed. PR is ready."
├── Show: summary of changes made during review (if any)
├── Show: current test status
└── Show: any delta spec updates made during review

Human chooses:
├── MERGE
│   └── Invoke specflow-archive
│       Archive merges the delta specs into living specs,
│       cleans up the change folder, and completes the cycle.
│
├── KEEP
│   └── Cycle pauses
│       ├── Branch remains intact
│       ├── Change folder (openspec/changes/<feature-name>/) remains intact
│       ├── PR stays open
│       └── Resume via new triage later
│       "Understood. Branch and change folder preserved. Resume anytime."
│
└── DISCARD
    └── Require typed confirmation
        ├── Prompt: "Type 'discard' to confirm you want to abandon this change."
        ├── Wait for the literal string "discard"
        ├── If confirmed: close PR, note in change folder, do NOT delete branch
        │   (branch preserved for reference, but PR closed)
        └── If not confirmed: return to options
```

## Key Behaviors

- **Never blindly agree** — verify every reviewer claim against actual code first.
- **Accepted comments revealing spec gaps** update the delta spec immediately, before fixing code.
- **Design-level disagreements** route through triage to `specflow-brainstorm`, not silently fixed.
- **Trivial fixes are fast-tracked** — no Gate 3 round-trip, no routing to implement.
- **Major/high-risk fixes** route to `specflow-implement` in patch mode for proper TDD treatment.
- **Complexity is assessed by risk, not just line count** — a one-line public API change is "major."
- **Patch mode returns here** — fixes routed to implement come back to the review loop, not Gate 3.
- **Delta spec stays current** — any review feedback that changes requirements is reflected in specs before code.
