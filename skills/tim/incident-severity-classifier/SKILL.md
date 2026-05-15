---
name: incident-severity-classifier
description: Classify traffic incident operational severity from lane impact, injuries, responder needs, queue length, hazardous conditions, and duration risk. Use for internal triage, not final command decisions.
---

# Incident Severity Classifier

## scenario_tags

- incident
- severity
- escalation
- tim

## inputs

- incident type
- lane and shoulder blockage
- injuries or entrapment
- hazardous material, fire, smoke, or spill indicators
- responder status
- queue length or travel-time impact
- expected duration if known

## outputs

Return:

- severity_level: `minor`, `moderate`, `major`, or `critical`
- rationale
- escalation_triggers
- missing_information

## checklist

1. Treat full closures, injuries, fire, hazmat, tunnel incidents, and prolonged blockage as higher severity.
2. Treat shoulder-only or no-lane-impact incidents as lower severity unless safety risk is high.
3. Consider secondary crash risk from queue length or poor visibility.
4. Mark missing information instead of guessing.

## source_basis

- FHWA Traffic Incident Management
- Agency-specific severity matrices when provided

## human_review_required

Always required before resource dispatch, public messaging, emergency escalation, or official severity logging.

## examples

Input: `Disabled truck on shoulder, no lane blocked, service patrol requested.`

Output:

```yaml
severity_level: minor
rationale: shoulder incident with no confirmed lane blockage or injury
escalation_triggers:
  - vehicle moves into travel lane
  - queue develops
  - responder safety concern reported
missing_information:
  - exact location
```

## non_trigger_examples

- Request to draft an after-action report.
- Request to generate a detour plan.

## eval_checks

- Does severity align with lane impact and safety risk?
- Does it avoid making final authority decisions?
- Does it state missing critical inputs?
