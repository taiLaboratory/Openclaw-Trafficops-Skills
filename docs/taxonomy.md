# Taxonomy

## Design Principle

This registry is organized by traffic operations workflow, not by perception task or transportation subdomain. A skill should correspond to a specific operator action, decision support artifact, or communication output.

## Categories

### tim

Traffic Incident Management workflows that help summarize incidents, assess severity, identify lane impacts, prepare response checklists, support quick clearance, reduce secondary crash risk, hand off shifts, and draft after-action material.

Primary source basis: FHWA Traffic Incident Management.

### traveler-info-control

Traveler information and traffic-control communication workflows, including variable message signs, traveler advisories, lane-control status, ramp closure notices, shoulder-use advisories, signal-retiming briefs, and operator log formatting.

Primary source basis: MUTCD and agency operating procedures.

### work-zone

Work-zone operations workflows for impact summaries, lane-closure coordination, phasing briefs, detour summaries, smart work-zone alerts, night operations checklists, public communication, and performance review.

Primary source basis: NOCoE and FHWA work-zone noteworthy practices.

### weather

Road-weather operations workflows for weather impact assessment, snow and ice operations, low-visibility advisories, flooding closures, hurricane evacuation traffic notes, high-wind vehicle advisories, and shift preparation.

Primary source basis: FHWA Road Weather Management Program.

### tunnel

Tunnel operations workflows for incident escalation, smoke/fire initial briefs, ventilation notes, lane-closure plans, evacuation support, reopening checks, and post-incident summaries.

Primary source basis: FHWA tunnel library, National Tunnel Inspection Program, and related tunnel operations materials.

### common

Reusable traffic operations utilities that are not tied to one domain: timeline building, location normalization, cross-agency notifications, structured reports, shift summaries, action extraction, human-review gates, and source citation wrappers.

Primary source basis: project skill-engineering rules and internal operating conventions.

## Scenario Tags

Use concise tags to support routing:

- `incident`
- `lane-blockage`
- `responder-safety`
- `quick-clearance`
- `traveler-message`
- `lane-control`
- `ramp-closure`
- `work-zone`
- `detour`
- `weather-impact`
- `snow-ice`
- `low-visibility`
- `flooding`
- `tunnel`
- `smoke-fire`
- `ventilation`
- `shift-handoff`
- `reporting`
- `human-review`

## Skill Scope Rules

- One skill should produce one primary artifact.
- A skill may call out upstream or downstream skills, but should not become an orchestrator.
- A skill should be triggerable from a short operator request.
- A skill must state when human review is required.
- Skills should not operate field devices or make final control decisions.
