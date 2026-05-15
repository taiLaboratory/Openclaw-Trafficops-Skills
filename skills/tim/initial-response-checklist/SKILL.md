---
name: initial-response-checklist
description: Produce an initial traffic incident response checklist for operations-center use from early incident information. Use during first awareness before conditions are fully confirmed.
---

# Initial Response Checklist

## scenario_tags

- incident
- response
- checklist
- tim

## inputs

- initial incident report
- location and direction
- apparent roadway impact
- known hazards
- available camera or sensor information
- agencies already notified

## outputs

Return an ordered checklist grouped by:

- verify
- notify
- protect
- manage_traffic
- update

## checklist

1. Verify location, direction, and lane impact.
2. Check camera, detector, probe, or responder confirmation if available.
3. Confirm responder notifications and access route needs.
4. Identify immediate traveler information or lane-control needs for review.
5. Schedule the next update interval.

## source_basis

- FHWA Traffic Incident Management
- Local agency SOPs when supplied

## human_review_required

Required before any action that changes traffic control, dispatches resources, or issues public information.

## examples

Input: `Report of overturned vehicle on SR-12 WB near River Rd, unknown injuries, possible two lanes blocked.`

Output:

```yaml
verify:
  - confirm exact location and direction
  - confirm number of lanes blocked
  - check for injuries, fire, spill, or entrapment
notify:
  - confirm law, fire, EMS, and DOT response status
protect:
  - assess responder access and queue protection needs
manage_traffic:
  - prepare lane-control or advisory draft for supervisor review
update:
  - request next field update within 10 minutes
```

## non_trigger_examples

- Request for final reopen authorization.
- Request for a post-incident report.

## eval_checks

- Does the checklist fit an early incident phase?
- Does it separate verification from action?
- Does it include missing critical information?
