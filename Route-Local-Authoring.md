# Route-Local Authoring

## Purpose

This page restates what `route-local authoring` means in `corp-web-japan` from the latest `origin/main` implementation, and separately tracks only the remaining **non-MDX public page authoring / rollout** scope in the Japan-site migration.

The core question is:

- Which non-MDX pages in `corp-web-japan` still need to be finished as public local pages?

This page is not a full-site migration dashboard. Content families that are already managed by the separate publication / MDX system are intentionally excluded.

## Baseline snapshot

- Target repository: `querypie/corp-web-japan`
- Latest `origin/main`: `558a679ab8e22be5e07d6ee8d75e3b975e1a4235`
- Commit time: `2026-05-18 01:07:44 +0900`
- Commit title: `fix: route legacy content redirects to local pages (#573)`
- Verification base URL: [https://stage.querypie.ai/](https://stage.querypie.ai/)
- Reference site: [https://www.querypie.com/ja](https://www.querypie.com/ja)

This classification is based on the latest `origin/main` tree, not on stale wiki wording or old PR state.

## What route-local authoring means in this document

In this repository, `route-local authoring` means:

- `src/app/**/page.tsx` directly owns the real user-facing copy and page composition.
- The major section order is directly visible in the route file.
- Reviewers can understand the page's core message and flow by opening the route file first.
- `src/components/sections/**` owns UI structure, styling, interaction, and reusable presentation primitives.
- Giant content registries, data blobs, and wrapper/orchestrator layers that hide the page meaning are reduced when needed.

The goal is not to put everything into the route file. The goal is to make the page meaning readable from the route file while leaving implementation details in section components.

## Current repository reference docs

Latest main includes developer-facing docs and example docs for this pattern.

- `docs/route-local-refactoring-for-developers.md`
- `docs/route-local-refactoring-for-developers.ko.md`
- `docs/route-local-refactoring-examples.md`
- `docs/route-local-refactoring-examples.ko.md`
- `docs/static-page-route-local-authoring.md`
- `docs/code-location-conventions.md`
- `.agents/skills/static-page-route-local-authoring/SKILL.md`

Related page-family / adjacent guidance also exists.

- `docs/company-page-layout-contract.md`
- `docs/legal-mdx-refactoring-rules.md`
- `docs/route-aligned-mdx-authoring-for-developers.md`
- `docs/route-aligned-mdx-authoring-for-developers.ko.md`
- `docs/browser-render-parity-comparison.md`
- `.agents/skills/browser-render-parity-comparison/SKILL.md`

MDX collection inventory docs also exist.

- `docs/mdx-collection-inventory.md`
- `docs/mdx-collection-inventory.ko.md`

These MDX inventory docs are useful adjacent references, but those publication/content families are outside this page's non-MDX route-local backlog scope.

Representative route files on latest main include:

- `src/app/page.tsx`
- `src/app/about-us/page.tsx`
- `src/app/certifications/page.tsx`
- `src/app/contact-us/page.tsx`
- `src/app/cookie-preference/page.tsx`
- `src/app/eula/page.tsx`
- `src/app/privacy-policy/page.tsx`
- `src/app/terms-of-service/page.tsx`
- `src/app/platforms/aip/page.tsx`
- `src/app/platforms/acp/page.tsx`
- `src/app/platforms/acp/database-access-controller/page.tsx`
- `src/app/plans/aip/page.tsx`
- `src/app/plans/acp/page.tsx`
- `src/app/services/fde/page.tsx`

## Explicitly excluded scope

This page is a non-MDX static/service/policy/company page authoring tracker. Therefore, do not put the following content families into this backlog.

- Blog
- Whitepapers
- News
- Events / webinars
- Use cases
- AIP demo
- ACP demo
- Introduction deck
- Glossary
- Manuals
- Resources hub and resource publication detail pages

Those families belong to the separate MDX/publication migration track that uses `src/content/**` and publication/resource loaders.

The following are also not ordinary route-local authoring targets.

- `src/app/api/**`
- `src/app/internal/**`
- `src/app/[...missing]/page.tsx`
- helper redirect routes themselves
- launch-gated internal verification pages

## Latest-main implementation summary

### Non-MDX pages already established as public local pages

On latest main, the following routes are already public local pages.

- [`/`](https://stage.querypie.ai/)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)
- [`/about-us`](https://stage.querypie.ai/about-us)
- [`/certifications`](https://stage.querypie.ai/certifications)
- [`/contact-us`](https://stage.querypie.ai/contact-us)
- [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)
- [`/eula`](https://stage.querypie.ai/eula)
- [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)
- [`/privacy-policy/:slug`](https://stage.querypie.ai/privacy-policy/2026-01-15)
- [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
- [`/platforms/aip`](https://stage.querypie.ai/platforms/aip)
- [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations)
- [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm)
- [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway)
- [`/platforms/acp`](https://stage.querypie.ai/platforms/acp)
- [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations)
- [`/platforms/acp/database-access-controller`](https://stage.querypie.ai/platforms/acp/database-access-controller)
- [`/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/platforms/acp/kubernetes-access-controller)
- [`/platforms/acp/system-access-controller`](https://stage.querypie.ai/platforms/acp/system-access-controller)
- [`/platforms/acp/web-access-controller`](https://stage.querypie.ai/platforms/acp/web-access-controller)
- [`/plans`](https://stage.querypie.ai/plans)
- [`/plans/aip`](https://stage.querypie.ai/plans/aip)
- [`/plans/acp`](https://stage.querypie.ai/plans/acp)
- [`/services/fde`](https://stage.querypie.ai/services/fde)

Important latest-main points:

- `/cookie-preference` is a public `page.tsx` route, not a `/t/cookie-preference` preview-only page.
- `/eula` and `/terms-of-service` are public routes that use route-adjacent `content.mdx` files.
- `/privacy-policy` and `/privacy-policy/:slug` are also public routes backed by `src/content/privacy-policy/*.mdx` version records.
- `/privacy-policy` and `/terms-of-service` are public local pages, but `src/app/sitemap.ts` explicitly comments that they are intentionally noindex pages and omits them from the sitemap.
- `/contact-us` is a real local page plus submit flow with `/contact-us/submit`, not just a redirect.
- `src/app/sitemap.ts` includes `/cookie-preference`, `/eula`, `/plans`, `/plans/aip`, `/plans/acp`, `/platforms/aip`, `/platforms/aip/integrations`, `/platforms/acp`, `/platforms/acp/integrations`, the ACP child pages, `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway`, `/services/fde`, and other public static routes.

### Non-MDX pages that still need public replacement decisions

On latest main, there are no major public replacement blockers.

- `/services/aip` redirects to local `/platforms/aip` with 307.
- `/platform/ai/aihub` redirects to local `/platforms/aip` with 307.
- `/platform/ai/aip` redirects to local `/platforms/aip` with 307.
- `/services/acp` redirects to local `/platforms/acp` with 307.
- `/company` redirects to local `/about-us` with 307.
- `/company/news` and `/ja/company/news` redirect to local `/news` with 307.

### Items that still do not have a standalone non-MDX local page

These are route-policy or scope-decision items, not migration blockers.

- `key-values` — latest main does not have a standalone local page, but the value-card section on `/platforms/aip` contains the same content as live `/ja/key-values`. A separate `/key-values` alias/redirect should be judged only as long-tail compatibility.
- `/pricing/calculator` — currently a `notFound()` helper page, not a public pricing implementation.

## Non-MDX public page inventory

| Page family | Local state on latest main | Current status | Next step |
| --- | --- | --- | --- |
| Home | [`/`](https://stage.querypie.ai/) | migrated | Keep as a route-local reference |
| AI Crew solution | [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew) | migrated | Clean up only if a specific section still hides meaningful structure |
| AI Dashi solution | [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | migrated | Clean up only when a section primitive boundary is needed |
| About Us | [`/about-us`](https://stage.querypie.ai/about-us), `/company` → `/about-us` | migrated | Keep as a company-page reference |
| Certifications | [`/certifications`](https://stage.querypie.ai/certifications) | migrated | Preserve company-page layout contract |
| Contact Us | [`/contact-us`](https://stage.querypie.ai/contact-us), `/contact-us/submit` | migrated | Preserve local form + submit-flow contract |
| Cookie preference | [`/cookie-preference`](https://stage.querypie.ai/cookie-preference) | migrated | Preserve consent/settings interaction contract |
| EULA | [`/eula`](https://stage.querypie.ai/eula) with `src/app/eula/content.mdx` | migrated | Preserve legal document route-local MDX contract |
| Privacy Policy | [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/privacy-policy/:slug`](https://stage.querypie.ai/privacy-policy/2026-01-15), `src/content/privacy-policy/*.mdx` | migrated | Preserve public noindex legal-page policy |
| Terms of Service | [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) with `src/app/terms-of-service/content.mdx` | migrated | Preserve public noindex legal-page policy |
| AIP platform main | public [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), legacy redirects `/services/aip`, `/platform/ai/aihub`, `/platform/ai/aip` → `/platforms/aip` | migrated | Preserve public local route and sitemap entry |
| AIP integrations | public [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations) | migrated | Preserve public local route and sitemap entry |
| AIP usage-based LLM | public [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), legacy redirect [`/platform/ai/aip/usage-based-llm`](https://stage.querypie.ai/platform/ai/aip/usage-based-llm) | migrated | Preserve public local route and sitemap entry |
| AIP MCP gateway | public [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway), legacy redirect [`/platform/ai/aip/mcp-gateway`](https://stage.querypie.ai/platform/ai/aip/mcp-gateway) | migrated | Preserve public local route and sitemap entry |
| ACP platform main | public [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), local redirect [`/services/acp`](https://stage.querypie.ai/services/acp) | migrated | Preserve public local route and sitemap entry |
| ACP integrations | public [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations) | migrated | Preserve public local route and sitemap entry |
| ACP DAC | public [`/platforms/acp/database-access-controller`](https://stage.querypie.ai/platforms/acp/database-access-controller), legacy redirect [`/platform/security/database-access-controller`](https://stage.querypie.ai/platform/security/database-access-controller) | migrated | Preserve public local route and sitemap entry |
| ACP KAC | public [`/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/platforms/acp/kubernetes-access-controller), legacy redirect [`/platform/security/kubernetes-access-controller`](https://stage.querypie.ai/platform/security/kubernetes-access-controller) | migrated | Preserve public local route and sitemap entry |
| ACP SAC | public [`/platforms/acp/system-access-controller`](https://stage.querypie.ai/platforms/acp/system-access-controller), legacy redirect [`/platform/security/system-access-controller`](https://stage.querypie.ai/platform/security/system-access-controller) | migrated | Preserve public local route and sitemap entry |
| ACP WAC | public [`/platforms/acp/web-access-controller`](https://stage.querypie.ai/platforms/acp/web-access-controller), legacy redirect [`/platform/security/web-access-controller`](https://stage.querypie.ai/platform/security/web-access-controller) | migrated | Preserve public local route and sitemap entry |
| Plans / pricing | public [`/plans`](https://stage.querypie.ai/plans), [`/plans/aip`](https://stage.querypie.ai/plans/aip), [`/plans/acp`](https://stage.querypie.ai/plans/acp); `/pricing` redirects to `/plans`, `/pricing/calculator` is a `notFound()` helper page | migrated | Preserve public local route and sitemap entry |
| FDE service | public [`/services/fde`](https://stage.querypie.ai/services/fde), legacy redirect [`/platform/ai/aip/fde-services`](https://stage.querypie.ai/platform/ai/aip/fde-services) | migrated | Preserve public local route and sitemap entry |
| Key values | no standalone local page; covered by the value section on `/platforms/aip` | optional route-policy decision | Decide only whether to preserve the exact legacy endpoint |

## Route-local authoring evaluation

Evaluation criteria:

- `High`: the route directly shows the main copy, CTA intent, section order, and page composition, while section modules focus on UI primitives / layout / interaction.
- `Medium`: the route owns basic copy, but large data blobs, generated catalogs, or compressed helper contracts make the page meaning hard to read.
- `Scope decision`: public local page or local counterpart scope still needs a decision, so authoring score alone is not enough.
- `N/A`: not in this non-MDX route-local page scope, or no local page exists.

| Page family | Route-local authoring evaluation | Evidence |
| --- | --- | --- |
| Home | High | `src/app/page.tsx` directly composes the hero, solution choices, roadmap, platform requirements, security, whitepaper, and final CTA flow. |
| AI Crew solution | High | `src/app/solutions/ai-crew/page.tsx` directly shows main section copy and order; section files own UI primitives and interactions. |
| AI Dashi solution | High | `src/app/solutions/ai-dashi/page.tsx` keeps the release-flow, risk, support, and enterprise-ready narrative in route-local JSX. |
| About Us | High | Company page primitives own UI only, while timeline / leadership / location copy is readable from route JSX composition. |
| Certifications | High | Certification page copy and card data live in the route, while the shared company/certification section module owns the rendering shell. |
| Contact Us | High | `src/app/contact-us/page.tsx` owns the page intro and form composition; the form implementation is split into section modules. |
| Cookie preference | High | The route owns the legal-style intro and preference-list composition, while toggle state is isolated in the client section module. |
| EULA | High | Route-adjacent `content.mdx` owns the document body, and `page.tsx` thinly connects metadata and the legal document shell. |
| Privacy Policy | High | Versioned MDX records own the document body; the route owns latest alias, version canonical, metadata, and document shell. |
| Terms of Service | High | Route-adjacent `content.mdx` frontmatter/body owns document content, and the route focuses on connecting the legal shell. |
| AIP platform main | High | `/platforms/aip` directly shows platform narrative and CTA composition; the AIP section module owns layout primitives. |
| AIP integrations | High | The route owns hero, category catalog, product catalog, and filtering entrypoint; the shared integration section module owns filter/grid UI. |
| AIP usage-based LLM | High | The route directly owns page copy and feature composition; the section module owns rendering primitives and media layout. |
| AIP MCP gateway | High | The route owns MCP gateway copy, media, and feature composition; the section module owns UI primitives. |
| ACP platform main | High | The route owns ACP narrative and feature-browser composition; interactive browser state is isolated in a dedicated client section module. |
| ACP integrations | High | The route directly owns integration catalog and section composition, with catalog data normalized as ordinary TypeScript object literals. |
| FDE service | High | The route directly owns FDE service copy and section composition; the section module focuses on page-specific layout primitives. |
| ACP DAC | High | The `/platforms/acp/database-access-controller` public route uses route-authored JSX and ACP static primitives. |
| ACP KAC | High | The `/platforms/acp/kubernetes-access-controller` public route uses route-authored JSX and ACP static primitives. |
| ACP SAC | High | The `/platforms/acp/system-access-controller` public route uses route-authored JSX and ACP static primitives. |
| ACP WAC | High | The `/platforms/acp/web-access-controller` public route uses route-authored JSX and ACP static primitives. |
| Plans / pricing | High | `/plans/aip` and `/plans/acp` hold pricing cards and comparison composition in route-local JSX; `/plans` owns the default AIP view and legacy query redirect. |
| Key values | N/A / Scope decision | There is no standalone local page; currently it is covered by the value section on `/platforms/aip`. Only exact endpoint preservation remains to decide. |

## Current priority order

On latest main, there are no remaining public replacement blockers. The priority list is therefore reduced to:

1. Decide whether to preserve the exact legacy `key-values` URL
   - The content itself is covered by the value section on `/platforms/aip`.
   - A separate `/key-values` alias/redirect should be judged only as long-tail compatibility.
2. Clean up other long-tail compatibility redirects only when an actual 404 or wrong target is confirmed.

## Current route-local references

The following public local pages are good references in the current repo.

- [`/`](https://stage.querypie.ai/)
- [`/about-us`](https://stage.querypie.ai/about-us)
- [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)
- [`/eula`](https://stage.querypie.ai/eula)
- [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)
- [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
- [`/platforms/aip`](https://stage.querypie.ai/platforms/aip)
- [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations)
- [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm)
- [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway)
- [`/platforms/acp`](https://stage.querypie.ai/platforms/acp)
- [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations)
- [`/platforms/acp/database-access-controller`](https://stage.querypie.ai/platforms/acp/database-access-controller)
- [`/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/platforms/acp/kubernetes-access-controller)
- [`/platforms/acp/system-access-controller`](https://stage.querypie.ai/platforms/acp/system-access-controller)
- [`/platforms/acp/web-access-controller`](https://stage.querypie.ai/platforms/acp/web-access-controller)
- [`/plans`](https://stage.querypie.ai/plans)
- [`/plans/aip`](https://stage.querypie.ai/plans/aip)
- [`/plans/acp`](https://stage.querypie.ai/plans/acp)
- [`/services/fde`](https://stage.querypie.ai/services/fde)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)

These routes show the desired direction: the route owns authored copy and composition, while section files own styling, layout primitives, media, and interaction.

Do not collapse the legal / company / platform / pricing families into one primitive family. They share the route-local authoring principle, but each family has its own UI, interaction, and document-body contract.

## Latest-main points that old wiki wording must correct

- Do not describe `/cookie-preference`, `/eula`, `/privacy-policy`, or `/terms-of-service` as preview-only or upstream redirect-only. They are public local pages on latest main.
- Do not describe the sitemap omission of `/privacy-policy` and `/terms-of-service` as a migration gap. Latest main documents these legal pages as intentionally noindex and excludes them from the sitemap.
- Do not describe `/about-us` or `/certifications` as preview-only. They are public local pages.
- Do not describe `/company` or `/company/news` as upstream-only. They redirect to local `/about-us` and `/news`.
- Do not describe AIP/ACP landing pages as `/t/platforms/aip` or `/t/platforms/acp` preview-only pages. Latest main uses public local `/platforms/aip` and `/platforms/acp` pages.
- Do not describe `/services/aip`, `/platform/ai/aihub`, or `/platform/ai/aip` as upstream redirect blockers. Latest main redirects all of them to local `/platforms/aip`.
- Do not describe AIP integrations or ACP integrations as preview-only or route-decision states. Latest main uses public local `/platforms/aip/integrations` and `/platforms/acp/integrations` pages.
- Do not describe FDE as `/t/services/fde` preview-only or upstream redirect-only. Latest main uses public local `/services/fde`.
- Do not describe ACP child pages as preview-only, not yet migrated, or upstream redirect-only. Latest main has public local `/platforms/acp/*` pages, and public `/platform/security/*` routes redirect to those canonical routes.
- Do not describe plans/pricing as preview-only or scope-decision. Latest main has public local `/plans`, `/plans/aip`, and `/plans/acp` pages, and `/pricing` redirects to `/plans`.
- Do not describe AIP usage-based LLM and MCP gateway as still `/t/platforms/aip/*` preview-only pages. Latest main uses indexable public local `/platforms/aip/usage-based-llm` and `/platforms/aip/mcp-gateway`, and legacy `/platform/ai/aip/*` paths redirect to those public local routes.
- Do not treat document-style publication families as route-local authoring backlog. That scope belongs to the MDX/publication track.
- Do not treat the MDX collection inventory docs as changing this page's scope. Those docs describe the publication/content track that this page excludes.
- Do not treat deleted legacy `/posts/**` routes as remaining public migration candidates.
- Do not collapse legal, company, platform/service, and pricing pages into one generic primitive family. They share route-local authoring principles, but their UI and interaction contracts differ.

## Conclusion

`Route-Local Authoring` should now be read as a narrow non-MDX page authoring and public rollout tracker.

On latest main, the reference pages, company pages, legal/policy pages, contact flow, AIP/ACP/FDE platform-service public pages, AIP/ACP integrations/child public pages, plans/pricing public pages, and developer guidance have moved closer to the intended model. Items that older docs listed as remaining work — legal/cookie pages, AIP landing/integrations, ACP landing/integrations/child pages, FDE, plans/pricing, `/services/aip`, and `/platform/ai/aihub` — are now public local pages or local redirect routes.

The remaining work is mainly the optional route-policy decision of whether to preserve the exact legacy `key-values` URL as a separate local alias/redirect.

## Related pages

- [Route-Local-Authoring](Route-Local-Authoring)
- [Route-Local-Authoring-ko](Route-Local-Authoring-ko)
- [Route-Local-Authoring-ja](Route-Local-Authoring-ja)
- [Website-Migration-Plan](Website-Migration-Plan)
- [Website-Migration-Plan-ko](Website-Migration-Plan-ko)
- [Website-Migration-Plan-ja](Website-Migration-Plan-ja)
