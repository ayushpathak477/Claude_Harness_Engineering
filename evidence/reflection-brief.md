# Reflection Brief: Four Systems for Claude Code Integration

**Author:** Ayush Pathak
**Date:** November 27, 2026

---

## Project Overview

Built four systems showing different ways to coordinate Claude in production. Each handles a specific problem with its own constraints: deciding when to let the model make judgments and when to enforce rules in code instead.

---

## System 1: Stop-Reason-Driven Loop (Claims Intake Agent)

**Location:** `claims_intake/loop.py:103-128`

### Implementation

The control flow checks response metadata directly:

```python
if response.stop_reason == "end_turn": return FinalState(...)
if response.stop_reason == "tool_use": execute tools + continue loop
raise UnexpectedStopReason(...)
```

Loop termination by inspecting `stop_reason` rather than parsing output or counting iterations.

### Why Structured Termination Matters

The loop looks at the structured signal from the API. No string matching like "if assistant_text.strip().endswith('decision made')". No silent truncation at iteration 30.

Looking at actual execution (sample-trace.jsonl): claim_02_stolen_bike ran 5 turns with turns 1-4 showing `stop_reason: tool_use` and turn 5 showing `stop_reason: end_turn`. Claims ranged 2-7 turns depending on complexity. All terminated cleanly (claims-summary.md shows outcome for each).

The alternative would have broken. Claim_06_low_confidence_escalation needed 7 turns. With a hard iteration limit at 30, you get truncated execution but can't tell if it finished or hit a wall. The structured stop_reason signal is explicit: either the model is done or it needs tools.

---

## System 2: Retail Support Context Strategy

**Location:** `retail_context/assemble.py:4-12`, `retail_context/pruner.py:1-24`

### How Context is Structured

Three sections arranged intentionally:

1. **Top (Case Facts):** 204 tokens of structured facts.
2. **Middle (Resolved issues):** Compressed narrative from prior issues (refund, subscription).
3. **Bottom (Active issue):** 15,789 tokens of current conversation.

The measurements from actual execution (budget.json):
- Raw transcript: 38,708 tokens
- After assembly and compression: 16,765 tokens (56.69% reduction)
- Compression applied only to resolved issues (refund dropped 12,334 → 401; subscription 11,475 → 376)

### Deterministic vs. Model-Driven Filtering

The pruner (retail_context/pruner.py) locks down which fields survive:

```python
KEPT_FIELDS: tuple[str, ...] = (
    "order_id",
    "order_date",
    "order_total_usd",
    "fulfillment_status",
    "return_eligible_until",
)
return {field: raw[field] for field in KEPT_FIELDS}
```

No Anthropic import allowed (checked by AST audit). These five fields exist because return window calculations need order_date and return_eligible_until, refund capping needs order_total_usd, routing needs fulfillment_status, and reference needs order_id.

The compressor module handles the rest differently: it calls Claude to summarize the resolved issues but within fixed structural boundaries. The model picks narrative detail but cannot add fields or reorder sections.

### Evidence of Effectiveness

Evaluation questions (eval.jsonl): 6 of 6 answered correctly with compressed context.

Control test (eval_control.jsonl): When case-facts block was stripped, question 6 (exact status token lookup) regressed. Showed that positioning case facts at the document boundary mattered functionally.

---

## System 3: Multi-Shift Orchestration with Crash Recovery

**Location:** `shift_monitor/recovery.py:21-29`, `shift_monitor/state.py` (hot state atomicity)

### Three Storage Layers

Hot state (memory + JSON file): defect hashes, shift summaries, alerts. Atomic writes.

Warm store (SQL with date index): queryable history for time-range lookups.

Cold store (monthly archives): compliance storage.

Actual sizes (from shift_monitor execution): hot state file measured 171 bytes, well under the 5 KB budget. Contains recent_defect_hashes, current_shift_summary, active_alerts, threshold_statuses. Atomic writes prevent partial corruption if the process dies mid-write.

### Recovery: 30-Minute Staleness Threshold

From recovery.py:
```python
STALE_RESUME_THRESHOLD_MINUTES = 30

def decide(state, now):
    if not state.steps: return "fresh"
    if state.complete: return "fresh"
    last_step_age = now - state.steps[-1].ts
    if last_step_age <= timedelta(minutes=30):
        return "resume"  # Same shift window
    return "fresh"       # Stale; start over
```

The 30-minute number came from the operational constraint: 8-hour shift cycles, so 30 minutes is roughly 1/16 of a shift. Resume within that window stays on the same shift's data. Beyond that, treat the state as obsolete and reinitialize with fresh defects.

### Forks for Hypothesis Testing

The fork module lets scratchpad branches explore scenarios (like "what if we escalate this defect?") without changing the main shift state. Forks stay isolated and can merge validated findings back.

---

## System 4: Claude Code Configuration Hierarchy

**Location:** `CLAUDE.md:9-26`, `.claude/standards/*`, `.claude/rules/*`, `.claude/commands/review.md`, `.claude/skills/deploy-check/SKILL.md`

### Rules vs. Standards

Path-scoped rules are hard constraints that activate automatically based on file patterns:
- `.claude/rules/react.md` matches `src/components/**/*.tsx`, requires function components, no classes.
- `.claude/rules/api.md` matches `src/api/**/*.ts`, requires ApiError throws for failures.
- Tests verify rules exist and bind correctly to file patterns.

Path-scoped rules are preferred over directory-level CLAUDE.md files because a single rule definition applies to matching files across the entire codebase. A directory-level CLAUDE.md would require duplication in every directory. The glob-based approach means conventions that span multiple directories (like "all test files must follow X pattern") get enforced automatically without manual repetition.

Standards are guidance for judgment calls:
- `.claude/standards/frontend.md` explains when to co-locate types: "Promote to `src/types/` only when re-used across modules."
- `.claude/standards/testing.md` establishes pattern: "Component tests assert on output... no HTTP layer."

### Skills in Forked Context

Deploy-check runs in a fork to isolate verbose discovery output from the main session. The deploy check enumerates files, diffs, and runs checks. All that intermediate output has no value once you know the verdict, so it stays in the fork while only the structured summary returns.

Validator confirmed configuration is correct (exit 0, "OK").

---

## Cross-Project Architecture Layers

### Model Layer (What Claude Decides)

**Claims:** System prompt frames the problem; model chooses confidence threshold and escalation trigger.

**Retail:** Compression prompt sets narrative constraints; model chooses detail level within boundaries.

**Shift monitor:** Client formats context; model decides if defects cross thresholds.

**Team config:** No model layer.

### Harness Layer (What Code Enforces)

**Claims:** loop.py enforces stop_reason termination (103, 113, 130).

**Retail:** pruner.py enforces field selection (42-48); assemble.py enforces section order (70-78).

**Shift monitor:** recovery.py enforces 30-minute staleness (line 27); state.py enforces atomic writes.

**Team config:** Validator enforces hierarchy, globs, tool lists, context mode.

### Orchestration Layer (How Work Flows)

**Claims:** session.py holds conversation state; run.py iterates claim fixtures.

**Retail:** run.py coordinates load transcript → extract facts → compress → evaluate.

**Shift monitor:** pipeline.py runs SQL query, formats context, calls model once, writes state.

**Team config:** CLAUDE.md imports standards; path rules activate on file match; skills fork context.

---

## Context Management: Two Approaches

### Retail: Pre-Compress Everything

Assembles full context before calling the model. Compression runs upfront: baseline 38,708 tokens → assembled 16,765 tokens (56.69% reduction per budget.json). Token counts per section tracked: case_facts (204), resolved_refund (401), resolved_subscription (389), active (15,789). Control test shows removing case-facts causes regression, validating the boundary positioning.

### Shift Monitor: Minimal State, Reconstruct Per Call

Keeps hot state at 171 bytes. Warm store (SQL) answers "what's new since 8 hours ago?" at query time, not upfront. Context gets rebuilt for each shift based on current query. Recovery decision (resume or fresh) depends on staleness: within 30 minutes reuse state, beyond that reinitialize.

**Direct comparison of approaches:**

Retail maintains 56.69% compression (38,708 to 16,765 tokens) through upfront assembly, trading computational cost for guaranteed token reduction. Shift monitor maintains 171-byte state through incremental queries, trading compression efficiency for operational simplicity. Retail can compress aggressively because problem scope is fixed (single support case). Shift monitor rebuilds context per shift because defect patterns change and fault recovery must reset state cleanly. The choice depends on whether context is stable (retail) or evolving (shift monitor).

---

## What Test Suites Catch That Individual Runs Miss

**Claims (30 tests):** Loop termination correctness across claim profiles, stop_reason handling in edge cases.

**Retail (28 passed, 2 skipped):** Section order consistency across runs, compression always under budget, field order stability.

**Shift monitor (33 tests):** Atomic state under concurrent writes, staleness threshold at boundaries (1 min, 29 min, 31 min, 60 min old).

**Team config (35 tests):** Rule glob matching accuracy, import references valid, tool restrictions enforced.

A single successful run might be luck. The full test suite verifies the invariants hold.

---

## Summary: Three Trade-Offs

**Structured Signal vs. Text Parsing**

Use API metadata (stop_reason) instead of parsing model output. Gives explicit control flow. Claims get routed or escalated decisively with no ambiguous states.

**Pre-Compressed Context vs. Dynamic Reconstruction**

Pre-compress when you have one model call with stable problem scope (retail support). Keep minimal state and rebuild per call when coordinating multiple invocations or handling crash recovery (shift monitoring).

**Enforced Rules vs. Advisory Standards**

Lock down mechanical constraints in path-scoped rules (component types, error handling, test structure). Keep reasoning patterns and contextual judgment in standards docs, letting developers decide when to apply them.

The four systems fit together: harness enforces boundaries, model reasons within them, orchestration coordinates the flow.
