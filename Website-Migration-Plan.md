# Website Migration Plan

## Purpose

This page is a migration dashboard for replacing the current `querypie.com/ja` website with `corp-web-japan`.

It is intentionally optimized for quick status reading:
- what is already local on `corp-web-japan`
- what is only partially migrated
- what still depends on `querypie.com/ja`
- what should be migrated next, in priority order

## Baseline

- Goal: replace the current Japan website at `https://www.querypie.com/ja` with `corp-web-japan`
- Baseline snapshot: latest `origin/main` on 2026-05-05
- Baseline SHA: `47399e816dd2a6a6de8badc26b831a0baa4f66ea`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

This page is based on repository implementation at that baseline SHA, not on older planning notes.

## Executive summary

As of 2026-05-05 latest `main`, the site is no longer a thin redirect shell.
A meaningful part of the public site is already owned locally, but full replacement is not ready yet because many top-level public entrypoints still redirect to `querypie.com/ja`.

Current readiness at a glance:

- Public local entrypoints already owned by `corp-web-japan`: 7
  - `/`
  - `/solutions/ai-crew`
  - `/solutions/ai-dashi`
  - `/blog`
  - `/whitepapers`
  - `/news`
  - `/contact-us`
- Public redirect-backed entrypoints still dependent on `querypie.com/ja`: 16
  - services: 3
  - demo list entrypoints: 3
  - resource entrypoints: 4
  - company entrypoints: 2
  - legal entrypoints: 4
- Preview/local-only migration entrypoints already available under `/t/*`: 13
- Local detail-route families already implemented: 7
  - `/blog/:id/:slug`
  - `/whitepapers/:id/:slug`
  - `/news/:id/:slug`
  - `/use-cases/:id/:slug`
  - `/demo/aip/:id/:slug`
  - `/demo/acp/:id/:slug`
  - `/events/:id/:slug`

Bottom line:
- Content migration momentum is strong.
- Public-entrypoint migration is still the main blocker.
- The fastest path to replacement is rolling preview-complete sections into public canonical routes, then removing redirect dependencies family by family.

## Dashboard

| Area | Public status on 2026-05-05 | Baseline evidence | Replacement readiness | Next action | Priority |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | `/` | ready | keep as baseline | Done |
| Solutions | local public pages | `/solutions/ai-crew`, `/solutions/ai-dashi` | ready | keep as baseline | Done |
| Contact | local public page + local submit flow | `/contact-us`, `/contact-us/submit` | ready | keep as baseline | Done |
| Blog | local public list + local detail family | 29 MDX records, 3 hidden, 2 redirect records | mostly ready | reduce redirect/shadow records if full local ownership is desired | P1 |
| Whitepapers | local public list + local detail family | 28 MDX records, 1 hidden redirect shadow, 15 gated | mostly ready | decide whether any remaining redirect shadow should stay | P1 |
| News | local public list, mixed local/external detail behavior | 14 MDX records, 12 redirect records | partial | migrate remaining external-style items only if local ownership is required | P1 |
| Use cases | public list still redirects, local detail family complete | 29 MDX records, `/demo/use-cases` still redirects | partial | roll local list to public canonical route | P0 |
| AIP demos | public list still redirects, local detail family started | 1 MDX record, `/demo/aip` still redirects | partial | expand content corpus and roll local list to public | P0 |
| ACP demos | public list still redirects, local detail family complete | 26 MDX records, `/demo/acp` still redirects | partial | roll local list to public canonical route | P0 |
| Events | local detail family exists, public list launch-gated | 22 MDX records, `/events` returns `notFound()` unless unblocked | partial | replace launch gate with real public list rollout | P0 |
| Services | public routes still redirect, preview pages exist | `/services/aip`, `/services/acp`, `/services/fde` redirect; `/t/services/*` exists | partial | promote preview pages to public routes | P0 |
| Company | public routes still redirect, preview pages exist | `/about-us`, `/certifications` redirect; `/t/about-us`, `/t/certifications` exists | partial | promote preview pages to public routes | P0 |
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
- [`/whitepapers`](https://stage.querypie.ai/whitepapers)
  - local public list
  - local detail family exists at `/whitepapers/:id/:slug`
  - 28 MDX records at baseline
- [`/news`](https://stage.querypie.ai/news)
  - local public list
  - local detail family exists at `/news/:id/:slug`
  - 14 MDX records at baseline
  - important caveat: most records still redirect externally by frontmatter `redirectUrl`

### Partially migrated, but still blocked at the public entrypoint layer

- Demo / showcase families
  - [`/demo/use-cases`](https://stage.querypie.ai/demo/use-cases)
    - still redirects to `querypie.com/ja`
    - local detail family already exists at `/use-cases/:id/:slug`
    - 29 local MDX records at baseline
  - [`/demo/aip`](https://stage.querypie.ai/demo/aip)
    - still redirects to `querypie.com/ja`
    - local detail family already exists at `/demo/aip/:id/:slug`
    - 1 local MDX record at baseline
  - [`/demo/acp`](https://stage.querypie.ai/demo/acp)
    - still redirects to `querypie.com/ja`
    - local detail family already exists at `/demo/acp/:id/:slug`
    - 26 local MDX records at baseline
- Events
  - [`/events`](https://stage.querypie.ai/events)
    - route exists, but current implementation is launch-gated
    - local detail family already exists at `/events/:id/:slug`
    - 22 local MDX records at baseline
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
    - preview/local equivalents already exist
    - baseline local corpus:
      - introduction deck: 2 MDX records
      - glossary: 1 MDX record
      - manuals: 1 MDX record

### Still mostly external dependency

- Legal / policy entrypoints
  - [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)
  - [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
  - [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)
  - [`/eula`](https://stage.querypie.ai/eula)
- These are still pure redirect routes on the baseline snapshot.
- They should be treated as explicit scope decisions, not as accidental omissions.

## Recommended migration order

### P0 — replacement blockers at the public entrypoint layer

These are the highest-priority items because the current public navigation still sends users to `querypie.com/ja`.
Until these are migrated, `corp-web-japan` cannot fully replace the current Japan site.

1. Services public rollout
   - promote `/t/services/aip` -> `/services/aip`
   - promote `/t/services/acp` -> `/services/acp`
   - promote `/t/services/fde` -> `/services/fde`
2. Company public rollout
   - promote `/t/about-us` -> `/about-us`
   - promote `/t/certifications` -> `/certifications`
3. Demo list public rollout
   - replace redirect-backed `/demo/use-cases`, `/demo/aip`, `/demo/acp` entrypoints with local list pages
   - keep already-migrated local detail families as the canonical targets
4. Events public rollout
   - remove the temporary launch gate on `/events`
   - ship the real local public list based on the existing event corpus
5. Resource public rollout
   - decide final public IA for `/resources`, `/introduction-deck`, `/glossary`, `/manuals`
   - replace redirect-backed entrypoints with local list/detail flows

### P1 — deepen local content ownership inside already-local families

These are important, but they do not block the basic public site shell as strongly as P0.

1. News detail ownership
   - current state: `/news` is local, but 12 of 14 records redirect externally
   - decide whether the replacement goal requires converting those records into fully local detail pages
2. Blog detail cleanup
   - current state: strong local ownership overall
   - reduce redirect/shadow cases only if full local archival ownership matters
3. Whitepaper cleanup
   - current state: strong local ownership overall
   - confirm whether the remaining redirect shadow record is intentional long-term

### P2 — optional or explicit-scope items

1. Legal page localization
2. Compatibility and long-tail redirect cleanup
3. Remaining polish on sitemap/indexing policy after the public migration is complete

## Suggested swim-lane view

```mermaid
flowchart LR
  subgraph Done[Done / strong local ownership]
    D1[Top page<br/>/]
    D2[Solutions<br/>/solutions/ai-crew<br/>/solutions/ai-dashi]
    D3[Contact<br/>/contact-us]
    D4[Publications<br/>/blog<br/>/whitepapers]
    D5[News shell<br/>/news]
  end

  subgraph P0[P0 / must migrate to replace querypie.com/ja]
    P01[Services public rollout<br/>/services/aip<br/>/services/acp<br/>/services/fde]
    P02[Company public rollout<br/>/about-us<br/>/certifications]
    P03[Demo list rollout<br/>/demo/use-cases<br/>/demo/aip<br/>/demo/acp]
    P04[Events public rollout<br/>/events]
    P05[Resource hub rollout<br/>/resources<br/>/introduction-deck<br/>/glossary<br/>/manuals]
  end

  subgraph P1[P1 / deepen local ownership]
    P11[News detail localization<br/>12 redirect records remain]
    P12[Blog cleanup<br/>2 redirect records remain]
    P13[Whitepaper cleanup<br/>1 redirect shadow remains]
  end

  subgraph P2[P2 / optional or scope decision]
    P21[Legal localization<br/>cookie-preference<br/>terms-of-service<br/>privacy-policy<br/>eula]
  end
```

## Practical interpretation

If the question is, "Can `corp-web-japan` already replace `querypie.com/ja` as of 2026-05-05?"

The answer is:
- not yet as a full replacement
- yes for several important public families already
- closest blockers are not missing detail content, but redirect-backed top-level public entrypoints

In other words:
- the content layer has progressed far
- the route rollout layer is the critical remaining work

## Related pages

- [Website-Migration-Plan](Website-Migration-Plan)
- [Website-Migration-Plan-ko](Website-Migration-Plan-ko)
- [Website-Migration-Plan-ja](Website-Migration-Plan-ja)
- [Sitemap](Sitemap)
- [Route-Local-Authoring](Route-Local-Authoring)
- [Blog](Blog)
- [WhitePapers](WhitePapers)
- [Events](Events)
