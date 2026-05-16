# Route-Local Authoring

## Purpose

This page defines `route-local authoring` for `corp-web-japan` and tracks only the remaining **non-MDX public page authoring / rollout** scope from the latest `origin/main` implementation.

The guiding question is:

- Which Japan-site pages still need to be finished as local non-MDX public pages in `corp-web-japan`?

This is not a general migration dashboard. Publication-style families that are already managed by the MDX/publication pipeline are intentionally excluded.

## Source-of-truth snapshot

- Product repository: `querypie/corp-web-japan`
- Latest `origin/main`: `9833fda3c1b4a0624b06b9b0bfa3633260d34e61`
- Commit time: `2026-05-16 13:25:33 +0900`
- Commit title: `docs: add MDX collection inventory (#543)`
- Stage base URL: [https://stage.querypie.ai/](https://stage.querypie.ai/)
- Reference public site: [https://www.querypie.com/ja](https://www.querypie.com/ja)

The audit was based on the latest `origin/main` tree, not on older wiki pages or in-progress branches.

## What route-local authoring means here

In this repository, `route-local authoring` means:

- `src/app/**/page.tsx` owns the real user-facing copy and page composition.
- The major section order is visible directly in the route file.
- Reviewers can understand the page narrative by opening the route file first.
- `src/components/sections/**` owns UI structure, styling, interaction, and reusable presentation primitives.
- Giant page-specific content registries, data blobs, and wrapper/orchestrator layers should be reduced when they hide the page meaning.

The goal is not to put everything into the route. The goal is to make the page meaning readable from the route while keeping implementation details in section components.

## Current repository references

Latest main has developer-facing docs and examples for this pattern:

- `docs/route-local-refactoring-for-developers.md`
- `docs/route-local-refactoring-for-developers.ko.md`
- `docs/route-local-refactoring-examples.md`
- `docs/route-local-refactoring-examples.ko.md`
- `docs/static-page-route-local-authoring.md`
- `docs/code-location-conventions.md`
- `.agents/skills/static-page-route-local-authoring/SKILL.md`

Related page-family / adjacent guidance also exists:

- `docs/company-page-layout-contract.md`
- `docs/legal-mdx-refactoring-rules.md`
- `docs/route-aligned-mdx-authoring-for-developers.md`
- `docs/route-aligned-mdx-authoring-for-developers.ko.md`
- `docs/browser-render-parity-comparison.md`
- `.agents/skills/browser-render-parity-comparison/SKILL.md`

Latest main also added MDX collection inventory docs:

- `docs/mdx-collection-inventory.md`
- `docs/mdx-collection-inventory.ko.md`

Those MDX inventory docs are useful adjacent references, but their publication/content families remain outside this page's route-local non-MDX backlog.

The route-local developer guide explicitly uses these current reference routes:

- `src/app/page.tsx`
- `src/app/about-us/page.tsx`
- `src/app/t/platforms/acp/page.tsx`

## Explicitly excluded scope

The following families are out of scope for this page because they belong to the MDX/publication migration track:

- `/blog`, `/blog/:id/:slug`
- `/whitepapers`, `/whitepapers/:id/:slug`
- `/news`, `/news/:id/:slug`
- `/events`, `/events/:id/:slug`
- `/demo/use-cases`, `/demo/use-cases/:id/:slug`
- `/demo/aip`, `/demo/aip/:id/:slug`
- `/demo/acp`, `/demo/acp/:id/:slug`
- `/resources`
- `/introduction-deck`, `/introduction-deck/:id/:slug`
- `/glossary`, `/glossary/:id/:slug`
- `/manuals`, `/manuals/:id/:slug`
- related preview/internal/demo list routes

The following are also not normal route-local authoring targets:

- `src/app/api/**`
- `src/app/internal/**`
- `src/app/[...missing]/page.tsx`
- helper redirect routes by themselves
- launch-gated internal verification pages

## Latest-main implementation summary

### Public local non-MDX pages already established

These routes are already public local pages on latest main:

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

Important latest-main points:

- `/cookie-preference` is a public `page.tsx` route, not a `/t/cookie-preference` preview-only page.
- `/eula` and `/terms-of-service` are public routes and use route-adjacent `content.mdx` files.
- `/privacy-policy` and `/privacy-policy/:slug` are public routes and use `src/content/privacy-policy/*.mdx` version records.
- `/contact-us` is a real local page with `/contact-us/submit`, not a simple redirect endpoint.
- `src/app/sitemap.ts` includes `/cookie-preference` and `/eula` as static routes. `/privacy-policy` and `/terms-of-service` are public local pages, but they are not currently listed as static sitemap entries.

### Local preview pages whose public canonical routes still redirect upstream

These pages have local preview implementations, while the corresponding public route still redirects to `www.querypie.com/ja` or the final public canonical decision is not complete:

- [`/t/platforms/aip`](https://stage.querypie.ai/t/platforms/aip), public redirects [`/services/aip`](https://stage.querypie.ai/services/aip), [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platform/ai/aip`](https://stage.querypie.ai/platform/ai/aip)
- [`/t/platforms/acp`](https://stage.querypie.ai/t/platforms/acp), public redirects [`/services/acp`](https://stage.querypie.ai/services/acp), [`/platforms/acp`](https://stage.querypie.ai/platforms/acp)
- [`/t/services/fde`](https://stage.querypie.ai/t/services/fde), public redirects [`/services/fde`](https://stage.querypie.ai/services/fde), [`/platform/ai/aip/fde-services`](https://stage.querypie.ai/platform/ai/aip/fde-services)
- [`/t/platforms/aip/usage-based-llm`](https://stage.querypie.ai/t/platforms/aip/usage-based-llm), public redirect [`/platform/ai/aip/usage-based-llm`](https://stage.querypie.ai/platform/ai/aip/usage-based-llm)
- [`/t/platforms/aip/mcp-gateway`](https://stage.querypie.ai/t/platforms/aip/mcp-gateway), public redirect [`/platform/ai/aip/mcp-gateway`](https://stage.querypie.ai/platform/ai/aip/mcp-gateway)
- [`/t/platforms/aip/integrations`](https://stage.querypie.ai/t/platforms/aip/integrations), public redirect [`/platform/ai/aip/integrations`](https://stage.querypie.ai/platform/ai/aip/integrations)
- [`/t/platforms/acp/database-access-controller`](https://stage.querypie.ai/t/platforms/acp/database-access-controller), public redirect [`/platform/security/database-access-controller`](https://stage.querypie.ai/platform/security/database-access-controller)
- [`/t/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/t/platforms/acp/kubernetes-access-controller), public redirect [`/platform/security/kubernetes-access-controller`](https://stage.querypie.ai/platform/security/kubernetes-access-controller)
- [`/t/platforms/acp/system-access-controller`](https://stage.querypie.ai/t/platforms/acp/system-access-controller), public redirect [`/platform/security/system-access-controller`](https://stage.querypie.ai/platform/security/system-access-controller)
- [`/t/platforms/acp/web-access-controller`](https://stage.querypie.ai/t/platforms/acp/web-access-controller), public redirect [`/platform/security/web-access-controller`](https://stage.querypie.ai/platform/security/web-access-controller)
- [`/t/platforms/acp/integrations`](https://stage.querypie.ai/t/platforms/acp/integrations), public canonical route is still undecided
- [`/t/plans`](https://stage.querypie.ai/t/plans), [`/t/plans/aip`](https://stage.querypie.ai/t/plans/aip), [`/t/plans/acp`](https://stage.querypie.ai/t/plans/acp), public canonical route is still undecided

Important latest-main points:

- AIP/ACP preview routes are `/t/platforms/aip` and `/t/platforms/acp`, not `/t/services/aip` or `/t/services/acp`.
- Latest main also has top-level redirect aliases `/platforms/aip` and `/platforms/acp` pointing upstream.
- FDE remains a service preview route at `/t/services/fde`, not an AIP child page.
- ACP child pages are no longer “missing preview implementation.” `/t/platforms/acp/*` preview pages exist, while their public canonical routes remain redirect-only.
- The plans preview now has split preview routes for `/t/plans/aip` and `/t/plans/acp`; `/t/plans` defaults to the AIP view and redirects legacy `?aip` / `?acp` query usage to those child preview routes.

### Items still without standalone non-MDX local pages

These remain route-decision or scope-decision items:

- Public canonical route for ACP integrations
- A local equivalent for the `corp-web-app`-specific `/ja/key-values`, if the Japan site still wants it
- Public pricing/plans route strategy beyond the current `/t/plans`, `/t/plans/aip`, and `/t/plans/acp` preview routes
- `/pricing/calculator` currently only calls `notFound()`, so it should not be treated as a public pricing implementation.

## Non-MDX public-page inventory

| Page family | Latest-main local state | Status | Next step |
| --- | --- | --- | --- |
| Home | [`/`](https://stage.querypie.ai/) | migrated | Keep as a route-local reference point |
| AI Crew solution | [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew) | migrated | Cleanup only if a specific section still hides meaningful structure |
| AI Dashi solution | [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | migrated | Cleanup only if a specific section needs tighter primitive boundaries |
| About Us | [`/about-us`](https://stage.querypie.ai/about-us) | migrated | Keep as a company-page reference |
| Certifications | [`/certifications`](https://stage.querypie.ai/certifications) | migrated | Keep the company-page layout contract stable |
| Contact Us | [`/contact-us`](https://stage.querypie.ai/contact-us), `/contact-us/submit` | migrated | Keep the local form and submit-flow contract stable |
| Cookie preference | [`/cookie-preference`](https://stage.querypie.ai/cookie-preference) | migrated | Keep the consent/settings interaction contract stable |
| EULA | [`/eula`](https://stage.querypie.ai/eula) with `src/app/eula/content.mdx` | migrated | Keep the legal document route-local MDX contract stable |
| Privacy Policy | [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/privacy-policy/:slug`](https://stage.querypie.ai/privacy-policy/2026-01-15), `src/content/privacy-policy/*.mdx` | migrated | Keep versioned policy records and canonical metadata stable |
| Terms of Service | [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) with `src/app/terms-of-service/content.mdx` | migrated | Keep the legal document route-local MDX contract stable |
| AIP platform main | preview [`/t/platforms/aip`](https://stage.querypie.ai/t/platforms/aip), public redirects [`/services/aip`](https://stage.querypie.ai/services/aip), [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platform/ai/aip`](https://stage.querypie.ai/platform/ai/aip) | partial | Decide canonical public path and wire the local page there |
| ACP platform main | preview [`/t/platforms/acp`](https://stage.querypie.ai/t/platforms/acp), public redirects [`/services/acp`](https://stage.querypie.ai/services/acp), [`/platforms/acp`](https://stage.querypie.ai/platforms/acp) | partial | Decide canonical public path and wire the local page there |
| FDE service | preview [`/t/services/fde`](https://stage.querypie.ai/t/services/fde), public redirects [`/services/fde`](https://stage.querypie.ai/services/fde), [`/platform/ai/aip/fde-services`](https://stage.querypie.ai/platform/ai/aip/fde-services) | partial | Resolve canonical route taxonomy and promote one local route |
| AIP usage-based LLM | preview [`/t/platforms/aip/usage-based-llm`](https://stage.querypie.ai/t/platforms/aip/usage-based-llm), public redirect [`/platform/ai/aip/usage-based-llm`](https://stage.querypie.ai/platform/ai/aip/usage-based-llm) | partial | Promote preview to public canonical route |
| AIP MCP gateway | preview [`/t/platforms/aip/mcp-gateway`](https://stage.querypie.ai/t/platforms/aip/mcp-gateway), public redirect [`/platform/ai/aip/mcp-gateway`](https://stage.querypie.ai/platform/ai/aip/mcp-gateway) | partial | Promote preview to public canonical route |
| AIP integrations | preview [`/t/platforms/aip/integrations`](https://stage.querypie.ai/t/platforms/aip/integrations), public redirect [`/platform/ai/aip/integrations`](https://stage.querypie.ai/platform/ai/aip/integrations) | partial | Promote preview to public canonical route |
| ACP DAC | preview [`/t/platforms/acp/database-access-controller`](https://stage.querypie.ai/t/platforms/acp/database-access-controller), public redirect [`/platform/security/database-access-controller`](https://stage.querypie.ai/platform/security/database-access-controller) | partial | Promote preview to public canonical route |
| ACP KAC | preview [`/t/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/t/platforms/acp/kubernetes-access-controller), public redirect [`/platform/security/kubernetes-access-controller`](https://stage.querypie.ai/platform/security/kubernetes-access-controller) | partial | Promote preview to public canonical route |
| ACP SAC | preview [`/t/platforms/acp/system-access-controller`](https://stage.querypie.ai/t/platforms/acp/system-access-controller), public redirect [`/platform/security/system-access-controller`](https://stage.querypie.ai/platform/security/system-access-controller) | partial | Promote preview to public canonical route |
| ACP WAC | preview [`/t/platforms/acp/web-access-controller`](https://stage.querypie.ai/t/platforms/acp/web-access-controller), public redirect [`/platform/security/web-access-controller`](https://stage.querypie.ai/platform/security/web-access-controller) | partial | Promote preview to public canonical route |
| ACP integrations | preview [`/t/platforms/acp/integrations`](https://stage.querypie.ai/t/platforms/acp/integrations) | partial / route decision | Decide public canonical path |
| Plans / pricing | preview [`/t/plans`](https://stage.querypie.ai/t/plans), [`/t/plans/aip`](https://stage.querypie.ai/t/plans/aip), [`/t/plans/acp`](https://stage.querypie.ai/t/plans/acp); `/pricing/calculator` is a `notFound()` helper page | partial / scope decision | Decide public pricing/plans route strategy |
| Key values | no local equivalent found on latest main | scope decision needed | Decide whether this belongs on the Japan site |

## Practical priority order

Based on latest main, the most practical order is:

1. Decide and apply the public route taxonomy for platform/service pages:
   - AIP: `/t/platforms/aip`, with current public redirect aliases under `/services/aip`, `/platforms/aip`, and `/platform/ai/aip`
   - ACP: `/t/platforms/acp`, with current public redirect aliases under `/services/acp` and `/platforms/acp`
   - FDE: `/t/services/fde`, with current public redirect aliases under `/services/fde` and `/platform/ai/aip/fde-services`
2. Promote AIP child preview pages to their public canonical routes:
   - `/t/platforms/aip/usage-based-llm`
   - `/t/platforms/aip/mcp-gateway`
   - `/t/platforms/aip/integrations`
3. Promote ACP child preview pages to their public canonical routes:
   - `/t/platforms/acp/database-access-controller`
   - `/t/platforms/acp/kubernetes-access-controller`
   - `/t/platforms/acp/system-access-controller`
   - `/t/platforms/acp/web-access-controller`
4. Decide the public canonical route for ACP integrations.
5. Decide whether `/t/plans`, `/t/plans/aip`, `/t/plans/acp`, pricing, and `key-values` should become local public pages.
6. Sitemap / SEO policy follow-up:
   - Latest main includes `/cookie-preference` and `/eula` as sitemap static routes, but does not include `/privacy-policy` or `/terms-of-service` as static entries. Confirm whether this is intentional indexing policy.

## Current route-local reference pages

Use these public/preview local pages as strong current references:

- [`/`](https://stage.querypie.ai/)
- [`/about-us`](https://stage.querypie.ai/about-us)
- [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)
- [`/eula`](https://stage.querypie.ai/eula)
- [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)
- [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
- [`/t/platforms/acp`](https://stage.querypie.ai/t/platforms/acp)
- [`/t/plans/aip`](https://stage.querypie.ai/t/plans/aip)
- [`/t/plans/acp`](https://stage.querypie.ai/t/plans/acp)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)

They show the intended direction: the route owns authored copy and composition, while section files own styling, layout primitives, media, and interaction.

Do not merge legal, company, platform, and pricing pages into one generic primitive family. They share the route-local authoring principle, but each page family has its own UI, interaction, and document-body contract.

## Important latest-main corrections from older wiki wording

- Do not describe `/cookie-preference`, `/eula`, `/privacy-policy`, or `/terms-of-service` as preview-only or upstream redirect-only. They are public local pages on latest main.
- Do not describe `/about-us` or `/certifications` as preview-only. They are public local pages.
- Do not describe AIP/ACP preview routes as `/t/services/aip` or `/t/services/acp`. Latest main uses `/t/platforms/aip` and `/t/platforms/acp`.
- Do not omit `/platforms/aip` and `/platforms/acp` when documenting current public redirect aliases; latest main added those top-level aliases.
- Do not describe ACP child pages as “no preview yet” or “not yet migrated.” Latest main has `/t/platforms/acp/*` preview pages.
- Do not treat `/t/plans` as one undifferentiated preview page only. Latest main has `/t/plans/aip` and `/t/plans/acp` child previews, with `/t/plans` defaulting to AIP and redirecting legacy product query usage.
- Do not treat document/publication families as route-local authoring backlog. They belong to the MDX/publication track.
- Do not treat the new MDX collection inventory docs as changing the scope of this page; they document the excluded publication/content track.
- Do not leave deleted legacy `/posts/**` routes sounding like remaining public migration candidates.
- Do not collapse legal, company, platform/service, and pricing pages into one generic primitive family. They share the route-local authoring principle, but each family has a different UI and interaction contract.

## Conclusion

`Route-Local Authoring` should now be read as a narrow non-MDX page-authoring and public-rollout tracker.

Latest main has already made the main reference pages, company pages, legal/policy pages, contact flow, and developer guidance much closer to the intended model. Legal/cookie pages that older wiki wording treated as remaining rollout work are now public local pages.

The remaining work is mainly platform/service public route taxonomy, AIP/ACP preview-page public canonical rollout, ACP integrations route choice, and the scope decision for pricing/plans and key-values.
