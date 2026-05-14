# Vercel Runtime Log - May 14

Date: 2026-05-14
Audit performed: 2026-05-14 19:57:01 KST
Repo wiki: `querypie/corp-web-japan`
Reference pages:
- [Vercel Runtime Log - Apr 25](Vercel-Runtime-Log---Apr-25)
- [Vercel Runtime Log - Apr 25 through Apr 27](Vercel-Runtime-Log---Apr-25-and-Apr-27)
- [Vercel Runtime Log - Apr 28 through May 5](Vercel-Runtime-Log---Apr-28-through-May-5)
- [Vercel Runtime Log - May 6](Vercel-Runtime-Log---May-6)
- [Vercel Runtime Log - May 7](Vercel-Runtime-Log---May-7)
- [Vercel Runtime Log - May 8](Vercel-Runtime-Log---May-8)
- [Vercel Runtime Log - May 13](Vercel-Runtime-Log---May-13)
Product repo main snapshot used for this audit: `997cd958d0bac388d8f6a9d532b485688cb1e958` (`refactor: normalize legal MDX source (#494)`)
Vercel project: `corp-web-japan`

## Scope

- Project checked: `corp-web-japan`
- Environment: `production`
- KST window requested:
  - `2026-05-14 00:00:00` to `2026-05-15 00:00:00`
- Effective data range:
  - current-day logs available up to the audit time, not a completed full day
  - the latest broad-sample row visible in this collection was around `2026-05-14 19:49:37 KST`
- Focus:
  - non-`200` runtime-log responses grouped by `(uri, http code)`
  - whether any production `5xx` issue was visible on May 14 so far
  - high-volume `404`/`307` patterns in the accessible top-set

Important data-integrity note:
- after the log collection, a few manual live checks were performed for representative paths
- those checks happened after the collected sample and should not be counted as part of the log counts below

## Method and retrieval behavior

This page used the current Vercel CLI historical query path:

```bash
vercel logs --project corp-web-japan --environment production \
  --since '2026-05-14T00:00:00+09:00' \
  --until '2026-05-15T00:00:00+09:00' \
  --json --no-branch --scope querypie
```

Status-specific queries were also run for `307`, `404`, `500`, `502`, `503`, and `504`.

Current measurement notes:
- The broad `all` query emitted `1000` JSON rows and deduped to `51` unique log IDs.
- The direct `307` query emitted `1000` JSON rows but deduped to `50` unique log IDs.
- The direct `404` query emitted `1000` JSON rows but deduped to `50` unique log IDs.
- Because `307` and `404` both hit the high-volume repeated-row pattern, treat their counts as visible top-set counts, not exact full-day totals.
- Direct `500`, `502`, `503`, and `504` queries returned zero rows.

## Executive summary

1. No production `5xx` entries were visible for May 14 so far in the currently accessible Vercel runtime logs.
- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`

2. The visible May 14 `404` set is much noisier than May 13.
- direct `404` visible top-set: `50` unique rows from `1000` emitted JSON lines
- top route-like rows include:
  - `/platforms/aip`
  - `/platforms/acp`
  - `/posts/event/1`
- a large cluster is static chunk probing under preview-shaped paths such as:
  - `/t/platforms/aip/mcp-gateway/_next/static/chunks/...`
  - `/t/platforms/aip/usage-based-llm/_next/static/chunks/...`

3. The visible May 14 `307` set still looks like expected redirect/normalization behavior.
- direct `307` visible top-set: `50` unique rows from `1000` emitted JSON lines
- top examples include `/services/fde`, legal routes, cookie preference, and legacy `/features/...` paths

4. Manual live checks after log collection confirmed the representative current behavior:
- `/platforms/aip` -> `404`
- `/platforms/acp` -> `404`
- `/posts/event/1` -> `404`
- `/t/platforms/aip` -> `200`
- `/assets/image/blog/23/thumbnail.png` -> `404`
- `/whitepapers/10/querypie-devsecops-pipeline` -> `200`

## Status checks

### A. Broad production top-set

- Raw JSON lines emitted: `1000`
- Unique log IDs: `51`
- Status mix in the unique broad sample: `200`: 50, `307`: 1

Top visible `(uri, http code)` pairs from the broad sample:

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/t/platforms/aip/integrations` | `200` | 22 |
| `/` | `200` | 14 |
| `/contact-us` | `200` | 11 |
| `/eula` | `307` | 1 |
| `/demo/use-cases` | `200` | 1 |
| `/introduction-deck` | `200` | 1 |
| `/manuals/6/aip-manual` | `200` | 1 |

Interpretation:
- the broad top-set is mostly `200` traffic around `/t/platforms/aip/integrations`, `/`, and `/contact-us`
- the only non-`200` row in the broad unique sample is `/eula` with `307`
- this broad sample alone does not expose the noisy `404` set; status-specific queries are required

### B. Direct `307` findings

Direct `307` visible top-set: `50` unique rows

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/services/fde` | `307` | 8 |
| `/eula` | `307` | 6 |
| `/privacy-policy` | `307` | 6 |
| `/terms-of-service` | `307` | 6 |
| `/cookie-preference` | `307` | 5 |
| `/features/documentation` | `307` | 2 |
| `/features/documentation/blog/24/top-pam-solutions` | `307` | 2 |
| `/features/documentation/blog/4/multi-cloud-kubernetes-access-control` | `307` | 1 |
| `/solutions/aip/usage-based-llm` | `307` | 1 |
| `/services/aip` | `307` | 1 |
| `/services/acp` | `307` | 1 |
| `/features/documentation/white-paper/9/penetration-testing-standard` | `307` | 1 |
| `/features/demo/acp-features/3/integrating-querypie-with-tableau` | `307` | 1 |
| `/features/documentation/white-paper/2/shell-native-command-control-ssh-proxy-architecture` | `307` | 1 |
| `/features/documentation/white-paper/17/ai-autonomous-access-control` | `307` | 1 |
| `/ja/features/documentation/white-paper/17/ai-autonomous-access-control` | `307` | 1 |
| `/ja/features/documentation/blog/24/top-pam-solutions` | `307` | 1 |
| `/events/4/aip-mcp-hands-on-workshop` | `307` | 1 |
| `/features/documentation/blog/10/customer-centric-tpm-life` | `307` | 1 |
| `/ko/company/about-us` | `307` | 1 |
| `/ja/features/demo/use-cases/29/seo-analyst` | `307` | 1 |
| `/ja/solutions/acp` | `307` | 1 |

Representative latest `307` rows:

- `2026-05-14 19:49:37 KST` — `307` `/eula` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r`
- `2026-05-14 18:28:47 KST` — `307` `/features/documentation/blog/4/multi-cloud-kubernetes-access-control` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib` — `[runtime-missing-redirect] {"requestedPath":"/features/documentation/blog/4/multi-cloud-kubernetes-access-control","redirectTarget":"https://www.querypie.com/features/documentation`
- `2026-05-14 18:22:03 KST` — `307` `/solutions/aip/usage-based-llm` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib` — `[runtime-missing-redirect] {"requestedPath":"/solutions/aip/usage-based-llm","redirectTarget":"https://www.querypie.com/solutions/aip/usage-based-llm","host":"querypie.ai","referer`
- `2026-05-14 18:12:04 KST` — `307` `/services/fde` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib`
- `2026-05-14 18:12:01 KST` — `307` `/privacy-policy` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib`
- `2026-05-14 18:11:59 KST` — `307` `/terms-of-service` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib`
- `2026-05-14 18:05:58 KST` — `307` `/services/aip` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib`
- `2026-05-14 18:05:58 KST` — `307` `/services/acp` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib`

Interpretation:
- `/services/fde`, `/services/aip`, and `/services/acp` are consistent with known service-to-current-route normalization.
- `/eula`, `/privacy-policy`, `/terms-of-service`, and `/cookie-preference` are legal/utility redirect surfaces.
- legacy `/features/...` rows continue to be runtime-missing-redirect entries and do not indicate application failure by themselves.

### C. Direct `404` findings

Direct `404` visible top-set: `50` unique rows

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/platforms/aip` | `404` | 2 |
| `/platforms/acp` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/0o5va-kx_~zz7.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/01xlw8hd842-c.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/0atfal71e1_pt.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/0pqt~8bl3ukh4.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/10z666t7-w_5v.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/0wavekapxciv4.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/03~yq9q893hmn.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/0mpz.9_kneaab.js` | `404` | 2 |
| `/t/platforms/aip/mcp-gateway/_next/static/chunks/turbopack-07~xwvvafo2tg.js` | `404` | 2 |
| `/t/platforms/aip/usage-based-llm/_next/static/chunks/turbopack-07~xwvvafo2tg.js` | `404` | 2 |
| `/t/platforms/aip/usage-based-llm/_next/static/chunks/0o5va-kx_~zz7.js` | `404` | 2 |
| `/t/platforms/aip/usage-based-llm/_next/static/chunks/03~yq9q893hmn.js` | `404` | 2 |
| `/t/platforms/aip/usage-based-llm/_next/static/chunks/10z666t7-w_5v.js` | `404` | 2 |
| `/t/platforms/aip/usage-based-llm/_next/static/chunks/0pqt~8bl3ukh4.js` | `404` | 2 |
| `/t/platforms/aip/usage-based-llm/_next/static/chunks/01xlw8hd842-c.js` | `404` | 2 |
| `/t/platforms/aip/usage-based-llm/_next/static/chunks/0wavekapxciv4.js` | `404` | 2 |
| `/t/platforms/aip/usage-based-llm/_next/static/chunks/0r_x~2cx-re1j.js` | `404` | 2 |
| `/posts/event/1` | `404` | 1 |
| `/humans.txt` | `404` | 1 |
| `/llms.txt` | `404` | 1 |
| `/.well-known/security.txt` | `404` | 1 |
| `/security.txt` | `404` | 1 |
| `/ads.txt` | `404` | 1 |
| `/wp-json/gravitysmtp/v1/tests/mock-data` | `404` | 1 |
| `/.well-known/traffic-advice` | `404` | 1 |
| `/.well-known/apple-app-site-association` | `404` | 1 |
| `/apple-app-site-association` | `404` | 1 |
| `/t/platforms/aip/usage-based-llm/_next/static/chunks/0atfal71e1_pt.js` | `404` | 1 |
| `/t/platforms/aip/usage-based-llm/_next/static/chunks/0mpz.9_kneaab.js` | `404` | 1 |

Representative latest `404` rows:

- `2026-05-14 18:34:58 KST` — `404` `/platforms/aip` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib` — `[runtime-404] {"requestedPath":"/platforms/aip","host":"querypie.ai","referer":null,"userAgent":"LinkupBot/1.0 (LinkupBot for web indexing; https://linkup.so/bot; bot@linkup.so)"}`
- `2026-05-14 18:34:57 KST` — `404` `/platforms/acp` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib` — `[runtime-404] {"requestedPath":"/platforms/acp","host":"querypie.ai","referer":null,"userAgent":"LinkupBot/1.0 (LinkupBot for web indexing; https://linkup.so/bot; bot@linkup.so)"}`
- `2026-05-14 18:34:52 KST` — `404` `/posts/event/1` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib` — `[runtime-404] {"requestedPath":"/posts/event/1","host":"querypie.ai","referer":null,"userAgent":"meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/cr`
- `2026-05-14 18:12:08 KST` — `404` `/humans.txt` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib` — `[runtime-404] {"requestedPath":"/humans.txt","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; Dataprovider.com)"}`
- `2026-05-14 18:12:08 KST` — `404` `/llms.txt` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib` — `[runtime-404] {"requestedPath":"/llms.txt","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; Dataprovider.com)"}`
- `2026-05-14 18:12:08 KST` — `404` `/.well-known/security.txt` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib` — `[runtime-404] {"requestedPath":"/.well-known/security.txt","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; Dataprovider.com)"}`
- `2026-05-14 18:12:08 KST` — `404` `/security.txt` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib` — `[runtime-404] {"requestedPath":"/security.txt","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; Dataprovider.com)"}`
- `2026-05-14 18:12:07 KST` — `404` `/ads.txt` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib` — `[runtime-404] {"requestedPath":"/ads.txt","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; Dataprovider.com)"}`
- `2026-05-14 16:57:26 KST` — `404` `/wp-json/gravitysmtp/v1/tests/mock-data` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib` — `[runtime-404] {"requestedPath":"/wp-json/gravitysmtp/v1/tests/mock-data","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; SecurityResearch/1.0; )"}`
- `2026-05-14 16:25:11 KST` — `404` `/platforms/aip` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib` — `[runtime-404] {"requestedPath":"/platforms/aip","host":"querypie.ai","referer":null,"userAgent":"LinkupBot/1.0 (LinkupBot for web indexing; https://linkup.so/bot; bot@linkup.so)"}`
- `2026-05-14 16:25:10 KST` — `404` `/platforms/acp` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib` — `[runtime-404] {"requestedPath":"/platforms/acp","host":"querypie.ai","referer":null,"userAgent":"LinkupBot/1.0 (LinkupBot for web indexing; https://linkup.so/bot; bot@linkup.so)"}`
- `2026-05-14 15:56:54 KST` — `404` `/.well-known/traffic-advice` — source `serverless`, deployment `dpl_FpamTYvEu2jE4Vkno4bL3axtSiib` — `[runtime-404] {"requestedPath":"/.well-known/traffic-advice","host":"querypie.ai","referer":null,"userAgent":"Chrome Privacy Preserving Prefetch Proxy"}`

Interpretation:
- `/platforms/aip` and `/platforms/acp` are route-like and currently reproduce as `404` on production.
- `/posts/event/1` is a legacy-posts-shaped path and currently reproduces as `404`; this aligns with the current policy of not preserving generic `/posts/...` routes unless explicitly requested.
- `/humans.txt`, `/llms.txt`, `/security.txt`, `/ads.txt`, `/.well-known/security.txt`, and WordPress/plugin paths are scanner or crawler noise unless product requirements say those files should exist.
- The repeated `_next/static/chunks/...` rows under `/t/platforms/aip/...` look like stale/crawler requests for nonexistent build chunks rather than content-route failures.

### D. Direct `5xx` findings

- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`

No production `5xx` runtime-log entries were visible for the May 14 current-day window through the checked status-specific queries.

## Manual live rechecks after log collection

These checks were run after the log sample was collected, so they are not included in the counts above.

- [production] `/platforms/aip` -> `404`
- [production] `/platforms/acp` -> `404`
- [production] `/posts/event/1` -> `404`
- [production] `/t/platforms/aip` -> `200`
- [production] `/assets/image/blog/23/thumbnail.png` -> `404`
- [production] `/whitepapers/10/querypie-devsecops-pipeline` -> `200`

Interpretation:
- the May 8 whitepaper `500` remains resolved in this live check
- `/platforms/aip` and `/platforms/acp` are real current production `404`s, but they should be reviewed against the current route rollout policy before adding redirects or routes
- `/posts/event/1` should not be restored only because it appears in bot/unfurl traffic; current policy intentionally removes generic `/posts/...` surfaces

## Practical conclusions

1. May 14 so far does not show an active production server-error incident in the accessible runtime logs.

2. The main operational signal is `404` noise and route-like stale traffic, not `5xx` instability.
- route-like: `/platforms/aip`, `/platforms/acp`, `/posts/event/1`
- scanner/crawler: text/security well-known files, WordPress/plugin probes
- stale static chunks: preview-shaped `/t/platforms/aip/.../_next/static/chunks/...`

3. The visible `307` top-set still looks operationally expected.
- legal/utility redirects and legacy path forwarding dominate the visible set

## Recommended next actions

1. Keep May 14 `5xx` as clean based on the currently accessible runtime logs.

2. Decide separately whether `/platforms/aip` and `/platforms/acp` should be public canonical routes now or remain unavailable until their rollout scope is explicitly approved.
- do not add a route or redirect only from this log row without confirming route policy

3. Keep `/posts/event/1` as a no-action item unless there is evidence of a current first-party production link.
- current repo policy intentionally avoids generic `/posts/...` compatibility surfaces

4. Treat `_next/static/chunks` rows under preview-shaped paths as crawler/stale-build noise unless they are tied to a current browser-visible broken page report.
