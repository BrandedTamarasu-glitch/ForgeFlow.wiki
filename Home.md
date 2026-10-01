# ForgeFlow Wiki

**A software delivery workshop for Claude Code and Codex.**

ForgeFlow helps turn an idea into a scoped brief, working code, an evidence-backed review, and a shipping handoff. Specialist agents share useful project context, while the local dashboard shows reported activity, project readiness, and recorded review outcomes. Ember, the small robot at the forge, makes the current phase visible.

![The ForgeFlow workshop with Ember, project readiness, review outcomes, and live activity](https://raw.githubusercontent.com/BrandedTamarasu-glitch/ForgeFlow/main/docs/images/forgeflow-workshop.png)

## Start Here

1. **[Visual user guide](https://github.com/BrandedTamarasu-glitch/ForgeFlow/blob/main/docs/user-guide.html)** or **[19-page PDF](https://github.com/BrandedTamarasu-glitch/ForgeFlow/blob/main/docs/ForgeFlow-User-Guide.pdf)**: an illustrated end-to-end walkthrough. On GitHub, download the HTML and open it in your browser; its images and controls work offline.
2. **[Quick Start](Quick-Start)**: install into your host, enable the dashboard, and run one small task in your own project.
3. **[User Paths](User-Paths)**: choose a workflow for the outcome you need.
4. **[Dashboard and Ember](Dashboard)**: understand current activity, readiness, evidence, and empty states.

[Why ForgeFlow](Why-Forgeflow) explains the approach. [4.7.0 release notes](https://github.com/BrandedTamarasu-glitch/ForgeFlow/blob/main/docs/changelogs/v4.7.0.html) describe the packaged version. This wiki follows the current source. The visual guide identifies its own source edition.

## New in 4.7.0

[Review and execution](Review-And-Execution-Evolution) now preserves immutable evidence, supports bounded follow-up requests and prepares review packets through one ready-or-blocked operation. The task owner can choose relevant capability procedures on demand after recording the need, scope, prerequisites and budget. Existing authorization and exclusions still apply; comparative benefit labels remain evaluation.

Use one relevant owned-PR walkthrough and focused checks for ordinary feature acceptance. Benchmarks and repeated review cohorts require a separate request. Update managed installations and restart host sessions; live discovery and broad platform benefit are separate qualification.

## New in 4.6.2

[Local shipping previews](Task-Evidence#local-shipping-previews) now include staged and unstaged edits and nonignored new files alongside committed changes, with one entry per path. Task validation remains tied to current evidence.

## Communication guidance from 4.6.1

The [communication guide](Agent-Roles#communication-with-the-user) explains the updated writing rules: audience-appropriate detail, useful progress updates, concrete examples, and clear validation limits. Exact technical details and structured output remain intact.

## Agent names introduced in 4.6.0

[Agent Roles](Agent-Roles) covers Builder, Guardian, Designer, Coordinator, Architect, Product Lead, and Verifier, with their phase responsibilities, host identifiers, and legacy-name mapping. CLI and dashboard messages carry explicit task context, and agent prompts include Orwell's six writing rules. History, context rebuild, cleanup and recovery fixes preserve compatibility across the rename.

For the first upgrade from legacy names, follow the [source-checkout procedure](https://github.com/BrandedTamarasu-glitch/ForgeFlow/blob/main/docs/role-migration-upgrade.md). An old installed updater cannot apply the new preservation rules during its own update. Later releases use the newly installed helper.

## A First Useful Task

Use [Task Evidence and Recovery](Task-Evidence) to connect acceptance criteria, current proof, and resumable phase history across Claude Code and Codex.

| Step | Claude Code | Codex | Result |
|---|---|---|---|
| Design | `/consult` | `$consult` | A brief with scope and validation |
| Build | `/implement` | `$implement` | Working changes and focused checks |
| Review | `/review` | `$forge-review` | Findings supported by evidence |
| Ship | `/ship` | `$ship` | A reviewable handoff and shipping preparation |

Add a concrete task after the command and run one phase at a time. Request commits, pushes, PRs, or deployment explicitly. Codex's built-in `/review` is separate from ForgeFlow's `$forge-review`; the larger Claude slash-command catalog does not imply a matching Codex skill for every entry.

For a small task, start with `/quick` or `$quick`. For an uncertain direction, start with discuss, research, and plan. [Workflow Commands](Workflow-Commands) covers the full reference, and [Agent Roles](Agent-Roles) explains who does what.

## Install And Operate

- [Quick Start](Quick-Start), [Codex First Run](Codex-First-Run), [Template Installer](Template-Installer)
- [Settings and Recovery](Settings-And-Recovery), [Migration Guide](Migration-Guide)
- [Dashboard and Ember](Dashboard), [Local Data and Privacy](Local-Data-And-Privacy)
- [Demos](Demos), [Common Stack Examples](Common-Stack-Examples)

## Workflows And Project Context

- [User Paths](User-Paths), [Workflow Commands](Workflow-Commands), [Agent Roles](Agent-Roles)
- [Review Routing](Review-Routing), [Research Divergence](Research-Divergence)
- [Context Intelligence](Context-Intelligence), [Context Budget Examples](Context-Budget-Examples)
- [Optional Obsidian Vault Memory](Vault-Memory)
- [Implementation Notes](Implementation-Notes), [Project Learnings](Project-Learnings), [User Profile Guidance](User-Profile-Guidance)
- [Lean Quick Path](Lean-Quick-Path), [Lean Evidence](Lean-Evidence), [Lean Portability](Lean-Portability), [Telemetry Readiness](Telemetry-Readiness)

## Evaluate And Adopt

These are optional structured trials and evidence tools. You do not need a pilot report or benchmark to complete your first task.

- **Try it:** [Package Release Onboarding](Package-Release-Onboarding), [Branch Trial](Branch-Trial), [Maintainer Pilot](Maintainer-Pilot), [Adoption Pack](Adoption-Pack)
- **Decide as a team:** [Team Adoption Criteria](Team-Adoption-Criteria), [Team Privacy Boundaries](Team-Privacy-Boundaries), [Support Triage](Support-Triage), [CI and Headless Deferrals](CI-Headless-Deferrals)
- **Capture pilot evidence:** [Evidence Log](Pilot-Evidence-Log), [Public Summary](Pilot-Public-Summary), [Support Rollup](Pilot-Support-Rollup), [Adoption Comparison](Pilot-Adoption-Comparison), [Next Action Decision](Pilot-Next-Action-Decision)
- **Compare actual outcomes:** [Workflow Comparison](Workflow-Comparison), [Evaluation Sharing](Evaluation-Sharing), [Evaluation Summary Collection](Evaluation-Summary-Collection), [Public Examples](Public-Examples)
- **Improve onboarding:** [First Run Friction](First-Run-Friction), [Friction to Fix](Friction-To-Fix), [Field Validation](Field-Validation)

Record observed results. Missing optional evidence is not a failed installation, and an animation or live message is not proof that validation passed.

## Maintain And Release

- [Release Process](Release-Process), [Release Gate](Release-Gate), [Clean Checkout Install Verification](Clean-Checkout-Install-Verification)
- [Maintaining the Wiki](Maintaining-The-Wiki)
- [Roadmap](Roadmap)
- [Review and execution evolution](Review-And-Execution-Evolution)
- [Historical 4.3.0 release brief](Forgeflow-4.3-Release-Brief)

The editable source for these pages lives in [docs/wiki in the repository](https://github.com/BrandedTamarasu-glitch/ForgeFlow/tree/main/docs/wiki). The GitHub wiki is a separate published copy. Use the [documentation entry](https://github.com/BrandedTamarasu-glitch/ForgeFlow/blob/main/docs/index.html) for a compact navigation page, or the [README](https://github.com/BrandedTamarasu-glitch/ForgeFlow/blob/main/README.md) for the project overview.
