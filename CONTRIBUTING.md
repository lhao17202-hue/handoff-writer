# Contributing

Contributions should make handoffs clearer, shorter, and easier to resume from.

## Good Contributions

- Add realistic handoff examples
- Improve source inspection checklists
- Clarify what to include for blocked or transfer handoffs
- Strengthen validation checks
- Improve templates without making them verbose

## Avoid

- Long generic productivity advice
- Unlinked reference files
- Placeholder TODO text
- Templates that hide failed commands or blockers
- Chronological summaries when a continuation brief is enough

## Workflow

1. Edit `SKILL.md`, `references/`, or `scripts/`.
2. Run:

```bash
python scripts/validate_skill.py .
```

3. Keep core routing in `SKILL.md`; move examples and detailed criteria into `references/`.

## Review Checklist

- `SKILL.md` frontmatter has only `name` and `description`
- description includes capability and trigger context
- references are linked from `SKILL.md`
- no placeholder files remain
- validator passes
