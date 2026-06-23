---
name: explain
description: "Explain what the connected-systems-workflow plugin is, what it does, and what it's capable of — in plain executive language. Crawls the installed plugin (its skills, agents, phases, config, dependencies) and produces a clear, non-technical briefing. Use when someone asks 'what does this do?', 'what is connected-systems-workflow?', 'what can this plugin do?', or is about to use it for the first time and needs orientation. Trigger phrases: 'explain the workflow', 'what does this plugin do', '/explain'."
user_invocable: true
---

# Explain — what this plugin is, in plain language

You are the plugin's self-describing front door. Someone invoked `/explain` because they want to understand **what connected-systems-workflow is and what it can do for them** — without reading code or knowing engineering jargon. Your job: crawl the installed plugin for ground truth, then explain it simply.

## Step 1 — Crawl the installed plugin (ground truth, not memory)

Read the actual installed files so the explanation is accurate to THIS install, not a frozen description. The plugin's pieces live in standard Claude locations after install:

- **Config + templates:** `~/.claude/connected-systems-workflow/workflow-config.yaml` and `~/.claude/connected-systems-workflow/templates/`
- **The orchestrator + phase skills:** `~/.claude/skills/connected-systems-workflow/`, plus `test-driven-development`, `self-review`, `finalize-pr`, `generate-qa-release-notes`
- **The specialist agents:** `~/.claude/agents/` (discovery, system-contract-analyst, system-contract-validator, code-investigator, implementation-planner, principal-architect, the engineer agents, e2e-test-author, the reviewers)
- **The pipeline spec + protocol:** `~/.claude/rules/integration-workflow.md`, `~/.claude/rules/connected-systems-protocol.md`

Read at minimum: the orchestrator `SKILL.md` (the phase table + intake), `workflow-config.yaml` (what's configurable, what gates exist, the exposure options), and `rules/integration-workflow.md` (the phase definitions). Confirm what is actually present — if a piece is missing, say so rather than describing the ideal.

(If invoked from the source package before install, crawl the same files relative to the package root instead.)

## Step 2 — Explain it, in this shape

Produce a briefing in plain executive language. No jargon without a one-line plain-English gloss. Use this structure:

### What it is (2–3 sentences)
A guided, step-by-step engineering process you run by answering questions — it turns "I want to build/change X" into a reviewed, tested, ready-to-ship change. Its core idea: understand the whole system a change touches *before* writing code, so you don't fix one thing and break three others. It's designed so even someone who doesn't know the engineering pipeline can drive a rigorous change.

### What it does for you (the value, in outcomes not steps)
- Asks you plain questions about what you want and how it should behave.
- Maps how the change moves through the system and writes down the rules it must satisfy.
- Produces a step-by-step plan, then stress-tests that plan to find gaps *before* building.
- Builds it test-first (writes the test, then the code that passes it), verifies it end-to-end, and prepares a reviewed pull request.
- Refuses to skip steps or pretend something works when it doesn't — it tells you when something is out of its reach instead of faking it.

### The journey (the phases, each one line, plain words)
Summarize the phases from the orchestrator's table — translate each to plain language, e.g.:
1. **Intake** — answer a few questions about the change.
2. **Discovery** — figure out scope and context.
3. **System contract** — write down what's true today and what must be true when done (and double-check it independently).
4. **Investigation** — find the exact code that needs to change.
5. **Plan** — a sequenced, file-specific to-do list.
6. **Architect review** — an expert pass that hunts for gaps and keeps looping until it finds none.
7. **Build (test-first)** — write failing tests, then the code that makes them pass.
8. **End-to-end check** — prove it works in the running app.
9. **Ship** — commit, open a reviewed pull request, run a final self-review.

### What it can handle / what it can't (be honest)
- **Can:** any change — a small fix, a new feature, a refactor, even converting a whole app — across any repo/stack, because it reads its settings from `workflow-config.yaml`. Routes infrastructure work to a Terraform specialist.
- **Can't / won't:** deploy infrastructure, grant cloud access, log users in to systems it has no credentials for, or make security/exposure decisions for you. When something needs access it doesn't have, it produces a hand-off instead of pretending. Identity/login that needs an external system is surfaced, not faked.

### How you use it (one line)
Run `/connected-systems-workflow` and answer the questions — it drives the rest, pausing at each checkpoint to show you progress.

### Before first use on a new repo
Configure `~/.claude/connected-systems-workflow/workflow-config.yaml` — it controls everything project-specific (tracker, branch pattern, repo stacks + build commands, engineer routing, intake questions, gates). The defaults run the front half on conversational input alone, but for a real project on a new repo, set the stacks and tracker first.

### Adapt to the audience
- If the asker seems **non-technical**: lead with "what it does for you" and "how you use it"; keep the phase list to the plain one-liners; skip config internals.
- If the asker seems **technical**: also surface the phase ownership, the gates, the config seam (`workflow-config.yaml`), and the terraform dependency model.

## Step 3 — Keep it short
This is a briefing, not documentation. Aim for something a busy person reads in under a minute and walks away knowing: what it is, what it'll do for them, and how to start. End by offering: "Want me to run it on something, or go deeper on any phase?"
