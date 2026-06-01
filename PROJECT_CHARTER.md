# Project 5 Charter — HFCU Federated Semantic Model, Executive BI, and Analytics Agent

**Repo (to be created).** `hfcu-federated-analytics`
**Charter version.** v1.0 — locked
**Charter date.** May 2026
**Course charter this project follows.** Session Zero v3
**Project status.** Selected; not yet started (begins ~week 9 of P4)

---

## 1. Business scenario

HFCU now has four production analytics assets — the fraud detection system
(P1), the attrition prediction service with feature store and drift monitoring
(P2), the member-service RAG (P3), and the persona segmentation (P4) — each
serving a different department and each speaking its own dialect of
"member," "transaction," "balance," and "engagement." The CEO, who consumes
outputs from all four, has noticed that the same metric is calculated three
different ways across departments. The Board's quarterly analytics packet
contains numbers that are individually correct but collectively inconsistent.

The CEO has asked for two things: (1) one canonical semantic layer that every
analytics consumer in the credit union pulls from, ending the metric-drift
problem at its source; and (2) an executive consumption surface — a dashboard
plus a conversational analytics agent — that demonstrates the canonical
semantics actually serve real business questions.

This is the capstone project. It is the only project in the portfolio that
takes prior projects' outputs as its primary inputs. It is also the project
that, by design, demonstrates the central thesis of the OSI standard: that
business semantics should be authored once, governed centrally, and consumed
consistently across BI, analytics, and AI tools.

## 2. Stakeholders

| Role | Stake |
|---|---|
| **CEO** | Primary owner; signs off on canonical semantics and dashboard |
| **Board (Audit & Risk Committee)** | Consumes the dashboard quarterly; cares about consistency |
| **Chief Strategy Officer** | Operational owner; feeds strategic-planning workflows |
| **All prior project stakeholders** (CRO, VP MX, COO) | Affected: their metrics get reconciled into one canonical source |
| **Data / Analytics Lead** | Same person from P2, P3, P4; owns the federated semantic model going forward |

## 3. Business questions to answer

1. Can metrics defined in any of the four prior projects be reconciled into one canonical set without breaking any individual project's needs?
2. Do the cross-project relationships (P1 ↔ P2 ↔ P4 in particular) produce intuitive joins that real analysts can use?
3. Does the executive dashboard, sourced entirely from the federated semantic layer, tell a coherent story across the credit union?
4. Can a Claude-powered analytics agent, grounded only in the federated OSI model, correctly answer cross-project natural-language questions?
5. What governance does HFCU need around future changes to the canonical semantics?

## 4. Three failure modes specific to capstone work

P1 through P4 each had a clear cost-asymmetry story. P5's risks are different
in shape — closer to the "operationally useless segmentation" failure mode
from P4 than to false-positive/false-negative tradeoffs.

| Failure mode | What it looks like | Cost |
|---|---|---|
| **Cosmetic federation** | YAMLs technically merge but don't actually share meaning; nothing reconciles | Capstone reads as a paste-job; portfolio coherence claim collapses |
| **Beautiful dashboard, hollow infrastructure** | Streamlit app looks great but doesn't actually use the federated semantic layer | The OSI-first framing is undermined; dashboard could have been built without any of the prior work |
| **Agent that hallucinates over its semantics** | Analytics agent answers confidently but uses metrics inconsistently with their definitions | Same regulatory and trust risks from P3, magnified by cross-project scope |

The whole project is structured to make these failure modes visible and avoidable.

## 5. Data plan — derived federation, not new data

P5 introduces no new external dataset. Every input is an existing portfolio
artifact: the four prior projects' data, their OSI YAML files, and (for the
agent) the corpus from P3.

### 5.1 Federation inputs

| Source project | What P5 consumes |
|---|---|
| **P1 (Fraud)** | Transaction-grain dataset and OSI files (`datasets.yaml`, `metrics.yaml`) |
| **P2 (Attrition)** | Member-grain dataset, attrition risk scores, OSI files (5 YAML files) |
| **P3 (RAG)** | Document corpus metadata, RAG evaluation metrics, OSI files (5 YAML files) |
| **P4 (Personas)** | Member analytical view, persona assignments (5- and 7-cluster), OSI files (6 YAML files) |
| **DATA_INVENTORY.md** | Authoritative reference for what exists and how it relates |

### 5.2 Reconciliation work required

Every prior project authored its YAML files in isolation. Federation surfaces
the conflicts:

- Same field name, different definitions (e.g., `member_tenure_yrs` calculated as of different snapshot dates)
- Same metric name, different formulas (e.g., `attrition_rate` calculated over different windows)
- Same entity, different identifiers (member is `member_id` everywhere but referenced under different role names)
- Same dimension, different cardinality (`branch_code` consistent but `account_type` differs)

Reconciliation work is documented in an `OSI_RECONCILIATION_LOG.md` so future
analysts understand which decisions were made and why.

## 6. Three deliverables — methodology

### 6.1 Federated OSI semantic model

The headline deliverable. A single canonical YAML hierarchy assembled from
P1–P4 inputs, validated against OSI v1.0, and structured for cross-tool
consumption. Lives at `semantic-federated/` in the top-level
`hfcu-analytics-portfolio` repo (per Session Zero v3 §8) so it's accessible
to all five projects, not nested inside P5.

| File | Content |
|---|---|
| `federated_datasets.yaml` | All datasets across the four projects, with disambiguated names |
| `federated_metrics.yaml` | Canonical metric definitions; per-project metrics referenced as views |
| `federated_dimensions.yaml` | Canonical dimensions (member, branch, persona, doc_family, channel, time) |
| `federated_relationships.yaml` | Cross-project joins explicitly declared |
| `federated_contexts.yaml` | AI-agent context: synonyms, instructions, refusal rules, governance notes |
| `OSI_RECONCILIATION_LOG.md` | Documents every conflict found and how it was resolved |

### 6.2 Executive dashboard

Built on Streamlit. Sourced entirely from the federated semantic layer — every
data pull goes through a thin Python adapter that reads the OSI YAML and
fetches data accordingly, never directly from raw files. This discipline is
the proof that federation works.

Dashboard tabs:

| Tab | Content sourced from federated semantic layer |
|---|---|
| **Executive overview** | KPIs: total members, attrition rate, fraud loss YTD, member-service AI volume |
| **Member health** | Persona distribution, attrition risk by persona, fraud experience by persona |
| **Risk & compliance** | Fraud trends, attrition trends, RAG hallucination rate trend, drift alerts from P2 |
| **Operational** | Branch volumes, channel mix, member-service AI deflection rate |
| **Cross-cutting story** | "Fraud-experiencing members in the Affluent persona have 3× the attrition rate" — narrative pages |

Methodology note: this is descriptive analytics. CAP Domain VI heavy.

### 6.3 Analytics agent

Claude-powered conversational analytics surface. Architecture:

- **Grounding context:** the federated OSI model, loaded into the system prompt as structured context.
- **Tools available to the agent:** a metric-fetch tool that takes a metric name + filters and returns numerical results from the underlying data.
- **Query flow:** user asks natural-language question → agent interprets against semantic model → agent calls metric-fetch tool with appropriate parameters → agent presents result with citation back to OSI definition.
- **Guardrails:** refusal policy from P3 carries over; metric definitions cannot be overridden mid-conversation; sources of every number cited.

Eval set for the agent: ~50 cross-project questions covering single-metric retrieval, filtered metric retrieval, multi-metric synthesis, and "should refuse" cases (questions that require data outside the federated layer).

## 7. CAP Essentials domain coverage

| Phase | CAP Domain | What this project covers |
|---|---|---|
| 1. Business Understanding | I, II | The reconciliation problem; why canonical semantics matter |
| 2. Data Understanding | III | Inventory of what's in each prior project; conflict identification |
| 3. Data Preparation | III | The reconciliation work itself; OSI federation buildout |
| 4. Modeling | IV, V | Dashboard adapter design; agent architecture |
| 5. Evaluation | VI (planning) | End-to-end test: every dashboard pull and agent answer traces to canonical semantics |
| 6. Deployment | VI | AWS + Azure deployments of dashboard and agent |
| All phases — **strongest emphasis in the portfolio** | VII | Governance for canonical semantics; change-management workflow; the longest-running asset in the portfolio |

CAP Domain VII finally gets its full treatment. This is the project where
"who owns this artifact in 18 months and how does it stay correct" becomes
the dominant question.

## 8. New tooling specific to Project 5

| Tool | Role |
|---|---|
| **Streamlit** | Dashboard frontend |
| **Python OSI adapter** (custom) | Reads federated YAML, fetches underlying data, exposes a uniform query interface for dashboard and agent |
| **Anthropic SDK with tool use** | Claude agent with metric-fetch tool |
| **OSI validation script** | Validates federated YAML against v1.0 spec |
| **Pre-commit hooks** | Catches semantic-layer breakages on every commit going forward |

No new infrastructure beyond P3's stack.

## 9. Repository structure

```
hfcu-analytics-portfolio/                      ← Top-level repo gets richer
├── README.md
├── COURSE_CHARTER.md
├── DATA_INVENTORY.md
├── semantic-federated/                        ← P5's headline deliverable
│   ├── README.md
│   ├── federated_datasets.yaml
│   ├── federated_metrics.yaml
│   ├── federated_dimensions.yaml
│   ├── federated_relationships.yaml
│   ├── federated_contexts.yaml
│   ├── OSI_RECONCILIATION_LOG.md
│   └── adapter/                               ← Python OSI adapter library
│       ├── osi_adapter.py
│       └── tests/
│
hfcu-federated-analytics/                      ← P5's project repo
├── README.md
├── PROJECT_CHARTER.md
├── problem-framing/
│   └── business_case.md
├── dashboard/
│   ├── streamlit_app.py
│   ├── tabs/
│   ├── adapter_integration.md
│   └── screenshots/
├── analytics-agent/
│   ├── agent.py
│   ├── tools/
│   │   └── metric_fetch_tool.py
│   ├── system_prompt.md
│   ├── eval_set.jsonl
│   └── eval_results.md
├── governance/
│   ├── change_management.md                   ← How canonical semantics evolve
│   ├── ownership.md
│   └── deprecation_policy.md
├── notebooks/
│   ├── 01_inventory_and_conflicts.ipynb
│   ├── 02_federation_buildout.ipynb
│   ├── 03_adapter_validation.ipynb
│   └── 04_agent_eval.ipynb
├── reports/
│   └── findings_summary.md
├── deployments/
│   ├── aws/
│   │   ├── deploy.md
│   │   ├── infra/
│   │   └── teardown.md
│   └── azure/
│       ├── deploy.md
│       ├── infra/
│       └── teardown.md
└── depth-prompts/
    └── revisit_prompts.md
```

## 10. Tentative week-by-week schedule

P5 runs ~12–14 weeks (descriptive BI baseline + 2–3 weeks for the agent
capstone). Begins ~week 9 of P4 (so roughly week 33–35 of overall engagement).

| Weeks (P5-relative) | CRISP-DM Phase | Focus |
|---|---|---|
| 1 | 1. Business Understanding | The reconciliation problem; failure modes; governance framing |
| 2 | 2. Data Understanding | Inventory of all prior YAMLs; conflict identification log |
| 3–5 | 3. Data Preparation | Federation buildout; reconciliation decisions; validation |
| 6 | 3. Data Preparation (cont.) | Python OSI adapter library; tests |
| 7–8 | 4. Modeling — Dashboard | Streamlit dashboard; tabs through adapter; visual polish |
| 9–10 | 4. Modeling — Agent | Claude agent with metric-fetch tool; system prompt; eval set |
| 11 | 5. Evaluation | Agent eval; dashboard end-to-end trace verification; user testing simulation |
| 12 | 6. Deployment (planning) | Governance docs; deployment design |
| 13–14 | Project close + Portfolio polish | Findings, depth prompts, README, top-level portfolio README |
| Post | Cloud follow-ups (separate sessions) | AWS dashboard + agent · Azure dashboard + agent |

## 11. Definition of done

- [ ] Federated OSI YAML hierarchy validated against v1.0 spec
- [ ] OSI reconciliation log documenting every conflict and resolution
- [ ] Python OSI adapter library with tests
- [ ] Streamlit dashboard sourced exclusively through the adapter
- [ ] Analytics agent with metric-fetch tool
- [ ] Agent eval set (~50 cross-project questions) and results
- [ ] Governance docs: change management, ownership, deprecation
- [ ] Findings summary, README
- [ ] Depth prompts file
- [ ] **Top-level portfolio README** updated to reflect the complete portfolio narrative
- [ ] DATA_INVENTORY.md updated with the federated semantic model entries

## 12. Open questions deferred to coaching sessions

- Three projects calculate `attrition_rate` slightly differently. Which definition wins, and what happens to the projects that don't get their version chosen?
- The dashboard is built on the federated semantic layer. The agent is built on the federated semantic layer. What happens when the semantic layer needs to change?
- An executive asks the agent a question whose answer requires data outside the four prior projects. What should the agent do?

---

*Charter authored as part of the HFCU Analytics Portfolio coaching engagement.*
*Project 5 of 5 — capstone. Begins after Project 4's Phase 4 commences.*
