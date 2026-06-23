---
description: "Create a PR with full workflow verification: build, requirements, contract coverage, QA notes, and self-review"
argument-hint: "[base-branch]"
---

# Ship PR

Automates the full PR creation pipeline with mandatory verification gates. Validates the build passes, requirements docs exist, workflow artifacts are complete, contract rules are covered, then creates the PR, generates QA release notes, and runs self-review.

**Base branch (optional):** "$ARGUMENTS" (defaults to `main`)

## Responsibility Boundary

**Ship-pr owns:** Pre-flight validation, build verification, workflow artifact verification, requirements gate, contract coverage audit, PR creation.

**Ship-pr delegates to:** `/generate-qa-release-notes` for QA notes, `self-review` agent for merge-readiness validation.

**Ship-pr does NOT own:** Deciding if the code is correct (TDD + architect own that), deciding if it's merge-ready (self-review owns that), writing requirements docs (the engineer owns that from Phase 1).

## Workflow

Execute these steps **sequentially**. Each step depends on the previous one succeeding. If any step fails, stop and report the error.

### Step 0: Build verification (HARD GATE)

Before anything else, verify the code compiles and tests pass. Do not ship broken code.

**Read the build/test/lint commands from `~/.claude/connected-systems-workflow/workflow-config.yaml` → `repo.stacks[]` — do NOT hardcode them.** For each configured stack:
1. Determine if the stack is touched: any changed file (`git diff --name-only origin/<base>...HEAD`) matches one of that stack's `path_globs`.
2. For each touched stack, run its configured `build`, `test`, and `lint` commands (skip a command if the stack leaves it empty).
3. Run only touched stacks — an untouched stack's commands are skipped.

```
EXPECTED (per touched stack): build compiles, tests pass, linter passes
```

Example — if `repo.stacks` defines a `backend` stack with `path_globs: ["backend/**"]` and `test: "cd backend && python -m pytest --tb=short -q"`, and a `backend/` file changed, run that test command. The exact commands come from config so this gate works on any repo/stack, not just a Python+React monorepo.

If ANY check fails: **STOP. Do not create the PR.**

```
BLOCKED: Build verification failed.

<exact error output>

Fix the build/test/lint failure and re-run /ship-pr.
```

### Step 1: Pre-flight checks

1. **Uncommitted changes** — Run `git status`. If there are uncommitted changes, **stop** and ask the user to commit first.
2. **Commits exist** — Run `git log --oneline origin/main..HEAD`. If no commits, **stop** and inform the user.
3. **Branch naming** — If `identity.branch.enforce` is true, verify the current branch matches `identity.branch.pattern` (from `~/.claude/connected-systems-workflow/workflow-config.yaml`, e.g. `{author}/{feature}`). If it doesn't match, **stop** and ask the user to rename. If `enforce` is false, **warn only** and continue. Do NOT hardcode a `brandon/STEAI-XXX` pattern.
4. **Remote tracking** — Check `git rev-parse --abbrev-ref --symbolic-full-name @{u}`. If not tracking a remote, push with `git push -u origin HEAD`.
5. **Remote sync** — If the remote is ahead or behind, inform the user.

### Step 2: Extract tracker context

*Skip if `tracker.enabled` is false — use the freeform feature id from the branch/args and proceed without a ticket title.*

1. Extract the feature/ticket id from the branch name per `identity.branch.pattern` (e.g. a `{feature}` token).
2. Fetch the ticket summary using the configured tracker tool (`tracker.mcp_namespace` + get-issue) to get the title and description.
3. If the ticket cannot be fetched, warn but continue — use the id without the title.

### Step 3: Requirements doc check (GATE — only if `gates.ship.requirements_gate` is true)

*If `gates.ship.requirements_gate` is false (the default for projects without a docs/<area> requirements convention), SKIP this step entirely.*

1. Load the feature-area → folder mapping from `repo.feature_areas` (config). If empty, skip the gate.
2. Identify which feature areas are touched by matching changed files against `repo.feature_areas` path globs.
3. For each touched feature area, check if a requirements doc exists at `docs/<area>/*requirements*.md`.
4. If a requirements doc is missing for ANY touched area: **STOP. Do not create the PR.**

```
BLOCKED: No requirements document found for <area>.

The project lifecycle requires all work to start from requirements.
A requirements doc must exist before this PR can ship.

Next step: Create a requirements doc at docs/<area>/<area>-requirements.md
using the template at ~/.claude/connected-systems-workflow/templates/requirements.md, then re-run /ship-pr.
```

This gate cannot be skipped or overridden. No requirements doc = no PR.

### Step 4: Workflow artifact verification (HARD GATE)

Check that the workflow phases were completed. Look for a `temp-<feature>/` directory (derived from the branch name or Jira ticket).

If `temp-<feature>/` exists, verify:

| Artifact | Required? | Check |
|----------|-----------|-------|
| `discovery.md` | Yes | Exists |
| `system-contract.md` | Yes | Exists, verdict is `READY_FOR_INVESTIGATION` |
| `investigation.md` | Yes | Exists |
| `plan.md` | Yes | Exists |
| `architect-review.md` | Yes | Exists, verdict is `APPROVED` or `APPROVED_WITH_NOTES` |

If `architect-review.md` exists but verdict is `NEEDS_REWORK` or `BLOCKED`: **STOP.**

```
BLOCKED: Architect review verdict is <verdict>.

The architect review must be APPROVED before shipping.
Address the architect's findings, update the plan, and re-run the review.
```

If `temp-<feature>/` does not exist: **warn** — "No workflow artifacts found. This PR was not created through the standard workflow. Proceeding without artifact verification." This covers hotfixes and work done before the workflow was adopted.

### Step 5: Contract coverage check (HARD GATE when contract exists)

If `temp-<feature>/system-contract.md` exists:

1. Read Section 6 (Contract Rules) — extract all CR-XXX rules.
2. Read Section 11 (Test Obligations) — extract the test type for each rule.
3. Verify each contract rule has test coverage by searching for `CR_XXX` or `cr_xxx` in test files.
4. Build a contract coverage summary:

```markdown
| Contract Rule | Unit Test | Integration | E2E | Status |
|---------------|-----------|-------------|-----|--------|
| CR-001 | PASS | — | PASS | COVERED |
| CR-002 | PASS | PASS | — | COVERED |
| CR-003 | — | — | — | **GAP** |
```

5. If any contract rule has Status = GAP: **STOP. Do not create the PR.**

```
BLOCKED: Contract rule CR-XXX has no test coverage.

Every contract rule must have at least one test before shipping.
Write tests for the uncovered rules and re-run /ship-pr.
```

6. Include the coverage summary in the PR body.

### Step 6: Create the Pull Request

1. Analyze all commits on the branch using `git log` and `git diff origin/main...HEAD`.
2. Draft the PR title using `vcs.pr_title_pattern` (config, default `{feature}: {summary}`, under 70 chars).
3. Draft the PR body using this template (omit the tracker link block if `tracker.enabled` is false):

```markdown
## Tracker

[<feature>: <ticket title>](https://<tracker.host>/browse/<feature>)

## Summary

<2-4 bullet points describing what changed and why>

## Changes

| File | Change |
|------|--------|
| <file path> | <brief description of change> |

## Requirements

<Link to requirements doc(s) for each touched feature area>

## Workflow Artifacts

| Artifact | Status |
|----------|--------|
| Discovery | <found / not found> |
| System Contract | <verdict or N/A> |
| Architect Review | <verdict or N/A> |

## Contract Coverage (if system contract exists)

| Contract Rule | Description | Test Coverage | Status |
|---------------|-------------|---------------|--------|
| CR-001 | <rule> | test_cr001_... | COVERED |

## Build Verification

- Backend tests: PASS (<N> passed)
- Backend lint: PASS
- Frontend build: PASS
- Frontend tests: PASS (<N> passed)
- Frontend lint: PASS
```

4. Create the PR using `gh pr create`. Capture the PR URL from the output.
5. If PR creation fails, **stop** and report the error.

### Step 7: Generate QA Release Notes

Run the `/generate-qa-release-notes` skill to produce Jira-ready QA release notes and Given/When/Then acceptance criteria.

If `temp-<feature>/system-contract.md` exists, pass it as context so QA notes trace to contract rules.

### Step 8: Self-Review (MANDATORY)

Run the `self-review` agent against the PR. This is Phase 9 of the workflow — it is not optional.

1. Invoke `self-review` with the PR URL.
2. If self-review verdict is `NOT_MERGE_READY`: report the findings to the user. The PR exists but should not be merged until findings are addressed.
3. If self-review verdict is `MERGE_READY`: report to the user that the PR is ready for human review.

### Output

When all steps complete, present:
1. The PR URL
2. The Jira ticket reference
3. Build verification: PASS (with test counts)
4. Requirements doc status: linked for each area
5. Workflow artifacts: status of each
6. Contract coverage: table (if contract exists)
7. QA release notes: posted to Jira
8. Self-review verdict: MERGE_READY / NOT_MERGE_READY

## Error Handling

| Condition | Action |
|-----------|--------|
| Build fails (tests, compile, lint) | **STOP** — fix before re-running |
| Uncommitted changes | **STOP** — commit first |
| No commits on branch | **STOP** — nothing to ship |
| Branch name doesn't match pattern | **STOP** — rename branch |
| `gh` not authenticated | **STOP** — run `gh auth login` |
| Jira fetch fails | Warn, continue with ticket number only |
| Requirements doc missing | **STOP** — create requirements doc, re-run |
| Architect review not APPROVED | **STOP** — address findings, re-run review |
| Contract rule has no test coverage | **STOP** — write tests, re-run |
| PR creation fails | **STOP** — show error |
| QA notes fail | Warn — PR is still created |
| Self-review fails to run | Warn — PR exists, remind user to run manually |
