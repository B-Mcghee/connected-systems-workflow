# System Contract: <feature-or-change-name>

> Canonical template for Phase 2 of the connected-systems integration workflow.
> Produced by the `system-contract-analyst` agent, validated at the Phase 2 gate
> + by `system-contract-validator`, then written to `temp-<feature>/system-contract.md`
> by the main session. Every claim must carry an evidence label from the taxonomy
> (`[DISCOVERY] [CODE] [TEST] [RUNTIME] [NEGATIVE] [UNVERIFIED] [CONFLICT] [OPEN] [NOT APPLICABLE]`).

## 0. Verdict

| Field | Value |
|---|---|
| Status | READY_FOR_INVESTIGATION / BLOCKED / SPLIT_REQUIRED / RETURN_TO_ENTITY_EXTRACTION |
| Primary Entity | |
| Scope Level | single-layer / cross-layer / cross-system |
| Confidence | high / medium / low |
| Proceed to Phase 3? | yes / no |
| Reason | |

## 0a. Executive Summary (≤15 lines)

- Entity: <one sentence>
- Lifecycle: <one sentence per layer touched>
- Root cause: <one sentence>
- Contract in plain language: <2-3 sentences>
- What Phase 3 must verify: <bullet list>

## 1. Entity Contract
<Step 1 output: Entity Selection Rationale; Entity Table (Entity / Type / Creates / Stores / Reads / Changes / Validates / Displays / Source of Truth / Evidence); Symptoms That Are Not Entities; Unverified Entity Claims>

## 2. Lifecycle Contract
<Step 2 output: Lifecycle Node Table (Stage / Layer / File:Line / What Happens / Input Shape / Output Shape / Source of Truth / Failure Behavior / Status); Boundary Handoffs; Source-of-Truth Map; Negative Evidence; Unverified Lifecycle Items>

## 3. Target Behavior Contract
<Step 3 output: Target Behavior Matrix; Must Preserve; Must Change; Must Not Do; Non-Functional Requirements>

## 4. Divergence Contract
<Step 4 output: Divergence Table (ID / Lifecycle Stage / Current / Target / Evidence / Classification / Confidence / Downstream Effects / Contract Rule); Root Cause Map; Symptom Dependency Map; Divergence Test Obligations>

## 5. Coherence / Atomicity Contract
<Step 5 output: Implied Changes; Pair/Group Dependency Analysis; Atomicity Decision; Coherence Verdict; Split Recommendation if applicable>

## 6. Contract Rules

| Rule ID | Rule | Applies To | Source | Test Obligation |
|---------|------|------------|--------|-----------------|
| CR-001 | | | | |

## 7. Failure Modes

| Failure Mode | Trigger | Expected Behavior | Responsible Layer | Test Required |
|--------------|---------|-------------------|-------------------|---------------|

## 8. Source-of-Truth Map

| Data / State | Current Source of Truth | Target Source of Truth | Change Required |
|--------------|-------------------------|------------------------|-----------------|

## 9. Phase 3 Handoff to Code Investigator

### Must Verify
-

### Must Locate
-

### Must Not Assume
-

### [UNVERIFIED] Items
-

### [CONFLICT] Items
-

### Suggested Search Targets
-

## 10. Planning Constraints

### Must remain atomic
-

### Can be sequenced
-

### Should be split
-

### Must not do
-

## 11. Test Obligations

| Contract Rule | Unit | Integration | E2E | Manual |
|---------------|------|-------------|-----|--------|

## 12. Open Questions

| Question | Why It Matters | Blocking? | Owner |
|----------|----------------|-----------|-------|

---

## Self-Validation

| # | Gate Check | Status | Evidence |
|---|-----------|--------|----------|
| 1 | Discovery exists | PASS/FAIL | <path or "missing"> |
| 2 | Primary entity selected (noun, not symptom) | PASS/FAIL | <entity name> |
| 3 | Every entity claim labeled | PASS/FAIL | <count of labeled vs unlabeled> |
| 4 | Every lifecycle stage has evidence | PASS/FAIL | <count with evidence vs without> |
| 5 | Every claimed file was read | PASS/FAIL | <count of files read> |
| 6 | Every boundary has a shape | PASS/FAIL | <count documented vs missing> |
| 7 | Source of truth is explicit | PASS/FAIL | <stages with SoT vs without> |
| 8 | Every divergence has evidence | PASS/FAIL | <count with evidence vs without> |
| 9 | Root vs symptom classified | PASS/FAIL | <count classified vs unclassified> |
| 10 | Negative evidence documented | PASS/FAIL | <count with file/search evidence> |
| 11 | Coherence has dependency analysis | PASS/FAIL | <pair analysis present?> |
| 12 | Contract rules are testable | PASS/FAIL | <count with test obligation vs without> |
| 13 | Unverified items isolated | PASS/FAIL | <count in Phase 3 handoff> |
| 14 | Verdict is explicit | PASS/FAIL | <verdict value> |
