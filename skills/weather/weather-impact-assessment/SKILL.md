---
name: weather-impact-assessment
description: Assess traffic operations impacts from weather reports, forecasts, road sensor notes, or field observations. Use for internal shift planning and advisory preparation.
---

# Weather Impact Assessment

## scenario_tags

- weather-impact
- operations
- advisory
- shift-prep

## inputs

- weather condition or forecast
- affected roadway segments
- timing and duration
- pavement or visibility status
- known restrictions or closures
- field observations

## outputs

Return:

- weather_condition
- affected_area
- likely_operational_impacts
- monitoring_needs
- traveler_information_needs
- escalation_triggers

## checklist

1. Separate observed conditions from forecasts.
2. Identify direct roadway impacts such as visibility, traction, flooding, wind restrictions, or closures.
3. List monitoring needs and thresholds.
4. Draft advisory needs only for human review.

## source_basis

- FHWA Road Weather Management Program

## human_review_required

Required before closure, restriction, public advisory, or resource deployment decisions.

## examples

Input: `Dense fog forecast 04:00-08:00 on I-81 mountain segment, visibility may drop below 500 ft, crash history in corridor.`

Output:

```yaml
weather_condition: dense fog forecast
affected_area: I-81 mountain segment
likely_operational_impacts:
  - reduced visibility
  - increased crash risk during morning travel
monitoring_needs:
  - visibility sensors
  - CCTV at known fog pockets
  - crash and speed reports
traveler_information_needs:
  - prepare low-visibility advisory for review
escalation_triggers:
  - visibility below agency threshold
  - multi-vehicle incident
  - speed collapse or queue formation
```

## non_trigger_examples

- Request to identify pavement damage from an image.
- Request to write a construction phasing brief with no weather component.

## eval_checks

- Does it separate forecast from observed condition?
- Does it identify traffic operations impacts?
- Does it include monitoring and escalation triggers?
