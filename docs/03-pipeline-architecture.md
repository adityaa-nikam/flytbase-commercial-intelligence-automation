# Qualification and Proposal Pipeline Architecture

## Design objective

Find suitable enterprise accounts and ecosystem partners while controlling research, enrichment, and model costs. The pipeline is qualification-first—not “zero-waste.” It should optimize for verified opportunity quality, not raw lead volume.

## High-level flow

```text
Raw directories / account lists
        |
        v
[0] Normalize + deduplicate + exclusions
        |
        v
[1] Targeted search discovery + cache
        |
        v
[2] Selective page fetch + text extraction
        |
        v
[3] Deterministic vertical / enterprise gate
        |
        v
[4] Economy-model classification + explainable score
        |
        v
[5] Approved, late-stage contact enrichment
        |
        v
[6] Tier-A proposal draft + human review
        |
        v
Approved CRM / outreach workflow
```

## Proposed batch model (initial simulation)

| Stage | Input | Modeled output | Primary control |
|---|---:|---:|---|
| 0 | 1,000 raw records | 750 records after assumed 25% exclusion / dedup | Domain normalization, dedup keys, suppression list |
| 1 | 750 records | Up to 750 cached targeted queries | Cache by domain + query + date |
| 2 | 750 domains | Selective text extraction; Apify fallback only for assumed 15% | Fetch allowlist, page cap, timeout, robots / terms review |
| 3 | 750 extracted records | 375 candidates after assumed 50% deterministic rejection | Versioned rules and rejection reasons |
| 4 | 375 candidates | 150 qualified accounts at assumed 40% pass rate | Structured output, confidence, human spot checks |
| 5 | 150 accounts | 300 decision-maker records, subject to lawful basis and vendor rules | Tiered reveal, suppression, audit |
| 6 | 25 Tier-A accounts | Up to 25 proposal drafts | Human technical and commercial approval |

These are illustrative funnel assumptions. They must be replaced with observed pilot rates. Do not present the modeled outputs as guaranteed production yield.

## Data stores

- **Postgres / Supabase:** canonical account, domain, evidence, exclusion, scoring, and workflow state.
- **Object storage:** fetched page snapshots and generated artifacts, subject to retention policy.
- **Cache:** search results and normalized page text with explicit TTL.
- **n8n:** orchestration, retries, routing, and approval notifications.
- **Git:** versioned schemas, code, workflow exports, scoring rules, and evaluation fixtures.

## Reliability requirements

- Idempotent processing keyed by normalized domain and source record.
- Explicit retry limits and dead-letter handling.
- Rate limits per vendor and per domain.
- Cache invalidation and source freshness metadata.
- Structured logs without unnecessary personal data.
- Secrets stored outside Git; use environment variables or a secrets manager.
- Every account transition records actor, timestamp, reason, and previous state.
- Manual override must be auditable.

## Evaluation metrics

- Duplicate rate and duplicate false-negative rate.
- Exclusion precision / recall.
- Search hit rate and source freshness.
- Extraction success rate by site type.
- Deterministic gate precision / recall.
- LLM classification agreement with human review.
- Qualified-account rate by vertical.
- Evidence completeness and stale-evidence rate.
- Cost per reviewed account and cost per accepted proposal.
- Contact match rate, opt-out rate, bounce rate, complaint rate.
- Proposal acceptance and pilot conversion—not just generated proposal count.
