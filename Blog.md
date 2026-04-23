# Blog

## Implementation status

- Implemented: yes
- Blog index route: `/blog`
- Blog detail route: not implemented locally
- `/posts/blog/{slug}` is not a live blog detail surface on current `main`
- The shared posts route `src/app/posts/[category]/[slug]/page.tsx` only serves categories allowed by `isStaticResourcePostCategory()`
- On current `main`, `STATIC_ROUTE_CATEGORIES` in `src/lib/resource-posts.ts` is `['event']`, so `blog` requests under `/posts/...` return `notFound()`
- Blog index cards are sourced from `src/content/resources/blog.ts` and re-exported through `src/content/resources.ts`
- Each blog card links directly to the corresponding `querypie.com/ja` article URL
- There is currently no `content/source-posts/blog/` directory on `main`

## Relevant code

- `src/app/blog/page.tsx`
- `src/components/sections/resource-page.tsx`
- `src/content/resources/blog.ts`
- `src/content/resources.ts`
- `src/app/posts/[category]/[slug]/page.tsx`
- `src/lib/resource-posts.ts`
- `src/components/layout/site-header.tsx`
- `src/components/layout/site-footer.tsx`

## Current route behavior

Base URL (corp-web-japan): https://stage.querypie.ai/
Reference site: https://www.querypie.com/ja

- `https://stage.querypie.ai/blog`
  - Local index page implemented in `src/app/blog/page.tsx`
  - Metadata title: `ブログ | QueryPie AI`
  - Metadata description: `AI Staff に関する最新情報やインサイトをまとめたブログページです。`
  - Page title shown in the body: `ブログ`
  - Cards are rendered by the shared `ResourcePage` component
- `https://stage.querypie.ai/posts/blog/{slug}`
  - Not part of the current published route model for blog content
  - Requests fall through to `notFound()` because `blog` is not in `STATIC_ROUTE_CATEGORIES`

## Navigation exposure

- Header resource menu includes `ブログ` -> `/blog`
- Footer resource column includes `ブログ` -> `/blog`
- The `ResourcePage` sidebar keeps `ブログ` as the active local resource index and mixes it with external documentation links such as `紹介資料`, `用語集`, and `マニュアル`

## Current blog index items

- `/blog`
  - `AIセキュリティ脅威マップ2026｜CxOが備えるべき7つの攻撃ベクトルと実務対策フレームワーク`
    - querypie.com/ja: https://www.querypie.com/ja/features/documentation/blog/28/ai-security-threat-map-2026-cxo
    - Asset: `/assets/image/blog/28/thumbnail.png`
    - Date label: `2026年3月3日`
  - `【2026年最新】シャドーAIリスクの全貌｜情報漏洩・コンプライアンス違反を防ぐCxOの5つの対策`
    - querypie.com/ja: https://www.querypie.com/ja/features/documentation/blog/27/shadow-ai-risk-cxo-countermeasures
    - Asset: `/assets/image/blog/27/thumbnail.png`
    - Date label: `2026年2月20日`
  - `QueryPie AI、株式会社テラスカイと協業しAIエージェント「mitoco Buddy」を発表`
    - querypie.com/ja: https://www.querypie.com/ja/features/documentation/blog/25/terrasky-mitoco-buddy
    - Asset: `/assets/image/blog/25/thumbnail.png`
    - Date label: `2025年11月7日`
  - `株式会社ペイロールとQueryPieがAIセキュリティ分野で技術提携`
    - querypie.com/ja: https://www.querypie.com/ja/features/documentation/blog/23/querypie-payroll-partnership
    - Asset: `/assets/image/blog/23/thumbnail.png`
    - Date label: `2025年8月5日`
  - `AIはどこまで信じていいのか？Replit事件から振り返るAIエージェントセキュリティの現実`
    - querypie.com/ja: https://www.querypie.com/ja/features/documentation/blog/22/ai-agent-security-replit-case
    - Asset: `/assets/image/blog/22/thumbnail.png`
    - Date label: `2025年7月29日`
  - `AIが命令を聞かなかった：なぜAI Red Teamingが必要なのか`
    - querypie.com/ja: https://www.querypie.com/ja/features/documentation/blog/21/why-we-need-ai-red-teaming
    - Asset: `/assets/image/blog/21/thumbnail.png`
    - Date label: `2025年6月9日`

## Source-of-truth notes

- The visible blog list is not generated from local HTML posts.
- The authoritative blog card list is `src/content/resources/blog.ts`.
- The local `/blog` page is a curated index only.
- Individual blog article ownership currently lives on `querypie.com/ja`, not on local `/posts/blog/*` routes.
