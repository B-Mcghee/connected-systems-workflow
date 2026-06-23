---
description: Engineering workflow — connected-systems approach to features, fixes, and refactors
alwaysApply: true
---

# Engineering Workflow

Connected-systems pipeline for all codebase changes. Every change — feature, fix, refactor, integration — touches an entity that moves through the system. This pipeline ensures the entity is understood as a whole before any code is written.

## Core Protocol

Before any implementation, answer three questions:

**1. What is the thing?**
- What entity or concept is this work about?
- Who creates it? Who stores it? Who reads it? Who changes it? Who displays it?
- What path does it take through the system?
- What already exists that touches this thing?

**2. What should it look like when this work is done?**
- What should the user experience at each step?
- What should each layer (backend, store, cache, UI) know at each step?
- Who is the source of truth at each step?
- What can change it? What can't?
- What happens when something fails at each step?
- How does this interact with things that already exist?

**3. What's the gap between now and that?**
- What doesn't exist yet that needs to?
- What exists but behaves differently than #2 describes?
- Are these gaps independent, or do they share a root?
- Can the work be described as one coherent change, or is it a list of unrelated changes?
- **If a list — the analysis is incomplete. Go back to #1.**

These questions apply to ALL work, not just large changes. A "small sidebar fix" can require backend + frontend + store + navigation changes once the system is properly understood.

## Pipeline

```
1. discovery                ← includes pre-gathered research if external tech is involved
2. system-contract-analyst  ← evidence-backed entity lifecycle + behavioral contract
2g. system-contract gate    ← main session spot-checks self-validation table
2v. system-contract-validator ← stateless independent validation (zero context)
3. code-investigator        ← upstream verification + exact file:line change specs
4. implementation-planner   ← Enter Plan mode → spawn subagent → exit Plan mode
5. principal-architect      ← root-cause validation, gap analysis, failure modes
6. /test-driven-development ← RED-GREEN-REFACTOR
7. e2e-verification         ← `e2e-test-author` writes Playwright tests against contract rules
8. /finalize-pr             ← commit + push + ship-pr's gates + PR + QA notes + self-review + CI. ONE command that satisfies BOTH Phase 8 (ship) AND Phase 9 (self-review).
9. /self-review             ← the merge-ready GATE. PERFORMED INSIDE /finalize-pr (its Step 5) — do NOT invoke again in the normal path. Run standalone ONLY to re-review after fixing findings, or when a PR was shipped without /finalize-pr.
```

> This packaged workflow ENDS at Phase 9 (a merge-ready, self-reviewed, CI-checked PR). Durable knowledge-base documentation is operator/org-specific and is intentionally not part of this plugin.

## Agent Model

| Phase | Agent / Skill | Owns | Input | Output |
|-------|--------------|------|-------|--------|
| 1 | `discovery` | Scope, context, constraints, pre-gathered research | JIRA ticket OR conversation | `temp-<feature>/discovery.md` (+ `research.md` if external tech) |
| 2 | `system-contract-analyst` | Evidence-backed entity extraction, lifecycle trace, target behavior, divergence verification, coherence/atomicity gate | `discovery.md` + read-only codebase evidence | Proposed `system-contract.md` |
| 2 Gate | Main Claude session | Spot-check self-validation table, read executive summary | Proposed `system-contract.md` | Pass to validator OR blocked workflow |
| 2v | `system-contract-validator` | Stateless validation — zero context, reads only the artifact + codebase. Checks: executive summary standalone clarity, evidence completeness, spot-checks 2-3 file:line claims, contract rule testability, coherence logic, Phase 3 handoff specificity. | Proposed `system-contract.md` (no discovery, no conversation) | ACCEPT → write artifact / REVISE → return to analyst / REJECT → return to Phase 2 |
| 3 | `code-investigator` | Upstream verification (entity + lifecycle correct?), code paths, change specs | system-contract.md + discovery.md | `temp-<feature>/investigation.md` (includes upstream verification table) |
| 4 | `implementation-planner` (via Plan mode) | Lifecycle-organized, contract-traced plan with engineer routing. Main session enters Plan mode (`EnterPlanMode`), spawns `implementation-planner` subagent, receives plan, exits Plan mode (`ExitPlanMode`), writes artifact. | system-contract.md + investigation.md (+ research.md if present) | `temp-<feature>/plan.md` |
| 5 | `principal-architect` | Root-cause validation, gap analysis, failure modes | plan + system-contract.md | `temp-<feature>/architect-review.md` + plan updates |
| 6 | `/test-driven-development` | RED-GREEN-REFACTOR with contract rule tracing | plan + system-contract.md (Section 11) | Production code + tests + contract coverage report |
| 7 | `e2e-test-author` | Playwright E2E tests against contract rules and failure modes | system-contract.md (Sections 6, 7) + running app | Playwright tests + E2E contract coverage report |
| 8 | `/finalize-pr` | End-to-end shipping: commit + push + `/ship-pr`'s gates (build, requirements, artifacts, contract coverage) + PR creation + QA notes + self-review + CI watch | Committed-or-uncommitted code + contract coverage | Pushed branch + PR with QA release notes + coverage table + CI status |
| 9 | `/self-review` | Merge-readiness validation + contract audit. **Performed by `/finalize-pr` (its Step 5) in the normal path — NOT a second invocation after it.** Run standalone only to re-review after fixing findings, or for a PR shipped without `/finalize-pr`. | PR + system-contract.md | Review report with verdict |

`/finalize-pr` is the Phase 8 entry point — it is a superset of `/ship-pr` (which it invokes as its Step 3) plus the commit/push front-end and the CI-watch/evidence back-end. **It also performs Phase 9 self-review as its Step 5, so a single `/finalize-pr` run satisfies BOTH phases 8 and 9** — do not invoke `/self-review` again afterward unless it returned findings you then fixed (re-review the fix). Use `/finalize-pr` for the normal end-to-end ship. `/ship-pr` remains available standalone for the narrow case where the branch is already committed AND pushed AND you only want the gates + PR creation without push/CI (it too runs self-review as its own Step 8). Pass `--base <branch>` to `/finalize-pr` for a stacked PR (default base is `main`).

## Phase 2: System Analysis

This phase maps the entity's full lifecycle before anyone investigates code. It produces a `system-contract.md` that answers the Core Protocol questions.

### system-contract.md structure

The full 12-section template is at `templates/system-contract.md`. Key sections:

- **0. Verdict** — READY_FOR_INVESTIGATION / BLOCKED / SPLIT_REQUIRED / etc.
- **0a. Executive Summary** — standalone briefing (10-20 lines). Must be understandable without any other context.
- **1. Entity Contract** — primary entity, secondary entities, symptoms that are NOT entities
- **2. Lifecycle Contract** — every stage with file:line evidence, boundary handoffs, source-of-truth map
- **3. Target Behavior Contract** — what "done" looks like, what must preserve, what must change, what must not do
- **4. Divergence Contract** — current vs target with root-cause vs symptom classification
- **5. Coherence / Atomicity Contract** — pair dependency analysis, ATOMIC / SEQUENCED / INDEPENDENT
- **6. Contract Rules** — CR-XXX behavioral rules that flow through all downstream phases
- **7. Failure Modes** — what can go wrong, expected behavior on failure
- **8. Source-of-Truth Map** — current vs target source of truth per data/state
- **9. Phase 3 Handoff** — Must Verify, Must Locate, Must Not Assume, [UNVERIFIED] items
- **10. Planning Constraints** — must remain atomic, can be sequenced, should be split, must not do
- **11. Test Obligations** — which CR-XXX needs Unit / Integration / E2E / Manual
- **12. Open Questions** — blocking vs non-blocking, with owner

### Why this phase exists

Without it, the code-investigator traces code paths shaped by the symptoms, the planner produces a symptom-shaped plan, and the implementation is a list of independent patches. With it, the investigator traces code paths shaped by the lifecycle, the planner produces a lifecycle-shaped plan, and the implementation is one coherent change.

### Who does it

The `system-contract-analyst` subagent (defined at `~/.claude/agents/system-contract-analyst.md`). This is a read-only agent that produces a proposed system contract with mandatory evidence at every step. The main Claude session validates the quality gates before writing `temp-<feature>/system-contract.md`.

**Why a subagent, not "Claude directly":** The original approach left the process open to interpretation — Claude could produce a system contract from assumptions without reading code. The subagent enforces a mandatory 6-step evidence process (preconditions → entity extraction → lifecycle tracing → target behavior → divergence verification → coherence check) with quality gates at each step. Every claim must carry an evidence label (`[CODE]`, `[DISCOVERY]`, `[UNVERIFIED]`, etc.).

## Phase 2 Gate: System Contract Quality Validation

The main Claude Code session validates the proposed system contract before writing it. This is a 14-point checklist — not optional.

| # | Gate Check |
|---|-----------|
| 1 | Discovery exists — `discovery.md` exists before Phase 2 starts |
| 2 | Primary entity selected — entity is a noun/concept, not a symptom |
| 3 | Every entity claim labeled — uses evidence taxonomy (`[CODE]`, `[DISCOVERY]`, `[UNVERIFIED]`, etc.) |
| 4 | Every lifecycle stage has evidence — file:line, negative evidence, not applicable, or unverified |
| 5 | Every claimed lifecycle file was read — no claims from naming convention alone |
| 6 | Every boundary has a shape — input, output, transformation, validation, failure behavior |
| 7 | Source of truth is explicit — current and target source of truth documented |
| 8 | Every divergence has evidence — no unsupported "likely differs" |
| 9 | Root vs symptom is classified — with confidence level |
| 10 | Negative evidence is documented — files read and searches performed are listed |
| 11 | Coherence check has dependency analysis — not just "these are related" |
| 12 | Contract rules are testable — each rule has proof/test obligation |
| 13 | Unverified items are isolated — handed to Phase 3 code-investigator |
| 14 | Output verdict is explicit — proceed, block, split, research, or clarify |

**If the artifact passes:** Write `temp-<feature>/system-contract.md`. Proceed to Phase 3.
**If the artifact fails:** Return to system-contract-analyst with the missing gate items. Do not proceed.

## Phase 5: Architect Review

The principal-architect receives `system-contract.md` alongside the plan. The architect must:

- **Build a contract coverage table:** Map every CR-XXX from the system contract to plan steps. Any uncovered rule is a finding.
- **Root cause check:** Does this plan address the root causes from the system contract's divergence analysis, or is it patching individual symptoms?
- **Coherence check:** Are the plan steps organized by entity lifecycle, or by symptom/layer? If by symptom, push back.
- **Cross-stack coordination:** If the plan touches multiple layers, should they be implemented as one atomic change or are they genuinely independent?
- **Render a verdict:** `APPROVED`, `APPROVED_WITH_NOTES`, `NEEDS_REWORK`, or `BLOCKED`.

If the architect determines the plan is symptom-shaped rather than system-shaped, the plan goes back to Phase 4 with the system-contract as the reframing input.

## Phase 7: E2E Verification

After TDD (unit/integration tests), verify the entity's full lifecycle works end-to-end. The test type depends on what the change affects.

### E2E Scope Decision

| Change Type | E2E Approach | Agent | Example |
|-------------|-------------|-------|---------|
| **UI-affecting** — new page, changed component, altered user flow, new route that renders UI | **Playwright** against running app | `e2e-test-author` | New admin page, changed form behavior, new chat feature |
| **Backend-affecting UI** — new API route consumed by frontend, changed response shape that frontend renders | **Playwright** against running app | `e2e-test-author` | New `/v1/explain` field that appears in the chat UI |
| **API-only** — new/changed endpoint with no UI consumer, internal service, batch job | **API E2E** with httpx/pytest against running API | `test-author` (pytest section) | New internal endpoint, changed auth logic, background worker |
| **Infrastructure-only** — Docker, Terraform, CI config | **Tooling validation** (`docker compose config`, `terraform validate`) | None (manual or scripted) | Docker compose changes, CI pipeline updates |

### Decision rule

Ask: **"Does this change affect what a user sees or interacts with in a browser?"**

- **Yes** → Playwright (`e2e-test-author`). Tests contract rules from Section 6 + failure modes from Section 7.
- **No, but it changes an API that a UI consumes** → Playwright. The API change is invisible to the user only until it breaks the UI.
- **No, purely backend/API with no UI consumer** → API E2E. Write pytest tests that hit the running API endpoint with httpx, verify response shape and behavior against contract rules.
- **No, infrastructure only** → Tooling validation. No E2E tests needed.

### API E2E Tests (backend-only changes)

When Playwright doesn't apply, API E2E tests verify the contract against the running service:

```python
@pytest.mark.asyncio
async def test_CR_001_explain_endpoint_returns_narrative():
    """CR-001: /v1/explain returns narrative for valid tax IDs (API E2E)."""
    async with httpx.AsyncClient(base_url="http://localhost:8031") as client:
        response = await client.post("/v1/explain", json={"taxIds": ["00-000-0000-FICA-000"]})
        assert response.status_code == 200
        result = response.json()
        assert "results" in result
        assert len(result["results"]) > 0
        assert "$" in result["results"][0]["response"]
```

These run against the actual running API (started via `docker compose up`), not mocked services. They verify the same contract rules as Playwright tests, just without a browser.

### Common rules (both Playwright and API E2E)

- Tests are written against the contract rules (Section 6), not the implementation
- Each contract rule with E2E in its test obligation (Section 11) becomes at least one test
- Failure modes (Section 7) are also tested — verify expected behavior on failure
- Failures in E2E that unit tests didn't catch indicate the system was tested in pieces but not as a whole

## Role Responsibilities

Each workflow agent answers specific questions. This prevents scope creep and overlap.

| Agent | Phase | Questions It Answers |
|-------|-------|---------------------|
| `discovery` | 1 | What is the scope? What are the requirements? What context exists? |
| `system-contract-analyst` | 2 | What entity lifecycle exists? What behavior diverges from target? What contract must hold? |
| `code-investigator` | 3 | Is the entity and lifecycle from Phase 2 correct? What exact files need to change? What patterns to follow? What tests exist/are missing? |
| `implementation-planner` | 4 | What sequence of changes satisfies the contract? Which engineer owns it? What's the test plan? |
| `principal-architect` | 5 | Does the plan satisfy the contract? Are root causes addressed? Is it lifecycle-shaped? |
| `/test-driven-development` | 6 | Do failing tests exist for each contract rule (RED)? Does implementation make them pass (GREEN)? |
| `e2e-test-author` | 7 | Does the contract hold in the running application? Do failure modes behave as expected? |
| `/finalize-pr` | 8 (+9) | Is it committed, pushed, gated (build/requirements/artifacts/contract), PR'd, QA-noted, self-reviewed, and CI-green? (wraps `/ship-pr`; runs the Phase-9 self-review as its Step 5) |
| `/self-review` | 9 | Does the PR diff satisfy every contract rule? Is it merge-ready? — answered inside Phase 8 by `/finalize-pr`; standalone only to re-review fixes or a PR shipped without finalize-pr |

## Engineer Routing

Connected cross-stack changes stay with one engineer. The planner decides routing, not the tech-stack-advisor.

| Situation | Routing |
|-----------|---------|
| Change is contained to one stack | Route by technology (see table below) |
| Change touches multiple layers but they're part of one entity lifecycle | **One engineer owns the full change.** Pick by the dominant stack. |
| Genuinely independent changes across stacks | Route each independently by technology |

| Technology | Route to |
|-----------|----------|
| Python (FastAPI, Bedrock, backend) | **principal-python-engineer** |
| React / TypeScript (frontend) | **principal-react-engineer** |
| Java (JVM, Spring) | **principal-java-engineer** |
| General / cross-stack / infra | **senior-engineer** |

### Planning (Phase 4)

All implementation work uses `implementation-planner`. The main session follows this sequence:

1. **Enter Plan mode** — invoke `EnterPlanMode` to signal planning phase
2. **Spawn `implementation-planner` subagent** — pass system-contract.md + investigation.md (+ research.md if present) as context
3. **Receive the proposed plan** from the subagent
4. **Exit Plan mode** — invoke `ExitPlanMode`
5. **Write `temp-<feature>/plan.md`** — persist the plan artifact

This ensures Plan mode is registered in usage tracking while the custom `implementation-planner` agent does the actual work with its mandatory inputs, contract tracing, and lifecycle organization.

The `integration-planner` and `technical-research-scout` agents remain available for standalone use (e.g., researching a new SDK outside the workflow), but they are not part of the main pipeline. Research should be gathered during or before discovery, not as a separate workflow phase.

## Intent Recognition

### "Start the workflow for [X]"
1. Create `temp-<feature>/` directory.
2. Begin Phase 1 (discovery). Accept Jira ticket AND/OR conversational context. Ask: "Any additional context to add, or can I begin?"
3. Proceed through pipeline.

### "Run the workflow from [phase]"
1. Read last artifact in `temp-<feature>/`.
2. Resume from the specified phase.

### "Continue the workflow"
1. Read last artifact in `temp-<feature>/`.
2. Resume from the next phase after the last completed artifact.

## Discovery Sources

Discovery accepts Jira AND/OR conversational context. Both feed the same output format.

| Source | How |
|--------|-----|
| **JIRA ticket** | `discovery` agent fetches ticket tree, AC, comments, attachments, does codebase recon |
| **Conversational** | Engineer provides context directly: problem description, theories, reproduction steps, constraints, domain knowledge |
| **Both** | Jira provides formal record + history. Conversation provides user's intent + context not captured in ticket. Strongest input. |

After gathering context, discovery asks: **"Any additional context to add, or can I begin?"**

All discovery outputs include a **System Contract Analyst Handoff** section: entity identification, candidate lifecycle, secondary entities, target behavior, known divergences, unknowns for Phase 2, and scope assessment.

## Artifact Convention

```
temp-<feature>/
  discovery.md           — Phase 1 (includes research.md if external tech)
  research.md            — Pre-gathered during discovery (optional, not a pipeline phase)
  system-contract.md     — Phase 2 (written by main session after quality gate)
  investigation.md       — Phase 3
  plan.md                — Phase 4 (updated by Phase 5 architect review)
  architect-review.md    — Phase 5
```

Working artifacts. Not committed to main. Persist across sessions.

## Sequences

Every sequence includes all phases. No phase may be skipped. All phases are mandatory. The only variation is artifact depth — not artifact presence.

### Standard (all work)
1. Discovery → 2. system-contract-analyst → 2g. quality gate → 2v. system-contract-validator → 3. code-investigator → 4. implementation-planner → 5. architect review → 6. TDD → 7. e2e verification → 8+9. /finalize-pr (commit→push→ship-pr gates→PR→QA→**self-review**→CI — this ONE command IS both Phase 8 ship and Phase 9 self-review).

Phases 8 and 9 are a single invocation: `/finalize-pr` runs the self-review (Phase 9) internally as its Step 5. Do not run `/self-review` a second time after `/finalize-pr` unless it returned findings you then fixed (re-review the fix) — that loop is the only time the standalone Phase 9 fires.

If external tech is involved, gather research during or before discovery (using `technical-research-scout`). The research artifact (`research.md`) is included in the discovery context and consumed by the implementation-planner alongside the system contract and investigation.

### There is no lightweight workflow.

A one-line change can take down an entire system. A "quick fix" is a scope assessment made before understanding the blast radius — and blast radius is what the workflow exists to discover. The workflow phases scale naturally: a simple change produces a short discovery, a thin system contract, a brief investigation, a 1-step plan, and a quick architect review. But every phase runs and every gate checks. The depth scales with the work. The presence of phases does not.

### Resuming Mid-Pipeline
1. Read last artifact in `temp-<feature>/`. Continue from the next phase.

## TDD Enforcement

Every plan step that produces or modifies code MUST go through RED-GREEN-REFACTOR. No exceptions.

### What "RED" means
- Tests define the **full contract** — not just "did X get called" but "does the system behave correctly under all conditions."
- Every edge case in the plan step's description becomes a test: error paths, guard clauses, ordering constraints, type coercion, default values, graceful degradation.
- "Config-only" and "simple wiring" steps still need tests. Settings have type coercion. Lifespan hooks have ordering and error resilience. If it can break, it gets a test.

### What is NOT acceptable
- Writing 3 verification tests when the contract has 10+ behaviors.
- Skipping RED because "it's just config" or "it's just wiring."
- Writing tests after implementation (that's confirmation bias, not TDD).

### Infrastructure-only steps (no code)
Docker-compose files, Terraform modules, CI configs — these are validated by tooling (`docker compose config`, `terraform validate`), not unit tests. TDD does not apply.

## Rules

### No phase may be skipped

Every phase in the pipeline is mandatory. The only variation is the **depth** of the artifact (lightweight for quick fixes, thorough for large changes), never the **presence** of the phase. If a phase feels unnecessary, that's a signal to make it lightweight — not to skip it.

**Phase gate enforcement:** Each phase requires its artifact to exist before the next phase begins. No artifact = phase was skipped = stop and go back.

| Phase | Required Artifact | Gate Check |
|-------|------------------|------------|
| 1. Discovery | `discovery.md` | Exists in `temp-<feature>/`. Includes System Contract Analyst Handoff (entity, lifecycle hypothesis, scope). |
| 2. System contract | `system-contract.md` | Exists with required sections. Every claim has evidence label. Verdict is explicit. Self-validation table shows all PASS. |
| 2g. Quality gate | Self-validation table | Main session reads executive summary and spot-checks the self-validation table. FAIL → return to analyst. |
| 2v. Stateless validation | Validation report | `system-contract-validator` returns ACCEPT. REVISE → return to analyst with findings. REJECT → return to Phase 2. |
| 3. Investigation | `investigation.md` | Exists. Upstream verification table confirms entity and lifecycle are correct. If DIVERGENT → return to Phase 2. |
| 4. Plan | `plan.md` | Exists. Every contract rule (CR-XXX) mapped to a plan step. Steps organized by lifecycle. |
| 5. Architect review | `architect-review.md` | Exists. Verdict is `APPROVED` or `APPROVED_WITH_NOTES`. If `NEEDS_REWORK` → return to Phase 4. If `BLOCKED` → return to Phase 2 or discovery. |
| 6. TDD | Code + tests + build evidence | RED phase evidence (test output showing failures). GREEN phase evidence (all tests pass + full build). REFACTOR evidence (full build passes again). |
| 7. E2E verification | Playwright or API E2E tests | Tests pass against running app. Contract rules with E2E obligation are covered. |
| 8+9. Finalize + Self-review (`/finalize-pr`) | PR created + pushed + self-review verdict | ONE invocation covers both phases. Branch pushed. PR URL exists. Build passes. Requirements doc exists. Contract coverage complete. QA notes posted. **Self-review verdict rendered (finalize Step 5 — this IS Phase 9, not a second run).** CI status reported. |
| 9. Self-review (standalone fallback) | Review report | Satisfied inside Phase 8 by `/finalize-pr`. Invoke `/self-review` directly ONLY to (a) re-review after fixing findings finalize surfaced, or (b) review a PR shipped without `/finalize-pr`. |

**What happens when a phase is skipped:** If any artifact is missing when the next phase attempts to start, stop immediately. Do not proceed. Do not "do the investigation inline." Go back and produce the artifact. The artifact is the proof that the thinking happened.

### Additional rules

- **Every change starts with the Core Protocol.** Three questions, answered before any code. No exceptions.
- **System-contract.md is the planner's primary input.** The plan is organized by entity lifecycle, not by symptom. Every plan step traces to a contract rule.
- **The architect validates root cause, not just implementation.** If the plan is a list of independent patches, it goes back to Phase 4.
- **Connected cross-stack changes stay together.** Don't split a lifecycle change across engineers by technology.
- **E2e tests verify the contract, not the implementation.** Playwright tests are written against the behavioral contract.
- **Research happens before or during discovery, not as a separate phase.** Use `technical-research-scout` when external tech is involved, but include the output in discovery context. The main pipeline does not have a dedicated research phase.
- **Artifacts are resumable.** Next session reads last artifact, continues from that phase.
- **Conversational discovery is valid.** Not every piece of work has a JIRA ticket.
