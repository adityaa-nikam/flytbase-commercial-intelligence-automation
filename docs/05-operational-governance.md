# Operational Governance — 20-Account Activation Sprint

## Purpose

Use research and proposal automation to prepare a controlled set of enterprise opportunities for human-led activation. The automation may prepare briefs and route work; it must not independently send outreach, make technical commitments, or bypass suppression and approval rules.

## Proposed sprint shape

The initial simulation assumes two 1,000-record runs, producing 300 qualified accounts and 50 Tier-A proposal drafts. These are modeled outputs, not forecast guarantees.

A 20-account sprint should select accounts based on:
- Verified operational need.
- Evidence quality and freshness.
- Clear site / asset context.
- Plausible technical feasibility.
- Identifiable buying process and stakeholder.
- Potential measurable value.
- No active exclusion, suppression, or conflict.

## Guardrails

### 1. Vendor plans and credit pacing
- Verify Apollo plan, credit rules, API permissions, daily limits, and renewal behavior before each run.
- Do not assume annual credits, non-rollover rules, or overage rates remain unchanged.
- Monitor credit consumption by account and stage.
- Use enrichment only after account-level qualification and approval.
- Do not reveal mobile numbers unless there is a documented business need and a lawful, policy-compliant basis.

### 2. Data protection and outreach controls
- Maintain a suppression list and honor opt-outs across all systems.
- Document purpose, source, collection date, lawful basis, retention period, and access controls for personal data.
- Apply applicable privacy and electronic-marketing requirements in each target jurisdiction.
- Review GDPR / PECR, CAN-SPAM, India's Digital Personal Data Protection framework and applicable rules, and local telecom / marketing requirements with qualified counsel before launch.
- Respect vendor terms, robots / access restrictions, rate limits, and source-site terms.
- Avoid collecting sensitive personal data or unnecessary personal information.
- Keep human approval before any campaign is activated.

### 3. LLM payload and quality controls
- Strip navigation, scripts, boilerplate, and irrelevant page content before model calls.
- Apply configurable token budgets; do not hard-code the 1,500-token cap as a universal requirement.
- Store model name, version, prompt version, timestamp, input evidence IDs, output, and reviewer decision.
- Treat model outputs as hypotheses; validate all critical claims against source evidence.
- Test for hallucinated integrations, invented agents, incorrect hardware pairings, and unsupported ROI.

### 4. Proposal review
Every Tier-A brief must pass:
1. Research / evidence review.
2. Solutions Engineering feasibility review.
3. Security / privacy review where relevant.
4. Regulatory / operational review where relevant.
5. Commercial review before pricing or savings claims are shared.

### 5. Sprint metrics
Track:
- Accounts researched, reviewed, accepted, rejected, and reason.
- Evidence completeness and freshness.
- Contact data quality and opt-out / bounce / complaint rates.
- Actual spend by vendor and stage.
- Human review time.
- Proposals approved and delivered.
- Discovery meetings, technical demos, pilots, and signed contracts.
- Reasons opportunities fail.

## Apollo seat / sending assumptions

The original draft includes a specific Apollo Basic annual plan, annual credits, daily sending limits, and mailbox assumptions. Treat these as time-sensitive vendor-plan claims. Verify them directly before purchasing or designing the operating model. Apollo enrichment and outbound sequencing are separate functions; the system should not assume one subscription is the optimal choice for both.

## Pilot exit criteria

Do not scale until the pilot demonstrates:
- Acceptable precision on account qualification.
- No critical false inclusion of excluded partners / competitors.
- Evidence traceability for all material proposal claims.
- Reproducible cost accounting.
- Compliant suppression and approval behavior.
- Solutions Engineering acceptance of generated briefs.
- Evidence that the selected workflow creates qualified conversations, not merely more records.
