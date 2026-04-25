# Vercel Runtime Log - Apr 25

Date: 2026-04-25
Repo wiki: `querypie/corp-web-japan`
Product repo main snapshot used for this rewrite: `e6c038d9bad1fddf437470b85ec52559cbd53132` (`fix: redirect sitemap-backed missing paths to querypie.com (#96)`)
Vercel project: `corp-web-japan`

## Scope

- Checked `corp-web-japan` only
- Environment: `production`
- Primary window: last 24 hours at the time of inspection
- Focus: current `404`, `307`, and `5xx` status in Vercel Runtime Logs

## Executive summary

- `corp-web-japan` production runtime logs now show real `404` traffic.
- In the sampled 24h runtime-log query, `404` responses were visible alongside normal `200`, `304`, and `307` traffic.
- `5xx` responses were not observed in the checked production runtime-log window.
- A meaningful portion of previously missing content-style paths now appear as `307` runtime redirects to `querypie.com`, while truly unknown paths remain `404`.
- The operational point is no longer “why are 404s invisible?” but rather “which requests are now surfaced as runtime-visible 404s vs redirected 307s?”

## Current 24h runtime-log snapshot

Sampled production runtime-log status counts:
- `200`: 60
- `304`: 44
- `307`: 64
- `404`: 32
- `5xx`: 0 observed in the checked filtered query

Notes:
- The general runtime-log sample and the filtered `404` query are both sampled views, not guaranteed full traffic totals.
- Still, they are sufficient to confirm that `404` traffic is now visible in production runtime logs.

## 404 status

### Current state

`404` responses are visible in production runtime logs.

Sampled `404` paths observed:
- `/wp-admin/install.php`
- `/features/demo/acp-features/11/use-web-terminal`
- `/company/news`
- `/features/documentation/blog/11/seamless-figma-querypie-collaboration`
- `/features/demo/acp-features/12/grant-permissions-users-2`
- `/missing-pages`

Sampled `404` log characteristics:
- source: `serverless`
- message contains `[runtime-404]`
- host recorded as `querypie.ai`

Interpretation:
- runtime-visible 404s are now being emitted by the application layer for truly unresolved paths
- this is a meaningful change from the earlier state where user-visible 404s could occur without appearing in runtime logs

## 307 redirect status

### Current state

`307` responses are also visible in production runtime logs and now represent an important part of the missing-path story.

Sampled `307` paths observed:
- `/contact-us`
- `/search`
- `/features/demo/acp-features/12/grant-permissions-users-2`
- `/features/documentation/white-paper/29/ai-agent-guardrails-governance-2026-implementation`

Sampled `307` log characteristics:
- source: `serverless`
- message contains `[runtime-missing-redirect]` for missing-path redirects handled by the runtime

Interpretation:
- some requests that would previously have fallen through to a 404 are now redirected to the matching `querypie.com` path instead
- this is intentional behavior for sitemap-backed content namespaces

## 5xx status

### Current state

No `5xx` responses were observed in the checked production runtime-log query.

Interpretation:
- there is no current sampled evidence of active production runtime server errors in `corp-web-japan`
- this page is therefore centered on `404` and `307` behavior rather than `500` investigation

## How to read the current 404 situation

The production 404 picture now splits into two operational buckets:

### 1. Runtime-visible 404s
These are requests that reach the runtime and remain unresolved.
Examples from the sampled logs:
- scanner-like or clearly invalid paths such as `/wp-admin/install.php`
- truly unknown paths such as `/missing-pages`
- content-style paths that still do not match the current redirect/internal-content rules and therefore fall through to runtime 404

### 2. Runtime-visible 307 redirects
These are requests that reach the runtime and are intentionally redirected to a corresponding `querypie.com` destination.
Examples from the sampled logs:
- `/search`
- content-style paths under `/features/...`

Operationally, this means the runtime logs are now useful for understanding both:
- what is still becoming a real `404`
- and what is being normalized into a redirect instead

## Current implementation effects behind the observed logs

The latest mainline behavior relevant to this report is:
- truly unknown paths use runtime 404 logging (`[runtime-404]`)
- sitemap-backed missing namespaces can redirect to `querypie.com` (`[runtime-missing-redirect]`)
- `/ja/...` requests prefer existing local `corp-web-japan` content first, then fall back to `querypie.com/ja/...` when there is no local content match

This means the current runtime-log status is expected to contain a mix of:
- `404` for real unresolved paths
- `307` for normalized content redirects

## Practical conclusions

1. `404` visibility in runtime logs is now working
- the earlier blind spot is no longer the main issue
- sampled production runtime logs clearly include `404` rows

2. `404 = 0` should no longer be used as the mental model for this project
- current production runtime logs show non-zero `404` traffic

3. The key operational question is now classification
- which incoming paths should remain `404`
- which should become `307` redirects
- which `/ja/...` paths should stay local versus go to `querypie.com/ja/...`

4. `5xx` is not currently the problem area
- no sampled production `5xx` entries were observed during this rewrite

## Recommended next actions

1. Monitor the balance between `404` and `307`
- if a content-style path still shows up as `404`, check whether it should be covered by the current redirect rules

2. Review repeated `404` paths
- repeated bot/scanner paths such as `/wp-admin/install.php` may not need product changes
- repeated content-looking paths may indicate missing redirect coverage or an outdated inbound link pattern

3. Treat `/ja/...` requests as a priority classification surface
- local-content match -> same-origin local redirect
- no local-content match -> `querypie.com/ja/...`
- this split should be kept explicit in future changes

4. Keep using runtime logs as the first operational view for 404 triage
- for `corp-web-japan`, current runtime logs now provide meaningful visibility into both real 404s and runtime-based missing-path redirects
