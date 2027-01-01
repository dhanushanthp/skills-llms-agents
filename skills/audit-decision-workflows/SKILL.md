---
name: audit-decision-workflows
description: Trace and validate a software decision or recommendation workflow end to end when asked to audit, explain, or reconcile its behavior with requirements. Use for selection logic and its downstream effects, not unrelated code review.
---

# Audit Decision Workflows

Build an evidence-based account of how the current system reaches and uses a decision. Use the user's latest requirements, repository instructions, code, scripts, tests, and documentation. Do not assume that a rule from another project or an earlier example applies here.

## Trace the workflow

1. Identify the decision being reviewed, its inputs, configuration, time window, output, and consumer. Establish the checkout and working-tree scope before drawing conclusions.
2. Follow the real call path from input collection through filtering, scoring, ranking, tie breaks, overrides, and fallback or no-decision cases. Then trace persistence, publication, and downstream use. Distinguish a simulated result, a selected decision, a published signal, and a real-world action.
3. Compare each material rule across the implementation, the user's requirements, tests, scripts, and user-facing documentation. Check normal cases and realistic boundaries such as missing data, ties, skips, stale inputs, date changes, and settings changes. Use focused local tests or isolated reproductions when they help establish a disputed behavior.
4. State confirmed mismatches with the triggering example, exact code location, and practical consequence. Keep a review-only request read-only; make fixes when the user's request or later clarification authorizes them, then rerun relevant checks.

## Resolve uncertainty

If a missing or conflicting requirement could change the conclusion or implementation, first check whether the answer is already in the available code, tests, documentation, or conversation. If it remains unclear, ask one focused question that states the current behavior and a concrete example of the competing outcomes. Continue independent checks while waiting. Do not treat a suggested option, silence, or elapsed time as the user's answer. Record the answer as a task-specific rule rather than adding it as a universal rule to this skill.

## Boundaries and report

Do not run production jobs, trade, deploy, or write to live data merely to validate a workflow. Follow explicit user authorization for any such action. Separate locally verified code behavior from unverified deployed state.

Report the flow in plain English, then list verified behavior, confirmed mismatches or fixes, checks run, and remaining uncertainty. Explain what changes for users without implying that a simulated win or selected recommendation guarantees a real-world outcome.
