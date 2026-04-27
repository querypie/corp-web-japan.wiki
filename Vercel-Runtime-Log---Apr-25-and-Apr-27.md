# Vercel Runtime Log - Apr 25 through Apr 27

Date: 2026-04-27 14:30 KST
Repo wiki: `querypie/corp-web-japan`
Reference page: [Vercel Runtime Log - Apr 25](Vercel-Runtime-Log---Apr-25)
Product repo main snapshot used for this rewrite: `e6c038d9bad1fddf437470b85ec52559cbd53132` (`fix: redirect sitemap-backed missing paths to querypie.com (#96)`)
Vercel project: `corp-web-japan`

## Scope

- Checked `corp-web-japan` only
- Environment: `production`
- Day windows covered in KST:
  - `2026-04-25 00:00:00` to `2026-04-26 00:00:00`
  - `2026-04-26 00:00:00` to `2026-04-27 00:00:00`
  - `2026-04-27 00:00:00` to `2026-04-27 14:30:41`
- Focus: `404`, `307`, and `5xx` behavior in Vercel Runtime Logs

## Method and caveats

- Apr 26 and Apr 27 windows were re-queried directly on 2026-04-27.
- Direct re-query of the Apr 25 historical window now returned Vercel CLI `Response Error (400)`, so the Apr 25 sampled figures below are carried forward from the previously published Apr 26 audit page rather than freshly re-exported today.
- JSON log rows were deduplicated by log `id` before counting because Vercel CLI can repeat the same rows in one window.
- Several filtered queries plateaued at about `50` unique rows even when the requested limit was higher. Treat all counts below as sampled runtime-log evidence, not authoritative traffic totals.
- `5xx` was checked via `--level error` and then filtered client-side to status codes starting with `5`, following the more reliable Vercel runtime-log pattern.

## Executive summary

- No sampled `5xx` runtime responses were observed in any covered window.
- The runtime-log story remains a `404` vs `307` classification problem, not a server-error problem.
- The strongest repeated sampled `307` path is still `/contact-us`, and Apr 27 showed a much heavier concentration there than Apr 26.
- Apr 26 and Apr 27 sampled `404` traffic was dominated mostly by scanner or malformed-request noise such as WordPress probes, `.env` probes, and other obviously invalid paths.
- The main non-scanner misses worth watching in the refreshed Apr 26 and Apr 27 sample are:
  - `/privacy-policy-en/26-01-15`
  - `/assets/images/07-blog/event-thumb-5.png`
  - `/api/og/ja`
  - malformed inbound paths such as `/jahttps:/www.querypie.com/...`
- Apr 25 remains useful as the baseline showing that runtime-visible `404` and `307` behavior was already present, but that day could not be re-exported directly on Apr 27.

## Day-by-day sampled snapshot

| Day (KST) | General deduped sample | `404` filtered sample | `307` filtered sample | `5xx` filtered sample | Source |
| --- | --- | --- | --- | --- | --- |
| Apr 25 | `200: 15`, `307: 25`, `404: 10` | `27` | `50` | `0` | carried forward from the existing Apr 26 audit page |
| Apr 26 | `200: 7`, `304: 2`, `307: 38`, `404: 3` | `46` | `50` | `0` | re-queried on Apr 27 |
| Apr 27 (through 14:30 KST) | `200: 15`, `304: 9`, `307: 25`, `404: 1` | `50` | `50` | `0` | re-queried on Apr 27 |

Interpretation:
- The general sample is the fastest shape-of-traffic view for each window.
- The filtered `404` and `307` queries are better for path-level analysis, but they are still sampled and often capped.
- Apr 26 and Apr 27 both skewed strongly toward redirects in the general sample.
- Even when the general sample shows very few `404` rows, the dedicated `404` query still reveals a broader sampled tail of runtime-visible misses.

## 404 analysis

### Main sampled `404` paths in the refreshed Apr 26 and Apr 27 data

Top sampled `404` paths after dedupe in the windows re-queried on Apr 27:
- `/wp-admin/install.php`: 12
- `/login`: 4
- `/admin`: 4
- `/wp-login.php`: 4
- `/privacy-policy-en/26-01-15`: 2
- `/register`: 2
- `/user/login`: 2
- `/administrator`: 2
- `/wp-admin`: 2
- `/`: 2
- `/assets/images/07-blog/event-thumb-5.png`: 1
- `/api/og/ja`: 1
- `/jahttps:/www.querypie.com/resources/discover/white-paper/15/redefining-pam-for-the-mcp-era`: 1
- `/cyberark.com`: 1
- `/jacyberark.com`: 1

### 404 buckets

#### 1. Clear scanner / probe noise

Most sampled `404` rows in the refreshed Apr 26 and Apr 27 windows were obvious probe traffic:
- `/wp-admin/install.php`
- `/wp-login.php`
- `/login`
- `/admin`
- `/register`
- `/user/login`
- `/administrator`
- `.env`-style probes such as `/release/.env`, `/current/.env`, `/private/.env`, `/config/.env`, `/core/.env`, `/src/.env`, `/frontend/.env`, `/backend/.env`
- random PHP-style paths such as `/gifclass.php`, `/flower.php`, `/file.php`

These do not point to a product regression by themselves. They show that runtime `404` visibility is continuing to capture common scanner traffic.

#### 2. Content-like or user-facing misses worth watching

The more interesting sampled `404` rows were:
- `/privacy-policy-en/26-01-15`
- `/assets/images/07-blog/event-thumb-5.png`
- `/api/og/ja`
- `/jahttps:/www.querypie.com/resources/discover/white-paper/15/redefining-pam-for-the-mcp-era`

### Notable finding: `/privacy-policy-en/26-01-15`

Why this stands out:
- latest `origin/main` has a local `/privacy-policy` redirect endpoint
- latest `origin/main` does not have a `/privacy-policy-en/...` route family
- footer and form links in the latest code point to `/privacy-policy`, not to `/privacy-policy-en/...`

Code evidence from latest `origin/main`:
- `src/app/privacy-policy/route.ts` redirects to `https://www.querypie.com/ja/privacy-policy`
- `src/components/layout/site-footer.tsx` links to `/privacy-policy`
- no `/privacy-policy-en/...` route exists in the latest main snapshot

Operational interpretation:
- this looks more like a stale inbound URL pattern than an intended local route
- if it repeats, it is a candidate for redirect coverage or source-link cleanup

### Notable finding: `/assets/images/07-blog/event-thumb-5.png`

Why this stands out:
- it appeared with `Googlebot-Image/1.0`
- the current repository still contains references to `/assets/images/07-blog/event-thumb-5.png` in older source-post HTML content
- the latest `origin/main` public tree does not contain a tracked `event-thumb-5.png` file

Operational interpretation:
- this is likely a real missing asset rather than pure scanner noise
- because the request came from `Googlebot-Image`, it is worth treating as an SEO-adjacent broken asset reference

### Notable finding: `/api/og/ja`

Why this stands out:
- it appeared on Apr 27 with user agent `Slack-ImgProxy`
- latest `origin/main` has no `src/app/api/**` route for `/api/og/ja`

Operational interpretation:
- this likely comes from an external preview/unfurl expectation rather than a currently implemented endpoint
- if unfurl previews matter for the referenced surface, the source URL pattern should be traced rather than treating this as scanner noise

## 307 analysis

### Main sampled `307` paths in the refreshed Apr 26 and Apr 27 data

Top sampled `307` paths after dedupe in the windows re-queried on Apr 27:
- `/contact-us`: 43
- `/demo/use-cases`: 8
- `/introduction-deck`: 4
- `/features/documentation`: 4
- `/services/acp`: 3
- `/demo/aip`: 3
- `/features/demo/acp-features/25/review-audit-logs`: 2
- `/services/fde`: 2
- `/services/aip`: 2
- `/resources`: 2
- `/news`: 2
- `/glossary`: 2
- `/demo/acp`: 2

### 307 buckets

#### 1. Intentional local redirect endpoints

`/contact-us` remained the strongest repeated sampled `307` path, and it became much more concentrated on Apr 27.

This is expected behavior, not an issue:
- latest `origin/main` contains `src/app/contact-us/route.ts`
- that route redirects to `https://www.querypie.com/ja/company/contact-us`
- it preserves the incoming query string exactly

So repeated `/contact-us` `307` entries should still be interpreted as healthy CTA traffic using the intended local redirect contract.

Other explicit local redirect endpoints visible in the sampled `307` set include paths such as:
- `/demo/use-cases`
- `/demo/aip`
- `/demo/acp`
- `/resources`
- `/news`
- `/glossary`
- `/introduction-deck`
- `/services/acp`
- `/services/aip`
- `/services/fde`

#### 2. Runtime missing-path redirects to `querypie.com`

The refreshed Apr 26 sample still included clear runtime redirect messages for content-style missing paths such as:
- `/features/demo/use-cases/5/lg-uplus-daniel-ku`
- `/features/documentation/white-paper/18/uncovering-mcp-security`
- `/features/documentation/white-paper/2/shell-native-command-control-ssh-proxy-architecture`
- `/features/documentation/white-paper/30/saas-end-or-evolution`
- `/features/demo/acp-features/25/review-audit-logs`

In the latest `origin/main` snapshot, this behavior is implemented in `src/app/[...missing]/page.tsx`:
- unresolved paths first try `buildQueryPieContentRedirectUrl(...)`
- if a redirect target is found, the runtime logs `[runtime-missing-redirect]` and returns a redirect
- otherwise the runtime logs `[runtime-404]` and returns `notFound()`

Operationally, this remains the key reason the site now exposes both:
- runtime-visible `307` for covered content-style misses
- runtime-visible `404` for genuinely unresolved paths

#### 3. Empty-message `307` rows are still normal in practice

In both refreshed windows, several `307` rows had empty `message` fields even though the status was clearly `307` and the source was `serverless`.

Interpretation:
- not every `307` in Vercel Runtime Logs is surfaced with an explicit structured runtime message
- the operationally important point is still that these requests redirected instead of falling through to `404`

## 5xx analysis

### Current state

No sampled `5xx` runtime responses were observed in any covered window.

Interpretation:
- there is still no sampled evidence of an active production runtime server-error issue in `corp-web-japan`
- this document should stay centered on `404` triage and redirect classification rather than `500` investigation

## What changed from the Apr 25+26 page to this Apr 25 through Apr 27 rewrite

### 1. The main user-facing miss to watch changed

The previous Apr 25+26 page highlighted `/privacy-policy-ko` as the clearest user-facing miss.

In the refreshed Apr 26 and Apr 27 sample gathered today, `/privacy-policy-ko` did not recur. Instead, the clearer paths to watch now are:
- `/privacy-policy-en/26-01-15`
- `/assets/images/07-blog/event-thumb-5.png`
- `/api/og/ja`

### 2. `/contact-us` became even more dominant in `307`

Apr 27 partial-day runtime logs showed a stronger `/contact-us` concentration than Apr 26.

Interpretation:
- the local CTA redirect endpoint is actively used
- this should continue to be separated from unresolved-path analysis

### 3. The refreshed `404` profile is more obviously scanner-heavy

Compared with the earlier two-day writeup, the newly refreshed windows are even more dominated by:
- WordPress probes
- login/admin probes
- `.env` scans
- malformed or junk inbound paths

That means the next document update should continue to distinguish real route/asset misses from scanner traffic rather than treating the whole `404` set as one class.

## Practical conclusions

1. Runtime `404` visibility remains stable
- the earlier invisibility problem is still not the active operational issue

2. No sampled `5xx` issue is visible through Apr 27 14:30 KST
- the runtime-log evidence does not point to server errors as the current problem surface

3. The main work remains classification, not detection
- decide which repeated misses should stay `404`
- decide which should become redirects
- separate scanner noise from real broken links or missing assets

4. `/contact-us` `307` traffic is expected and healthy
- it reflects intentional use of the local redirect endpoint
- it should not be grouped with unresolved-path failures

5. The current watch list is narrower and more concrete than before
- `/privacy-policy-en/26-01-15` looks like a stale inbound route family
- `/assets/images/07-blog/event-thumb-5.png` looks like a real missing asset reference
- `/api/og/ja` looks like an external unfurl or preview expectation without a matching current endpoint

## Recommended next actions

1. Track `/privacy-policy-en/26-01-15` specifically
- if it keeps recurring, decide whether it should be redirected or whether the upstream/source link should be corrected

2. Check the broken asset path `/assets/images/07-blog/event-thumb-5.png`
- confirm where it is still referenced publicly
- decide whether to restore the asset or remove the stale reference

3. Trace the source of `/api/og/ja`
- if Slack or another preview surface still expects that endpoint, identify the source URL pattern and decide whether to support or eliminate it

4. Keep separating bot noise from real misses
- WordPress probes and `.env` scans do not justify the same response as product-facing route or asset issues

5. Continue using runtime logs as the first operational view
- for `corp-web-japan`, runtime logs now clearly expose both unresolved `404` traffic and redirect-normalized missing paths
