# Proposal Generation Workflow

## Objective

Generate a concise, evidence-backed deployment brief for a qualified enterprise account. The system should assist Solutions Engineering; it must not autonomously promise compatibility, compliance, savings, or delivery dates.

## Inputs

- Account record and verified company domain.
- Industry and site / asset context.
- Operational pain and current process.
- Evidence links with dates and confidence.
- Hardware / software environment, if known.
- Required integrations and customer constraints.
- Qualification score with explanation.
- Known unknowns and discovery questions.

## Output structure

1. **Account snapshot** — company, vertical, geography, relevant sites.
2. **Why this account** — operational signals and evidence.
3. **Problem hypothesis** — the workflow likely to benefit; clearly labeled as a hypothesis.
4. **Proposed architecture** — aircraft, dock, payload, fleet layer, analytics, integrations, security, and data flow.
5. **Site assumptions** — connectivity, weather, power, airspace, network, and operating hours.
6. **Value hypothesis** — baseline, expected change, measurement method, and confidence.
7. **Risks and unknowns** — compatibility, regulation, data access, operations, procurement.
8. **Discovery plan** — questions and site survey requirements.
9. **Pilot design** — scope, duration, success criteria, owners, and exit criteria.
10. **Evidence appendix** — source, date, claim supported, and verification status.

## Proposal generation rules

- Never infer an integration from a logo, partner mention, or generic API statement.
- Never infer hardware compatibility from product-family similarity.
- Never present an agent name, sampling interval, or feature as available until verified.
- Never convert a prospect signal into a confirmed requirement without discovery.
- Every numeric KPI must include a baseline, denominator, time period, and source.
- Every ROI estimate must show assumptions and sensitivity.
- Unknown fields must remain unknown; do not fill them with plausible-sounding values.
- Keep claims traceable to evidence IDs.

## Human review gates

| Gate | Reviewer | Must approve |
|---|---|---|
| Account qualification | GTM / research owner | Account fit, evidence quality, exclusions |
| Technical feasibility | Solutions Engineer | Hardware, software, integrations, site assumptions |
| Security / privacy | Security or customer IT owner | Deployment, network, data handling |
| Regulatory / operational | Qualified compliance / operations owner | Airspace, site access, operating constraints |
| Commercial | Sales / finance | Pricing, ROI, contract assumptions, commitments |

## Definition of done

A proposal is ready for external discussion only when all critical claims have evidence or are explicitly marked as assumptions, technical feasibility has been reviewed, and the named internal owners have approved the relevant sections.
