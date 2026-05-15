# Vercel Runtime Log - May 14

Date: 2026-05-14
Audit performed: 2026-05-15 13:02:58 KST
Repo wiki: `querypie/corp-web-japan`
Reference pages:
- [Vercel Runtime Log - Apr 25](Vercel-Runtime-Log---Apr-25)
- [Vercel Runtime Log - Apr 25 through Apr 27](Vercel-Runtime-Log---Apr-25-and-Apr-27)
- [Vercel Runtime Log - Apr 28 through May 5](Vercel-Runtime-Log---Apr-28-through-May-5)
- [Vercel Runtime Log - May 6](Vercel-Runtime-Log---May-6)
- [Vercel Runtime Log - May 7](Vercel-Runtime-Log---May-7)
- [Vercel Runtime Log - May 8](Vercel-Runtime-Log---May-8)
- [Vercel Runtime Log - May 13](Vercel-Runtime-Log---May-13)
- [Vercel Runtime Log - May 15](Vercel-Runtime-Log---May-15)
Product repo main snapshot used for this audit: `d0c32d876cfc7fd5746a2151e84b83b0ea3d45d5` (`docs: clarify render parity comparison workflow (#515)`)
Vercel project: `corp-web-japan`

## Scope

- Project checked: `corp-web-japan`
- Environment: `production`
- KST window requested:
  - `2026-05-14 00:00:00` to `2026-05-15 00:00:00`
- Effective data range:
  - completed calendar-day window
  - the latest broad-sample row visible in this collection was around `2026-05-14 23:54:59 KST`
- Focus:
  - non-`200` runtime-log responses grouped by `(uri, http code)`
  - whether any production `5xx` issue was visible
  - high-volume `404`/`307` patterns in the accessible top-set

Important data-integrity note:
- Vercel historical log output again showed repeated JSON rows and a roughly 50-unique-row plateau for broad/high-volume status queries.
- Counts below are therefore visible deduped top-set counts, not authoritative full-day traffic totals.
- Manual live checks are listed separately. The May 14 full-day status-specific sample can include manual checks made during the earlier May 14 audit window.

## Method and retrieval behavior

This page used the current Vercel CLI historical query path:

```bash
vercel logs --project corp-web-japan --environment production \
  --since '2026-05-14T00:00:00+09:00' \
  --until '2026-05-15T00:00:00+09:00' \
  --json --no-branch --scope querypie
```

Status-specific queries were also run for `307`, `404`, `500`, `502`, `503`, and `504`. A separate `--level error` check found `0` deduped `5xx` rows for this window.

Current measurement notes:
- The broad `all` query emitted `1000` JSON rows and deduped to `50` unique log IDs.
- Broad sample status mix: `200`: 37, `307`: 8, `404`: 5.
- The direct `307` query emitted `1000` JSON rows and deduped to `50` unique log IDs.
- The direct `404` query emitted `1000` JSON rows and deduped to `50` unique log IDs.
- Direct `500`, `502`, `503`, and `504` queries returned `0`, `0`, `0`, and `0` unique rows respectively.

## Executive summary

1. No production `5xx` entries were visible for 2026-05-14 in the currently accessible Vercel runtime logs.
- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`
- `--level error` client-side `5xx` filter: `0`

2. The completed May 14 window still shows the same main operational signal: `404` route-like/crawler noise, not server errors.
- direct `404` visible top-set: `50` unique rows from `1000` emitted JSON lines
- top route-like rows include `/platforms/aip`, `/platforms/acp`, `/posts/event/1`, and `/posts/event/4`
- static chunk probing under preview-shaped `/t/platforms/aip/.../_next/static/chunks/...` remains present

3. The visible May 14 `307` set continues to look like expected redirect/normalization behavior.
- direct `307` visible top-set: `50` unique rows from `1000` emitted JSON lines
- top examples include `/services/fde`, legal/utility redirects, and legacy `/features/...` forwarding

4. Manual live rechecks after this update still reproduce the representative current behavior: `/platforms/aip` and `/platforms/acp` return `404`, while `/services/fde` and `/news/13/pr@querypie.com` redirect as expected.

## Status checks

### A. Broad production top-set

- Raw JSON lines emitted: `1000`
- Unique log IDs: `50`
- Status mix in the unique broad sample: `200`: 37, `307`: 8, `404`: 5

Top visible `(uri, http code)` pairs from the broad sample:

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/` | `200` | 13 |
| `/contact-us` | `200` | 4 |
| `/solutions/ai-dashi` | `200` | 2 |
| `/events/8/querypie-integrations-scim-slack-vault-ja` | `200` | 1 |
| `/features/documentation/white-paper/22/your-architect-vs-ai-agents` | `307` | 1 |
| `/whitepapers/24/ai-transformation-japan/pdf` | `200` | 1 |
| `/use-cases/7/data-analytics-agent` | `200` | 1 |
| `/blog/1/agentless-philosophy` | `200` | 1 |
| `/solutions/acp/integrations` | `307` | 1 |
| `/features/demo/use-cases/26/investment-analyst-ai-agent` | `307` | 1 |
| `/blog/26/pr@querypie.com` | `307` | 1 |
| `/blog/26/mitoco-buddy-release` | `200` | 1 |
| `/posts/event/4` | `404` | 1 |
| `/features/demo/acp-features/9/submit-role-access-workflow` | `307` | 1 |
| `/apple-touch-icon-120x120.png` | `404` | 1 |
| `/apple-touch-icon-120x120-precomposed.png` | `404` | 1 |
| `/t/platforms/aip` | `200` | 1 |
| `/t/platforms/acp` | `200` | 1 |
| `/blog/2/querypie-cracking-global-markets` | `200` | 1 |
| `/whitepapers/16/next-step-mcp-pam` | `200` | 1 |

Representative latest broad rows:

- `2026-05-14 23:54:59 KST` — `200` `/events/8/querypie-integrations-scim-slack-vault-ja` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r`
- `2026-05-14 23:44:37 KST` — `307` `/features/documentation/white-paper/22/your-architect-vs-ai-agents` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-missing-redirect] {"requestedPath":"/features/documentation/white-paper/22/your-architect-vs-ai-agents","redirectTarget":"https://www.querypie.com/features/documentation/w...`
- `2026-05-14 23:20:47 KST` — `200` `/whitepapers/24/ai-transformation-japan/pdf` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r`
- `2026-05-14 23:16:16 KST` — `200` `/use-cases/7/data-analytics-agent` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r`
- `2026-05-14 23:02:25 KST` — `200` `/blog/1/agentless-philosophy` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r`
- `2026-05-14 22:58:05 KST` — `307` `/solutions/acp/integrations` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-missing-redirect] {"requestedPath":"/solutions/acp/integrations","redirectTarget":"https://www.querypie.com/solutions/acp/integrations?category=all","host":"querypie.ai","...`
- `2026-05-14 22:57:39 KST` — `200` `/` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r`
- `2026-05-14 22:53:36 KST` — `200` `/` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r`

### B. Direct `307` findings

Direct `307` visible top-set: `50` unique rows

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/services/fde` | `307` | 4 |
| `/eula` | `307` | 3 |
| `/privacy-policy` | `307` | 3 |
| `/terms-of-service` | `307` | 3 |
| `/solutions/acp/integrations` | `307` | 2 |
| `/features/documentation/white-paper/24/ai-tranformation-japan` | `307` | 2 |
| `/features/documentation` | `307` | 2 |
| `/features/documentation/blog/24/top-pam-solutions` | `307` | 2 |
| `/cookie-preference` | `307` | 2 |
| `/features/documentation/white-paper/22/your-architect-vs-ai-agents` | `307` | 1 |
| `/features/demo/use-cases/26/investment-analyst-ai-agent` | `307` | 1 |
| `/blog/26/pr@querypie.com` | `307` | 1 |
| `/features/demo/acp-features/9/submit-role-access-workflow` | `307` | 1 |
| `/ja/search` | `307` | 1 |
| `/features/demo/use-cases/5/lg-uplus-daniel-ku` | `307` | 1 |
| `/features/documentation/blog/19/optimize-ec2-costs` | `307` | 1 |
| `/features/documentation/blog/14/data-observability` | `307` | 1 |
| `/ja` | `307` | 1 |
| `/company/about-us` | `307` | 1 |
| `/news/13/pr@querypie.com` | `307` | 1 |
| `/news/14/pr@querypie.com` | `307` | 1 |
| `/features/documentation/white-paper/16/next-step-mcp-pam` | `307` | 1 |
| `/features/documentation/blog/4/multi-cloud-kubernetes-access-control` | `307` | 1 |
| `/solutions/aip/usage-based-llm` | `307` | 1 |
| `/services/aip` | `307` | 1 |

Representative latest `307` rows:

- `2026-05-14 23:44:37 KST` — `307` `/features/documentation/white-paper/22/your-architect-vs-ai-agents` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-missing-redirect] {"requestedPath":"/features/documentation/white-paper/22/your-architect-vs-ai-agents","redirectTarget":"https://www.querypie.com/features/documentation/w...`
- `2026-05-14 22:58:05 KST` — `307` `/solutions/acp/integrations` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-missing-redirect] {"requestedPath":"/solutions/acp/integrations","redirectTarget":"https://www.querypie.com/solutions/acp/integrations?category=all","host":"querypie.ai","...`
- `2026-05-14 22:52:57 KST` — `307` `/features/demo/use-cases/26/investment-analyst-ai-agent` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-missing-redirect] {"requestedPath":"/features/demo/use-cases/26/investment-analyst-ai-agent","redirectTarget":"https://www.querypie.com/features/demo/use-cases/26/investme...`
- `2026-05-14 22:51:21 KST` — `307` `/blog/26/pr@querypie.com` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r`
- `2026-05-14 22:41:31 KST` — `307` `/features/demo/acp-features/9/submit-role-access-workflow` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-missing-redirect] {"requestedPath":"/features/demo/acp-features/9/submit-role-access-workflow","redirectTarget":"https://www.querypie.com/features/demo/acp-features/9/subm...`
- `2026-05-14 21:59:52 KST` — `307` `/ja/search` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r`
- `2026-05-14 21:47:37 KST` — `307` `/features/demo/use-cases/5/lg-uplus-daniel-ku` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-missing-redirect] {"requestedPath":"/features/demo/use-cases/5/lg-uplus-daniel-ku","redirectTarget":"https://www.querypie.com/features/demo/use-cases/5/lg-uplus-daniel-ku"...`
- `2026-05-14 20:57:45 KST` — `307` `/features/documentation/blog/19/optimize-ec2-costs` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-missing-redirect] {"requestedPath":"/features/documentation/blog/19/optimize-ec2-costs","redirectTarget":"https://www.querypie.com/features/documentation/blog/19/optimize-...`

Interpretation:
- `/services/fde`, `/services/aip`, `/services/acp`, `/solutions/aip`, and similar rows are consistent with known route normalization or forwarding behavior depending on the path.
- legal/utility routes such as `/eula`, `/privacy-policy`, `/terms-of-service`, and `/cookie-preference` are redirect or canonicalization surfaces.
- legacy `/features/...` and `/ja/...` rows continue to be forwarding entries and do not indicate application failure by themselves.

### C. Direct `404` findings

Direct `404` visible rows: `50`

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/platforms/aip` | `404` | 5 |
| `/platforms/acp` | `404` | 5 |
| `/posts/event/1` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/0o5va-kx_~zz7.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/01xlw8hd842-c.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/0atfal71e1_pt.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/0pqt~8bl3ukh4.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/10z666t7-w_5v.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/0wavekapxciv4.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/03~yq9q893hmn.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/0mpz.9_kneaab.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/turbopack-07~xwvvafo2tg.js` | `404` | 2 |
| `/posts/event/4` | `404` | 1 |
| `/apple-touch-icon-120x120.png` | `404` | 1 |
| `/apple-touch-icon-120x120-precomposed.png` | `404` | 1 |
| `/assets/image/blog/23/thumbnail.png` | `404` | 1 |
| `/humans.txt` | `404` | 1 |
| `/llms.txt` | `404` | 1 |
| `/.well-known/security.txt` | `404` | 1 |
| `/security.txt` | `404` | 1 |
| `/ads.txt` | `404` | 1 |
| `/wp-json/gravitysmtp/v1/tests/mock-data` | `404` | 1 |
| `/.well-known/traffic-advice` | `404` | 1 |
| `/.well-known/apple-app-site-association` | `404` | 1 |
| `/apple-app-site-association` | `404` | 1 |
| `/t/platforms/aip/usage-based-llm/_next/static/chunks/turbopack-07~xwvvafo2tg.js` | `404` | 1 |
| `/t/platforms/aip/usage-based-llm/_next/static/chunks/0o5va-kx_~zz7.js` | `404` | 1 |
| `/t/platforms/aip/usage-based-llm/_next/static/chunks/03~yq9q893hmn.js` | `404` | 1 |
| `/t/platforms/aip/usage-based-llm/_next/static/chunks/10z666t7-w_5v.js` | `404` | 1 |
| `/t/platforms/aip/usage-based-llm/_next/static/chunks/0pqt~8bl3ukh4.js` | `404` | 1 |

Representative latest `404` rows:

- `2026-05-14 22:47:15 KST` — `404` `/posts/event/4` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/posts/event/4","host":"querypie.ai","referer":null,"userAgent":"meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/cr...`
- `2026-05-14 22:38:47 KST` — `404` `/apple-touch-icon-120x120.png` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/apple-touch-icon-120x120.png","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (iPhone; CPU iPhone OS 18_7 like Mac OS X) AppleWebKit/6...`
- `2026-05-14 22:38:46 KST` — `404` `/apple-touch-icon-120x120-precomposed.png` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/apple-touch-icon-120x120-precomposed.png","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (iPhone; CPU iPhone OS 18_7 like Mac OS X) A...`
- `2026-05-14 22:20:18 KST` — `404` `/platforms/aip` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/platforms/aip","host":"querypie.ai","referer":"https://querypie.ai/","userAgent":"Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GP...`
- `2026-05-14 22:20:05 KST` — `404` `/platforms/acp` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/platforms/acp","host":"querypie.ai","referer":"https://querypie.ai/","userAgent":"Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GP...`
- `2026-05-14 20:47:41 KST` — `404` `/platforms/aip` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/platforms/aip","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; ClaudeBot/1.0; +clau...`
- `2026-05-14 20:45:59 KST` — `404` `/platforms/acp` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/platforms/acp","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; ClaudeBot/1.0; +clau...`
- `2026-05-14 19:57:05 KST` — `404` `/assets/image/blog/23/thumbnail.png` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/assets/image/blog/23/thumbnail.png","host":"querypie.ai","referer":null,"userAgent":"curl/8.7.1"}`
- `2026-05-14 19:57:03 KST` — `404` `/posts/event/1` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/posts/event/1","host":"querypie.ai","referer":null,"userAgent":"curl/8.7.1"}`
- `2026-05-14 19:57:03 KST` — `404` `/platforms/acp` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/platforms/acp","host":"querypie.ai","referer":null,"userAgent":"curl/8.7.1"}`

Interpretation:
- `/platforms/aip` and `/platforms/acp` are route-like and currently reproduce as `404` on production.
- `/posts/event/1` and `/posts/event/4` are legacy-posts-shaped paths; this aligns with the current policy of not preserving generic `/posts/...` routes unless explicitly requested.
- `/apple-touch-icon-*`, `/humans.txt`, `/llms.txt`, `/security.txt`, `/ads.txt`, well-known files, and WordPress/plugin paths are scanner/crawler or client-discovery noise unless product requirements say those files should exist.
- The repeated `_next/static/chunks/...` rows under `/t/platforms/aip/...` look like stale/crawler requests for nonexistent build chunks rather than content-route failures.

### D. Direct `5xx` findings

- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`
- `--level error` client-side `5xx` filter: `0`

No production `5xx` runtime-log entries were visible for this window through the checked status-specific queries.

## Manual live rechecks after log collection

These checks were run after the log sample was collected, so they are not included in the counts above.

- [production] `/platforms/aip` -> `404`
- [production] `/platforms/acp` -> `404`
- [production] `/posts/event/4` -> `404`
- [production] `/posts/event/6` -> `404`
- [production] `/xmlrpc.php` -> `404`
- [production] `/services/fde` -> `307` -> `https://www.querypie.com/ja/solutions/aip/fde-services`
- [production] `/news/13/pr@querypie.com` -> `307` -> `https://querypie.ai/news/13/terrasky-mitoco-buddy-announcement`

Interpretation:
- `/platforms/aip` and `/platforms/acp` are real current production `404`s, but they should be reviewed against the current route rollout policy before adding redirects or routes.
- generic `/posts/event/...` paths should remain no-action unless there is evidence of a current first-party production link.
- `/services/fde` and `/news/13/pr@querypie.com` redirect behavior is currently reproducible and expected from the maintained redirect/canonicalization rules.

## Practical conclusions

1. 2026-05-14 does not show an active production server-error incident in the accessible runtime logs.

2. The main operational signal is redirect/404 housekeeping, not `5xx` instability.
- route-like: `/platforms/aip`, `/platforms/acp`, and legacy `/posts/event/...` traffic
- scanner/crawler: WordPress, text/security/well-known, and app-association probes
- redirect/canonicalization: legal/utility routes, `/services/fde`, and legacy `/features/...` paths

3. Treat visible counts as sampled top-set evidence because the Vercel CLI emitted repeated rows and plateaued around 50 unique rows for high-volume queries.

## Recommended next actions

1. Keep `5xx` as clean for this audit window based on the currently accessible runtime logs.

2. Decide separately whether `/platforms/aip` and `/platforms/acp` should be public canonical routes now or remain unavailable until rollout scope is explicitly approved.
- do not add a route or redirect only from this log row without confirming route policy

3. Keep `/posts/event/...` as no-action unless there is evidence of a current first-party production link.
- current repo policy intentionally avoids generic `/posts/...` compatibility surfaces

4. Treat scanner/probe rows as monitoring noise unless a product requirement explicitly asks for those files or endpoints.
