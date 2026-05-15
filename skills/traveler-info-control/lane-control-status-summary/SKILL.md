---
name: lane-control-status-summary
description: Summarize lane-control status from operator notes, gantry states, lane-use signals, or closure logs. Use for internal status awareness and handoff.
---

# Lane Control Status Summary

## scenario_tags

- lane-control
- status
- traveler-info-control

## inputs

- facility and direction
- gantry or segment identifiers
- lane-control states
- time active
- reason for control state
- planned next check

## outputs

Return:

- facility
- direction
- active_controls
- affected_lanes
- reason
- time_status
- verification_needed

## checklist

1. Separate active from planned controls.
2. List each affected lane and displayed state.
3. Identify stale, conflicting, or missing state information.
4. Require review before any control change.

## source_basis

- MUTCD
- Agency lane-control SOPs when provided

## human_review_required

Required before any lane-control activation, deactivation, or traveler-facing update.

## examples

Input: `I-5 SB gantry 22: lane 1 red X, lanes 2-4 green arrows, crash response at MP 109, active since 08:42.`

Output:

```yaml
facility: I-5
direction: southbound
active_controls:
  - gantry: 22
    lane_1: red X
    lanes_2_to_4: green arrows
affected_lanes:
  - lane 1 closed
reason: crash response at MP 109
time_status: active since 08:42
verification_needed:
  - confirm field condition still requires lane 1 closure
```

## non_trigger_examples

- Request to draft a detour advisory.
- Request to summarize work-zone phasing.

## eval_checks

- Does it separate displayed status from recommended action?
- Does it identify affected lanes clearly?
- Does it flag verification needs?
