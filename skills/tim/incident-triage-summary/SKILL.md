---
name: incident-triage-summary
description: Create a concise traffic incident triage summary from raw operator notes, CAD fragments, or radio-log text. Use when an operations user needs a first-pass incident summary for awareness, escalation, or handoff.
---

# Incident Triage Summary

## scenario_tags

- incident
- triage
- summary
- tim

## inputs

- raw incident notes
- location and direction if known
- incident type if known
- lane or shoulder impact if known
- responder status if known
- time stamps if available

## outputs

Return a short structured summary with:

- incident_type
- location
- current_impact
- responder_status
- traveler_impact
- unknowns
- recommended_next_update

## steps

1. Extract confirmed facts from the input.
2. Separate confirmed facts from assumptions.
3. Summarize roadway impact before background detail.
4. List unknowns that matter for response or public information.
5. Keep the output short enough for control-room scanning.

## source_basis

- FHWA Traffic Incident Management
- Internal traffic operations reporting conventions

## human_review_required

Required before external distribution, escalation decisions, lane control, dispatch, or public messaging.

## examples

Input: `Crash reported I-80 EB near MP 44, two right lanes blocked, fire and law en route, queue building past Exit 42.`

Output:

```yaml
incident_type: crash
location: I-80 EB near MP 44
current_impact: two right lanes blocked
responder_status: fire and law enforcement en route
traveler_impact: queue reported past Exit 42
unknowns:
  - injuries
  - estimated clearance time
recommended_next_update: confirm responder arrival, injury status, and lane reopening estimate
```

## non_trigger_examples

- Request to draft a VMS message only. Use `vms-message-drafter`.
- Request to classify severity only. Use `incident-severity-classifier`.

## eval_checks

- Does it preserve confirmed facts without inventing details?
- Does it identify location and lane impact when present?
- Does it list operational unknowns?
- Is it concise and structured?
