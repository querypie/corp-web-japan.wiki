# Website Migration Plan

## Purpose

This page is a migration dashboard for replacing the current `https://www.querypie.com/ja` website with `corp-web-japan`.

It is intentionally optimized for quick status reading:
- what `corp-web-japan` already owns as local public surface
- what is local at the public-entrypoint level but still transitional in corpus or launch policy
- what still depends on `querypie.com/ja`
- where the next priority should go based on latest `origin/main`

## Baseline

- Goal: replace the current Japan website at `https://www.querypie.com/ja` with `corp-web-japan`
- Baseline snapshot: latest `origin/main` at 2026-05-07 16:35:20 KST
- Baseline SHA: `84725af81416957d014427cc2b13a619da1c22ae`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

This page is based on repository implementation at that baseline SHA, not on older planning notes.

## Executive summary

As of 2026-05-07 16:35 KST on latest `main`, the site is no longer in a state where the resource families are mostly preview or redirect backed.
`/resources`, `/introduction-deck`, `/glossary`, and `/manuals` have all been promoted to public canonical pages, and their detail routes are now exposed on public canonical paths as well.
By contrast, the top-level services / company / legal entrypoints are still redirect-backed, and `/events` still has local implementation plus corpus while its public list remains query-gated.

Current readiness at a glance:

- Public local entrypoints already owned by `corp-web-japan`: 14
  - `/`
  - `/solutions/ai-crew`
  - `/solutions/ai-dashi`
  - `/blog`
  - `/whitepapers`
  - `/news`
  - `/resources`
  - `/introduction-deck`
  - `/glossary`
  - `/manuals`
  - `/contact-us`
  - `/demo/use-cases`
  - `/demo/aip`
  - `/demo/acp`
- Public redirect-backed entrypoints still dependent on `querypie.com/ja`: 9
  - services: 3
  - company entrypoints: 2
  - legal entrypoints: 4
- Preview/local-only migration entrypoints still remaining under `/t/*`: 6
  - `/t/about-us`
  - `/t/certifications`
  - `/t/events`
  - `/t/services/aip`
  - `/t/services/acp`
  - `/t/services/fde`
- Local/public detail-route families already implemented: 10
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

Bottom line:
- The resource-hub rollout that was still a major blocker in the earlier version of this document has already been substantially resolved on latest `main`.
- The main remaining blockers are now services / company / events list rollout.
- On the publications side, blog / whitepapers / news all have local public lists, and the four resource families are now also on public canonical routes.
- The fastest path to full replacement is promoting the remaining `/t/*` company and services previews into public canonical routes and removing the `/events` launch gate.

## What changed since the previous baseline

- Resource public rollout
  - `/resources`, `/introduction-deck`, `/glossary`, and `/manuals` are now public canonical pages.
  - Their detail routes have also been promoted to public canonical paths at `/introduction-deck/:id/:slug`, `/glossary/:id/:slug`, and `/manuals/:id/:slug`.
  - `src/app/sitemap.ts` now includes both the resource list and resource detail routes.
- Preview-only resource routes were removed
  - `/t/resources`, `/t/introduction-deck`, `/t/glossary`, and `/t/manuals` no longer exist on latest `main`.
  - The remaining preview-only `/t/*` surface is now centered on company / services / events.
- Events status is still unchanged
  - The MDX corpus is 26 items, and the local detail family plus sitemap detail entries exist.
  - But the `/events` list still returns `notFound()` without the `unblock` query.
- Content file naming normalization
  - Blog / news / whitepapers / use-cases / demos / events MDX filenames have been normalized from numeric-only names to `id-slug` style names.
  - This is primarily a content-storage cleanup, not a change in ownership scope.

## Dashboard

| Area | Public status on 2026-05-07 16:35 KST | Baseline evidence | Replacement readiness | Next action | Priority |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | `/` | ready | keep as baseline | Done |
| Solutions | local public pages | `/solutions/ai-crew`, `/solutions/ai-dashi` | ready | keep as baseline | Done |
| Contact | local public page + local submit flow | `/contact-us`, `/contact-us/submit` | ready | keep as baseline | Done |
| Blog | local public list + local detail family | 29 MDX records, 3 hidden, 3 redirect records | mostly ready | review whether redirect/shadow-style records should remain long-term | P1 |
| Whitepapers | local public list + local detail family | 30 MDX records, 1 hidden, 1 redirect record, 2 gated | mostly ready | narrow the long-term scope of remaining redirect/shadow and gating policy | P1 |
| News | local public list + local detail family | 14 MDX records, 0 redirect records on latest main | ready | keep as baseline | Done |
| Resources hub | local public list | `/resources` is local public | mostly ready | only refine IA / card policy details if needed | P1 |
| Introduction deck | local public list + local detail family | 2 MDX records, `/introduction-deck` is public canonical | mostly ready | keep as baseline | Done |
| Glossary | local public list + local detail family | 1 MDX record, `/glossary` is public canonical | mostly ready | keep as baseline | Done |
| Manuals | local public list + local detail family | 7 MDX records, `/manuals` is public canonical | mostly ready | refine corpus quality / card policy details if needed | P1 |
| Use cases | local public list + local detail family | 29 MDX records, `/demo/use-cases` is local public, detail is `/use-cases/:id/:slug` | mostly ready | decide only whether more corpus expansion is needed | P1 |
| AIP demos | local public list + local detail family | 1 MDX record, `/demo/aip` is local public | partial | route rollout is done; corpus expansion remains | P1 |
| ACP demos | local public list + local detail family | 26 MDX records, `/demo/acp` is local public | mostly ready | keep current shape, clean up redirect/shadow only if needed | P1 |
| Events | local detail family exists, public list is launch-gated | 26 MDX records, `/events` returns `notFound()` unless `unblock` is present | partial | remove the launch gate and ship the real public list | P0 |
| Services | public routes still redirect, preview pages exist | `/services/aip`, `/services/acp`, `/services/fde` redirect; `/t/services/*` exists | partial | promote preview pages to public routes | P0 |
| Company | public routes still redirect, preview pages exist | `/about-us`, `/certifications` redirect; `/t/about-us`, `/t/certifications` exist | partial | promote preview pages to public routes | P0 |
| Legal | redirect-only | `/cookie-preference`, `/terms-of-service`, `/privacy-policy`, `/eula` | not started locally | decide whether replacement scope includes local legal pages | P2 |

## Family-by-family detail

### Done or mostly done

- [`/`](https://stage.querypie.ai/)
  - local public top page
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
  - local public page
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)
  - local public page
- [`/contact-us`](https://stage.querypie.ai/contact-us)
  - local public page
  - local submit flow already exists
- [`/blog`](https://stage.querypie.ai/blog)
  - local public list
  - local detail family exists at `/blog/:id/:slug`
  - 29 MDX records at baseline
  - 3 hidden and 3 redirect records remain
- [`/whitepapers`](https://stage.querypie.ai/whitepapers)
  - local public list
  - local detail family exists at `/whitepapers/:id/:slug`
  - 30 MDX records at baseline
  - 1 hidden, 1 redirect record, and 2 gated records remain
- [`/news`](https://stage.querypie.ai/news)
  - local public list
  - local detail family exists at `/news/:id/:slug`
  - 14 MDX records at baseline
  - latest `main` has no redirect records here
- [`/resources`](https://stage.querypie.ai/resources)
  - local public list
  - the resources hub has been promoted to a public canonical route
- [`/introduction-deck`](https://stage.querypie.ai/introduction-deck)
  - local public list
  - local detail family exists at `/introduction-deck/:id/:slug`
  - 2 local MDX records at baseline
- [`/glossary`](https://stage.querypie.ai/glossary)
  - local public list
  - local detail family exists at `/glossary/:id/:slug`
  - 1 local MDX record at baseline
- [`/manuals`](https://stage.querypie.ai/manuals)
  - local public list
  - local detail family exists at `/manuals/:id/:slug`
  - 7 local MDX records at baseline
- [`/demo/use-cases`](https://stage.querypie.ai/demo/use-cases)
  - local public list
  - local detail family exists at `/use-cases/:id/:slug`
  - 29 local MDX records at baseline
- [`/demo/aip`](https://stage.querypie.ai/demo/aip)
  - local public list
  - local detail family exists at `/demo/aip/:id/:slug`
  - 1 local MDX record at baseline
- [`/demo/acp`](https://stage.querypie.ai/demo/acp)
  - local public list
  - local detail family exists at `/demo/acp/:id/:slug`
  - 26 local MDX records at baseline

### Partially migrated, but still incomplete for public replacement

- Events
  - [`/events`](https://stage.querypie.ai/events)
    - the route exists, but the current implementation is launch-gated
    - without `searchParams.unblock`, it returns `notFound()`
    - local detail family exists at `/events/:id/:slug`
    - 26 local MDX records at baseline
    - `sitemap.ts` includes detail routes only; the list route is still excluded
- Services
  - [`/services/aip`](https://stage.querypie.ai/services/aip)
  - [`/services/acp`](https://stage.querypie.ai/services/acp)
  - [`/services/fde`](https://stage.querypie.ai/services/fde)
    - all still redirect publicly
    - local preview pages already exist under `/t/services/*`
- Company
  - [`/about-us`](https://stage.querypie.ai/about-us)
  - [`/certifications`](https://stage.querypie.ai/certifications)
    - both still redirect publicly
    - local preview pages already exist under `/t/about-us` and `/t/certifications`

### Still mostly external dependency

- Legal / policy entrypoints
  - [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)
  - [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
  - [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)
  - [`/eula`](https://stage.querypie.ai/eula)
- These are still pure redirect routes on the baseline snapshot.
- They should be treated as explicit scope decisions about whether replacement requires real local pages, not as accidental omissions.

## Recommended migration order

### P0 — remaining blockers at the public entrypoint layer

Unlike the earlier version of this document, not only demo list rollout but also resource public rollout is already substantially complete on latest `main`.
The remaining P0 work is now these three groups:

1. Services public rollout
   - promote `/t/services/aip` -> `/services/aip`
   - promote `/t/services/acp` -> `/services/acp`
   - promote `/t/services/fde` -> `/services/fde`
2. Company public rollout
   - promote `/t/about-us` -> `/about-us`
   - promote `/t/certifications` -> `/certifications`
3. Events public rollout
   - remove the temporary launch gate on `/events`
   - ship the real local public list based on the existing 26-item event corpus

### P1 — deepen local ownership inside already-local families

These no longer block the public shell directly, but they still matter for long-term completeness.

1. AIP demo corpus expansion
   - the public route is already local, but the corpus still has only 1 item
2. Blog cleanup
   - review whether 3 hidden and 3 redirect records should remain
3. Whitepaper cleanup
   - review the long-term scope of 1 hidden, 1 redirect record, and 2 gated items
4. Resource / publication card policy cleanup
   - now that resources / manuals / introduction deck / glossary are public, card policy and related linking consistency can be reviewed together
5. ACP / use-case redirect-shadow cleanup
   - the current route structure is already close to public-ready, but record cleanup may still be desirable

### P2 — optional or explicit-scope items

1. Legal page localization
2. Compatibility and long-tail redirect cleanup
3. Remaining sitemap/indexing polish after the public migration is complete

## Suggested swim-lane view

```mermaid
flowchart LR
  subgraph Done[Done / strong local ownership]
    D1[Top page<br/>/]
    D2[Solutions<br/>/solutions/ai-crew<br/>/solutions/ai-dashi]
    D3[Contact<br/>/contact-us]
    D4[Publications<br/>/blog<br/>/whitepapers<br/>/news]
    D5[Resources<br/>/resources<br/>/introduction-deck<br/>/glossary<br/>/manuals]
    D6[Demo lists<br/>/demo/use-cases<br/>/demo/aip<br/>/demo/acp]
  end

  subgraph P0[P0 / remaining public rollout blockers]
    P01[Services public rollout<br/>/services/aip<br/>/services/acp<br/>/services/fde]
    P02[Company public rollout<br/>/about-us<br/>/certifications]
    P03[Events public rollout<br/>/events launch gate removal]
  end

  subgraph P1[P1 / deepen local ownership]
    P11[AIP demo corpus expansion<br/>currently 1 local MDX]
    P12[Blog cleanup<br/>hidden 3 / redirect 3]
    P13[Whitepaper cleanup<br/>hidden 1 / redirect 1 / gated 2]
    P14[Resource / publication policy cleanup]
  end

  subgraph P2[P2 / optional or scope decision]
    P21[Legal localization<br/>cookie-preference<br/>terms-of-service<br/>privacy-policy<br/>eula]
  end
```

## Practical interpretation

If the question is, "Can `corp-web-japan` already replace `querypie.com/ja` as of 2026-05-07 16:35 KST?"

The answer is:
- it is now even closer than before across demos / publications / resources / contact / top page / solutions
- it is still not ready as a full replacement
- the main blockers are now services / company / events list rollout

In other words:
- the content layer has continued to advance
- the public route rollout layer has taken another clear step forward in the resource area
- the core remaining work is promoting company / services previews into public canonical routes and opening the real events list

## Evidence files checked on latest main

- `README.md`
- `src/app/page.tsx`
- `src/app/solutions/ai-crew/page.tsx`
- `src/app/solutions/ai-dashi/page.tsx`
- `src/app/blog/page.tsx`
- `src/app/whitepapers/page.tsx`
- `src/app/news/page.tsx`
- `src/app/resources/page.tsx`
- `src/app/introduction-deck/page.tsx`
- `src/app/glossary/page.tsx`
- `src/app/manuals/page.tsx`
- `src/app/contact-us/page.tsx`
- `src/app/contact-us/submit/route.ts`
- `src/app/demo/use-cases/page.tsx`
- `src/app/demo/aip/page.tsx`
- `src/app/demo/acp/page.tsx`
- `src/app/use-cases/[id]/page.tsx`
- `src/app/use-cases/[id]/[slug]/page.tsx`
- `src/app/demo/aip/[id]/page.tsx`
- `src/app/demo/aip/[id]/[slug]/page.tsx`
- `src/app/demo/acp/[id]/page.tsx`
- `src/app/demo/acp/[id]/[slug]/page.tsx`
- `src/app/events/page.tsx`
- `src/app/events/[id]/page.tsx`
- `src/app/events/[id]/[slug]/page.tsx`
- `src/app/resources/discover/white-paper/route.ts`
- `src/app/resources/discover/whitepapers/route.ts`
- `src/app/services/*/route.ts`
- `src/app/about-us/route.ts`
- `src/app/certifications/route.ts`
- `src/app/sitemap.ts`
- `src/lib/publications/blog-publication-records.ts`
- `src/lib/publications/whitepaper-publication-records.ts`
- `src/lib/publications/news-publication-records.ts`
- `src/lib/publications/use-case-publication-records.ts`
- `src/lib/publications/aip-demo-publication-records.ts`
- `src/lib/publications/acp-demo-publication-records.ts`
- `src/lib/publications/event-publication-records.ts`
- `src/lib/resources/introduction-deck-publications.ts`
- `src/lib/resources/glossary-publications.ts`
- `src/lib/resources/manual-publications.ts`
- `src/lib/resources/resource-preview-items.ts`
- `src/content/blog/*.mdx`
- `src/content/whitepapers/*.mdx`
- `src/content/news/*.mdx`
- `src/content/use-cases/*.mdx`
- `src/content/demo/aip/*.mdx`
- `src/content/demo/acp/*.mdx`
- `src/content/events/*.mdx`
- `src/content/introduction-deck/*.mdx`
- `src/content/glossary/*.mdx`
- `src/content/manuals/*.mdx`

## Related pages

- [Website-Migration-Plan](Website-Migration-Plan)
- [Website-Migration-Plan-ko](Website-Migration-Plan-ko)
- [Website-Migration-Plan-ja](Website-Migration-Plan-ja)
- [Sitemap](Sitemap)
- [Route-Local-Authoring](Route-Local-Authoring)
- [Blog](Blog)
- [WhitePapers](WhitePapers)
- [Events](Events)
