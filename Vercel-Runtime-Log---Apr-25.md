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
