# Sitemap

## Writing guidelines

- Use the latest `origin/main` implementation in the product repository as the source of truth.
- Organize this page by the current information architecture, not by directory order.
- Prefer path-first nested bullet lists so the website structure is easy to scan.
- Separate these concerns explicitly:
  - public local pages
  - public redirect-backed entrypoints
  - public detail-route families
  - preview/local-only pages under `/t/*`
  - legacy or compatibility routes that are intentionally excluded from the main IA
- Do not document API routes or internal demo pages as part of the website IA.
- When a page is redirect-backed, say so explicitly and include the current destination.
- When a detail family canonicalizes by `id`, document both `/section/:id` and `/section/:id/:slug`.
- Keep related deep-dive inventory pages separate when they already exist, such as `[[WhitePapers]]`, `[[Events]]`, and `[[Blog]]`.

Base URL: https://stage.querypie.ai/
Latest main SHA: `dce8049acc571baf6a727b9ffa0ede588f7895ed`
Reference site: https://www.querypie.com/ja
Primary implementation references:
- `src/app/sitemap.ts`
- `src/app/**/page.tsx`
- selected redirect endpoints under `src/app/**/route.ts`

## Current public IA

- [`/`](https://stage.querypie.ai/)
  - Type: public local page
  - Title: `信頼できるAIが、現場を動かす｜QueryPie AI`

- Services
  - [`/services/aip`](https://stage.querypie.ai/services/aip)
    - Type: public redirect-backed entrypoint
    - Current destination: `https://www.querypie.com/ja/solutions/aip`
  - [`/services/acp`](https://stage.querypie.ai/services/acp)
    - Type: public redirect-backed entrypoint
    - Current destination: `https://www.querypie.com/ja/solutions/acp`
  - [`/services/fde`](https://stage.querypie.ai/services/fde)
    - Type: public redirect-backed entrypoint
    - Current destination: `https://www.querypie.com/ja/solutions/aip/fde-services`

- Solutions
  - [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
    - Type: public local page
    - Title: `作業を減らし、成果を増やす。| AI Crew | QueryPie AI`
  - [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)
    - Type: public local page
    - Title: `自社サービスをAI搭載SaaSへ最短で進化させる | AI Dashi | QueryPie AI`

- Demo
  - [`/demo/use-cases`](https://stage.querypie.ai/demo/use-cases)
    - Type: public local page
    - Title: `活用事例 | QueryPie AI`
    - Current local content set: 29 MDX records
    - Related detail family: `/use-cases/:id` and `/use-cases/:id/:slug`
  - [`/demo/aip`](https://stage.querypie.ai/demo/aip)
    - Type: public local page
    - Title: `QueryPie AI Platform (AIP) の機能 | QueryPie AI`
    - Current local content set: 1 MDX record
    - Related detail family: `/demo/aip/:id` and `/demo/aip/:id/:slug`
  - [`/demo/acp`](https://stage.querypie.ai/demo/acp)
    - Type: public local page
    - Title: `QueryPie Access Control Platform (ACP) の機能 | QueryPie AI`
    - Current local content set: 26 MDX records
    - Related detail family: `/demo/acp/:id` and `/demo/acp/:id/:slug`

- Resources
  - [`/resources`](https://stage.querypie.ai/resources)
    - Type: public local page
    - Title: `ドキュメント | QueryPie AI`
  - [`/introduction-deck`](https://stage.querypie.ai/introduction-deck)
    - Type: public local page
    - Title: `紹介資料 | QueryPie AI`
    - Current local content set: 2 MDX records
    - Related detail family: `/introduction-deck/:id` and `/introduction-deck/:id/:slug`
  - [`/glossary`](https://stage.querypie.ai/glossary)
    - Type: public local page
    - Title: `用語集 | QueryPie AI`
    - Current local content set: 1 MDX record
    - Related detail family: `/glossary/:id` and `/glossary/:id/:slug`
  - [`/manuals`](https://stage.querypie.ai/manuals)
    - Type: public local page
    - Title: `マニュアル | QueryPie AI`
    - Current local content set: 7 MDX records
    - Related detail family: `/manuals/:id` and `/manuals/:id/:slug`
  - [`/whitepapers`](https://stage.querypie.ai/whitepapers)
    - Type: public local page
    - Title: `ホワイトペーパー | QueryPie AI`
    - Current local content set: 30 MDX records
    - Related detail family: `/whitepapers/:id` and `/whitepapers/:id/:slug`
  - [`/blog`](https://stage.querypie.ai/blog)
    - Type: public local page
    - Title: `ブログ | QueryPie AI`
    - Current local content set: 29 MDX records
    - Related detail family: `/blog/:id` and `/blog/:id/:slug`

- News
  - [`/news`](https://stage.querypie.ai/news)
    - Type: public local page
    - Title: `ニュース | QueryPie AI`
    - Current local content set: 14 MDX records
    - Related detail family: `/news/:id` and `/news/:id/:slug`

- Events
  - [`/events`](https://stage.querypie.ai/events)
    - Type: public local page
    - Title: `イベント | QueryPie AI`
    - Current local content set: 26 MDX records
    - Related detail family: `/events/:id` and `/events/:id/:slug`

- Company redirects
  - [`/about-us`](https://stage.querypie.ai/about-us)
    - Type: public redirect-backed entrypoint
    - Current destination: `https://www.querypie.com/ja/company/about-us`
  - [`/certifications`](https://stage.querypie.ai/certifications)
    - Type: public redirect-backed entrypoint
    - Current destination: `https://www.querypie.com/ja/company/certifications`

- Contact
  - [`/contact-us`](https://stage.querypie.ai/contact-us)
    - Type: public local page
    - Title: `お問い合わせ | QueryPie AI`
    - Related support endpoint: `/contact-us/submit` (form backend endpoint, not a content page)

- Legal
  - [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)
    - Type: public redirect-backed entrypoint
    - Current destination: `https://www.querypie.com/ja/cookie-preference`
  - [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
    - Type: public redirect-backed entrypoint
    - Current destination: `https://www.querypie.com/ja/terms-of-service`
  - [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)
    - Type: public redirect-backed entrypoint
    - Current destination: `https://www.querypie.com/ja/privacy-policy`
  - [`/eula`](https://stage.querypie.ai/eula)
    - Type: public redirect-backed entrypoint
    - Current destination: `https://www.querypie.com/ja/eula`

## Public detail-route families

- `/use-cases/:id` -> redirects to `/use-cases/:id/:slug`
- `/use-cases/:id/:slug`
  - Type: local canonical MDX-backed detail route family
  - Parent list page: [`/demo/use-cases`](https://stage.querypie.ai/demo/use-cases)

- `/demo/aip/:id` -> redirects to `/demo/aip/:id/:slug`
- `/demo/aip/:id/:slug`
  - Type: local canonical MDX-backed detail route family
  - Parent list page: [`/demo/aip`](https://stage.querypie.ai/demo/aip)

- `/demo/acp/:id` -> redirects to `/demo/acp/:id/:slug`
- `/demo/acp/:id/:slug`
  - Type: local canonical MDX-backed detail route family
  - Parent list page: [`/demo/acp`](https://stage.querypie.ai/demo/acp)

- `/blog/:id` -> redirects to `/blog/:id/:slug`
- `/blog/:id/:slug`
  - Type: local canonical MDX-backed detail route family
  - Parent list page: [`/blog`](https://stage.querypie.ai/blog)

- `/whitepapers/:id` -> redirects to `/whitepapers/:id/:slug`
- `/whitepapers/:id/:slug`
  - Type: local canonical MDX-backed detail route family
  - Parent list page: [`/whitepapers`](https://stage.querypie.ai/whitepapers)

- `/news/:id` -> redirects to `/news/:id/:slug`
- `/news/:id/:slug`
  - Type: local canonical MDX-backed detail route family
  - Parent list page: [`/news`](https://stage.querypie.ai/news)

- `/events/:id` -> redirects to `/events/:id/:slug`
- `/events/:id/:slug`
  - Type: local canonical event detail route family
  - Parent list page: [`/events`](https://stage.querypie.ai/events)

- `/introduction-deck/:id` -> redirects to `/introduction-deck/:id/:slug`
- `/introduction-deck/:id/:slug`
  - Type: local canonical publication detail route family
  - Parent list page: [`/introduction-deck`](https://stage.querypie.ai/introduction-deck)

- `/glossary/:id` -> redirects to `/glossary/:id/:slug`
- `/glossary/:id/:slug`
  - Type: local canonical publication detail route family
  - Parent list page: [`/glossary`](https://stage.querypie.ai/glossary)

- `/manuals/:id` -> redirects to `/manuals/:id/:slug`
- `/manuals/:id/:slug`
  - Type: local canonical publication detail route family
  - Parent list page: [`/manuals`](https://stage.querypie.ai/manuals)

## Preview / local-only pages under `/t/*`

- [`/t/about-us`](https://stage.querypie.ai/t/about-us)
  - Type: local preview page
  - Title: `会社概要 | QueryPie AI`
- [`/t/certifications`](https://stage.querypie.ai/t/certifications)
  - Type: local preview page
  - Title: `認証 | QueryPie AI`
- [`/t/services/aip`](https://stage.querypie.ai/t/services/aip)
  - Type: local preview page
  - Title: `QueryPie AIプラットフォーム (AIP) | QueryPie AI`
- [`/t/services/acp`](https://stage.querypie.ai/t/services/acp)
  - Type: local preview page
  - Title: `QueryPie アクセス制御プラットフォーム (ACP) | QueryPie AI`
- [`/t/services/fde`](https://stage.querypie.ai/t/services/fde)
  - Type: local preview page
  - Title: `QueryPie AIP：あなたのためのAI変革エキスパート | QueryPie AI`

## Legacy or compatibility routes intentionally excluded from the main IA

- `/company/news`
  - Redirects locally to `/news`
- `/resources/discover/whitepapers`
  - Redirects locally to `/whitepapers`
- `/resources/discover/white-paper`
  - Redirects locally to `/whitepapers`
- `/resources/discover/whitepapers/:id/:slug`
  - Redirects locally to `/whitepapers/:id/:slug`
- `/resources/discover/white-paper/:id/:slug`
  - Redirects locally to `/whitepapers/:id/:slug`
- `/features/demo/webinars/:id`
  - Redirects to the matching event destination
- `/features/demo/webinars/:id/:slug`
  - Redirects to the matching event destination
- `/api-docs.html`
  - Redirects externally to `https://docs.querypie.com/ja/api-reference`
- `/platform/ai/aip`
  - Redirects externally to `https://www.querypie.com/ja/solutions/aip`
- `/platform/ai/aip/integrations`
  - Redirects externally to `https://www.querypie.com/ja/solutions/aip/integrations`
- `/platform/ai/aip/mcp-gateway`
  - Redirects externally to `https://www.querypie.com/ja/solutions/aip/mcp-gateway`
- `/platform/ai/aip/fde-services`
  - Redirects externally to `https://www.querypie.com/ja/solutions/aip/fde-services`
- `/platform/ai/aip/usage-based-llm`
  - Redirects externally to `https://www.querypie.com/ja/solutions/aip/usage-based-llm`
- `/platform/ai/aihub`
  - Redirects externally to `https://www.querypie.com/ja/solutions/aip`
- `/platform/security/database-access-controller`
  - Redirects externally to `https://www.querypie.com/ja/solutions/acp/database-access-controller`
- `/platform/security/kubernetes-access-controller`
  - Redirects externally to `https://www.querypie.com/ja/solutions/acp/kubernetes-access-controller`
- `/platform/security/system-access-controller`
  - Redirects externally to `https://www.querypie.com/ja/solutions/acp/system-access-controller`
- `/platform/security/web-access-controller`
  - Redirects externally to `https://www.querypie.com/ja/solutions/acp/web-access-controller`
- `/ja/*`
  - Compatibility redirect surface; internal content paths are normalized locally and other paths redirect to `https://www.querypie.com`
- `/[...missing]`
  - Runtime missing-path redirect / 404 handler
- `/api/*`
  - API and support endpoints, excluded from website IA
- `/internal/*`
  - Internal-only pages, excluded from website IA
- `/pricing/calculator`
  - Internal tool page, excluded from website IA

## Related inventory pages

- [[WhitePapers]] — whitepaper implementation and route behavior inventory
- [[Events]] — event implementation and route behavior inventory
- [[Blog]] — blog implementation and route behavior inventory
