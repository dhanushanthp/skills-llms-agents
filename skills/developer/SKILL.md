---
name: developer
description: "Choose or combine development skills when the user wants help working on code and needs to pick a workflow. Prefer a directly requested specialist for a single clear task."
---

# Developer

## Choose how to help

- With no task, show the numbered options below in plain English. Include the short skill names. Accept a number as a follow-up to the last menu. A number alone opens that group or gives a specialist example. Never treat an unrelated number as a selection.
- For “find”, “which skill”, “list”, or “search” requests about skills, match the user's wording against names, purposes and synonyms. Show the closest matches with a one-line reason and a copyable example. For an explicit full list, show all entries. Stay in lookup mode until the user asks for work.
- For a concrete task, skip the menu. Choose the smallest set of skills that covers the goal. Honor a named skill. Only ask a question if missing information changes the choice or prevents useful work.

## Use a selected skill

Resolve the exact name in this collection using the current skill catalog, including a plugin prefix if present. Load and follow the selected skill's instructions through the host. Where local files are accessible, the corresponding sibling is `../<name>/SKILL.md` relative to this skill's folder. Respect disabled skills and host permissions. If a skill cannot be loaded, say so and offer a direct alternative using available evidence. Never claim to have used an unavailable skill.

Carry forward the user's inputs, constraints and prior answers. Follow each specialist's permission and confirmation rules. Selecting a skill grants no extra access. For multiple steps, pass relevant evidence to the next step and give one combined answer. Avoid repeating a step or routing back to a parent.

## Developer menu

1. `$review-pr` — Review an existing PR or compare two branches. Keep the review read-only.
2. `$create-pr` — Draft a pull request from commits. Only open it when explicitly requested.
3. `$debug-root-cause` — Trace a bug or failing test to the first incorrect state.
4. `$performance-review` — Investigate latency, throughput, memory or query cost.
5. `$refactor-for-clarity` — Make code easier to read while keeping the same behavior.

## How to choose

An unexplained failure calls for diagnosis before any requested fix. For slow code, start with measurements. For a readability change, capture behavior before editing and check it again afterward. If the request is only for review, report findings without applying edits. When preparing a PR after a change, distinguish committed work from local edits.

For any additional specialist named above, use the same lookup and permission rules. If the task is outside this group, suggest the relevant group or a direct skill without starting a routing loop.
