# Vercel Runtime Log - May 16

Date: 2026-05-16
Audit performed: 2026-05-16 13:56:56 KST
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
- [Vercel Runtime Log - May 17](Vercel-Runtime-Log---May-17)
Product repo main snapshot used for this audit: `9833fda3c1b4a0624b06b9b0bfa3633260d34e61` (`docs: add MDX collection inventory (#543)`)
Vercel project: `corp-web-japan`

## Scope

- Project checked: `corp-web-japan`
- Environment: `production`
- KST window requested:
  - `2026-05-16 00:00:00` to `2026-05-17 00:00:00`
- Effective data range:
  - current-day logs available up to the audit time, not a completed full day
  - the latest broad-sample row visible in this collection was around `2026-05-16 13:52:04 KST`
- Focus:
  - non-`200` runtime-log responses grouped by `(uri, http code)`
  - whether any production `5xx` issue was visible
  - high-volume `404`/`307` patterns in the accessible top-set

Important data-integrity note:
- Vercel historical log output again showed repeated JSON rows and a roughly 50-unique-row plateau for broad/high-volume status queries.
- Counts below are visible deduped top-set counts, not authoritative full-day traffic totals.
- Manual live checks were run after the May 16 log sample and may appear in later same-day runtime logs if the window is recomputed.

## Method and retrieval behavior

This page used the current Vercel CLI historical query path:

```bash
vercel logs --project corp-web-japan --environment production \
  --since '2026-05-16T00:00:00+09:00' \
  --until '2026-05-17T00:00:00+09:00' \
  --json --no-branch --scope querypie
```

Status-specific queries were also run for `307`, `404`, `500`, `502`, `503`, and `504`. A separate `--level error` check was client-side filtered for `5xx` rows.

Current measurement notes:
- The broad `all` query emitted `1000` JSON rows and deduped to `50` unique log IDs.
- Broad sample status mix: `200`: 39, `307`: 11.
- The direct `307` query emitted `1000` JSON rows and deduped to `50` unique log IDs.
- The direct `404` query emitted `32` JSON rows and deduped to `32` unique log IDs.
- Direct `500`, `502`, `503`, and `504` queries returned `0`, `0`, `0`, and `0` unique rows respectively.
- `--level error` client-side `5xx` filter returned `0` unique rows.

## Executive summary

1. No production `5xx` entries were visible for 2026-05-16 in the currently accessible Vercel runtime logs.
- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`
- `--level error` client-side `5xx` filter: `0`
- The currently visible signal is redirect/404 housekeeping and scanner or stale-path noise, not server-error instability.

2. The May 16 broad sample is mostly normal `200` traffic plus visible redirect/canonicalization rows.
- broad unique sample: `50` rows
- top `200` examples include `/`, `/contact-us`, resource indexes, and publication/detail routes where present

3. The direct `404` set contains `32` visible rows.
- top visible buckets include `/ip`, `/platforms/aip`, `/platforms/acp`, `/sitemap_index.xml`, secret/config probes, app-association/icon probes, and legacy `/posts/event/...` paths

4. The visible `307` set contains `50` rows.
- most rows are expected redirects or maintained forwarding/canonicalization behavior, including `/services/fde`, legacy `/features/...`, `/api-docs.html`, and route-normalization surfaces where present

## Status checks

### A. Broad production top-set

- Raw JSON lines emitted: `1000`
- Unique log IDs: `50`
- Status mix in the unique broad sample: `200`: 39, `307`: 11

Top visible `(uri, http code)` pairs from the broad sample:

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/` | `200` | 9 |
| `/contact-us` | `200` | 5 |
| `/platforms/aip` | `307` | 3 |
| `/blog` | `200` | 2 |
| `/introduction-deck/1/querypie-aip` | `200` | 2 |
| `/whitepapers` | `200` | 1 |
| `/events` | `200` | 1 |
| `/about-us` | `200` | 1 |
| `/certifications` | `200` | 1 |
| `/news` | `200` | 1 |
| `/whitepapers/24/ai-transformation-japan/pdf` | `200` | 1 |
| `/cookie-preference` | `200` | 1 |
| `/terms-of-service` | `200` | 1 |
| `/eula` | `200` | 1 |
| `/privacy-policy` | `200` | 1 |
| `/use-cases/14/credit-check-ai-agent` | `200` | 1 |
| `/api-docs.html` | `307` | 1 |
| `/use-cases/25/portfolio-insight-ai-agent` | `200` | 1 |
| `/blog/3/querypie-team-success-secrets` | `200` | 1 |
| `/blog/20/nextjs-server-action-security` | `200` | 1 |


Representative latest broad rows:

- `2026-05-16 13:52:04 KST` — `200` `/whitepapers` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M`
- `2026-05-16 13:52:04 KST` — `200` `/blog` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M`
- `2026-05-16 13:52:03 KST` — `200` `/events` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M`
- `2026-05-16 13:52:03 KST` — `200` `/about-us` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M`
- `2026-05-16 13:52:03 KST` — `200` `/certifications` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M`
- `2026-05-16 13:52:03 KST` — `200` `/news` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M`
- `2026-05-16 13:52:03 KST` — `200` `/contact-us` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M`
- `2026-05-16 13:52:02 KST` — `200` `/whitepapers/24/ai-transformation-japan/pdf` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M`


### B. Direct `307` findings

Direct `307` visible top-set: `50` unique rows

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/services/fde` | `307` | 5 |
| `/platforms/aip` | `307` | 3 |
| `/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` | `307` | 2 |
| `/features/demo` | `307` | 2 |
| `/features/documentation/white-paper/12/querypie-grpc-dast-security` | `307` | 2 |
| `/api-docs.html` | `307` | 1 |
| `/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` | `307` | 1 |
| `/features/demo/acp-features/10/use-web-terminal` | `307` | 1 |
| `/features/demo/use-cases/21/incident-mgmt-ai-agent` | `307` | 1 |
| `/platforms/acp` | `307` | 1 |
| `/solutions/aip/integrations` | `307` | 1 |
| `/features/documentation` | `307` | 1 |
| `/features/demo/use-cases/12/work-collaboration-agent` | `307` | 1 |
| `/ja/company/about-us` | `307` | 1 |
| `/ko` | `307` | 1 |
| `/solutions/aip/usage-based-llm` | `307` | 1 |
| `/solutions/acp/integrations` | `307` | 1 |
| `/features/documentation/blog/13/what-businesses-can-learn-from-sentiment-analysis` | `307` | 1 |
| `/ja/features/documentation/white-paper/27/llm-evaluation-agentic-rag-part2` | `307` | 1 |
| `/company/about-us` | `307` | 1 |
| `/ko/features/documentation/white-paper/11/efficient-audit-log-management` | `307` | 1 |
| `/whitepapers/25/thumbnail.png` | `307` | 1 |
| `/features/documentation/white-paper/29/ai-agent-guardrails-governance-2026-implementation` | `307` | 1 |
| `/resources/discover/white-paper/18/uncovering-mcp-security` | `307` | 1 |
| `/features/documentation/white-paper/4/transaction-free-change-data-capture-system` | `307` | 1 |


Representative latest `307` rows:

- `2026-05-16 13:43:22 KST` — `307` `/api-docs.html` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M`
- `2026-05-16 13:19:34 KST` — `307` `/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M`
- `2026-05-16 13:19:11 KST` — `307` `/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M` — `[runtime-missing-redirect] {"requestedPath":"/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026","redirectTarget":"https://www.querypie.com/features/documentation/...`
- `2026-05-16 12:54:43 KST` — `307` `/features/demo/acp-features/10/use-web-terminal` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M` — `[runtime-missing-redirect] {"requestedPath":"/features/demo/acp-features/10/use-web-terminal","redirectTarget":"https://www.querypie.com/features/demo/acp-features/10/use-web-terminal","h...`
- `2026-05-16 12:46:41 KST` — `307` `/features/demo/use-cases/21/incident-mgmt-ai-agent` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M` — `[runtime-missing-redirect] {"requestedPath":"/features/demo/use-cases/21/incident-mgmt-ai-agent","redirectTarget":"https://www.querypie.com/features/demo/use-cases/21/incident-mgmt-ai-age...`
- `2026-05-16 12:36:40 KST` — `307` `/platforms/aip` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M`
- `2026-05-16 12:36:40 KST` — `307` `/platforms/aip` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M`
- `2026-05-16 12:36:38 KST` — `307` `/platforms/acp` — source `serverless`, deployment `dpl_GAtFkDGyVaHjGNHq6Qa3KNdE8V3M`


Interpretation:
- `/services/fde`, `/services/aip`, `/services/acp`, `/solutions/aip`, `/solutions/acp`, and similar rows are consistent with known route normalization or forwarding behavior depending on the path.
- legacy `/features/...`, `/resources/discover/...`, `/ja/...`, and `/ko/...` rows continue to be forwarding entries and do not indicate application failure by themselves.
- `/platforms/aip` and `/platforms/acp` changed from 404 to current 307 behavior by the May 16 live recheck, so evaluate those against current route policy before taking further action.

### C. Direct `404` findings

Direct `404` visible rows: `32`

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/ip` | `404` | 7 |
| `/platforms/aip` | `404` | 3 |
| `/platforms/acp` | `404` | 3 |
| `/sitemap_index.xml` | `404` | 2 |
| `/privacy-policy-en` | `404` | 1 |
| `/.well-known/traffic-advice` | `404` | 1 |
| `/.aws/credentials` | `404` | 1 |
| `/firebase-service-account.json` | `404` | 1 |
| `/app/.env` | `404` | 1 |
| `/google-service-account.json` | `404` | 1 |
| `/service-account.json` | `404` | 1 |
| `/serviceAccountKey.json` | `404` | 1 |
| `/credentials.json` | `404` | 1 |
| `/secrets.json` | `404` | 1 |
| `/posts/event/5` | `404` | 1 |
| `/apple-touch-icon-precomposed.png` | `404` | 1 |
| `/apple-touch-icon.png` | `404` | 1 |
| `/assets/images/07-blog/event-thumb-6.png` | `404` | 1 |
| `/s/_/ytembeds/_/ss/k=ytembeds.base.CGmingXP4lc.L.W.O/am=AAAAIA/d=0/br=1/rs=AGKMywHYSQT8PU9-4C4LaRhbuvmFHCgVlQ` | `404` | 1 |
| `/ads.txt` | `404` | 1 |
| `/posts/event/3` | `404` | 1 |


Representative latest `404` rows:

- `2026-05-16 11:58:10 KST` — `404` `/platforms/aip` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/platforms/aip","host":"querypie.ai","referer":null,"userAgent":"curl/8.7.1"}`
- `2026-05-16 11:58:09 KST` — `404` `/platforms/acp` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/platforms/acp","host":"querypie.ai","referer":null,"userAgent":"curl/8.7.1"}`
- `2026-05-16 11:07:09 KST` — `404` `/privacy-policy-en` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/privacy-policy-en","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko)...`
- `2026-05-16 11:05:51 KST` — `404` `/.well-known/traffic-advice` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/.well-known/traffic-advice","host":"querypie.ai","referer":null,"userAgent":"Chrome Privacy Preserving Prefetch Proxy"}`
- `2026-05-16 10:46:54 KST` — `404` `/.aws/credentials` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/.aws/credentials","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) ...`
- `2026-05-16 10:46:54 KST` — `404` `/firebase-service-account.json` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/firebase-service-account.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTM...`
- `2026-05-16 10:46:54 KST` — `404` `/app/.env` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/app/.env","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:149.0) Gecko/20100101 Firefox/149.0"}`
- `2026-05-16 10:46:54 KST` — `404` `/google-service-account.json` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/google-service-account.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (iPhone; CPU iPhone OS 18_4 like Mac OS X) AppleWebKit/605.1.15 ...`
- `2026-05-16 10:46:54 KST` — `404` `/service-account.json` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/service-account.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Ch...`
- `2026-05-16 10:46:54 KST` — `404` `/serviceAccountKey.json` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/serviceAccountKey.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15 (KHTML, like...`


Interpretation:
- secret/config file paths such as `/.aws/credentials`, `/firebase-service-account.json`, `/serviceAccountKey.json`, `/credentials.json`, and `/secrets.json` are scanner noise.
- `/xmlrpc.php`, app-association files, `ads.txt`, `sitemap_index.xml`, and similar discovery paths are crawler/client-discovery noise unless they become explicit product requirements.
- `/posts/event/...` is a legacy-posts-shaped path and should remain no-action unless there is evidence of a current first-party production link.
- `/platforms/aip` and `/platforms/acp` appeared as 404 rows earlier in the window, but the current live recheck returns 307 redirects.

### D. Direct `5xx` findings

- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`
- `--level error` client-side `5xx` filter: `0`

No production `5xx` runtime-log entries were visible for this window through the checked status-specific queries.

## Manual live rechecks after log collection

Manual live checks were run after the May 16 log sample and may appear in later same-day runtime logs if the window is recomputed.

- [production] `/platforms/aip` -> `307 -> https://www.querypie.com/ja/solutions/aip`
- [production] `/platforms/acp` -> `307 -> https://www.querypie.com/ja/solutions/acp`
- [production] `/services/fde` -> `307 -> https://www.querypie.com/ja/solutions/aip/fde-services`
- [production] `/api-docs.html` -> `307 -> https://docs.querypie.com/ja/api-reference`
- [production] `/ip` -> `404`
- [production] `/sitemap_index.xml` -> `404`
- [production] `/privacy-policy-en` -> `404`
- [production] `/posts/event/3` -> `404`
- [production] `/posts/event/5` -> `404`

Interpretation:
- `/platforms/aip` and `/platforms/acp` currently redirect to the corresponding upstream `www.querypie.com/ja/solutions/...` pages; earlier 404 rows in the log window are no longer the current live behavior.
- `/api-docs.html` currently redirects to the docs API reference and matches the known replacement target.
- `/ip`, `/sitemap_index.xml`, `/privacy-policy-en`, and generic `/posts/event/...` paths remain current production 404s and should not be converted into redirects without explicit product or route-policy evidence.

## Practical conclusions

1. 2026-05-16 so far does not show an active production server-error incident in the accessible runtime logs.

2. The main operational signal is redirect/404 housekeeping and scanner/stale-path noise.
- route-like: `/platforms/aip`, `/platforms/acp`, and legacy `/posts/event/...` traffic
- scanner/crawler: secret/config probes, WordPress/discovery paths, app-association/icon paths, and generic business-directory probes
- redirect/canonicalization: `/services/fde`, `/api-docs.html`, legacy `/features/...`, and locale-prefixed forwarding rows

3. Treat visible counts as sampled top-set evidence because the Vercel CLI emitted repeated rows and plateaued around 50 unique rows for high-volume queries.

## Recommended next actions

1. Keep `5xx` as clean for this current-day audit window based on the currently accessible runtime logs.

2. Treat `/platforms/aip` and `/platforms/acp` as current redirects after the May 16 live recheck; no immediate route-add action is needed from the earlier 404 rows alone.

3. Keep `/posts/event/...` as no-action unless there is evidence of a current first-party production link.
- current repo policy intentionally avoids generic `/posts/...` compatibility surfaces

4. Treat scanner/probe rows as monitoring noise unless a product requirement explicitly asks for those files or endpoints.
