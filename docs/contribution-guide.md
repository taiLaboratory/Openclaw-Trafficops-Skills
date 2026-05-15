# Contribution Guide

## Add A Skill

1. Choose one category from `tim`, `traveler-info-control`, `work-zone`, `weather`, `tunnel`, or `common`.
2. Create `skills/<category>/<skill-name>/SKILL.md`.
3. Use lowercase hyphenated names.
4. Keep the skill focused on one workflow artifact.
5. Add or update `registry.yaml`.
6. Add at least one smoke eval prompt in `evals/<category>-smoke.csv`.

## Skill Naming

Use verb or artifact-oriented names:

- Good: `incident-triage-summary`
- Good: `vms-message-drafter`
- Avoid: `traffic-incident-master`
- Avoid: `all-weather-operations`

## Content Rules

- Prefer checklists and output schemas over long background.
- Cite source families in `source_basis`.
- State human review requirements.
- Include positive and non-trigger examples.
- Do not add visual benchmark tasks to this repository.

## Registry Status

Use:

- `complete`: skill has a usable `SKILL.md`
- `planned`: directory exists or skill is reserved, but content is not complete
- `deprecated`: retained only for compatibility
