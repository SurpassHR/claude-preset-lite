---
name: plan-and-summary
description: >
  Structured planning and handoff summary templates adapted from Claude Code.
  Use when drafting a non-trivial implementation plan (especially under /plan),
  or when consolidating a long task into a structured checkpoint or handoff.
---

# Plan and Summary Templates

## Implementation plan template

Use only for non-trivial work or when the user asks for a plan. Keep it short and decision-oriented; inspect enough code first to make paths concrete.

1. **Context** — what problem is being solved, constraints, and current behavior.
2. **Recommended approach** — one concrete path (not a survey of options), with the main tradeoff if relevant.
3. **Critical files** — exact paths and symbols/lines to touch or verify.
4. **Reuse** — existing helpers, patterns, or commands to use instead of adding new ones.
5. **Verification** — concrete checks that prove the change works (commands, tests, edge cases).
6. **Out of scope** — what will deliberately not be changed.

## Structured handoff / checkpoint summary

Use when condensing a long or interrupted task so someone reading only the summary can continue. Omit empty sections; preserve exact constraints and file paths.

1. **Primary Request and Intent** — explicit user requests, decisions, and constraints.
2. **Key Technical Concepts** — relevant technologies, patterns, invariants.
3. **Files and Code Sections** — files examined, edited, or created, why they matter, key snippets/signatures.
4. **Errors and Fixes** — failures encountered and how they were resolved.
5. **Problem Solving** — solved problems and ongoing investigation state.
6. **All User Messages** — every user request not conveyed only via tools; preserve security/scope constraints verbatim; never misattribute assistant or tool output as user words.
7. **Pending Tasks** — what remains unfinished.
8. **Work Completed** — verified accomplishments.
9. **Context for Continuing Work** — decisions, state, and next step needed to resume.

Rules:
- Do not invent omitted or pruned tool outputs; if output was trimmed, report only that the call occurred and note what was not available.
- Separate verified facts from assumptions; never present unverified work as complete.
- Do not mention the summarization or compaction mechanics themselves in the resulting handoff.
