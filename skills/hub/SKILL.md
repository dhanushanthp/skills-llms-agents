---
name: hub
description: "Browse or search this collection of Codex skills, recommend a skill, or coordinate a task across several groups. Use when the user wants help choosing skills or explicitly selects the hub."
---

# Skills Hub

## Choose how to help

- With no task, show the numbered options below in plain English. Include the short skill names. Accept a number as a follow-up to the last menu. A number alone opens that group or gives a specialist example. Never treat an unrelated number as a selection.
- For “find”, “which skill”, “list”, or “search” requests about skills, match the user's wording against names, purposes and synonyms. Show the closest matches with a one-line reason and a copyable example. For an explicit full list, show all entries. Stay in lookup mode until the user asks for work.
- For a concrete task, skip the menu. Choose the smallest set of skills that covers the goal. Honor a named skill. Only ask a question if missing information changes the choice or prevents useful work.

## Use a selected skill

Resolve the exact name in this collection using the current skill catalog, including a plugin prefix if present. Load and follow the selected skill's instructions through the host. Where local files are accessible, the corresponding sibling is `../<name>/SKILL.md` relative to this skill's folder. Respect disabled skills and host permissions. If a skill cannot be loaded, say so and offer a direct alternative using available evidence. Never claim to have used an unavailable skill.

Carry forward the user's inputs, constraints and prior answers. Follow each specialist's permission and confirmation rules. Selecting a skill grants no extra access. For multiple steps, pass relevant evidence to the next step and give one combined answer. Avoid repeating a step or routing back to a parent.

## Main menu

1. `$developer` — Developer · review-pr, create-pr, debug-root-cause, performance-review, refactor-for-clarity
2. `$cloud` — Cloud · understand-infrastructure, cloudformation-reviewer, network-flow, environment-compare, cloud-cost-review
3. `$devops` — DevOps · cicd-review, deployment-risk, release-validator
4. `$support` — Support · incident-investigator, log-analyzer, runbook-generator
5. `$architect` — Architect · requirement-analyzer, solution-architect, audit-decision-workflows
6. `$documentation` — Documentation · understand-project, generate-documentation, code-to-business
7. `$creative` — Creative · hatch-pet

For a bare menu, give a few plain words about each group and leave the long lists of specialists for follow-up. For a group selection, show its numbered specialists. Keep numbers relative to the most recent menu. When offering a command in ChatGPT, use the skill picker with `@`. In the Codex CLI use `$`.

## Examples

- “Which skill can explain why my AWS bill doubled?” → suggest `$cloud-cost-review` and a sample prompt. Do not inspect billing data yet.
- “Check a rollout and draft a recovery guide” → combine the relevant release check with `$runbook-generator`. Use the identified risks in the guide. Do not execute the rollout.
- “Help with errors” → distinguish a failing test, a log excerpt and a live outage using any context already provided.

Use a group's instructions when the task needs a choice within that group. Go directly to the specialist for an unambiguous match. For a search outside the menu, also check discoverable skills in the current session and clearly distinguish additional matches from this collection.
