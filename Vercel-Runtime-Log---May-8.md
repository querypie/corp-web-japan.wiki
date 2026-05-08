# Vercel Runtime Log - May 8

Date: 2026-05-08 14:09:37 KST
Last updated: 2026-05-08 14:09:37 KST
Repo wiki: `querypie/corp-web-japan`
Reference pages:
- [Vercel Runtime Log - Apr 25](Vercel-Runtime-Log---Apr-25)
- [Vercel Runtime Log - Apr 25 through Apr 27](Vercel-Runtime-Log---Apr-25-and-Apr-27)
- [Vercel Runtime Log - Apr 28 through May 5](Vercel-Runtime-Log---Apr-28-through-May-5)
- [Vercel Runtime Log - May 6](Vercel-Runtime-Log---May-6)
- [Vercel Runtime Log - May 7](Vercel-Runtime-Log---May-7)
Product repo main snapshot used for this audit: `3b416bdda2db19378edc935f2e93f85fa66ba83e` (`feat: add AIP FDE preview solution route (#330)`)
Vercel project: `corp-web-japan`

## Scope

- Project checked: `corp-web-japan`
- Primary environment reported on this page: `production`
- Primary KST window used for the clean sample:
  - `2026-05-08 00:00:00` to `2026-05-08 14:08:40`
- Focus:
  - non-`200` responses grouped by `(uri, http code)`
  - whether any production `5xx` issue is active on May 8

Important data-integrity rule for this page:
- the clean sample stops at `2026-05-08 14:08:40 KST` so that my own later manual verification requests do not distort the production counts
- after that clean cutoff, I separately performed live production/stage checks to confirm whether the visible production `500` was still reproducible

## Method and current retrieval behavior

### A. Current-day request-log API works, but historical CLI behavior still differs

This audit used the direct request-log API:
- `https://vercel.com/api/logs/request-logs`

Current practical findings on May 8:
- the current Vercel CLI available in this environment (`48.2.9`) only exposes `vercel logs url|deploymentId` tailing behavior, not the older project-scoped historical `--since/--until` query shape
- the direct request-log API does work for the current-day May 8 window when called with:
  - `ownerId`
  - `projectId`
  - `startDate`
  - `endDate`
  - epoch-millisecond timestamps

### B. The API mixes environments unless `environment=production` is set

A key May 8 finding is that project-level request-log queries are not production-only by default.

Observed behavior without an explicit environment filter:
- the top-set mixed `preview` and `production`
- in one raw sample, `preview` contributed `47` rows while `production` contributed only `3`

Therefore this page explicitly used:
- `environment=production`

Without that filter, the result would not be a valid production runtime-log report.

### C. Pagination still plateaus for broader status sets

Current production request-log pagination still shows the same qualitative limitation as earlier audits:
- `all` rows plateau at `50` unique rows even though `hasMoreRows = true`
- direct `307` rows also plateau at `50` unique rows with `hasMoreRows = true`
- manual `page=1`, `page=2`, and later pages do not add new unique rows after the first page in this window

Interpretation rule used here:
- treat the `all` and `307` sections as sampled top-sets, not exact whole-window totals

### D. Direct `404` and `500` filters are more useful today

For the clean production-only May 8 window:
- `404` returned `26` rows with `hasMoreRows = false`
- `500` returned `1` row with `hasMoreRows = false`
- `502`, `503`, and `504` returned `0` rows

This makes the May 8 production `404` and `500` findings stronger than the broader `307` top-set, which remains sampled.

## Executive summary

1. May 8 has a real production `500` issue
- clean production sample: `1` direct `500` row
- path: `/whitepapers/10/querypie-devsecops-pipeline`
- runtime error signature:
  - `Error: Expected component 'State' to be defined: you likely forgot to import, pass, or provide it.`
- the production `500` is not just historical noise
  - after the clean cutoff, live manual production verification reproduced the same `500`
  - live manual stage verification also reproduced the same `500`

2. The May 8 production `404` picture is mixed
- exact clean production `404` rows visible through direct filter: `26`
- part of that set is clear scanner/probe noise
- another part contains route-like paths that are worth separate follow-up, such as:
  - `/api/og/search`
  - `/events/6/kansai-ai-meetup-vol-3`
  - `/ko`

3. The May 8 production `307` picture mostly looks normal
- the visible sampled `307` top-set is dominated by expected redirect surfaces and legacy path normalization
- top examples include:
  - `/services/aip`
  - `/services/fde`
  - `/services/acp`
  - `/privacy-policy`
  - `/about-us`
  - legacy `/features/...` paths

## Status checks

### A. Production-only clean sample status picture

Window:
- `2026-05-08 00:00:00` to `2026-05-08 14:08:40` KST

Observed behavior:
- broad production query top-set: `50` unique rows, but sampled only
- direct `404`: `26` rows
- direct `500`: `1` row
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`

### B. Sampled broad production top-set

This section is only a top-set sample because pagination stops adding new unique rows after the first `50` rows while `hasMoreRows = true`.

Top visible `(uri, http code)` pairs from the production broad sample:
- `(/_next/image, 200)`: 13
- `(/solutions/aip/usage-based-llm, 307)`: 2
- `(/privacy-policy, 307)`: 2
- `(/search, 307)`: 2
- `(/features/documentation/blog/9/penetration-testing-standard, 307)`: 2
- `(/features/documentation/white-paper/24/ai-tranformation-japan, 307)`: 2
- `(/features/demo/acp-features/10/use-web-terminal, 307)`: 2
- `(/contact-us, 200)`: 2

How to read this:
- the broad top-set is not a complete traffic report
- the visible non-`200` side is mostly redirects, not broad server instability

## May 8 non-`200` aggregation by `(uri, http code)`

### A. Direct `500` findings

Clean production-only direct `500` result:
- `(/whitepapers/10/querypie-devsecops-pipeline, 500)`: 1

Latest clean-sample `500` row:
- `2026-05-07T15:20:49.286Z` UTC = `2026-05-08 00:20:49 KST`
- deployment: `dpl_9YKf731VJqNS7N9p26duCEjFYyFF`

Runtime error signature from the request-log row:
- `Error: Expected component 'State' to be defined: you likely forgot to import, pass, or provide it.`

Source-level correlation:
- the affected content file is `src/content/whitepapers/10-querypie-devsecops-pipeline.mdx`
- that MDX file contains multiple `<State ...>` tags
- repo search during this audit found those MDX usages but did not find a matching `State` component definition being provided through the current rendering path

Operational interpretation:
- this is an actionable application/content integration problem, not scanner noise
- the failure is on a public whitepaper detail route
- because the same `500` reproduces on both current production and current stage, this should be treated as an active issue on May 8

### B. Live recheck after the clean cutoff

These checks were run after the clean sample cutoff, so they are not included in the production counts above.

Live HTTP verification:
- [production] `/whitepapers/10/querypie-devsecops-pipeline` -> `500`
- [stage] `/whitepapers/10/querypie-devsecops-pipeline` -> `500`

Raw production request-log result after those checks:
- direct `500` query then showed `6` rows for the same path in the current-day window
- at least one of those later rows was created by my manual production verification

Interpretation:
- the clean-sample count is still the right baseline for this page
- the later raw rows confirm that the bug is still reproducible now, not just a past event earlier in the day

### C. Direct `404` findings

Clean production-only direct `404` result:
- `26` rows

Top visible `404` paths:
- `(/api/og/search, 404)`: 3
- `(/.well-known/traffic-advice, 404)`: 2
- `(/login, 404)`: 2
- `(/admin, 404)`: 2
- `(/app/.env.local, 404)`: 1
- `(/app/.env, 404)`: 1
- `(/vendor/phpunit/phpunit/src/Util/PHP/eval-stdin.php, 404)`: 1
- `(/events/6/kansai-ai-meetup-vol-3, 404)`: 1
- `(/xmlrpc.php, 404)`: 1
- `(/whitepapers/24/ai-transformation-japan/download, 404)`: 1
- `(/wp-includes/css/buttons.css, 404)`: 1
- `(/ko, 404)`: 1
- `(/register, 404)`: 1
- `(/user/login, 404)`: 1
- `(/administrator, 404)`: 1

How to read this set:
- clear probe/scanner noise is present:
  - `/.env*`
  - `phpunit`
  - `xmlrpc.php`
  - `/wp-*`
  - `/admin`, `/login`, `/register`, `/user/login`, `/administrator`
- there are also route-like paths that are more likely to matter to site behavior:
  - `/api/og/search`
  - `/events/6/kansai-ai-meetup-vol-3`
  - `/ko`
  - `/whitepapers/24/ai-transformation-japan/download`

Current live rechecks performed during this audit:
- [production] `/api/og/search` -> `404`
- [production] `/events/6/kansai-ai-meetup-vol-3` -> `404`
- [production] `/ko` -> `404`
- [production] `/whitepapers/24/ai-transformation-japan/download` -> `200`

Interpretation:
- `/api/og/search`, `/events/6/...`, and `/ko` are currently reproducible `404`s
- `/whitepapers/24/.../download` was seen once in the clean production log sample but did not reproduce in the immediate live check, so it may have been transient, deployment-specific, or request-shape-specific

### D. Sampled `307` findings

The direct production-only `307` query again plateaued at the first `50` unique rows while `hasMoreRows = true`, so this is a sampled top-set only.

Top visible `307` paths:
- `(/services/aip, 307)`: 5
- `(/services/fde, 307)`: 3
- `(/services/acp, 307)`: 3
- `(/solutions/aip/usage-based-llm, 307)`: 2
- `(/privacy-policy, 307)`: 2
- `(/search, 307)`: 2
- `(/ja, 307)`: 2
- `(/features/documentation/blog/9/penetration-testing-standard, 307)`: 2
- `(/features/documentation/white-paper/24/ai-tranformation-japan, 307)`: 2
- `(/features/demo/acp-features/10/use-web-terminal, 307)`: 2
- `(/about-us, 307)`: 2

How to read this set:
- the visible `307` traffic is consistent with expected redirect handling and legacy-path normalization
- the top-set does not show a broad redirect failure pattern similar to the active whitepaper `500`

## Practical conclusions

1. May 8 has one clearly active production `500` issue
- path: `/whitepapers/10/querypie-devsecops-pipeline`
- root-cause signature: missing MDX component `State`
- live production and stage checks both still reproduce the error

2. The May 8 production `404` set is not purely scanner noise
- much of it is still probes and exploit traffic
- but several route-like paths remain worth follow-up, especially `/api/og/search`, `/events/6/...`, and `/ko`

3. The visible May 8 `307` set still looks mostly healthy
- sampled rows mainly reflect intentional redirects and legacy path normalization
- no evidence here of broad redirect instability outside the specific whitepaper `500`

4. Measurement quality is mixed but usable
- `404` and `500` direct filters were useful and materially better than the broad mixed sample
- production-only filtering was essential; without `environment=production`, preview traffic would have dominated the report
- broader `all` and `307` totals are still sampled because pagination plateaus at `50` unique rows

## Recommended next actions

1. Treat `/whitepapers/10/querypie-devsecops-pipeline` as an active bug
- inspect the whitepaper rendering path for missing MDX component provisioning
- specifically verify how `<State>` is expected to be supplied for whitepaper MDX pages
- check whether this file should be rewritten to avoid `State`, or whether the missing component should be registered in the current MDX component map

2. Separate May 8 `404` follow-up into two buckets
- low-priority scanner noise:
  - `/.env*`, `phpunit`, `xmlrpc.php`, `/wp-*`, generic login/admin probes
- route-level review candidates:
  - `/api/og/search`
  - `/events/6/kansai-ai-meetup-vol-3`
  - `/ko`
  - optionally the one-off `/whitepapers/24/ai-transformation-japan/download` row if it reappears

3. Keep using `environment=production` for future request-log wiki pages
- the default unfiltered API result can be heavily polluted by preview traffic
- for `corp-web-japan`, that difference materially changes the interpretation of the page
