---
name: work-zone-impact-summary
description: Summarize expected or observed work-zone impacts on lanes, mobility, safety, traveler information, and coordination needs. Use for planning, coordination calls, and shift awareness.
---

# Work Zone Impact Summary

## scenario_tags

- work-zone
- impact
- lane-closure
- coordination

## inputs

- project or permit identifier
- location and direction
- closure schedule
- lane, shoulder, ramp, or pedestrian impacts
- expected queues or delay
- traffic control notes
- public communication status

## outputs

Return:

- work_zone_scope
- traffic_impacts
- safety_considerations
- traveler_information_needs
- coordination_needs
- open_questions

## steps

1. Identify where and when work affects traffic.
2. Separate planned restrictions from observed impacts.
3. Capture coordination needs with construction, maintenance, enforcement, and traveler information.
4. Note public communication gaps.

## source_basis

- NOCoE Work Zone Best Practices
- FHWA Work Zone Noteworthy Practices

## human_review_required

Required before approving closures, public notices, detours, or traffic-control changes.

## examples

Input: `Bridge deck work on US-50 EB, 9 PM-5 AM, right two lanes closed, ramp from 7th St closed, expected 20 min delay.`

Output:

```yaml
work_zone_scope: bridge deck work on US-50 EB, 9 PM to 5 AM
traffic_impacts:
  - right two lanes closed
  - 7th St entrance ramp closed
  - expected delay up to 20 minutes
safety_considerations:
  - night work
  - merge area approaching closure
traveler_information_needs:
  - ramp closure notice
  - overnight lane closure advisory
coordination_needs:
  - confirm enforcement support
  - confirm detour signing for ramp closure
open_questions:
  - queue monitoring threshold
```

## non_trigger_examples

- Request to classify a crash severity.
- Request to draft a tunnel smoke/fire brief.

## eval_checks

- Does it separate schedule, lane impacts, and coordination needs?
- Does it include traveler information needs?
- Does it avoid approving the closure?
