---
name: specflow-plan
description: "Use when a specflow-brainstorm design has been approved at Gate 1 and openspec/changes/<feature>/proposal.md exists with delta specs"
---

# SpecFlow: Plan

Write a comprehensive implementation plan grounded in real code, with confidence-based gating for human review.

**Announce at start:** "I'm using the specflow-plan skill to create the implementation plan."

## Inputs

- Approved design doc: `openspec/changes/<feature-name>/proposal.md`
- Delta specs: `openspec/changes/<feature-name>/specs/`
- Living specs: `openspec/specs/` (for full context)
- Real code: every file the plan will reference

## Checklist

You MUST complete these steps in order:

1. **Load context from real code**
2. **Write implementation plan**
3. **Self-assess confidence (0-10)**
4. **Self-review**
5. **Gate 2: Conditional human review**

## Prerequisites

Before starting, verify the required artifacts from specflow-brainstorm exist:

```
Check: openspec/changes/<feature-name>/ exists?
├── NO  → No approved design. Tell the user to run specflow-brainstorm first. Stop.
└── YES → Check contents:
    ├── proposal.md exists?
    │   ├── NO  → Design incomplete. Run specflow-brainstorm first. Stop.
    │   └── YES → Continue.
    └── specs/ directory has delta spec files?
        ├── NO  → Delta specs missing. Run specflow-brainstorm first. Stop.
        └── YES → All prerequisites met. Proceed.
```

If prerequisites are not met, tell the user which skill to run and stop. Do not attempt to proceed without approved design artifacts.

## Process

### Step 1: Load Context from Real Code

Read the actual code BEFORE writing any plan steps. The plan must be grounded in reality, not assumptions.

```
Read REAL CODE that will be modified:
├── Every file the plan will touch — read fully, not skimmed
│   └── If a file doesn't exist, it must be marked "create new" in the plan
├── Interfaces/types the new code will interact with
│   └── Copy exact signatures — do not paraphrase or guess
├── Existing test patterns (match project style)
│   └── Find 2-3 test files in the same area; note test framework,
│       assertion style, fixture patterns, naming conventions
└── Build/run commands (what works today)
    └── Find the actual test command (e.g., pytest, npm test, cargo test)
        and verify it runs successfully before planning

GROUND the plan in code reality:
├── File paths must exist (or explicitly marked "create new")
├── Imports/dependencies must be real (grep for actual import statements)
├── API signatures must match actual code (not documentation, not memory)
└── Test patterns must match project conventions (not generic examples)
```

Read the design doc (`openspec/changes/<feature-name>/proposal.md`), delta specs (`openspec/changes/<feature-name>/specs/`), and relevant living specs (`openspec/specs/`).

If re-entering from feedback, read the previous plan and the feedback that triggered re-entry.

### Step 2: Write Implementation Plan

Save to: `openspec/changes/<feature-name>/tasks.md`

**Task structure (Superpowers-level detail):**

```
Each task:
├── Bite-sized steps (2-5 minutes each)
│   ├── "Write the failing test" — a step
│   ├── "Run it to verify it fails" — a step
│   ├── "Implement the minimal code" — a step
│   ├── "Run tests to verify they pass" — a step
│   └── "Commit" — a step
├── Exact file paths
│   ├── Modify: src/auth/middleware.ts:45-62
│   ├── Create: src/auth/token-validator.ts
│   └── Test: tests/auth/token-validator.test.ts
├── Complete code blocks (every code step shows the actual code)
├── TDD flow per task
│   └── Write failing test → verify fails → implement → verify passes → commit
├── No placeholders
│   ├── NOT: "TBD", "TODO", "implement later"
│   ├── NOT: "add appropriate error handling"
│   ├── NOT: "write tests for the above" (without actual test code)
│   └── NOT: "handle edge cases" (which ones? show the code)
├── No cross-references that skip content
│   └── NOT: "similar to Task N" (repeat the code — tasks may be read out of order)
└── Spec coverage check
    └── Every delta requirement maps to at least one task
        If a delta requirement has no task → add the task
        If a task maps to no delta requirement → question whether it belongs
```

**Plan document header:**

```markdown
# [Feature Name] Implementation Plan

> **For agentic workers:** Use specflow-implement to execute this plan.

**Goal:** [One sentence]

**Architecture:** [2-3 sentences about approach]

---
```

**Task format:**

````markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/new-file.ts`
- Modify: `exact/path/to/existing.ts:45-62`
- Test: `tests/exact/path/to/test-file.test.ts`

- [ ] **Step 1: Write the failing test**

```typescript
describe('TokenValidator', () => {
  it('rejects expired tokens', () => {
    const result = validateToken(expiredToken);
    expect(result.valid).toBe(false);
    expect(result.reason).toBe('TOKEN_EXPIRED');
  });
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `npm test -- tests/auth/token-validator.test.ts`
Expected: FAIL — `validateToken is not defined`

- [ ] **Step 3: Write minimal implementation**

```typescript
export function validateToken(token: string): ValidationResult {
  const decoded = decodeToken(token);
  if (decoded.exp < Date.now() / 1000) {
    return { valid: false, reason: 'TOKEN_EXPIRED' };
  }
  return { valid: true, reason: null };
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `npm test -- tests/auth/token-validator.test.ts`
Expected: PASS

- [ ] **Step 5: Commit**

```bash
git add src/auth/token-validator.ts tests/auth/token-validator.test.ts
git commit -m "feat: add token expiry validation"
```
````

### Step 3: Self-Assess Confidence (0-10)

Rate your confidence that the plan is correct and complete enough to execute without human intervention.

**Objective prerequisites for 9+ (ALL must pass):**

```
├── 100% delta spec requirements have 1:1 mapping to plan tasks
│   └── Check: walk through each delta spec requirement, point to its task
├── No net-new external dependencies introduced
│   └── Check: does the plan add any package not already in the project?
├── All referenced file paths verified to exist in code
│   └── Check: every "Modify:" path was read in Step 1
│              every "Create:" path is in a directory that exists
├── Pattern is well-established in codebase (not novel architecture)
│   └── Check: can you point to 2+ existing examples of this pattern?
└── If ANY prerequisite fails → confidence capped at 8
    └── No exceptions. A single failed prerequisite means human review required.
```

**Additional factors (for scores 0-8):**

```
├── Any ambiguity being interpreted? (lower confidence)
├── Technical risk or uncertainty? (lower confidence)
├── Well-understood pattern or novel territory? (novel = lower)
└── How much code was read vs. assumed? (assumptions = lower)
```

**Output format:** `"Confidence: N/10 — [one sentence reason]"`

Examples:
- `"Confidence: 9/10 — All delta specs mapped, paths verified, follows established repository pattern for adding new validators."`
- `"Confidence: 7/10 — New external dependency (redis) required for caching layer; no existing pattern for cache invalidation in this codebase."`
- `"Confidence: 5/10 — Novel architecture (event sourcing) with no existing examples in the codebase; multiple ambiguous requirements interpreted."`

### Step 4: Self-Review

Run this checklist yourself before presenting to anyone:

```
├── Spec coverage mapping
│   └── For each delta spec requirement, name the task that implements it
│       Any requirement without a task? → add the task
├── Placeholder scan
│   └── Search the plan for: TBD, TODO, "implement later", "fill in",
│       "add appropriate", "similar to Task", "handle edge cases"
│       Any found? → replace with actual content
├── Type/interface consistency
│   └── Does a function called createUser() in Task 2 match the
│       signature used in Task 5? Are property names consistent?
│       Any mismatch? → fix it
└── Task independence
    └── Can each task be committed separately without breaking the build?
        Does any task depend on uncommitted work from another task?
        Any dependency? → reorder or merge tasks
```

Fix issues inline. No separate review pass needed.

### Step 5: Gate 2 — Conditional Human Review

```
IF confidence >= 9:
│   ALL objective prerequisites passed.
│   Log reasoning:
│     "Confidence 9/10 — [reason]. All objective prerequisites met.
│      Auto-proceeding to specflow-implement."
│   → Invoke specflow-implement (full mode)
│
IF confidence < 9:
│   Present to human:
│     1. The complete plan (tasks.md)
│     2. Confidence score
│     3. Reasoning (which prerequisites failed, what uncertainty exists)
│     4. Specific questions if any ambiguity drove the score down
│
│   "My confidence is N/10 because [reason]. Please review the plan."
│
│   Wait for human response:
│   ├── Approved → invoke specflow-implement (full mode)
│   ├── Revise → go back to the relevant step, re-assess confidence
│   └── Reject → stop
```

## After Approval

The ONLY next step is `specflow-implement`. Do NOT invoke any other skill.
