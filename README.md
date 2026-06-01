#  HFCU Federated Semantic Model, Executive BI, and Analytics Agent (Project 5)

**Status:** scaffolded; not yet started.

Project 5 of the [HFCU Analytics Portfolio](https://github.com/jose-sambade/hfcu-analytics-portfolio).
Demonstrate the central thesis of the OSI standard: that
business semantics should be authored once, governed centrally, and consumed
consistently across BI, analytics, and AI tools.

See [`PROJECT_CHARTER.md`](./PROJECT_CHARTER.md) for the full scope, including:

- Stakeholders (CEO, Chief Strategy Officer, Board Committees)
- CAP Essentials domain coverage
- OSI v1.0 semantic-layer deliverables
- Tentative 14–16 week schedule
- Dual-cloud deployment plan (AWS + Azure, paired with teardown discipline)

## Repository structure

This repo follows the HFCU portfolio convention:
```
hfcu-federated-analytics/
├── README.md             ← this file
├── PROJECT_CHARTER.md    ← scope, methodology, schedule
├── problem-framing/      ← business case (CAP Domains I & II)
├── data/                 ← raw, processed, and synthetic enrichment
├── notebooks/            ← EDA, preprocessing, modeling
├── semantic/             ← OSI v1.0 YAML files
├── reports/              ← findings summary (CAP VI)
├── models/               ← model notes (CAP V)
├── deployments/          ← AWS and Azure follow-up sessions
└── depth-prompts/        ← future-work prompts to revisit this project
```