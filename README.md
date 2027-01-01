# Codex Skills

**Start with `$hub`.** Describe what you need in plain English. The hub can help you find a skill or use the right skills together. You can still call any individual skill directly.

This collection has **31 skills**. One hub helps you search, seven group skills help you choose, and 23 individual skills handle specific jobs.

## Table of contents

1. [Try it in a chat](#try-it-in-a-chat)
2. [Find a skill quickly](#find-a-skill-quickly)
3. [Install in Codex](#install-in-codex)
4. [Use in ChatGPT](#use-in-chatgpt)
5. [Browse all skills](#browse-all-skills)
6. [Update](#update)
7. [Troubleshooting](#troubleshooting)

## Try it in a chat

Type these examples **inside a Codex chat**, one at a time. PowerShell and Bash treat `$` as a variable.

| What you want | What to type |
| --- | --- |
| See the seven groups | `$hub` |
| Search without starting work | `$hub Find skills for an AWS bill increase` |
| Get a recommendation | `$hub Which skill can explain a failing test?` |
| Ask the hub to do a task | `$hub Explain this repository to a new developer` |
| Choose a group | `$support Find the first error in these logs` |
| Choose one skill directly | `$review-pr Compare feature/login against main` |
| Combine two tasks | `$devops Check this rollout plan and draft recovery steps` |

**Try the menu.** Send `$hub`, then reply `2` to see cloud skills. Pick a number from the latest menu for an example, or describe your problem. For instance, “My app connects to Redis in staging but fails in production.” Codex can compare both environments and trace the connection.

A master skill guides Codex to read the relevant instructions. It does not run every skill in a group. It can only use tools, files and services available in that chat. Give it the relevant code, a link it can access or a redacted log. Leave out passwords and API keys.

## Find a skill quickly

- **Codex CLI or IDE** — Type `$` and start typing a name, such as `$log`. Pick `log-analyzer`. Use `/skills` to browse.
- **ChatGPT** — Type `@` and look for **Skills Hub** or the name of a skill in the installed plugin.
- **Forgot the name?** Ask `$hub Find a skill for slow SQL queries`. You can also describe the problem normally. Pick a skill explicitly when you want a specific workflow.

## Install in Codex

### Ask Codex to install the collection

Paste this into Codex on the computer where you want the skills. You need read access to the repository.

> Install the 31 skills from the skills folder of https://github.com/dhanushanthp/codex-skills using $skill-installer. Include the hub, all seven group skills and all individual skills. Skip existing folders and tell me which ones were skipped.

Start a new chat and type `$hub`. If it does not appear, restart Codex and check `/skills`.

### Copy the folders yourself

Use this option if you prefer to install from a local copy. If you already have the repository, open its folder and skip the clone step.

```sh
git clone https://github.com/dhanushanthp/codex-skills.git
cd codex-skills
```

Run **one** of the blocks below from the repository folder. Both copy only missing folders. For a fresh setup, use the paths below. If your skills are already in `~/.codex/skills`, change `.agents` to `.codex` on the first line. For a custom location, set the first line to that folder.

**Windows PowerShell**

```powershell
$destination = Join-Path $HOME '.agents/skills'
New-Item -ItemType Directory -Force -Path $destination | Out-Null
Get-ChildItem -LiteralPath ./skills -Directory | ForEach-Object {
    $target = Join-Path $destination $_.Name
    if (Test-Path -LiteralPath $target) {
        Write-Output "Skipped $target"
    } else {
        Copy-Item -LiteralPath $_.FullName -Destination $target -Recurse
    }
}
```

**macOS or Linux**

```sh
destination="$HOME/.agents/skills"
mkdir -p "$destination"
for source_dir in skills/*; do
  target="$destination/${source_dir##*/}"
  if [ -e "$target" ] || [ -L "$target" ]; then
    echo "Skipped $target"
  else
    cp -R "$source_dir" "$target"
  fi
done
```

For just one skill, copy its whole folder, for example `skills/review-pr`. For a single project, put the folders in that project's `.agents/skills/`. Keep the group skills and their individual skills together so the menus work.

## Use in ChatGPT

1. Sign in to the workspace that has access to **Dhanushanth’s Codex Skills**.
2. Open [Plugins](https://chatgpt.com/plugins). Find the plugin and install it if offered. The owner can also look under **Created by you**.
3. Open a new chat, type `@`, select **Skills Hub** and ask “Which skill should I use to check a release?”

This plugin is private. A GitHub checkout does not grant access to it. If you use a different workspace, use the local instructions above or ask the owner for access. A chat on another device cannot automatically read files on your computer.

## Browse all skills

Select a name to read its instructions. The group numbers match the [`$hub`](skills/hub/SKILL.md) menu.

### 1. [`$developer`](skills/developer/SKILL.md)

- [`$review-pr`](skills/review-pr/SKILL.md) — Review an existing PR or compare two branches. Keep the review read-only.
- [`$create-pr`](skills/create-pr/SKILL.md) — Draft a pull request from commits. Only open it when explicitly requested.
- [`$debug-root-cause`](skills/debug-root-cause/SKILL.md) — Trace a bug or failing test to the first incorrect state.
- [`$performance-review`](skills/performance-review/SKILL.md) — Investigate latency, throughput, memory or query cost.
- [`$refactor-for-clarity`](skills/refactor-for-clarity/SKILL.md) — Make code easier to read while keeping the same behavior.

### 2. [`$cloud`](skills/cloud/SKILL.md)

- [`$understand-infrastructure`](skills/understand-infrastructure/SKILL.md) — Explain how resources connect, using the infrastructure files.
- [`$cloudformation-reviewer`](skills/cloudformation-reviewer/SKILL.md) — Review a CloudFormation or SAM template, or an AWS change set.
- [`$network-flow`](skills/network-flow/SKILL.md) — Trace a connection between two endpoints, including the return path.
- [`$environment-compare`](skills/environment-compare/SKILL.md) — Compare two environments and find important differences.
- [`$cloud-cost-review`](skills/cloud-cost-review/SKILL.md) — Find what drove a bill increase and where savings are possible.

### 3. [`$devops`](skills/devops/SKILL.md)

- [`$cicd-review`](skills/cicd-review/SKILL.md) — Check how the pipeline builds, tests and promotes an artifact.
- [`$deployment-risk`](skills/deployment-risk/SKILL.md) — Assess a proposed rollout, its risks and recovery options.
- [`$release-validator`](skills/release-validator/SKILL.md) — Check a deployed version or canary against a baseline.

### 4. [`$support`](skills/support/SKILL.md)

- [`$incident-investigator`](skills/incident-investigator/SKILL.md) — Investigate an outage using alerts, changes, logs and reports.
- [`$log-analyzer`](skills/log-analyzer/SKILL.md) — Find error patterns or follow a request through logs.
- [`$runbook-generator`](skills/runbook-generator/SKILL.md) — Write a step-by-step guide for an alert or recovery task.

### 5. [`$architect`](skills/architect/SKILL.md)

- [`$requirement-analyzer`](skills/requirement-analyzer/SKILL.md) — Find missing details and turn a request into testable rules.
- [`$solution-architect`](skills/solution-architect/SKILL.md) — Compare designs and explain the trade-offs.
- [`$audit-decision-workflows`](skills/audit-decision-workflows/SKILL.md) — Check how an existing decision is made and what it affects.

### 6. [`$documentation`](skills/documentation/SKILL.md)

- [`$understand-project`](skills/understand-project/SKILL.md) — Map an unfamiliar project and find where to start reading.
- [`$generate-documentation`](skills/generate-documentation/SKILL.md) — Write or update a README, API guide or walkthrough.
- [`$code-to-business`](skills/code-to-business/SKILL.md) — Explain what code does using business rules and examples.

### 7. [`$creative`](skills/creative/SKILL.md)

- [`$hatch-pet`](skills/hatch-pet/SKILL.md) — Create, repair or check an animated Codex pet.

Hatch Pet needs compatible Codex image generation, Python and file tools. Its [Apache 2.0 license](skills/hatch-pet/LICENSE.txt) is included.

## Update

Run `git pull --ff-only` in your clone. Run the copy steps again to add missing skills. They skip folders you already have. To update an existing skill, compare the two folders, back up your edits and replace only the folder you want to update. Keep its `SKILL.md`, `agents` folder and any supporting files together.

The GitHub repository, installed folders and private plugin are separate copies. A Git push does not update the plugin. The owner must publish a new plugin version for cloud changes.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| A skill is missing | Start a new chat. Check `/skills`, restart Codex and check whether the skill is disabled. |
| The same name appears twice | Check for a local copy, a project copy and a plugin copy. Select the source you want. |
| The hub finds a skill but cannot use it | Check that the individual skill is installed and enabled. Try calling it directly. |
| A review cannot see a branch | Open Codex in the right repository or give the chat access to the change. |
| ChatGPT cannot find the plugin | Check your workspace and whether the plugin is installed there. |

See [OpenAI's guide to skills](https://learn.chatgpt.com/docs/build-skills) for the supported locations and shortcuts.
