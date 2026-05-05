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
Latest main SHA: `3dea622977a18ba0e075e6411ece82ae8e155531`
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

### Primary refactor target

- `/solutions/ai-crew`

### Secondary cleanup targets

- `/solutions/ai-dashi`
- `/t/services/aip`
- `/t/services/acp`
- `/t/services/fde`
- `/t/about-us`
- `/t/certifications`

### Reference / already aligned enough for now

- `/`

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
| [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew) | partially localized, still inconsistent | primary target | still depends on page-specific section layers and `src/content/home.ts` coupling; a few section files still retain user-facing copy |
| [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | mostly route-local already | secondary target | direction is mostly correct, but some section content still lives outside the route and several large authored blocks remain more implementation-shaped than ideal |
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

`/solutions/ai-crew` is still the best single route to use when discussing the next route-local authoring refactor target in this repository.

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
| Why | still needs cleanup | section file still retains user-facing copy; not yet cleanly reduced to UI-only structure |
| Design elements | mostly route-local | route composition is readable and section primitives are reasonably separated |
| Process | mostly route-local | route owns the section narrative directly |
| Platform | mostly route-local | route owns the section narrative directly |
| Use cases | still needs cleanup | section file still retains user-facing labels / copy behavior; should be normalized toward route-owned copy |
| Results | mostly route-local | already much closer to the desired pattern |
| Contact | mostly route-local | route-owned composition is already clear |

### Remaining `ai-crew` refactor concerns

- `src/content/home.ts` still leaks into the route for metadata and related link constants
- `ai-crew` is no longer as old-shaped as the original convention doc suggests, but it still has enough residual coupling to remain the best primary target
- the next cleanup should focus on the sections that still keep user-facing copy outside the route, rather than rewriting already-good sections unnecessarily

## Practical priority order

If this work is executed incrementally, the most practical order is:

1. `/solutions/ai-crew`
2. `/solutions/ai-dashi`
3. `/t/services/aip`
4. `/t/services/acp`
5. `/t/services/fde`
6. `/t/about-us`
7. `/t/certifications`

## Notes

- The latest `origin/main` commit at the time of this audit only changed internal MDX demo and resource-list UI files, not the static marketing candidate routes themselves.
- That means the route-local authoring assessment above remains aligned with the latest main branch even though the local product checkout used for command execution was one commit behind before the audit cross-check.
- This page is intentionally focused on the static-page refactor class only. Publication/detail/list route conventions are documented elsewhere.
