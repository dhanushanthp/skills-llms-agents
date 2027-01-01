---
name: refactor-for-clarity
description: Improve the readability and maintainability of existing scripts or project code while preserving the algorithm and observable behavior. Use for behavior-preserving refactors, clearer names and comments, or simplifying structure with before-and-after validation.
---

# Refactor for clarity

Make it easier for a maintainer to follow the same algorithm. Treat observable behavior and the algorithm itself as separate things to verify. Keep suspected bugs and possible optimizations separate from the cleanup.

## Understand the code before editing

- Follow project instructions and inspect the current working copy, including pending edits. Use that version as the baseline. Preserve the user's work.
- Trace the requested path from its entry point through relevant callers, helpers, configuration, and tests. Identify inputs, outputs, state changes, and the decisions that control them. Limit edits to the requested scope. For a review-only request, provide findings without editing.
- Identify what makes the code hard to follow. Choose the smallest change that resolves it. For a large project, work in independently verifiable sections.

## Capture current behavior

Run relevant existing tests before editing and record any failures. When coverage is weak, capture what the original code actually does with a small characterization test or temporary comparison harness. Include representative inputs, values at decision boundaries, and relevant empty or failing cases. For example, test just below, at, and above a threshold so a change from inclusive to exclusive is visible.

Use the same inputs and environment for both runs. Control time and randomness where relevant. Isolate external effects with local fixtures, fakes, or dry runs. Avoid running a script against live systems just to establish a baseline. When safe execution is unavailable, keep edits conservative and defer structural changes whose effects you cannot verify.

## Improve readability

- Prefer domain-specific local names, clear intermediate values, and straightforward control flow. Keep public names, keyword parameters, defaults, CLI options, import paths, and data formats stable.
- Add short, plain-language comments near non-obvious rules, assumptions, or ordering constraints. Explain only what the code or project evidence supports. Skip narration of obvious operations. Preserve meaningful comments and tool directives.
- Extract a helper when a block has a clear responsibility and a name that makes the caller easier to read. Split files only when a real responsibility boundary warrants it. Check imports, initialization order, and existing entry points after a move.
- Preserve comparisons, branch priority, short-circuit evaluation, iteration order, numeric precision, mutation, and the timing and number of side effects. Avoid changing data structures or replacing the algorithm for speed or brevity.

## Verify each change

1. Review the diff against the starting copy. Map each original decision, loop, calculation, and state update in the changed path to its counterpart. Check that moving expressions into helpers did not make conditional work unconditional.
2. Repeat the same checks and compare results, including relevant ordering, errors, printed output, file contents, mutations, and external call sequences. Run applicable project checks and broader tests when shared code changed. A successful build or lint run alone cannot establish equivalent behavior.
3. Investigate differences. Correct or undo your own affected edits and rerun checks. Keep the original expectations intact. If a risky change remains uncertain, leave that section as it was and explain the gap.

Summarize the changes and why any restructuring helped. Give the commands or cases checked, their before-and-after results, what the algorithm review established, and any existing failures or untested paths. Limit confidence claims to the evidence available.
