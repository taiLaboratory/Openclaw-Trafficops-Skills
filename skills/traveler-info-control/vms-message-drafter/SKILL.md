---
name: vms-message-drafter
description: Draft concise variable message sign text for lane blockage, closure, detour, weather, or work-zone conditions. Use when traveler-facing VMS wording is needed for human review.
---

# VMS Message Drafter

## scenario_tags

- traveler-message
- vms
- lane-control
- advisory

## inputs

- location
- direction
- incident or condition
- lane or ramp impact
- recommended action if approved
- message length or panel constraints if known

## outputs

Return:

- message_option_primary
- message_option_alternate
- review_notes
- do_not_publish_until

## steps

1. Use short, direct traveler wording.
2. Put location and impact before advice.
3. Avoid unconfirmed cause, injury, blame, or emergency details.
4. Include an alternate if the condition is uncertain.
5. Mark the message for human review.

## source_basis

- MUTCD
- Agency VMS message libraries when provided

## human_review_required

Always required before public display or device activation.

## examples

Input: `I-70 EB after Exit 52, two right lanes blocked by crash, use left lanes.`

Output:

```yaml
message_option_primary:
  - I-70 EB
  - AFTER EXIT 52
  - 2 RIGHT LANES BLOCKED
  - USE LEFT LANES
message_option_alternate:
  - I-70 EB
  - CRASH AFTER EXIT 52
  - EXPECT DELAYS
review_notes:
  - confirm sign character limits and agency abbreviation rules
do_not_publish_until:
  - lane impact is operator-confirmed
  - supervisor or authorized operator approves
```

## non_trigger_examples

- Request to classify incident severity.
- Request to create an internal-only responder checklist.

## eval_checks

- Is the message short and traveler-oriented?
- Does it avoid unconfirmed details?
- Does it require human approval?
