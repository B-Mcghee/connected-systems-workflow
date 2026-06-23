---
name: generate-qa-release-notes
description: Generate Jira-ready QA release notes and Given/When/Then acceptance criteria from the current branch compared to origin/main.
---

# generate-qa-release-notes

## Goal

Create QA-ready release notes grounded in the current repository's code and test changes relative to `origin/main`.

---

## Phase 1: Validate environment

**Output destination:** QA release notes are generated to the console and (if `tracker.enabled`) posted to the ticket. This workflow has NO knowledge-base sink — do not attempt to save to a KB. (Saving a copy to a KB is an operator/org concern outside this plugin.)

**Confirm comparison base:**
```
Comparing current branch against: origin/main
Use different base? (press Enter to use origin/main, or type branch name)
```

---

## Phase 2: Auto-detect Jira ticket

**Attempt auto-detection** of the ticket id from the current branch name (per `identity.branch.pattern`) or recent commit messages. Skip entirely if `tracker.enabled` is false.

**Interactive prompt:**
```
I detected: [STE-8878] from your branch.
Is this the ticket for these QA notes?

1. Yes, use STE-8878
2. Enter different ticket
```

---

## Phase 3: Gather evidence (git + workflow artifacts)

### 3a: Git comparison evidence

**Run these commands:**

```bash
# Get comparison stats
BASE_BRANCH="${1:-origin/main}"
git log "$BASE_BRANCH"..HEAD --oneline
git log "$BASE_BRANCH"..HEAD --stat
git diff "$BASE_BRANCH"..HEAD --stat

# Get file changes by type
git diff "$BASE_BRANCH"..HEAD --name-only | sort
```

**Analyze changed files:**
- Group by directory/feature area
- Identify test file changes
- Look for config/constants changes
- Note any migration or schema changes

### 3b: Workflow artifact evidence (when available)

Check for `temp-<feature>/` directory (derived from branch name or Jira ticket). If it exists, read these artifacts to enrich the QA notes:

| Artifact | What to extract for QA |
|----------|----------------------|
| `system-contract.md` Section 0a (Executive Summary) | Plain-language description of what changed and why |
| `system-contract.md` Section 6 (Contract Rules) | CR-XXX rules → each becomes a testable behavior for QA |
| `system-contract.md` Section 7 (Failure Modes) | Edge cases and error scenarios QA should verify |
| `system-contract.md` Section 11 (Test Obligations) | Which rules have automated coverage vs need manual testing |
| `architect-review.md` | Risks and failure modes the architect identified |
| `discovery.md` | Original acceptance criteria from Jira |
| Requirements doc (`docs/<area>/*requirements*.md`) | FR-X.Y IDs that map to acceptance criteria |

**If workflow artifacts exist, they are the PRIMARY source for QA notes.** The git diff fills in details. If no artifacts exist, fall back to git-diff-only mode (the current behavior).

### How contract rules become acceptance criteria

Contract rules describe system behavior in technical language. Your job is to TRANSLATE each one into a user-facing Given/When/Then that a QA tester can execute in the application.

**The translation rule:** Read the contract rule, then ask "what does the USER see or experience?" Write that, not the technical behavior.

```
Contract rule: "Tax explanation includes all required dollar amounts from the fact sheet"
→ BAD AC: Given the fact extractor returns key_values with tax_amount=$62.00, When /v1/explain is called, Then response contains "$62.00"
→ GOOD AC: Given I am viewing a payroll explanation for Social Security Tax, When the explanation loads, Then I should see the exact dollar amount taken from my pay (e.g., "$62.00")

Contract rule: "Validation rejects missing tax IDs with an error"
→ BAD AC: Given POST /v1/explain with empty taxIds array, When request is sent, Then 400 is returned
→ GOOD AC: Given I am requesting a tax explanation, When I submit without selecting any tax types, Then I should see an error message asking me to select at least one tax
```

**Never include:** API endpoints, HTTP status codes, function names, field names, config keys, or CR-XXX identifiers in acceptance criteria. These are internal details invisible to the tester.

Contract rules that have `Manual` in their test obligation (Section 11) are especially important for QA — these are behaviors that automated tests DON'T cover and QA must verify by hand.

### How failure modes become testing notes

Each failure mode from Section 7 becomes a testing edge case, described as a user scenario:

```
Failure mode: "API timeout"
→ BAD: Verify /v1/explain returns 504 after 30s timeout
→ GOOD: Testing Note: Try requesting an explanation and disconnect from the network mid-load. Verify the user sees a clear error message, not a blank screen or spinner that never resolves.
```

---

## Phase 4: Group changes into feature areas

**Common groupings (organized by what the tester interacts with):**
1. **UI / Page changes** - Visible changes to screens, forms, buttons, labels
2. **Workflow / Process changes** - Changes to how a user completes a task end-to-end
3. **Data display changes** - Different data shown, filtered, sorted, or formatted
4. **Error handling / Messaging** - New or changed error messages, alerts, validations
5. **Bug fixes** - Corrections to previously broken user-facing behavior
6. **Non-visible / Backend-only** - Changes with no direct UI impact (note: may still need regression testing)

**For each group:**
- Describe what the user will see or experience differently
- Identify which page, screen, or workflow is affected
- Note any preconditions (user role, data state, feature flags)

---

## Phase 5: Draft QA-friendly descriptions

**For each feature area:**

```markdown
## [User-Facing Area Name]

**What changed (plain language):**
[2-3 sentences describing what a user will notice is different]
- Focus on what the user SEES or EXPERIENCES differently
- Avoid code references, file names, or implementation details
- Explain WHY it matters for testing

**Where to test:**
[Page name, URL path, or navigation steps to reach the affected area]

**Who is affected:**
[Which user roles or personas see this change]
```

---

## Phase 6: Generate acceptance criteria

**For each feature area, create Given/When/Then criteria:**

**Derive from (always translate to user-facing language):**
- Test file changes → what user action does this test simulate?
- Code behavior → what does the user see on screen as a result?
- Commit messages → what problem did the user previously experience?

**Format:**
```markdown
**AC 1: [Short descriptive title]**

- **Given** [I am on <page/screen> as <role>, and <precondition>]
- **When** [I <click/enter/navigate/submit> <specific element>]
- **Then** [I should see <observable result on screen or in response>]
```

Each Given/When/Then must be on its own bullet line with a blank line after the AC title. This renders cleanly in Jira and provides consistent visual spacing.

**Keep criteria:**
- ✓ Written as actions a tester can physically perform in the application
- ✓ References specific pages, buttons, fields, or UI elements
- ✓ Describes what is VISIBLE or OBSERVABLE, not what happens internally
- ✓ One behavior per criterion
- ✗ No code references, file names, function names, or variable names
- ✗ No "the system does X" — instead, "the user sees X"

---

## Phase 7: Preview and output

**Show complete QA notes:**

```markdown
# QA Release Notes - [Branch/Feature]

**Branch comparison:** origin/main → current-branch
**Jira ticket:** [STE-8878](https://gustohq.atlassian.net/browse/STE-8878)
**Date:** 2026-03-12
**Requirements:** [link to requirements doc(s)]

## Summary
[1-2 sentence overview — use system contract executive summary if available]

---

## What to Verify (if system contract exists)

| Behavior | Automated? | QA Action |
|----------|-----------|-----------|
| <user-facing description of what should happen> | Yes (automated tests cover this) | Confirm during testing |
| <user-facing description of what should happen> | Partial (only backend tested) | **Manually verify in the UI** |
| <user-facing description of what should happen> | No | **Full manual test required** |

---

## Feature Areas

### [Area 1]
[Description and acceptance criteria]

### [Area 2]
[Description and acceptance criteria]

---

## Failure Modes to Verify (if system contract exists)

| Scenario | Expected Behavior | How to Test |
|----------|-------------------|-------------|
| <trigger from Section 7> | <expected behavior> | <steps QA can follow> |

---

## Testing Notes
[Special setup, data requirements, edge cases, architect-identified risks]
```

**Post to Jira ticket description (MANDATORY):**

IMPORTANT: QA release notes MUST be PREPENDED TO THE TOP of the Jira ticket DESCRIPTION, NEVER posted as a comment. The original description is preserved below. Use `mcp__jiraconfluencegusto__editJiraIssue` to update the description field.

**Procedure:**

1. Fetch the existing ticket description using `mcp__jiraconfluencegusto__getJiraIssue` with `fields: ["description"]` and `responseContentFormat: "markdown"`.
2. Build the new description: QA release notes at the TOP, then a `---` divider labeled "Original Bug Report", then the existing description below.
3. Update the ticket using `mcp__jiraconfluencegusto__editJiraIssue` with `contentFormat: "markdown"`.
4. If the description contains special characters that cause serialization errors (base64 blobs, backticks, dollar signs), simplify the original description section — strip code blocks, truncate long payloads to first 50 chars + "...(truncated)", and escape problematic characters.
5. If the update still fails after simplification, warn the user and output the QA notes to the console so they can paste manually.

**NEVER use `mcp__jiraconfluencegusto__addCommentToJiraIssue` for QA release notes.** Comments get buried. The description is the first thing visible when opening the ticket.

**If ticket was detected, auto-post without prompting.** Show confirmation after posting.

---

## Phase 8: Deliver the notes

The QA release notes are delivered to the console, and — if `tracker.enabled` — **prepended to the ticket description** (never as a comment; see the tracker note above). This workflow does not save QA notes to a knowledge base; persisting a copy elsewhere is the operator's own concern.

---

## Output Summary

**Always end with:**
```
✓ QA release notes generated!

Comparison: origin/main → your-branch
Feature areas to test: Z
Acceptance criteria: N

Next steps:
  - Share with QA team
  - Update as testing progresses
```

---

## Example Usage

**Scenario:** On branch `ste-8878-fix-tax` ready for QA

```
User: /generate-qa-release-notes

Claude: Comparing current branch against: origin/main
        Use different base? (press Enter to continue)

User: [Enter]

Claude: Detected ticket: STE-8878
        Is this correct? 1. Yes  2. Enter different

User: 1

Claude: Analyzing commits... ✓
        - 3 commits
        - 5 files changed
        - Grouped into 2 feature areas

Claude: [Shows QA notes preview]

Claude: Actions:
        1. ✓ Copy to clipboard
        2. 💾 Save to KB
        3. ✎ Edit first

User: 1

Claude: ✓ Copied to clipboard! Ready to paste into Jira.
```

---

## Guardrails

- ✓ Derive criteria from actual code/test behavior, then translate to user-facing language
- ✓ Keep language plain and testable — a QA tester with no code access should understand every criterion
- ✓ State comparison base explicitly
- ✓ Every AC must describe a physical action in the application and a visible result
- ✗ Do not invent unsupported behavior
- ✗ Do not use function names, variable names, file paths, or config keys in acceptance criteria
- ✗ Do not make criteria ambiguous
- ✗ Do not write "the system does X" — write "the user sees X"

---

## Tips for Quality QA Notes

**Good acceptance criteria (tester can execute these directly):**
```
**AC 1: Missing tax threshold shows default rate on payroll preview**

- **Given** I am on the Payroll Preview page as a payroll admin, and the employee has no state tax threshold configured
- **When** I click "Calculate" to preview the payroll run
- **Then** I should see the tax rate displayed as "15%" in the State Tax column

**AC 2: Internal records are hidden when toggle is active**

- **Given** I am on the Admin Dashboard as an admin user
- **When** I enable the "Hide internal API records" toggle
- **Then** records from internal domains (e.g., @symmetry.com) should no longer appear in the table
```

**Bad acceptance criteria (too vague or too technical):**
```
**AC 1: Tax calculation works**

- **Given** normal operation
- **When** user does stuff
- **Then** it works correctly

**AC 2: is_api_record filters correctly**

- **Given** a record with source_type = "api"
- **When** exclude_internal runs with EXCLUDED_DOMAINS
- **Then** the record is filtered from the queryset
```

**Key differences:**
- ✓ Names the page and user role vs. assumes context
- ✓ Describes a click/action vs. abstract "operation"
- ✓ States what appears on screen vs. internal behavior
- ✗ Never references function names, variables, or config keys
