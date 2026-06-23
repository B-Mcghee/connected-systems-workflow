# Implementation Plan: <feature-or-change-name>

> Canonical template for Phase 4 of the connected-systems integration workflow.
> Produced by the `implementation-planner` agent, refined by `principal-architect`
> (Phase 5), written to `temp-<feature>/plan.md`. Organized by entity lifecycle
> (not by symptom or layer); every step traces to a contract rule (CR-XXX) from
> `system-contract.md`. Engineer routing follows `workflow-config.yaml` → `routing`.

## Context

### System Contract Reference
[Primary entity, verdict, scope level — from system-contract.md]

### Investigation Reference
[Key change specs, patterns identified — from investigation.md]

### Research Reference (if applicable)
[research.md if consumed, or "N/A — no external research"]

### Engineer Assignment
[Who implements this and why — reference the routing table. Connected cross-stack
lifecycle changes stay with ONE engineer (dominant stack). Infra steps route to the
terraform-agent and are validated by tooling, not unit tests.]

| Delivery group | Dominant stack | Route to |
|---|---|---|
| | | |

## Contract Rule Coverage

| Contract Rule | Plan Step(s) | How It's Satisfied |
|---------------|-------------|-------------------|
| CR-001 | Step N | [brief description] |

> Every CR from the contract must appear here. An uncovered rule is a planning gap.

## Codebase Analysis

### Existing Patterns
[How the codebase handles similar concerns — specific examples with file:line]

### Integration Surface
[The specific files and functions that will be touched, with rationale]

## Implementation Steps

> Steps follow the entity lifecycle, not technology layers. Each step leaves the
> system in a working state. Config/deps precede the code that uses them.

### Prerequisites
[Anything that must be true before starting]

### Step 1: [Title — organized by lifecycle stage, not by symptom]
**Lifecycle stage:** [which stage from the system contract]
**Contract rules satisfied:** [CR-XXX]
**Teaching note (if audience is non-expert in this stack):** [one line explaining the concept the first time it appears]

**Files touched:**
- `path/to/file` — [what changes and why]

**Changes:** [specific, unambiguous, references existing patterns — not code]

**Follows pattern from:** [existing file:line]

**TDD obligation / Verification:** [the RED test(s) for this step's CR; for infra steps: terraform validate/plan/OPA — never apply]

**Done when:** [a concrete, self-checkable gate the implementer runs before advancing]

**Dependencies:** [prior steps] **Rollback:** [how to undo this step]

### Step 2: [Title]
**Depends on:** Step 1
[Same structure]

### Step N: [Continue until all contract rules are satisfied]

## Configuration Reference

### Environment Variables
| Variable | Required | Default | Description | Target |
|----------|----------|---------|-------------|--------|

### Files Modified (Summary)
| File | Change Type | Description |
|------|------------|-------------|

## Stays / Wraps / New / Replaced / MUST-NOT-DELETE
[For refactors/conversions where existing behavior must be preserved. Bind the
"must not delete" list from the contract's Planning Constraints.]

| Disposition | Artifact | Rule |
|---|---|---|

## Test Plan

| Contract Rule | Test Type | What to Test | Where |
|---------------|-----------|-------------|-------|
| CR-001 | Unit / Integration / E2E / Tooling | | |

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|

## Out of Scope
[Deliberately excluded — reference the contract's "Must Not Do" section]

## Open Questions
[Anything requiring engineer/human input before implementation, with what it gates and whether it blocks]

| # | Question | Gates | Blocking? |
|---|----------|-------|-----------|
