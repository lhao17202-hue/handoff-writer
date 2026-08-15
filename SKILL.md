---
name: handoff-writer
description: Create concise engineering handoffs from in-progress work, including what changed, current state, next steps, blockers, commands run, and files to inspect. Use when pausing work, resuming later, or transferring a task to another developer or agent.
---

# Handoff Writer

## Core Workflow

Write a handoff that lets the next person or agent continue without rereading the whole workspace. Prefer concrete state over narrative history.

1. Identify the handoff audience: same user later, another developer, another agent, reviewer, or incident responder.
2. Gather current state from the request, conversation context, git status, recent diffs, test output, commands run, and relevant files.
3. Separate facts from assumptions. Mark unverified guesses explicitly.
4. Summarize only the work that affects continuation: changed files, decisions, current behavior, validation, blockers, and next actions.
5. Preserve exact commands, paths, branch names, commit hashes, issue links, PR links, and failing errors when available.
6. End with a short next-step list ordered by what should happen first.

## Handoff Types

- `pause`: The current worker is stopping and needs a restart note.
- `transfer`: Another developer or agent will take over.
- `review`: A reviewer needs to understand what changed and how to verify it.
- `blocker`: Work cannot proceed without a decision, credential, dependency, or external state.
- `incident`: A production or urgent failure needs compact status and ownership transfer.

## Reference Routing

Load only what is needed:

- For what information to inspect before writing, read `references/source-checklist.md`.
- For a ready-to-fill handoff structure, read `references/handoff-template.md`.
- For tone, brevity, and omission rules, read `references/quality-rubric.md`.
- For realistic handoff examples, read `references/examples.md`.

## Required Output

Every handoff should include:

- `Goal`: the task objective in one sentence.
- `Current State`: what is done, partially done, or unchanged.
- `Changed Files`: key files and why they matter.
- `Validation`: commands run and results, including failures.
- `Next Steps`: ordered, actionable continuation steps.
- `Blockers or Risks`: only real blockers, unknowns, or residual risk.

If the available context is thin, produce the best compact handoff and list the smallest missing artifacts needed to make it reliable.
