---
name: creative
description: "Choose the pet workflow for a custom Codex companion or help the user find which creative skill is available. This collection covers Codex pets only."
---

# Creative

## Choose how to help

- With no task, show the numbered options below in plain English. Include the short skill names. Accept a number as a follow-up to the last menu. A number alone opens that group or gives a specialist example. Never treat an unrelated number as a selection.
- For “find”, “which skill”, “list”, or “search” requests about skills, match the user's wording against names, purposes and synonyms. Show the closest matches with a one-line reason and a copyable example. For an explicit full list, show all entries. Stay in lookup mode until the user asks for work.
- For a concrete task, skip the menu. Choose the smallest set of skills that covers the goal. Honor a named skill. Only ask a question if missing information changes the choice or prevents useful work.

## Use a selected skill

Resolve the exact name in this collection using the current skill catalog, including a plugin prefix if present. Load and follow the selected skill's instructions through the host. Where local files are accessible, the corresponding sibling is `../<name>/SKILL.md` relative to this skill's folder. Respect disabled skills and host permissions. If a skill cannot be loaded, say so and offer a direct alternative using available evidence. Never claim to have used an unavailable skill.

Carry forward the user's inputs, constraints and prior answers. Follow each specialist's permission and confirmation rules. Selecting a skill grants no extra access. For multiple steps, pass relevant evidence to the next step and give one combined answer. Avoid repeating a step or routing back to a parent.

## Creative menu

1. `$hatch-pet` — Create, repair or check an animated Codex pet.

## How to choose

Distinguish a concept, a new pet, and repairs to existing art. For a concept, help with the brief without starting a build. For a build or repair, check the image, Python and file tools required by the specialist before promising an atlas. In a limited chat, explain what is missing and give a ready-to-use prompt for a compatible Codex session. Never report a pet as installed on a device you cannot verify.

For any additional specialist named above, use the same lookup and permission rules. If the task is outside this group, suggest the relevant group or a direct skill without starting a routing loop.
