---
name: self-review
description: Validate your own PR for merge-readiness before peers see it. Orchestrates parallel subagents for impact, correctness, contract coverage, and accessibility analysis. Fixes findings and verifies CI. Goal — make peer review a rubber stamp.
disable-model-invocation: true
---

# Self-Review

Validate PR for merge-readiness. Catch everything a peer reviewer would flag so they don't have to.

---

## Mode Routing

Parse `$ARGUMENTS` to determine the mode:

| Invocation | Mode | What Runs |
|---|---|---|
| `/self-review` or `/self-review <PR#>` | **Full Review** | All phases (1–7) |
| `/self-review respond` or `/self-review respond <PR#>` | **Comment Response** | Respond mode only (see below) |

**Auto-detection (when mode is "Full Review"):** After determining the PR number in Phase 1, check for unreplied reviewer feedback across **ALL THREE comment surfaces** — GitHub splits review feedback into three places and a reviewer may use any of them:

```bash
# 1. Inline (diff-line) review comments
gh api repos/{owner}/{repo}/pulls/{pr}/comments --paginate --jq '[.[] | select(.user.login != "github-actions[bot]")] | length'
# 2. Review SUMMARY bodies (the text at the top of a review — NOT attached to a line).
#    A reviewer's main concern is often here, not inline. .body can be non-empty even on APPROVED reviews.
gh api repos/{owner}/{repo}/pulls/{pr}/reviews --jq '[.[] | select(.user.login != "github-actions[bot]" and .body != "")] | length'
# 3. Issue-level (Conversation-tab) comments — a SEPARATE endpoint (issues, not pulls).
gh api repos/{owner}/{repo}/issues/{pr}/comments --jq '[.[] | select(.user.login != "github-actions[bot]")] | length'
```
If unreplied feedback exists on ANY surface AND the user did NOT explicitly pass `respond`:
> "There are N unreplied reviewer comments on this PR (inline / review-summary / conversation). Do you want a **full review** or just **respond** to the existing comments?"

> **Do not fetch only `pulls/{pr}/comments`.** That endpoint returns ONLY inline diff comments. Review summary bodies (`pulls/{pr}/reviews[].body`) and conversation-tab comments (`issues/{pr}/comments`) live elsewhere and are easy to miss — a reviewer's load-bearing concern frequently sits in a review body with "details inline," or as a standalone conversation comment.

Wait for the user's answer before proceeding.

---

## Respond Mode

When invoked with `/self-review respond`, skip the full review pipeline entirely. The purpose is to address peer feedback — validate their concerns, fix what's valid, and reply.

### Step R1: Identify PR and fetch comments from ALL THREE surfaces

Reviewer feedback lives in three distinct GitHub locations. Fetch **all three** — fetching only `pulls/{pr}/comments` (inline) silently misses review-summary bodies and conversation-tab comments, where reviewers often put their primary concern.

```bash
gh pr view <PR> --json number,headRefName,baseRefName

# 1. Inline (diff-line) review comments — has `in_reply_to_id` for threading.
gh api repos/{owner}/{repo}/pulls/{pr}/comments --paginate

# 2. Review SUMMARY bodies — the prose at the top of each review. Filter to
#    non-empty .body; a concern can ride on an APPROVED or COMMENTED review
#    (e.g. "approving, but one thing inline...", or the whole concern IS the body).
gh api repos/{owner}/{repo}/pulls/{pr}/reviews --jq '.[] | select(.body != "") | {id, user: .user.login, state, body}'

# 3. Issue-level (Conversation-tab) comments — SEPARATE endpoint (issues/, not pulls/).
#    These do NOT thread; reply with a single PR comment that addresses each.
gh api repos/{owner}/{repo}/issues/{pr}/comments --paginate
```

Collect **every** unreplied item across all three surfaces (an item without a reply from the PR author or from `clutch`). For inline comments, "replied" means a comment with `in_reply_to_id` pointing at it. For review bodies and issue-level comments (which don't thread), track which you've addressed and reply explicitly. Do not stop at the inline set.

### Step R2: Validate each comment against the codebase

For EACH unreplied comment:

1. **Read the referenced code** — go to the exact file and line the comment references.
2. **Understand the concern** — what is the reviewer asking or flagging?
3. **Verify against the codebase** — is the concern valid?
   - Read surrounding context (not just the line)
   - Trace the behavior if the concern is about impact
   - Check if there's an existing guard/handler the reviewer missed
4. **Classify:**
   - **Valid — fix required** → the reviewer is right, the code should change
   - **Valid — out of scope** → correct concern but belongs in a follow-up
   - **Invalid — already handled** → the reviewer missed existing handling
   - **Invalid — not reachable** → the scenario can't happen (prove it)
   - **Question — needs clarification** → the comment asks "why?" and deserves an explanation

### Step R3: Fix valid issues

For each comment classified as "fix required":
1. Make the fix
2. Run relevant tests to verify no regression
3. Note the fix commit SHA

Group fixes into logical commits (not one commit per comment unless they're unrelated).

### Step R4: Build + test verification

After all fixes:
```bash
# Run full build + test relevant to changed files
```
Verify no regressions. If a fix breaks something, resolve before proceeding.

### Step R5: Push fixes

```bash
git push
```

### Step R6: Reply to each comment

For EACH comment, reply on GitHub:

**For "fix required" comments:**
```
Fixed in <commit SHA short>.

<brief description of what was changed and why the reviewer's concern was valid>

— Clutch, Brandon's AI teammate
```

**For "out of scope" comments:**
```
Valid concern. This is out of scope for this PR — <brief reason>. Tracked as follow-up: <ticket or note>.

— Clutch, Brandon's AI teammate
```

**For "already handled" comments:**
```
This is already handled — <explanation with file:line reference showing the existing guard/handler>.

— Clutch, Brandon's AI teammate
```

**For "not reachable" comments:**
```
This scenario isn't reachable because <explanation with evidence>. <file:line> guarantees <condition> before this code executes.

— Clutch, Brandon's AI teammate
```

**For "question" comments:**
```
<direct answer to the question with evidence/rationale>

— Clutch, Brandon's AI teammate
```

Post replies on the **same surface** the comment came from:

```bash
# Inline review comment → threaded reply on that comment
gh api repos/{owner}/{repo}/pulls/{pr}/comments/{comment_id}/replies \
  --method POST --field body='<reply text>'

# Review SUMMARY body → reply in-thread on the inline comment it references
#   ("details inline"); if the concern is ONLY in the body with no inline
#   anchor, post one issue-level comment addressing it (next form).

# Issue-level / Conversation-tab comment → these do NOT thread. Post a single
#   issue-level comment that addresses each by number/author.
gh api repos/{owner}/{repo}/issues/{pr}/comments \
  --method POST --field body='<reply addressing the conversation comment(s)>'
```

**Every surface gets a reply.** Don't reply to inline comments and leave a review-summary concern or a conversation-tab comment unanswered — that's the exact gap this step exists to close.

### Step R7: CI verification

```bash
gh pr checks <PR>
```
If failing after fixes → diagnose and fix. A PR with unreplied comments AND failing CI is not going anywhere.

### Step R8: Summary

Present to the user:
```markdown
## Comment Response Summary

| # | Reviewer | Concern | Disposition | Action |
|---|---|---|---|---|
| 1 | @reviewer | <summary> | Fixed | commit abc123 |
| 2 | @reviewer | <summary> | Already handled | replied with evidence |
| 3 | @reviewer | <summary> | Out of scope | noted as follow-up |

**Fixes pushed:** Y commits
**CI status:** PASS/FAIL/PENDING
**All comments replied:** YES/NO
```

---

## Full Review Mode

The rest of this document defines the full review pipeline. Only runs when mode is "Full Review."

---

## Intent (Full Review)

You are simulating a thorough peer reviewer who has access to:
- The PR diff and description
- The Jira ticket / system contract (like reading the ticket's ACs)
- The full codebase (for tracing impact)

You are NOT an insider who knows why decisions were made. You are asking: **"If I opened this PR cold, what would I flag?"**

---

## Phase 1: Pre-flight

Sequential. Fast. No subagents.

1. **Determine the PR number.** Use `$ARGUMENTS` if provided. Otherwise detect from current branch: `gh pr view --json number --jq '.number'`.

2. **Check merge state:**
   ```bash
   gh pr view <PR> --json mergeable,mergeStateStatus
   ```
   If `mergeStateStatus` is `DIRTY` — rebase onto base branch first:
   ```bash
   git fetch origin
   git rebase origin/<base_branch>
   ```
   Resolve conflicts if unambiguous. If a conflict requires design judgment, **stop and report it** — don't guess.
   After rebase: `git push --force-with-lease`.

3. **Check CI status:**
   ```bash
   gh pr checks <PR>
   ```
   Note current state (pass/fail/pending). Don't repair yet — just record baseline.

4. **Gather context:**
   ```bash
   git diff --name-only origin/main...HEAD
   git diff origin/main...HEAD
   git log --oneline origin/main..HEAD
   gh pr view <PR> --json title,body
   ```

5. **Determine PR type and route:**

   | PR Type | Detection | Phase 3 Adjustment |
   |---|---|---|
   | Standard | Default | All subagents run |
   | Test-only | All changed files match `test/`, `*_test.*`, `test_*.*`, `*_spec.*` | Skip `cold-impact-reviewer`. `review-contract` checks test accuracy. |
   | Docs-only | All changed files are `.md`, `.rst`, `.txt` | Skip all subagents. Main session checks links + accuracy. |
   | Dependency update | Branch starts with `dependabot/` or `renovate/` | Skip `review-contract`. `cold-impact-reviewer` checks changelog for breaking changes. |
   | Revert | Commit message starts with `Revert` | Skip `review-contract`. `cold-impact-reviewer` checks if anything depends on reverted code. |
   | Infrastructure | All changes in CI config, Terraform, Docker, `.github/` | Skip `a11y-auditor`. Focus on pipeline blast radius. |
   | Frontend-only | All changes under `frontend/` | `a11y-auditor` is MANDATORY. Focus on component prop chains. |
   | Large (50+ files) | Changed file count > 50 | All subagents run. `cold-impact-reviewer` prioritizes public API first. |

---

## Phase 2: Build Gate

Sequential. HARD GATE — do not proceed to Phase 3 if build fails without recording it as a HIGH finding.

1. **Run build:** Use the `build`/`test`/`lint` commands from the matching `repo.stacks[]` entry in `~/.claude/connected-systems-workflow/workflow-config.yaml` for each stack whose files changed. Do NOT hardcode stack commands. Run only what's relevant to the changed files. (Example stack commands: Python `pytest`/`ruff`; TS `tsc --noEmit`/`vitest`/`npm run build`; infra `terraform validate`/`plan` — never apply.)

2. **Run tests:** Use the `test` command from each touched stack's `repo.stacks[]` entry, scoped to the relevant test files where possible. Capture full output.

3. **Run lint/typecheck if available:**
   - Python: `cd backend && uv run ruff check .`
   - Frontend: `cd frontend && npm run typecheck`

4. **Record baseline results.** These are compared against post-fix results in Phase 5.

If build or tests FAIL: record as HIGH finding. Continue to Phase 3 — there may be additional findings beyond the build failure.

---

## Phase 3: Analysis

**Launch subagents in PARALLEL.** Each runs in its own context window, reads files independently, and returns structured findings. The main session does NOT read caller files or trace references — subagents do that work and return summaries.

### Dispatch Rules (based on PR type from Phase 1):

**Standard PR — dispatch all three (+ a11y if frontend):**

1. **Spawn `cold-impact-reviewer`** (subagent_type: "cold-impact-reviewer"):
   ```
   Prompt: Review PR for upstream/downstream impact.
   
   PR description: <gh pr view body>
   Changed files: <file list>
   Diff: <full diff>
   
   Find all callers of changed functions. Verify contracts still hold.
   Check dependencies exist in all environments.
   Report: broken contracts, missing error handling, env gaps.
   ```

2. **Spawn `cold-correctness-reviewer`** (subagent_type: "cold-correctness-reviewer"):
   ```
   Prompt: Review PR for correctness gaps.
   
   PR description: <gh pr view body>
   Changed files: <file list>
   Diff: <full diff>
   
   Does the code do what the PR says? Find edge cases, security gaps,
   debug code left in, hardcoded values, confusion points.
   Report: correctness gaps, security findings, things a reviewer would question.
   ```

3. **Spawn `review-contract`** (subagent_type: "review-contract"):
   ```
   Prompt: Verify contract and requirements coverage.
   
   PR description: <gh pr view body>
   Changed files: <file list>
   Diff: <full diff>
   System contract path: temp-<feature>/system-contract.md (if exists)
   Ticket: <extracted from branch name or commits>
   
   Map ACs and contract rules to implementation + tests.
   Report: conformance table, uncovered ACs, untested contract rules.
   ```

4. **Spawn `a11y-auditor`** (subagent_type: "a11y-auditor") — ONLY if frontend files changed:
   ```
   Prompt: Audit these frontend files for accessibility violations.
   
   Changed frontend files: <list of .tsx/.ts/.css/.html under frontend/>
   
   Audit against WCAG 2.1 AA. Report findings with severity and criterion refs.
   ```

**For non-standard PR types:** follow the routing table in Phase 1 to skip/adjust subagents.

---

## Phase 3.5: Main-Session Analysis Passes

After subagents return, the main session runs these additional passes directly. These catch categories of issues that subagents structurally miss.

### Pass A: State-Machine Edge Cases

For any component/handler that manages stateful entities (open/close, draft/published/archived, connected/disconnected):

1. **Identify all state variables** in changed files (useState, status fields, lifecycle flags).
2. **Enumerate the cross-product** of entity states × user actions (dismiss, submit, navigate away, double-click, timeout).
3. **For each combination, ask:** "What happens if the entity is in state X and action Y fires? Does the handler account for this?" Focus on:
   - State downgrades (published → draft on dismiss)
   - Double-submit / race conditions
   - Actions that fire during transitions (submitting while closing)

### Pass B: Cross-Boundary Contract Match

For every API call in the frontend that hits a backend endpoint changed in this PR:

1. **Read the backend endpoint signature** — param names, query param casing, response shape.
2. **Read the frontend call site** — param names sent, response fields consumed.
3. **Verify:**
   - Param names match exactly (camelCase vs snake_case mismatch is a common boundary bug)
   - All response fields the backend sends are consumed (especially pagination tokens, error envelopes)
   - All response fields the frontend reads are actually returned by the backend
   - Type mappings align (DynamoDB Decimal vs JSON number, timestamps in ms vs seconds)

### Pass C: Neighborhood Consistency

For each changed file, read 5-10 lines of **sibling patterns** (same file, adjacent functions, same directory):

1. **i18n:** Do siblings use `t(...)` where this code hardcodes a string?
2. **CI/scripts:** Do adjacent steps use flags (like `| xargs`) that this step omits?
3. **Config files:** Do sibling entries use hardcoded values where this entry uses a placeholder (or vice versa)?
4. **Types:** Are sibling interfaces tighter than this one? (e.g., other create inputs narrowing status to valid-on-create values)

Flag deviations as LOW findings with "inconsistent with neighboring pattern at <file:line>."

### Pass D: User-Visible Consequence Trace

For each state mutation or data update in the PR:

1. **Trace to the UI/notification layer:** What does the end user see when this mutation fires?
2. **Ask:** "Is this user-visible consequence intentional, or a side effect the author didn't consider?"
3. Focus on:
   - Notification re-triggers (timestamp resets that re-surface dismissed items)
   - Silent data loss (auto-save overwriting without user intent)
   - Infinite loops visible as spinners or repeated network requests

---

## Phase 4: Synthesis

Sequential. Main session merges all subagent outputs.

### Step 4.1: Merge findings

Collect all findings from subagents AND Phase 3.5 passes into a single list.

### Step 4.2: Reachability filter

For EACH finding, answer three questions:

1. **Is the scenario reachable in the current execution model?** Trace the runtime path. If it requires impossible timing or user behavior, it's not reachable.

2. **Does it affect a real user or system?** Wrong data, broken UI, incorrect API response, dashboard error? If impact is "extra re-renders" or "stale variable never read," it's not real.

3. **Is this a code pattern concern or a behavior concern?** "This variable is global" = pattern. "This global causes cross-contamination" = behavior.

**Disposition:**
- Fails all three → Move to "Anticipated Reviewer Questions" (preemptive defense)
- Passes 1 only → LOW at most
- Passes 1 + 2 → MEDIUM or HIGH

### Step 4.3: Categorize by risk level

| Level | Label | Meaning |
|---|---|---|
| **HIGH** | Must Fix | Blocks merge. Security holes, bugs, data loss, broken callers, missing auth. |
| **MEDIUM** | Need to Fix | Should fix before merge. Missing error handling, perf issues, DRY violations. |
| **LOW** | Nit | Author's discretion. Style, naming, minor improvements. |

**Judgment rules:**
- Unsure HIGH vs MEDIUM → "Would this cause a production incident?" Yes = HIGH.
- Unsure MEDIUM vs LOW → "Would a careful reviewer request changes?" Yes = MEDIUM.
- Naming is never HIGH. Security holes are never LOW.

### Step 4.4: Produce report

```markdown
# Self-Review: PR #<number> — <title>

## Summary
<1-2 sentences: what this PR does and approach taken>

## Evidence
- **Build:** PASS/FAIL (command + summary)
- **Tests:** X passed, Y failed, Z skipped
- **Lint/Typecheck:** PASS/FAIL/SKIPPED
- **Impact traces:** N functions traced, M caller files read (via subagent)
- **Contract coverage:** X/Y rules covered, Z gaps
- **Accessibility:** COMPLETED (N findings) / SKIPPED (no frontend)
- **State-machine pass:** N stateful entities checked, M edge cases enumerated
- **Boundary match:** N API calls verified, M param/response mismatches found
- **Neighborhood consistency:** N sibling patterns compared, M deviations found
- **User-consequence trace:** N mutations traced to UI, M unintentional side effects

## Merge Readiness Checklist
- [ ] All changes are intentional (no debug code, commented-out code, TODOs)
- [ ] Upstream callers verified — no broken contracts
- [ ] Downstream dependencies verified — exist in all target environments
- [ ] Acceptance criteria covered by tests
- [ ] Contract rules verified across all code paths
- [ ] Error paths handled
- [ ] No secrets or credentials in the diff
- [ ] PR description accurately reflects the changes
- [ ] Accessibility audit completed (if frontend changes present)
- [ ] State-machine edge cases checked (all states × dismiss/cancel/timeout)
- [ ] Cross-boundary param names verified (camelCase/snake_case match)
- [ ] Neighborhood patterns consistent (i18n, CI flags, config style)
- [ ] User-visible consequences of mutations are intentional

## Findings

### HIGH (Must Fix)
<numbered list with file:line references, or "None found">

### MEDIUM (Need to Fix)
<numbered list with file:line references, or "None found">

### LOW (Nit)
<numbered list with file:line references, or "None found">

## Anticipated Reviewer Questions

**Q: <likely question>**
A: <preemptive answer>

## Verdict
<READY TO MERGE | FIX REQUIRED (X HIGH, Y MEDIUM issues)>
```

**Verdict rules:**
- Any HIGH → **FIX REQUIRED**
- 3+ MEDIUM → **FIX REQUIRED**
- 1-2 MEDIUM → **READY TO MERGE** (with note to address)
- Only LOW → **READY TO MERGE**

### Step 4.5: Present report to user

Display the full report. Wait for acknowledgment before proceeding to fixes.

---

## Phase 5: Fix

**Only runs if verdict is FIX REQUIRED.**

### Stop threshold

If there are more than 5 HIGH findings: **STOP.** Present the findings and ask:
> "This PR has N HIGH findings. This may need a redesign rather than patches. Want me to attempt fixes, or should we rethink the approach?"

### Fix protocol

1. **HIGH findings** — fix immediately. These block merge.
2. **MEDIUM findings** — fix if the fix is clear and low-risk. If it involves a design tradeoff, surface it and ask before applying.
3. **LOW findings** — list with file:line and proposed fix. Do NOT apply. Wait for user decision.

### Post-fix verification

After fixes:
1. Re-run build + tests (same commands as Phase 2)
2. Compare results to Phase 2 baseline — no regressions
3. Commit fixes
4. Produce **post-fix addendum:**
   ```markdown
   ## Post-Fix Update
   - Fixed: #1 (HIGH), #3 (HIGH), #5 (MEDIUM)
   - Remaining: #7 (LOW — user decision)
   - Build: PASS
   - Tests: X passed, 0 failed
   - **Updated verdict:** READY TO MERGE
   ```

---

## Phase 6: CI Verification

1. **Check CI status:**
   ```bash
   gh pr checks <PR>
   ```

2. **If failing:**
   - `gh run view <RUN_ID> --log-failed`
   - Diagnose root cause
   - Fix, commit, push
   - Re-check

3. **If pending:** Note in report. Remind to verify.

4. **If passing:** Confirm in verdict.

**A PR is NOT merge-ready with failing CI.**

---

## Phase 7: External Comments

**NEVER post new inline comments on your own PR.** You are not a third-party reviewer.

1. **Fetch existing comments from ALL THREE surfaces** (inline-only is the common miss):
   ```bash
   # Inline diff comments
   gh api repos/{owner}/{repo}/pulls/{pr}/comments --paginate
   # Review SUMMARY bodies (concern is often here, not inline — incl. on APPROVED reviews)
   gh api repos/{owner}/{repo}/pulls/{pr}/reviews --jq '.[] | select(.body != "") | {id, user: .user.login, state, body}'
   # Issue-level / Conversation-tab comments (separate endpoint)
   gh api repos/{owner}/{repo}/issues/{pr}/comments --paginate
   ```

2. **For each unreplied item on EVERY surface:**
   - **Valid concern** → fix, commit, push, reply referencing the fix commit
   - **Valid but out of scope** → reply explaining why, note as follow-up
   - **Invalid after verification** → reply with evidence from codebase
   Reply on the comment's own surface (inline → threaded reply; review-body → the inline anchor it cites, else an issue-level comment; conversation-tab → an issue-level comment).

3. **Every reply ends with:**
   ```
   — Clutch, Brandon's AI teammate
   ```
   That leading character is an em dash (U+2014 `—`), not a double hyphen.

4. **Never leave comments unanswered — on any of the three surfaces.** A reply to every inline comment is NOT done if a review-summary concern or a conversation-tab comment is still unanswered.

---

## Principles

- **Impact first.** Trace callers and dependencies before reviewing the diff.
- **Be honest.** If nothing is wrong, say so. Don't manufacture findings.
- **Be specific.** Every finding references file:line and explains what breaks.
- **No padding.** Skip praise, skip filler. You need to know what's wrong.
- **NEVER ASSUME, ALWAYS VERIFY.** Every claim backed by a tool call. Subagents prove their claims with evidence.
- **Lifecycle over references.** Follow the entity's data flow, not just the call graph.
- **Think adversarially.** For every handler, ask "what if the entity is in state X when action Y fires?" Don't just verify the happy path.
- **Verify boundaries bidirectionally.** The frontend must send what the backend expects (param names, casing). The backend must return what the frontend consumes. Check both directions.
- **Read the neighbors.** A change that works in isolation can still be wrong if it's inconsistent with the 10 lines above and below it.
- **Trace mutations to the user.** Every state change is visible somewhere. Find where, and ask if the consequence is intentional.
