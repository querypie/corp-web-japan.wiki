# Website Migration Plan

## Purpose

This page is a migration dashboard for replacing the current `https://www.querypie.com/ja` website with `corp-web-japan`.

The classification is based on whether the existing public content/functionality on `querypie.com/ja` has actually been replaced by local public routes in `corp-web-japan`, not on content volume alone.

## Baseline

- Goal: replace the current Japan website at `https://www.querypie.com/ja` with `corp-web-japan`
- Baseline snapshot: latest `origin/main` at 2026-05-17 22:11:28 KST
- Baseline SHA: `62cd9dc800df86c90eca967e8fb4fe37464394e5`
- Baseline commit time: `2026-05-17 22:11:28 KST`
- Baseline commit title: `fix: align ACP child FAQ UI with live page (#570)`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

This page is based on the actual route/content/sitemap implementation at the SHA above, not on older planning notes or stale README wording.

## Executive summary

Replacement readiness has advanced again on latest `main`.

- Four ACP child pages have been promoted from preview-only routes to public local routes.
- The public `/platform/security/*` routes now redirect to local `/platforms/acp/*` canonical routes instead of upstream `querypie.com/ja`.
- The plans/pricing preview has also been promoted to public local routes at `/plans`, `/plans/aip`, and `/plans/acp`; `/pricing` redirects to `/plans`.
- Company pages, legal/policy pages, AIP/ACP/FDE platform-service pages, and publication/resource/demo/event families continue to use local public routes.
- The remaining migration blockers are now much narrower:
  - `/services/aip` and `/platform/ai/aihub` still redirect to the upstream AIP page.
  - `key-values` still requires a scope decision before it can be treated as part of the public replacement scope.
  - `/privacy-policy` and `/terms-of-service` are public local pages, but they are still absent from static sitemap entries, so indexing policy needs confirmation.

In short, most public surfaces and plans/pricing are now local. The remaining work is concentrated around AIP legacy/service aliases and the key-values scope decision.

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
- Public routes still redirecting upstream to `querypie.com/ja`: 2
  - `/services/aip`
  - `/platform/ai/aihub`
- Main compatibility routes that redirect to local public canonical routes:
  - `/services/acp` → `/platforms/acp`
  - `/platform/ai/aip` → `/platforms/aip`
  - `/platform/ai/aip/fde-services` → `/services/fde`
  - `/platform/ai/aip/usage-based-llm` → `/platforms/aip/usage-based-llm`
  - `/platform/ai/aip/mcp-gateway` → `/platforms/aip/mcp-gateway`
  - `/platform/security/database-access-controller` → `/platforms/acp/database-access-controller`
  - `/platform/security/kubernetes-access-controller` → `/platforms/acp/kubernetes-access-controller`
  - `/platform/security/system-access-controller` → `/platforms/acp/system-access-controller`
  - `/platform/security/web-access-controller` → `/platforms/acp/web-access-controller`
  - `/pricing` → `/plans`
- Preview/local-only migration entrypoints still under `/t/*`: 0
  - Previous `/t/platforms/acp/*` routes have been promoted to `/platforms/acp/*` public pages.
  - Previous `/t/plans/*` routes have been promoted to `/plans/*` public pages.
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

## What changed since the previous version

- ACP child rollout is complete.
  - `/platforms/acp/database-access-controller`, `/platforms/acp/kubernetes-access-controller`, `/platforms/acp/system-access-controller`, and `/platforms/acp/web-access-controller` are public local `page.tsx` routes.
  - Existing `/platform/security/*` routes now redirect to the matching `/platforms/acp/*` route with 307 instead of redirecting upstream.
  - All four public local routes are included in `src/app/sitemap.ts` static routes.
- Plans/pricing rollout is complete.
  - `/plans`, `/plans/aip`, and `/plans/acp` are public local `page.tsx` routes.
  - `/pricing` redirects to `/plans` with 307.
  - `/pricing/calculator` is still a `notFound()` helper page and is not treated as a separate public calculator implementation.
- Remaining upstream redirect scope is smaller.
  - Only `/services/aip` and `/platform/ai/aihub` remain as major public replacement gaps redirecting to the upstream AIP page.
- The preview `/t/*` migration backlog is cleared.
  - ACP child pages and plans/pricing preview routes that were previously under `/t/*` have all been promoted to public routes.
- Previously completed state remains stable.
  - Company, legal/policy, publications, resources, use-cases/demos, events, AIP main/integrations/feature pages, ACP main/integrations, and FDE remain on local public routes.

## Dashboard

| Area | Public status on latest main | Evidence | Replacement readiness | Next action | Priority |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | [`/`](https://stage.querypie.ai/) | ready | keep as-is | Done |
| Solutions | local public pages | [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew), [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | ready | keep as-is | Done |
| Contact | local public page + local submit flow | [`/contact-us`](https://stage.querypie.ai/contact-us), `/contact-us/submit` | ready | keep as-is | Done |
| Company | local public pages | [`/about-us`](https://stage.querypie.ai/about-us), [`/certifications`](https://stage.querypie.ai/certifications) | migrated | keep as-is | Done |
| Legal / policy | local public pages | [`/cookie-preference`](https://stage.querypie.ai/cookie-preference), [`/eula`](https://stage.querypie.ai/eula), [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) | migrated | check sitemap/indexing policy separately | Done / follow-up |
| Blog | local public list + local detail family | 29 MDX files, 3 hidden, 3 redirect records | migrated | keep intentional hidden/redirect policy | Done |
| Whitepapers | local public list + local detail/download flow | 30 MDX files, 1 hidden, 1 redirect record, 2 gated | migrated | keep gating policy | Done |
| News | local public list + local detail family | 14 MDX files, 0 redirect records | migrated | keep as-is | Done |
| Resources hub | local public list | [`/resources`](https://stage.querypie.ai/resources) | migrated | keep as-is | Done |
| Introduction deck | local public list + local detail family | 2 MDX files, 2 gated | migrated | keep gating policy | Done |
| Glossary | local public list + local detail family | 1 MDX file | migrated | keep as-is | Done |
| Manuals | local public list + local detail family | 7 MDX files | migrated | keep as-is | Done |
| Use cases | local public list + local detail family | 29 MDX files, [`/use-cases`](https://stage.querypie.ai/use-cases) | migrated | keep legacy `/demo/use-cases` redirect | Done |
| AIP demos | local public list + local detail family | 1 MDX file, [`/demo/aip`](https://stage.querypie.ai/demo/aip) | migrated | keep as-is | Done |
| ACP demos | local public list + local detail family | 26 MDX files, [`/demo/acp`](https://stage.querypie.ai/demo/acp) | migrated | keep as-is | Done |
| Events | local public list + local detail family | 27 MDX files, 4 hidden/redirect records | migrated | keep intentional redirect records | Done |
| Plans / pricing | local public pages | [`/plans`](https://stage.querypie.ai/plans), [`/plans/aip`](https://stage.querypie.ai/plans/aip), [`/plans/acp`](https://stage.querypie.ai/plans/acp); `/pricing` redirects to `/plans` | migrated | keep as-is; keep `/pricing/calculator` as helper `notFound()` | Done |
| AIP platform | local public pages, two upstream aliases remain | [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations), [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway); `/services/aip`, `/platform/ai/aihub` redirect upstream | mostly migrated | decide AIP alias policy | P0 / policy |
| ACP platform | landing/integrations/child pages local | [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations), `/platforms/acp/*` child pages | migrated | keep as-is | Done |
| FDE service | local public page | [`/services/fde`](https://stage.querypie.ai/services/fde) | migrated | keep as-is | Done |
| Key values | no local page | no dedicated route on latest main | scope decision needed | decide whether it belongs to Japan-site scope | P2 |

## Family-by-family detail

### Completed public local surfaces

- [`/`](https://stage.querypie.ai/) — local public top page
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew), [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) — local public solution pages
- [`/contact-us`](https://stage.querypie.ai/contact-us) — local public page with `/contact-us/submit`
- [`/about-us`](https://stage.querypie.ai/about-us), [`/certifications`](https://stage.querypie.ai/certifications) — company pages promoted to public local routes
- [`/cookie-preference`](https://stage.querypie.ai/cookie-preference), [`/eula`](https://stage.querypie.ai/eula), [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) — legal/policy pages promoted to public local routes
- [`/blog`](https://stage.querypie.ai/blog), [`/whitepapers`](https://stage.querypie.ai/whitepapers), [`/news`](https://stage.querypie.ai/news) — local public publication list/detail routes
- [`/resources`](https://stage.querypie.ai/resources), [`/introduction-deck`](https://stage.querypie.ai/introduction-deck), [`/glossary`](https://stage.querypie.ai/glossary), [`/manuals`](https://stage.querypie.ai/manuals) — local public resource hub and resource detail families
- [`/use-cases`](https://stage.querypie.ai/use-cases), [`/demo/aip`](https://stage.querypie.ai/demo/aip), [`/demo/acp`](https://stage.querypie.ai/demo/acp) — local public use-case/demo list/detail routes
- [`/events`](https://stage.querypie.ai/events) — local public list plus `/events/:id/:slug` detail family
- [`/plans`](https://stage.querypie.ai/plans), [`/plans/aip`](https://stage.querypie.ai/plans/aip), [`/plans/acp`](https://stage.querypie.ai/plans/acp) — plans/pricing pages promoted to public local routes
- [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations), [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway) — core AIP platform public local routes
- [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations), [`/platforms/acp/database-access-controller`](https://stage.querypie.ai/platforms/acp/database-access-controller), [`/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/platforms/acp/kubernetes-access-controller), [`/platforms/acp/system-access-controller`](https://stage.querypie.ai/platforms/acp/system-access-controller), [`/platforms/acp/web-access-controller`](https://stage.querypie.ai/platforms/acp/web-access-controller) — ACP landing/integrations/child pages promoted to public local routes
- [`/services/fde`](https://stage.querypie.ai/services/fde) — FDE public local route

### Public routes that still redirect upstream

- [`/services/aip`](https://stage.querypie.ai/services/aip) still redirects to upstream `https://www.querypie.com/ja/solutions/aip`.
- [`/platform/ai/aihub`](https://stage.querypie.ai/platform/ai/aihub) still redirects to the upstream AIP page.

### Scope decisions still needed

- Key values: latest main has no Japan-site local public counterpart. Decide whether it must be included in the current `querypie.com/ja` replacement scope.

## Recommended migration order

### P0 — remaining public replacement blocker

1. Decide AIP legacy/service alias policy for `/services/aip` and `/platform/ai/aihub`.

### P1 — public scope / indexing follow-up

1. Decide whether `key-values` belongs to Japan-site replacement scope.
2. Follow up on sitemap/indexing policy. `/privacy-policy` and `/terms-of-service` are public local pages but are not static entries in latest `src/app/sitemap.ts`.

### P2 — optional scope

1. Only clean long-tail compatibility redirects when there is evidence of a wrong or broken target.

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
    P01[AIP aliases<br/>/services/aip<br/>/platform/ai/aihub]
  end

  subgraph P1[P1 / scope / indexing decision]
    P11[Key values]
    P12[Sitemap / indexing policy]
  end

  subgraph P2[P2 / optional]
    P21[Long-tail redirects]
  end
```

## Practical interpretation

If the question is “Can `corp-web-japan` already replace `querypie.com/ja` on latest `origin/main`?”, the answer is:

- Most public surfaces have already been replaced locally.
- ACP child pages and plans/pricing, which were previous blockers, have also been promoted to public local routes.
- For full replacement, `/services/aip` and `/platform/ai/aihub` upstream redirects and the `key-values` scope decision still remain.
- Sitemap inclusion for `/privacy-policy` and `/terms-of-service` is an indexing-policy follow-up rather than a migration blocker.

## Evidence files checked

- `README.md`
- `src/app/page.tsx`
- `src/app/sitemap.ts`
- `src/app/about-us/page.tsx`
- `src/app/certifications/page.tsx`
- `src/app/contact-us/page.tsx`
- `src/app/contact-us/submit/route.ts`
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
- `src/app/platform/security/*/route.ts`
- `src/app/blog/page.tsx`, `src/app/whitepapers/page.tsx`, `src/app/news/page.tsx`
- `src/app/resources/page.tsx`, `src/app/introduction-deck/page.tsx`, `src/app/glossary/page.tsx`, `src/app/manuals/page.tsx`
- `src/app/use-cases/page.tsx`, `src/app/demo/aip/page.tsx`, `src/app/demo/acp/page.tsx`, `src/app/events/page.tsx`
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
