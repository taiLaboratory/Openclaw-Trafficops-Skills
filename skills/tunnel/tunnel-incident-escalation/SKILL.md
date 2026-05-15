---
name: tunnel-incident-escalation
description: Prepare a tunnel incident escalation note from operator observations, alarms, CCTV notes, lane impacts, smoke/fire indicators, ventilation status, and responder updates.
---

# Tunnel Incident Escalation

## scenario_tags

- tunnel
- incident
- escalation
- smoke-fire

## inputs

- tunnel name and bore/tube
- location within tunnel
- incident type
- smoke, fire, stopped vehicle, crash, or pedestrian indicators
- lane impact
- ventilation or alarm status if known
- responder status

## outputs

Return:

- tunnel
- incident_summary
- escalation_level: `monitor`, `notify`, `urgent`, or `critical`
- operational_concerns
- notifications_needed
- missing_information

## checklist

1. Prioritize life safety, smoke/fire, ventilation, evacuation, and lane impact.
2. Treat smoke, fire, stopped traffic in tunnel, pedestrians, and disabled ventilation as escalation drivers.
3. Do not command ventilation or closure actions; note review needs.
4. Capture missing information that affects tunnel response.

## source_basis

- FHWA Tunnel Library
- FHWA TOMIE and NTIS-related tunnel operations materials

## human_review_required

Always required for escalation, tunnel closure, ventilation actions, evacuation support, and public messaging.

## examples

Input: `North tube, disabled bus in right lane near mid-tunnel, smoke not visible, ventilation normal, police notified, traffic slowing.`

Output:

```yaml
tunnel: north tube
incident_summary: disabled bus in right lane near mid-tunnel with slowing traffic
escalation_level: notify
operational_concerns:
  - confined facility
  - right lane blocked
  - traffic slowing inside tunnel
notifications_needed:
  - tunnel operator supervisor
  - law enforcement
  - service patrol or tow coordination
missing_information:
  - passenger status
  - exact ventilation mode confirmation
  - estimated clearance time
```

## non_trigger_examples

- Open-road shoulder disablement outside a tunnel.
- Routine tunnel inspection finding with no active operational incident.

## eval_checks

- Does it treat tunnel-specific risks as escalation drivers?
- Does it avoid commanding ventilation or closure actions?
- Does it list missing life-safety information?
