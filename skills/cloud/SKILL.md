---
name: cloud
description: "Choose or combine cloud infrastructure skills when the question spans resource layout, AWS changes, connectivity, environment differences or spending."
---

# Cloud

## Choose how to help

- With no task, show the numbered options below in plain English. Include the short skill names. Accept a number as a follow-up to the last menu. A number alone opens that group or gives a specialist example. Never treat an unrelated number as a selection.
- For “find”, “which skill”, “list”, or “search” requests about skills, match the user's wording against names, purposes and synonyms. Show the closest matches with a one-line reason and a copyable example. For an explicit full list, show all entries. Stay in lookup mode until the user asks for work.
- For a concrete task, skip the menu. Choose the smallest set of skills that covers the goal. Honor a named skill. Only ask a question if missing information changes the choice or prevents useful work.

## Use a selected skill

Resolve the exact name in this collection using the current skill catalog, including a plugin prefix if present. Load and follow the selected skill's instructions through the host. Where local files are accessible, the corresponding sibling is `../<name>/SKILL.md` relative to this skill's folder. Respect disabled skills and host permissions. If a skill cannot be loaded, say so and offer a direct alternative using available evidence. Never claim to have used an unavailable skill.

Carry forward the user's inputs, constraints and prior answers. Follow each specialist's permission and confirmation rules. Selecting a skill grants no extra access. For multiple steps, pass relevant evidence to the next step and give one combined answer. Avoid repeating a step or routing back to a parent.

## Cloud menu

1. `$understand-infrastructure` — Explain how resources connect, using the infrastructure files.
2. `$cloudformation-reviewer` — Review a CloudFormation or SAM template, or an AWS change set.
3. `$network-flow` — Trace a connection between two endpoints, including the return path.
4. `$environment-compare` — Compare two environments and find important differences.
5. `$cloud-cost-review` — Find what drove a bill increase and where savings are possible.

## How to choose

For a connection that fails in only one environment, compare effective settings, then trace the failing path using those differences. For a cost question, start with usage and prices. Add a resource map only when attribution is unclear. Separate what the template declares from what is running. A review gives no authority to change cloud resources.

For any additional specialist named above, use the same lookup and permission rules. If the task is outside this group, suggest the relevant group or a direct skill without starting a routing loop.
