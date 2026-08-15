# Source Checklist

Use this before writing a handoff when local project context is available.

## Workspace State

Inspect:

- `git status --short --branch`
- recent commits if relevant: `git log --oneline -5`
- staged and unstaged diffs
- untracked files that look task-related
- current branch and upstream status

Do not imply uncommitted changes are yours unless the conversation or diff shows that.

## Work Performed

Capture:

- files edited or created
- modules, components, scripts, tests, docs, workflows, or config touched
- behavior changed
- important design choices
- rejected approaches only when they affect continuation

Prefer filenames and exact identifiers over vague descriptions.

## Validation

Record:

- commands run
- whether each command passed, failed, or was skipped
- the relevant failure excerpt or reason for skipping
- environment constraints such as missing credentials, network, services, or dependencies

Do not simply say "tests pass" unless a command actually ran.

## Continuation Signals

Look for:

- TODOs added intentionally
- failing tests or partial implementations
- open questions in conversation
- approval requests, credentials, or remote access blockers
- files the next worker should inspect first
- known risk areas or likely next breakpoints

## When Context Is Not Available

If there is no repo access, no git state, or no command history:

- write a context-only handoff from the user's message
- mark missing facts clearly
- ask for the smallest missing artifact if continuation would otherwise be risky
