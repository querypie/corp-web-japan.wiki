# Vercel Runtime Log - May 7

Date: 2026-05-07 13:15:01 KST
Last updated: 2026-05-08 13:21:35 KST
Repo wiki: `querypie/corp-web-japan`
Reference pages:
- [Vercel Runtime Log - Apr 25](Vercel-Runtime-Log---Apr-25)
- [Vercel Runtime Log - Apr 25 through Apr 27](Vercel-Runtime-Log---Apr-25-and-Apr-27)
- [Vercel Runtime Log - Apr 28 through May 5](Vercel-Runtime-Log---Apr-28-through-May-5)
- [Vercel Runtime Log - May 6](Vercel-Runtime-Log---May-6)
Initial product repo main snapshot used for this audit: `11d0548bfc1632938e17ef1b58f048ae5db75c97` (`refactor: share standard repository helper with event records (#277)`)
Latest product repo main snapshot used for follow-up verification: `630cb96852c13c5d9f9d1e10c75a8946024121dc` (`feat: add cookie preference preview page (#333)`)
Vercel project: `corp-web-japan`

## Scope

This page now has two evidence layers:
- the original directly observed May 7 production runtime-log window
- a 2026-05-08 revalidation attempt using the current Vercel token, current CLI behavior, current direct API behavior, latest `origin/main`, and current production/stage HTTP checks

Original directly observed May 7 window in KST:
- `2026-05-07 00:00:00` to `2026-05-07 13:15:01`

Requested but not fully recomputable today:
- `2026-05-07 00:00:00` to `2026-05-08 00:00:00`

Focus:
- non-`200` responses grouped by `(uri, http code)`
- current fix/resolution status for the historically observed May 7 `500` signature

Data integrity rule used for this rewrite:
- do not extrapolate the original partial-day rows to a full May 7 daily total
- keep all exact counts on this page tied to the original directly observed `00:00:00` to `13:15:01` KST window unless a later requery can recompute the whole day exactly

## Method and current retrieval limitation

### A. Original observed dataset preserved on this page

The count tables and sampled path sets below still come from the original May 7 audit window:
- general bounded sample
- direct status checks for `404`, `307`, `500`, `502`, `503`, `504`
- fallback error query

Original observed sampling limitation within that audit:
- direct `404` and `307` queries returned repeated rows after the first `50` unique log IDs
- increasing the historical query limit increased raw JSON line count but still yielded only the same first `50` unique rows after dedupe

Therefore the original page already distinguished:
1. bounded sampled evidence that is safe to describe
2. direct `500` / `502` / `503` / `504` checks
3. sampled `404` / `307` top-path patterns, not exact traffic totals

### B. 2026-05-08 full-day recomputation attempt

Revalidation on `2026-05-08` used the user-provided Vercel token for `querypie@chequer.io` and confirmed access to the `corp-web-japan` project.

However, exact full-day recomputation for May 7 is currently blocked from this environment for two separate reasons:
- the current Vercel CLI available here (`48.2.9`) exposes `vercel logs url|deploymentId` tailing behavior and does not provide the older project-scoped historical `--since/--until` query shape used in the original audit
- direct calls to `https://vercel.com/api/logs/request-logs` for `corp-web-japan` returned `HTTP 400 {"name":"ExceedsBillingLimitError"}` even for a 1-minute historical window inside May 7 KST

Practical interpretation:
- today, I can revalidate access, current code, current production/stage behavior, and the historical incident interpretation
- today, I cannot truthfully recompute an exact `2026-05-07 00:00:00` to `2026-05-08 00:00:00` KST whole-day request-log aggregate from Vercel
- to keep the page internally consistent, all exact counts remain anchored to the original directly observed partial-day window instead of mixing in unverifiable inferred full-day totals

## Executive summary

- Unlike May 6, May 7 does show runtime `5xx` activity: `2` direct `500` rows were returned in the checked window.
- Both visible `500` rows point to the same root-cause family:
  - malformed relative redirect targets such as `"/whitepapers/18/uncovering-mcp-security"`
  - stale inbound whitepaper/resource paths under `/resources/discover/...`
- The broad bounded sample is dominated by `404`, not by `307`.
- The sampled May 7 `404` set is very different from May 6:
  - the May 6 asset-miss cluster is not the dominant visible pattern here
  - the visible May 7 pattern is mostly scanner / discovery traffic for config files, API endpoints, env files, and other sensitive-looking paths
- The sampled May 7 `307` side is still mostly expected redirect traffic for top-level informational paths and legacy QueryPie content paths.
- Operationally, May 7 looks like:
  1. one narrow but real redirect bug causing `500`
  2. a large amount of probe-style `404` noise
  3. otherwise normal redirect traffic

## Follow-up status on latest main and current live behavior

This section was updated after re-checking the exact May 7 `500` paths against the latest `origin/main` and current production/stage HTTP behavior, while separately recording that fresh historical request-log recomputation is blocked today.

### A. Code follow-up

The legacy whitepaper detail redirect route on latest `origin/main` is now:
- `src/app/resources/discover/whitepapers/[id]/[slug]/route.ts`
- current behavior constructs an absolute redirect target with `new URL(destinationPath, request.url)` before `NextResponse.redirect(...)`

Relevant route history:
- `5b36be8` `fix: redirect legacy whitepaper resource paths (#258)` introduced the legacy resource redirect family
- `a6b45df` `fix: use absolute URLs in legacy whitepaper detail redirects (#275)` fixed the detail-route relative-URL failure mode that matched the May 7 `500` signature
- `f81216c` `fix: use absolute URLs for legacy whitepaper root redirects (#286)` later aligned the root whitepaper redirect path as well

### B. Live production and stage verification

Re-checked exact paths mentioned in the May 7 `500` findings:
- [production] `/resources/discover/white-paper/18/uncovering-mcp-security` -> final `https://querypie.ai/whitepapers/18/uncovering-mcp-security` -> `200`
- [production] `/resources/discover/whitepapers/16/next-step-mcp-pam` -> final `https://querypie.ai/whitepapers/16/next-step-mcp-pam` -> `200`
- [stage] `/resources/discover/white-paper/18/uncovering-mcp-security` -> final `https://stage.querypie.ai/whitepapers/18/uncovering-mcp-security` -> `200`
- [stage] `/resources/discover/whitepapers/16/next-step-mcp-pam` -> final `https://stage.querypie.ai/whitepapers/16/next-step-mcp-pam` -> `200`

### C. Current revalidation boundary

Because `request-logs` now returns `ExceedsBillingLimitError` even for very small historical windows, I did not re-run a truthful 30-day production request-log search for these paths today.

What was directly revalidated today instead:
- latest `origin/main` still uses an absolute redirect target in `src/app/resources/discover/whitepapers/[id]/[slug]/route.ts`
- current production returns `307` and then `200` for both historically affected inbound paths
- current stage returns `307` and then `200` for both historically affected inbound paths

Current judgment:
- the May 7 redirect bug was real and remains valid as a historical incident record
- the exact whitepaper redirect failure described on this page now appears fixed in current code and in both current production/stage HTTP behavior
- because the full historical request-log recomputation is blocked today, this page should be read as a preserved May 7 incident snapshot with a later code/runtime resolution check, not as a freshly recomputed full-day metrics report

## Status checks

### A. General sampled status mix

Bounded deduped sample from `vercel logs --json --limit 200` for the May 7 partial-day window:
- `404`: 46
- `307`: 2
- `200`: 2
- `5xx`: not visible in this broad recent sample, but confirmed by direct `500` query below

Interpretation:
- the bounded recent sample is `404`-heavy
- this is a runtime-log sample, not an exact request total
- because the broad query is ordered by recency, it can miss earlier same-day errors even when direct status queries still find them

### B. Direct `5xx` status check

Direct status queries returned:
- `500`: 2 rows
- `502`: 0 rows
- `503`: 0 rows
- `504`: 0 rows

Fallback `--level error` check:
- `5xx`: 2 rows

Judgment:
- sampled / directly checked May 7 `5xx`: `2`
- the problem is narrow and looks tied to one redirect implementation failure, not broad server instability

## May 7 non-`200` aggregation by `(uri, http code)`

### A. Direct `500` findings

Both direct `500` rows came from an older same-day deployment `dpl_3GfSdcEqHUnvLvKeD7RNMf9mpTeG` around `2026-05-07 00:54:45` to `00:54:46` KST.

Observed `(uri, http code)` pairs:
- `(/resources/discover/white-paper/18/uncovering-mcp-security, 500)`: 1
- `(/resources/discover/whitepapers/16/next-step-mcp-pam, 500)`: 1

Shared error signature:
- `Error: URL is malformed "/whitepapers/...". Please use only absolute URLs`
- nested cause: `TypeError: Invalid URL`
- this strongly suggests a redirect path is being passed to middleware/runtime redirect logic as a relative URL where an absolute URL is required in the current execution path

Operational interpretation:
- this is actionable application behavior, not scanner noise
- the affected inbound paths are stale `/resources/discover/...` whitepaper URLs
- the failure mode is specific and likely fixable in one redirect code path

### B. Sampled `404` aggregation

Direct `404` query behavior for the May 7 partial-day window:
- raw rows increase with higher limits, but dedupe stays fixed at `50` unique log IDs
- therefore the rows below are safe as a sampled top-set, not an exact count table

Sampled May 7 `404` top paths from the first unique set:
- `(/wp-admin/install.php, 404)`: 2
- `(/runtime-config.js, 404)`: 1
- `(/swagger.json, 404)`: 1
- `(/api/v2/settings, 404)`: 1
- `(/api/env, 404)`: 1
- `(/manifest.webmanifest, 404)`: 1
- `(/api/v1/config, 404)`: 1
- `(/env.json, 404)`: 1
- `(/app-config.json, 404)`: 1
- `(/api/v1/settings, 404)`: 1
- `(/__env.js, 404)`: 1
- `(/openapi.json, 404)`: 1
- `(/firebase-config.json, 404)`: 1
- `(/api/health, 404)`: 1
- `(/api/account, 404)`: 1
- `(/.well-known/jwks.json, 404)`: 1
- `(/health, 404)`: 1
- `(/api/v2/config, 404)`: 1
- `(/settings.json, 404)`: 1
- `(/api/openapi.json, 404)`: 1
- `(/env.js, 404)`: 1
- `(/api/settings, 404)`: 1
- `(/api/config, 404)`: 1
- `(/config.js, 404)`: 1
- `(/config.json, 404)`: 1
- `(/__/firebase/init.json, 404)`: 1
- `(/.git/config, 404)`: 1
- `(/.ssh/id_rsa, 404)`: 1
- `(/backend/.env, 404)`: 1
- `(/.env.local, 404)`: 1

How to read this set:
- this sampled set is dominated by probe-style paths rather than broken public assets
- the clearest clusters are:
  - frontend/config discovery probes: `/runtime-config.js`, `/env.json`, `/config.json`, `/manifest.webmanifest`, `/swagger.json`, `/openapi.json`, `/firebase-config.json`, `/.well-known/jwks.json`
  - API/health endpoint probes: `/api/v1/config`, `/api/v2/settings`, `/api/health`, `/health`, `/api/account`
  - env/secret file probes: `/.env.local`, `/backend/.env`, `/api/.env`, `/admin/.env`, `/config.env`
  - exploit/scanner probes: `/wp-admin/install.php`, `/.git/config`, `/.ssh/id_rsa`
- compared with May 6, the visible 404 sample is much less about stale site assets and much more about generic internet scanning / discovery traffic

### C. Sampled `307` aggregation

Direct `307` query behavior for the May 7 partial-day window:
- as with `404`, dedupe stays fixed at `50` unique rows even when `--limit` is raised above `50`
- therefore this is a sampled top-set, not an exact count table

Sampled May 7 `307` top paths from the first unique set:
- `(/introduction-deck, 307)`: 6
- `(/resources, 307)`: 5
- `(/certifications, 307)`: 4
- `(/services/aip, 307)`: 4
- `(/about-us, 307)`: 4
- `(/services/acp, 307)`: 3
- `(/glossary, 307)`: 3
- `(/manuals, 307)`: 3
- `(/terms-of-service, 307)`: 3
- `(/cookie-preference, 307)`: 2
- `(/privacy-policy, 307)`: 2
- `(/eula, 307)`: 2
- `(/solutions/aip/usage-based-llm, 307)`: 1
- `(/ko/features/documentation, 307)`: 1
- `(/features/documentation/white-paper/19/google-agentspace-vs-querypie-mcp-pam, 307)`: 1
- `(/features/demo/use-cases/24/aws-solutions-architect-ai-agent, 307)`: 1
- `(/features/documentation/white-paper/13/seamless-ssh-connection, 307)`: 1
- `(/features/demo/use-cases/7/data-analytics-agent, 307)`: 1
- `(/features/demo/use-cases/15/factory-iot-ai-agent, 307)`: 1
- `(/features/documentation/blog/18/why-is-sso-important, 307)`: 1

How to read this set:
- `307` remains mostly normal redirect traffic
- most sampled rows fall into two groups:
  - known top-level informational redirects such as `/resources`, `/introduction-deck`, `/manuals`, `/glossary`, `/about-us`, `/services/aip`, `/services/acp`
  - legacy QueryPie content redirects under `/features/...`
- visible user agents include crawlers such as `bingbot` and `Amazonbot`
- unlike the `500` rows, the sampled `307` traffic does not currently suggest instability

## Practical conclusions

1. May 7 included a real runtime `500` issue at the time
- unlike May 6, direct status queries found `2` `500` rows
- both pointed to malformed relative redirect URLs for stale whitepaper/resource inbound paths
- follow-up verification now indicates that this specific redirect bug has since been fixed and is no longer reproducing on current production/stage

2. The visible May 7 `404` story was probe-heavy
- the sampled top set is dominated by config/API/env/secret discovery paths
- this was operationally very different from May 6, where stale asset and content-path misses were much more visible
- most of the sampled 404 set still looks more like internet scanning noise than user-facing content regressions

3. The visible May 7 `307` story still looked normal
- sampled rows mostly hit intentional redirect surfaces and legacy path normalization
- crawler and bot traffic appears to make up a meaningful share of the visible sample

4. Exact whole-day May 7 totals are still unavailable
- the preserved original audit already had `404` / `307` sampling limits after the first `50` unique rows
- a new exact `00:00:00` to `24:00:00` KST recomputation is additionally blocked today by Vercel `request-logs` returning `ExceedsBillingLimitError`
- this page should therefore be treated as a bounded incident snapshot with preserved original counts, not as an exact full-day metrics report
- the later fix-status verification for the May 7 whitepaper `500` issue does not remove that measurement boundary

## Recommended next actions

1. Treat the two May 7 whitepaper `500` rows as a resolved historical incident unless the same signature reappears
- historical incident paths:
  - `/resources/discover/white-paper/18/uncovering-mcp-security`
  - `/resources/discover/whitepapers/16/next-step-mcp-pam`
- latest code and current production/stage HTTP checks all indicate that these now redirect normally
- if the signature reappears, re-check the legacy whitepaper redirect route family first

2. Keep the May 7 `404` probe cluster low-priority unless a related security or observability task appears
- `/.env*`, `/config*.json`, `/swagger.json`, `/openapi.json`, `/api/*`, `/.git/config`, `/.ssh/*`, `/wp-admin/install.php`
- current evidence still suggests generic scanning rather than a new broken public route family

3. Continue monitoring whether the May 6 asset/content-miss cluster persists on later days
- the May 7 top sample did not show the same asset-heavy pattern
- if stale whitepaper `/resources/discover/...` paths recur, distinguish clean `307` redirects from any renewed `500` signature
