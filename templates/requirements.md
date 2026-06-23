# Requirements: <feature-area>

> Canonical requirements template. The `/ship-pr` requirements gate (Step 3) checks
> for a doc at `docs/<area>/*requirements*.md` for each touched feature area. Work
> traces to the requirement IDs below; the system contract's Contract Rules (CR-XXX)
> and the architect review reference these IDs.

## Metadata

| Field | Value |
|---|---|
| Feature Area | <area> |
| Status | Draft / In Review / Active / Superseded |
| Owner | |
| Source | <Jira ticket / conversation / incident / initiative> |
| Last Updated | YYYY-MM-DD |

## Context

<2-4 sentences: what this area is, why this work exists, who it serves. Ground in evidence — do not invent business context.>

## Functional Requirements

| ID | Requirement | Priority | Acceptance Criteria | Status |
|----|-------------|----------|---------------------|--------|
| FR-1 | <what the system must do> | Must / Should / Could | <observable, testable condition> | Active |
| FR-2 | | | | |

## Non-Functional Requirements

| ID | Category | Requirement | Target / Threshold | Status |
|----|----------|-------------|--------------------|--------|
| NFR-1 | Performance / Security / Observability / Accessibility / Reliability | <constraint> | <measurable target, e.g. "P95 < 200ms @ 1000 RPS"> | Active |

## Out of Scope

- <explicitly excluded behavior, to prevent scope creep>

## Open Questions

| Question | Why It Matters | Blocking? | Owner |
|----------|----------------|-----------|-------|

## Traceability

- System contract: `temp-<feature>/system-contract.md` (Contract Rules CR-XXX trace to FR/NFR IDs above)
- Plan: `temp-<feature>/plan.md`
- Tests: each Active requirement has at least one test referencing its ID
