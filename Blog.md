# Blog

## Implementation status

- Implemented: yes
- Blog index route: `/blog`
- Blog detail route: `/posts/blog/{slug}` via `/posts/[category]/[slug]`
- Detail pages are generated from HTML source files under `content/source-posts/blog/`
- Blog index cards are driven separately by `src/content/resources.ts` (`blogItems`)

## Relevant code

- `src/app/blog/page.tsx`
- `src/app/posts/[category]/[slug]/page.tsx`
- `src/lib/resource-posts.ts`
- `src/components/sections/resource-page.tsx`
- `src/components/sections/resource-post-page.tsx`
- `src/content/resources.ts`

## How content is stored and exposed

1. Raw blog post source is stored as HTML files in `content/source-posts/blog/*.html`.
2. `listResourcePostParams()` in `src/lib/resource-posts.ts` reads those filenames and builds the slug list for static generation.
3. `/posts/[category]/[slug]` reads the corresponding HTML file and parses title, description, date, author, hero image, body HTML, gating blocks, and related items.
4. `ResourcePostPage` renders the parsed blog content.
5. Separately, `/blog` reads `blogItems` from `src/content/resources.ts` to decide which posts appear in the visible blog index.

## Blog index content list

- [AIセキュリティ脅威マップ2026｜CxOが備えるべき7つの攻撃ベクトルと実務対策フレームワーク](https://stage.querypie.ai/posts/blog/b-001)
- [【2026年最新】シャドーAIリスクの全貌｜情報漏洩・コンプライアンス違反を防ぐCxOの5つの対策](https://stage.querypie.ai/posts/blog/b-002)
- [QueryPie AI、株式会社テラスカイと協業しAIエージェント「mitoco Buddy」を発表](https://stage.querypie.ai/posts/blog/b-010)
- [株式会社ペイロールとQueryPieがAIセキュリティ分野で技術提携](https://stage.querypie.ai/posts/blog/b-003)
- [AIはどこまで信じていいのか？Replit事件から振り返るAIエージェントセキュリティの現実](https://stage.querypie.ai/posts/blog/b-004)
- [AIが命令を聞かなかった：なぜAI Red Teamingが必要なのか](https://stage.querypie.ai/posts/blog/b-005)

## Blog source files currently present

- `content/source-posts/blog/b-001.html`
- `content/source-posts/blog/b-002.html`
- `content/source-posts/blog/b-003.html`
- `content/source-posts/blog/b-004.html`
- `content/source-posts/blog/b-005.html`
- `content/source-posts/blog/b-009.html`
- `content/source-posts/blog/b-010.html`

## Mismatch check

- Blog index items in `blogItems`: 6
- Blog HTML source files (excluding templates): 7
- HTML files present but not listed in `/blog`:
  - `b-009` — テラスカイ社のMCP対応AIプラットフォーム 「mitoco Buddy」が正式ローンチ (https://stage.querypie.ai/posts/blog/b-009)
