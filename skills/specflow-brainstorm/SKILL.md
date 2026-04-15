---
name: specflow-brainstorm
description: "You MUST use this before any new feature, change, or design work in a project with OpenSpec living specs. Replaces superpowers:brainstorming when OpenSpec is in use. Also use when triage routes here from PR feedback or spec drift."
---

# SpecFlow: Brainstorm

Spec-aware brainstorming that reads real code and living OpenSpec specs before asking questions, then produces a design doc with delta specifications.

**Announce at start:** "I'm using the specflow-brainstorm skill to explore this change."

<HARD-GATE>
Do NOT write any implementation code, create any implementation plan, or invoke any implementation skill until you have presented the design + delta spec and the human has approved it. This applies to EVERY change regardless of perceived simplicity.
</HARD-GATE>

## Source of Truth Hierarchy

```
1. Code        — what actually exists and runs (current reality)
2. Living specs — what the system should do (approved intent)
3. Design docs  — what we decided and why (point-in-time snapshots)
```

To understand what the system **currently does** → read code. Code is reality.
To understand what the system **should do** → read specs. Specs are approved intent.
When they disagree: the disagreement is either a **bug** (code wrong, spec correct) or **drift** (code evolved, spec stale). Drift detection determines which, or flags to a human when unclear.

## Checklist

You MUST complete these steps in order:

1. **Load context from real code first**
2. **Load living specs and detect drift**
3. **Ask clarifying questions (0-7, human-judgment only)**
4. **Propose 2-3 approaches with trade-offs**
5. **Write design doc**
6. **Generate delta spec**
7. **Self-review**
8. **Gate 1 — present to human for approval**

## Process

### Step 1: Load Context from Real Code

Read the actual codebase BEFORE anything else. Code is the highest-authority source.

```
Read REAL CODE first:
├── Project inventory (openspec/PROJECT_INVENTORY.md, if it exists — gives module map, priorities, and health signals)
├── Project structure (directories, key files)
├── Relevant source files for the area being changed
├── Existing tests (what's tested, what patterns are used)
├── Recent git history (what changed recently, who changed it)
├── Dependencies and configuration
└── Build/run commands that work today
```

Do not skip this. Do not skim. Read the actual files. Your design quality is bounded by how well you understand the current code.

### Step 2: Load Living Specs and Detect Drift

**Cold start:** If `openspec/specs/` does not exist or is empty, this is a greenfield project with no living specs yet. Note this, skip drift detection, and proceed to Step 3. The directory structure emerges naturally from the first full cycle — `specflow-archive` creates `openspec/specs/` when merging the first deltas.

```
Read openspec/specs/ (living specs):
├── All specs relevant to the area being changed
└── Adjacent specs that might be affected

COMPARE code reality vs spec intent:
├── Code correct, spec outdated?
│   └── Note: will add MODIFIED entry to delta spec to heal the drift
├── Spec correct, code buggy?
│   └── Note: will add task to fix the code
└── Unclear which is correct?
    └── Note: will flag to human at Gate 1
```

If re-entering from PR feedback or triage:
- Read the previous design doc + the feedback that triggered re-entry
- Context = code reality + spec intent + drift notes + prior feedback

### Step 3: Clarifying Questions

**BEFORE asking any question, try to answer it yourself:**

```
For each potential question:
├── Can I find the answer in the code?        → Read the code. Don't ask.
├── Can I find the answer in specs or docs?    → Read them. Don't ask.
├── Can I find the answer in git history?      → Check commits and PRs. Don't ask.
├── Can I find the answer in tests?            → Read test cases. Don't ask.
├── Can I find the answer in config or deps?   → Read them. Don't ask.
└── Only if the answer requires HUMAN JUDGMENT → Ask it.
```

**Rules:**
- ONE question per message. Wait for the answer before asking the next.
- Minimum: 0 questions (if confident after reading code + specs)
- Maximum: 7 questions (hard ceiling — if you need more, you haven't read enough code)
- Only ask about:
  - Business priorities and trade-offs
  - User preferences
  - Ambiguous requirements that code cannot clarify
  - Organizational context the codebase does not reveal
- NEVER ask about:
  - Code structure, patterns, APIs, or existing behavior (read the code instead)
  - Things git history or test cases already answer
- If re-entry: skip questions already answered in the previous cycle

After self-research + any human-judgment questions → proceed to approaches.

### Step 4: Propose 2-3 Approaches

- Present 2-3 different approaches with trade-offs for each
- Lead with your recommended approach and explain why
- Be specific: name the files, patterns, and dependencies each approach would touch
- Human picks one

### Step 5: Write Design Doc

- Location: `openspec/changes/<feature-name>/proposal.md`
- Sections scaled to complexity:
  - Architecture
  - Components
  - Data Flow
  - Error Handling
  - Testing
- Brief sections for straightforward aspects, detailed for nuanced ones
- References delta specs in `specs/` but does NOT duplicate their content
  - e.g., "See `specs/` for full delta requirements"

### Step 6: Generate Delta Spec

```
Save to: openspec/changes/<feature-name>/specs/
         (this is the SOLE SOURCE OF TRUTH for delta requirements)

proposal.md references these files but NEVER duplicates them.

Format per spec file:
├── ## ADDED Requirements
│   └── New functionality using RFC 2119 language
│       (MUST, SHALL, SHOULD, MAY, MUST NOT, SHALL NOT, SHOULD NOT)
├── ## MODIFIED Requirements
│   └── Changed behaviors with before/after clarity
│       Include drift corrections identified in Step 2
└── ## REMOVED Requirements
    └── Deprecated features and behaviors
```

Every design decision that constrains implementation MUST appear in a delta spec. If it's only in `proposal.md`, it will be lost when specs are archived.

### Step 7: Self-Review

After writing both the design doc and delta specs, review with fresh eyes:

```
├── Placeholder scan
│   └── Any TBD, TODO, "implement later", vague requirements? Fix them.
├── Internal consistency
│   └── Does architecture in proposal.md match the delta spec requirements?
├── Scope check
│   └── Is this focused enough for a single implementation plan?
│       If not, decompose into sub-features now.
├── Ambiguity check
│   └── Could any requirement be interpreted two different ways?
│       Pick one interpretation and make it explicit.
└── Delta spec completeness
    └── Every design decision in proposal.md reflected in specs/?
        If something is only in proposal.md, move it to a delta spec.
```

Fix issues inline. No separate review pass needed — just fix and move on.

### Step 8: Gate 1 — Human Approval

Present the design + delta spec to the human:

> "Design and delta spec ready at `openspec/changes/<feature-name>/`. Here's what I'm proposing to build and what specs will change. Please review and approve, request changes, or reject."

Wait for the human's response:
- **Approved** → invoke `specflow-plan`
- **Revise** → return to the relevant step, incorporate feedback
- **Reject** → stop. Do not proceed.

## Spec Drift Detection

When Step 2 finds code and specs disagree:

```
If code != spec:
├── Code is correct, spec is outdated?
│   └── Add MODIFIED entry to delta spec — heals the drift
├── Spec is correct, code is buggy?
│   └── Add fix task — code needs to match approved intent
└── Unclear which is correct?
    └── Flag to human at Gate 1 — requires human judgment
```

Living specs heal naturally as a side effect of every feature cycle. Drift detected during brainstorm is corrected in the delta spec, merged into living specs at archive.

## After Approval

The ONLY next step is `specflow-plan`. Do NOT invoke any other skill. Do NOT start writing implementation code. Do NOT create tasks or plans directly.

`specflow-plan` takes the approved design + delta spec and produces a grounded implementation plan.
