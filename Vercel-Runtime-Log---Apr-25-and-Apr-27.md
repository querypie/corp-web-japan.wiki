# Vercel Runtime Log - Apr 25 through Apr 27

Date: 2026-04-27 14:38 KST
Repo wiki: `querypie/corp-web-japan`
Reference page: [Vercel Runtime Log - Apr 25](Vercel-Runtime-Log---Apr-25)
Product repo main snapshot used for this rewrite: `e6c038d9bad1fddf437470b85ec52559cbd53132` (`fix: redirect sitemap-backed missing paths to querypie.com (#96)`)
Vercel project: `corp-web-japan`

## Scope

- Checked `corp-web-japan` only
- Environment: `production`
- Main validation focus:
  - Saturday Apr 25 and Sunday Apr 26 day-level aggregation
  - whether the Saturday fixes actually changed the Sunday runtime-log profile
  - include `307` redirect aggregation explicitly
- Day windows covered in KST:
  - `2026-04-25 00:00:00` to `2026-04-26 00:00:00` (Saturday)
  - `2026-04-26 00:00:00` to `2026-04-27 00:00:00` (Sunday)
  - `2026-04-27 00:00:00` to `2026-04-27 14:38:03` (Monday partial, follow-up spot check)

## Deployment timeline relevant to this validation

Production-ready deployment times in KST:

- `#91` `/ja`-prefixed path canonical redirect fix
  - commit: `806fdae326e405614487f4bba2cfa5d7ef15d034`
  - ready: `2026-04-25 11:32:09` KST (Saturday)
- `#95` runtime 404 visibility fix
  - commit: `0ddf2de52770c7a3a8dfd65f7eb67775c6d8e4bc`
  - ready: `2026-04-25 20:54:30` KST (Saturday)
- `#96` sitemap-backed missing-path redirect fix
  - commit: `e6c038d9bad1fddf437470b85ec52559cbd53132`
  - ready: `2026-04-25 21:33:46` KST (Saturday)

Interpretation for this document:
- Saturday Apr 25 is a mixed window because the fixes landed during that day.
- Sunday Apr 26 is the first full-day window entirely after the final `#96` production deployment.
- Therefore Sunday is the cleanest day-level validation window for asking whether the Saturday fixes actually took effect.

## Method and caveats

- Apr 26 and Apr 27 windows were re-queried directly on 2026-04-27.
- Direct re-query of Apr 25 historical sub-windows and the full Apr 25 window now returned Vercel CLI `Response Error (400)`.
- Because of that Vercel limitation, Apr 25 sampled figures below are carried forward from the already-published prior audit, while Apr 26 and Apr 27 are fresh re-queries.
- JSON log rows were deduplicated by log `id` before counting because Vercel CLI can repeat the same rows in one window.
- Several filtered queries plateaued at about `50` unique rows even when the requested limit was higher. Treat all counts below as sampled runtime-log evidence, not authoritative traffic totals.
- `5xx` was checked via `--level error` and then filtered client-side to status codes starting with `5`, following the more reliable Vercel runtime-log pattern.
- The general per-day sample and the dedicated `404` / `307` filtered queries should be read together. The general sample shows rough status mix; the filtered queries are better for path-level analysis.

## Executive summary

- Yes, the Saturday fixes appear to have materially changed the runtime-log picture by Sunday.
- The earlier "404 visibility gap" issue is resolved in the operational sense: Sunday still shows runtime-visible `404` rows with `[runtime-404]`.
- The missing-path normalization work in `#96` also appears to be effective: Sunday shows a redirect-heavy runtime profile, with many content-like misses now surfacing as `307` instead of unresolved `404`.
- No sampled `5xx` runtime responses were observed in Saturday, Sunday, or Monday partial windows.
- The remaining unresolved problems are narrower than before and are mostly:
  - scanner noise
  - a few stale inbound route patterns such as `/privacy-policy-en/26-01-15`
  - a likely real missing asset `/assets/images/07-blog/event-thumb-5.png`
  - a likely preview/unfurl expectation `/api/og/ja`

## Day-by-day aggregation

| Day | Window (KST) | General deduped sample | `404` filtered sample | `307` filtered sample | `5xx` filtered sample | Interpretation |
| --- | --- | --- | --- | --- | --- | --- |
| Sat Apr 25 | `00:00`-`24:00` | `200: 15`, `307: 25`, `404: 10` | `27` | `50` | `0` | mixed day; includes both pre-fix and post-fix traffic |
| Sun Apr 26 | `00:00`-`24:00` | `200: 7`, `304: 2`, `307: 38`, `404: 3` | `46` | `50` | `0` | first full day after `#96`; redirect-heavy and no sampled `5xx` |
| Mon Apr 27 | `00:00`-`14:38` | `200: 15`, `304: 9`, `307: 25`, `404: 1` | `50` | `50` | `0` | follow-up spot check; Sunday pattern broadly persists |

How to read this table:
- Saturday is not a clean before/after baseline because the fixes landed during the day.
- Sunday is the best day-level validation window.
- Monday partial is useful as a short persistence check, not as a full-day comparison.

## Saturday vs Sunday: did the fixes work?

## 1. Runtime 404 visibility issue

Expected behavior after `#95`:
- unknown paths should reach runtime
- runtime logs should contain `[runtime-404]`
- user-visible missing routes should no longer disappear entirely from runtime logs just because they were handled at the edge/static layer

Validation outcome:
- Sunday sampled `404` rows clearly exist
- Sunday `404` examples include `[runtime-404]` messages on `serverless` runtime entries
- Monday partial still shows the same pattern

Judgment:
- this issue is resolved from a runtime-observability perspective
- the question is no longer "why are 404s invisible?" but rather "which 404s are legitimate unresolved paths versus scanner noise?"

## 2. Missing-path redirect normalization issue

Expected behavior after `#96`:
- content-style missing paths that match the sitemap-backed redirect rules should become `307`
- truly unknown paths should stay `404`

Validation outcome from Sunday:
- the general Sunday sample is strongly redirect-heavy: `307: 38` vs `404: 3`
- Sunday filtered `307` sample includes content-style paths with explicit `[runtime-missing-redirect]` messages
- examples include:
  - `/features/demo/use-cases/5/lg-uplus-daniel-ku`
  - `/features/documentation/white-paper/18/uncovering-mcp-security`
  - `/features/documentation/white-paper/2/shell-native-command-control-ssh-proxy-architecture`
  - `/features/documentation/white-paper/30/saas-end-or-evolution`
  - `/features/demo/acp-features/25/review-audit-logs`

Judgment:
- this issue is largely resolved
- the Sunday runtime profile is consistent with the intended `#96` behavior: covered content-style misses now redirect; only the remaining uncovered or invalid requests stay `404`

## 3. 5xx risk check

Expected behavior:
- the fixes should not introduce new runtime server-error noise

Validation outcome:
- no sampled `5xx` runtime responses were observed on Saturday, Sunday, or Monday partial

Judgment:
- no evidence of a new `5xx` regression from the Saturday fixes

## Saturday and Sunday `307` aggregation

### Saturday Apr 25

Available sampled `307` aggregation from the previously captured Saturday audit:
- `/contact-us`: 17
- `/features/demo/webinars/1/cloud-certification-shortest-path`: 2
- `/company/news`: 2
- `/search`: 2
- `/features/documentation/white-paper/2/shell-native-command-control-ssh-proxy-architecture`: 2
- `/demo/aip`: 2
- `/certifications`: 2
- `/about-us`: 2
- `/resources`: 2
- `/glossary`: 2

Interpretation:
- even Saturday already showed the new mixed behavior of redirects plus unresolved 404s
- but because the deployments happened that evening, Saturday should not be used as the sole proof that the fixes worked end-to-end

### Sunday Apr 26

Fresh sampled `307` aggregation from the Sunday re-query:
- `/contact-us`: 9
- `/features/documentation`: 4
- `/introduction-deck`: 3
- `/features/demo/acp-features/25/review-audit-logs`: 2
- `/services/aip`: 2
- `/services/acp`: 2
- `/resources`: 2
- `/demo/use-cases`: 2
- `/demo/aip`: 2
- `/features/demo/use-cases/5/lg-uplus-daniel-ku`: 1
- `/features/documentation/white-paper/18/uncovering-mcp-security`: 1
- `/features/documentation/white-paper/2/shell-native-command-control-ssh-proxy-architecture`: 1
- `/features/documentation/white-paper/30/saas-end-or-evolution`: 1
- `/terms-of-service`: 1
- `/services/fde`: 1

Interpretation:
- Sunday still shows the expected local redirect endpoints such as `/contact-us`
- more importantly, it also shows redirected content-style misses that now match the runtime missing-path redirect rules
- this is exactly the shape we wanted after `#96`

### Monday Apr 27 partial

Fresh sampled `307` aggregation from the Monday spot check:
- `/contact-us`: 34
- `/demo/use-cases`: 6
- `/ja/features/demo/use-cases/10/kubernetes-manager-agent`: 1
- `/features/documentation/blog/21/why-we-need-ai-red-teaming`: 1
- `/company/contact-us`: 1
- `/services/acp`: 1
- `/demo/aip`: 1
- `/introduction-deck`: 1
- `/services/fde`: 1
- `/demo/acp`: 1
- `/glossary`: 1
- `/news`: 1

Interpretation:
- Monday partial confirms that redirect behavior persisted after Sunday
- `/contact-us` remains the heaviest repeated `307`, which is expected because it is an intentional local redirect endpoint

## Saturday and Sunday `404` aggregation

### Saturday Apr 25

Available sampled `404` aggregation from the previously captured Saturday audit:
- `/wp-admin/install.php`: 16
- `/.env.local`: 6
- `/.env`: 6
- `/.env.dev`: 4
- `/.env.prod`: 4
- `/features/demo/acp-features/12/grant-permissions-users-2`: 3
- `/missing-pages`: 3
- `/events`: 2
- `/privacy-policy-ko`: 2
- `/.git/HEAD`: 2
- `/.git/config`: 2

Interpretation:
- Saturday still had a mix of clear probe traffic and some content-like misses
- but because the day includes both pre-fix and post-fix time, it is not a clean after-fix signal

### Sunday Apr 26

Fresh sampled `404` aggregation from the Sunday re-query:
- `/wp-admin/install.php`: 11
- `/login`: 4
- `/admin`: 4
- `/privacy-policy-en/26-01-15`: 2
- `/register`: 2
- `/user/login`: 2
- `/administrator`: 2
- `/wp-admin`: 2
- `/wp-login.php`: 2
- `/assets/images/07-blog/event-thumb-5.png`: 1
- `/jahttps:/www.querypie.com/resources/discover/white-paper/15/redefining-pam-for-the-mcp-era`: 1
- `/cyberark.com`: 1
- `/jacyberark.com`: 1
- `/gifclass.php`: 1
- `/flower.php`: 1

Interpretation:
- Sunday `404` traffic is more clearly scanner-heavy than the earlier Saturday mixed window
- the non-scanner items are narrower and more actionable than before

### Monday Apr 27 partial

Fresh sampled `404` aggregation from the Monday spot check:
- `/wp-login.php`: 2
- `/`: 2
- `/api/og/ja`: 1
- `/wp-admin/install.php`: 1
- `/release/.env`: 1
- `/current/.env`: 1
- `/private/.env`: 1
- `/config/.env`: 1
- `/core/Database/.env`: 1
- `/core/app/.env`: 1
- `/core/.env`: 1
- `/src/.env`: 1
- `/frontend/.env`: 1
- `/server/.env`: 1
- `/backend/.env`: 1

Interpretation:
- Monday partial continues the same pattern: scanner-dominant `404` noise plus a very small tail of concrete follow-up candidates

## Remaining unresolved items after the fixes

These are the main candidates still worth follow-up after the Saturday deployments:

1. `/privacy-policy-en/26-01-15`
- latest main has `/privacy-policy` redirect logic
- latest main does not have a `/privacy-policy-en/...` route family
- likely stale inbound route pattern or stale external link

2. `/assets/images/07-blog/event-thumb-5.png`
- appears with `Googlebot-Image/1.0`
- older source-post HTML still references that asset path
- current public tree does not contain the file
- likely a real missing asset / broken image reference

3. `/api/og/ja`
- appears with `Slack-ImgProxy`
- latest main has no `src/app/api/**` route for that path
- likely preview/unfurl expectation rather than scanner traffic

## Overall judgment

If the question is:

"토요일 수정 배포 이후, 일요일 시점에 기존 문제가 해결되었는가?"

The best evidence-based answer is:

- Yes, largely yes.
- `#95` solved the runtime 404 visibility problem well enough that Sunday and Monday still show runtime-visible `404` entries.
- `#96` also appears effective: Sunday is the first full day after deployment, and its runtime logs are redirect-heavy, with content-style misses often showing up as `307` instead of unresolved `404`.
- No sampled `5xx` regression was introduced.
- What remains is not the original broad failure mode, but a narrower cleanup list of stale inbound paths, missing assets, and preview/unfurl-only endpoints.

## Recommended next actions

1. Keep using Sunday Apr 26 as the main after-fix validation day
- it is the first full day after the final Saturday deployment
- it is cleaner evidence than the mixed Saturday window

2. Separate operational follow-up into two buckets
- ignore scanner noise for product triage
- focus on concrete remaining misses such as `/privacy-policy-en/26-01-15`, `/assets/images/07-blog/event-thumb-5.png`, and `/api/og/ja`

3. Treat `/contact-us` separately from missing-path triage
- its `307` volume is expected healthy redirect traffic
- it should not be grouped with unresolved path failures

4. Continue spot-checking Monday-or-later windows for persistence
- the current Monday partial sample suggests the Sunday pattern is holding
