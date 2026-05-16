# Vercel Runtime Log - May 15

Date: 2026-05-15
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
- [Vercel Runtime Log - May 16](Vercel-Runtime-Log---May-16)
Product repo main snapshot used for this audit: `9833fda3c1b4a0624b06b9b0bfa3633260d34e61` (`docs: add MDX collection inventory (#543)`)
Vercel project: `corp-web-japan`

## Scope

- Project checked: `corp-web-japan`
- Environment: `production`
- KST window requested:
  - `2026-05-15 00:00:00` to `2026-05-16 00:00:00`
- Effective data range:
  - completed calendar-day window
  - the latest broad-sample row visible in this collection was around `2026-05-15 23:57:20 KST`
- Focus:
  - non-`200` runtime-log responses grouped by `(uri, http code)`
  - whether any production `5xx` issue was visible
  - high-volume `404`/`307` patterns in the accessible top-set

Important data-integrity note:
- Vercel historical log output again showed repeated JSON rows and a roughly 50-unique-row plateau for broad/high-volume status queries.
- Counts below are visible deduped top-set counts, not authoritative full-day traffic totals.
- Manual live checks below were run on May 16 after the full-day log collection, so they are not part of the May 15 log-derived counts.

## Method and retrieval behavior

This page used the current Vercel CLI historical query path:

```bash
vercel logs --project corp-web-japan --environment production \
  --since '2026-05-15T00:00:00+09:00' \
  --until '2026-05-16T00:00:00+09:00' \
  --json --no-branch --scope querypie
```

Status-specific queries were also run for `307`, `404`, `500`, `502`, `503`, and `504`. A separate `--level error` check was client-side filtered for `5xx` rows.

Current measurement notes:
- The broad `all` query emitted `1000` JSON rows and deduped to `50` unique log IDs.
- Broad sample status mix: `200`: 48, `307`: 2.
- The direct `307` query emitted `46` JSON rows and deduped to `46` unique log IDs.
- The direct `404` query emitted `1000` JSON rows and deduped to `50` unique log IDs.
- Direct `500`, `502`, `503`, and `504` queries returned `1`, `0`, `0`, and `0` unique rows respectively.
- `--level error` client-side `5xx` filter returned `1` unique rows.

## Executive summary

1. One production `500` entry was visible for 2026-05-15 in the currently accessible Vercel runtime logs.
- direct `500`: `1`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`
- `--level error` client-side `5xx` filter: `1`
- The single visible `500` was `Error: The router state header was sent but could not be parsed` on `/`; it appears isolated in the accessible sample rather than a continuing server-error incident.

2. The May 15 broad sample is mostly normal `200` traffic plus visible redirect/canonicalization rows.
- broad unique sample: `50` rows
- top `200` examples include `/`, `/contact-us`, resource indexes, and publication/detail routes where present

3. The direct `404` set contains `50` visible rows.
- top visible buckets include generic business/discovery paths (`/team`, `/contact`, `/our-team`, `/sales`, `/support`), `/platforms/aip`, `/platforms/acp`, secret/config probes, and legacy/stale resource paths

4. The visible `307` set contains `46` rows.
- most rows are expected redirects or maintained forwarding/canonicalization behavior, including `/services/fde`, legacy `/features/...`, `/api-docs.html`, and route-normalization surfaces where present

## Status checks

### A. Broad production top-set

- Raw JSON lines emitted: `1000`
- Unique log IDs: `50`
- Status mix in the unique broad sample: `200`: 48, `307`: 2

Top visible `(uri, http code)` pairs from the broad sample:

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/contact-us` | `200` | 20 |
| `/` | `200` | 13 |
| `/introduction-deck/1/querypie-aip` | `200` | 10 |
| `/demo/acp/23/grant-permissions-users` | `200` | 1 |
| `/use-cases/24/aws-solutions-architect-ai-agent` | `200` | 1 |
| `/solutions/aip/usage-based-llm` | `307` | 1 |
| `/blog/22/ai-agent-security-replit-case` | `200` | 1 |
| `/features/documentation/white-paper/14/reverse-tunneling-jumphost-solution` | `307` | 1 |
| `/events/26/air-company-querypie-ai-usecase-webinar` | `200` | 1 |
| `/blog/12/internal-data-leaks` | `200` | 1 |


Representative latest broad rows:

- `2026-05-15 23:57:20 KST` — `200` `/` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP`
- `2026-05-15 23:56:47 KST` — `200` `/demo/acp/23/grant-permissions-users` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP`
- `2026-05-15 23:49:15 KST` — `200` `/` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP`
- `2026-05-15 23:42:56 KST` — `200` `/use-cases/24/aws-solutions-architect-ai-agent` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP`
- `2026-05-15 23:42:32 KST` — `307` `/solutions/aip/usage-based-llm` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-missing-redirect] {"requestedPath":"/solutions/aip/usage-based-llm","redirectTarget":"https://www.querypie.com/solutions/aip/usage-based-llm","host":"querypie.ai","referer":null,...`
- `2026-05-15 23:42:00 KST` — `200` `/blog/22/ai-agent-security-replit-case` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP`
- `2026-05-15 23:40:22 KST` — `200` `/` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP`
- `2026-05-15 23:38:36 KST` — `307` `/features/documentation/white-paper/14/reverse-tunneling-jumphost-solution` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-missing-redirect] {"requestedPath":"/features/documentation/white-paper/14/reverse-tunneling-jumphost-solution","redirectTarget":"https://www.querypie.com/features/documentation/...`


### B. Direct `307` findings

Direct `307` visible top-set: `46` unique rows

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/services/fde` | `307` | 11 |
| `/features/documentation/white-paper/12/querypie-grpc-dast-security` | `307` | 2 |
| `/solutions/acp/integrations` | `307` | 2 |
| `/solutions/aip/usage-based-llm` | `307` | 1 |
| `/features/documentation/white-paper/14/reverse-tunneling-jumphost-solution` | `307` | 1 |
| `/features/demo/acp-features/10/submit-server-access-workflow` | `307` | 1 |
| `/ja` | `307` | 1 |
| `/features/demo/acp-features/18/submit-sql-request-workflow` | `307` | 1 |
| `/solutions/acp` | `307` | 1 |
| `/news/14/pr@querypie.com` | `307` | 1 |
| `/features/demo/webinars/16/air-company-querypie-zerotrust-webinar` | `307` | 1 |
| `/ko/features/documentation` | `307` | 1 |
| `/features/documentation/blog/22/ai-agent-security-replit-case` | `307` | 1 |
| `/company/contact-us` | `307` | 1 |
| `/company/about-us` | `307` | 1 |
| `/plans` | `307` | 1 |
| `/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops` | `307` | 1 |
| `/resources/discover/white-paper/17/ai-autonomous-access-control` | `307` | 1 |
| `/features/demo/webinars/13/querypie-kubernetes-management-ko` | `307` | 1 |
| `/ko/features/documentation/white-paper/3/parsing-sql-query-structural-interface` | `307` | 1 |
| `/features/documentation/white-paper/11/efficient-audit-log-management` | `307` | 1 |
| `/resources/discover/white-paper/17/mcp-security-threats` | `307` | 1 |
| `/features/documentation/blog/1/agentless-philosophy` | `307` | 1 |
| `/features/demo/acp-features/26/integrate-sso-with-okta` | `307` | 1 |
| `/ja/features/demo/acp-features/20/apply-data-masking-policies` | `307` | 1 |


Representative latest `307` rows:

- `2026-05-15 23:42:32 KST` — `307` `/solutions/aip/usage-based-llm` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-missing-redirect] {"requestedPath":"/solutions/aip/usage-based-llm","redirectTarget":"https://www.querypie.com/solutions/aip/usage-based-llm","host":"querypie.ai","referer":null,...`
- `2026-05-15 23:38:36 KST` — `307` `/features/documentation/white-paper/14/reverse-tunneling-jumphost-solution` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-missing-redirect] {"requestedPath":"/features/documentation/white-paper/14/reverse-tunneling-jumphost-solution","redirectTarget":"https://www.querypie.com/features/documentation/...`
- `2026-05-15 23:13:12 KST` — `307` `/features/demo/acp-features/10/submit-server-access-workflow` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-missing-redirect] {"requestedPath":"/features/demo/acp-features/10/submit-server-access-workflow","redirectTarget":"https://www.querypie.com/features/demo/acp-features/10/submit-...`
- `2026-05-15 22:34:17 KST` — `307` `/ja` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP`
- `2026-05-15 22:32:56 KST` — `307` `/features/demo/acp-features/18/submit-sql-request-workflow` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-missing-redirect] {"requestedPath":"/features/demo/acp-features/18/submit-sql-request-workflow","redirectTarget":"https://www.querypie.com/features/demo/acp-features/18/submit-sq...`
- `2026-05-15 22:28:55 KST` — `307` `/solutions/acp` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-missing-redirect] {"requestedPath":"/solutions/acp","redirectTarget":"https://www.querypie.com/solutions/acp","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Linux;...`
- `2026-05-15 22:20:45 KST` — `307` `/news/14/pr@querypie.com` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP`
- `2026-05-15 22:18:39 KST` — `307` `/features/demo/webinars/16/air-company-querypie-zerotrust-webinar` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP`


Interpretation:
- `/services/fde`, `/services/aip`, `/services/acp`, `/solutions/aip`, `/solutions/acp`, and similar rows are consistent with known route normalization or forwarding behavior depending on the path.
- legacy `/features/...`, `/resources/discover/...`, `/ja/...`, and `/ko/...` rows continue to be forwarding entries and do not indicate application failure by themselves.
- `/platforms/aip` and `/platforms/acp` changed from 404 to current 307 behavior by the May 16 live recheck, so evaluate those against current route policy before taking further action.

### C. Direct `404` findings

Direct `404` visible rows: `50`

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/team` | `404` | 6 |
| `/contact` | `404` | 5 |
| `/our-team` | `404` | 4 |
| `/sales` | `404` | 4 |
| `/support` | `404` | 4 |
| `/querypie/license/community/apply` | `404` | 2 |
| `/platforms/aip` | `404` | 2 |
| `/platforms/acp` | `404` | 2 |
| `/secrets.json` | `404` | 2 |
| `/about` | `404` | 2 |
| `/enterprise` | `404` | 2 |
| `/xmlrpc.php` | `404` | 1 |
| `/assets/images/07-blog/event-thumb-3.png` | `404` | 1 |
| `/posts/event/2` | `404` | 1 |
| `/firebase-service-account.json` | `404` | 1 |
| `/.aws/credentials` | `404` | 1 |
| `/serviceAccountKey.json` | `404` | 1 |
| `/app/.env` | `404` | 1 |
| `/credentials.json` | `404` | 1 |
| `/google-service-account.json` | `404` | 1 |
| `/service-account.json` | `404` | 1 |
| `/api/env` | `404` | 1 |
| `/actuator/env` | `404` | 1 |
| `/api/config` | `404` | 1 |
| `/appsettings.json` | `404` | 1 |


Representative latest `404` rows:

- `2026-05-15 23:18:26 KST` — `404` `/querypie/license/community/apply` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/querypie/license/community/apply","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; DotBot/1.2; +https://opensiteexplorer.org/dotb...`
- `2026-05-15 23:14:46 KST` — `404` `/xmlrpc.php` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/xmlrpc.php","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (X11; Ubuntu; Linux x86_64; x86) AppleWebKit/537.36 (KHTML, like Gecko) Edge/80.0...`
- `2026-05-15 22:30:16 KST` — `404` `/assets/images/07-blog/event-thumb-3.png` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/assets/images/07-blog/event-thumb-3.png","host":"querypie.ai","referer":null,"userAgent":"Googlebot-Image/1.0"}`
- `2026-05-15 22:17:30 KST` — `404` `/posts/event/2` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/posts/event/2","host":"querypie.ai","referer":null,"userAgent":"meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/crawler)"}`
- `2026-05-15 21:22:12 KST` — `404` `/platforms/aip` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/platforms/aip","host":"querypie.ai","referer":"https://querypie.ai/platforms/aip","userAgent":"Mozilla/5.0 (Linux; U; Android 6.0.1; en-US; SM-J710F Build...`
- `2026-05-15 21:22:12 KST` — `404` `/platforms/acp` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/platforms/acp","host":"querypie.ai","referer":"https://querypie.ai/platforms/acp","userAgent":"Mozilla/5.0 (Linux; U; Android 6.0.1; en-US; SM-J710F Build...`
- `2026-05-15 20:03:29 KST` — `404` `/firebase-service-account.json` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/firebase-service-account.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:150.0) Gecko/20100101 Firefox...`
- `2026-05-15 20:03:29 KST` — `404` `/.aws/credentials` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/.aws/credentials","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome...`
- `2026-05-15 20:03:29 KST` — `404` `/serviceAccountKey.json` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/serviceAccountKey.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146...`
- `2026-05-15 20:03:29 KST` — `404` `/app/.env` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `[runtime-404] {"requestedPath":"/app/.env","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0...`


Interpretation:
- secret/config file paths such as `/.aws/credentials`, `/firebase-service-account.json`, `/serviceAccountKey.json`, `/credentials.json`, and `/secrets.json` are scanner noise.
- `/xmlrpc.php`, app-association files, `ads.txt`, `sitemap_index.xml`, and similar discovery paths are crawler/client-discovery noise unless they become explicit product requirements.
- `/posts/event/...` is a legacy-posts-shaped path and should remain no-action unless there is evidence of a current first-party production link.
- `/platforms/aip` and `/platforms/acp` appeared as 404 rows earlier in the window, but the current live recheck returns 307 redirects.

### D. Direct `5xx` findings

- direct `500`: `1`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`
- `--level error` client-side `5xx` filter: `1`

Visible `5xx` rows:

- `2026-05-15 19:24:51 KST` — `500` `/` — source `serverless`, deployment `dpl_EJipnkodkSJjXSAoQ4WzMSesbfeP` — `Error: The router state header was sent but could not be parsed. at ignore-listed frames`

Interpretation: this was a single visible `500` for a malformed/unparseable router-state header on `/`; no repeated `5xx` path or deployment-wide incident pattern was visible in the checked window.

## Manual live rechecks after log collection

Manual live checks below were run on May 16 after the full-day log collection, so they are not part of the May 15 log-derived counts.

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

1. 2026-05-15 shows one isolated visible production `500`, not a continuing server-error incident in the accessible runtime logs.

2. The main operational signal is redirect/404 housekeeping and scanner/stale-path noise.
- route-like: `/platforms/aip`, `/platforms/acp`, and legacy `/posts/event/...` traffic
- scanner/crawler: secret/config probes, WordPress/discovery paths, app-association/icon paths, and generic business-directory probes
- redirect/canonicalization: `/services/fde`, `/api-docs.html`, legacy `/features/...`, and locale-prefixed forwarding rows

3. Treat visible counts as sampled top-set evidence because the Vercel CLI emitted repeated rows and plateaued around 50 unique rows for high-volume queries.

## Recommended next actions

1. Record the single visible `500` as an isolated malformed-router-state request unless the same signature repeats in later windows.

2. Treat `/platforms/aip` and `/platforms/acp` as current redirects after the May 16 live recheck; no immediate route-add action is needed from the earlier 404 rows alone.

3. Keep `/posts/event/...` as no-action unless there is evidence of a current first-party production link.
- current repo policy intentionally avoids generic `/posts/...` compatibility surfaces

4. Treat scanner/probe rows as monitoring noise unless a product requirement explicitly asks for those files or endpoints.
