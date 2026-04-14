# SpecFlow Design Specification

> A skill suite that bridges OpenSpec's living documentation with Superpowers' disciplined execution workflow.

## Problem

AI coding assistants face two gaps that existing frameworks solve independently:

1. **Context decay.** Specs and design docs become stale the moment code changes. OpenSpec solves this with living specifications that evolve through delta-and-archive cycles.
2. **Execution discipline.** Without enforced workflow (TDD, systematic debugging, verification), AI produces code that "looks right" but breaks subtly. Superpowers solves this with rigid skill-based process enforcement.

Neither framework covers both. SpecFlow bridges them.

## Approach

**Approach 2: Enhanced Workflow** — a suite of 6 skills that extends Superpowers with OpenSpec concepts. Each skill owns a specific phase, delegates unchanged work to existing frameworks, and adds new logic only where gaps exist.

### Source of Truth Hierarchy

```
1. Code       — what actually exists and runs (highest authority for CURRENT STATE)
2. Living specs — what the system should do (authority for APPROVED INTENT)
3. Design docs  — what we decided and why (point-in-time snapshots)
```

**Arbitration when code and spec disagree:**
- To understand what the system **currently does** → read code. Code is reality.
- To understand what the system **should do** → read specs. Specs are approved intent.
- When they disagree, both facts matter: code tells you the current state, spec tells you the desired state. The disagreement is either a **bug** (code is wrong, spec is correct) or **spec drift** (code evolved, spec is stale). Drift detection (see below) determines which, or flags to a human when unclear.

### Relationship Between Frameworks

- **OpenSpec owns:** living spec storage (`openspec/specs/`), delta spec format (ADDED/MODIFIED/REMOVED), change folder structure, archive and merge mechanics.
- **Superpowers owns:** TDD (red-green-refactor), systematic debugging, verification before completion, subagent-driven development, dispatching parallel agents, git worktree management.
- **SpecFlow owns:** spec-aware brainstorming, delta spec generation, confidence-based plan gating, PR comment triage and spec updates, reflection pipeline, cycle orchestration.

SpecFlow never reimplements what either framework already does well.

---

## Lifecycle

### Looping Workflow

```dot
digraph specflow {
    // Entry / exit
    "New feature, PR feedback,\naccepted improvement,\nor spec drift detected" [shape=doublecircle];
    "Cycle complete" [shape=doublecircle];

    // Triage (orchestrator-level logic, not a standalone skill)
    "Read actual code + specs" [shape=box];
    "What kind of change?" [shape=diamond];

    // Skills (actions)
    "specflow:brainstorm\n(read code, 0-7 Qs,\ndesign + delta spec)" [shape=box];
    "specflow:plan\n(write tasks.md,\nassess confidence)" [shape=box];
    "specflow:implement\n(delegate to Superpowers:\nTDD, debug, verify)" [shape=box];
    "specflow:review\n(create PR, triage\nreview comments)" [shape=box];
    "specflow:archive\n(merge deltas into\nliving specs)" [shape=box];
    "specflow:reflect\n(generate improvement\nsuggestions, high bar filter)" [shape=box];

    // Gates (decisions)
    "Gate 1: Human approves\ndesign + delta spec?" [shape=diamond];
    "Gate 2: Confidence >= 9?" [shape=diamond];
    "Gate 2b: Human approves plan?" [shape=diamond];
    "Gate 3: Human approves\nimplementation?" [shape=diamond];
    "Comment type?" [shape=diamond];
    "Fix complexity?" [shape=diamond];
    "Gate 4: Human decides\nmerge / keep / discard?" [shape=diamond];

    // States
    "PR comments arrive" [shape=ellipse];
    "Branch paused\n(resume via new triage)" [shape=ellipse];
    "Suggestions saved to\nopenspec/improvements/" [shape=ellipse];

    // Warnings
    "NEVER auto-apply\nimprovement suggestions" [shape=octagon, style=filled, fillcolor=red, fontcolor=white];

    // === FLOW ===

    // Entry → Triage
    "New feature, PR feedback,\naccepted improvement,\nor spec drift detected" -> "Read actual code + specs";
    "Read actual code + specs" -> "What kind of change?";

    // Triage routing
    "What kind of change?" -> "specflow:brainstorm\n(read code, 0-7 Qs,\ndesign + delta spec)" [label="affects WHAT\nsystem should do"];
    "What kind of change?" -> "specflow:plan\n(write tasks.md,\nassess confidence)" [label="affects HOW\nwe build it"];
    "What kind of change?" -> "specflow:implement\n(delegate to Superpowers:\nTDD, debug, verify)" [label="affects only\nthe CODE"];

    // Brainstorm → Gate 1
    "specflow:brainstorm\n(read code, 0-7 Qs,\ndesign + delta spec)" -> "Gate 1: Human approves\ndesign + delta spec?";
    "Gate 1: Human approves\ndesign + delta spec?" -> "specflow:plan\n(write tasks.md,\nassess confidence)" [label="approved"];
    "Gate 1: Human approves\ndesign + delta spec?" -> "specflow:brainstorm\n(read code, 0-7 Qs,\ndesign + delta spec)" [label="revise"];

    // Plan → Gate 2 (conditional)
    "specflow:plan\n(write tasks.md,\nassess confidence)" -> "Gate 2: Confidence >= 9?";
    "Gate 2: Confidence >= 9?" -> "specflow:implement\n(delegate to Superpowers:\nTDD, debug, verify)" [label="yes, auto-proceed"];
    "Gate 2: Confidence >= 9?" -> "Gate 2b: Human approves plan?" [label="no, present to human"];
    "Gate 2b: Human approves plan?" -> "specflow:implement\n(delegate to Superpowers:\nTDD, debug, verify)" [label="approved"];
    "Gate 2b: Human approves plan?" -> "specflow:plan\n(write tasks.md,\nassess confidence)" [label="revise"];

    // Implement → Gate 3
    "specflow:implement\n(delegate to Superpowers:\nTDD, debug, verify)" -> "Gate 3: Human approves\nimplementation?";
    "Gate 3: Human approves\nimplementation?" -> "specflow:review\n(create PR, triage\nreview comments)" [label="approved"];
    "Gate 3: Human approves\nimplementation?" -> "specflow:brainstorm\n(read code, 0-7 Qs,\ndesign + delta spec)" [label="needs redesign"];
    "Gate 3: Human approves\nimplementation?" -> "specflow:plan\n(write tasks.md,\nassess confidence)" [label="needs replan"];
    "Gate 3: Human approves\nimplementation?" -> "specflow:implement\n(delegate to Superpowers:\nTDD, debug, verify)" [label="needs code fix"];

    // Review → PR comment loop
    "specflow:review\n(create PR, triage\nreview comments)" -> "PR comments arrive";
    "PR comments arrive" -> "Comment type?";
    "Comment type?" -> "specflow:review\n(create PR, triage\nreview comments)" [label="trivial fix\n(typo, style, naming)\nfast-track in review"];
    "Comment type?" -> "specflow:implement\n(delegate to Superpowers:\nTDD, debug, verify)" [label="code-only fix\n(non-trivial)\npatch mode"];
    "Comment type?" -> "specflow:brainstorm\n(read code, 0-7 Qs,\ndesign + delta spec)" [label="design flaw\n(via triage)"];
    "Comment type?" -> "Fix complexity?" [label="spec impact"];
    "Fix complexity?" -> "specflow:review\n(create PR, triage\nreview comments)" [label="minor + low risk:\nfix in review"];
    "Fix complexity?" -> "specflow:implement\n(delegate to Superpowers:\nTDD, debug, verify)" [label="major OR high risk:\npatch mode"];

    // Patch mode returns to review, not Gate 3
    "specflow:implement\n(delegate to Superpowers:\nTDD, debug, verify)" -> "specflow:review\n(create PR, triage\nreview comments)" [label="patch mode\ncomplete", style=dashed];
    "Comment type?" -> "Gate 4: Human decides\nmerge / keep / discard?" [label="all resolved"];

    // Gate 4 → Archive
    "Gate 4: Human decides\nmerge / keep / discard?" -> "specflow:archive\n(merge deltas into\nliving specs)" [label="merge"];
    "Gate 4: Human decides\nmerge / keep / discard?" -> "Branch paused\n(resume via new triage)" [label="keep"];
    "Gate 4: Human decides\nmerge / keep / discard?" -> "Cycle complete" [label="discard"];

    // Archive → Reflect
    "specflow:archive\n(merge deltas into\nliving specs)" -> "specflow:reflect\n(generate improvement\nsuggestions, high bar filter)";

    // Reflect → end
    "specflow:reflect\n(generate improvement\nsuggestions, high bar filter)" -> "Suggestions saved to\nopenspec/improvements/";
    "Suggestions saved to\nopenspec/improvements/" -> "Cycle complete";
    "Suggestions saved to\nopenspec/improvements/" -> "NEVER auto-apply\nimprovement suggestions";
}
```

### Triage (Orchestrator Logic)

Triage is **not a standalone skill** — it is lightweight routing logic performed by the AI at conversation start or when feedback re-enters the cycle. The AI reads the actual code involved, reads the relevant specs, compares against code reality, and routes to the appropriate skill:

1. Affects **what** the system should do? → `specflow:brainstorm`
2. Affects **how** we build it? → `specflow:plan`
3. Affects **only the code**? → `specflow:implement`

No artifacts, no gates, no process — just a routing decision grounded in code.

### Human Gates

| Gate | Location | Condition | Human action |
|------|----------|-----------|--------------|
| Gate 1 | After brainstorm | Always | Approve / revise / reject design + delta spec |
| Gate 2 | After plan | Conditional: skip if AI confidence >= 9/10 | Approve / revise / reject plan |
| Gate 3 | After implement | Always | Approve / route back to brainstorm, plan, or implement |
| Gate 4 | After review | Always | Merge / keep branch / discard |

### Re-entry Rules

| Feedback source | Evaluation | Routes to |
|---|---|---|
| PR reviewer says "wrong approach" | Design flaw | **brainstorm** (via triage) |
| PR reviewer says "missing edge case" (minor) | Minor spec gap | **review** fixes directly + updates delta spec |
| PR reviewer says "missing edge case" (major) | Major spec gap | **implement** (patch mode) + delta spec update |
| PR reviewer says "fix this typo" | Trivial | **review** fast-tracks directly |
| PR reviewer says "fix this code" (non-trivial) | Code-only | **implement** (patch mode) |
| Accepted improvement suggestion | Depends on scope | **triage** |
| Living specs drifted from code | Spec inconsistency | **triage** |

### Paused Work ("Keep Branch")

When Gate 4 results in "keep branch," the cycle pauses but does not close. The branch and its change folder (`openspec/changes/<feature-name>/`) remain intact with all artifacts (proposal, delta specs, tasks). When the user is ready to resume, they trigger a new triage cycle. Triage reads the existing artifacts and routes to the appropriate phase — typically back to `specflow:review` to continue the PR, or to `specflow:implement` if further work is needed.

---

## Skill Designs

### 1. specflow:brainstorm

**Trigger:** New feature request, or triage routes here from PR feedback / spec drift.

**Inputs:**
- Real code: project structure, relevant source files, existing tests, git history, dependencies, configuration.
- Living specs: `openspec/specs/` files.
- If re-entry: previous design doc + the feedback that triggered re-entry.

**Process:**

```
1. Load context
   ├── Read REAL CODE first
   │   ├── Project structure (directories, key files)
   │   ├── Relevant source files for the area being changed
   │   ├── Existing tests (what's tested, what patterns are used)
   │   ├── Recent git history (what changed recently)
   │   └── Dependencies and configuration
   ├── Read openspec/specs/ (living specs)
   ├── COMPARE: Flag any drift between code and specs
   │   └── If drift found: note it, address in delta spec
   ├── If re-entry: read previous design doc + feedback
   └── Context = code reality + spec intent + drift notes

2. Clarifying questions (ONE per message)
   ├── BEFORE asking any question, try to answer it yourself:
   │   ├── Can I find the answer in the code? → Read the code.
   │   ├── Can I find the answer in specs/docs? → Read them.
   │   ├── Can I find the answer in git history? → Check commits/PRs.
   │   ├── Can I find the answer in tests? → Read test cases.
   │   ├── Can I find the answer in config/deps? → Read them.
   │   └── Only if the answer requires HUMAN JUDGMENT → ask.
   │
   ├── Minimum: 0 questions (if AI is confident after reading code + specs)
   ├── Maximum: 7 questions (hard ceiling)
   ├── Only ask questions about:
   │   • Business priorities / trade-offs
   │   • User preferences
   │   • Ambiguous requirements that code can't clarify
   │   • Organizational context the codebase doesn't reveal
   │   └── NOT about code structure, patterns, APIs, or existing behavior
   │
   ├── If re-entry: skip questions already answered
   └── After self-research + any questions → proceed to approaches

3. Propose 2-3 approaches
   ├── Trade-offs for each
   ├── Lead with recommendation and reasoning
   └── Human picks one

4. Write design doc
   ├── Location: openspec/changes/<feature-name>/proposal.md
   ├── Sections: Architecture, Components, Data Flow, Error Handling, Testing
   └── Scaled to complexity (brief if simple, detailed if complex)

5. Generate delta spec
   ├── Saved to openspec/changes/<feature-name>/specs/ (sole source of truth)
   ├── proposal.md references the delta specs but does NOT duplicate them
   │   └── e.g., "See specs/ for full delta requirements"
   ├── Format: ADDED / MODIFIED / REMOVED requirements
   └── Uses RFC 2119 language (MUST, SHALL, SHOULD, MAY)

6. Self-review
   ├── Placeholder scan (no TBD, TODO, vague requirements)
   ├── Internal consistency (architecture matches delta spec)
   ├── Scope check (single plan, or needs decomposition?)
   ├── Ambiguity check (any requirement interpretable two ways?)
   └── Delta spec completeness (every design decision in spec?)
```

**Gate 1:** Human reviews design + delta spec. Approves, requests changes, or rejects.

**Artifacts:**
- `openspec/changes/<feature-name>/proposal.md`
- `openspec/changes/<feature-name>/specs/*.md`

### Spec Drift Detection

When brainstorm reads code and finds it doesn't match living specs:

```
If code ≠ spec:
  ├── Code correct, spec outdated?
  │   └── Add MODIFIED entry to delta spec
  ├── Spec correct, code buggy?
  │   └── Add task to fix the code
  └── Unclear?
      └── Flag to human at Gate 1
```

Living specs get healed naturally as a side effect of every feature cycle.

---

### 2. specflow:plan

**Trigger:** Brainstorm design approved, or triage routes here for approach changes.

**Inputs:**
- Real code: every file the plan will reference.
- Approved design doc: `openspec/changes/<feature-name>/proposal.md`.
- Delta specs: `openspec/changes/<feature-name>/specs/`.
- Living specs: `openspec/specs/` for full context.

**Process:**

```
1. Load context
   ├── Read REAL CODE that will be modified
   │   ├── Every file the plan will touch — read fully
   │   ├── Interfaces/types the new code will interact with
   │   ├── Existing test patterns (match project style)
   │   └── Build/run commands (what works today)
   ├── Read design doc + delta spec
   ├── Read relevant living specs
   ├── GROUND the plan in code reality
   │   ├── File paths must exist (or marked "create new")
   │   ├── Imports/dependencies must be real
   │   ├── API signatures must match actual code
   │   └── Test patterns must match project conventions
   └── If re-entry: read previous plan + feedback

2. Write implementation plan
   ├── Location: openspec/changes/<feature-name>/tasks.md
   ├── Task structure:
   │   • Bite-sized steps (2-5 minutes each)
   │   • Exact file paths, complete code blocks
   │   • Each task: write failing test → verify fails → implement → verify passes → commit
   │   • No placeholders (TBD, TODO, "implement later")
   │   • No "similar to Task N" references
   └── Spec coverage: every delta requirement maps to at least one task

3. Self-assess confidence (0-10)
   ├── Objective prerequisites for 9+ (ALL must pass):
   │   • 100% delta spec requirements have 1:1 mapping to plan tasks
   │   • No net-new external dependencies introduced
   │   • All referenced file paths verified to exist in code
   │   • Pattern is well-established in codebase (not novel architecture)
   │   └── If ANY prerequisite fails → confidence capped at 8
   ├── Additional factors (for scores 0-8):
   │   • Any ambiguity being interpreted?
   │   • Technical risk or uncertainty?
   │   • Well-understood pattern or novel territory?
   └── Output: "Confidence: N/10 — [one sentence reason]"

4. Self-review
   ├── Spec coverage: every delta requirement → task mapping
   ├── Placeholder scan
   ├── Type/interface consistency across tasks
   └── Task independence (each committable separately?)
```

**Gate 2 (conditional):**
- Confidence >= 9 → auto-proceed, log reasoning.
- Confidence < 9 → present plan + score + reasoning to human.

**Artifacts:**
- `openspec/changes/<feature-name>/tasks.md`

---

### 3. specflow:implement

**Trigger:** Plan approved (or auto-approved), or routed here for code fixes from review or triage.

**Two modes:**

#### Full mode (entry from plan)

**Inputs:**
- Implementation plan: `openspec/changes/<feature-name>/tasks.md`.
- Design doc + delta spec for intent reference.
- Code was already read and verified during brainstorm + plan phases.

**Process:**

```
1. Load plan and begin execution
   ├── Read implementation plan
   ├── Code already read and verified during brainstorm + plan
   │   └── Plan paths, imports, APIs already grounded in real code
   ├── Choose execution strategy based on complexity:
   │   ├── Simple (1-3 tasks, single domain, well-understood)
   │   │   └── executing-plans (inline, no subagent overhead)
   │   ├── Complex (4+ tasks, multiple domains, novel territory)
   │   │   └── subagent-driven-development (fresh context, parallelizable)
   │   └── AI states which it chose and why. Human can override.
   └── Create task tracking for each plan task

2. Execute tasks — DELEGATES to existing Superpowers skills
   ├── test-driven-development (red-green-refactor per task)
   ├── systematic-debugging (when tests fail unexpectedly)
   ├── verification-before-completion (before any "done" claim)
   ├── subagent-driven-development or executing-plans (per step 1)
   └── dispatching-parallel-agents (when tasks are independent)

3. Self-review after all tasks complete
   ├── Run full test suite — read output, verify all pass
   ├── Does implementation match delta spec requirements?
   ├── Any code written that wasn't in the spec? (scope creep)
   └── Any delta spec requirement NOT implemented?
```

#### Patch mode (entry from review or triage for targeted fixes)

**Inputs:**
- The specific PR comment or feedback that triggered the fix.
- The relevant delta spec (if spec-impact).
- No `tasks.md` required — the fix is scoped by the comment, not a plan.

**Process:**

```
1. Load context for the fix
   ├── Read the actual code being changed
   ├── Read the PR comment / feedback that describes the issue
   ├── Read relevant delta spec (if spec was updated by review)
   └── Understand the scope: what exactly needs to change and why

2. Execute the fix — same Superpowers delegation
   ├── Write failing test that reproduces the issue
   ├── Implement the fix (TDD red-green-refactor)
   ├── verification-before-completion (verify fix + no regressions)
   └── Commit with reference to the PR comment

3. Self-review
   ├── Run full test suite — verify all pass
   ├── Does fix address the specific feedback?
   └── Any unintended side effects?
```

**Patch mode exits back to review** (not Gate 3) — the fix was requested during PR review, so it returns to the review loop for the reviewer to verify. Gate 3 is only for full-mode implementation completion.

#### Gate 3 (full mode only)

Human reviews implementation. Can approve, or route back to brainstorm (redesign), plan (replan), or implement (code fix).

**Key principle:** This skill is thin — mostly delegation to Superpowers' execution engine with spec-awareness layered on top.

---

### 4. specflow:review

**Trigger:** Implementation approved by human, or new PR review comments arrive.

**Inputs:**
- Real code: the actual diff.
- Delta spec: `openspec/changes/<feature-name>/specs/`.
- PR review comments when they arrive.

**Process:**

```
1. Create PR
   ├── Generate title + summary from design doc and actual diff
   ├── Reference delta spec in PR description
   └── Push branch, create PR

2. PR Review Comment Loop (re-enters when comments arrive)
   │
   ├── For EACH comment, evaluate by reading actual code:
   │   │
   │   ├── TRIAGE the comment:
   │   │   │
   │   │   ├── Trivial fix (typo, style, naming, import order)
   │   │   │   └── FAST-TRACK: fix in review directly → re-verify
   │   │   │       tests → push → respond. No routing to implement,
   │   │   │       no Gate 3. Stays entirely within review.
   │   │   │
   │   │   ├── Code-only fix (non-trivial logic, but no spec impact)
   │   │   │   └── Route to specflow:implement (patch mode)
   │   │   │       → returns to review loop when done
   │   │   │
   │   │   ├── Spec impact — evaluate complexity AND risk:
   │   │   │   ├── Minor (low risk, limited scope)
   │   │   │   │   └── Update delta spec → fix in review → re-verify
   │   │   │   │       → push → respond
   │   │   │   └── Major (any of: public API change, concurrency,
   │   │   │       security, data migration, multi-file, architectural)
   │   │   │       └── Update delta spec → route to specflow:implement
   │   │   │           (patch mode) → returns to review loop
   │   │   │
   │   │   ├── Design flaw (wrong approach, architectural issue)
   │   │   │   └── Flag to human: "Design change needed.
   │   │   │       Re-enter brainstorm?" → back to triage
   │   │   │
   │   │   └── Disagree (comment wrong or based on misunderstanding)
   │   │       └── Respond with technical reasoning, cite code evidence
   │   │
   │   └── After resolving: update PR, re-run tests
   │
   └── When all comments resolved → notify human
```

**Gate 4:** Human decides: merge locally, keep branch, or discard (requires typed confirmation).

**Key behaviors:**
- Never blindly agree with reviewer comments — verify against actual code first.
- Accepted comments that reveal spec gaps update the delta spec immediately.
- Design-level disagreements route back through triage, not silently "fixed."
- Trivial fixes (typo, style, naming) are fast-tracked within review — no Gate 3 round-trip.
- Major spec-impact fixes route to implement (patch mode) — review doesn't become a second implementation engine.
- Complexity is assessed by risk, not just size: public API changes, concurrency, security, and data migrations are always "major" regardless of line count.

---

### 5. specflow:archive

**Trigger:** PR merged or human approves merge.

**Inputs:**
- Real code: post-merge state.
- Delta specs: `openspec/changes/<feature-name>/specs/`.
- Living specs: `openspec/specs/`.

**Process:**

```
1. Verify post-merge state
   ├── Run full test suite on merged code
   ├── Read code to confirm implementation matches final delta spec
   └── If mismatch → flag to human before archiving

2. Merge delta specs into living specs
   ├── ADDED requirements → append to relevant spec
   ├── MODIFIED requirements → find and replace in relevant spec
   ├── REMOVED requirements → delete from relevant spec
   ├── Validate merged spec is internally consistent
   └── If spec file doesn't exist → create it

3. Archive the change folder
   ├── Move openspec/changes/<feature-name>/
   │   → openspec/changes/archive/YYYY-MM-DD-<feature-name>/
   └── Preserves: proposal.md, specs/, tasks.md

4. Commit
   └── "spec: archive <feature-name>, update living specs"
```

After archive, living specs reflect reality. The next brainstorm cycle reads accurate, up-to-date specs.

---

### 6. specflow:reflect

**Trigger:** Archive complete. Always runs — not optional.

**Inputs:**
- Archived change folder (proposal, specs, tasks).
- Git history for the feature branch.
- Conversation history (where did AI struggle, what got revised).
- Real code: final state vs. what was originally planned.

**Process:**

```
1. Analyze the cycle
   ├── What went well?
   │   ├── Questions that saved time
   │   ├── Design decisions that survived unchanged
   │   └── Tasks that completed without revision
   ├── What went badly?
   │   ├── Questions the AI should have asked but didn't
   │   ├── Questions the AI asked but could have self-answered
   │   ├── Design decisions that got overturned
   │   ├── Plan steps that were wrong or incomplete
   │   ├── PR review comments that revealed missed requirements
   │   └── Spec drift discovered late
   └── Root cause of each problem?

2. Generate improvement suggestions
   ├── Each suggestion must be:
   │   ├── Specific (not "be more careful")
   │   ├── Actionable (concrete process change)
   │   └── Justified (evidence from this cycle)
   └── Format:
       ├── What: the proposed change
       ├── Why: what went wrong
       ├── Evidence: specific moment from this cycle
       └── Impact: high / medium / low

3. Apply high bar filter
   ├── Would this have prevented a REAL problem? (not hypothetical)
   ├── Is this generalizable? (not one-off)
   ├── Is this not already covered by existing process?
   └── DISCARD anything that fails any of the three

4. Save surviving suggestions
   ├── Location: openspec/improvements/YYYY-MM-DD-<feature-name>.md
   ├── Marked as: pending human review
   └── NOT auto-applied to any skill or workflow
```

**No gate.** Suggestions sit in `openspec/improvements/` until human reviews independently. Human can accept (becomes new feature request entering triage), reject (delete), or defer.

---

## File Structure

```
project/
├── openspec/
│   ├── specs/                          # Living specs (source of truth for intent)
│   │   ├── auth/spec.md
│   │   ├── payments/spec.md
│   │   └── ...
│   ├── changes/                        # Active work
│   │   ├── <feature-name>/
│   │   │   ├── proposal.md             # Design doc (architecture, references specs/)
│   │   │   ├── specs/                  # Delta specs (ADDED/MODIFIED/REMOVED)
│   │   │   └── tasks.md               # Implementation plan
│   │   └── archive/                    # Completed work
│   │       └── YYYY-MM-DD-<feature>/
│   │           ├── proposal.md
│   │           ├── specs/
│   │           └── tasks.md
│   └── improvements/                   # Reflection output
│       └── YYYY-MM-DD-<feature>.md     # Pending human review
├── references/                         # Gitignored
│   ├── OpenSpec/                       # OpenSpec source (read-only)
│   └── superpowers/                    # Superpowers source (read-only)
└── .gitignore                          # Ignores references/
```

---

## Format Bridging

OpenSpec and Superpowers produce different artifact formats. SpecFlow bridges them with minimal changes:

**Design doc (`proposal.md`)** is:
- A Superpowers-style architectural document (Architecture, Components, Data Flow, Error Handling, Testing sections).
- An OpenSpec proposal that **references** (not embeds) the delta specs in the `specs/` folder.
- `specs/` is the sole source of truth for delta requirements. `proposal.md` links to them to avoid desync.

**Delta specs** use OpenSpec's native format:
- `## ADDED Requirements` — new functionality, RFC 2119 keywords.
- `## MODIFIED Requirements` — changed behaviors.
- `## REMOVED Requirements` — deprecated features.

**Implementation plan (`tasks.md`)** uses Superpowers-level detail inside OpenSpec's file structure:
- Bite-sized tasks with exact file paths and complete code blocks.
- TDD flow per task (write failing test → verify → implement → verify → commit).
- No placeholders.

**Decision rationale** lives in the archived `proposal.md`. Living specs stay clean and behavioral. The archive preserves the "why."

---

## What SpecFlow Owns vs. Delegates

| SpecFlow owns (new logic) | Delegates to Superpowers | Delegates to OpenSpec |
|---|---|---|
| Spec-aware brainstorming | TDD (test-driven-development) | Living spec storage |
| Delta spec generation | Systematic debugging | Delta merge on archive |
| Confidence-based plan gating | Verification before completion | Spec format & conventions |
| PR comment triage + spec updates | Subagent-driven development | Change folder structure |
| Reflection pipeline | Dispatching parallel agents | |
| Execution strategy selection | Git worktree management | |
| Cycle orchestration + triage | | |

---

## Design Decisions

1. **Bridge, not replace.** Both upstream projects evolve independently. SpecFlow orchestrates them without forking or reimplementing.
2. **Code is current reality; specs are approved intent.** Code tells you what the system does now. Specs tell you what it should do. When they disagree, the disagreement is either a bug (code wrong) or drift (spec stale) — drift detection arbitrates, or flags to a human.
3. **AI self-serves before asking humans.** Questions that can be answered by reading code, docs, tests, or git history are answered by the AI. Humans are only asked for judgment calls.
4. **Confidence gating with objective guardrails.** High-confidence plans proceed automatically. Confidence >= 9 requires passing objective prerequisites (full spec coverage, no new deps, verified paths, established patterns). This prevents overconfident auto-approval.
5. **Reflection is curated, not auto-applied.** Improvement suggestions are saved for independent human evaluation. Only truly impactful, generalizable, evidence-backed suggestions survive the filter.
6. **Looping, not linear.** Any feedback can route back to the appropriate phase. PR comments that reveal design flaws go back to brainstorm, not patched over in code.
7. **Living specs heal naturally.** Drift between code and specs is detected and fixed as a side effect of every feature cycle, not as a separate maintenance task.
8. **Single source of truth for deltas.** Delta specs live only in `openspec/changes/<feature>/specs/`. Design docs reference them but never duplicate them, preventing desynchronization.
9. **Review doesn't reimplement implement.** Trivial PR fixes are fast-tracked in review. Non-trivial code changes route to implement in patch mode (returns to review, not Gate 3). Review handles PR lifecycle and comment triage, not substantial code authoring.
11. **Implement has two modes.** Full mode (from plan) requires `tasks.md` and goes through Gate 3. Patch mode (from review) takes a single fix, uses TDD, and returns directly to the review loop. This prevents review-routed fixes from requiring full plan infrastructure.
10. **Triage is routing, not a skill.** The entry decision (what/how/code-only) is orchestrator-level logic performed by the AI at conversation start, not a formal phase with its own process or artifacts.
