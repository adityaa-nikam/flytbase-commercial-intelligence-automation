# FlytBase Commercial Intelligence & Proposal System

A research-led blueprint for turning enterprise signals into evidence-backed autonomous drone deployment briefs—modeling **`$15.50`** in lean prospecting tool spend vs. **`$610.01`** for an illustrative naive workflow (~97.5% lower in the draft simulation, not strictly apples-to-apples) while gating every proposal behind deterministic checks, source citations, and human approval.

> **Status:** Design & simulation blueprint (`Nov 2026` pricing snapshot). Product compatibility, funnel rates, and unit costs are modeled hypotheses requiring primary-source verification and pilot calibration before production use.

---

## Core Principle & Flow

**Deterministic filtering first → economy LLM classification second → late-stage contact enrichment → proposal synthesis last → human review before outreach.**

```mermaid
flowchart LR
    R["1,000 Raw"] --> S0["0. Dedup & Exclude<br/>750"]
    S0 --> S1["1–2. Search & Extract<br/>750 domains"]
    S1 --> S3["3. Deterministic Gate<br/>375 candidates"]
    S3 --> S4["4. Economy LLM<br/>150 qualified"]
    S4 -->|"Human review"| S5["5. Contact Enrich<br/>300 contacts"]
    S5 --> S6["6. Tier-A Briefs<br/>25 drafts"]
    S6 -->|"5-Gate Approval"| OUT["Approved Outreach"]
```

**Reference Stack:** `Postgres / Supabase` (canonical state & audit logs) · `Object Storage` (page snapshots) · `TTL Cache` (search & text) · `n8n` (orchestration & retries) · `Git` (schemas, rules & evals).

---

## 7-Stage Pipeline

| Stage | Purpose | Modeled Funnel | Primary Guardrail | Spec |
|---:|---|---:|---|---|
| **0** | Ingestion, Dedup & Exclusions | `1,000 → 750` | Suppression list, partner/competitor blocklist, audit history | [`stage-0`](pipeline/stage-0-ingestion-dedup-exclusions.md) |
| **1** | Targeted Search Discovery | Up to `750` queries | Domain-scoped vertical queries cached by domain + date | [`stage-1`](pipeline/stage-1-search-discovery.md) |
| **2** | Selective Fetch & Extraction | `750` (`15%` JS fallback) | Allowlisted pages only, boilerplate strip, no auth bypass | [`stage-2`](pipeline/stage-2-fetch-and-extraction.md) |
| **3** | Deterministic Qualification | `750 → 375` | Versioned positive/negative rules before any LLM spend | [`stage-3`](pipeline/stage-3-deterministic-qualification.md) |
| **4** | Economy-Model Classification | `375 → 150` (`25` Tier-A, `125` Tier-B) | Strict JSON, explainable `0–100` score, `unknown` if unsupported | [`stage-4`](pipeline/stage-4-economy-llm-classification.md) |
| **5** | Late-Stage Contact Enrichment | `150` → `300` contacts | Human-reviewed accounts only; Tier-B email-only; Tier-A mobile if justified + opt-out check | [`stage-5`](pipeline/stage-5-contact-enrichment.md) |
| **6** | Tier-A Proposal Synthesis | Up to `25` briefs | 10-section SE brief; zero invented compatibility or ROI | [`stage-6`](pipeline/stage-6-proposal-synthesis.md) |

---

## Modeled Unit Economics (Per 1,000 Raw Records)

Tool-cost simulation comparing the qualification-first stack against an unfiltered workflow ([`docs/04-unit-economics.md`](docs/04-unit-economics.md) · [`models/cost-model-assumptions.csv`](models/cost-model-assumptions.csv)):

| Component | Lean Stack Assumption | Lean Cost | Naive Cost |
|---|---|---:|---:|
| Search Discovery | 750 queries @ `$0.0003` | `$0.2250` | `$0.6060` |
| Page Scraping | 112.5 JS fallback pages (`15%`) @ `$0.005` | `$0.5625` | `$25.0000` |
| Tier-1 LLM | 375 × (`1,500` in + `250` out tokens) | `$0.0703` | `—` |
| Tier-2 LLM | 25 × (`3,500` in + `1,000` out tokens) | `$0.6375` | `$24.0000` |
| Apollo Credits | 700 credits (`250` Tier-B + `450` Tier-A) @ `$0.02` | `$14.0000` | `$360.0000` |
| Clay Waterfall | Exception-only (excluded from routine path) | `$0.0000` | `$200.4000` |
| **Total Tool Spend** | **Per 1,000 raw records** | **`$15.50`** (`$15.4953`) | **`$610.01`** (`$610.0060`) |

- **Derived Tool Costs:** `~$0.0155` / raw record · `~$0.1033` / qualified account · `~$0.6198` / Tier-A brief.
- **India Landed Illustration:** `~$18.67` / `₹1,568` (18% GST + 2.5% FX midpoint @ `₹84/USD`).
- **Caveat:** Covers vendor tool spend only—excludes hosting, engineering, human review time, legal/compliance, and sales overhead. Requires sensitivity testing across exclusion, rejection, pass, and fallback rates before budgeting.

---

## Vertical Deployment Hypotheses

Starting hypotheses from [`docs/01-industry-deployment-matrix.md`](docs/01-industry-deployment-matrix.md)—every hardware pairing, agent cadence, and integration requires validation during Solutions Engineering discovery:

| Vertical | Hardware / Fleet Hypothesis | Analytics / Integrations | Target KPI Hypothesis |
|---|---|---|---|
| **Mining & Aggregates** | Fixed dock (`DJI Dock 2/3`) + `Matrice 3D/4D RTK`; terrain-aware 3D missions | Mining Site Agent → Strayos / Pix4D | Daily vs. bi-weekly volumetric surveys; faster haul-road triage |
| **Oil, Gas & Refining** | Dock + thermal/visual payload; on-prem / restricted-network deployment | Refinery Inspection Agent → maintenance / alarm logs | Faster thermal anomaly triage; fewer hazardous manual checks |
| **Electric Utilities & Solar** | Multi-site docks; one-to-many scheduled & exception dispatch | Utility / Solar Agent → UTM, DAA, GIS, EAM | Faster post-storm triage; evaluate helicopter sortie substitution |
| **Critical Infrastructure** | Dock + approved payloads; unified view with alarms & CCTV | General Security Agent → Genetec / Milestone VMS | Faster alarm-to-visual-verification across patrol zones |
| **Maritime Ports & Transport** | Fixed berth dock or approved mobile unit; geofenced corridors | Maritime / Rail / Highway Agent → AIS, VMS, UTM | Improved berth/corridor monitoring and compliance evidence |

---

## Governance, Schemas & Verification

- **Strict Data Contracts (`draft/2020-12`):** [`account-record.schema.json`](schemas/account-record.schema.json) and [`proposal-record.schema.json`](schemas/proposal-record.schema.json) enforce `additionalProperties: false`, explainable score breakdowns, explicit `known_unknowns`, and boolean `review_gates`.
- **Evidence Register:** All factual claims resolve to [`templates/evidence-register.csv`](templates/evidence-register.csv) under 7 statuses (`verified_primary`, `verified_customer`, `verified_third_party`, `partially_verified`, `hypothesis`, `unverified`, `contradicted`) per [`docs/06-verification-and-evidence-policy.md`](docs/06-verification-and-evidence-policy.md).
- **5 Human Review Gates:** Every Tier-A brief (10 sections per [`docs/02-proposal-generation-workflow.md`](docs/02-proposal-generation-workflow.md)) requires sign-off from **Research**, **Solutions Engineering**, **Security/Privacy**, **Regulatory/Ops**, and **Commercial**.
- **20-Account Pilot Sprint:** [`docs/05-operational-governance.md`](docs/05-operational-governance.md) enforces suppression lists, GDPR/PECR/CAN-SPAM/India DPDP review, LLM prompt/token logging, and pilot exit criteria before scaling.

---

## Repository Map

```text
├── README.md
├── docs/
│   ├── 01-industry-deployment-matrix.md        # 5-vertical architecture hypotheses & checklist
│   ├── 02-proposal-generation-workflow.md      # 10-section brief spec & 5 human gates
│   ├── 03-pipeline-architecture.md             # Data stores, reliability & eval metrics
│   ├── 04-unit-economics.md                    # Lean vs. naive cost model & sensitivity plan
│   ├── 05-operational-governance.md            # 20-account sprint controls & pilot exit criteria
│   └── 06-verification-and-evidence-policy.md  # 7-tier verification rules & citation hygiene
├── pipeline/
│   └── stage-0 .. stage-6 .md                  # Detailed stage specs, controls & budgets
├── models/cost-model-assumptions.csv           # Modeled stage rates & verification flags
├── schemas/
│   ├── account-record.schema.json              # Canonical account & scoring contract
│   └── proposal-record.schema.json             # Deployment proposal & gate contract
└── templates/evidence-register.csv             # Primary-source evidence tracking template
```

## Implementation Roadmap

1. Populate [`templates/evidence-register.csv`](templates/evidence-register.csv) with primary-source product, hardware, integration, and pricing records.
2. Build Stages 0–3 and benchmark deterministic precision/recall on a labeled vertical sample.
3. Add Stage 4 economy classification using [`schemas/account-record.schema.json`](schemas/account-record.schema.json) and audit against human labels.
4. Enable Stage 5 enrichment for human-reviewed accounts and Stage 6 [`schemas/proposal-record.schema.json`](schemas/proposal-record.schema.json) briefs behind the 5 human review gates.
5. Run a 20-account pilot, replace assumptions in [`models/cost-model-assumptions.csv`](models/cost-model-assumptions.csv) with observed metrics, and verify exit criteria.
