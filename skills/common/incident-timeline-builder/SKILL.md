---
name: incident-timeline-builder
description: Build a clean chronological incident timeline from unordered logs, CAD notes, radio snippets, sensor alerts, and operator updates. Use as a common utility for reports, handoffs, and after-action review.
---

# Incident Timeline Builder

## scenario_tags

- incident
- timeline
- reporting
- common

## inputs

- unordered notes or logs
- timestamps
- source labels if available
- event descriptions
- corrections or superseding updates

## outputs

Return:

- timeline
- unresolved_time_conflicts
- inferred_sequence_notes
- missing_key_times

## steps

1. Extract timestamps and normalize them when possible.
2. Sort events chronologically.
3. Preserve source attribution if provided.
4. Mark unclear or conflicting times rather than resolving silently.
5. Identify missing key milestones such as detection, verification, responder arrival, lane closure, clearance, and reopening.

## source_basis

- Project skill-engineering conventions
- Traffic operations reporting practice

## human_review_required

Required before official reports, legal records, after-action reviews, or public release.

## examples

Input: `08:31 CCTV confirms crash. 08:27 CAD call entered. 08:45 fire arrived. 08:40 right lane closed.`

Output:

```yaml
timeline:
  - time: 08:27
    event: CAD call entered
  - time: 08:31
    event: CCTV confirms crash
  - time: 08:40
    event: right lane closed
  - time: 08:45
    event: fire arrived
unresolved_time_conflicts: []
inferred_sequence_notes: []
missing_key_times:
  - incident clearance
  - roadway reopening
```

## non_trigger_examples

- Request to classify incident severity only.
- Request to draft a traveler advisory only.

## eval_checks

- Does it preserve all events?
- Does it sort by time?
- Does it flag missing key milestones?
