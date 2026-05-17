# Vercel Runtime Log - May 17

Date: 2026-05-17
Audit performed: 2026-05-17 22:15:50 KST
Repo wiki: `querypie/corp-web-japan`
Reference pages:
- [Vercel Runtime Log - Apr 25](Vercel-Runtime-Log---Apr-25)
- [Vercel Runtime Log - Apr 25 through Apr 27](Vercel-Runtime-Log---Apr-25-and-Apr-27)
- [Vercel Runtime Log - Apr 28 through May 5](Vercel-Runtime-Log---Apr-28-through-May-5)
- [Vercel Runtime Log - May 6](Vercel-Runtime-Log---May-6)
- [Vercel Runtime Log - May 7](Vercel-Runtime-Log---May-7)
- [Vercel Runtime Log - May 8](Vercel-Runtime-Log---May-8)
- [Vercel Runtime Log - May 13](Vercel-Runtime-Log---May-13)
- [Vercel Runtime Log - May 14](Vercel-Runtime-Log---May-14)
- [Vercel Runtime Log - May 15](Vercel-Runtime-Log---May-15)
- [Vercel Runtime Log - May 16](Vercel-Runtime-Log---May-16)
Product repo main snapshot used for this audit: `62cd9dc800df86c90eca967e8fb4fe37464394e5` (`fix: align ACP child FAQ UI with live page (#570)`)
Vercel project: `corp-web-japan`

## Scope

- Project checked: `corp-web-japan`
- Environment: `production`
- KST window requested:
  - `2026-05-17 00:00:00` to `2026-05-18 00:00:00`
- Effective data range:
  - current-day logs available up to the audit time, not a completed full day
  - the latest broad-sample row visible in this collection was around `2026-05-17 22:15:49 KST`
- Focus:
  - non-`200` runtime-log responses grouped by `(uri, http code)`
  - whether any production `5xx` issue was visible
  - high-volume `404`/`307` patterns in the accessible top-set

Important data-integrity note:
- Vercel historical log output again emitted repeated JSON rows and plateaued at roughly `50` unique rows for broad/high-volume status queries.
- Counts below are visible deduped top-set counts, not authoritative full-day traffic totals.
- Manual live checks were run after the May 17 log sample and may appear in later same-day runtime logs if the window is recomputed.

## Method and retrieval behavior

This page used the current Vercel CLI historical query path:

```bash
vercel logs --project corp-web-japan --environment production \
  --since '2026-05-17T00:00:00+09:00' \
  --until '2026-05-18T00:00:00+09:00' \
  --json --no-branch --scope querypie
```

Status-specific queries were also run for `307`, `404`, `500`, `502`, `503`, and `504`. A separate `--level error` check was client-side filtered for `5xx` rows.

Current measurement notes:
- The broad `all` query emitted `1000` JSON rows and deduped to `50` unique log IDs.
- Broad sample status mix: `200`: 26, `307`: 12, `404`: 12.
- The direct `307` query emitted `1000` JSON rows and deduped to `50` unique log IDs.
- The direct `404` query emitted `1000` JSON rows and deduped to `50` unique log IDs.
- Direct `500`, `502`, `503`, and `504` queries returned `0`, `0`, `0`, and `0` unique rows respectively.
- `--level error` client-side `5xx` filter returned `0` unique rows.

## Executive summary

1. No production `5xx` entries were visible for 2026-05-17 in the currently accessible Vercel runtime logs.
- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`
- `--level error` client-side `5xx` filter: `0`
- The currently visible signal is redirect/404 housekeeping and bot/stale-path noise, not server-error instability.

2. The May 17 broad sample contains normal `200` traffic plus visible redirect/canonicalization and `404` rows.
- broad unique sample: `50` rows
- broad status mix: `200`: 26, `307`: 12, `404`: 12
- top `200` examples include `/`, `/contact-us`, event detail routes, use-case/detail demo routes, and publication/detail routes where present

3. The direct `404` set plateaued at `50` visible rows.
- top visible buckets are company/contact-like generic paths such as `/contact`, `/our-team`, `/leadership`, `/legal`, `/team`, `/enterprise`, `/imprint`, `/sales`, plus `/people`, `/support`, and one legacy asset path
- representative rows show `referer: null` and `userAgent: python-requests/2.31.0`, which points to scripted probing rather than an obvious first-party navigation bug

4. The visible `307` set plateaued at `50` rows.
- most rows are expected forwarding/canonicalization behavior, including legacy `/features/...`, `/ja/...`, `/company...`, `/api-docs.html`, old platform aliases, and route-normalization surfaces where present

## Status checks

### A. Broad production top-set

- Raw JSON lines emitted: `1000`
- Unique log IDs: `50`
- Status mix in the unique broad sample: `200`: 26, `307`: 12, `404`: 12

Top visible `(uri, http code)` pairs from the broad sample:

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/` | `200` | 17 |
| `/contact` | `404` | 3 |
| `/contact-us` | `200` | 3 |
| `/enterprise` | `404` | 2 |
| `/imprint` | `404` | 2 |
| `/leadership` | `404` | 2 |
| `/ja/features/documentation/white-paper/17/ai-autonomous-access-control` | `307` | 1 |
| `/ja` | `307` | 1 |
| `/events/28/air-company-ai-agent-security-webinar` | `200` | 1 |
| `/features/documentation/white-paper/16/next-step-mcp-pam` | `307` | 1 |
| `/blog/5/technology-humanity-convergence` | `200` | 1 |
| `/features/documentation/blog/2/querypie-cracking-global-markets` | `307` | 1 |
| `/ja/features/documentation/blog/2/querypie-cracking-global-markets` | `307` | 1 |
| `/features/demo/use-cases/27/quotation-ai-agent` | `307` | 1 |
| `/events/18/air-company-querypie-mcp-webinar` | `200` | 1 |
| `/ja/features/demo/use-cases/27/quotation-ai-agent` | `307` | 1 |
| `/api-docs.html` | `307` | 1 |
| `/features/demo/use-cases/11/security-audit-agent` | `307` | 1 |
| `/demo/acp/12/grant-permissions-users-2` | `200` | 1 |
| `/events/4/flex-querypie-secrets` | `200` | 1 |

Representative latest broad rows:

- `2026-05-17 22:15:49 KST` — `307` `/ja/features/documentation/white-paper/17/ai-autonomous-access-control` — source `serverless`, deployment `dpl_5bCJo5poBkdXwD294AHF8kKkDYxa`
- `2026-05-17 22:15:08 KST` — `200` `/` — source `serverless`, deployment `dpl_5bCJo5poBkdXwD294AHF8kKkDYxa`
- `2026-05-17 22:15:07 KST` — `200` `/` — source `serverless`, deployment `dpl_5bCJo5poBkdXwD294AHF8kKkDYxa`
- `2026-05-17 22:15:06 KST` — `200` `/` — source `serverless`, deployment `dpl_5bCJo5poBkdXwD294AHF8kKkDYxa`
- `2026-05-17 22:08:49 KST` — `200` `/` — source `serverless`, deployment `dpl_8aFToEdPf1oeU97h7qP6VaoQDkHW`
- `2026-05-17 22:05:04 KST` — `200` `/` — source `serverless`, deployment `dpl_8aFToEdPf1oeU97h7qP6VaoQDkHW`
- `2026-05-17 22:05:03 KST` — `307` `/ja` — source `serverless`, deployment `dpl_8aFToEdPf1oeU97h7qP6VaoQDkHW`
- `2026-05-17 22:02:15 KST` — `200` `/events/28/air-company-ai-agent-security-webinar` — source `serverless`, deployment `dpl_8aFToEdPf1oeU97h7qP6VaoQDkHW`

### B. Direct `307` findings

Direct `307` visible top-set: `50` unique rows

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/company` | `307` | 6 |
| `/features/documentation/blog/2/querypie-cracking-global-markets` | `307` | 2 |
| `/company/news` | `307` | 2 |
| `/whitepapers/15/cyberark.com` | `307` | 2 |
| `/solutions/aip/integrations` | `307` | 2 |
| `/features/demo/use-cases/17/aircraft-maintenance-ai-agent` | `307` | 2 |
| `/ja/features/documentation/white-paper/17/ai-autonomous-access-control` | `307` | 1 |
| `/ja` | `307` | 1 |
| `/features/documentation/white-paper/16/next-step-mcp-pam` | `307` | 1 |
| `/ja/features/documentation/blog/2/querypie-cracking-global-markets` | `307` | 1 |
| `/features/demo/use-cases/27/quotation-ai-agent` | `307` | 1 |
| `/ja/features/demo/use-cases/27/quotation-ai-agent` | `307` | 1 |
| `/api-docs.html` | `307` | 1 |
| `/features/demo/use-cases/11/security-audit-agent` | `307` | 1 |
| `/features/documentation/glossary-items` | `307` | 1 |
| `/features/documentation/blog/4/multi-cloud-kubernetes-access-control` | `307` | 1 |
| `/ja/features/demo/use-cases/20/military-hr-ai-agent` | `307` | 1 |
| `/ko/features/documentation/white-paper/3/parsing-sql-query-structural-interface` | `307` | 1 |
| `/ja/privacy-policy-en` | `307` | 1 |
| `/platform/ai/aip/mcp-gateway` | `307` | 1 |

Representative latest `307` rows:

- `2026-05-17 22:15:49 KST` — `307` `/ja/features/documentation/white-paper/17/ai-autonomous-access-control` — source `serverless`, deployment `dpl_5bCJo5poBkdXwD294AHF8kKkDYxa`
- `2026-05-17 22:05:03 KST` — `307` `/ja` — source `serverless`, deployment `dpl_8aFToEdPf1oeU97h7qP6VaoQDkHW`
- `2026-05-17 21:54:41 KST` — `307` `/features/documentation/white-paper/16/next-step-mcp-pam` — source `serverless`, deployment `dpl_8aFToEdPf1oeU97h7qP6VaoQDkHW` — `[runtime-missing-redirect] {"requestedPath":"/features/documentation/white-paper/16/next-step-mcp-pam","redirectTarget":"https://www.querypie.com/features/documentation/white-paper...`
- `2026-05-17 21:35:57 KST` — `307` `/features/documentation/blog/2/querypie-cracking-global-markets` — source `serverless`, deployment `dpl_4A6Cy2QC8UVY1sEYKDFTeoTKPVeR` — `[runtime-missing-redirect] {"requestedPath":"/features/documentation/blog/2/querypie-cracking-global-markets","redirectTarget":"https://www.querypie.com/features/documentation/blog...`
- `2026-05-17 21:35:56 KST` — `307` `/ja/features/documentation/blog/2/querypie-cracking-global-markets` — source `serverless`, deployment `dpl_4A6Cy2QC8UVY1sEYKDFTeoTKPVeR`
- `2026-05-17 21:31:55 KST` — `307` `/features/demo/use-cases/27/quotation-ai-agent` — source `serverless`, deployment `dpl_4A6Cy2QC8UVY1sEYKDFTeoTKPVeR` — `[runtime-missing-redirect] {"requestedPath":"/features/demo/use-cases/27/quotation-ai-agent","redirectTarget":"https://www.querypie.com/features/demo/use-cases/27/quotation-ai-agen...`
- `2026-05-17 21:21:45 KST` — `307` `/api-docs.html` — source `serverless`, deployment `dpl_4A6Cy2QC8UVY1sEYKDFTeoTKPVeR`

Interpretation:
- `/api-docs.html` is consistent with the intended docs API reference redirect.
- `/company/news` currently redirects to the local `/news` route.
- `/platform/ai/aip/mcp-gateway` currently redirects to the local `/platforms/aip/mcp-gateway` route.
- legacy `/features/...`, `/ja/...`, `/ko/...`, and similar rows continue to be forwarding entries and do not indicate application failure by themselves.
- `/company` and `/solutions/aip/integrations` still forward to upstream `www.querypie.com` paths as of the live recheck below; treat them as route-policy follow-up candidates only if current public-site replacement scope requires them.

### C. Direct `404` findings

Direct `404` visible top-set: `50` unique rows

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/contact` | `404` | 8 |
| `/our-team` | `404` | 8 |
| `/leadership` | `404` | 6 |
| `/legal` | `404` | 6 |
| `/team` | `404` | 5 |
| `/enterprise` | `404` | 4 |
| `/imprint` | `404` | 4 |
| `/sales` | `404` | 4 |
| `/people` | `404` | 2 |
| `/support` | `404` | 2 |
| `/assets/images/07-blog/event-thumb-2.png` | `404` | 1 |

Representative latest `404` rows:

- `2026-05-17 20:19:57 KST` — `404` `/enterprise` — source `serverless`, deployment `dpl_4A6Cy2QC8UVY1sEYKDFTeoTKPVeR` — `[runtime-404] {"requestedPath":"/enterprise","host":"querypie.ai","referer":null,"userAgent":"python-requests/2.31.0"}`
- `2026-05-17 20:19:57 KST` — `404` `/imprint` — source `serverless`, deployment `dpl_4A6Cy2QC8UVY1sEYKDFTeoTKPVeR` — `[runtime-404] {"requestedPath":"/imprint","host":"querypie.ai","referer":null,"userAgent":"python-requests/2.31.0"}`
- `2026-05-17 20:19:57 KST` — `404` `/contact` — source `serverless`, deployment `dpl_4A6Cy2QC8UVY1sEYKDFTeoTKPVeR` — `[runtime-404] {"requestedPath":"/contact","host":"querypie.ai","referer":null,"userAgent":"python-requests/2.31.0"}`
- `2026-05-17 20:19:57 KST` — `404` `/leadership` — source `serverless`, deployment `dpl_4A6Cy2QC8UVY1sEYKDFTeoTKPVeR` — `[runtime-404] {"requestedPath":"/leadership","host":"querypie.ai","referer":null,"userAgent":"python-requests/2.31.0"}`
- `2026-05-17 20:14:08 KST` — `404` `/our-team` — source `serverless`, deployment `dpl_4A6Cy2QC8UVY1sEYKDFTeoTKPVeR` — `[runtime-404] {"requestedPath":"/our-team","host":"querypie.ai","referer":null,"userAgent":"python-requests/2.31.0"}`
- `2026-05-17 20:14:08 KST` — `404` `/team` — source `serverless`, deployment `dpl_4A6Cy2QC8UVY1sEYKDFTeoTKPVeR` — `[runtime-404] {"requestedPath":"/team","host":"querypie.ai","referer":null,"userAgent":"python-requests/2.31.0"}`

Interpretation:
- The top `404` bucket appears to be scripted generic company/contact-path probing because the repeated rows have `referer: null` and `userAgent: python-requests/2.31.0`.
- `/contact` currently remains a production 404, while the intended local route is `/contact-us`.
- `/our-team`, `/leadership`, `/team`, `/people`, and similar company-staff-shaped paths should not become redirects without explicit product evidence.
- `/legal`, `/imprint`, `/enterprise`, `/sales`, and `/support` are generic discovery paths and should not become redirects by default.
- `/assets/images/07-blog/event-thumb-2.png` is a legacy asset-shaped 404. Treat it as no-action unless a current first-party page still emits that exact URL.

### D. Direct `5xx` findings

- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`
- `--level error` client-side `5xx` filter: `0`

No production `5xx` runtime-log entries were visible for this window through the checked status-specific queries.

## Manual live rechecks after log collection

Manual live checks were run after the May 17 log sample and may appear in later same-day runtime logs if the window is recomputed.

- [production] `/contact` -> `404`
- [production] `/our-team` -> `404`
- [production] `/leadership` -> `404`
- [production] `/legal` -> `404`
- [production] `/team` -> `404`
- [production] `/enterprise` -> `404`
- [production] `/imprint` -> `404`
- [production] `/sales` -> `404`
- [production] `/people` -> `404`
- [production] `/support` -> `404`
- [production] `/api-docs.html` -> `307 -> https://docs.querypie.com/ja/api-reference`
- [production] `/company` -> `307 -> https://www.querypie.com/company`
- [production] `/company/news` -> `307 -> https://querypie.ai/news`
- [production] `/solutions/aip/integrations` -> `307 -> https://www.querypie.com/solutions/aip/integrations`
- [production] `/platform/ai/aip/mcp-gateway` -> `307 -> https://querypie.ai/platforms/aip/mcp-gateway`
- [production] `/features/documentation/blog/2/querypie-cracking-global-markets` -> `307 -> https://www.querypie.com/features/documentation/blog/2/querypie-cracking-global-markets`

Interpretation:
- The high-count company/contact-shaped `404` rows are still current production 404s, but the evidence points to scripted probing rather than confirmed first-party broken links.
- Current local production keeps `/contact-us`, not `/contact`; do not add `/contact` as a redirect unless product/marketing route policy explicitly wants it.
- `/company/news` already routes into local `/news`, while `/company` and `/solutions/aip/integrations` still forward to upstream paths.
- `/api-docs.html` and `/platform/ai/aip/mcp-gateway` match intended replacement redirects.

## Practical conclusions

1. 2026-05-17 so far does not show an active production server-error incident in the accessible runtime logs.

2. The main operational signal is redirect/404 housekeeping and scripted generic-path probing.
- generic company/contact-like `404`: `/contact`, `/our-team`, `/leadership`, `/legal`, `/team`, `/enterprise`, `/imprint`, `/sales`, `/people`, `/support`
- redirect/canonicalization: `/company`, `/company/news`, `/api-docs.html`, `/platform/ai/aip/mcp-gateway`, legacy `/features/...`, and locale-prefixed forwarding rows
- normal production traffic: `/`, `/contact-us`, event/detail pages, demo/detail pages, and publication/detail pages

3. Treat visible counts as sampled top-set evidence because the Vercel CLI emitted repeated rows and plateaued around 50 unique rows for high-volume queries.

## Recommended next actions

1. Keep `5xx` as clean for this current-day audit window based on the currently accessible runtime logs.

2. Treat the generic company/contact-shaped `404` paths as no-action unless a separate link audit proves they are emitted by current first-party pages.

3. If route-policy follow-up is desired, prioritize intentional public-route decisions rather than scanner/probe cleanup:
- whether `/contact` should remain 404 or redirect to `/contact-us`
- whether `/company` should remain upstream-forwarding or become a local alias/page
- whether `/solutions/aip/integrations` should keep upstream forwarding or redirect to the local `/platforms/aip/integrations` family

4. Keep scanner/probe and stale-path rows out of redirect-review work unless there is explicit product evidence.
