# Website Migration Plan

## Purpose

This page is a migration dashboard for replacing the current `https://www.querypie.com/ja` website with `corp-web-japan`.

The classification is based on whether the existing public content/functionality on `querypie.com/ja` has actually been replaced by local public routes in `corp-web-japan`, not on content volume alone.

## Baseline

- Goal: replace the current Japan website at `https://www.querypie.com/ja` with `corp-web-japan`
- Baseline snapshot: latest `origin/main` at 2026-05-18 11:03:44 KST
- Baseline SHA: `558a679ab8e22be5e07d6ee8d75e3b975e1a4235`
- Baseline commit time: `2026-05-18 01:07:44 KST`
- Baseline commit title: `fix: route legacy content redirects to local pages (#573)`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

This page is based on the actual route/content/sitemap implementation at the SHA above, not on older planning notes or stale README wording.

## Executive summary

On latest `main`, the Japan-site replacement readiness for `corp-web-japan` is now in a state where the major public surfaces are locally replaced.

- `/services/aip`, `/platform/ai/aihub`, and `/platform/ai/aip` no longer go to upstream `querypie.com/ja`; they redirect to the local `/platforms/aip` canonical page.
- ACP child pages, `/platform/security/*` compatibility routes, plans/pricing, company pages, legal/policy pages, AIP/ACP/FDE platform-service pages, and the publication/resource/demo/event families all continue to use local public routes.
- `/privacy-policy` and `/terms-of-service` are public local pages. Latest `src/app/sitemap.ts` explicitly documents that these two legal pages are intentionally noindex public pages and are therefore omitted from the sitemap.
- `key-values` does not have a separate local page, but the shipped content is the same as the value-card section on the AIP page, so it is classified as covered by that section on `/platforms/aip`. Whether to keep a separate `/key-values` endpoint is a route-policy/redirect choice.
- There are currently no major upstream blockers from a public replacement perspective.
- The remaining item is an optional route-policy follow-up rather than a migration blocker:
  - Decide whether the exact legacy `key-values` URL should be preserved as a local alias/redirect.
  - Handle other long-tail redirects only when an actual 404 or wrong target is confirmed.

In short, the major public surfaces of the Japan site are locally replaced; the remaining work is long-tail compatibility policy.

## Readiness at a glance

- Major public entrypoints already owned locally by `corp-web-japan`: 35
  - `/`
  - `/solutions/ai-crew`, `/solutions/ai-dashi`
  - `/blog`, `/whitepapers`, `/news`, `/resources`, `/events`
  - `/introduction-deck`, `/glossary`, `/manuals`
  - `/use-cases`, `/demo/aip`, `/demo/acp`
  - `/contact-us`
  - `/about-us`, `/certifications`
  - `/cookie-preference`, `/eula`, `/privacy-policy`, `/terms-of-service`
  - `/plans`, `/plans/aip`, `/plans/acp`
  - `/platforms/aip`, `/platforms/aip/integrations`, `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway`
  - `/platforms/acp`, `/platforms/acp/integrations`
  - `/platforms/acp/database-access-controller`, `/platforms/acp/kubernetes-access-controller`, `/platforms/acp/system-access-controller`, `/platforms/acp/web-access-controller`
  - `/services/fde`
- Major public replacement routes still redirecting to upstream `querypie.com/ja`: 0
- Major compatibility routes redirecting to local public canonical routes:
  - `/services/aip` → `/platforms/aip`
  - `/services/acp` → `/platforms/acp`
  - `/platform/ai/aihub` → `/platforms/aip`
  - `/platform/ai/aip` → `/platforms/aip`
  - `/platform/ai/aip/fde-services` → `/services/fde`
  - `/platform/ai/aip/usage-based-llm` → `/platforms/aip/usage-based-llm`
  - `/platform/ai/aip/mcp-gateway` → `/platforms/aip/mcp-gateway`
  - `/platform/security/database-access-controller` → `/platforms/acp/database-access-controller`
  - `/platform/security/kubernetes-access-controller` → `/platforms/acp/kubernetes-access-controller`
  - `/platform/security/system-access-controller` → `/platforms/acp/system-access-controller`
  - `/platform/security/web-access-controller` → `/platforms/acp/web-access-controller`
  - `/pricing` → `/plans`
  - `/company` → `/about-us`
  - `/company/news` → `/news`
- Remaining preview/local-only migration entrypoints under `/t/*`: 0
  - The former `/t/platforms/acp/*` routes have been promoted to public `/platforms/acp/*` pages.
  - The former `/t/plans/*` routes have been promoted to public `/plans/*` pages.
- Local/public detail-route families already implemented: 11
  - `/blog/:id/:slug`
  - `/whitepapers/:id/:slug`
  - `/news/:id/:slug`
  - `/use-cases/:id/:slug`
  - `/demo/aip/:id/:slug`
  - `/demo/acp/:id/:slug`
  - `/events/:id/:slug`
  - `/introduction-deck/:id/:slug`
  - `/glossary/:id/:slug`
  - `/manuals/:id/:slug`
  - `/privacy-policy/:slug`

## What changed on latest main compared with the previous document

- Legacy content redirects now go local
  - `/company` redirects to local `/about-us`.
  - `/company/news` redirects to local `/news`.
  - `/ja/company/news` also redirects to local `/news`.
  - `/api-docs.html` redirects to the actual replacement target, `https://docs.querypie.com/ja/api-reference`.
- Legal sitemap/indexing policy is now explicit
  - `src/app/sitemap.ts` now comments that `/privacy-policy` and `/terms-of-service` are public local legal pages, but are intentionally noindex and therefore omitted from the sitemap.
  - The previous document's “confirm sitemap/indexing policy” item is no longer treated as a migration follow-up.
- Existing completed state remains intact
  - `/services/aip`, `/platform/ai/aihub`, and `/platform/ai/aip` continue to redirect to local `/platforms/aip`.
  - ACP child pages and `/platform/security/*` compatibility routes continue to use the public local `/platforms/acp/*` route structure.
  - Plans/pricing continue to use public local routes at `/plans`, `/plans/aip`, and `/plans/acp`, plus `/pricing` → `/plans`.
  - Company, legal/policy, publications, resources, use-cases/demos, events, AIP main/integrations/feature pages, ACP main/integrations, and FDE continue to use local public routes.
- No preview `/t/*` migration backlog remains
  - Latest main has no `src/app/t` route tree.

## Dashboard

| Area | Public state on latest main | Evidence | Replacement readiness | Next action | Priority |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | [`/`](https://stage.querypie.ai/) | ready | Keep current state | Done |
| Solutions | local public pages | [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew), [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | ready | Keep current state | Done |
| Contact | local public page + local submit flow | [`/contact-us`](https://stage.querypie.ai/contact-us), `/contact-us/submit` | ready | Keep current state | Done |
| Company | local public pages + local compatibility redirects | [`/about-us`](https://stage.querypie.ai/about-us), [`/certifications`](https://stage.querypie.ai/certifications); `/company` → `/about-us`, `/company/news` → `/news` | migrated | Keep current state | Done |
| Legal / policy | local public pages; legal docs intentionally noindex | [`/cookie-preference`](https://stage.querypie.ai/cookie-preference), [`/eula`](https://stage.querypie.ai/eula), [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) | migrated | Keep noindex/sitemap exclusion policy | Done |
| Blog | local public list + local detail family | 29 MDX files, 3 hidden records, 3 redirect records | migrated | Keep intentional hidden/redirect policy | Done |
| Whitepapers | local public list + local detail/download flow | 30 MDX files, 1 hidden record, 1 redirect record, 2 gated records | migrated | Keep gating policy | Done |
| News | local public list + local detail family | 14 MDX files, 0 redirect records | migrated | Keep current state | Done |
| Resources hub | local public list | [`/resources`](https://stage.querypie.ai/resources) | migrated | Keep current state | Done |
| Introduction deck | local public list + local detail family | 2 MDX files, 2 gated records | migrated | Keep gating policy | Done |
| Glossary | local public list + local detail family | 1 MDX file | migrated | Keep current state | Done |
| Manuals | local public list + local detail family | 7 MDX files | migrated | Keep current state | Done |
| Use cases | local public list + local detail family | 29 MDX files, [`/use-cases`](https://stage.querypie.ai/use-cases) | migrated | Keep legacy `/demo/use-cases` redirect | Done |
| AIP demos | local public list + local detail family | 1 MDX file, [`/demo/aip`](https://stage.querypie.ai/demo/aip) | migrated | Keep current state | Done |
| ACP demos | local public list + local detail family | 26 MDX files, [`/demo/acp`](https://stage.querypie.ai/demo/acp) | migrated | Keep current state | Done |
| Events | local public list + local detail family | 27 MDX files, 4 hidden/redirect records | migrated | Keep intentional redirect records | Done |
| Plans / pricing | local public pages | [`/plans`](https://stage.querypie.ai/plans), [`/plans/aip`](https://stage.querypie.ai/plans/aip), [`/plans/acp`](https://stage.querypie.ai/plans/acp); `/pricing` redirects to `/plans` | migrated | Keep current state; keep `/pricing/calculator` as helper `notFound()` | Done |
| AIP platform | local public pages + local compatibility redirects | [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations), [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway); `/services/aip`, `/platform/ai/aihub`, `/platform/ai/aip` → `/platforms/aip` | migrated | Keep current state | Done |
| ACP platform | landing/integrations/child pages local | [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations), `/platforms/acp/*` child pages | migrated | Keep current state | Done |
| FDE service | local public page | [`/services/fde`](https://stage.querypie.ai/services/fde) | migrated | Keep current state | Done |
| Key values | covered by AIP value section | The value-card section on `/platforms/aip` contains the same content as live `/ja/key-values` | covered | Decide only whether to preserve the exact legacy endpoint | Optional |

## Family-by-family detail

### Completed public local surfaces

- [`/`](https://stage.querypie.ai/)
  - Local public top page.
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew), [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)
  - Local public solution pages.
- [`/contact-us`](https://stage.querypie.ai/contact-us)
  - Local public page and `/contact-us/submit` submit flow exist.
- [`/about-us`](https://stage.querypie.ai/about-us), [`/certifications`](https://stage.querypie.ai/certifications)
  - Company pages have been promoted to public local routes.
  - `/company` and `/company/news` redirect locally to `/about-us` and `/news`.
- [`/cookie-preference`](https://stage.querypie.ai/cookie-preference), [`/eula`](https://stage.querypie.ai/eula), [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
  - Legal/policy pages have been promoted to public local routes.
  - `/privacy-policy` and `/terms-of-service` are intentionally noindex and omitted from the sitemap.
- [`/blog`](https://stage.querypie.ai/blog), [`/whitepapers`](https://stage.querypie.ai/whitepapers), [`/news`](https://stage.querypie.ai/news)
  - Publication list/detail routes operate as local public routes.
- [`/resources`](https://stage.querypie.ai/resources), [`/introduction-deck`](https://stage.querypie.ai/introduction-deck), [`/glossary`](https://stage.querypie.ai/glossary), [`/manuals`](https://stage.querypie.ai/manuals)
  - Resource hub and resource detail families operate as local public routes.
- [`/use-cases`](https://stage.querypie.ai/use-cases), [`/demo/aip`](https://stage.querypie.ai/demo/aip), [`/demo/acp`](https://stage.querypie.ai/demo/acp)
  - Use-case/demo list/detail routes operate as local public routes.
- [`/events`](https://stage.querypie.ai/events)
  - Local public list and `/events/:id/:slug` detail family exist.
- [`/plans`](https://stage.querypie.ai/plans), [`/plans/aip`](https://stage.querypie.ai/plans/aip), [`/plans/acp`](https://stage.querypie.ai/plans/acp)
  - Plans/pricing pages have been promoted to public local routes.
- [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations), [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway)
  - Core public local routes for the AIP platform family.
- [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations), [`/platforms/acp/database-access-controller`](https://stage.querypie.ai/platforms/acp/database-access-controller), [`/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/platforms/acp/kubernetes-access-controller), [`/platforms/acp/system-access-controller`](https://stage.querypie.ai/platforms/acp/system-access-controller), [`/platforms/acp/web-access-controller`](https://stage.querypie.ai/platforms/acp/web-access-controller)
  - ACP landing/integrations/child pages have been promoted to public local routes.
- [`/services/fde`](https://stage.querypie.ai/services/fde)
  - FDE public local route.

### Public routes still redirecting upstream

- On latest main, none of the major public replacement routes remain upstream `querypie.com/ja` redirects.
- [`/services/aip`](https://stage.querypie.ai/services/aip), [`/platform/ai/aihub`](https://stage.querypie.ai/platform/ai/aihub), and [`/platform/ai/aip`](https://stage.querypie.ai/platform/ai/aip) redirect to local `/platforms/aip` with 307.
- [`/company`](https://stage.querypie.ai/company) and [`/company/news`](https://stage.querypie.ai/company/news) redirect to local `/about-us` and `/news` with 307.

### Scope / route-policy decisions

- Key values
  - Live `https://www.querypie.com/ja/key-values` is a standalone URL, but the shipped content is the value-card section on the AIP page.
  - Latest main's [`/platforms/aip`](https://stage.querypie.ai/platforms/aip) includes the same `成果にこだわるエンタープライズAI` / `AI導入を、ワンストップで実現する３つの価値` section, so it is treated as covered from a migration-completeness perspective.
  - Whether to create a separate `/key-values` local alias/redirect is a long-tail compatibility policy decision, not a migration blocker.

## Recommended migration order

### P0 — remaining public replacement blockers

- There are no major public replacement blockers on latest main.

### P1 — route-policy follow-up

1. Decide whether to preserve the exact legacy `key-values` URL
   - The content is covered by the value section on `/platforms/aip`.
   - A separate `/key-values` alias/redirect should be judged only as long-tail compatibility.

### P2 — optional scope

1. Clean up other long-tail compatibility redirects only when an actual error or wrong target is confirmed.

## Suggested swim-lane view

```mermaid
flowchart LR
  subgraph Done[Done / strong local ownership]
    D1[Top + solutions]
    D2[Company + contact]
    D3[Legal / policy]
    D4[Publications]
    D5[Resources]
    D6[Use cases + demos]
    D7[Events]
    D8[Plans / pricing]
    D9[AIP / ACP main + integrations]
    D10[ACP child pages]
    D11[FDE]
  end

  subgraph P0[P0 / remaining public replacement blocker]
    P01[None on latest main]
  end

  subgraph P1[P1 / route-policy decision]
    P11[Key values exact URL policy]
  end

  subgraph P2[P2 / optional]
    P21[Other long-tail redirects]
  end
```

## Practical interpretation

If the question is “Can `corp-web-japan` already replace `querypie.com/ja` on latest `origin/main`?”, the answer is:

- Most public surfaces have already been replaced locally.
- Former blockers such as ACP child pages, plans/pricing, `/services/aip`, `/platform/ai/aihub`, and `/platform/ai/aip` are now all in the local route system.
- `/company` and `/company/news` also redirect to local replacement routes.
- `/privacy-policy` and `/terms-of-service` are public local pages; their sitemap omission is an intentional noindex policy.
- `key-values` is covered by the value section on `/platforms/aip`; preserving the exact URL is only an optional route-policy follow-up.

## Latest-main evidence files checked

- `README.md`
- `src/app/page.tsx`
- `src/app/sitemap.ts`
- `src/app/about-us/page.tsx`
- `src/app/certifications/page.tsx`
- `src/app/contact-us/page.tsx`
- `src/app/contact-us/submit/route.ts`
- `src/app/company/route.ts`
- `src/app/company/news/route.ts`
- `src/app/cookie-preference/page.tsx`
- `src/app/eula/page.tsx`
- `src/app/privacy-policy/page.tsx`
- `src/app/privacy-policy/[slug]/page.tsx`
- `src/app/terms-of-service/page.tsx`
- `src/app/plans/page.tsx`
- `src/app/plans/aip/page.tsx`
- `src/app/plans/acp/page.tsx`
- `src/app/pricing/route.ts`
- `src/app/pricing/calculator/page.tsx`
- `src/app/platforms/aip/page.tsx`
- `src/app/platforms/aip/integrations/page.tsx`
- `src/app/platforms/aip/usage-based-llm/page.tsx`
- `src/app/platforms/aip/mcp-gateway/page.tsx`
- `src/app/platforms/acp/page.tsx`
- `src/app/platforms/acp/integrations/page.tsx`
- `src/app/platforms/acp/database-access-controller/page.tsx`
- `src/app/platforms/acp/kubernetes-access-controller/page.tsx`
- `src/app/platforms/acp/system-access-controller/page.tsx`
- `src/app/platforms/acp/web-access-controller/page.tsx`
- `src/app/services/aip/route.ts`
- `src/app/services/acp/route.ts`
- `src/app/services/fde/page.tsx`
- `src/app/platform/ai/aihub/route.ts`
- `src/app/platform/ai/aip/route.ts`
- `src/app/platform/security/*/route.ts`
- `src/app/blog/page.tsx`, `src/app/whitepapers/page.tsx`, `src/app/news/page.tsx`
- `src/app/resources/page.tsx`, `src/app/introduction-deck/page.tsx`, `src/app/glossary/page.tsx`, `src/app/manuals/page.tsx`
- `src/app/use-cases/page.tsx`, `src/app/demo/aip/page.tsx`, `src/app/demo/acp/page.tsx`, `src/app/events/page.tsx`
- `src/app/api-docs.html/route.ts`
- `src/content/**/*.mdx`

## Related pages

- [Website-Migration-Plan](Website-Migration-Plan)
- [Website-Migration-Plan-ko](Website-Migration-Plan-ko)
- [Website-Migration-Plan-ja](Website-Migration-Plan-ja)
- [Sitemap](Sitemap)
- [Route-Local-Authoring](Route-Local-Authoring)
- [Route-Local-Authoring-ko](Route-Local-Authoring-ko)
- [Blog](Blog)
- [WhitePapers](WhitePapers)
- [Events](Events)
