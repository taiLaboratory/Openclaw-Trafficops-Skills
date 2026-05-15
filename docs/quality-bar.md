# Quality Bar

Every skill must be small, triggerable, and operationally useful.

## Minimum Required Fields

Each `SKILL.md` must include:

- `name`
- `description`
- `scenario_tags`
- `inputs`
- `outputs`
- `steps` or `checklist`
- `source_basis`
- `human_review_required`
- `examples`
- `non_trigger_examples`
- `eval_checks`

## Acceptance Criteria

1. Description is short and triggerable.
2. Scope is focused on one workflow artifact.
3. At least one positive example is present.
4. At least one non-trigger example is present.
5. Source basis is declared.
6. Human-review conditions are explicit.
7. Output structure is concrete enough for evaluation.
8. The skill does not claim to operate devices, dispatch units, or make final command decisions.

## Review Questions

- Would an operator know when to use this skill from the description?
- Can the skill be evaluated with a smoke prompt?
- Does it avoid broad encyclopedia behavior?
- Does it separate drafting or summarization from authority to act?
- Does it state what information is missing when inputs are incomplete?

## Human Review

Human review is required whenever an output affects:

- lane closure or reopening
- responder deployment
- traveler-facing public messaging
- evacuation or detour instructions
- tunnel ventilation or fire response
- weather closure or restriction decisions
- legal, enforcement, or liability-sensitive content
