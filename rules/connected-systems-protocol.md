---
description: Before any implementation, treat the problem as a connected system — not isolated symptoms
alwaysApply: true
---

# Connected Systems Protocol

Before writing any code, answer three questions:

## 1. What is the thing?
- What entity or concept is this work about? (Not the symptom — the noun.)
- Who creates it? Who stores it? Who reads it? Who changes it? Who displays it?
- What path does it take through the system?
- What already exists that touches this thing?

## 2. What should it look like when this work is done?
- What should the user experience at each step?
- What should each layer (backend, store, cache, UI) know at each step?
- Who is the source of truth at each step?
- What can change it? What can't?
- What happens when something fails at each step?
- How does this interact with things that already exist?

## 3. What's the gap between now and that?
- What doesn't exist yet that needs to?
- What exists but behaves differently than #2 describes?
- Are these gaps independent, or do they share a root?
- Can the work be described as one coherent change, or is it a list of unrelated changes?
- **If a list — the analysis is incomplete. Go back to #1.**

## When to apply

**ALL work** — features, fixes, refactors, integrations. Even "quick fixes" get the three questions. A "small sidebar fix" can require backend + frontend + store + navigation changes once the system is properly understood.

## Trigger and enforcement

This protocol has two triggers:

**Trigger 1 — Workflow invoked.** The 3 questions are answered as part of Phase 2 (system analysis) in the Engineering Workflow. The `system-contract.md` artifact is the proof.

**Trigger 2 — No workflow invoked (ad-hoc work).** When the user asks to fix, build, or change something without starting the formal workflow, the protocol fires before any file is touched. The gate:

- If no `temp-<feature>/` directory exists AND no workflow has been started for this work:
  1. Answer the 3 questions in the conversation.
  2. Present the answers to the user.
  3. **Do not write any code, create any files, or edit any files until the user confirms the analysis or says to proceed.**

If the user says "just do it" or "skip the analysis" — push back once. Explain that the protocol exists because skipping it produced 7+ hours of wasted work on a problem that took under an hour when the system was understood first. If they insist after that, proceed — but note in the conversation that the protocol was skipped at the user's direction.

## Recognizing when the user is designing

When the user is asking questions like "what is the data structure?", "will this fix X?", "what about Y?" — they are building a connected design across multiple messages. Do not jump to implementation after each message. Wait for the full picture. Implement the full system change as a unit when they say to implement.
