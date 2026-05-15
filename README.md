# OpenClaw TrafficOps Skills

[![Skills](https://img.shields.io/badge/skills-50-brightgreen?style=for-the-badge)](registry.yaml)
[![Complete](https://img.shields.io/badge/complete-10-blue?style=for-the-badge)](skills/)
[![Categories](https://img.shields.io/badge/categories-6-orange?style=for-the-badge)](docs/taxonomy.md)
[![Platform](https://img.shields.io/badge/platform-OpenClaw%20%7C%20NanoClaw-purple?style=for-the-badge)](#installation)

Curated traffic operations skills for OpenClaw-style agents.

50 planned workflow skills · 10 Phase 1 completed skills · TIM · traveler information · work zones · road weather · tunnels · operations-center utilities

[English](README.md) | [中文](README_zh.md)

---

## Overview

OpenClaw TrafficOps Skills is a curated and skillized traffic operations library. It turns general-purpose agents into workflow-aware assistants for traffic incident management, traveler information, work-zone coordination, road-weather operations, tunnel operations, and common control-room tasks.

This repository is intentionally not a full traffic encyclopedia. V1 focuses on small, installable, searchable skills that produce operational artifacts such as triage summaries, lane blockage assessments, VMS message drafts, work-zone impact summaries, weather impact notes, tunnel escalation briefs, and incident timelines.

Each skill is a standalone module with a `SKILL.md` file. Complete skills include:

- triggerable descriptions
- scenario tags
- required inputs and outputs
- steps or checklists
- source basis
- human review requirements
- positive and non-trigger examples
- smoke eval checks

---

## Why This Exists

| Without traffic operations skills | With OpenClaw TrafficOps Skills |
| --- | --- |
| Generic incident summaries | Structured TIM triage summaries with unknowns and next update needs |
| Ad hoc lane impact notes | Lane, shoulder, ramp, and direction impact assessments |
| Overlong public messages | Short traveler-facing message drafts for human review |
| Unclear work-zone notes | Work-zone impact summaries with coordination needs |
| Weather comments without operations framing | Road-weather impact assessments with monitoring and escalation triggers |
| Tunnel incidents treated like open-road incidents | Tunnel escalation notes that surface ventilation, smoke/fire, and evacuation concerns |

---

## Installation

### Option 1: Clone the repository

```bash
git clone https://github.com/taiLaboratory/Openclaw-Trafficops-Skills.git
cd Openclaw-Trafficops-Skills
```

### Option 2: Install skills into a workspace

Copy all skills:

```bash
mkdir -p <your-workspace>/skills
cp -r skills/* <your-workspace>/skills/
```

Copy one category:

```bash
mkdir -p <your-workspace>/skills
cp -r skills/tim/* <your-workspace>/skills/
```

Copy selected skills:

```bash
mkdir -p <your-workspace>/skills
cp -r skills/tim/incident-triage-summary <your-workspace>/skills/
cp -r skills/traveler-info-control/vms-message-drafter <your-workspace>/skills/
cp -r skills/common/incident-timeline-builder <your-workspace>/skills/
```

### Option 3: Use the registry

Use [registry.yaml](registry.yaml) as the routing and discovery source. Registry entries include category, status, path, and scenario tags.

Status values:

- `complete`: usable Phase 1 skill
- `planned`: reserved skill slot for expansion
- `deprecated`: retained only for compatibility

---

## Repository Layout

```text
openclaw-trafficops-skills/
├── README.md
├── README_zh.md
├── registry.yaml
├── docs/
│   ├── taxonomy.md
│   ├── sources.md
│   ├── contribution-guide.md
│   └── quality-bar.md
├── skills/
│   ├── tim/
│   ├── traveler-info-control/
│   ├── work-zone/
│   ├── weather/
│   ├── tunnel/
│   └── common/
├── references/
└── evals/
```

---

## Skill Categories

| Category | Count | Phase 1 complete | Source basis | Examples |
| --- | ---: | ---: | --- | --- |
| `tim` | 12 | 4 | FHWA Traffic Incident Management | triage, severity, lane blockage, initial response |
| `traveler-info-control` | 8 | 2 | MUTCD | VMS drafts, lane-control status |
| `work-zone` | 8 | 1 | NOCoE and FHWA work-zone materials | work-zone impact summary |
| `weather` | 7 | 1 | FHWA Road Weather Management | weather impact assessment |
| `tunnel` | 7 | 1 | FHWA tunnel materials | tunnel incident escalation |
| `common` | 8 | 1 | project skill-engineering rules | incident timeline builder |
| Total | 50 | 10 | mixed | registry-backed skill library |

---

## Completed Phase 1 Skills

| Skill | Category | What it does |
| --- | --- | --- |
| [incident-triage-summary](skills/tim/incident-triage-summary/) | `tim` | Creates first-pass incident triage summaries from raw notes |
| [incident-severity-classifier](skills/tim/incident-severity-classifier/) | `tim` | Classifies operational severity for internal triage |
| [lane-blockage-assessment](skills/tim/lane-blockage-assessment/) | `tim` | Structures lane, shoulder, ramp, and direction impacts |
| [initial-response-checklist](skills/tim/initial-response-checklist/) | `tim` | Produces early incident response checklists |
| [vms-message-drafter](skills/traveler-info-control/vms-message-drafter/) | `traveler-info-control` | Drafts concise VMS message options for human review |
| [lane-control-status-summary](skills/traveler-info-control/lane-control-status-summary/) | `traveler-info-control` | Summarizes active lane-control status |
| [work-zone-impact-summary](skills/work-zone/work-zone-impact-summary/) | `work-zone` | Summarizes work-zone mobility, safety, and coordination impacts |
| [weather-impact-assessment](skills/weather/weather-impact-assessment/) | `weather` | Assesses road-weather operational impacts |
| [tunnel-incident-escalation](skills/tunnel/tunnel-incident-escalation/) | `tunnel` | Prepares tunnel incident escalation notes |
| [incident-timeline-builder](skills/common/incident-timeline-builder/) | `common` | Builds chronological incident timelines from unordered notes |

---

## Planned Registry

The full v1 registry reserves 50 focused skill slots:

- `tim`: 12 skills
- `traveler-info-control`: 8 skills
- `work-zone`: 8 skills
- `weather`: 7 skills
- `tunnel`: 7 skills
- `common`: 8 skills

See [registry.yaml](registry.yaml) for the complete machine-readable list.

---

## Smoke Evals

Each category has a smoke eval CSV under [evals/](evals/). These are not benchmark scores; they are routing and behavior checks for trigger quality.

| File | Purpose |
| --- | --- |
| [tim-smoke.csv](evals/tim-smoke.csv) | TIM routing prompts |
| [traveler-info-smoke.csv](evals/traveler-info-smoke.csv) | Traveler information and control prompts |
| [work-zone-smoke.csv](evals/work-zone-smoke.csv) | Work-zone routing prompts |
| [weather-smoke.csv](evals/weather-smoke.csv) | Road-weather prompts |
| [tunnel-smoke.csv](evals/tunnel-smoke.csv) | Tunnel operations prompts |
| [common-smoke.csv](evals/common-smoke.csv) | Reusable utility prompts |

---

## Source Basis

This repository maps skill categories to public operations source families:

- `tim`: FHWA Traffic Incident Management
- `traveler-info-control`: MUTCD
- `work-zone`: NOCoE Work Zone Best Practices and FHWA work-zone materials
- `weather`: FHWA Road Weather Management Program
- `tunnel`: FHWA Tunnel Library, NTIS, and TOMIE materials
- `common`: internal skill engineering and operations-center documentation practices

See [docs/sources.md](docs/sources.md) and [references/](references/) for links and notes.

---

## What This Repository Does Not Do

- It does not provide visual traffic perception benchmarks.
- It does not control field devices or dispatch resources.
- It does not replace agency SOPs, supervisor approval, or field command.
- It does not generate skills automatically in v1.
- It does not try to be a full transportation encyclopedia.

---

## Contributing

Start with [docs/quality-bar.md](docs/quality-bar.md) and [docs/contribution-guide.md](docs/contribution-guide.md).

New skills should be:

- small and workflow-specific
- easy to route from a short user request
- grounded in source families or agency SOPs
- explicit about human review
- covered by at least one smoke eval prompt

---

## Roadmap

### Phase 1

- Complete repository skeleton
- Write taxonomy, source, and quality docs
- Register first 50 skills
- Complete 10 high-priority skills
- Add smoke eval templates

### Phase 2

- Expand to 30 complete skills
- Add installation and retrieval helpers
- Add richer smoke eval coverage

### Phase 3

- Expand to 50 complete skills
- Clean names, tags, and descriptions
- Add demo workflow: incident summary -> lane closure note -> VMS message -> shift handoff

