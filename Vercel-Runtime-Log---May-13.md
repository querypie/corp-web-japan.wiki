# Vercel Runtime Log - May 13

Date: 2026-05-13
Audit performed: 2026-05-14 19:57:01 KST
Repo wiki: `querypie/corp-web-japan`
Reference pages:
- [Vercel Runtime Log - Apr 25](Vercel-Runtime-Log---Apr-25)
- [Vercel Runtime Log - Apr 25 through Apr 27](Vercel-Runtime-Log---Apr-25-and-Apr-27)
- [Vercel Runtime Log - Apr 28 through May 5](Vercel-Runtime-Log---Apr-28-through-May-5)
- [Vercel Runtime Log - May 6](Vercel-Runtime-Log---May-6)
- [Vercel Runtime Log - May 7](Vercel-Runtime-Log---May-7)
- [Vercel Runtime Log - May 8](Vercel-Runtime-Log---May-8)
Product repo main snapshot used for this audit: `997cd958d0bac388d8f6a9d532b485688cb1e958` (`refactor: normalize legal MDX source (#494)`)
Vercel project: `corp-web-japan`

## Scope

- Project checked: `corp-web-japan`
- Environment: `production`
- KST window queried:
  - `2026-05-13 00:00:00` to `2026-05-14 00:00:00`
- Focus:
  - non-`200` runtime-log responses grouped by `(uri, http code)`
  - whether any production `5xx` issue was visible on May 13
  - route-like `404` rows that may need separate follow-up

## Method and retrieval behavior

This page used the current Vercel CLI historical query path:

```bash
vercel logs --project corp-web-japan --environment production \
  --since '2026-05-13T00:00:00+09:00' \
  --until '2026-05-14T00:00:00+09:00' \
  --json --no-branch --scope querypie
```

Status-specific queries were also run for `307`, `404`, `500`, `502`, `503`, and `504`.

Current measurement notes:
- The broad `all` query emitted `1000` JSON rows but deduped to `50` unique log IDs, so the broad set is a sampled top-set rather than a traffic total.
- The direct `307` query returned `24` unique rows.
- The direct `404` query returned `3` unique rows.
- Direct `500`, `502`, `503`, and `504` queries returned zero rows.

## Executive summary

1. No production `5xx` entries were visible for May 13 in the currently accessible Vercel runtime logs.
- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`

2. May 13 production `404` volume was small in the accessible direct filter.
- direct `404` rows: `3`
- visible paths:
  - `/t/platforms/aip`
  - `/assets/image/blog/23/thumbnail.png`
  - `/_next/image`

3. May 13 `307` rows mostly look like expected redirect/normalization behavior.
- direct `307` rows: `24`
- many rows are legacy `querypie.com` path redirects logged by `[runtime-missing-redirect]`
- no broad redirect instability is visible from this snapshot

## Status checks

### A. Broad production top-set

- Raw JSON lines emitted: `1000`
- Unique log IDs: `50`
- Status mix in the unique broad sample: `200`: 30, `307`: 20

Top visible `(uri, http code)` pairs from the broad sample:

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/` | `200` | 4 |
| `/contact-us` | `200` | 2 |
| `/solutions/ai-crew` | `200` | 2 |
| `/solutions/ai-dashi` | `200` | 2 |
| `/demo/use-cases` | `200` | 2 |
| `/demo/aip` | `200` | 2 |
| `/resources` | `200` | 2 |
| `/introduction-deck` | `200` | 2 |
| `/features/documentation/white-paper/26/llm-evaluation-agentic-rag-part1` | `307` | 1 |
| `/features/demo/acp-features/10/submit-server-access-workflow` | `307` | 1 |
| `/features/documentation/white-paper/30/saas-end-or-evolution` | `307` | 1 |
| `/solutions/aip/integrations` | `307` | 1 |
| `/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` | `307` | 1 |
| `/features/documentation/blog/29/ai-attack-tool-firewall-breach-data-protection` | `307` | 1 |
| `/features/documentation/blog/3/querypie-team-success-secrets` | `307` | 1 |

### B. Direct `307` findings

Direct `307` rows: `24`

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/features/documentation/white-paper/26/llm-evaluation-agentic-rag-part1` | `307` | 1 |
| `/features/demo/acp-features/10/submit-server-access-workflow` | `307` | 1 |
| `/features/documentation/white-paper/30/saas-end-or-evolution` | `307` | 1 |
| `/solutions/aip/integrations` | `307` | 1 |
| `/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` | `307` | 1 |
| `/features/documentation/blog/29/ai-attack-tool-firewall-breach-data-protection` | `307` | 1 |
| `/features/documentation/blog/3/querypie-team-success-secrets` | `307` | 1 |
| `/features/demo/use-cases/29/seo-analyst` | `307` | 1 |
| `/features/documentation/white-paper/14/reverse-tunneling-jumphost-solution` | `307` | 1 |
| `/features/documentation/blog/6/integration-connection-paradigm` | `307` | 1 |
| `/features/demo/use-cases/28/quotation-analyze-ai-agent` | `307` | 1 |
| `/features/demo/use-cases/27/quotation-ai-agent` | `307` | 1 |
| `/features/documentation/blog/28/ai-security-threat-map-2026-cxo` | `307` | 1 |
| `/features/documentation/blog/27/shadow-ai-risk-cxo-countermeasures` | `307` | 1 |
| `/features/documentation/blog/14/data-observability` | `307` | 1 |
| `/features/documentation/blog/12/internal-data-leaks` | `307` | 1 |
| `/ko/features/documentation/white-paper/23/rag-security-querypie-builds-the-bridge` | `307` | 1 |
| `/news/14/pr@querypie.com` | `307` | 1 |
| `/services/aip` | `307` | 1 |
| `/services/acp` | `307` | 1 |
| `/about-us` | `307` | 1 |
| `/certifications` | `307` | 1 |
| `/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` | `307` | 1 |
| `/features/demo/use-cases/18/baggage-operations-ai-agent` | `307` | 1 |

Interpretation:
- the visible `307` rows are mostly expected redirect surfaces or legacy path forwarding
- rows such as `/services/aip`, `/services/acp`, `/about-us`, and `/certifications` are consistent with known public-route normalization behavior
- legacy `/features/...` rows redirect to upstream `querypie.com` targets and should not be interpreted as application failures by default

### C. Direct `404` findings

Direct `404` rows: `3`

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/t/platforms/aip` | `404` | 1 |
| `/assets/image/blog/23/thumbnail.png` | `404` | 1 |
| `/_next/image` | `404` | 1 |

Representative `404` rows:

- `2026-05-13 22:17:11 KST` — `404` `/t/platforms/aip` — source `serverless`, deployment `dpl_822tHbszJVcsnFvKgwSgoygG2YpK` — `[runtime-404] {"requestedPath":"/t/platforms/aip","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like G`
- `2026-05-13 21:11:19 KST` — `404` `/assets/image/blog/23/thumbnail.png` — source `serverless`, deployment `dpl_822tHbszJVcsnFvKgwSgoygG2YpK` — `[runtime-404] {"requestedPath":"/assets/image/blog/23/thumbnail.png","host":"querypie.ai","referer":null,"userAgent":"vercel-image-optimization/1.0"}`
- `2026-05-13 21:11:19 KST` — `404` `/_next/image` — source `static`, deployment `dpl_822tHbszJVcsnFvKgwSgoygG2YpK`

Interpretation:
- `/t/platforms/aip` is a preview-route-shaped path and should be reviewed only if a production-facing link still emits it.
- `/assets/image/blog/23/thumbnail.png` and the paired `/_next/image` row look like a missing image optimization source path.
- These are route/content follow-up candidates, not server-side `5xx` incidents.

### D. Direct `5xx` findings

- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`

No production `5xx` runtime-log entries were visible for the May 13 window through the checked status-specific queries.

## Practical conclusions

1. May 13 does not show an active production server-error incident in the accessible runtime logs.

2. The small `404` set has two actionable-looking follow-up categories:
- verify whether any production page still links to `/t/platforms/aip`
- verify the image source path for blog/whitepaper ID `23` if the broken image recurs

3. The `307` set appears operationally normal for this site.
- keep monitoring redirect rows, but the May 13 snapshot does not show a concentrated redirect failure pattern

## Recommended next actions

1. Treat May 13 `5xx` as clean based on the currently accessible runtime logs.

2. If image 404s recur, inspect the local content record that references `/assets/image/blog/23/thumbnail.png` and compare it with the current route-aligned public asset convention.

3. If `/t/platforms/aip` appears again in production logs, check whether it comes from stale crawler traffic or from a still-live production link before implementing any redirect or route restoration.
