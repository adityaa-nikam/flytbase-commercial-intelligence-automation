# Verification and Evidence Policy

## Why this exists

The deployment matrix and cost model contain specific claims about product capabilities, hardware, integrations, sampling cadence, regulatory status, vendor pricing, and customer outcomes. A claim that sounds technically plausible is not necessarily supported.

## Verification statuses

| Status | Meaning | External-use rule |
|---|---|---|
| `verified_primary` | Confirmed by current first-party documentation or authorized product owner | May be used with source and date |
| `verified_customer` | Confirmed in a customer-approved case study or reference | Use only within approved scope |
| `verified_third_party` | Supported by a credible independent source | Attribute and check context |
| `partially_verified` | Some parts supported; remaining scope uncertain | Qualify explicitly |
| `hypothesis` | Proposed design or expected outcome | Label as hypothesis; do not state as fact |
| `unverified` | No adequate evidence found yet | Do not use externally as a factual claim |
| `contradicted` | Evidence conflicts with the claim | Remove or resolve before use |

## Evidence record fields

Each claim should have:
- `evidence_id`
- `claim`
- `claim_category` (product, hardware, integration, regulatory, pricing, ROI, customer, performance)
- `source_title`
- `source_url`
- `source_owner`
- `published_or_updated_at`
- `accessed_at`
- `verification_status`
- `scope_and_limitations`
- `reviewer`
- `next_review_due`

Use `templates/evidence-register.csv` as the starting register.

## Claims requiring special verification

### Hardware
- Exact aircraft / dock pairing.
- Payload compatibility and supported firmware.
- Environmental operating limits, ingress protection, charging time.
- RTK, thermal, gas-sensing, speaker, spotlight, and other payload claims.
- Mobile / vehicle-mounted configuration and operational safety.

### Product and integrations
- FlytBase One features and deployment modes.
- UFM, One-to-Many, optimized mode, frame-rate claims.
- FlytBase Shield and any ISO 27001 statement: confirm whether it refers to a product, organization, certification scope, or control mapping.
- Verkos agent names, availability, sampling cadence, Live Search behavior.
- Flinks connector availability, versions, licensing, API scope, and data flow.
- Named integrations such as Genetec, Milestone, Strayos, Pix4D, AirData UAV, SkeyDrone, Senhive, Iris, DataFromSky, and AIS feeds.

### Regulation and privacy
- FAA rules and proposed / enacted rule status, jurisdiction, effective date, and applicability.
- Local aviation permissions and site-specific operating requirements.
- Data protection, electronic marketing, retention, and cross-border processing obligations.
- Do not describe a system as “air-gapped,” “compliant,” or “zero exposure” without precise technical and legal substantiation.

### Pricing and vendor policies
- Current Serper, Apify, Gemini, OpenAI, Apollo, Clay, n8n, and Supabase prices.
- API entitlements and rate limits.
- Credit consumption for found / unfound emails and phone reveals.
- Subscription tiers, annual credits, rollover, overage, and sending limits.
- GST / reverse-charge / input-credit and FX assumptions.

### ROI and performance
- Baseline cost, time, frequency, and outcome.
- Whether drones supplement or replace existing work.
- False positives / negatives and human review.
- Net savings after hardware, operations, maintenance, insurance, connectivity, and staff.
- Payback period and sensitivity.

## Citation hygiene

Numeric footnote markers carried over from a draft (for example, `17`, `36`, `41`) are not citations in this repository unless they resolve to a maintained source register. Replace them with evidence IDs and URLs. A source should support the exact claim being made, not merely mention the same product or vendor.
