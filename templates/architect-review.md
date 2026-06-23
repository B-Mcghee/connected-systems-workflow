# Architect Review (Phase 5): <feature-or-change-name>

> Canonical template for Phase 5 of the connected-systems integration workflow.
> Produced by the `principal-architect` agent via the mandatory convergence loop,
> written to `temp-<feature>/architect-review.md`. The architect ALSO edits
> `plan.md` to fold in must-fix/should-fix gaps. Convergence rounds: min/max from
> `workflow-config.yaml` → `gates.architect`.

> Reviewer: principal-architect. Inputs read in full: plan.md, system-contract.md
> (CR-XXX), investigation.md (+ research.md if present). Live code re-verified.
> Audience calibration: [who implements this — calibrate findings to their fluency].

---

## VERDICT: <APPROVED | APPROVED_WITH_NOTES | NEEDS_REWORK | BLOCKED>

[2–4 sentences: overall assessment, the load-bearing question of this review, and
whether the plan is system-shaped (lifecycle) vs symptom-shaped.]

**Why this verdict and not higher/lower:** [what separates it from the adjacent verdict]

**Convergence:** N rounds. [What productive rounds surfaced; confirm the final round
was a genuine deep dry pass that stress-tested prior rounds' mitigations, not a re-skim.
If the round cap was hit while still finding gaps, say so — that is a NEEDS_REWORK signal.]

---

## What the plan gets RIGHT
[Lead with strengths. Specific, with file:line / step references. Calibrates credibility
for the gaps that follow, and protects load-bearing correct decisions from being "fixed".]

1.
2.

---

## Contract Coverage (prerequisite check)

| CR | Plan step(s) | Covered? | Note |
|---|---|---|---|
| CR-001 | Step N | YES/NO | |

**Root-cause check:** [Does the plan address the contract's divergence root causes, or patch symptoms?]
**Coherence/lifecycle-shape check:** [Steps organized by entity lifecycle, or by symptom/layer? If by symptom → back to Phase 4.]

---

## Gaps (each: what's wrong / why it matters / concrete fix)

### MUST-FIX (correctness / security / operability blockers)

#### G1 — [Title]
**Affected:** [step / CR / component]
**What's wrong:** [specific, evidence-backed — cite file:line where verified]
**Why it matters:** [concrete failure scenario, not abstract warning]
**Concrete fix:** [actionable enough that the implementer can apply it directly]

### SHOULD-FIX (reduces risk / churn)

#### G2 — [Title]
[Same structure, briefer]

### MINOR (polish / note)

#### G3 — [Title]
[One-line note + fix]

---

## Failure-mode / primary-constraint checklist
[If the change has a load-bearing constraint — coexistence, backward-compat, an SLA,
a data-integrity guarantee — enumerate the ways it could be violated and whether the
plan covers each.]

| Failure mode | Plan coverage | Verdict |
|---|---|---|

---

## Assumptions requiring validation
- [Assumption]: [why it's risky] → [how to validate, and what it gates]

## Effort realism
[Honest read on the largest/riskiest steps; flag any step that should be sub-sequenced.]

## Recommended action
[Fold G-fixes into the named plan steps (which are must-fix vs additive). State whether
this returns to Phase 4, or proceeds to Phase 6 (TDD) after notes are applied.]

**Verdict: <...>. Convergence: N rounds, dry round reached: yes/no.**
