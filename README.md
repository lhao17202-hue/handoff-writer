# Handoff Writer

Handoff Writer is a Codex skill for creating concise engineering handoffs from in-progress work.

It captures the goal, current state, changed files, validation, next steps, blockers, and files to inspect so another developer or agent can continue without rebuilding all context from scratch.

## Use Cases

Use this skill when you want Codex to:

- pause work and leave a restart note
- transfer a task to another developer or agent
- summarize what changed before review
- preserve command output and validation state
- record blockers, risks, and missing decisions
- prepare a compact continuation brief from git status, diffs, logs, and conversation context

Example prompt:

```text
Use $handoff-writer to write a handoff for this in-progress task.
```

## Skill Metadata

```yaml
name: handoff-writer
description: Create concise engineering handoffs from in-progress work, including what changed, current state, next steps, blockers, commands run, and files to inspect. Use when pausing work, resuming later, or transferring a task to another developer or agent.
```

## Repository Structure

```text
.
|-- SKILL.md
|-- agents/
|   `-- openai.yaml
|-- references/
|   |-- examples.md
|   |-- handoff-template.md
|   |-- quality-rubric.md
|   `-- source-checklist.md
|-- scripts/
|   `-- validate_skill.py
|-- .github/
|   `-- workflows/
|       `-- validate.yml
|-- CONTRIBUTING.md
|-- LICENSE
`-- README.md
```

## Install

Clone this repository into your Codex skills directory:

```bash
git clone https://github.com/lhao17202-hue/handoff-writer.git ~/.codex/skills/handoff-writer
```

Windows PowerShell:

```powershell
git clone https://github.com/lhao17202-hue/handoff-writer.git "$env:USERPROFILE\.codex\skills\handoff-writer"
```

Restart Codex or reload skills if your environment does not detect new skills automatically.

## Validate

Run:

```bash
python scripts/validate_skill.py .
```

The validator checks required files, frontmatter, UI metadata, reference routing, unresolved placeholders, and the 350-character description limit.

## Design

The core `SKILL.md` stays concise. Templates, source checklists, quality rules, and examples live in `references/`.

## License

MIT
