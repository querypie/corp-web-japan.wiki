# Vercel Runtime Log - Apr 25

Date: 2026-04-25
Repo wiki: `querypie/corp-web-japan`
Product repo main snapshot used for context: `b6d6eca80f4d751f529b407379018a6a8ef69d73` (`Apply the brand font stack at the document root (#94)`)
Log source: Vercel production runtime logs for the QueryPie Vercel team

## Scope

- Checked production runtime logs on 2026-04-25
- Primary window: last 24 hours
- Secondary cross-check: last 30 days
- Focused on abnormal responses: `404` and `5xx`

## Executive summary

- `corp-web-japan` production runtime logs did not show abnormal runtime entries during the checked windows, but this does not prove that users saw no 404s.
- The main active runtime issues are outside `corp-web-japan` itself.
- The most severe current problem is on `querypie-docs`, where `500` errors are occurring repeatedly on attachment routes.
- `corp-web-app` has a smaller but real `500` issue on one Korean feature/demo route.
- `querypie-ai-docs` has a small `500` issue on `/sitemap.xml.gz` plus several `404` requests.

## Summary by project

| Project | 24h summary | Status |
| --- | --- | --- |
| `corp-web-japan` | Runtime log query showed no `404` / `5xx`, but synthetic verification confirmed that edge/static 404s can occur without appearing in runtime logs | Needs caveat |
| `corp-web-v2` | No `404` / `5xx` issues found in the sampled production runtime logs | Good |
| `corp-web-japan-main-only-deploy` | No `404` / `5xx` issues found in the sampled production runtime logs | Good |
| `querypie-ai-docs` | `37` sampled `404`s, `2` confirmed `500`s | Needs follow-up |
| `corp-web-app` | `50` sampled `404`s, `8` confirmed `500`s | Needs follow-up |
| `querypie-docs` | `50` sampled distinct `404`s, `>=1000` confirmed `500`s in the last 24h | Critical |

## Detailed findings

### 1. corp-web-japan

Result:
- Production runtime log queries did not return `404` or `500` entries during the checked windows.
- However, a synthetic request to `https://querypie.ai/__hermes-vercel-log-test-404` returned a real `404` immediately.
- That synthetic 404 did not appear in the project's runtime logs.

Interpretation:
- `corp-web-japan` does not currently show runtime-level `404`/`500` noise in the checked window.
- But runtime logs alone undercount user-visible 404s for this project.
- At least some 404s are served by Vercel's edge/static layer rather than by application runtime execution.
- Evidence from response headers: `x-matched-path: /404`, `x-vercel-cache: HIT`, `server: Vercel`.

### 2. querypie-ai-docs

24h findings:
- `37` sampled `404` entries
- `2` confirmed `500` entries
- Same `500` signature observed in the 30d cross-check

Representative `404` paths:
- `/en/dropdown.php`
- `/en/simple.php`
- `/en/contact`
- `/en/wp-admin/install.php`
- `/en/wp-content/uploads/wp-login.php`

Representative `500` path:
- `/sitemap.xml.gz`

Representative `500` error:
- `TypeError: {(intermediate value)(intermediate value)(intermediate value)}[c] is not a function`
- Deployment: `dpl_FDdHQfWkE1W7FmqpR6pzXY36Q6mf`

Interpretation:
- Most `404`s look like scanner or invalid-route traffic.
- The `500` on `/sitemap.xml.gz` appears to be a real application/runtime bug and should be investigated.

### 3. corp-web-app

24h findings:
- `50` sampled distinct `404` entries
- `8` confirmed `500` entries
- The same active `500` route was still present in the latest checked deployment

Representative `404` paths:
- `/wp-admin/index.php` (highest volume in sample)
- `/wp-login.php`
- `/blog/data-architecture-best-practices/amp`
- `/features/documentation/white-paper`
- `/features/documentation/white-paper/form-2`
- `/features/documentation/white-paper/form-3`

Representative `500` path:
- `/ko/features/demo/acp-features/1/integrating-querypie-with-redash`

Representative `500` error:
- `` `x-forwarded-host` header with value `www.querypie.com` does not match `origin` header with value `querypie.com` from a forwarded Server Actions request. Aborting the action. ``
- Deployment: `dpl_Bgau9eTAN5fS3qMHBn3SMwd7zuQc`

Interpretation:
- A large portion of the `404` sample looks like bot/scanner noise (`/wp-admin/*`, `/wp-login.php`).
- The `500` issue looks real and reproducible on a specific Korean demo/detail route.
- The host mismatch between `www.querypie.com` and `querypie.com` is the most actionable lead.

### 4. querypie-docs

24h findings:
- `50` sampled distinct `404` entries
- `>=1000` confirmed `500` entries in the last 24 hours (the Vercel CLI result hit the `1000` line cap)
- This is the noisiest and most severe runtime issue observed in the check

Representative `404` paths:
- `/ko/user-manual/database-access-control/api-reference/11.4.1/v0.9`
- `/en/wiki/spaces/QM/pages/736756862/10.2.0-en+QueryPie+Docs.md`
- `/en/wiki/spaces/QM/pages/634519553/10.1.0-ko+QueryPie+Docs..md`
- `/ja/release-notes/11.5.0-11.5.3`

Representative `500` paths:
- `/__attachments/634258119/image-20240721-070743.png`
- multiple `/__attachments/...` image routes

Representative `500` error:
- `TypeError: {(intermediate value)(intermediate value)(intermediate value)}[c] is not a function`
- Digest: `790445581`
- Deployment: `dpl_GM6n1g3MMikskLxjnThmosnd65y5`

Interpretation:
- This appears to be a real and high-volume application/runtime failure affecting attachment asset requests.
- The error signature is consistent across many failing requests, which suggests one shared broken path or rendering/loader bug rather than unrelated random failures.
- This issue should be treated as higher priority than the other findings from this check.

## 30d cross-check

- `corp-web-japan`: runtime log query showed no abnormal entries, but synthetic testing proved that edge/static 404s can still occur outside runtime-log visibility
- `corp-web-v2`: no abnormal entries found in the sampled check
- `corp-web-japan-main-only-deploy`: no abnormal entries found in the sampled check
- `querypie-ai-docs`: nearly the same as the 24h result, with one additional sampled `404`
- `corp-web-app`: same active `500` issue remained visible
- `querypie-docs`: same attachment-related `500` pattern remained visible

## Notes on counting

- `5xx` counts were taken from `vercel logs --level error` in production.
- For `querypie-docs`, the `5xx` query reached the CLI sampling cap at `1000`, so the true count is at least `1000`, not exactly `1000`.
- `404` searches produced duplicated CLI output in some projects, so the `404` numbers above are treated as sampled distinct entries, not authoritative full totals.
- This page is therefore suitable as an operational snapshot, not a final incident metric source of truth.
- For `corp-web-japan`, runtime-log counts must not be interpreted as full user-visible 404 counts because edge/static 404 responses may not appear there.

## Recommended next actions

1. `querypie-docs`
   - Investigate attachment handling for `/__attachments/...`
   - Reproduce the shared `TypeError` from deployment `dpl_GM6n1g3MMikskLxjnThmosnd65y5`
   - Confirm whether the failure is tied to one loader/component path

2. `corp-web-app`
   - Reproduce `/ko/features/demo/acp-features/1/integrating-querypie-with-redash`
   - Inspect canonical host handling and any forwarded Server Actions behavior between `www.querypie.com` and `querypie.com`

3. `querypie-ai-docs`
   - Investigate `/sitemap.xml.gz`
   - Confirm whether the same `TypeError` is caused by sitemap generation logic or a shared route helper

4. `corp-web-japan`
   - No immediate runtime-log follow-up needed based on this check
