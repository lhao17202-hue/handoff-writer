# Examples

## Pause Handoff

```markdown
**Goal**
Add CSV export to the billing report page.

**Current State**
The export button renders and calls the new API route, but the API still returns mocked rows.

**Changed Files**
- `src/pages/billing/Report.tsx`: added export button and loading state.
- `src/api/billing/export.ts`: added route scaffold and placeholder response.

**Validation**
- `npm test -- Report.test.tsx`: passed.
- `npm run typecheck`: not run yet.

**Next Steps**
1. Replace mocked rows with real billing query.
2. Add API tests for empty and filtered exports.
3. Run `npm run typecheck` and billing test suite.

**Blockers or Risks**
- Need confirmation on whether exported dates should use account timezone or UTC.
```

## Transfer Handoff

```markdown
You are taking over the login redirect bug on branch `fix/login-redirect`.

Done:
- Reproduced the failed redirect after password reset.
- Added a failing regression test in `auth/reset-password.test.ts`.

Important files:
- `src/auth/redirect.ts`: redirect target is built here.
- `src/auth/reset-password.test.ts`: failing test documents expected behavior.

Continue with:
1. Fix redirect target selection for reset-password flow.
2. Run `npm test -- reset-password.test.ts`.
3. Run the auth package tests.

Known issues:
- The OAuth redirect path may use similar logic; inspect before finalizing.

Verification so far:
- `npm test -- reset-password.test.ts`: fails on expected `/dashboard` vs actual `/login`.
```

## Blocked Handoff

```markdown
Blocked on: GitHub push requires credentials unavailable in the current terminal.

Goal: Publish the `handoff-writer` skill repository.
Done so far: Skill files are written, validated, committed, and remote is configured.
Evidence: `git push` reached GitHub but failed reading credentials.
Next once unblocked: rerun the push command with the working proxy.
Files to inspect: `SKILL.md`, `references/`, `scripts/validate_skill.py`.
```
