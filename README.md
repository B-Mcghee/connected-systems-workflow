# connected-systems-workflow

A packaged, config-driven engineering workflow that takes **any** codebase change — feature, fix, refactor, integration, or a whole-app conversion — from a structured intake all the way to a merge-ready PR, with a gate between every phase. Generalized from a personal integration workflow so it runs on any repo, tracker, and stack.

It exists to close a specific gap: **a capable non-engineer (or any engineer) can drive a rigorous, system-level change by answering a few intake questions** — the orchestrator runs the connected-systems pipeline, spawns the right specialist at each phase, and refuses to advance past a phase whose proof artifact is missing.

**New here? Run `/explain`** — it crawls the installed plugin and gives a plain-language, executive briefing of what it is and what it can do, before you commit to a run.

## What it is NOT
- **Not a desktop→web converter.** It's a general connected-systems workflow; conversions are just one kind of change it can drive.
- **Not a one-click button.** It's a guided, gated, specialist-routing assistant. It produces a plan + verified code + a self-reviewed PR. It does **not** deploy infrastructure, grant cloud access, or make product/exposure decisions for you — those remain human calls (it asks for them at the intake/expectations gates and hands off what it can't do).

## The pipeline

```
intake (structured) → discovery → system-contract (+gate +stateless validation)
  → pre-plan expectations gate → investigation → plan
  → architect review (convergence loop) → TDD (RED-GREEN-REFACTOR)
  → E2E verification → ship (finalize-pr) → self-review
```

Each phase has one owning agent/skill; each produces an artifact in `temp-<feature>/` that gates the next phase. Depth scales with the size of the change; the presence of phases never does. The pipeline **ends at a merge-ready, self-reviewed, CI-checked PR** — persisting a durable knowledge-base write-up is operator/org-specific and is intentionally not part of this plugin.

## Dependency: terraform-agent (required only for infrastructure work)

This workflow does **not** bundle the Terraform/IaC handler. Infrastructure steps are delegated to the separate **`terraform-agent`** plugin (from `symmetry-marketplace`). The dependency is **conditional**: only plans with infrastructure steps need it.

- **No infra steps** → no dependency; the workflow runs fully standalone.
- **Infra steps present + terraform-agent already available** (installed plugin, or already pulled into the workflow) → infra is delegated to it (validate/plan/OPA, never apply).
- **Infra steps present + terraform-agent NOT available** → the orchestrator **STOPS at the infra step and asks the user's consent to pull the dependency into the workflow.** It does **not** tell the user to go install it themselves, and there is **no silent fallback** to a generalist. On consent, it pulls terraform-agent in by one of two methods:
  1. **Vendor** the locally-cached copy into `agents/vendor/terraform-agent/`, or
  2. **Extract-as-skill** — install it as `skills/terraform-agent/` inside this plugin.

  Either way it becomes part of the workflow and infra steps proceed. On decline, the infra steps are descoped (deferred) and non-infra work continues. (Declared in `plugin.json` → `dependencies.required_for_infra`.)

## The generalization seam: `workflow-config.yaml`

Everything project-specific lives in `workflow-config.yaml` — ticket prefix, branch pattern, issue tracker (optional), repo stacks + build commands, engineer routing (incl. `terraform-agent` for infra), the structured intake questions (incl. the exposure options), gate thresholds, and template paths. Copy it, fill it in, and the same flow runs on your project. With no config, the **front half** (discovery → architect review) still runs on conversational input alone; only the tracker/branch-coupled **back half** degrades gracefully. After install, the live config + templates live at `~/.claude/connected-systems-workflow/`.

## Components

- **Orchestrator skill:** `connected-systems-workflow` — the entry point. Drives the phases, runs the `AskUserQuestion` intake gates, enforces phase discipline.
- **`/explain` skill:** crawls the installed plugin and produces a plain-language executive briefing of what it is and can do — the self-describing front door.
- **Phase agents:** discovery, system-contract-analyst, system-contract-validator, code-investigator, implementation-planner, principal-architect, the engineer pool (python/react/java/senior + test-author), e2e-test-author, and the self-review reviewers.
- **Phase skills/commands:** test-driven-development, ship-pr, finalize-pr, generate-qa-release-notes, self-review.
- **Templates:** system-contract, requirements, plan, architect-review (in `templates/`).
- **Rules:** integration-workflow (pipeline spec), connected-systems-protocol (the 3-question gate).

## Status: v0.2 (pre-beta)

Hardened from the v0.1 scaffold; not yet run end-to-end. Done in v0.2: plan + architect-review templates extracted into `templates/`; config/template/rule references point at the install location (`~/.claude/connected-systems-workflow/`) so install is pure copy — no rewriting; load-bearing hardcodes (branch gate, Jira namespace/host, repo build commands, recon-cache path) moved into `workflow-config.yaml`; personal-only skills (`document-work`, `evidence-for-pr`) removed; exposure intake offers only honestly-supported postures (private/VPN, public+Symmetry-self-signup, local-only). **Not yet validated by a real run** — that's the next step.

## Acceptance test (planned, once validated)
Run the finished plugin against `symmetry-workbench@354ed6c` (the last desktop-only Electron commit, before the hand-done web conversion) and check it produces a coexistence-correct plan + green TDD code. If it can drive that — Electron + native STE engine + 4 compilers + dual-target coexistence — it can drive far simpler changes. Acceptance is judged at the **plan + verified-code** layer, not deployment.

## Install (beta — by copy, not yet a marketplace)

Not in a marketplace yet (by design — it's proven by beta first). Install into a peer's Claude config by copy:

1. Copy each subfolder of `skills/` into `~/.claude/skills/`, `agents/*` into `~/.claude/agents/`, `commands/*` into `~/.claude/commands/`, `rules/*` into `~/.claude/rules/`.
2. Create `~/.claude/connected-systems-workflow/` and copy `workflow-config.yaml` + `templates/` into it (this is the home the workflow files reference — no path rewriting needed).
3. Restart Claude Code / open a new session.

Then `/explain` to understand it, `/connected-systems-workflow` to start, or "continue the workflow" to resume. (When eventually proven, it can be wrapped in a marketplace for one-command install.)
