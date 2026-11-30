# Stage 2 — Selective Fetch and Text Extraction

## Goal
Retrieve only pages likely to establish operational fit or technical context.

## Fetch policy
- Start with homepage and search-discovered relevant pages.
- Prefer a small allowlist of pages such as services, industries, operations, projects, partners, and case studies.
- Apply request timeouts, page-size limits, domain rate limits, and bounded retries.
- Respect access controls, robots directives where applicable, and website terms.
- Do not bypass authentication or technical restrictions.

## Extraction
Remove scripts, navigation, cookie banners, repeated footer text, and boilerplate. Preserve headings, main text, tables where possible, page URL, retrieval time, and extraction quality.

## Conditional browser fallback
Use a browser-based / Apify fallback only when a page is demonstrably unusable through ordinary HTTP and the use is permitted. The assumed 15% fallback rate and $0.005/page cost are simulation inputs, not guaranteed rates.

## Outputs
Normalized page text plus metadata, source links, and extraction status.
