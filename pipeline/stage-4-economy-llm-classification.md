# Stage 4 — Economy-Model Classification

## Goal
Convert a small evidence bundle into a structured, reviewable account classification.

## Input
- Company name and domain.
- Extracted text snippets with source URLs.
- Deterministic signals and rejection checks.
- Known unknowns.

## Required output fields
- vertical,
- enterprise-fit rationale,
- operational use-case hypothesis,
- relevant hardware / VMS / analytics signals,
- possible agent / integration mapping (only if verified or explicitly marked as a hypothesis),
- ICP score,
- confidence,
- evidence IDs,
- missing information,
- recommended next research action.

## Controls
- Use a strict JSON schema.
- Do not let the model invent product capabilities, integrations, customers, or compliance status.
- Require each material claim to point to evidence IDs.
- Mark unsupported fields `unknown`.
- Store model, version, prompt version, token usage, and output.
- Human-review a stratified sample and all high-value accounts.

## Initial token budget
The draft assumes a maximum of 1,500 input tokens and 250 output tokens per candidate. Treat this as a configurable budget, not a universal limit. Verify the chosen model's current price and suitability.

## Scoring policy
A 0–100 score must be explainable. Store component scores and weights rather than only a single number. The assumed 65-point threshold and 40% pass rate require pilot validation.
