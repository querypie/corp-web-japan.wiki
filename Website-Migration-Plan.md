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
- Baseline snapshot: latest `origin/main` at 2026-05-07 13:13:01 KST
- Baseline SHA: `11d0548bfc1632938e17ef1b58f048ae5db75c97`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

This page is based on repository implementation at that baseline SHA, not on older planning notes.

## Executive summary

As of 2026-05-07 latest `main`, the site is no longer in a state where all demo lists are external redirects.
`/demo/use-cases`, `/demo/aip`, and `/demo/acp` are all now local public list pages, and they are included in `sitemap.ts`.
By contrast, the top-level services / company / resources / legal entrypoints are still redirect-backed.
`/events` has local implementation and corpus, but its public list is still query-gated.

Current readiness at a glance:

- Public local entrypoints already owned by `corp-web-japan`: 10
  - `/`
  - `/solutions/ai-crew`
  - `/solutions/ai-dashi`
  - `/blog`
  - `/whitepapers`
  - `/news`
  - `/contact-us`
  - `/demo/use-cases`
  - `/demo/aip`
  - `/demo/acp`
- Public redirect-backed entrypoints still dependent on `querypie.com/ja`: 13
  - services: 3
  - resource entrypoints: 4
  - company entrypoints: 2
  - legal entrypoints: 4
- Preview/local-only migration entrypoints already available under `/t/*`: 10
  - `/t/about-us`
  - `/t/certifications`
  - `/t/glossary`
  - `/t/introduction-deck`
  - `/t/manuals`
  - `/t/resources`
  - `/t/events`
  - `/t/services/aip`
  - `/t/services/acp`
  - `/t/services/fde`
- Local detail-route families already implemented: 7
  - `/blog/:id/:slug`
  - `/whitepapers/:id/:slug`
  - `/news/:id/:slug`
  - `/use-cases/:id/:slug`
  - `/demo/aip/:id/:slug`
  - `/demo/acp/:id/:slug`
  - `/events/:id/:slug`

Bottom line:
- The biggest status change is that the three demo list families have already moved into public local ownership.
- That means the main blocker is no longer demo lists; it is now services / company / resources / events list rollout.
- On the publications side, blog / whitepapers / news all have local public lists, and news is no longer primarily a redirect-record surface.
- The fastest path to replacement is promoting the already-prepared `/t/*` services / company / resource previews into public canonical routes and removing the `/events` launch gate.

## What changed since the previous baseline

- `/demo/use-cases`, `/demo/aip`, `/demo/acp`
  - These are no longer external redirect routes; they are local public pages.
  - All three are now included in `src/app/sitemap.ts`.
- Whitepapers corpus
  - MDX count changed from 28 -> 30.
  - The visible list is local, but 1 `redirectUrl`, 1 `hidden`, and 2 `gated` records still remain.
- News corpus
  - The count is still 14, but unlike the older document, latest `main` no longer has any `redirectUrl` records.
  - The accurate description is now local list + local detail family.
- Events corpus
  - MDX count changed from 22 -> 26.
  - Local detail routes and sitemap detail entries exist, but the `/events` list still returns `notFound()` without the `unblock` query.
- Resource preview corpus
  - The source-root model moved away from `src/content/documentation/*` and is now split across
    `src/content/introduction-deck`, `src/content/glossary`, and `src/content/manuals`.
  - The manuals corpus also grew from 1 -> 7.

## Dashboard

| Area | Public status on 2026-05-07 | Baseline evidence | Replacement readiness | Next action | Priority |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | `/` | ready | keep as baseline | Done |
| Solutions | local public pages | `/solutions/ai-crew`, `/solutions/ai-dashi` | ready | keep as baseline | Done |
| Contact | local public page + local submit flow | `/contact-us`, `/contact-us/submit` | ready | keep as baseline | Done |
| Blog | local public list + local detail family | 29 MDX records, 3 hidden, 3 redirect records | mostly ready | review whether redirect/shadow-style records should remain long-term | P1 |
| Whitepapers | local public list + local detail family | 30 MDX records, 1 hidden, 1 redirect record, 2 gated | mostly ready | narrow the long-term scope of remaining redirect/shadow and gating policy | P1 |
| News | local public list + local detail family | 14 MDX records, 0 redirect records on latest main | ready | keep as baseline | Done |
| Use cases | local public list + local detail family | 29 MDX records, `/demo/use-cases` is local public, detail is `/use-cases/:id/:slug` | mostly ready | decide only whether more corpus expansion is needed | P1 |
| AIP demos | local public list + local detail family | 1 MDX record, `/demo/aip` is local public | partial | route rollout is done; corpus expansion remains | P1 |
| ACP demos | local public list + local detail family | 26 MDX records, `/demo/acp` is local public | mostly ready | keep current shape, clean up redirect/shadow only if needed | P1 |
| Events | local detail family exists, public list is launch-gated | 26 MDX records, `/events` returns `notFound()` unless `unblock` is present | partial | remove launch gate and ship the real public list | P0 |
| Services | public routes still redirect, preview pages exist | `/services/aip`, `/services/acp`, `/services/fde` redirect; `/t/services/*` exists | partial | promote preview pages to public routes | P0 |
| Company | public routes still redirect, preview pages exist | `/about-us`, `/certifications` redirect; `/t/about-us`, `/t/certifications` exist | partial | promote preview pages to public routes | P0 |
| Resource hubs | public routes still redirect, preview/local content exists | `/resources`, `/introduction-deck`, `/glossary`, `/manuals` redirect; `/t/*` equivalents exist | partial | decide final public IA and roll out local lists/details | P0 |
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
- Resource hubs
  - [`/resources`](https://stage.querypie.ai/resources)
  - [`/introduction-deck`](https://stage.querypie.ai/introduction-deck)
  - [`/glossary`](https://stage.querypie.ai/glossary)
  - [`/manuals`](https://stage.querypie.ai/manuals)
    - all still redirect publicly
    - `/t/resources`, `/t/introduction-deck`, `/t/glossary`, `/t/manuals` local equivalents already exist
    - baseline local corpus:
      - introduction deck: 2 MDX records
      - glossary: 1 MDX record
      - manuals: 7 MDX records
    - source roots:
      - `src/content/introduction-deck/*`
      - `src/content/glossary/*`
      - `src/content/manuals/*`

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

Unlike the previous version of this document, demo list rollout is already done on latest `main`.
The remaining P0 work is now these four groups:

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
4. Resource public rollout
   - decide final public IA for `/resources`, `/introduction-deck`, `/glossary`, `/manuals`
   - replace redirect-backed entrypoints with local list/detail flows

### P1 — deepen local ownership inside already-local families

These no longer block the public shell directly, but they still matter for long-term completeness.

1. AIP demo corpus expansion
   - the public route is already local, but the corpus still has only 1 item
2. Blog cleanup
   - review whether 3 hidden and 3 redirect records should remain
3. Whitepaper cleanup
   - review the long-term scope of 1 hidden, 1 redirect record, and 2 gated items
4. ACP / use-case redirect-shadow cleanup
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
    D5[Demo lists<br/>/demo/use-cases<br/>/demo/aip<br/>/demo/acp]
  end

  subgraph P0[P0 / remaining public rollout blockers]
    P01[Services public rollout<br/>/services/aip<br/>/services/acp<br/>/services/fde]
    P02[Company public rollout<br/>/about-us<br/>/certifications]
    P03[Events public rollout<br/>/events launch gate removal]
    P04[Resource hub rollout<br/>/resources<br/>/introduction-deck<br/>/glossary<br/>/manuals]
  end

  subgraph P1[P1 / deepen local ownership]
    P11[AIP demo corpus expansion<br/>currently 1 local MDX]
    P12[Blog cleanup<br/>hidden 3 / redirect 3]
    P13[Whitepaper cleanup<br/>hidden 1 / redirect 1 / gated 2]
  end

  subgraph P2[P2 / optional or scope decision]
    P21[Legal localization<br/>cookie-preference<br/>terms-of-service<br/>privacy-policy<br/>eula]
  end
```

## Practical interpretation

If the question is, "Can `corp-web-japan` already replace `querypie.com/ja` as of 2026-05-07?"

The answer is:
- it is getting quite close for demos / publications / contact / top page / solutions
- it is still not ready as a full replacement
- the main blockers are no longer demo lists, but services / company / resource hubs / events list rollout

In other words:
- the content layer has advanced even further than the older document described
- the public route rollout layer has also taken a clear step forward in the demo area
- the core remaining work is promoting preview surfaces into public canonical routes

## Evidence files checked on latest main

- `README.md`
- `src/app/page.tsx`
- `src/app/solutions/ai-crew/page.tsx`
- `src/app/solutions/ai-dashi/page.tsx`
- `src/app/blog/page.tsx`
- `src/app/whitepapers/page.tsx`
- `src/app/news/page.tsx`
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
- `src/app/services/*/route.ts`
- `src/app/about-us/route.ts`
- `src/app/certifications/route.ts`
- `src/app/resources/route.ts`
- `src/app/introduction-deck/route.ts`
- `src/app/glossary/route.ts`
- `src/app/manuals/route.ts`
- `src/app/t/**/page.tsx`
- `src/app/sitemap.ts`
- `src/lib/publications/blog-publication-records.ts`
- `src/lib/publications/whitepaper-publication-records.ts`
- `src/lib/publications/news-publication-records.ts`
- `src/lib/publications/use-case-publication-records.ts`
- `src/lib/publications/aip-demo-publication-records.ts`
- `src/lib/publications/acp-demo-publication-records.ts`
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
