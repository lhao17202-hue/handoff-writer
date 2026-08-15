# Handoff Template

Use this shape for most engineering handoffs. Keep it concise.

```markdown
**Goal**
<One sentence describing the work objective.>

**Current State**
<What is complete, in progress, and not started.>

**Changed Files**
- `<path>`: <why it matters>
- `<path>`: <why it matters>

**Validation**
- `<command>`: <passed/failed/skipped and key result>

**Next Steps**
1. <First concrete action>
2. <Second concrete action>
3. <Verification or release action>

**Blockers or Risks**
- <Only real blockers, unknowns, or residual risks>
```

## Compact Variant

Use this when the user asks for a short handoff or when the task is simple:

```markdown
Goal: <objective>.
State: <done/current status>.
Next: <1-3 actions>.
Validation: <commands and result>.
Risk: <none or specific risk>.
```

## Transfer Variant

Use this when another agent or developer will take over:

```markdown
You are taking over <task>. The current branch is `<branch>`.

Done:
- <fact>

Important files:
- `<path>`: <reason>

Continue with:
1. <action>
2. <action>

Known issues:
- <blocker/risk or "None known">

Verification so far:
- `<command>`: <result>
```

## Blocked Variant

Use this when work cannot continue:

```markdown
Blocked on: <specific blocker>.

Goal: <objective>.
Done so far: <current state>.
Evidence: <error, approval state, missing dependency, or external condition>.
Next once unblocked: <first action>.
Files to inspect: <paths>.
```
