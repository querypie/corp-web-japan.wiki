# Website Migration Plan

## Purpose

This page is a migration dashboard for replacing the current `https://www.querypie.com/ja` website with `corp-web-japan`.

It is intentionally optimized for quick status reading:
- what `corp-web-japan` already owns as local public surface
- what has a public surface but still does not fully replace the existing site
- what still depends on `querypie.com/ja`
- where the next priority should go based on latest `origin/main`

## Baseline

- Goal: replace the current Japan website at `https://www.querypie.com/ja` with `corp-web-japan`
- Baseline snapshot: latest `origin/main` at 2026-05-08 01:05:49 KST
- Baseline SHA: `0d098245cc273e873bd9015e2ad150c7e14162b9`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

This page is based on repository implementation at that baseline SHA, not on older planning notes.

## Executive summary

As of 2026-05-07 22:41 KST on latest `main`, the site is no longer in a state where the resource families are mostly preview- or redirect-backed.
`/resources`, `/introduction-deck`, `/glossary`, and `/manuals` have all been promoted to public canonical pages, and their detail routes are now exposed on public canonical paths as well.
In addition, the `/events` list has also been promoted to a canonical public route on latest main. By contrast, the top-level services / company / legal entrypoints are still redirect-backed. The local news detail pages have also been promoted into the sitemap/indexable surface.

Current readiness at a glance:

- Public local entrypoints already owned by `corp-web-japan`: 15
  - `/`
  - `/solutions/ai-crew`
  - `/solutions/ai-dashi`
  - `/blog`
  - `/whitepapers`
  - `/news`
  - `/resources`
  - `/events`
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
- Preview/local-only migration entrypoints still remaining under `/t/*`: 5
  - `/t/about-us`
  - `/t/certifications`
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
- The resource-hub rollout that used to be a major blocker in the earlier version of this document has already been substantially resolved on latest `main`.
- The main remaining blockers are now services / company rollout.
- On the publications side, blog / whitepapers / news all have local public lists, and the four resource families are also now on public canonical routes.
- The fastest path to full replacement is promoting the remaining `/t/*` company and services previews into public canonical routes.

## What changed since the previous baseline

- Resource public rollout
  - `/resources`, `/introduction-deck`, `/glossary`, and `/manuals` are now public canonical pages.
  - Their detail routes have also been promoted to public canonical paths at `/introduction-deck/:id/:slug`, `/glossary/:id/:slug`, and `/manuals/:id/:slug`.
  - `src/app/sitemap.ts` now includes both the resource list and resource detail routes.
- News detail indexing rollout
  - Local news detail routes that are not redirect targets are now included in the sitemap.
  - `src/app/news/[id]/[slug]/page.tsx` metadata also changed to `robots.index = true` and `robots.follow = true`.
- Events public rollout
  - The `/events` list has been promoted to a canonical public route.
  - `src/app/events/page.tsx` no longer uses the `unblock` gate and now serves a public list with upcoming / past event sections.
  - The preview-only `/t/events` route was removed on latest main.
- Preview-only resource routes were reduced
  - `/t/resources`, `/t/introduction-deck`, `/t/glossary`, and `/t/manuals` no longer exist on latest main.
  - The remaining preview-only `/t/*` surface is now centered on company / services.
- Content file naming normalization
  - Blog / news / whitepapers / use-cases / demos / events MDX filenames have been normalized from numeric-only names to `id-slug` style names.
  - This is primarily a content-storage cleanup, not a change in ownership scope.

## Dashboard

| Area | Public status on 2026-05-07 22:41 KST | Baseline evidence | Replacement readiness | Next action | Priority |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | `/` | ready | keep current state | Done |
| Solutions | local public pages | `/solutions/ai-crew`, `/solutions/ai-dashi` | ready | keep current state | Done |
| Contact | local public page + local submit flow | `/contact-us`, `/contact-us/submit` | ready | keep current state | Done |
| Blog | local public list + local detail family | 29 MDX records, including hidden/redirect policy | migrated | keep current state | Done |
| Whitepapers | local public list + local detail family | 30 MDX records, including hidden/redirect/gated policy | migrated | keep current state | Done |
| News | local public list + local detail family | 14 MDX records, 0 redirect records on latest main, local detail sitemap included | migrated | keep current state | Done |
| Resources hub | local public list | `/resources` is local public | migrated | keep current state | Done |
| Introduction deck | local public list + local detail family | 2 MDX records, `/introduction-deck` is public canonical | migrated | keep current state | Done |
| Glossary | local public list + local detail family | 1 MDX record, `/glossary` is public canonical | migrated | keep current state | Done |
| Manuals | local public list + local detail family | 7 MDX records, `/manuals` is public canonical | migrated | keep current state | Done |
| Use cases | local public list + local detail family | 29 MDX records, `/demo/use-cases` is local public, detail is `/use-cases/:id/:slug` | migrated | keep current state | Done |
| AIP demos | local public list + local detail family | `/demo/aip` is local public, detail is `/demo/aip/:id/:slug` | migrated | keep current state | Done |
| ACP demos | local public list + local detail family | 26 MDX records, `/demo/acp` is local public | migrated | keep current state | Done |
| Events | local public list + local detail family | 26 MDX records, `/events` is public canonical | migrated | keep current state | Done |
| Services | public routes still redirect, preview pages exist | `/services/aip`, `/services/acp`, `/services/fde` redirect; `/t/services/*` exists | not yet migrated | promote preview pages to public routes | P0 |
| Company | public routes still redirect, preview pages exist | `/about-us`, `/certifications` redirect; `/t/about-us`, `/t/certifications` exist | not yet migrated | promote preview pages to public routes | P0 |
| Legal | redirect-only | `/cookie-preference`, `/terms-of-service`, `/privacy-policy`, `/eula` | scope decision needed | decide whether replacement scope includes local legal pages | P2 |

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
  - latest main has no redirect records here
  - non-redirect local detail routes are now included in the sitemap on latest main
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
- [`/events`](https://stage.querypie.ai/events)
  - local public list
  - local detail family exists at `/events/:id/:slug`
  - 26 local MDX records at baseline
  - it has been promoted to a canonical public route and now provides upcoming / past event sections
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

### P0 — remaining public migration blockers

Unlike the earlier version of this document, demo list rollout, resource public rollout, and events public rollout have already been substantially completed on latest main.
The areas where `corp-web-japan` still does not fully replace the existing `querypie.com/ja` public surface are now the following two groups.

1. Services public rollout
   - `/t/services/aip` -> `/services/aip`
   - `/t/services/acp` -> `/services/acp`
   - `/t/services/fde` -> `/services/fde`
2. Company public rollout
   - `/t/about-us` -> `/about-us`
   - `/t/certifications` -> `/certifications`

### P2 — optional or explicit-scope items

1. Legal page localization
   - decide whether `/cookie-preference`, `/terms-of-service`, `/privacy-policy`, and `/eula` must also be replaced with local pages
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

  subgraph P0[P0 / remaining public migration blockers]
    P01[Services public rollout<br/>/services/aip<br/>/services/acp<br/>/services/fde]
    P02[Company public rollout<br/>/about-us<br/>/certifications]
  end

  subgraph P2[P2 / optional or scope decision]
    P21[Legal localization<br/>cookie-preference<br/>terms-of-service<br/>privacy-policy<br/>eula]
  end
```

## Practical interpretation

If the question is, "Can `corp-web-japan` already replace `querypie.com/ja` as of 2026-05-07 22:41 KST?"

The answer is:
- it is now even closer than before across demos / publications / resources / events / contact / top page / solutions
- it is still not ready as a full replacement
- the main blocker is now services / company rollout

In other words:
- the content layer has continued to advance
- the public route rollout layer has also moved forward further in both the resource area and the events-list area
- the core remaining work is promoting company / services previews into public canonical routes

## Evidence files checked on latest main

- `README.md`
- `src/app/page.tsx`
- `src/app/solutions/ai-crew/page.tsx`
- `src/app/solutions/ai-dashi/page.tsx`
- `src/app/blog/page.tsx`
- `src/app/whitepapers/page.tsx`
- `src/app/news/page.tsx`
- `src/app/news/[id]/[slug]/page.tsx`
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
