# Vercel Runtime Log - Apr 25 and Apr 26

Date: 2026-04-26
Repo wiki: `querypie/corp-web-japan`
Reference page: [Vercel Runtime Log - Apr 25](Vercel-Runtime-Log---Apr-25)
Product repo main snapshot used for this audit: `e6c038d9bad1fddf437470b85ec52559cbd53132` (`fix: redirect sitemap-backed missing paths to querypie.com (#96)`)
Vercel project: `corp-web-japan`

## Scope

- Checked `corp-web-japan` only
- Environment: `production`
- Day windows checked in KST:
  - `2026-04-25 00:00:00` to `2026-04-26 00:00:00`
  - `2026-04-26 00:00:00` to `2026-04-27 00:00:00`
- Focus: `404`, `307`, and `5xx` behavior in Vercel Runtime Logs

## Method and caveats

- Runtime logs were queried separately for each KST day window.
- JSON log rows were deduplicated by log `id` before counting because Vercel CLI repeated the same rows multiple times in several queries.
- Some queries returned only `50` unique rows even when `--limit 200` or higher was requested. Treat the counts below as sampled runtime-log evidence, not full traffic totals.
- `5xx` was checked via `--level error` and then filtered client-side to status codes starting with `5`, following the more reliable pattern for Vercel runtime-log audits.

## Executive summary

- `404` visibility in production runtime logs remained present on both Apr 25 and Apr 26.
- No sampled `5xx` runtime responses were observed on either day.
- Apr 25 was dominated by runtime-visible `307` redirects for content-style missing paths and intentional redirect endpoints, with `404` still present for unresolved paths.
- Apr 26 showed a stronger `404` skew in the sampled data, driven mostly by scanner-style probes such as `/.env*`, `/.git/*`, and WordPress paths.
- Across the two-day window, the most common sampled `307` path was `/contact-us`, which is expected behavior because the local route intentionally redirects to `https://www.querypie.com/ja/company/contact-us` while preserving the query string.
- A small number of user-facing or content-looking misses still appeared as `404`, most notably `/privacy-policy-ko`, `/events`, and several legacy content-style paths.

## Day-by-day sampled snapshot

| Day (KST) | General deduped sample | `404` filtered sample | `307` filtered sample | `5xx` filtered sample |
| --- | --- | --- | --- | --- |
| Apr 25 | `200: 15`, `307: 25`, `404: 10` | `27` | `50` | `0` |
| Apr 26 | `200: 20`, `307: 10`, `404: 20` | `50` | `50` | `0` |

Interpretation:
- The general per-day sample gives the quickest shape of traffic seen by runtime logs.
- The filtered `404` and `307` queries are better for path-level analysis, but they are still sampled views.
- Apr 25 leaned more toward redirect behavior in the sampled runtime data.
- Apr 26 leaned more toward scanner-driven `404` noise in the sampled runtime data.

## Two-day combined patterns

### General runtime-log shape

Combined deduped general-sample status counts across the two days:
- `200`: 35
- `307`: 35
- `404`: 30
- `5xx`: 0 observed in the checked filtered queries

This two-day view reinforces that the current operational picture is not a `5xx` issue. The main runtime-log story is classification between:
- intentional `307` redirects
- runtime-visible unresolved `404` requests

## 404 analysis

### Main sampled `404` paths across Apr 25 and Apr 26

Top sampled `404` paths after dedupe:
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

### 404 buckets

#### 1. Clear scanner / bot noise

Most of the Apr 26 `404` increase came from obvious probe traffic:
- `/.env.local`
- `/.env`
- `/.env.dev`
- `/.env.prod`
- `/.git/HEAD`
- `/.git/config`
- multiple WordPress-oriented probes such as `/wp-admin/...` and `/wp-content/...`

These paths do not suggest a product regression by themselves. They show that the runtime `404` surface is now visible enough to capture common automated probing.

#### 2. Content-like or user-facing misses worth watching

The more interesting sampled `404` paths were:
- `/privacy-policy-ko`
- `/events`
- `/company/news`
- `/features/demo/acp-features/11/use-web-terminal`
- `/features/demo/acp-features/12/grant-permissions-users-2`
- `/features/documentation/blog/11/seamless-figma-querypie-collaboration`
- `/posts/blog/b-001`
- `/posts/whitepaper/wp-001`

### Notable finding: `/privacy-policy-ko`

Apr 26 included repeated sampled `404` entries for `/privacy-policy-ko`.

Why this matters:
- the latest `origin/main` snapshot has a local `/privacy-policy` route
- it does not have a `/privacy-policy-ko` route
- therefore `/privacy-policy-ko` is likely a stale external/internal link pattern rather than a currently intended local route

Code evidence from latest `origin/main`:
- local links point to `/privacy-policy`
- route files exist for `src/app/privacy-policy/route.ts` and `src/app/terms-of-service/route.ts`
- no `/privacy-policy-ko` route exists in the latest main snapshot

Operational interpretation:
- this is the clearest sampled two-day `404` candidate that looks user-facing rather than scanner-generated
- if it repeats, it likely deserves either redirect coverage or source-link cleanup, depending on the intended URL policy

## 307 analysis

### Main sampled `307` paths across Apr 25 and Apr 26

Top sampled `307` paths after dedupe:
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

### 307 buckets

#### 1. Intentional local redirect endpoints

`/contact-us` was the strongest repeated sampled `307` path across both days.

This is expected behavior, not an issue:
- latest `origin/main` contains `src/app/contact-us/route.ts`
- that route redirects to `https://www.querypie.com/ja/company/contact-us`
- it preserves the incoming query string exactly

So repeated `/contact-us` `307` entries should be interpreted as normal CTA traffic using the intended local redirect contract.

#### 2. Runtime missing-path redirects to `querypie.com`

Apr 25 especially showed several sampled `307` rows with explicit runtime messages such as:
- `/features/demo/use-cases/10/kubernetes-manager-agent`
- `/features/demo`
- `/features/demo/webinars/2/okta-paloalto-querypie-webinar`
- `/solutions/aip/integrations`
- `/solutions/acp`
- `/company/certifications`

In the latest `origin/main` snapshot, this behavior is implemented in `src/app/[...missing]/page.tsx`:
- unresolved paths first try `buildQueryPieContentRedirectUrl(...)`
- if a redirect target is found, the runtime logs `[runtime-missing-redirect]` and returns a redirect
- otherwise the runtime logs `[runtime-404]` and returns `notFound()`

Operationally, this is the key reason the site now shows both:
- runtime-visible `307` for covered content-style misses
- runtime-visible `404` for genuinely unresolved paths

#### 3. Other route-level `307` traffic

Apr 26 also included sampled `307` paths such as:
- `/ja/terms-of-service`
- `/demo/aip`
- `/certifications`
- `/about-us`
- `/resources`
- `/glossary`

In the sampled log rows, some of these `307` entries had empty `message` fields even though the status was clearly `307` and the source was `serverless`.

Interpretation:
- not every `307` in Vercel Runtime Logs is surfaced with the same explicit runtime message shape
- the important operational point is still that these paths are redirecting rather than falling through to `404`

## 5xx analysis

### Current state

No sampled `5xx` runtime responses were observed for either checked day.

Interpretation:
- there is no sampled evidence here of an active production runtime server-error issue in `corp-web-japan`
- the current runtime-log focus should stay on `404` triage and redirect classification

## What changed between Apr 25 and Apr 26

### Apr 25

The sampled runtime story leaned toward redirect normalization:
- content-style missing paths frequently appeared as `307`
- `404` was still present, but the dominant visible behavior in the sample was “missing path becomes redirect when covered by current rules”

### Apr 26

The sampled runtime story leaned toward scanner noise on the `404` side:
- many `404` rows came from `.env`, `.git`, and WordPress-style probes
- `307` still existed, but the day’s `404` sample was much noisier and more clearly bot-driven
- `/privacy-policy-ko` stood out as the main path that looked like a real user-facing miss rather than a scanner probe

## Practical conclusions

1. Runtime `404` visibility is stable across both days
- the earlier invisibility problem is no longer the active operational issue

2. No sampled `5xx` issue is visible in this two-day window
- the runtime-log evidence does not point to server errors as the current problem surface

3. The current work is mostly classification, not detection
- decide which repeated misses should stay `404`
- decide which should become redirects
- distinguish scanner noise from real inbound-link problems

4. `/contact-us` `307` traffic is expected and healthy
- it reflects intentional use of the local redirect endpoint
- it should not be grouped with unresolved-path failures

5. `/privacy-policy-ko` is the main path to watch next
- unlike the scanner paths, it resembles a stale human-facing URL pattern
- unlike `/contact-us`, it is not currently covered by an intended local route in latest main

## Recommended next actions

1. Track `/privacy-policy-ko` specifically
- if it keeps recurring, decide whether the right fix is a redirect or cleanup of inbound links

2. Continue separating bot noise from user-facing misses
- `.env`, `.git`, and WordPress probes do not justify the same response as product-facing route misses

3. Watch repeated legacy content paths
- if `/events`, `/company/news`, or legacy `/features/...` paths continue to recur as `404`, re-check whether they should be covered by the current redirect policy

4. Keep using runtime logs as the first operational view
- for `corp-web-japan`, runtime logs now clearly expose both unresolved `404` traffic and redirect-normalized missing paths
