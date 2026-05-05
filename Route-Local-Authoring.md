# Route-Local Authoring

## Suggested short name

- Recommended short name for this refactor class: `route-local authoring`
- More explicit long form: `static-page route-local authoring refactor`

Why this name works:
- `route-local` makes the ownership boundary explicit
- `authoring` explains that the main goal is moving copy and page composition into `src/app/**/page.tsx`
- it is short enough to reuse in issues, PR titles, review comments, and follow-up planning

## Scope of this page

This page audits which `src/app/**/page.tsx` routes in `corp-web-japan` are static-page candidates for the route-local authoring refactor pattern.

This audit is based on the latest product `origin/main` implementation, not on older planning docs alone.

Base URL: https://stage.querypie.ai/
Latest main SHA: `0e1ff00f0f3a7411a69d3c5a5c085a8a0c6ed5f2`
Reference site: https://www.querypie.com/ja

## Definition

In this repository, `route-local authoring` means:
- `src/app/**/page.tsx` owns the real user-facing marketing copy
- `src/app/**/page.tsx` shows the major section order directly
- `src/components/sections/**` owns UI structure, styling, and interaction details
- giant page-specific copy registries and giant page-specific wrapper/orchestrator layers should be reduced or removed over time

This matches the current convention described by:
- `docs/code-location-conventions.md`
- `.agents/skills/static-page-route-local-authoring-refactor/SKILL.md`

## Classification rule used in this audit

Included as static marketing candidates:
- top page
- solution landing pages
- mostly static preview/company/service pages under `/t/**`

Excluded from this refactor class:
- publication list/detail routes
- resource preview list routes
- contact/form feature pages
- redirect helpers and `notFound()` helpers
- internal/demo support routes

## Summary

### Primary refactor targets

- `/t/services/aip`
- `/t/services/acp`
- `/t/services/fde`

### Secondary cleanup targets

- `/t/about-us`
- `/t/certifications`
- `/solutions/ai-crew`

### Reference / already aligned enough for now

- `/`
- `/solutions/ai-crew`
- `/solutions/ai-dashi`

### Non-target routes for this refactor class

- `/blog`
- `/whitepapers`
- `/news`
- `/events`
- `/t/resources`
- `/t/manuals`
- `/t/introduction-deck`
- `/t/glossary`
- `/t/use-cases`
- `/t/demo/aip`
- `/t/demo/acp`
- `/t/events`
- `/contact-us`
- `/pricing/calculator`

## Static marketing candidate inventory

| Route | Current status | Refactor applicability | Why |
| --- | --- | --- | --- |
| [`/`](https://stage.querypie.ai/) | reference implementation | not a current target | `page.tsx` already owns the main page narrative and section order directly; this is the repo's current direction baseline |
| [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew) | aligned enough for now | secondary cleanup target | `page.tsx` now owns the section order and the visible marketing copy across the page; remaining work is small cleanup such as residual shared constants and optional primitive-level tightening, not a broad route-localization pass |
| [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | aligned enough for now | not a current target | latest main now keeps the route-owned section order and visible copy while the extracted `ai-dashi-*` section files mainly own structure and styling; any further work here would be narrow cleanup only |
| [`/t/about-us`](https://stage.querypie.ai/t/about-us) | route-local but data-heavy | secondary target | the route is already the main implementation surface, but large top-level data arrays still own a lot of authored content |
| [`/t/certifications`](https://stage.querypie.ai/t/certifications) | route-local but helper/data-heavy | secondary target | largely route-local already, but still uses large top-level card data and local helper components |
| [`/t/services/aip`](https://stage.querypie.ai/t/services/aip) | route-local but blob-shaped | secondary target | large top-level arrays still hold the real visible marketing copy |
| [`/t/services/acp`](https://stage.querypie.ai/t/services/acp) | route-local but blob-shaped | secondary target | large top-level arrays still hold the real visible marketing copy |
| [`/t/services/fde`](https://stage.querypie.ai/t/services/fde) | route-local but blob-shaped | secondary target | the route owns the page, but major section copy is still organized as top-level content arrays |

## Non-target route inventory

These `page.tsx` routes should not be treated as static-page route-local authoring work items.

| Route | Classification | Why excluded |
| --- | --- | --- |
| [`/blog`](https://stage.querypie.ai/blog) | publication list | thin/publication-backed route |
| [`/whitepapers`](https://stage.querypie.ai/whitepapers) | publication list | thin/publication-backed route |
| [`/news`](https://stage.querypie.ai/news) | publication list | list implementation, not static marketing page authoring |
| [`/events`](https://stage.querypie.ai/events) | launch-gated list | not a normal static marketing page |
| [`/t/resources`](https://stage.querypie.ai/t/resources) | resource preview list | list route, not static marketing page |
| [`/t/manuals`](https://stage.querypie.ai/t/manuals) | resource preview list | list route, not static marketing page |
| [`/t/introduction-deck`](https://stage.querypie.ai/t/introduction-deck) | resource preview list | list route, not static marketing page |
| [`/t/glossary`](https://stage.querypie.ai/t/glossary) | resource preview list | list route, not static marketing page |
| [`/t/use-cases`](https://stage.querypie.ai/t/use-cases) | preview list | list route, not static marketing page |
| [`/t/demo/aip`](https://stage.querypie.ai/t/demo/aip) | preview list | list route, not static marketing page |
| [`/t/demo/acp`](https://stage.querypie.ai/t/demo/acp) | preview list | list route, not static marketing page |
| [`/t/events`](https://stage.querypie.ai/t/events) | preview list | list route, not static marketing page |
| [`/contact-us`](https://stage.querypie.ai/contact-us) | feature/form page | route-local copy rules here are governed by a feature/page split, not this static marketing pattern |
| [`/pricing/calculator`](https://stage.querypie.ai/pricing/calculator) | helper/notFound page | intentionally excluded helper route |

## `/solutions/ai-crew` section map

`/solutions/ai-crew` is no longer the best example of a broad remaining route-local authoring target. On latest `origin/main`, it is better used as an aligned solution-page reference plus a small cleanup example.

Current section order in `src/app/solutions/ai-crew/page.tsx`:
1. Hero
2. Lost problem / whitepaper prompt
3. About
4. Why
5. Design elements
6. Process
7. Platform
8. Use cases
9. Results
10. Contact

### Section-level assessment

| Section | Current state | Notes |
| --- | --- | --- |
| Hero | mostly route-local | copy is visible in `page.tsx`; good pattern reference |
| Lost problem / whitepaper prompt | mostly route-local | copy is visible in `page.tsx`; good pattern reference |
| About | mostly route-local | section component is mainly structural |
| Why | mostly route-local | visible copy now lives in `page.tsx`; section file is primarily structural/presentational |
| Design elements | mostly route-local | route composition is readable and section primitives are reasonably separated |
| Process | mostly route-local | route owns the section narrative directly |
| Platform | mostly route-local | route owns the section narrative directly |
| Use cases | mostly route-local | route owns the visible use-case copy; section file mainly handles card composition and client-side video interaction |
| Results | mostly route-local | already much closer to the desired pattern |
| Contact | mostly route-local | route-owned composition is already clear |

### Remaining `ai-crew` refactor concerns

- `src/content/home.ts` still leaks into the route for metadata and related link constants
- some imported section helpers still expose fairly large primitive surfaces, so a future cleanup could further tighten the split between route-authored composition and section implementation details
- any follow-up here should be narrow cleanup only; the page no longer justifies a broad "apply route-local authoring" project

## Practical priority order

If this work is executed incrementally, the most practical order is:

1. `/t/services/aip`
2. `/t/services/acp`
3. `/t/services/fde`
4. `/t/about-us`
5. `/t/certifications`
6. `/solutions/ai-crew` (cleanup only, if still worth doing)
7. `/solutions/ai-dashi` (cleanup only, if still worth doing)

## Notes

- Latest main no longer supports treating `/solutions/ai-dashi` as a primary broad route-local authoring target. PRs #239 and #241 moved the page further into the repository's current route-authored composition pattern.
- Latest main also no longer supports treating `/solutions/ai-crew` as the primary broad route-local authoring target. That route has already absorbed the visible section narrative and section order into `page.tsx` through the merged AI Crew refactor sequence.
- The main remaining product-repo mismatch is that some convention docs on `main` still described `ai-dashi` and earlier `ai-crew` states too conservatively. This wiki page is intentionally updated to reflect the latest implementation reality rather than preserving those stale classifications.
- This page is intentionally focused on the static-page refactor class only. Publication/detail/list route conventions are documented elsewhere.
