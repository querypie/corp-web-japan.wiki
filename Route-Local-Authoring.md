# Route-Local Authoring

## Purpose

This page defines `route-local authoring` for `corp-web-japan` and tracks the remaining non-MDX public-page migration scope from the latest `origin/main` implementation.

The guiding question is:

- Which Japan-site pages still need to be finished as local non-MDX public pages in `corp-web-japan`?

This is not a general migration dashboard. Publication-style families that are already managed by the MDX/publication pipeline are intentionally excluded.

## Source-of-truth snapshot

- Product repository: `querypie/corp-web-japan`
- Latest `origin/main`: `87a7f583fdd2af747a624d83f4f81cc8a993b187`
- Commit time: `2026-05-14 12:39:46 +0900`
- Commit title: `docs: add route-local refactoring guides for developers (#470)`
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

Latest main now has dedicated developer-facing documentation for this pattern:

- `docs/route-local-refactoring-for-developers.md`
- `docs/route-local-refactoring-for-developers.ko.md`
- `docs/static-page-route-local-authoring.md`
- `docs/code-location-conventions.md`
- `.agents/skills/static-page-route-local-authoring/SKILL.md`

The newest developer guide explicitly uses these current reference routes:

- `src/app/page.tsx`
- `src/app/about-us/page.tsx`
- `src/app/t/platforms/acp/page.tsx`

## Explicitly excluded scope

The following families are out of scope for this page because they belong to the MDX/publication migration track:

- `/blog`, `/blog/:id/:slug`
- `/whitepapers`, `/whitepapers/:id/:slug`
- `/news`, `/news/:id/:slug`
- `/events`, `/events/:id/:slug`
- `/demo/use-cases`
- `/demo/aip`
- `/demo/acp`
- `/resources`
- `/introduction-deck`
- `/glossary`
- `/manuals`
- related preview/internal/demo list routes

The following are also not normal route-local authoring targets:

- `src/app/api/**`
- `src/app/internal/**`
- `src/app/[...missing]/page.tsx`
- helper redirect routes by themselves
- launch-gated internal verification pages

## Latest-main implementation summary

### Public local non-MDX pages already established

These routes are already local public pages on latest main:

- [`/`](https://stage.querypie.ai/)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)
- [`/about-us`](https://stage.querypie.ai/about-us)
- [`/certifications`](https://stage.querypie.ai/certifications)
- [`/contact-us`](https://stage.querypie.ai/contact-us)

Important latest-main change: `/about-us` and `/certifications` are no longer only `/t/*` preview pages. They now have public `page.tsx` routes with canonical metadata and sitemap entries.

`/contact-us` is also a real local page with `/contact-us/submit`, not a simple redirect endpoint.

### Local preview pages whose public canonical routes still redirect upstream

These pages have local preview implementations, while the corresponding public route still redirects to `www.querypie.com/ja` or the final public canonical decision is not complete:

- [`/t/cookie-preference`](https://stage.querypie.ai/t/cookie-preference) with public [`/cookie-preference`](https://stage.querypie.ai/cookie-preference) redirecting upstream
- [`/t/eula`](https://stage.querypie.ai/t/eula) with public [`/eula`](https://stage.querypie.ai/eula) redirecting upstream
- [`/t/privacy-policy`](https://stage.querypie.ai/t/privacy-policy) and [`/t/privacy-policy/:slug`](https://stage.querypie.ai/t/privacy-policy) with public [`/privacy-policy`](https://stage.querypie.ai/privacy-policy) redirecting upstream
- [`/t/terms-of-service`](https://stage.querypie.ai/t/terms-of-service) with public [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) redirecting upstream
- [`/t/platforms/aip`](https://stage.querypie.ai/t/platforms/aip) with public [`/services/aip`](https://stage.querypie.ai/services/aip) and [`/platform/ai/aip`](https://stage.querypie.ai/platform/ai/aip) redirecting upstream
- [`/t/platforms/acp`](https://stage.querypie.ai/t/platforms/acp) with public [`/services/acp`](https://stage.querypie.ai/services/acp) redirecting upstream
- [`/t/services/fde`](https://stage.querypie.ai/t/services/fde) with public [`/services/fde`](https://stage.querypie.ai/services/fde) and [`/platform/ai/aip/fde-services`](https://stage.querypie.ai/platform/ai/aip/fde-services) redirecting upstream
- [`/t/platforms/aip/usage-based-llm`](https://stage.querypie.ai/t/platforms/aip/usage-based-llm) with public [`/platform/ai/aip/usage-based-llm`](https://stage.querypie.ai/platform/ai/aip/usage-based-llm) redirecting upstream
- [`/t/platforms/aip/mcp-gateway`](https://stage.querypie.ai/t/platforms/aip/mcp-gateway) with public [`/platform/ai/aip/mcp-gateway`](https://stage.querypie.ai/platform/ai/aip/mcp-gateway) redirecting upstream
- [`/t/platforms/aip/integrations`](https://stage.querypie.ai/t/platforms/aip/integrations) with public [`/platform/ai/aip/integrations`](https://stage.querypie.ai/platform/ai/aip/integrations) redirecting upstream
- [`/t/plans`](https://stage.querypie.ai/t/plans), whose public canonical route still needs a product decision

Important latest-main change: the AIP and ACP preview routes are now under `/t/platforms/aip` and `/t/platforms/acp`, not `/t/services/aip` and `/t/services/acp`.

### Not yet locally implemented as standalone non-MDX pages

These remain redirect-only or scope-decision items:

- ACP child pages under `/platform/security/*`
  - `/platform/security/database-access-controller`
  - `/platform/security/kubernetes-access-controller`
  - `/platform/security/system-access-controller`
  - `/platform/security/web-access-controller`
- ACP integrations page
- `corp-web-app`-specific `/ja/key-values`, if the Japan site still wants a local equivalent
- broader pricing/plans route strategy beyond the current `/t/plans` preview

## Non-MDX public-page inventory

| Page family | Latest-main local state | Status | Next step |
| --- | --- | --- | --- |
| Home | [`/`](https://stage.querypie.ai/) | migrated | Keep as a route-local reference point |
| AI Crew solution | [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew) | migrated | Cleanup only if a specific section still hides meaningful structure |
| AI Dashi solution | [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | migrated | Cleanup only if a specific section needs tightening |
| About Us | [`/about-us`](https://stage.querypie.ai/about-us) | migrated | Public route is now local; use as company-page reference |
| Certifications | [`/certifications`](https://stage.querypie.ai/certifications) | migrated | Public route is now local; small route-local cleanup only if needed |
| Contact Us | [`/contact-us`](https://stage.querypie.ai/contact-us), `/contact-us/submit` | migrated | Keep local form and submit-flow contract stable |
| Cookie preference | preview [`/t/cookie-preference`](https://stage.querypie.ai/t/cookie-preference), public redirect [`/cookie-preference`](https://stage.querypie.ai/cookie-preference) | partial | Promote or replace public route after consent/settings contract review |
| EULA | preview [`/t/eula`](https://stage.querypie.ai/t/eula), public redirect [`/eula`](https://stage.querypie.ai/eula) | partial | Promote preview to public canonical route when ready |
| Privacy Policy | preview [`/t/privacy-policy`](https://stage.querypie.ai/t/privacy-policy) and version routes, public redirect [`/privacy-policy`](https://stage.querypie.ai/privacy-policy) | partial | Complete public rollout from the local versioned policy implementation |
| Terms of Service | preview [`/t/terms-of-service`](https://stage.querypie.ai/t/terms-of-service), public redirect [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) | partial | Promote preview to public canonical route when ready |
| AIP platform main | preview [`/t/platforms/aip`](https://stage.querypie.ai/t/platforms/aip), public redirects [`/services/aip`](https://stage.querypie.ai/services/aip), [`/platform/ai/aip`](https://stage.querypie.ai/platform/ai/aip) | partial | Decide canonical public path and wire the local page there |
| ACP platform main | preview [`/t/platforms/acp`](https://stage.querypie.ai/t/platforms/acp), public redirect [`/services/acp`](https://stage.querypie.ai/services/acp) | partial | Decide canonical public path and wire the local page there |
| FDE service | preview [`/t/services/fde`](https://stage.querypie.ai/t/services/fde), public redirects [`/services/fde`](https://stage.querypie.ai/services/fde), [`/platform/ai/aip/fde-services`](https://stage.querypie.ai/platform/ai/aip/fde-services) | partial | Resolve canonical route taxonomy and promote one local route |
| AIP usage-based LLM | preview [`/t/platforms/aip/usage-based-llm`](https://stage.querypie.ai/t/platforms/aip/usage-based-llm), public redirect [`/platform/ai/aip/usage-based-llm`](https://stage.querypie.ai/platform/ai/aip/usage-based-llm) | partial | Promote preview to public canonical route |
| AIP MCP gateway | preview [`/t/platforms/aip/mcp-gateway`](https://stage.querypie.ai/t/platforms/aip/mcp-gateway), public redirect [`/platform/ai/aip/mcp-gateway`](https://stage.querypie.ai/platform/ai/aip/mcp-gateway) | partial | Promote preview to public canonical route |
| AIP integrations | preview [`/t/platforms/aip/integrations`](https://stage.querypie.ai/t/platforms/aip/integrations), public redirect [`/platform/ai/aip/integrations`](https://stage.querypie.ai/platform/ai/aip/integrations) | partial | Promote preview to public canonical route |
| ACP child pages | public redirect routes under `/platform/security/*` | not yet migrated | Create local implementations only after route taxonomy is confirmed |
| ACP integrations | no dedicated local preview/public page found on latest main | not yet migrated | Decide route and first local implementation scope |
| Plans / pricing | preview [`/t/plans`](https://stage.querypie.ai/t/plans), `/pricing/calculator` is a helper/not-found route | partial / scope decision | Decide public pricing/plans route strategy |
| Key values | no local equivalent found on latest main | scope decision needed | Decide whether this belongs on the Japan site |

## Practical priority order

Based on latest main, the most practical order is:

1. Finish public rollout for preview pages that already have local implementations:
   - `/cookie-preference`
   - `/eula`
   - `/privacy-policy`
   - `/terms-of-service`
2. Decide and apply the public route taxonomy for platform/service pages:
   - AIP: `/t/platforms/aip`
   - ACP: `/t/platforms/acp`
   - FDE: `/t/services/fde`
3. Promote AIP child preview pages to their public canonical routes:
   - `/t/platforms/aip/usage-based-llm`
   - `/t/platforms/aip/mcp-gateway`
   - `/t/platforms/aip/integrations`
4. Implement the missing ACP child / integration pages if they remain in launch scope.
5. Decide whether `/t/plans`, pricing, and `key-values` should become local public pages.

## Current route-local reference pages

Use these as the strongest current references:

- [`/`](https://stage.querypie.ai/)
- [`/about-us`](https://stage.querypie.ai/about-us)
- [`/t/platforms/acp`](https://stage.querypie.ai/t/platforms/acp)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)

They show the intended direction: the route owns authored copy and composition, while section files own styling, layout primitives, media, and interaction.

## Important latest-main corrections from older wiki wording

- Do not describe `/about-us` and `/certifications` as preview-only. They are public local pages now.
- Do not describe AIP/ACP preview routes as `/t/services/aip` or `/t/services/acp`. Latest main uses `/t/platforms/aip` and `/t/platforms/acp`.
- Do not treat document/publication families as route-local authoring backlog. They belong to the MDX/publication track.
- Do not treat deleted legacy `/posts/**` routes as remaining public migration candidates.
- Do not collapse legal, company, platform/service, and pricing pages into one generic primitive family. They share the route-local authoring principle, but each family has different UI and interaction contracts.

## Conclusion

`Route-Local Authoring` should now be read as a narrow non-MDX page-authoring and rollout tracker.

Latest main has already moved the main reference pages, company pages, and developer guidance much closer to the intended model. The remaining work is mostly public rollout for existing previews, route-taxonomy decisions for platform/service pages, and first local implementations for a smaller set of ACP/pricing/key-values candidates.