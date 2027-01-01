# Codex skills

This repository contains 23 skills. Each directory under [skills](skills/) contains the skill instructions in `SKILL.md` and its interface settings in `agents/openai.yaml`. Keep the whole directory together when copying a skill.

## Catalog

| Skill | When to use it |
| --- | --- |
| [requirement-analyzer](skills/requirement-analyzer/SKILL.md) | Find gaps in requirements and define acceptance criteria. |
| [solution-architect](skills/solution-architect/SKILL.md) | Compare design options and plan implementation. |
| [understand-project](skills/understand-project/SKILL.md) | Explore a repository and trace how its components interact. |
| [code-to-business](skills/code-to-business/SKILL.md) | Explain business rules implemented in code. |
| [audit-decision-workflows](skills/audit-decision-workflows/SKILL.md) | Trace a decision and check its downstream effects. |
| [generate-documentation](skills/generate-documentation/SKILL.md) | Write or update documentation from the implementation. |
| [debug-root-cause](skills/debug-root-cause/SKILL.md) | Isolate the cause of a reproducible failure. |
| [performance-review](skills/performance-review/SKILL.md) | Identify bottlenecks using measurements. |
| [refactor-for-clarity](skills/refactor-for-clarity/SKILL.md) | Simplify code while preserving behavior. |
| [create-pr](skills/create-pr/SKILL.md) | Prepare a pull request from committed changes. |
| [review-pr](skills/review-pr/SKILL.md) | Review branch changes and deployment readiness. |
| [understand-infrastructure](skills/understand-infrastructure/SKILL.md) | Map infrastructure resources and dependencies. |
| [cloudformation-reviewer](skills/cloudformation-reviewer/SKILL.md) | Review AWS CloudFormation and SAM changes. |
| [cloud-cost-review](skills/cloud-cost-review/SKILL.md) | Find cost drivers and potential savings. |
| [network-flow](skills/network-flow/SKILL.md) | Trace traffic between endpoints. |
| [environment-compare](skills/environment-compare/SKILL.md) | Compare configuration across environments. |
| [cicd-review](skills/cicd-review/SKILL.md) | Check build and delivery pipelines. |
| [deployment-risk](skills/deployment-risk/SKILL.md) | Assess rollout risks and recovery options. |
| [release-validator](skills/release-validator/SKILL.md) | Verify a deployed release against a baseline. |
| [incident-investigator](skills/incident-investigator/SKILL.md) | Reconstruct a service incident from operational evidence. |
| [log-analyzer](skills/log-analyzer/SKILL.md) | Find error patterns and anomalies in logs. |
| [runbook-generator](skills/runbook-generator/SKILL.md) | Write procedures for operations and recovery. |
| [hatch-pet](skills/hatch-pet/SKILL.md) | Create and validate animated Codex pets. Includes scripts, tests, references, and its [Apache 2.0 license](skills/hatch-pet/LICENSE.txt). |

## Restore a skill on Windows

Run this PowerShell example from the repository root. Choose the skill by changing `$name`. The example stops if the destination already exists.

```powershell
$name = 'review-pr'
$root = Join-Path $HOME '.codex\skills'
$destination = Join-Path $root $name
if (Test-Path -LiteralPath $destination) { throw "Already installed at $destination" }
New-Item -ItemType Directory -Force -Path $root | Out-Null
Copy-Item -LiteralPath "skills\$name" -Destination $destination -Recurse
```

## Track changes

The repository is a snapshot. Edits to the installed skills stay in the installation directory until you copy them here. To compare an installed skill with the repository copy, run the following from the repository root.

```powershell
git diff --no-index -- skills/review-pr "$HOME\.codex\skills\review-pr"
```

Git returns exit code 1 when the two copies differ. After copying the changes you want to keep, stage the skill with `git add -- skills/review-pr` and review it with `git diff --cached -- skills/review-pr`.
