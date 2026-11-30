# Stage 5 — Late-Stage Contact Enrichment

## Goal
Enrich only accounts that have passed qualification and human review.

## Tier policy (initial hypothesis)
- Tier B: up to two relevant business contacts; email-only where appropriate.
- Tier A: up to two relevant business contacts; mobile reveal only where justified and approved.

## Required controls
- Confirm lawful basis / applicable rules for the intended use and jurisdiction.
- Record source, timestamp, vendor, confidence, and intended business purpose.
- Apply suppression and opt-out checks before any downstream use.
- Minimize personal data; do not enrich merely because a field is available.
- Respect vendor API terms, credit rules, rate limits, and plan entitlements.
- Do not use mobile enrichment as a default waterfall.
- Keep outreach disabled until a human approves the account and campaign.

## Model arithmetic from initial draft
125 Tier-B accounts × 2 contacts × 1 email credit = 250 credits.
25 Tier-A accounts × 2 contacts × 9 credits = 450 credits.
Modeled total = 700 credits.

This arithmetic is illustrative and depends on current vendor rules and successful reveals. Revalidate before execution.

## Outputs
Approved contact records, enrichment audit trail, and suppression status.
