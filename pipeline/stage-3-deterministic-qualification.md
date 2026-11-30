# Stage 3 — Deterministic Qualification Gate

## Goal
Reject obvious non-fits before spending model tokens or contact-enrichment credits.

## Signal groups
- Enterprise / industrial operations.
- Inspection, mapping, monitoring, security, or asset-management activity.
- Relevant assets: substations, solar farms, refineries, mines, ports, rail, highways, critical infrastructure.
- Technical signals: UAV / drone operations, thermal, LiDAR, RTK, BVLOS, VMS, GIS, UTM, photogrammetry.
- Commercial signals: enterprise projects, recurring contracts, industrial customers, operations teams.

## Negative signals
- Consumer-only photography or wedding media.
- Delivery-only models where they do not match the target use case.
- No evidence of enterprise operations.
- Explicit exclusions, active partners, competitors, or suppressed accounts.

## Scoring
Use versioned dictionaries and weighted rules. Store:
- matched positive signals,
- matched negative signals,
- source URL and text span,
- rule version,
- score,
- pass / reject decision,
- rejection reason.

A keyword hit is not proof of capability. Require contextual evidence and allow human override.

## Evaluation
Measure precision and recall on a manually labeled sample by vertical. The assumed 50% rejection rate is not a performance target.
