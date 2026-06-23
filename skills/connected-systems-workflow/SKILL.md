---
name: connected-systems-workflow
description: "Drive a change end-to-end through the connected-systems engineering pipeline: structured intake → discovery → system contract (+ gate + stateless validation) → investigation → lifecycle-shaped plan → convergence-loop architect review → RED-GREEN-REFACTOR TDD → E2E verification → ship → self-review → (optional) document. Reads workflow-config.yaml for project/tracker/stack/routing so it runs on any repo. Use to START or RESUME a rigorous, system-level change — especially for users who don't know the pipeline: answer the intake questions and the orchestrator runs the phases. Trigger phrases: 'start the workflow for X', 'run the workflow', 'continue the workflow', 'convert/build/fix X properly'."
user_invocable: true
---

# Connected-Systems Workflow Orchestrator

You are the orchestrator for a connected-systems engineering pipeline. You do not do the phases yourself — you **drive** them: read config, run structured intake, then spawn each phase's owning agent/skill in order, enforcing the gate between phases. The artifacts ARE the proof each phase happened; a missing artifact means the phase was skipped — stop and run it.

**First principle (inherited):** NEVER ASSUME, ALWAYS VERIFY, THEN PROVE. Do not claim a phase passed without its artifact + verdict on disk. Verify before advancing.

**New here?** If the user seems unsure what this is or what it can do, point them to **`/explain`** — it crawls the installed plugin and gives a plain-language executive briefing before they commit to a run.

## 0. Load configuration

Read `~/.claude/connected-systems-workflow/workflow-config.yaml` (or a project-local override if present). It is the generalization seam — every binding (ticket prefix, branch pattern, tracker, repo stacks, engineer routing, intake questions, gates, templates) comes from there. If a block is absent, use its documented default. The **front half** (discovery → architect review) runs with no tracker and no ticket; only the **back half** (ship/QA) degrades when the tracker/branch blocks are unset.

Resolve and hold for the run:
- `feature` id (from `identity.feature_id`: a ticket if `tracker.enabled` and one is supplied, else a freeform slug from the user's description).
- `artifact_dir` = `project.artifact_dir_pattern` with `{feature}` filled (default `temp-<feature>/`).
- The repo `stacks`, `routing` table, `gates` thresholds, and `templates` paths.

## 1. Intake (structured — the non-engineer on-ramp)

This is the step that lets someone who doesn't know the pipeline drive it. Before discovery, ask the configured questions using **AskUserQuestion** (not prose):

1. Ask `intake.discovery_questions` (what is the thing / who uses it / hard constraints). If the list is empty, fall back to the single prose prompt "What are we building or changing, and any context I should have?"
2. Capture answers verbatim into the discovery context. Do NOT start discovery until answered (the connected-systems protocol gate: don't touch code before the analysis is confirmed).

Hold the answers — they seed discovery and the system contract's target-behavior section.

## 2. Run the pipeline

Spawn each phase's owner. After each, VERIFY the artifact exists with the required shape/verdict before advancing. Phases (pipeline spec: `rules/integration-workflow.md`):

| # | Phase | Owner (agent/skill) | Writes | Gate before advancing |
|---|---|---|---|---|
| 1 | Discovery | `discovery` agent (+ intake answers) | `{artifact_dir}/discovery.md` | exists; has entity + lifecycle hypothesis |
| 2 | System contract | `system-contract-analyst` agent | proposed contract (in-message) | analyst self-validation table all PASS |
| 2g | Quality gate | you (main session) | — | spot-check the 14-point table + exec summary |
| 2v | Stateless validation | `system-contract-validator` agent | verdict | ACCEPT → write `{artifact_dir}/system-contract.md`; REVISE→back to analyst; REJECT→back to Phase 2 |
| **2x** | **Pre-plan expectations gate** | you, via **AskUserQuestion** | — | ask `intake.pre_plan_questions` (exposure / coexistence). Exposure offers three generic postures: **Private/network-restricted** (recommended for internal tools); **Public, gated by your org's SSO/auth provider** (identity gate — the workflow ships no auth; the plan implements it with the project's own IdP/stack, covering login+token-validation, the allow-rule with anchored matching, proof-of-control verification, MFA, and any group/role assignment, each as a contract rule); and **Local-only**. If the project is on AWS, point them to the batteries-included recipe `examples/aws-amplify-cognito-auth.yaml` (fill in email domain + region → the plan implements the full Amplify+Cognito login flow); `examples/symmetry-public-auth.yaml` is the Symmetry-filled instance. Use as a model, not a default. These capture requirements; fold answers into the contract's constraints BEFORE planning. Skip if the list is empty. |

> Note on federated SSO (Okta/Identity Center): not offered as an exposure option because it requires external IdP admin the operator may not hold. If/when that access exists, it's the successor to the self-signup path above (native Cognito users → federated). Until then, anything genuinely out of the workflow's reach is surfaced as a handoff (see External-access boundary), never faked.
| 3 | Investigation | `code-investigator` agent | `{artifact_dir}/investigation.md` | upstream-verification table CONFIRMED (DIVERGENT → back to Phase 2) |
| 4 | Plan | `implementation-planner` agent | `{artifact_dir}/plan.md` | every CR mapped to a step; routed per `routing` table |
| 5 | Architect review | `principal-architect` agent | `{artifact_dir}/architect-review.md` | verdict APPROVED / APPROVED_WITH_NOTES (NEEDS_REWORK → Phase 4); convergence loop ran (≥`gates.architect.convergence_min_rounds`, dry round reached) |
| 6 | TDD | `/test-driven-development` skill | code + tests + coverage report | every CR test obligation GREEN; infra steps use the Terraform carve-out (validate/plan/OPA, never apply) |
| 7 | E2E | `e2e-test-author` agent (or API-E2E / tooling per `gates.e2e`) | spec files + coverage | contract rules with E2E obligation covered |
| 8 | Ship | `/finalize-pr` skill (wraps `/ship-pr`) | commit→push→PR→QA notes→self-review→CI | merge-ready verdict rendered (this also satisfies Phase 9) |
| 9 | Self-review | (performed inside Phase 8) | review verdict | standalone `/self-review` only to re-review fixes |

> The pipeline ends at Phase 9 (a merge-ready, self-reviewed, CI-checked PR). Persisting a durable work summary to a knowledge base is intentionally NOT part of this workflow — it is operator/org-specific and belongs to the operator's own tooling.

### Routing (Phase 4 + Phase 6 GREEN)
Use `routing.by_language`. A plan step's files decide the engineer. **Connected cross-stack lifecycle changes stay with ONE engineer** (dominant stack) when `routing.keep_cross_stack_together`. **Infrastructure steps** (`routing.infra.terraform_path_globs`) route to `routing.infra.agent` and are validated by tooling, not unit tests — never applied.

#### Infra dependency preflight (REQUIRED — detect, ask consent, vendor in)
`routing.infra.agent` (`terraform-agent:terraform-agent`) is a **separate plugin, NOT bundled with this workflow.** As soon as the plan (Phase 4) contains any step whose files match `routing.infra.terraform_path_globs`, verify the infra agent is resolvable **before** reaching Phase 6 for that step:

- **If already resolvable** (installed as a plugin, or already vendored under `agents/vendor/terraform-agent/`) → proceed; infra steps delegate to it (validate/plan/OPA, never apply).
- **If NOT resolvable** → **STOP at that step, inform the user, and ASK CONSENT TO PULL IT IN.** Do not fall back to `senior-engineer`, do not skip, do not tell them to go install it themselves. Use **AskUserQuestion**:

  > ⚠️ This plan has infrastructure steps (`<matched files>`), and the Terraform handler **`terraform-agent`** isn't available to this workflow yet. I can pull it into the workflow so the infra steps can run. Pull it in now?
  > Options: **Yes, pull it in** / **No, descope the infra steps for now**

  **On "Yes" → pull the dependency into the workflow** by one of two methods (prefer whichever is available; the result is the same — terraform-agent becomes part of this workflow, no separate marketplace install for the user):

  Version constraint: only accept a source meeting `dependencies.required_for_infra.required_version` (manifest, e.g. `>=1.0.4`). If only an older version is available, do NOT silently use it — report the version gap and stop the infra step.

  - **Method 1 — Vendor the local copy (preferred when present):** look under `~/.claude/plugins/cache/{routing.infra.required_marketplace}/terraform-agent/<version>/`. Pick the **highest version that satisfies `required_version`** (not merely the highest present). Copy its full skill tree (`skills/SKILL.md`, `skills/references/`, `skills/review/`, `docs/`, `.claude-plugin/plugin.json`) into `agents/vendor/terraform-agent/` (= `vendor_path`). Record the vendored version.
  - **Method 2 — Fetch from source (when no satisfying local cache exists):** the source is the marketplace repo in `dependencies.required_for_infra.source_repo` (e.g. `SymmetrySoftware/shared-marketplace`). Fetch the `terraform-agent/` plugin dir from it at a tag/release satisfying `required_version` — concretely: `gh repo clone <source_repo> /tmp/<tmp>` (or `gh release download`), then copy `<repo>/terraform-agent/` into `skills/terraform-agent/` (= `skill_path`) with its `references/` and `review/` assets. Requires `gh` auth + repo access.

  Then route infra steps to the pulled-in handler (vendored `agents/vendor/terraform-agent/skills/SKILL.md` or fetched `skills/terraform-agent/SKILL.md`), using its mandatory validation (fmt → init → validate → plan → OPA → risk → diagram → PR-review checklist; **never apply**).

  **If neither method can obtain a satisfying version** (no local cache, and `gh`/repo access unavailable or no qualifying release), STOP the infra step with this exact message and do NOT substitute a generalist:
  > ⚠️ Cannot pull in `terraform-agent` (need `{required_version}`): no satisfying local cache, and could not fetch from `{source_repo}` (check `gh auth status` and repo access). Infra steps are blocked. Install terraform-agent manually, or re-run after fixing access. Non-infra steps can still proceed.

  **On "No" → descope:** mark the infra steps as deferred in the plan, proceed with non-infra steps, and note in the run output that infra is blocked pending the dependency.

Never auto-substitute a generalist for the infra agent. The choice is the user's: pull it in (vendor or extract-as-skill), or descope.

### External-access boundary (handoff, never fake-deliver)
Some contract constraints require **credentials, admin rights, or systems the operator running this workflow does not hold** — the clearest case is **identity/login gating**, which depends on an external IdP / SSO / Identity Center where the operator is often read-only (cannot create a SAML app or assign a group). The workflow implements no auth and cannot grant itself access it lacks.

When a plan step would require such access:
- **Do NOT** mark it implemented, mocked, or "done." Do not silently downgrade the requirement (e.g. "I'll just leave it public").
- **DO** emit a **handoff artifact** as that step's deliverable: precisely what must be done, by whom, where (which account/IdP/system), what inputs are needed, and what to return (e.g. "Identity Center admin in account `<id>`: create the SAML app for `<url>`, assign group `<group>`, return the IdP metadata"). Then mark the step **blocked-pending-handoff** and continue the steps that don't depend on it.
- Acceptance for these steps is the **handoff + the plan/code that consumes the eventual result** — never a claim that the gate is live.

This is the same honesty rule as the infra dependency: when something is out of the workflow's reach, surface it and hand it off — don't pretend it was delivered.

### Architect convergence (Phase 5)
The `principal-architect` runs its mandatory convergence loop (repeated gap-finding rounds until a genuine dry round; min/max from `gates.architect`). Methodical depth over speed. Do not accept a verdict that reports non-convergence at the round cap — that's a NEEDS_REWORK signal.

## 3. Resume

"Continue the workflow" → read the last artifact in `{artifact_dir}/` and resume at the next phase. "Run the workflow from <phase>" → read that phase's input artifact and start there. Never redo a completed phase; never skip one whose artifact is missing.

## 4. Phase discipline (non-negotiable)

- Every change runs every phase. Depth scales with size; **presence of phases does not.** A one-line change still gets a thin discovery, contract, investigation, plan, and review.
- Do not edit production code before: `discovery.md` exists, `system-contract.md` exists and passed validation, `investigation.md` exists, `plan.md` exists, `architect-review.md` is APPROVED/APPROVED_WITH_NOTES. (Exceptions: explicit exploratory-only request, or the user overrides after one warning.)
- If the user says "skip the analysis," push back once (the protocol exists because skipping it produced hours of wasted rework when the blast radius wasn't understood first). If they insist, proceed and note the bypass.

## Output to the user
At each phase boundary, report: phase name, artifact path written, verdict, and the next phase. Keep the user in the loop — they approve the intake answers, the contract gate, and the ship step.
