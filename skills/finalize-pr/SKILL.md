---
name: finalize-pr
description: "End-to-end PR finalization: commit, push, ship-pr (gates), QA release notes, self-review, and CI check — all in one command. Takes a completed implementation to a merge-ready, self-reviewed, CI-checked PR. Replaces the manual shipping sequence."
argument-hint: "[ticket-id] [--base branch] [--amend]"
user_invocable: true
---

# Finalize PR

One command to take a completed implementation from uncommitted changes to a merge-ready PR.

## Arguments

Parse from `$ARGUMENTS`:

- `/finalize-pr` — Use defaults (base: `vcs.default_base_branch`, auto-detect ticket if `tracker.enabled`)
- `/finalize-pr <ticket-id>` — Explicit ticket id
- `/finalize-pr --base develop` — Custom base branch
- `/finalize-pr --amend` — Amend the last commit instead of creating a new one

ARGUMENTS: $ARGUMENTS

---

## Pre-Flight: Parse Intent

Before starting, parse the arguments:

1. **Ticket id**: if `tracker.enabled`, extract the feature/ticket id from arguments, branch name, or recent commit messages (in that order). If tracker is off, use the freeform feature id.
2. **Base branch**: `--base <branch>` or default to `vcs.default_base_branch`.
3. **Amend**: `--amend` flag present? Default: new commit.

---

## Step 1: Stage and Commit

Check `git status` for uncommitted changes.

### If there ARE uncommitted changes:

1. Run `git diff --stat` and `git diff --cached --stat` to understand what's changed.
2. Identify which files should be staged. **Exclude:**
   - `.env`, `credentials.json`, or any file likely containing secrets
   - `temp-<feature>/` workflow artifacts (these are not committed to main)
   - `node_modules/`, `__pycache__/`, `.pytest_cache/`
3. Stage the appropriate files with `git add <specific files>` (never `git add -A`).
4. Draft a commit message:
   - Analyze the staged changes
   - Use conventional format: `fix:`, `feat:`, `refactor:`, `chore:`, `docs:`
   - Include JIRA ticket: `STEAI-NNN: <description>`
   - Keep under 72 chars for the subject line
5. **Present the commit message to the user for approval before committing.**
6. Create the commit.

### If there are NO uncommitted changes:

Check `git log origin/main..HEAD --oneline` to confirm commits exist. If no commits exist either, **STOP**:

```
STOPPED: No changes to ship. No uncommitted changes and no commits ahead of main.
```

---

## Step 2: Push

1. Check if the branch tracks a remote: `git rev-parse --abbrev-ref --symbolic-full-name @{u} 2>/dev/null`
2. If not tracking: `git push -u origin HEAD`
3. If tracking: `git push`
4. If push fails (e.g., remote is ahead), **STOP** and report. Do not force-push.

---

## Step 3: Ship PR

Invoke the `/ship-pr` skill with the base branch argument. This handles:

- Build verification (HARD GATE)
- Pre-flight checks
- JIRA context extraction
- Requirements doc check (HARD GATE)
- Workflow artifact verification (HARD GATE)
- Contract coverage check (HARD GATE)
- PR creation via `gh pr create`

**If `/ship-pr` blocks at any gate:** STOP the entire finalize-pr flow. Report which gate blocked and what needs to be fixed. Do not continue to QA notes or self-review.

Capture the PR URL from the output.

---

## Step 4: QA Release Notes

Invoke the `/generate-qa-release-notes` skill. This handles:

- Gathering git evidence and workflow artifacts
- Grouping changes into feature areas
- Generating Given/When/Then acceptance criteria
- Prepending QA notes to the JIRA ticket description

**If QA notes fail:** Warn but continue. The PR is already created.

---

## Step 5: Self-Review

Invoke the `self-review` agent against the PR URL from Step 3.

**Quality gates the self-review must meet:**
- Must read every file in the diff (not just a sample)
- Must check contract rules if `system-contract.md` exists
- Must verify findings against actual code before reporting them
- Must not reference stale architecture (Lambda when system uses Fargate)

**If self-review verdict is NOT_MERGE_READY:**
- Present the findings
- Ask the user: "Self-review found issues. Want me to fix them, or will you review manually?"
- If user wants fixes: fix the issues, commit, push, and re-run self-review
- If user wants manual review: continue to Step 6

**If self-review verdict is MERGE_READY:** Continue to Step 6.

---

## Step 6: CI Check

Check CI status:

```bash
gh pr checks <PR-number> --watch --fail-fast
```

If CI is still running, report current status and move on. If CI has failed, report which checks failed.

---

## Step 7: Final Report

Present a consolidated summary:

```markdown
## PR Finalization Complete

| Step | Status | Detail |
|------|--------|--------|
| Commit | DONE | `<type>: <feature>: <description>` |
| Push | DONE | `origin/<branch>` |
| Ship PR | DONE | PR #<n> |
| QA Release Notes | DONE | Posted to <tracker> (if tracker enabled) |
| Self-Review | MERGE_READY | 0 HIGH, 1 MEDIUM, 2 LOW |
| CI | PASSING | <n>/<n> checks passed |

**PR URL:** <pr url>
**Tracker:** <ticket link, if tracker enabled>

**Next steps:**
- [ ] Request human reviewer
```

> Post-merge deployment-evidence gathering is intentionally NOT part of this
> workflow — it is environment/org-specific and belongs to the operator's own
> tooling. This skill ends at a merge-ready, self-reviewed, CI-checked PR.

---

## Error Handling

| Condition | Action |
|-----------|--------|
| No changes to commit or push | **STOP** — nothing to ship |
| Push fails (remote ahead) | **STOP** — pull/rebase first |
| `/ship-pr` gate blocks | **STOP** — report which gate and what to fix |
| QA notes fail | Warn, continue — PR exists |
| Self-review NOT_MERGE_READY | Present findings, offer to fix |
| CI fails | Report which checks, continue |
| Evidence fails | Report findings, do not post to JIRA |
| Any MCP/JIRA tool fails | Warn, continue — PR is the primary artifact |

## Interruption Recovery

If the user interrupts mid-flow:

- Steps 1-2 (commit/push): Changes are safe in git.
- Step 3 (ship-pr): PR may or may not be created. Check `gh pr list`.
- Steps 4-6 (QA notes / self-review / CI): PR exists. These can be re-run independently.

The user can always re-run `/finalize-pr` — it will detect the existing PR and skip already-completed steps.
