# Route-Local Authoring

## Purpose

This page restates what `route-local authoring` means in `corp-web-japan` from the latest `origin/main` implementation, and separately tracks only the remaining **non-MDX public page authoring / rollout** scope in the Japan-site migration.

The core question is:

- Which non-MDX pages in `corp-web-japan` still need to be finished as public local pages?

This page is not a full-site migration dashboard. Content families that are already managed by the separate publication / MDX system are intentionally excluded.

## Baseline snapshot

- Target repository: `querypie/corp-web-japan`
- Latest `origin/main`: `ec651e16a2ea65978023bc415645ebedbc65a479`
- Commit time: `2026-05-17 00:57:53 +0900`
- Commit title: `feat: publish ACP platform pages (#559)`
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

Latest main also includes MDX collection inventory docs.

- `docs/mdx-collection-inventory.md`
- `docs/mdx-collection-inventory.ko.md`

These MDX inventory docs are useful adjacent references, but the publication/content families they describe are outside this page's non-MDX route-local backlog.

Representative current reference route files on latest main are:

- `src/app/page.tsx`
- `src/app/about-us/page.tsx`
- `src/app/platforms/acp/page.tsx`

Note: some developer-guide example links intentionally keep commit-pinned `/t/platforms/acp` files as historical references from the route-local refactor. On current latest `origin/main`, the current public route reference is `src/app/platforms/acp/page.tsx`.

## Explicitly excluded scope

The following families are already managed on the publication / MDX migration axis, so they are not targets of this page.

- `/blog`, `/blog/:id/:slug`
- `/whitepapers`, `/whitepapers/:id/:slug`
- `/news`, `/news/:id/:slug`
- `/events`, `/events/:id/:slug`
- `/use-cases`, `/use-cases/:id/:slug` (`/demo/use-cases*` is legacy redirect wording)
- `/demo/aip`, `/demo/aip/:id/:slug`
- `/demo/acp`, `/demo/acp/:id/:slug`
- `/resources`
- `/introduction-deck`, `/introduction-deck/:id/:slug`
- `/glossary`, `/glossary/:id/:slug`
- `/manuals`, `/manuals/:id/:slug`
- related preview/internal/demo list routes

The following are also not normal route-local authoring targets.

- `src/app/api/**`
- `src/app/internal/**`
- `src/app/[...missing]/page.tsx`
- helper redirect routes by themselves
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
- [`/services/fde`](https://stage.querypie.ai/services/fde)

Important latest-main points:

- `/cookie-preference` is a public `page.tsx` route, not a `/t/cookie-preference` preview-only page.
- `/eula` and `/terms-of-service` are public routes and use route-adjacent `content.mdx` files.
- `/privacy-policy` and `/privacy-policy/:slug` are also public routes and use `src/content/privacy-policy/*.mdx` version records.
- `/contact-us` is a real local page with `/contact-us/submit`, not a simple redirect.
- `src/app/sitemap.ts` includes `/cookie-preference`, `/eula`, `/platforms/aip`, `/platforms/aip/integrations`, `/platforms/acp`, `/platforms/acp/integrations`, `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway`, `/services/fde`, and `/use-cases` as static routes. `/privacy-policy` and `/terms-of-service` are current local public pages, but they are not yet included as static sitemap entries.

### Pages with preview implementations but no public canonical local route yet

The following routes have local preview implementations, but the corresponding public routes still redirect to `www.querypie.com/ja` or do not yet have a finalized public canonical route.

- [`/t/platforms/acp/database-access-controller`](https://stage.querypie.ai/t/platforms/acp/database-access-controller), public redirect [`/platform/security/database-access-controller`](https://stage.querypie.ai/platform/security/database-access-controller)
- [`/t/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/t/platforms/acp/kubernetes-access-controller), public redirect [`/platform/security/kubernetes-access-controller`](https://stage.querypie.ai/platform/security/kubernetes-access-controller)
- [`/t/platforms/acp/system-access-controller`](https://stage.querypie.ai/t/platforms/acp/system-access-controller), public redirect [`/platform/security/system-access-controller`](https://stage.querypie.ai/platform/security/system-access-controller)
- [`/t/platforms/acp/web-access-controller`](https://stage.querypie.ai/t/platforms/acp/web-access-controller), public redirect [`/platform/security/web-access-controller`](https://stage.querypie.ai/platform/security/web-access-controller)
- [`/t/plans`](https://stage.querypie.ai/t/plans), [`/t/plans/aip`](https://stage.querypie.ai/t/plans/aip), [`/t/plans/acp`](https://stage.querypie.ai/t/plans/acp), with no finalized public canonical route yet

Important latest-main points:

- AIP and ACP landing pages are no longer `/t/platforms/*` preview-only pages. Latest main has public local `page.tsx` routes at `/platforms/aip` and `/platforms/acp`.
- AIP integrations and ACP integrations have also been promoted to public local pages at `/platforms/aip/integrations` and `/platforms/acp/integrations`.
- FDE has also been promoted to the public local page `/services/fde`, and legacy `/platform/ai/aip/fde-services` redirects to `/services/fde` with 307.
- `/platform/ai/aip` redirects to `/platforms/aip` with 307, but `/services/aip` still redirects upstream to `www.querypie.com/ja/solutions/aip`.
- `/services/acp` redirects to `/platforms/acp` with 307.
- ACP child pages still have `/t/platforms/acp/*` preview pages, but the public `/platform/security/*` routes are still upstream-redirect-only.
- AIP usage-based LLM and MCP gateway are already public local routes at `/platforms/aip/usage-based-llm` and `/platforms/aip/mcp-gateway`; legacy `/platform/ai/aip/*` routes redirect to the matching public local routes with 307.
- The plans preview is now split into `/t/plans/aip` and `/t/plans/acp`. `/t/plans` defaults to the AIP view, and legacy `?aip` / `?acp` query usage redirects to the corresponding child preview route.

### Items that still do not have a standalone non-MDX local page

The following remain route-decision or scope-decision items.

- public local rollout for ACP child pages (`/platform/security/*`)
- a local counterpart for the `corp-web-app`-only `/ja/key-values`, if it is still needed on the Japan site
- a public pricing/plans route strategy beyond the current `/t/plans`, `/t/plans/aip`, and `/t/plans/acp` previews
- `/pricing/calculator` currently calls `notFound()`, so it is not treated as a public pricing implementation

## Non-MDX public page inventory

| Page family | Local status on latest main | Current status | Next step |
| --- | --- | --- | --- |
| Home | [`/`](https://stage.querypie.ai/) | migrated | Keep as a route-local reference |
| AI Crew solution | [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew) | migrated | Cleanup only when a specific section still hides meaningful structure |
| AI Dashi solution | [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | migrated | Cleanup only when a section primitive boundary is needed |
| About Us | [`/about-us`](https://stage.querypie.ai/about-us) | migrated | Keep as a company-page reference |
| Certifications | [`/certifications`](https://stage.querypie.ai/certifications) | migrated | Keep the company-page layout contract |
| Contact Us | [`/contact-us`](https://stage.querypie.ai/contact-us), `/contact-us/submit` | migrated | Keep the local form + submit-flow contract |
| Cookie preference | [`/cookie-preference`](https://stage.querypie.ai/cookie-preference) | migrated | Keep the consent/settings interaction contract |
| EULA | [`/eula`](https://stage.querypie.ai/eula) with `src/app/eula/content.mdx` | migrated | Keep the legal document route-local MDX contract |
| Privacy Policy | [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/privacy-policy/:slug`](https://stage.querypie.ai/privacy-policy/2026-01-15), `src/content/privacy-policy/*.mdx` | migrated | Keep versioned policy records and canonical metadata |
| Terms of Service | [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) with `src/app/terms-of-service/content.mdx` | migrated | Keep the legal document route-local MDX contract |
| AIP platform main | public [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), legacy redirect [`/platform/ai/aip`](https://stage.querypie.ai/platform/ai/aip); `/services/aip` redirects upstream | migrated | Keep public local route and sitemap entry; check `/services/aip` alias policy separately |
| AIP integrations | public [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations) | migrated | Keep public local route and sitemap entry |
| AIP usage-based LLM | public [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), legacy redirect [`/platform/ai/aip/usage-based-llm`](https://stage.querypie.ai/platform/ai/aip/usage-based-llm) | migrated | Keep public local route and sitemap entry |
| AIP MCP gateway | public [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway), legacy redirect [`/platform/ai/aip/mcp-gateway`](https://stage.querypie.ai/platform/ai/aip/mcp-gateway) | migrated | Keep public local route and sitemap entry |
| ACP platform main | public [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), local redirect [`/services/acp`](https://stage.querypie.ai/services/acp) | migrated | Keep public local route and sitemap entry |
| ACP integrations | public [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations) | migrated | Keep public local route and sitemap entry |
| FDE service | public [`/services/fde`](https://stage.querypie.ai/services/fde), legacy redirect [`/platform/ai/aip/fde-services`](https://stage.querypie.ai/platform/ai/aip/fde-services) | migrated | Keep public local route and sitemap entry |
| ACP DAC | preview [`/t/platforms/acp/database-access-controller`](https://stage.querypie.ai/t/platforms/acp/database-access-controller), public redirect [`/platform/security/database-access-controller`](https://stage.querypie.ai/platform/security/database-access-controller) | partial | Decide whether to promote the preview to a public local route |
| ACP KAC | preview [`/t/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/t/platforms/acp/kubernetes-access-controller), public redirect [`/platform/security/kubernetes-access-controller`](https://stage.querypie.ai/platform/security/kubernetes-access-controller) | partial | Decide whether to promote the preview to a public local route |
| ACP SAC | preview [`/t/platforms/acp/system-access-controller`](https://stage.querypie.ai/t/platforms/acp/system-access-controller), public redirect [`/platform/security/system-access-controller`](https://stage.querypie.ai/platform/security/system-access-controller) | partial | Decide whether to promote the preview to a public local route |
| ACP WAC | preview [`/t/platforms/acp/web-access-controller`](https://stage.querypie.ai/t/platforms/acp/web-access-controller), public redirect [`/platform/security/web-access-controller`](https://stage.querypie.ai/platform/security/web-access-controller) | partial | Decide whether to promote the preview to a public local route |
| Plans / pricing | previews [`/t/plans`](https://stage.querypie.ai/t/plans), [`/t/plans/aip`](https://stage.querypie.ai/t/plans/aip), [`/t/plans/acp`](https://stage.querypie.ai/t/plans/acp); `/pricing/calculator` is a `notFound()` helper page | partial / scope decision | Decide the public pricing/plans route strategy |
| Key values | no local counterpart on latest main | scope decision needed | Decide whether it belongs in Japan-site scope |

## Route-local authoring evaluation

This evaluation is based on both the implementation already merged into latest `origin/main` and the implementation results in open PRs that have not yet been merged. In other words, rows with PR links reflect the expected route-local authoring state once those PRs are merged.

Evaluation criteria:

- `High`: the route directly shows the main copy, CTA intent, section order, and page composition, while section modules focus on UI primitives, layout, and interaction.
- `Medium`: the route owns the basic copy, but large data blobs, generated catalogs, or compressed helper contracts make it hard for reviewers to read the page meaning.
- `Scope decision`: the next work cannot be decided by authoring quality alone because the public local page or local counterpart route scope still needs to be decided.
- `N/A`: the item is outside this page's non-MDX route-local page evaluation scope, or no local page exists yet.

| Page family | Route-local authoring evaluation | Basis | Related PR |
| --- | --- | --- | --- |
| Home | High | `src/app/page.tsx` directly composes the hero, solution choices, roadmap, platform requirements, security, whitepaper, and final CTA flow. | Existing merged baseline |
| AI Crew solution | High | `src/app/solutions/ai-crew/page.tsx` shows the main section copy and order directly in the route, while section files own UI primitives and interaction. | Existing merged baseline |
| AI Dashi solution | High | `src/app/solutions/ai-dashi/page.tsx` keeps the release flow, risk, support, enterprise-ready, and other main narrative in route-local JSX. | Existing merged baseline |
| About Us | High | Company-page primitives own only the UI, while timeline, leadership, and location copy are readable through the route's JSX composition. | Existing merged baseline |
| Certifications | High | Certification-page copy and certification card data live in the route, while the shared company/certification section module owns the rendering shell. | Existing merged baseline |
| Contact Us | High | `src/app/contact-us/page.tsx` owns the page intro and form composition, while form implementation is separated into a section module. | Existing merged baseline |
| Cookie preference | High | The route owns the legal-style intro and preference-list composition, while toggle state is isolated in the client section module. | Existing merged baseline |
| EULA | High | The route-adjacent `content.mdx` owns the document body, while `page.tsx` thinly connects the legal document shell and metadata. | Existing merged baseline |
| Privacy Policy | High | Versioned MDX records own the document body, while the route owns latest aliasing, version canonicalization, metadata, and document shell wiring. | Existing merged baseline |
| Terms of Service | High | The route-adjacent `content.mdx` frontmatter/body owns the document content, while the route focuses on legal shell wiring. | Existing merged baseline |
| AIP platform main | High | The `/platforms/aip` route directly shows platform narrative and CTA composition, while the AIP section module owns layout primitives. | Existing merged baseline |
| AIP integrations | High | The route owns the hero, category catalog, product catalog, and filtering entrypoint, while the shared integration section module owns filter/grid UI. | Existing merged baseline |
| AIP usage-based LLM | High | The route directly owns page copy and feature composition, while the section module owns rendering primitives and media layout. | Existing merged baseline |
| AIP MCP gateway | High | The route owns MCP gateway copy, media, and feature composition, while the section module owns UI primitives. | Existing merged baseline |
| ACP platform main | High | The route owns the ACP narrative and feature-browser composition, while interactive browser state is isolated in a dedicated client section module. | Existing merged baseline |
| ACP integrations | High after open PR | Existing main already has a route-local catalog, but readability was lower because of a generated JSON-style product blob. The open PR cleans the catalog into normal TypeScript object literals and adds regression tests. | [PR #560](https://github.com/querypie/corp-web-japan/pull/560) |
| FDE service | High | The route directly owns FDE service copy and section composition, while the section module focuses on page-specific layout primitives. | Existing merged baseline |
| ACP DAC | High for preview authoring / Scope decision for rollout | The `/t/platforms/acp/database-access-controller` preview route uses route-authored JSX and ACP static primitives. Public local rollout remains a separate decision. | Existing merged baseline |
| ACP KAC | High for preview authoring / Scope decision for rollout | The `/t/platforms/acp/kubernetes-access-controller` preview route uses route-authored JSX and ACP static primitives. Public local rollout remains a separate decision. | Existing merged baseline |
| ACP SAC | High for preview authoring / Scope decision for rollout | The `/t/platforms/acp/system-access-controller` preview route uses route-authored JSX and ACP static primitives. Public local rollout remains a separate decision. | Existing merged baseline |
| ACP WAC | High for preview authoring / Scope decision for rollout | The `/t/platforms/acp/web-access-controller` preview route uses route-authored JSX and ACP static primitives. Public local rollout remains a separate decision. | Existing merged baseline |
| Plans / pricing | High for preview authoring / Scope decision for public route | `/t/plans/aip` and `/t/plans/acp` keep pricing cards and comparison composition in route-local JSX. The public pricing route strategy is a separate scope decision. | Existing merged baseline |
| Key values | N/A / Scope decision | Latest main has no local counterpart page, so there is no implementation to evaluate for route-local authoring yet. Decide first whether this belongs in Japan-site scope. | None |

## Current priority order

Based on latest main, the most natural order is:

1. Decide public local rollout for ACP child pages
   - `/t/platforms/acp/database-access-controller` → current `/platform/security/database-access-controller` redirects upstream
   - `/t/platforms/acp/kubernetes-access-controller` → current `/platform/security/kubernetes-access-controller` redirects upstream
   - `/t/platforms/acp/system-access-controller` → current `/platform/security/system-access-controller` redirects upstream
   - `/t/platforms/acp/web-access-controller` → current `/platform/security/web-access-controller` redirects upstream
2. Check AIP service alias policy
   - `/platforms/aip` and `/platform/ai/aip` are already local canonical/redirect paths, but `/services/aip` still redirects upstream.
3. Decide whether `/t/plans`, `/t/plans/aip`, `/t/plans/acp`, pricing, and `key-values` should become local public pages
4. Sitemap/SEO policy follow-up
   - Latest main's static sitemap routes include `/cookie-preference`, `/eula`, `/platforms/aip`, `/platforms/aip/integrations`, `/platforms/acp`, `/platforms/acp/integrations`, `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway`, `/services/fde`, and `/use-cases`, but `/privacy-policy` and `/terms-of-service` are not included yet. Confirm whether this is intentional indexing policy.

## Current route-local references

The following public/preview local pages are good current references in the repo.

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
- [`/services/fde`](https://stage.querypie.ai/services/fde)
- [`/t/plans/aip`](https://stage.querypie.ai/t/plans/aip)
- [`/t/plans/acp`](https://stage.querypie.ai/t/plans/acp)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)

These routes show the direction where the route owns authored copy and composition, while the section file owns styling, layout primitives, media, and interaction.

However, legal / company / platform / pricing families should not be collapsed into a single primitive family. They share the route-local authoring principle, but each page family has its own UI, interaction, and document-body contract.

## Latest-main points that old wiki wording must correct

- Do not describe `/cookie-preference`, `/eula`, `/privacy-policy`, or `/terms-of-service` as preview-only or upstream-redirect-only. On latest main they are public local pages.
- Do not describe `/about-us` or `/certifications` as preview-only. They are public local pages.
- Do not describe AIP/ACP landing pages as `/t/platforms/aip` or `/t/platforms/acp` preview-only. Latest main uses public local pages at `/platforms/aip` and `/platforms/acp`.
- Do not describe AIP integrations or ACP integrations as preview-only or route-decision items. Latest main uses public local pages at `/platforms/aip/integrations` and `/platforms/acp/integrations`.
- Do not describe FDE as `/t/services/fde` preview-only or upstream-redirect-only. Latest main uses the public local page `/services/fde`.
- Do not describe ACP child pages as "no preview" or "not yet migrated." Latest main has `/t/platforms/acp/*` preview pages. However, the public `/platform/security/*` routes are still upstream-redirect-only.
- Do not treat `/t/plans` as one undifferentiated preview page. Latest main has `/t/plans/aip` and `/t/plans/acp` child previews, while `/t/plans` acts as the default AIP view and legacy product-query redirect surface.
- Do not describe AIP usage-based LLM and MCP gateway as still `/t/platforms/aip/*` preview-only pages. On latest main, `/platforms/aip/usage-based-llm` and `/platforms/aip/mcp-gateway` are indexable public local pages, and legacy `/platform/ai/aip/*` routes redirect to those public local routes.
- Do not treat document-style publication families as route-local authoring backlog. They belong to the MDX/publication track.
- Do not treat the new MDX collection inventory docs as expanding this page's scope. Those docs describe the publication/content track that this page excludes.
- Do not treat deleted legacy `/posts/**` routes as remaining public migration candidates.
- Do not collapse legal, company, platform/service, and pricing pages into one generic primitive family. They share the route-local authoring principle, but each family has a different UI and interaction contract.

## Conclusion

`Route-Local Authoring` should now be read as a narrow non-MDX page authoring and public rollout tracker.

On latest main, the main reference pages, company pages, legal/policy pages, contact flow, AIP/ACP/FDE platform-service public pages, AIP/ACP integrations public pages, and developer guidance are closer to the intended model. Pages previously classified as remaining work, including legal/cookie pages, AIP landing/integrations, ACP landing/integrations, and FDE, have been promoted to public local pages.

The remaining work is mainly whether to roll out ACP child pages as public local pages, the `/services/aip` alias policy, and scope decisions for pricing/plans and key-values candidates.
