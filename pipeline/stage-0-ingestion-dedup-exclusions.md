# Stage 0 — Ingestion, Normalization, Deduplication, and Exclusions

## Goal
Create one canonical record per organization / domain and suppress records that should not proceed.

## Inputs
- DSP / SI directories.
- Enterprise account lists.
- Existing CRM / account database, where authorized.
- Maintained partner and competitor exclusion lists.

## Processing
1. Parse source rows and preserve original source identifiers.
2. Normalize company name and domain.
3. Resolve redirects only through an approved, bounded process.
4. Generate stable deduplication keys.
5. Check existing account and domain records.
6. Apply exclusion rules for active partners, competitors, irrelevant business models, and manual suppressions.
7. Record the exact rule and reason for every exclusion.

## Important safeguards
- Do not treat absence from a partial partner directory as proof that a company is not a partner.
- Exclusion lists need source, owner, last-verified date, and review cadence.
- Use a configurable TTL; the 90-day value in the initial design is a hypothesis.
- Preserve records rather than silently deleting them; maintain audit history.
- Do not merge subsidiaries or regional entities solely because they share a parent domain.

## Outputs
Canonical account candidates, duplicate links, and exclusion decisions.
