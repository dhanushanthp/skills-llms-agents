---
name: devops
description: "Choose or combine checks for a build pipeline, a planned rollout or a deployed release. Use when the user needs help deciding which release checks apply."
---

# DevOps

## Choose how to help

- With no task, show the numbered options below in plain English. Include the short skill names. Accept a number as a follow-up to the last menu. A number alone opens that group or gives a specialist example. Never treat an unrelated number as a selection.
- For “find”, “which skill”, “list”, or “search” requests about skills, match the user's wording against names, purposes and synonyms. Show the closest matches with a one-line reason and a copyable example. For an explicit full list, show all entries. Stay in lookup mode until the user asks for work.
- For a concrete task, skip the menu. Choose the smallest set of skills that covers the goal. Honor a named skill. Only ask a question if missing information changes the choice or prevents useful work.

## Use a selected skill

Resolve the exact name in this collection using the current skill catalog, including a plugin prefix if present. Load and follow the selected skill's instructions through the host. Where local files are accessible, the corresponding sibling is `../<name>/SKILL.md` relative to this skill's folder. Respect disabled skills and host permissions. If a skill cannot be loaded, say so and offer a direct alternative using available evidence. Never claim to have used an unavailable skill.

Carry forward the user's inputs, constraints and prior answers. Follow each specialist's permission and confirmation rules. Selecting a skill grants no extra access. For multiple steps, pass relevant evidence to the next step and give one combined answer. Avoid repeating a step or routing back to a parent.

## DevOps menu

1. `$cicd-review` — Check how the pipeline builds, tests and promotes an artifact.
2. `$deployment-risk` — Assess a proposed rollout, its risks and recovery options.
3. `$release-validator` — Check a deployed version or canary against a baseline.

## How to choose

Identify the rollout stage from the evidence. Before deployment, assess the plan and list the checks to perform later. Never report a future check as passed. For a live canary, check actual health, exposure and stop conditions. Compare environments with `environment-compare` when drift matters. Use `runbook-generator` if the user also wants written recovery steps. For a live outage, prioritize `incident-investigator`. Keep the result advisory. Do not deploy, roll back or approve a release.

For any additional specialist named above, use the same lookup and permission rules. If the task is outside this group, suggest the relevant group or a direct skill without starting a routing loop.
