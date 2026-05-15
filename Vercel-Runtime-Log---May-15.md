# Vercel Runtime Log - May 15

Date: 2026-05-15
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
- [Vercel Runtime Log - May 14](Vercel-Runtime-Log---May-14)
Product repo main snapshot used for this audit: `d0c32d876cfc7fd5746a2151e84b83b0ea3d45d5` (`docs: clarify render parity comparison workflow (#515)`)
Vercel project: `corp-web-japan`

## Scope

- Project checked: `corp-web-japan`
- Environment: `production`
- KST window requested:
  - `2026-05-15 00:00:00` to `2026-05-16 00:00:00`
- Effective data range:
  - current-day logs available up to the audit time, not a completed full day
  - the latest broad-sample row visible in this collection was around `2026-05-15 12:59:30 KST`
- Focus:
  - non-`200` runtime-log responses grouped by `(uri, http code)`
  - whether any production `5xx` issue was visible
  - high-volume `404`/`307` patterns in the accessible top-set

Important data-integrity note:
- Vercel historical log output again showed repeated JSON rows and a roughly 50-unique-row plateau for broad/high-volume status queries.
- Counts below are therefore visible deduped top-set counts, not authoritative full-day traffic totals.
- Manual live checks were performed after the log collection and are listed separately; they are not included in the May 15 counts.

## Method and retrieval behavior

This page used the current Vercel CLI historical query path:

```bash
vercel logs --project corp-web-japan --environment production \
  --since '2026-05-15T00:00:00+09:00' \
  --until '2026-05-16T00:00:00+09:00' \
  --json --no-branch --scope querypie
```

Status-specific queries were also run for `307`, `404`, `500`, `502`, `503`, and `504`. A separate `--level error` check found `0` deduped `5xx` rows for this window.

Current measurement notes:
- The broad `all` query emitted `1000` JSON rows and deduped to `50` unique log IDs.
- Broad sample status mix: `200`: 46, `307`: 4.
- The direct `307` query emitted `1000` JSON rows and deduped to `50` unique log IDs.
- The direct `404` query emitted `7` JSON rows and deduped to `7` unique log IDs.
- Direct `500`, `502`, `503`, and `504` queries returned `0`, `0`, `0`, and `0` unique rows respectively.

## Executive summary

1. No production `5xx` entries were visible for 2026-05-15 in the currently accessible Vercel runtime logs.
- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`
- `--level error` client-side `5xx` filter: `0`

2. The May 15 current-day broad sample is mostly normal `200` traffic plus a small visible `307` set.
- broad unique sample: `50` rows
- top `200` examples include `/contact-us`, `/demo/aip`, `/demo/use-cases`, `/demo/acp`, resource indexes, and legal pages

3. The May 15 direct `404` set is small so far.
- direct `404` visible rows: `7`
- visible rows are mostly scanner/crawler or stale route-like traffic: `/xmlrpc.php`, `/.well-known/...`, `/posts/event/6`, `/platforms/aip`, and `/platforms/acp`

4. The visible May 15 `307` set is dominated by expected redirects.
- direct `307` visible top-set: `50` unique rows from `1000` emitted JSON lines
- `/services/fde` is the largest visible redirect bucket; legal/utility redirects and legacy forwarding follow

## Status checks

### A. Broad production top-set

- Raw JSON lines emitted: `1000`
- Unique log IDs: `50`
- Status mix in the unique broad sample: `200`: 46, `307`: 4

Top visible `(uri, http code)` pairs from the broad sample:

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/contact-us` | `200` | 7 |
| `/services/fde` | `307` | 3 |
| `/demo/aip` | `200` | 2 |
| `/demo/use-cases` | `200` | 2 |
| `/demo/acp` | `200` | 2 |
| `/resources` | `200` | 2 |
| `/introduction-deck` | `200` | 2 |
| `/glossary` | `200` | 2 |
| `/manuals` | `200` | 2 |
| `/whitepapers` | `200` | 2 |
| `/blog` | `200` | 2 |
| `/events` | `200` | 2 |
| `/about-us` | `200` | 2 |
| `/certifications` | `200` | 2 |
| `/news` | `200` | 2 |
| `/cookie-preference` | `200` | 2 |
| `/terms-of-service` | `200` | 2 |
| `/privacy-policy` | `200` | 2 |
| `/eula` | `200` | 2 |
| `/news/5/querypie-supplies-ai-and-data-security-to-vessl-ai` | `200` | 1 |

Representative latest broad rows:

- `2026-05-15 12:59:30 KST` — `200` `/news/5/querypie-supplies-ai-and-data-security-to-vessl-ai` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`
- `2026-05-15 12:58:58 KST` — `200` `/whitepapers/7/pac-policy-as-code` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`
- `2026-05-15 12:58:57 KST` — `307` `/news/13/pr@querypie.com` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`
- `2026-05-15 12:58:54 KST` — `200` `/blog/12/internal-data-leaks` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`
- `2026-05-15 12:50:55 KST` — `307` `/services/fde` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`
- `2026-05-15 12:50:44 KST` — `307` `/services/fde` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`
- `2026-05-15 12:50:30 KST` — `200` `/contact-us` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`
- `2026-05-15 12:50:29 KST` — `200` `/contact-us` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`

### B. Direct `307` findings

Direct `307` visible top-set: `50` unique rows

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/services/fde` | `307` | 14 |
| `/eula` | `307` | 5 |
| `/cookie-preference` | `307` | 5 |
| `/terms-of-service` | `307` | 5 |
| `/privacy-policy` | `307` | 4 |
| `/solutions/aip` | `307` | 2 |
| `/news/13/pr@querypie.com` | `307` | 1 |
| `/features/documentation/white-paper/6/kubernetes-access-control` | `307` | 1 |
| `/features/documentation/blog/3/querypie-team-success-secrets` | `307` | 1 |
| `/company/about-us` | `307` | 1 |
| `/solutions/aip/fde-services` | `307` | 1 |
| `/features/documentation/blog/12/internal-data-leaks` | `307` | 1 |
| `/features/demo` | `307` | 1 |
| `/features/demo/use-cases/1/allganize-changsu-lee` | `307` | 1 |
| `/features/documentation` | `307` | 1 |
| `/ja/search` | `307` | 1 |
| `/ja` | `307` | 1 |
| `/ja/features/demo/use-cases/1/allganize-changsu-lee` | `307` | 1 |
| `/ja/company/contact-us` | `307` | 1 |
| `/plans` | `307` | 1 |
| `/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` | `307` | 1 |

Representative latest `307` rows:

- `2026-05-15 12:58:57 KST` — `307` `/news/13/pr@querypie.com` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`
- `2026-05-15 12:50:55 KST` — `307` `/services/fde` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`
- `2026-05-15 12:50:44 KST` — `307` `/services/fde` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`
- `2026-05-15 12:50:13 KST` — `307` `/services/fde` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`
- `2026-05-15 12:50:08 KST` — `307` `/services/fde` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`
- `2026-05-15 12:50:04 KST` — `307` `/services/fde` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`
- `2026-05-15 12:49:51 KST` — `307` `/services/fde` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`
- `2026-05-15 12:49:10 KST` — `307` `/services/fde` — source `serverless`, deployment `dpl_5EexzdJZg5tsNDoy6fQeS66x8Cv1`

Interpretation:
- `/services/fde`, `/services/aip`, `/services/acp`, `/solutions/aip`, and similar rows are consistent with known route normalization or forwarding behavior depending on the path.
- legal/utility routes such as `/eula`, `/privacy-policy`, `/terms-of-service`, and `/cookie-preference` are redirect or canonicalization surfaces.
- legacy `/features/...` and `/ja/...` rows continue to be forwarding entries and do not indicate application failure by themselves.

### C. Direct `404` findings

Direct `404` visible rows: `7`

| URI | HTTP code | Visible count |
|---|---:|---:|
| `/xmlrpc.php` | `404` | 2 |
| `/.well-known/traffic-advice` | `404` | 1 |
| `/posts/event/6` | `404` | 1 |
| `/platforms/aip` | `404` | 1 |
| `/platforms/acp` | `404` | 1 |
| `/.well-known/apple-app-site-association` | `404` | 1 |

Representative latest `404` rows:

- `2026-05-15 12:13:45 KST` — `404` `/.well-known/traffic-advice` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/.well-known/traffic-advice","host":"querypie.ai","referer":null,"userAgent":"Chrome Privacy Preserving Prefetch Proxy"}`
- `2026-05-15 07:14:13 KST` — `404` `/xmlrpc.php` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/xmlrpc.php","host":"querypie.ai","referer":null,"userAgent":"WordPress.com; https://wordpress.com"}`
- `2026-05-15 06:28:38 KST` — `404` `/posts/event/6` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/posts/event/6","host":"querypie.ai","referer":null,"userAgent":"meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/cr...`
- `2026-05-15 01:55:42 KST` — `404` `/xmlrpc.php` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/xmlrpc.php","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Windows NT 6.3; x64) AppleWebKit/537.36 (KHTML, like Gecko) Firefox/84.0....`
- `2026-05-15 01:10:06 KST` — `404` `/platforms/aip` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/platforms/aip","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; MJ12bot/v1.4.8; http://mj12bot.com/)"}`
- `2026-05-15 01:09:59 KST` — `404` `/platforms/acp` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/platforms/acp","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; MJ12bot/v1.4.8; http://mj12bot.com/)"}`
- `2026-05-15 00:40:58 KST` — `404` `/.well-known/apple-app-site-association` — source `serverless`, deployment `dpl_Einm9bZo9r6UAsE3FvhXJsVMNq7r` — `[runtime-404] {"requestedPath":"/.well-known/apple-app-site-association","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Linux; Android 6.0.1; Nexus 5X Build/MMB29P) ...`

Interpretation:
- `/xmlrpc.php` is WordPress/exploit scanner noise.
- `/.well-known/traffic-advice` and `/.well-known/apple-app-site-association` are crawler/client-discovery noise unless those files become explicit product requirements.
- `/posts/event/6` is a legacy-posts-shaped path and should not be restored without evidence of a current first-party production link.
- `/platforms/aip` and `/platforms/acp` still reproduce as production `404`s in manual checks, but should be reviewed against route policy before adding routes or redirects.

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

1. 2026-05-15 does not show an active production server-error incident in the accessible runtime logs.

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
