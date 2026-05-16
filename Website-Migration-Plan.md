# Website Migration Plan

## Purpose

This page is a migration dashboard for replacing the current `https://www.querypie.com/ja` website with `corp-web-japan`.

The classification is based on whether the existing public content/functionality on `querypie.com/ja` has actually been replaced by local public routes in `corp-web-japan`, not on content volume alone.

## Baseline

- Goal: replace the current Japan website at `https://www.querypie.com/ja` with `corp-web-japan`
- Baseline snapshot: latest `origin/main` checked at 2026-05-17 01:30:49 KST
- Baseline SHA: `ec651e16a2ea65978023bc415645ebedbc65a479`
- Baseline commit time: `2026-05-17 00:57:53 KST`
- Baseline commit title: `feat: publish ACP platform pages (#559)`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

This page is based on the actual route/content/sitemap implementation at the SHA above, not on older planning notes or stale README wording.

## Executive summary

Replacement readiness has advanced significantly on latest `main`.

- Company pages, legal/policy pages, and AIP/ACP/FDE platform-service pages have been promoted to public local routes.
- Resource, publication, demo, and event families already have local public list/detail flows.
- The remaining migration blockers are now much narrower:
  - Four ACP child pages have preview pages, but their public `/platform/security/*` routes still redirect upstream to `querypie.com/ja`.
  - `/services/aip` and `/platform/ai/aihub` still redirect to the upstream AIP page.
  - Pricing/plans and key-values still require public-scope decisions.

In short, most public surfaces are now local. The remaining work is concentrated around a few platform/security aliases and pricing/key-values scope decisions.

## Readiness at a glance

- Major public entrypoints already owned locally by `corp-web-japan`: 28
  - `/`
  - `/solutions/ai-crew`, `/solutions/ai-dashi`
  - `/blog`, `/whitepapers`, `/news`, `/resources`, `/events`
  - `/introduction-deck`, `/glossary`, `/manuals`
  - `/use-cases`, `/demo/aip`, `/demo/acp`
  - `/contact-us`
  - `/about-us`, `/certifications`
  - `/cookie-preference`, `/eula`, `/privacy-policy`, `/terms-of-service`
  - `/platforms/aip`, `/platforms/aip/integrations`, `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway`
  - `/platforms/acp`, `/platforms/acp/integrations`
  - `/services/fde`
- Public routes still redirecting upstream to `querypie.com/ja`: 6
  - `/services/aip`
  - `/platform/ai/aihub`
  - `/platform/security/database-access-controller`
  - `/platform/security/kubernetes-access-controller`
  - `/platform/security/system-access-controller`
  - `/platform/security/web-access-controller`
- Preview/local-only entrypoints still under `/t/*`: 7
  - `/t/platforms/acp/database-access-controller`
  - `/t/platforms/acp/kubernetes-access-controller`
  - `/t/platforms/acp/system-access-controller`
  - `/t/platforms/acp/web-access-controller`
  - `/t/plans`, `/t/plans/aip`, `/t/plans/acp`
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

- Company rollout is complete: `/about-us` and `/certifications` are public local `page.tsx` routes.
- Legal/policy rollout is complete: `/cookie-preference`, `/eula`, `/privacy-policy`, `/privacy-policy/:slug`, and `/terms-of-service` are public local routes.
- Platform/service rollout moved forward substantially:
  - `/platforms/aip`, `/platforms/aip/integrations`, `/platforms/aip/usage-based-llm`, and `/platforms/aip/mcp-gateway` are public local routes.
  - `/platforms/acp` and `/platforms/acp/integrations` are public local routes.
  - `/services/fde` is a public local route.
  - `/services/acp`, `/platform/ai/aip`, `/platform/ai/aip/fde-services`, `/platform/ai/aip/usage-based-llm`, and `/platform/ai/aip/mcp-gateway` redirect to local canonical routes.
- Remaining upstream redirect scope is smaller:
  - `/services/aip` and `/platform/ai/aihub` still redirect to the upstream AIP page.
  - Four ACP child public routes under `/platform/security/*` still redirect to upstream ACP solution pages.
- Remaining `/t/*` preview scope is smaller:
  - The remaining public-rollout candidates are four ACP child pages and three plans/pricing preview routes.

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
| AIP platform | local public pages, one upstream alias remains | [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations); `/services/aip` redirects upstream | mostly migrated | decide `/services/aip` alias policy | P0 / policy |
| ACP platform | landing/integrations local; child pages partial | [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations); `/platform/security/*` redirects upstream | partial | decide ACP child page public rollout | P0 |
| FDE service | local public page | [`/services/fde`](https://stage.querypie.ai/services/fde) | migrated | keep as-is | Done |
| Plans / pricing | preview only | [`/t/plans`](https://stage.querypie.ai/t/plans), [`/t/plans/aip`](https://stage.querypie.ai/t/plans/aip), [`/t/plans/acp`](https://stage.querypie.ai/t/plans/acp); `/pricing/calculator` is `notFound()` | scope decision needed | decide public pricing/plans route strategy | P1 |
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
- [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations), [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway) — core AIP platform public local routes
- [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations) — ACP landing/integrations public local routes
- [`/services/fde`](https://stage.querypie.ai/services/fde) — FDE public local route

### Public routes that still redirect upstream

- [`/services/aip`](https://stage.querypie.ai/services/aip) still redirects to upstream `https://www.querypie.com/ja/solutions/aip`.
- [`/platform/ai/aihub`](https://stage.querypie.ai/platform/ai/aihub) still redirects to the upstream AIP page.
- ACP child pages still redirect upstream:
  - [`/platform/security/database-access-controller`](https://stage.querypie.ai/platform/security/database-access-controller)
  - [`/platform/security/kubernetes-access-controller`](https://stage.querypie.ai/platform/security/kubernetes-access-controller)
  - [`/platform/security/system-access-controller`](https://stage.querypie.ai/platform/security/system-access-controller)
  - [`/platform/security/web-access-controller`](https://stage.querypie.ai/platform/security/web-access-controller)

### Scope decisions still needed

- Plans / pricing: `/t/plans`, `/t/plans/aip`, and `/t/plans/acp` exist as preview routes. `/pricing/calculator` is only a `notFound()` helper page.
- Key values: latest main has no Japan-site local public counterpart.

## Recommended migration order

### P0 — remaining public replacement blockers

1. Decide ACP child page public rollout.
2. Decide AIP legacy/service alias policy for `/services/aip` and `/platform/ai/aihub`.

### P1 — public scope decisions

1. Decide public route strategy for plans/pricing.
2. Follow up on sitemap/indexing policy. `/privacy-policy` and `/terms-of-service` are public local pages but are not static entries in latest `src/app/sitemap.ts`.

### P2 — optional scope

1. Decide whether `key-values` belongs to Japan-site replacement scope.
2. Only clean long-tail compatibility redirects when there is evidence of a wrong or broken target.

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
    D8[AIP / ACP main + integrations]
    D9[FDE]
  end

  subgraph P0[P0 / remaining public replacement blockers]
    P01[ACP child pages<br/>/platform/security/*]
    P02[AIP aliases<br/>/services/aip<br/>/platform/ai/aihub]
  end

  subgraph P1[P1 / scope decision]
    P11[Plans / pricing<br/>/t/plans/*]
    P12[Sitemap / indexing policy]
  end

  subgraph P2[P2 / optional]
    P21[Key values]
    P22[Long-tail redirects]
  end
```

## Practical interpretation

If the question is “Can `corp-web-japan` already replace `querypie.com/ja` on latest `origin/main`?”, the answer is:

- Most public surfaces have already been replaced locally.
- A few upstream redirects and scope decisions still remain before full replacement.
- The most important blockers are ACP child page public rollout and AIP legacy/service alias policy.
- Pricing/plans and key-values are public-scope decisions rather than clear migration blockers.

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
- `src/app/platforms/aip/page.tsx`
- `src/app/platforms/aip/integrations/page.tsx`
- `src/app/platforms/aip/usage-based-llm/page.tsx`
- `src/app/platforms/aip/mcp-gateway/page.tsx`
- `src/app/platforms/acp/page.tsx`
- `src/app/platforms/acp/integrations/page.tsx`
- `src/app/services/aip/route.ts`
- `src/app/services/acp/route.ts`
- `src/app/services/fde/page.tsx`
- `src/app/platform/ai/aihub/route.ts`
- `src/app/platform/security/*/route.ts`
- `src/app/t/platforms/acp/*/page.tsx`
- `src/app/t/plans/page.tsx`
- `src/app/t/plans/aip/page.tsx`
- `src/app/t/plans/acp/page.tsx`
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
