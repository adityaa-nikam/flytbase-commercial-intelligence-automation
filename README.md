# FlytBase Commercial Intelligence & Deployment Proposal System

> **Research-led GTM systems architecture, qualification pipeline, unit-economics simulation, and Solutions Engineering brief framework for enterprise autonomous drone operations.**

[![Repo Type](https://img.shields.io/badge/Type-Architecture_%26_Research_Blueprint-0A66C2)](#repository-navigation)
[![Pipeline](https://img.shields.io/badge/Pipeline-7_Stages_(0--6)-1F883D)](#7-stage-qualification--proposal-pipeline)
[![Schemas](https://img.shields.io/badge/Schemas-JSON_Schema_2020--12-6E40C9)](#data-contracts--verification-policy)
[![Governance](https://img.shields.io/badge/Governance-Evidence--First_%26_Human--Gated-D97706)](#governance-compliance--review-gates)

---

## Executive Summary

Enterprise outbound and pre-sales workflows commonly fail in one of two ways: either they burn enrichment and LLM budgets on unqualified accounts, or they generate plausible-sounding technical proposals containing unverified hardware, integration, compliance, and ROI claims.

This repository defines an end-to-end **Commercial Intelligence & Deployment Proposal System** designed around a strict operating principle:

> **Deterministic filtering first → evidence-backed classification second → late-stage contact enrichment → proposal synthesis last → mandatory human approval before external use.**

Rather than optimizing for raw lead volume, the architecture optimizes for **verified opportunity quality**, **auditable unit economics**, and **technically defensible Solutions Engineering briefs** across five capital-intensive industrial verticals.

### Key Architectural Highlights

| Dimension | Design Choice | Grounded Artifact |
|---|---|---|
| **Funnel Cost Discipline** | Rejects non-fits deterministically before LLM calls and defers paid contact enrichment to Stage 5 (`$15.50` modeled lean tool spend vs. `$610.01` naive path per 1,000 raw records) | [`docs/04-unit-economics.md`](docs/04-unit-economics.md) |
| **Epistemic & Citation Rigor** | Classifies every product, hardware, integration, regulatory, and ROI statement across 7 explicit verification statuses tied to an auditable Evidence Register | [`docs/06-verification-and-evidence-policy.md`](docs/06-verification-and-evidence-policy.md) |
| **Contract-First Data Model** | Enforces strict `JSON Schema (draft/2020-12)` contracts (`additionalProperties: false`) for canonical accounts, scoring components, review gates, and proposals | [`schemas/`](schemas/account-record.schema.json) |
| **Multi-Vertical Solutioning** | Maps operational site signals to structured hardware, fleet, analytics, integration, KPI, and discovery hypotheses across 5 enterprise verticals | [`docs/01-industry-deployment-matrix.md`](docs/01-industry-deployment-matrix.md) |
| **Human-in-the-Loop Governance** | Requires 5 specialized sign-offs (Research, Solutions Engineering, Security/Privacy, Regulatory/Ops, Commercial) and defines pilot exit criteria before scaling | [`docs/05-operational-governance.md`](docs/05-operational-governance.md) |

> **Scope & Status Notice:** This repository is a **research and systems design blueprint**, not a live production system. All funnel yields, vendor unit prices (November 2026 draft snapshot), and deployment pairings are explicitly documented as **modeling assumptions and starting hypotheses** requiring primary-source verification and pilot calibration before commercial use.

---

## System Architecture

The architecture separates **orchestration**, **canonical state**, **ephemeral search/fetch caching**, and **versioned decision logic** so that every stage is idempotent, auditable, and cost-bounded.

```mermaid
flowchart TD
    A["Raw Directories & Account Lists<br/>(1,000 records / modeled batch)"] --> S0["Stage 0: Ingestion, Dedup & Exclusions<br/>Domain normalization, suppression, partner/competitor blocklist"]
    S0 -->|"750 records (25% modeled exclusion)"| S1["Stage 1: Targeted Search Discovery<br/>Domain-scoped vertical queries + TTL cache"]
    S1 -->|"Up to 750 cached queries"| S2["Stage 2: Selective Fetch & Extraction<br/>Allowlisted pages + boilerplate strip + 15% JS fallback"]
    S2 -->|"750 extracted records"| S3["Stage 3: Deterministic Qualification Gate<br/>Versioned positive/negative signal dictionaries"]
    S3 -->|"375 candidates (50% modeled rejection)"| S4["Stage 4: Economy-Model Classification<br/>Strict JSON output, explainable 0-100 score, evidence IDs"]
    S4 -->|"150 qualified accounts (40% modeled pass)<br/>125 Tier-B | 25 Tier-A"| S5["Stage 5: Late-Stage Contact Enrichment<br/>Lawful-basis check, tiered credit pacing, suppression"]
    S4 -->|"25 Tier-A accounts"| S6["Stage 6: Tier-A Proposal Synthesis<br/>10-section Solutions Engineering brief draft"]
    S5 -->|"300 decision-maker records"| H
    S6 -->|"Up to 25 draft briefs"| H{"5-Gate Human Approval<br/>Research | SE | Security | Reg/Ops | Commercial"}
    H -->|Approved| CRM["Approved CRM & Outreach Activation"]
    H -->|Rejected / Needs Discovery| HOLD["Audit Log & Discovery Queue"]

    subgraph Infrastructure["Reference Data & Orchestration Plane"]
        DB[("Postgres / Supabase<br/>Canonical state & audit log")]
        OBJ[("Object Storage<br/>Page snapshots & artifacts")]
        CACHE[("TTL Cache<br/>Search & normalized text")]
        ORCH["n8n Orchestration<br/>Retries, rate limits & routing"]
        GIT["Git<br/>Schemas, rules & eval fixtures"]
    end
```

### Core Reliability & Engineering Controls

- **Idempotency & Auditability:** Processing keyed by normalized domain and source record; every state transition records actor, timestamp, reason, and prior state; manual overrides remain auditable ([`docs/03-pipeline-architecture.md`](docs/03-pipeline-architecture.md)).
- **Resilience & Cost Caps:** Explicit retry budgets, dead-letter handling, per-vendor/per-domain rate limits, configurable fetch allowlists, robots/terms compliance, and configurable LLM token budgets.
- **No Silent Deletion:** Excluded or suppressed entities are preserved with rule versions and review cadences to prevent re-ingestion or accidental outreach ([`pipeline/stage-0-ingestion-dedup-exclusions.md`](pipeline/stage-0-ingestion-dedup-exclusions.md)).

---

## 7-Stage Qualification & Proposal Pipeline

| Stage | Name | Primary Objective | Modeled Batch Flow | Key Control / Safeguard | Specification |
|---:|---|---|---:|---|---|
| **0** | Ingestion, Dedup & Exclusions | Canonicalize orgs/domains and suppress partners, competitors, and opt-outs | `1,000` → `750` | Configurable TTL; subsidiary protection; exact rule & reason logging | [`stage-0`](pipeline/stage-0-ingestion-dedup-exclusions.md) |
| **1** | Targeted Search Discovery | Surface relevant public operational evidence without broad crawling | Up to `750` queries | Domain-restricted vertical queries cached by domain + query version + date | [`stage-1`](pipeline/stage-1-search-discovery.md) |
| **2** | Selective Fetch & Extraction | Retrieve high-signal pages and strip HTML noise | `750` domains (`15%` fallback) | Page allowlist (`services`, `industries`, `projects`, etc.), timeouts, no auth bypass | [`stage-2`](pipeline/stage-2-fetch-and-extraction.md) |
| **3** | Deterministic Qualification Gate | Eliminate non-enterprise / consumer fits before LLM spend | `750` → `375` | Versioned weighted rules; text-span provenance; human override support | [`stage-3`](pipeline/stage-3-deterministic-qualification.md) |
| **4** | Economy-Model Classification | Produce explainable `0–100` ICP scores and use-case hypotheses | `375` → `150` (`25` Tier-A) | Strict JSON schema; unsupported fields marked `unknown`; model/prompt versioning | [`stage-4`](pipeline/stage-4-economy-llm-classification.md) |
| **5** | Late-Stage Contact Enrichment | Reveal decision-makers only for reviewed, qualified accounts | `150` accounts → `300` contacts | Tiered reveal (Tier-B email-only; Tier-A email+mobile only when justified); opt-out checks | [`stage-5`](pipeline/stage-5-contact-enrichment.md) |
| **6** | Tier-A Proposal Synthesis | Draft structured deployment briefs for Solutions Engineering review | Up to `25` drafts | Zero invented compatibility/ROI; unknowns become discovery questions; 5-gate sign-off | [`stage-6`](pipeline/stage-6-proposal-synthesis.md) |

---

## Industry Deployment Hypothesis Matrix

[`docs/01-industry-deployment-matrix.md`](docs/01-industry-deployment-matrix.md) translates prospect operational signals into structured five-layer architectural hypotheses—explicitly separating **initial hypotheses** from **validation requirements** and **discovery questions**:

| Enterprise Vertical | Hardware & Dock Hypothesis | Fleet / Security / Mission Layer | Analytics / Agent Hypothesis | Downstream Integration Targets | Primary KPI Hypothesis (Requires Baseline) |
|---|---|---|---|---|---|
| **Mining & Aggregates** | Fixed dock (`DJI Dock 2 / 3`) + mapping aircraft (`Matrice 3D / 4D RTK`) | Terrain-aware grid & repeatable 3D missions | Mining Site Management Agent (`20–30s` sampling hypothesis) | Strayos, Pix4D (volumetrics & site models) | Move selected volumetric surveys from bi-weekly to daily; faster haul-road issue triage |
| **Oil, Gas & Refining** | Dock-based aircraft + thermal/visual payload (gas-sensing only if certified) | On-prem / restricted-network deployment mapped to policy | Refinery Inspection Agent (`10–15s` thermal anomaly workflows) | Alarm, log & maintenance handoff workflows | Faster thermal/visual anomaly triage; fewer manual inspections in hazardous areas |
| **Electric Utilities & Solar** | Multi-site dock footprint across substations, lines, and solar sites | One-to-many fleet ops with scheduled & exception dispatch | Utility / Solar Farm Agent (`15–30s` sweep cadence) | UTM, detect-and-avoid, GIS, EAM, photogrammetry | Faster post-storm triage; evaluate substitutability of selected helicopter sorties |
| **Critical Infrastructure & Security** | Dock-based aircraft with approved payloads (e.g., spotlight/speaker) | Unified operational view integrated with alarms & CCTV/VMS | General Security Agent (`5–10s` sampling + live search) | Genetec, Milestone (alarm & live-stream workflows) | Reduce alarm-to-visual-verification time across selected patrol zones |
| **Maritime Ports & Transport** | Fixed berth dock or approved mobile/vehicle-mounted deployment | Scheduled berth/corridor missions with geofencing | Maritime / Rail / Highway Agent (`10–20s` sampling) | AIS, maritime traffic, VMS, transport analytics, UTM | Improve berth/corridor monitoring and compliance evidence; faster event verification |

Every generated Tier-A brief follows a standardized **10-section Solutions Engineering structure** defined in [`docs/02-proposal-generation-workflow.md`](docs/02-proposal-generation-workflow.md):
`Account Snapshot` → `Why This Account` → `Problem Hypothesis` → `Proposed Architecture` → `Site Assumptions` → `Value Hypothesis` → `Risks & Unknowns` → `Discovery Plan` → `Pilot Design` → `Evidence Appendix`.

---

## Modeled Unit Economics & Cost Engineering

The cost model in [`docs/04-unit-economics.md`](docs/04-unit-economics.md) and [`models/cost-model-assumptions.csv`](models/cost-model-assumptions.csv) compares a **qualification-first lean stack** against an unfiltered **naive enrichment workflow** on a simulated 1,000-record batch (using a November 2026 pricing snapshot):

| Pipeline Component | Lean Stack Assumption | Lean Modeled Cost (USD) | Naive Workflow Modeled Cost (USD) |
|---|---|---:|---:|
| **Search Discovery** | 750 queries @ `$0.0003` / query | `$0.2250` | `$0.6060` |
| **Page Scraping / Fallback** | 112.5 JS fallback pages (`15%`) @ `$0.005` / page | `$0.5625` | `$25.0000` (full-site) |
| **Tier-1 Classification LLM** | 375 × (`1,500` in + `250` out tokens) | `$0.0703` | `—` |
| **Tier-2 Proposal LLM** | 25 × (`3,500` in + `1,000` out tokens) | `$0.6375` | `$24.0000` |
| **Contact Enrichment (Apollo)** | 700 credits (125 Tier-B × 2 × 1 + 25 Tier-A × 2 × 9) @ `$0.02` | `$14.0000` | `$360.0000` |
| **Waterfall Enrichment (Clay)** | Exception-only (excluded from routine model) | `$0.0000` | `$200.4000` |
| **Total Modeled Tool Spend** | **Per 1,000 raw records** | **`$15.4953` (`~$15.50`)** | **`$610.0060` (`~$610.01`)** |

### Derived Unit Cost Benchmarks & Analytical Guardrails

- **Modeled Tool Cost per Raw Record:** `~$0.0155` (`$15.4953 / 1,000`)
- **Modeled Tool Cost per Qualified Account:** `~$0.1033` (`$15.4953 / 150`)
- **Modeled Tool Cost per Tier-A Proposal Draft:** `~$0.6198` (`$15.4953 / 25`)
- **India Landed-Cost Illustration:** `~$18.67` / `₹1,568` per 1,000-record batch (modeling 18% GST + 2.5% FX midpoint at `₹84/USD`, subject to finance/tax verification).
- **Explicitly Excluded Costs:** n8n & Postgres/Supabase hosting, proxies/actor compute, retries, outbound sequencer/deliverability infra, human QA/SE review hours, and legal/compliance overhead.
- **Required Sensitivity Matrix:** Before budget sign-off, the framework mandates sensitivity modeling across Stage 0 exclusion (`10% / 25% / 40%`), deterministic rejection (`25% / 50% / 70%`), Tier-1 pass (`20% / 40% / 60%`), Tier-A share (`10% / 25% / 40%`), contacts per account (`1 / 2 / 3`), JS fallback (`0% / 15% / 30%`), and human review minutes.

---

## Data Contracts & Verification Policy

### Strict JSON Schemas (`draft/2020-12`)

1. **Account Record ([`schemas/account-record.schema.json`](schemas/account-record.schema.json)):**
   Tracks `account_id`, `company_name`, `domain`, `vertical`, `sub_vertical`, `record_status` (`new` → `approved_for_review`), `tier` (`A` | `B` | `C` | `unassigned`), explainable `icp_score` (`0–100`) with `score_components`, `operational_signals`, `use_case_hypotheses`, `possible_integrations`, `known_unknowns`, and embedded `evidence` citations.
2. **Proposal Record ([`schemas/proposal-record.schema.json`](schemas/proposal-record.schema.json)):**
   Tracks `proposal_id`, `account_id`, workflow `status` (`draft` → `approved` | `rejected`), structured `architecture_hypothesis` (`aircraft`, `dock`, `payload`, `fleet_platform`, `analytics`, `integrations`, `deployment_environment`), baseline-linked `kpi_hypotheses`, `risks`, `discovery_questions`, `evidence_ids`, and boolean `review_gates`.

### 7-Level Evidence Verification Taxonomy

Per [`docs/06-verification-and-evidence-policy.md`](docs/06-verification-and-evidence-policy.md), no external brief may cite numeric footnotes or product claims without resolving to [`templates/evidence-register.csv`](templates/evidence-register.csv) under one of seven governed statuses:

| Status | Meaning | External-Use Rule |
|---|---|---|
| `verified_primary` | Confirmed by first-party documentation or authorized product owner | Allowed with source URL and date |
| `verified_customer` | Confirmed in a customer-approved case study or reference | Allowed strictly within approved scope |
| `verified_third_party` | Supported by a credible independent source | Attribute and verify context |
| `partially_verified` | Some elements supported; remaining scope uncertain | Must qualify explicitly |
| `hypothesis` | Proposed architecture or expected outcome | Label as hypothesis; never state as fact |
| `unverified` | Adequate supporting evidence not yet located | Prohibited in external factual claims |
| `contradicted` | Evidence conflicts with the stated claim | Must remove or resolve before use |

---

## Governance, Compliance & Review Gates

[`docs/05-operational-governance.md`](docs/05-operational-governance.md) operationalizes a controlled **20-account activation sprint** with strict technical, legal, and commercial safeguards:

- **Five Mandatory Human Review Gates:** No Tier-A proposal advances to external discussion without sign-off across (1) *Research / Evidence*, (2) *Solutions Engineering Feasibility*, (3) *Security / Privacy*, (4) *Regulatory / Operational*, and (5) *Commercial*.
- **Privacy & Outreach Controls:** Jurisdiction-aware review (GDPR/PECR, CAN-SPAM, India DPDP framework), global suppression enforcement, purpose limitation, data minimization (no default mobile waterfalls), and outreach disabled until explicit human approval.
- **LLM Anti-Hallucination Controls:** Boilerplate stripping before inference, full prompt/model/token audit logging, and systematic testing against invented integrations, unverified hardware pairings, fabricated agent names, and unsupported ROI claims.
- **Pilot Exit Criteria:** Scaling is gated on measured qualification precision, zero false inclusion of excluded partners/competitors, 100% evidence traceability on material claims, reproducible cost accounting, and Solutions Engineering brief acceptance.

---

## Repository Navigation

```text
flytbase-commercial-intelligence/
├── README.md                                          # Executive overview, architecture & navigation
├── docs/
│   ├── 01-industry-deployment-matrix.md               # 5-vertical deployment hypotheses, discovery & acceptance checklist
│   ├── 02-proposal-generation-workflow.md             # 10-section brief spec, drafting rules & 5 review gates
│   ├── 03-pipeline-architecture.md                    # End-to-end data flow, stores, reliability & eval metrics
│   ├── 04-unit-economics.md                           # Lean vs. naive cost simulation, India landed cost & sensitivity
│   ├── 05-operational-governance.md                   # 20-account activation sprint guardrails & pilot exit criteria
│   └── 06-verification-and-evidence-policy.md         # 7-tier verification policy & citation hygiene standards
├── pipeline/
│   ├── stage-0-ingestion-dedup-exclusions.md          # Canonicalization, dedup keys & partner/competitor suppression
│   ├── stage-1-search-discovery.md                    # Domain-scoped search discovery & TTL caching
│   ├── stage-2-fetch-and-extraction.md                # Allowlisted fetching, extraction & conditional JS fallback
│   ├── stage-3-deterministic-qualification.md         # Versioned positive/negative signal rules & precision/recall eval
│   ├── stage-4-economy-llm-classification.md          # Budgeted structured JSON classification & explainable scoring
│   ├── stage-5-contact-enrichment.md                  # Tiered late-stage enrichment, credit pacing & compliance
│   └── stage-6-proposal-synthesis.md                  # Tier-A brief drafting rules & mandatory human sign-off
├── models/
│   └── cost-model-assumptions.csv                     # Machine-readable stage assumptions, costs & verification flags
├── schemas/
│   ├── account-record.schema.json                     # JSON Schema (draft/2020-12) for canonical account records
│   └── proposal-record.schema.json                    # JSON Schema (draft/2020-12) for deployment proposal drafts
└── templates/
    └── evidence-register.csv                          # CSV schema for primary-source claim verification & review dates
```

---

## What This Repository Is — and Is Not

| This Repository **Is** | This Repository **Is Not Yet** |
|---|---|
| A modular architecture for cost-controlled, qualification-first enterprise intelligence | A deployed production outbound engine or automated sequencer |
| A strict data-contract and evidence-traceability framework for technical pre-sales | Proof that every listed hardware, dock, agent, or VMS pairing is supported |
| A transparent simulation of funnel economics with explicit sensitivity requirements | A validated ROI model or audited conversion funnel |
| A governance blueprint with multi-gate human review and pilot exit criteria | Legal authorization to process personal data or initiate outreach without counsel review |

## Implementation Roadmap

1. **Primary-Source Verification:** Populate [`templates/evidence-register.csv`](templates/evidence-register.csv) with verified product, hardware, integration, regulatory, and vendor-pricing records.
2. **Deterministic Core (Stages 0–3):** Implement ingestion, canonicalization, cached search/fetch, and deterministic signal rules; benchmark precision and recall on a labeled vertical sample.
3. **Budgeted Classification (Stage 4):** Layer economy-tier LLM classification conforming to [`schemas/account-record.schema.json`](schemas/account-record.schema.json) and audit agreement against human labels.
4. **Governed Enrichment & Synthesis (Stages 5–6):** Enable tiered enrichment for human-approved accounts and generate [`schemas/proposal-record.schema.json`](schemas/proposal-record.schema.json)-compliant briefs through Solutions Engineering gates.
5. **Pilot Calibration:** Execute a controlled 20-account sprint, replace modeled assumptions in [`models/cost-model-assumptions.csv`](models/cost-model-assumptions.csv) with observed rates and costs, and evaluate pilot exit criteria before scaling.
