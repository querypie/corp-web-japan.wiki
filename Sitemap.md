# Sitemap

## Writing guidelines

- Use the latest `origin/main` implementation in the product repository as the source of truth.
- Organize this page by the current information architecture, not by directory order.
- Prefer path-first nested bullet lists so the website structure is easy to scan.
- Separate these concerns explicitly:
  - public local pages
  - public redirect-backed entrypoints
  - preview/local-only pages under `/t/*`
  - detail-route families that exist without a local public list page
- Do not document API routes or internal demo routes as part of the website IA.
- When a page is redirect-backed, say so explicitly and include the current destination.
- When a list page is launch-gated or preview-only, say so explicitly instead of presenting it as a normal public page.
- Keep related deep-dive inventory pages separate when they already exist, such as `[[WhitePapers]]`, `[[Events]]`, and `[[Blog]]`.

Base URL: https://stage.querypie.ai/
Latest main SHA: `6361c15e1e2ed0b949e61db85e26d4a4dd4b52d9`
Reference site: https://www.querypie.com/ja

## Current IA

- [`/`](https://stage.querypie.ai/)
  - Title: `信頼できるAIが、現場を動かす｜QueryPie AI`
  - Role: top page
  - Primary IA groups exposed from the current header/footer:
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
        - Type: public redirect-backed entrypoint
        - Current destination: `https://www.querypie.com/ja/features/demo?category=use-cases`
        - Related local detail family:
          - `/use-cases/:id`
          - `/use-cases/:id/:slug`
      - [`/demo/aip`](https://stage.querypie.ai/demo/aip)
        - Type: public redirect-backed entrypoint
        - Current destination: `https://www.querypie.com/ja/features/demo?category=aip-features`
        - Related local detail family:
          - `/demo/aip/:id`
          - `/demo/aip/:id/:slug`
      - [`/demo/acp`](https://stage.querypie.ai/demo/acp)
        - Type: public redirect-backed entrypoint
        - Current destination: `https://www.querypie.com/ja/features/demo?category=acp-features`
        - Related local detail family:
          - `/demo/acp/:id`
          - `/demo/acp/:id/:slug`
    - Resources
      - [`/resources`](https://stage.querypie.ai/resources)
        - Type: public redirect-backed entrypoint
        - Current destination: `https://www.querypie.com/ja/features/documentation?category=all`
      - [`/introduction-deck`](https://stage.querypie.ai/introduction-deck)
        - Type: public redirect-backed entrypoint
        - Current destination: `https://www.querypie.com/ja/features/documentation?category=introduction-deck`
      - [`/glossary`](https://stage.querypie.ai/glossary)
        - Type: public redirect-backed entrypoint
        - Current destination: `https://www.querypie.com/ja/features/documentation?category=glossary`
      - [`/manuals`](https://stage.querypie.ai/manuals)
        - Type: public redirect-backed entrypoint
        - Current destination: `https://www.querypie.com/ja/features/documentation?category=manual`
      - [`/whitepapers`](https://stage.querypie.ai/whitepapers)
        - Type: public local page
        - Title: `ホワイトペーパー | QueryPie AI`
        - Related local detail family:
          - `/whitepapers/:id`
          - `/whitepapers/:id/:slug`
      - [`/blog`](https://stage.querypie.ai/blog)
        - Type: public local page
        - Title: `ブログ | QueryPie AI`
        - Related local detail family:
          - `/blog/:id`
          - `/blog/:id/:slug`
    - Company
      - [`/about-us`](https://stage.querypie.ai/about-us)
        - Type: public redirect-backed entrypoint
        - Current destination: `https://www.querypie.com/ja/company/about-us`
      - [`/certifications`](https://stage.querypie.ai/certifications)
        - Type: public redirect-backed entrypoint
        - Current destination: `https://www.querypie.com/ja/company/certifications`
      - [`/news`](https://stage.querypie.ai/news)
        - Type: public redirect-backed list entrypoint
        - Current destination: `https://www.querypie.com/ja/company/news`
        - Related local detail family:
          - `/news/:id`
          - `/news/:id/:slug`
      - [`/contact-us`](https://stage.querypie.ai/contact-us)
        - Type: public local page
        - Title: `お問い合わせ | QueryPie AI`
        - Related submit endpoint:
          - `/contact-us/submit` (form backend endpoint, not a content page)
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

## Local public content-detail families outside the visible top-level IA

- `/use-cases/:id` -> redirects to `/use-cases/:id/:slug`
- `/use-cases/:id/:slug`
  - Type: local canonical MDX-backed detail route family
  - Parent IA entrypoint in navigation: `/demo/use-cases` (redirect-backed public list entry)
- `/demo/aip/:id` -> redirects to `/demo/aip/:id/:slug`
- `/demo/aip/:id/:slug`
  - Type: local canonical MDX-backed detail route family
  - Parent IA entrypoint in navigation: `/demo/aip` (redirect-backed public list entry)
- `/demo/acp/:id` -> redirects to `/demo/acp/:id/:slug`
- `/demo/acp/:id/:slug`
  - Type: local canonical MDX-backed detail route family
  - Parent IA entrypoint in navigation: `/demo/acp` (redirect-backed public list entry)
- `/news/:id` -> redirects to `/news/:id/:slug`
- `/news/:id/:slug`
  - Type: local canonical MDX-backed detail route family
  - Public list entrypoint remains redirect-backed at `/news`
- `/events/:id` -> redirects to `/events/:id/:slug`
- `/events/:id/:slug`
  - Type: local event detail route family
  - Public list page `/events` exists in code but is launch-gated and returns `notFound()` unless explicitly unblocked

## Preview / local-only IA surfaces

- Company preview pages
  - [`/t/about-us`](https://stage.querypie.ai/t/about-us)
    - Type: local preview page
    - Title: `会社概要 | QueryPie AI`
  - [`/t/certifications`](https://stage.querypie.ai/t/certifications)
    - Type: local preview page
    - Title: `認証 | QueryPie AI`
  - [`/t/news`](https://stage.querypie.ai/t/news)
    - Type: local preview/local-list page
    - Title: `ニュース | QueryPie AI`
- Services preview pages
  - [`/t/services/aip`](https://stage.querypie.ai/t/services/aip)
    - Title: `QueryPie AIプラットフォーム (AIP) | QueryPie AI`
  - [`/t/services/acp`](https://stage.querypie.ai/t/services/acp)
    - Title: `QueryPie アクセス制御プラットフォーム (ACP) | QueryPie AI`
  - [`/t/services/fde`](https://stage.querypie.ai/t/services/fde)
    - Title: `QueryPie AIP：あなたのためのAI変革エキスパート | QueryPie AI`
- Demo preview pages
  - [`/t/demo/aip`](https://stage.querypie.ai/t/demo/aip)
    - Title: `AIP機能 | QueryPie AI`
  - [`/t/demo/acp`](https://stage.querypie.ai/t/demo/acp)
    - Title: `ACP機能 | QueryPie AI`
  - [`/t/use-cases`](https://stage.querypie.ai/t/use-cases)
    - Title: `活用事例 | QueryPie AI`
  - [`/t/events`](https://stage.querypie.ai/t/events)
    - Title: `イベント | QueryPie AI`

## Launch-gated or intentionally excluded from the main public IA

- [`/events`](https://stage.querypie.ai/events)
  - Local page exists in code with title `イベント | QueryPie AI`
  - Current implementation returns `notFound()` unless an `unblock` query is supplied
  - Do not treat this as a normal public list page in the current IA
- Internal-only pages present in code but excluded from website IA
  - `/internal/mdx-list-demo`
  - `/internal/whitepaper-gating-demo`
  - `/pricing/calculator`
- Runtime support routes excluded from website IA
  - `/ja/*` compatibility redirect route
  - `/[...missing]` runtime missing-path redirect / 404 handler
  - `/api/*`

## Related inventory pages

- [[WhitePapers]] — whitepaper implementation and route behavior inventory
- [[Events]] — event implementation and route behavior inventory
- [[Blog]] — blog implementation and route behavior inventory
