# Vercel Runtime Log - May 6

Date: 2026-05-07 01:29:35 KST
Repo wiki: `querypie/corp-web-japan`
Reference pages:
- [Vercel Runtime Log - Apr 25](Vercel-Runtime-Log---Apr-25)
- [Vercel Runtime Log - Apr 25 through Apr 27](Vercel-Runtime-Log---Apr-25-and-Apr-27)
- [Vercel Runtime Log - Apr 28 through May 5](Vercel-Runtime-Log---Apr-28-through-May-5)
Product repo main snapshot used for this audit: `2a0331e68305f16f8b534e84d4b86c8e44c83208` (`refactor: shorten introduction deck filenames and slugs (#273)`)
Vercel project: `corp-web-japan`

## Scope

- Checked `corp-web-japan` only
- Environment: `production`
- Requested day window in KST:
  - `2026-05-06 00:00:00` to `2026-05-07 00:00:00`
- Focus: non-`200` responses grouped by `(uri, http code)`

## Method and current access limitation

- This audit used both:
  - `vercel logs --json`
  - the current Vercel request-log backend that the CLI calls:
    - `https://vercel.com/api/logs/request-logs`
- `5xx` was checked through direct status-filter queries against the request-log backend for `500`, `502`, `503`, and `504`.
- A bounded general runtime-log sample was collected through `vercel logs --json --limit 200` for the exact May 6 KST window.
- A direct request-log API check for `404` and `307` was also performed.
- Current limitation for May 6:
  - the request-log API reports `hasMoreRows = true` for both `404` and `307`
  - however, incrementing `page` repeats the exact same first 50 `requestId` values instead of advancing to new rows
  - therefore exact full-day totals for `404` and `307` cannot be reconstructed reliably from the currently exposed backend behavior
- Because of that, this page distinguishes:
  1. bounded sampled evidence that is safe to describe
  2. exact `5xx` checks that returned zero rows
  3. non-exact `404` / `307` request-log samples where pagination currently loops on page 0 data

## Executive summary

- Within the checked May 6 KST window, no `5xx` runtime-log rows were returned for `500`, `502`, `503`, or `504`.
- The bounded general sample remains dominated by `307`, not by server errors.
- Compared with the previous May 5 report, the visible May 6 `404` story changed materially:
  - the sample now includes a concentrated cluster of missing image/asset paths
  - it also includes repeated stale content-looking paths under `/resources/discover/whitepapers/...`
  - WordPress / PHP probe traffic still appears, but it is no longer the only visible `404` pattern
- The request-log backend currently prevents an exact May 6 full-day total for `404` and `307` because pagination repeats the same first page.
- Operationally, May 6 still looks like a redirect / missing-path classification problem, not a runtime `5xx` stability problem.

## Status checks

### A. General sampled status mix

Bounded deduped sample from `vercel logs --json --limit 200` for the full May 6 KST window:
- `307`: 23
- `404`: 14
- `200`: 8
- `5xx`: 0 observed in direct status-filter queries

Interpretation:
- the sampled window is still redirect-heavy
- there is no current sampled sign of runtime server-error instability
- the sample is much smaller than real daily traffic and should be read as runtime-log evidence, not as exact request totals

### B. Exact `5xx` status check

Direct request-log API status queries returned:
- `500`: 0 rows
- `502`: 0 rows
- `503`: 0 rows
- `504`: 0 rows

Judgment:
- sampled / directly checked May 6 `5xx`: `0`
- current operational focus stays on redirect and missing-path behavior

## May 6 non-`200` aggregation by `(uri, http code)`

### A. Sampled `404` aggregation

Direct request-log API page 0 returned `50` `404` rows and `hasMoreRows = true`.

Important limitation:
- when the same query was repeated with `page = 1` through later pages, the backend returned the same `requestId` set again instead of advancing
- therefore the rows below are safe as a sampled top-set, but not as an exact full-day count table

Sampled May 6 `404` top paths from the repeated first-page dataset:
- `(/_next/image, 404)`: 6
- `(/assets/images/07-blog/event-thumb-4.png, 404)`: 4
- `(/assets/images/07-blog/event-thumb-3.png, 404)`: 4
- `(/assets/images/07-blog/event-thumb-2.png, 404)`: 4
- `(/assets/images/07-blog/event-thumb-1.png, 404)`: 3
- `(/wp-admin/install.php, 404)`: 2
- `(/assets/images/07-blog/event-thumb-6.png, 404)`: 2
- `(/platform/ai/aip/fde-services, 404)`: 2
- `(/platform/ai/aip/mcp-gateway, 404)`: 2
- `(/platform/ai/aip/usage-based-llm, 404)`: 2
- `(/api-docs.html, 404)`: 2
- `(/resources/discover/whitepapers/17/ai-autonomous-access-control, 404)`: 2
- `(/resources/discover/whitepapers/18/uncovering-mcp-security, 404)`: 2
- `(/resources/discover/whitepapers/19/google-agentspace-vs-querypie-mcp-pam, 404)`: 2
- `(/resources/discover/whitepapers/16/next-step-mcp-pam, 404)`: 2
- `(/assets/image/blog/22/thumbnail.png, 404)`: 2
- `(/assets/image/blog/21/thumbnail.png, 404)`: 2
- `(/vendor/phpunit/phpunit/phpunit.xsd, 404)`: 1
- `(/events/6/kansai-ai-meetup-vol-3, 404)`: 1
- `(/resources/discover/whitepapers/15/redefining-pam-for-the-mcp-era, 404)`: 1
- `(/resources/discover/white-paper/17/mcp-security-threats, 404)`: 1
- `(/resources/discover/white-paper/18/uncovering-mcp-security, 404)`: 1

How to read this set:
- the strongest visible May 6 `404` cluster is no longer just scanners; it is a mixed content/asset miss pattern
- notable clusters in the sampled top set are:
  - Next image optimization misses: `/_next/image`
  - stale event/blog asset paths under `/assets/images/07-blog/...`
  - stale content-style whitepaper paths under `/resources/discover/whitepapers/...`
  - AIP/platform-looking paths under `/platform/ai/aip/...`
  - a legacy `/api-docs.html` miss
- WordPress / PHPUnit probe traffic is still present, but it is not the only actionable-looking `404` group in the May 6 sample

### B. Sampled `307` aggregation

Direct request-log API page 0 returned `50` `307` rows and `hasMoreRows = true`.

Important limitation:
- as with `404`, increasing `page` repeated the same first 50 `requestId` values instead of advancing
- therefore this is a sampled top-set, not an exact full-day aggregation

Sampled May 6 `307` top paths from the repeated first-page dataset:
- `(/solutions/aip/integrations, 307)`: 2
- `(/solutions/aip/mcp-gateway, 307)`: 1
- `(/features/demo/aip-features/1/google-oauth-demo, 307)`: 1
- `(/features/documentation/white-paper/26/llm-evaluation-agentic-rag-part1, 307)`: 1
- `(/features/demo/acp-features/10/submit-server-access-workflow, 307)`: 1
- `(/features/demo/acp-features/5/grant-roles-users, 307)`: 1
- `(/features/documentation/white-paper/30/saas-end-or-evolution, 307)`: 1
- `(/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026, 307)`: 1
- `(/features/documentation/blog/29/ai-attack-tool-firewall-breach-data-protection, 307)`: 1
- `(/ja, 307)`: 1
- `(/features/documentation/blog/3/querypie-team-success-secrets, 307)`: 1
- `(/features/demo/use-cases/29/seo-analyst, 307)`: 1
- `(/features/documentation/white-paper/14/reverse-tunneling-jumphost-solution, 307)`: 1
- `(/features/documentation/blog/6/integration-connection-paradigm, 307)`: 1
- `(/features/demo/use-cases/28/quotation-analyze-ai-agent, 307)`: 1
- `(/features/demo/use-cases/27/quotation-ai-agent, 307)`: 1
- `(/features/documentation/blog/28/ai-security-threat-map-2026-cxo, 307)`: 1
- `(/features/documentation/blog/27/shadow-ai-risk-cxo-countermeasures, 307)`: 1
- `(/features/documentation/blog/14/data-observability, 307)`: 1
- `(/features/documentation/blog/12/internal-data-leaks, 307)`: 1

How to read this set:
- the sampled `307` side is still dominated by redirect-style or legacy-path normalization behavior
- many visible rows come from crawler or unfurl user agents such as `bingbot`, `Amazonbot`, and `LinkupBot`
- the May 6 `307` story still looks operationally normal for redirect endpoints and legacy inbound traffic, not like an application failure

## Practical conclusions

1. May 6 does not show a runtime `5xx` problem
- direct `500` / `502` / `503` / `504` queries all returned zero rows
- the visible non-`200` story remains `307` plus `404`

2. The May 6 `404` sample is more actionable than the previous mostly-scanner-dominated day
- stale image/asset paths are now a large visible cluster
- stale whitepaper/content URLs also appear repeatedly in the sample
- legacy or old-path misses such as `/api-docs.html`, `/platform/ai/aip/...`, and `/events/6/...` are present too

3. The May 6 `307` sample remains consistent with redirect normalization and legacy-path handling
- sampled paths are largely old content, legacy route families, or redirect entrypoints
- the visible user agents are heavily crawler/unfurl oriented

4. Exact May 6 totals for `404` and `307` are currently blocked by backend pagination behavior
- `hasMoreRows = true` suggests more data exists
- but page advancement currently repeats page 0 data instead of exposing new rows
- because of that, this report should be treated as a bounded operational snapshot, not an exact full-day metric report

## Recommended next actions

1. Investigate the missing image / asset cluster first
- `/_next/image`
- `/assets/images/07-blog/event-thumb-1.png`
- `/assets/images/07-blog/event-thumb-2.png`
- `/assets/images/07-blog/event-thumb-3.png`
- `/assets/images/07-blog/event-thumb-4.png`
- `/assets/images/07-blog/event-thumb-6.png`
- `/assets/image/blog/21/thumbnail.png`
- `/assets/image/blog/22/thumbnail.png`

2. Review the stale whitepaper/content inbound path family
- `/resources/discover/whitepapers/15/redefining-pam-for-the-mcp-era`
- `/resources/discover/whitepapers/16/next-step-mcp-pam`
- `/resources/discover/whitepapers/17/ai-autonomous-access-control`
- `/resources/discover/whitepapers/18/uncovering-mcp-security`
- `/resources/discover/whitepapers/19/google-agentspace-vs-querypie-mcp-pam`
- `/resources/discover/white-paper/17/mcp-security-threats`
- `/resources/discover/white-paper/18/uncovering-mcp-security`

3. Review the legacy / stale route misses that look potentially user-facing
- `/platform/ai/aip/fde-services`
- `/platform/ai/aip/mcp-gateway`
- `/platform/ai/aip/usage-based-llm`
- `/api-docs.html`
- `/events/6/kansai-ai-meetup-vol-3`

4. Continue separating scanner noise from actionable misses
- keep ignoring WordPress / PHPUnit probes for product triage unless they indicate a security issue
- focus first on repeated asset and content-style paths that could come from real inbound links, crawlers, or stale site references
