# FlytBase Commercial Intelligence & Deployment Proposal System

A research-led repository for turning verified enterprise signals into industry-specific deployment hypotheses and Solutions Engineering briefs.

> **Status: research / design draft.** Product capabilities, hardware compatibility, integrations, regulatory claims, prices, credit rules, and performance targets must be verified against current primary sources before external use. Figures inherited from the initial blueprint are modeling assumptions, not measured results.

## Repository map

```text
flytbase-commercial-intelligence/
├── README.md
├── docs/
│   ├── 01-industry-deployment-matrix.md
│   ├── 02-proposal-generation-workflow.md
│   ├── 03-pipeline-architecture.md
│   ├── 04-unit-economics.md
│   ├── 05-operational-governance.md
│   └── 06-verification-and-evidence-policy.md
├── pipeline/
│   ├── stage-0-ingestion-dedup-exclusions.md
│   ├── stage-1-search-discovery.md
│   ├── stage-2-fetch-and-extraction.md
│   ├── stage-3-deterministic-qualification.md
│   ├── stage-4-economy-llm-classification.md
│   ├── stage-5-contact-enrichment.md
│   └── stage-6-proposal-synthesis.md
├── models/
│   └── cost-model-assumptions.csv
├── schemas/
│   ├── account-record.schema.json
│   └── proposal-record.schema.json
└── templates/
    └── evidence-register.csv
```

## What this repository is—and is not

**It is:**
- A structured research and qualification workflow.
- A place to maintain evidence-backed account and partner intelligence.
- A proposal-generation framework for human-reviewed deployment briefs.
- A home for reproducible assumptions, tests, workflow exports, and pilot results.

**It is not yet:**
- A production-ready outbound system.
- Proof that all listed integrations or hardware combinations are supported.
- A validated ROI model or measured conversion funnel.
- Authorization to contact prospects or process personal data without legal and policy review.

## Recommended implementation order

1. Verify product, hardware, integration, regulatory, and pricing claims.
2. Build the industry deployment matrix and evidence register.
3. Define account and proposal records using the schemas.
4. Implement stages 0–3 and test false-positive / false-negative behavior.
5. Add economy-model classification only after deterministic filtering is evaluated.
6. Add contact enrichment only for approved accounts and within vendor terms.
7. Generate proposal drafts; require Solutions Engineering and commercial approval before external use.
8. Run a small pilot, record actual costs and outcomes, then revise the model.

## Core design principle

**Deterministic filtering first → evidence-backed classification second → contact enrichment late → proposal synthesis last → human approval before outreach.**

Use “cost-controlled, qualification-first prospecting” rather than “zero-waste prospecting.” No pipeline can guarantee zero waste.
