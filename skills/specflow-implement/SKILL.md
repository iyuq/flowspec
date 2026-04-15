---
name: specflow-implement
description: "Use when a specflow-plan has been approved (or auto-approved at confidence >= 9) and openspec/changes/<feature>/tasks.md exists, or when routed from specflow-review for a targeted patch-mode fix"
---

# SpecFlow: Implement

Execute implementation by delegating to Superpowers' TDD, debugging, and verification skills. This skill is intentionally thin — it adds spec-awareness on top of existing execution engines.

## Prerequisites

Check which mode applies and verify the required artifacts exist:

```
FULL MODE — entry from plan:
├── Check: openspec/changes/<feature-name>/tasks.md exists?
│   ├── NO  → No implementation plan. Run specflow-plan first. Stop.
│   └── YES → Continue.
├── Check: openspec/changes/<feature-name>/proposal.md exists?
│   └── (Should exist from brainstorm. If missing, something went wrong.)
└── Check: openspec/changes/<feature-name>/specs/ has delta specs?
    └── (Should exist from brainstorm. If missing, something went wrong.)

PATCH MODE — entry from specflow-review:
├── Check: specific PR comment or feedback was provided?
│   ├── NO  → No fix target. This mode requires a specific comment to address.
│   └── YES → Continue.
└── No tasks.md required. Scope is defined by the comment.
```

If full-mode prerequisites are not met, tell the user which skill to run and stop. Patch mode is only entered via specflow-review routing — never directly.

## Two Modes

### Full Mode (entry from plan)

Used when a complete `tasks.md` plan exists from `specflow-plan`.

**Inputs:**
- Implementation plan: `openspec/changes/<feature-name>/tasks.md`
- Design doc + delta spec for intent reference
- Code was already read and verified during brainstorm + plan phases

**Process:**

```
1. Load plan and begin execution
   ├── Read implementation plan
   ├── Code already read and verified during brainstorm + plan
   ├── Choose execution strategy based on complexity:
   │   ├── Simple (1-3 tasks, single domain, well-understood)
   │   │   └── Use superpowers:executing-plans (inline)
   │   ├── Complex (4+ tasks, multiple domains, novel territory)
   │   │   └── Use superpowers:subagent-driven-development
   │   └── State which you chose and why. Human can override.
   └── Create task tracking for each plan task

2. Execute tasks — DELEGATE to existing Superpowers skills
   ├── superpowers:test-driven-development (red-green-refactor per task)
   ├── superpowers:systematic-debugging (when tests fail unexpectedly)
   ├── superpowers:verification-before-completion (before any "done" claim)
   └── superpowers:dispatching-parallel-agents (when tasks are independent)

3. Self-review after all tasks complete
   ├── Run full test suite — read output, verify all pass
   ├── Does implementation match delta spec requirements?
   ├── Any code written that wasn't in the spec? (scope creep)
   └── Any delta spec requirement NOT implemented?
```

**Gate 3 (full mode only):** Present to human for review.

Human can:
- **Approve** → invoke `specflow-review`
- **Needs redesign** → back to `specflow-brainstorm`
- **Needs replan** → back to `specflow-plan`
- **Needs code fix** → revise and re-verify

### Patch Mode (entry from review for targeted fixes)

Used when `specflow-review` routes a non-trivial PR comment fix here. No full `tasks.md` required.

**Inputs:**
- The specific PR comment or feedback that triggered the fix
- The relevant delta spec (if spec-impact)
- No `tasks.md` required — scope defined by the comment

**Process:**

```
1. Load context for the fix
   ├── Read the actual code being changed
   ├── Read the PR comment / feedback describing the issue
   ├── Read relevant delta spec (if spec was updated by review)
   └── Understand scope: what exactly needs to change and why

2. Execute the fix — same Superpowers delegation
   ├── Write failing test that reproduces the issue
   ├── Implement the fix (TDD red-green-refactor)
   ├── superpowers:verification-before-completion (verify fix + no regressions)
   └── Commit with reference to the PR comment

3. Self-review
   ├── Run full test suite — verify all pass
   ├── Does fix address the specific feedback?
   └── Any unintended side effects?
```

**Patch mode exits back to `specflow-review`** — not Gate 3. The fix was requested during PR review, so it returns to the review loop for the reviewer to verify.

## Key Principles

- This skill is thin: mostly delegation to Superpowers with spec-awareness layered on top.
- Never skip TDD. Failing test first, always.
- Never claim "done" without running verification.
- Full mode → Gate 3 → human reviews.
- Patch mode → back to review loop → no Gate 3.
