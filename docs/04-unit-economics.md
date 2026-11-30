# Unit Economics and Cost Model

## Important status note

This is a **simulation**, not a vendor quote or audited cost report. The initial model uses a November 2026 pricing snapshot supplied in the research draft. Before budgeting, verify every rate, credit rule, plan limit, tax treatment, currency conversion, and API entitlement against current vendor documentation and the actual account plan.

The model excludes or may understate infrastructure, engineering, human review, compliance, maintenance, and sales costs. Therefore, the modeled $15.50 per 1,000 raw records is not the total cost of acquiring a customer or booking a demo.

## Modeled funnel

| Metric | Assumption |
|---|---:|
| Raw records | 1,000 |
| Stage 0 exclusions / dedup | 25% |
| Records after Stage 0 | 750 |
| Deterministic gate rejection | 50% |
| Candidates after Stage 3 | 375 |
| Tier-1 LLM pass rate | 40% |
| Qualified accounts | 150 |
| Tier-A share | 25 accounts |
| Tier-B share | 125 accounts |
| Contacts per account | 2 |
| Tier-B contact reveal | Email only |
| Tier-A contact reveal | Email + mobile |

## Lean-stack modeled cost

| Component | Assumption | Modeled cost |
|---|---|---:|
| Search | 750 queries at $0.0003 each | $0.2250 |
| Selective scraping | 112.5 pages at $0.005/page | $0.5625 |
| Tier-1 LLM | 375 × (1,500 input + 250 output tokens), Gemini 1.5 Flash rates in draft | $0.0703 |
| Tier-2 LLM | 25 × (3,500 input + 1,000 output tokens), illustrative flagship-model rates | $0.6375 |
| Apollo | 700 modeled credits at $0.02 / credit | $14.0000 |
| Clay | No routine spend; rescue use excluded | $0.0000 |
| **Total** |  | **$15.4953 ≈ $15.50** |

### Apollo credit arithmetic in the model

- Tier-B: 125 accounts × 2 contacts × 1 email credit = 250 credits.
- Tier-A: 25 accounts × 2 contacts × 9 credits (1 email + 8 mobile) = 450 credits.
- Total = 700 credits.

The above is only valid if the vendor's current credit rules, API behavior, plan entitlements, and actual contact outcomes match the assumptions. Unfound contacts, duplicate contacts, or different reveal rules can change the total.

## Comparison with the modeled naive workflow

| Component | Naive modeled cost |
|---|---:|
| Search | $0.606 |
| Full-site scraping | $25.00 |
| Tier-2 LLM | $24.00 |
| Apollo enrichment | $360.00 |
| Clay enrichment | $200.40 |
| **Total** | **$610.006 ≈ $610.01** |

The comparison is illustrative and not apples-to-apples unless both paths use the same record definitions, output quality, contact counts, source coverage, and success criteria.

## Derived unit costs

Using the modeled lean total of $15.4953:

- Cost per raw record: approximately $0.0155.
- Cost per qualified account (150): approximately $0.1033.
- Cost per Tier-A proposal draft (25): approximately $0.6198.

These are **tool-cost estimates only**. They exclude human research/review time, implementation, hosting, monitoring, maintenance, legal review, sales effort, and customer-specific solution engineering.

## India landed-cost illustration

The original draft applies 18% GST and a 2.5% FX midpoint to estimate approximately $18.67 / ₹1,568 for a $15.50 batch at ₹84/USD. This is not tax advice. Actual GST treatment, reverse-charge applicability, input tax credit, bank markup, and exchange rate must be confirmed with finance / tax professionals and the payment provider.

## Costs missing from the initial estimate

- n8n hosting, execution limits, backups, and monitoring.
- Postgres / Supabase compute, storage, backups, and egress.
- Search API minimums, overages, and failed queries.
- Apify actor, proxy, compute, and storage costs.
- Retries, rate-limit backoff, and failed extraction.
- LLM retries, prompt iteration, evaluation, and model changes.
- Apollo plan subscription, API access, and credit-rule changes.
- Email sequencer, mailbox, domain, deliverability, and verification costs.
- Human research, QA, proposal review, and maintenance.
- Compliance, privacy, security, and legal review.
- CRM, observability, and incident-response overhead.

## Required sensitivity analysis

Before using the model for budget approval, calculate at least:
- 10%, 25%, and 40% Stage 0 exclusion rates.
- 25%, 50%, and 70% deterministic rejection rates.
- 20%, 40%, and 60% Tier-1 pass rates.
- 10%, 25%, and 40% Tier-A shares.
- 1 vs 2 vs 3 contacts per account.
- 0%, 15%, and 30% JS-rendered fallback rates.
- Low / base / high human-review minutes per account.

Report cost per **accepted, reviewed opportunity** and per **pilot**, not just per raw record.
