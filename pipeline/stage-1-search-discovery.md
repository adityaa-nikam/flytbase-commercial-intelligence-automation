# Stage 1 — Targeted Search Discovery

## Goal
Find relevant public evidence about each candidate organization without crawling every page.

## Initial query pattern
A domain-restricted query may combine operational terms such as drone, UAV, substation, refinery, stockpile, thermal inspection, LiDAR, perimeter, VMS, or industrial inspection.

The exact query should be selected by vertical and account hypothesis; a single broad query can miss relevant language.

## Processing
- Query one normalized domain at a time or in bounded batches.
- Cache by domain, query version, and date.
- Store result title, URL, snippet, source date when available, query, and retrieval timestamp.
- Deduplicate URLs and reject irrelevant results.
- Apply vendor rate limits and terms.

## Cost assumption
The original simulation assumes $0.0003 per query. Verify current price, minimum purchase, rate limits, and billing units before use.

## Outputs
A ranked list of candidate URLs and evidence snippets for selective fetching.
