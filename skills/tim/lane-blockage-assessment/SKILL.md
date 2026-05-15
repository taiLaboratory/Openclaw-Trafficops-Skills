---
name: lane-blockage-assessment
description: Convert incident notes into a structured lane, shoulder, ramp, and direction impact assessment. Use when operators need a clean operational view of what is blocked and what remains open.
---

# Lane Blockage Assessment

## scenario_tags

- incident
- lane-blockage
- roadway-impact
- tim

## inputs

- roadway and direction
- segment, milepost, cross street, or ramp
- lane descriptions
- shoulder status
- ramp or gore impacts
- time observed

## outputs

Return:

- facility
- direction
- location
- blocked_elements
- open_elements
- uncertainty
- follow_up_questions

## steps

1. Normalize roadway direction and location.
2. Identify travel lanes, shoulders, ramps, and gore areas separately.
3. Preserve uncertainty such as `reported`, `camera-confirmed`, or `unknown`.
4. Do not infer total closure unless all travel lanes are confirmed blocked.

## source_basis

- FHWA Traffic Incident Management
- Operations-center lane impact reporting conventions

## human_review_required

Required before lane-control activation, traveler-facing messages, or closure/reopening decisions.

## examples

Input: `I-95 NB at Exit 18, crash blocks left and center lanes, right lane open, left shoulder blocked by fire apparatus.`

Output:

```yaml
facility: I-95
direction: northbound
location: Exit 18
blocked_elements:
  - left lane
  - center lane
  - left shoulder
open_elements:
  - right lane
uncertainty: none stated
follow_up_questions:
  - confirm if ramp movements are affected
```

## non_trigger_examples

- Request to produce a public advisory. Use traveler information skills.
- Request to classify incident severity only.

## eval_checks

- Does it distinguish lanes from shoulders?
- Does it avoid unconfirmed full-closure language?
- Does it preserve uncertainty?
