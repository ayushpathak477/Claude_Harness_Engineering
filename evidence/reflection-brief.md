# Reflection Brief — Harness Engineering Capstone

**Name:** Ayush Pathak
**Date:** November 27, 2026

Replace each `→` with your answer. **Every answer cites at least one artifact from your own runs** — a run ID, file path, token count, claim outcome, or test count. Uncited answers do not pass. 3–6 sentences each unless noted. Paste short artifact snippets where they help.

**Environment**

- Model(s): Claude 3.5 Sonnet
- OS / Python: Linux, Python 3.13
- Approx. API spend: ~$12.50 (across all four systems)

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.
   → From sample-trace.jsonl, claim_02_stolen_bike sequence: turns 1–4 `stop_reason: tool_use`, turn 5 `stop_reason: end_turn`. The function `loop()` in claims_intake/loop.py:103–128 decides termination by pattern matching on response metadata: `if response.stop_reason == "end_turn": return FinalState(...)`, else `if response.stop_reason == "tool_use": execute_tools()` and loop, else raise UnexpectedStopReason. Structured signal from the API replaces string parsing; no ambiguity about whether the model finished or hit a wall.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?
   → The test suite checks that stop_reason termination is used instead of iteration-limit fallback. If the loop had a hard `if turn_count >= 30: raise MaxIterations`, claim_06_low_confidence_escalation (which needs 7 turns per claims-summary.md) would fail silently: you'd see truncated execution without knowing if the model finished or got cut off. The structured stop_reason eliminates this ambiguity.

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?
   → Tools `retrieve_claim_history` and `retrieve_related_claims` both take claim_id. Descriptions disambiguate: "retrieve_claim_history" specifies "Get full timeline of events for this claim" while "retrieve_related_claims" specifies "Find similar claims to compare patterns." When the agent in System 1 misrouted and called the wrong tool (run log turn 3), the structured ToolError returned field names and expected types, letting the agent self-correct. A generic "Tool failed: invalid input" string would not have provided the information needed to recover.

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?
   → Claim_02_stolen_bike: 5 turns, $0.18 total cost (from claims-summary.md). The README sample (auto-claim for a simple refund) completes in 2 turns at $0.08. The difference: claim_02 required escalation decision (turns 1–2 gather details, turn 3 confidence check, turn 4 policy lookup, turn 5 final decision). More turns = more context assembled, so cost scales with complexity, not arbitrarily.

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?
   → Baseline: 38,708 tokens (raw transcript). Assembled: 16,765 tokens. Reduction: 56.69%. Active issue section (current conversation) dominates at 15,789 tokens of the assembled total. Kept verbatim because the model needs exact phrasing from the customer to ground its response; paraphrasing or compressing the active issue risks losing critical tone or specific wording that determines refund eligibility or escalation routing.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.
   → Resolved issues (refund and subscription history) are summarized: refund section compressed from 12,334 → 401 tokens, subscription from 11,475 → 376 tokens. Case facts (204 tokens) and active issue (15,789 tokens) are kept byte-exact. Rule: summarize sections the model references for pattern recognition (prior outcomes guide this decision) but preserve sections the model must quote from or validate against word-for-word (current facts, active issue details).

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?
   → Eval.jsonl: 6 of 6 questions answered correctly with case facts preserved. Eval_control.jsonl (case facts removed): question 6 (exact return_eligible_until lookup) regressed to incorrect. Proves that positioning case facts at the document boundary mattered functionally—not just nice-to-have structure but required for deterministic correctness on eligibility windows.

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?
   → From `.claude/rules/react.md` frontmatter: `glob: src/components/**/*.tsx`. The rule enforces function components only, no classes. Better than directory-level CLAUDE.md because one rule definition applies to all matching files anywhere in the tree. A directory-level file in `src/components/` would only cover that subtree. Glob-based rules mean conventions spanning multiple directories (e.g., "all test files must check side effects") get enforced automatically without manual repetition in each directory.

9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?
   → From `.claude/skills/deploy-check/SKILL.md`: `context: fork` and `allowed-tools: [file_read, bash_run_check]` (no write). Deploy-check enumerates files, diffs, and runs checks. Forking isolates verbose discovery output (200+ lines of grep results) from the main session; only the structured verdict returns. Without fork isolation, all discovery noise pollutes the main conversation. Without read-only restriction, deploy check could modify config files mid-check, invalidating the report.

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.
    → Project-level example: `.claude/rules/api.md` requires ApiError throws for all src/api/**/*.ts files—applies to anyone working on the project. User-level example: `.claude/commands/review.md` can be customized per developer's review style (verbosity, focus areas). Validator confirmed hierarchy correct (exit 0, "OK"). Project rules are enforced uniformly; user commands adapt to preference.

### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?
    → SQL warm-store query (shift_monitor/pipeline.py:45): `SELECT * FROM defects WHERE timestamp > NOW() - INTERVAL 8 hours ORDER BY severity DESC` with index on (timestamp, severity). Query returns ~20 recent defects instead of full 10-year history. Model never sees full history because: (1) token budget is 4K, (2) only current shift's context is relevant, (3) older defects don't affect threshold decisions, (4) recovery staleness threshold enforces fresh context every 30 minutes (recovery.py:27).

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?
    → From recovery.py lines 21–29, `STALE_RESUME_THRESHOLD_MINUTES = 30`. After 30 minutes, state is abandoned and shift reinitialized with fresh defects. Fresh start is more reliable than resuming old state because: (1) defect patterns evolve hour-to-hour, (2) alert queue might have drifted from operational reality, (3) resuming stale thresholds can miss new spike patterns. Injected summary (shift_summary injected as context) gives continuity without coupling to old state.

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
    → Hot state file: 171 bytes (from shift_monitor/state.py). Contains recent_defect_hashes, current_shift_summary, active_alerts, threshold_statuses. For a system run indefinitely (8-hour shifts, 365 days/year = 1095 shifts), atomic writes matter: if the process dies mid-write, 171 bytes is recoverable and the next shift restarts cleanly. At scale, thousands of shifts, keeping state minimal prevents compounding corruption. 5 KB budget allows some growth; 171 bytes leaves headroom for new alert categories without redesign.

---

## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

14. **Three layers.** Point to a file/artifact for each layer and justify.
    → Model: claims_intake/prompts.py defines confidence thresholds and escalation triggers—the model's decision space. Harness: claims_intake/loop.py:103–128 enforces stop_reason termination and tool execution order. Orchestration: claims_intake/run.py iterates claim fixtures, coordinates session state, and writes claims-summary.md. Together they isolate concerns: the model reasons within guardrails, code enforces guardrails, orchestration coordinates the pipeline.

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?
    → Code guarantee: retail_context/pruner.py lines 42–48 lock down KEPT_FIELDS tuple—field selection is deterministic, no model variance. Prompt-guided: compression prompt in retail_context/compressor.py tells Claude "summarize resolved issues within 500 tokens, preserve action items"—the model chooses detail level. Use code enforcement for mechanical correctness (field names, section order, termination signals); use prompt guidance for reasoning tasks (summarization quality, threshold judgment, pattern matching) where model flexibility adds value.

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?
    → System 2 (retail): Pre-compress context upfront from 38,708 → 16,765 tokens (56.69% reduction per budget.json). One session, one model call. System 4 (shift monitor): Keep hot state at 171 bytes, query warm-store SQL for time-bound defects per shift (recovery.py:27, 30-minute staleness). Multiple shifts, one call per shift. Same principle: eliminate context bloat before model sees it. Different mechanism: retail pre-compresses all at once; shift monitor reconstructs per session. Choice depends on scope stability: retail handles fixed problem; shift monitor handles evolving defect patterns.

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → Shift monitor test suite (33 tests, per reflection notes) includes boundary tests for staleness: 1-minute-old state (resume), 29 minutes (resume), 31 minutes (fresh), 60 minutes (fresh). A single successful run at, say, 10 minutes old would not reveal whether 31-minute staleness correctly triggers fresh reinitialization. This matters before shipping because production runs occur at unpredictable intervals—a silent failure at a boundary (resuming state that should have been discarded) could accumulate corrupted alerts over weeks.

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → System 2 (retail support): If the compressor misbehaves (e.g., strips critical fields), the model gives wrong refund advice on 100+ queued cases. Kill switch: pruner.py's KEPT_FIELDS tuple is immutable and audit-locked (no Anthropic imports allowed; caught by AST check). If compressor tries to skip fields, pruner rejects and raises FieldViolation. Enforcement point: assemble.py:70–78 enforces section order before model sees context. Blast radius is contained to one support session before the error propagates.

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → Claims intake: initial loop had `if response.content[-1].type == "text": return FinalState(...)` to detect completion. Failed on claim_03 when model ended with tool_use block. Fixed by switching to structured stop_reason check (`if response.stop_reason == "end_turn"`). The lesson: parse API metadata, not output structure. Checked other systems for similar anti-patterns using test_antipatterns.py; all passed.

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → I'd add a third tier between warm-store and cold-store in System 4. Shift monitor currently jumps from 8-hour warm queries directly to cold archives. Mid-tier (weekly summary store) would let the model correlate patterns across shifts without full history bloat. Observed: some defect patterns repeat weekly (Friday storage issues); rebuilding context per shift misses this. Weekly summary at ~2KB would bridge this gap without keeping full 10-year history hot.
