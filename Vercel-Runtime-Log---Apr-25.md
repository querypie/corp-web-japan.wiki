# Vercel Runtime Log - Apr 25

Date: 2026-04-25
Repo wiki: `querypie/corp-web-japan`
Product repo main snapshot used for context: `b6d6eca80f4d751f529b407379018a6a8ef69d73` (`Apply the brand font stack at the document root (#94)`)
Vercel project: `corp-web-japan`

## Scope

- Checked `corp-web-japan` only
- Environment: `production`
- Primary window: last 24 hours at the time of inspection
- Focus: what Vercel runtime logs do and do not show for `404` and `5xx`

## Executive summary

- The `corp-web-japan` production project is actively serving requests in Vercel.
- Recent production runtime log samples were present and showed normal `200`, `304`, and `307` responses.
- Direct runtime-log queries for `404`, `500`, and `5xx` returned `0` results in the checked 24h window.
- However, this does not mean users saw no 404 pages.
- A synthetic request to a nonexistent path on `https://querypie.ai` returned a real `404`, and that request did not appear in the project's runtime logs.
- Therefore, for `corp-web-japan`, runtime logs alone undercount user-visible 404s.

## What was verified

### 1. Production traffic exists for this project

Recent production runtime log samples were successfully returned for `corp-web-japan`.

Sampled status distribution from a 24h query:
- `200`: 64
- `304`: 84
- `307`: 52

Representative sampled paths:
- `/`
- `/contact-us`
- `/ja`

Interpretation:
- The project is actively serving production traffic.
- The runtime log query itself is working.
- So a `404 = 0` result from the runtime-log filter is not explained by “no logs exist”.

### 2. Runtime-log queries for abnormal statuses returned zero

Direct production runtime-log queries in the last 24 hours returned:
- `404`: `0`
- `500`: `0`
- `5xx`: `0`

Interpretation:
- No runtime-visible `404` or `5xx` entries were found in the checked window.
- This is a statement about runtime-log visibility only.
- It is not proof that end users encountered no 404 pages.

### 3. A real 404 can occur without appearing in runtime logs

Synthetic verification:
- Request: `https://querypie.ai/__hermes-vercel-log-test-404`
- Result: real `HTTP/2 404`
- Immediate follow-up runtime-log query: no matching entry found

Important response headers from that synthetic 404:
- `x-matched-path: /404`
- `x-vercel-cache: HIT`
- `server: Vercel`

Interpretation:
- At least some 404 responses for `corp-web-japan` are handled by Vercel's edge/static layer.
- Those responses may not appear in the project's runtime logs.
- This explains how a user can experience a real 404 while the runtime-log query still shows zero `404` rows.

## Operational conclusion

For `corp-web-japan`, the correct interpretation is:
- Runtime-log query result for the checked 24h window:
  - `404 = 0`
  - `500 = 0`
  - `5xx = 0`
- User-visible 404s may still exist outside runtime-log visibility.
- Therefore, runtime logs are not a complete source of truth for 404 incidence on this project.

## What this page does NOT claim

This page does not claim that:
- no users saw a 404 page
- no nonexistent URLs were requested
- no broken inbound links exist
- runtime logs provide a full 404 inventory for `corp-web-japan`

## Limitations

- The checked log source was Vercel runtime logs for the `corp-web-japan` project.
- For this project, some 404s are served outside runtime execution and therefore may not be visible in that log source.
- Because of that, this page cannot provide a full list of all user-experienced 404 URLs.
- To inventory user-visible 404s comprehensively, a more complete request/access log source would be needed.

## Recommended next actions

1. Treat runtime logs as incomplete for 404 analysis on `corp-web-japan`
2. When a user reports a 404, collect the exact URL first
3. Verify whether the failing path is:
   - an internal broken link
   - an old indexed URL
   - an external inbound link
   - or a direct nonexistent path handled by Vercel edge/static 404
4. If a complete 404 inventory is needed, use a request/access-level log source rather than runtime logs alone


---

## Investigation and remediation update

### Goal

Find the root cause of why `40x` requests were not visible in Vercel Runtime Logs for `corp-web-japan`, then implement and verify a fix so that nonexistent URI requests still return `404` and also appear in runtime logs.

### Root cause summary

The missing-log behavior was not caused by an empty log stream.

What was observed before the fix:
- `corp-web-japan` production runtime logs already showed normal traffic such as `200`, `304`, and `307`
- direct runtime-log filters for `404` and `5xx` returned `0`
- a synthetic request to a nonexistent production path still returned a real `404`
- that `404` did not appear in runtime logs

The key reason was route handling location:
- when `corp-web-japan` had no runtime route that matched an unknown page path, the request could be satisfied by Vercel's edge/static 404 handling instead of a runtime invocation
- if no runtime function or middleware was invoked, Vercel Runtime Logs had nothing to record for that request

### Evidence collected during investigation

#### 1. Production really had traffic in runtime logs

Runtime-log samples for the project showed active requests such as:
- `/` -> `200`
- `/contact-us` -> `307`
- `/ja` -> `307`

That ruled out the hypothesis that runtime logs were empty or broken globally.

#### 2. A real missing path returned `404` without appearing in runtime logs

Synthetic request used during investigation:
- `https://querypie.ai/__hermes-vercel-log-test-404`

Observed behavior before the fix:
- HTTP response: `404`
- runtime-log query immediately after: no matching runtime entry

#### 3. External documentation matched the observed behavior

Vercel Runtime Logs documentation says runtime logs include:
- Vercel Function Invocation
- Routing Middleware Invocation
- Static Request: only a subset, with fuller static visibility requiring Log Drains

Reference:
- https://vercel.com/docs/logs/runtime

Next.js routing documentation confirms that a root catch-all route can match otherwise-unmatched page paths:
- https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes#catch-all-segments

### Fix strategy

Instead of relying on Vercel's edge/static 404 for unknown page paths, the fix forces unmatched page requests through the application runtime first.

Implemented change:
- added `src/app/[...missing]/page.tsx`
- marked it `dynamic = "force-dynamic"`
- logged the requested unmatched path with a `[runtime-404]` marker
- then called `notFound()` so the final HTTP response remains `404`

Why this works:
- the root catch-all route is invoked for otherwise-unmatched page paths
- that invocation runs in Vercel runtime
- the request therefore becomes visible in Runtime Logs
- `notFound()` still preserves the correct end-user `404` response

### Code change

Branch:
- `fix/vercel-404-runtime-logs`

Commit:
- `555a7e5` — `fix: log unmatched routes before rendering 404`

Pull request:
- https://github.com/querypie/corp-web-japan/pull/95

### Verification performed

#### Local verification

Commands run:
- `npm test`
- `npm run typecheck`
- `npm run build`

All passed.

Local runtime behavior after the fix:
- requesting `/__hermes-vercel-log-test-404` returned `404`
- the server log emitted a `[runtime-404]` entry for that path

#### Vercel preview verification

Because this project has `"git": { "deploymentEnabled": false }` in `vercel.json`, branch pushes do not automatically create a Vercel deployment for verification.

So a manual preview deployment was created with Vercel CLI after `vercel pull` and `vercel build`.

Preview deployment:
- URL: `https://corp-web-japan-m1iryng32-querypie.vercel.app`
- Deployment ID: `dpl_EeyaP2TCcSsNzz7Fq2c1wdJbbRtY`

Synthetic request against the preview:
- `https://corp-web-japan-m1iryng32-querypie.vercel.app/__hermes-vercel-log-test-404`

Verified results after the fix:
- HTTP response: `404`
- runtime-log query with `--status-code 404` returned a matching entry
- logged path: `/__hermes-vercel-log-test-404`
- source: `serverless`
- message contained `[runtime-404]`

This confirmed the requested behavior end-to-end:
- nonexistent URI request still returns `404`
- the request now appears in Vercel Runtime Logs

### Important scope note

This fix addresses page-like unmatched routes that can be captured by the App Router catch-all route.

It does not guarantee identical runtime-log visibility for every possible missing resource request, such as all asset-level or platform-level misses, because those may still be handled outside page runtime execution.

But it does solve the core observed problem for unmatched website page paths by making them visible in Runtime Logs.

### Final conclusion

Root cause:
- unmatched page requests were falling through to Vercel edge/static 404 handling without a runtime invocation, so Runtime Logs had no record of them

Fix:
- add a dynamic root catch-all route that logs the unmatched path and then calls `notFound()`

Result:
- nonexistent page URI requests now keep the correct `404` response
- and they are visible in Vercel Runtime Logs once routed through the new runtime catch-all
