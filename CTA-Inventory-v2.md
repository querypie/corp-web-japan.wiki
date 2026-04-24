# CTA Inventory v2

Last updated from latest `origin/main` of `querypie/corp-web-japan`.
Source-of-truth commit: `c60d6f0` (`Refine staging CTA targets and centralize PR 81 link constants (#81)`).
Existing `CTA-Inventory` was left unchanged. This page was created as a new inventory.

## Inventory scope

This page inventories page-specific user-facing CTA buttons and CTA-like primary links on the public Japan site.
- Current link: the link currently implemented on latest `origin/main`

Scope rules:
- Shared CTAs are out of scope for this document. Do not inventory header, footer, or globally reused floating CTA entries here.
- Focus only on page-specific CTAs and page-specific CTA-like primary links.

Conventions:
- Internal site routes use `https://stage.querypie.ai` as the representative production base URL.
- When a current link is a local endpoint such as `/contact-us` or `/services/aip`, it is listed as implemented on latest `main` even if that endpoint immediately 307-redirects to `querypie.com/ja`.
- `Events` is currently hidden on latest `main` unless `?unblock` is present, but its CTA-like links are listed for completeness.
- `/demo/use-cases` is no longer a local content page on latest `main`; it is now a redirect endpoint.

## Home ([`/`](https://stage.querypie.ai/))

Note:
- `Target link` was removed from this document. Comments retain relevant Chikako guidance where useful.
- Live check on `querypie.com/ja/company/contact-us` confirmed query-based prefill support using stable keys from the corp-web-app implementation, such as `?inquiry=demo-request`, `?inquiry=ai-consulting`, and `?inquiry=download`.

| Section | CTA name | Korean translation | Current link | Comments |
| --- | --- | --- | --- | --- |
| Hero | お問い合わせ | 문의하기 | [/contact-us?inquiry=ai-consulting](https://stage.querypie.ai/contact-us?inquiry=ai-consulting) | Visible in the hero CTA row |
| Hero | 資料をダウンロード | 자료 다운로드 | [/features/documentation/aip-introduction-download](https://www.querypie.com/ja/features/documentation/aip-introduction-download) | Visible in the hero CTA row |
| Solution branch cards | 社内業務効率化の進め方を見る | 사내 업무 효율화 진행 방식을 보기 | [/solutions/ai-crew](https://stage.querypie.ai/solutions/ai-crew) | Visible on the AI Crew solution card |
| Solution branch cards | 自社サービスAI化の進め方を見る | 자사 서비스 AI화 진행 방식을 보기 | [/solutions/ai-dashi](https://stage.querypie.ai/solutions/ai-dashi) | Visible on the AI Dashi solution card |
| Roadmap solution cards | 社内業務効率化の進め方を見る | 사내 업무 효율화 진행 방식을 보기 | [/solutions/ai-crew](https://stage.querypie.ai/solutions/ai-crew) | Visible on the AI Crew roadmap card |
| Roadmap solution cards | 自社サービスAI化の進め方を見る | 자사 서비스 AI화 진행 방식을 보기 | [/solutions/ai-dashi](https://stage.querypie.ai/solutions/ai-dashi) | Visible on the AI Dashi roadmap card |
| Security & Compliance | セキュリティ・コンプライアンス（Trust Center）の詳細を見る | 보안 및 컴플라이언스(Trust Center) 자세히 보기 | [/](https://trust.querypie.com/) | Visible below the certification cards |
| White Paper downloads | 無料ダウンロード | 무료 다운로드 | [/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan) | Visible on the whitepaper card for `なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか` |
| White Paper downloads | 無料ダウンロード | 무료 다운로드 | [/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution) | Visible on the whitepaper card for `SaaSの終焉か、進化か` |
| Final CTA | デモを依頼 | 데모 요청하기 | [/contact-us?inquiry=demo-request](https://stage.querypie.ai/contact-us?inquiry=demo-request) | Visible in the final CTA action row; Chikako comment requests Inquiry Type `デモを依頼` |
| Final CTA | 資料をダウンロード | 자료 다운로드 | [/features/documentation/aip-introduction-download](https://www.querypie.com/ja/features/documentation/aip-introduction-download) | Visible in the final CTA action row |
| Final CTA | 導入について相談する | 도입에 대해 상담하기 | [/contact-us?inquiry=ai-consulting](https://stage.querypie.ai/contact-us?inquiry=ai-consulting) | Visible in the final CTA action row; Chikako comment requests Inquiry Type `AI導入・活用について相談` |

## AI Crew ([`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew))

| Section | CTA name | Korean translation | Current link | Comments |
| --- | --- | --- | --- | --- |
| Hero | 業務に合うAI活用を相談する | 업무에 맞는 AI 활용을 상담하기 | [/contact-us?inquiry=ai-consulting&product=ai-crew](https://stage.querypie.ai/contact-us?inquiry=ai-consulting&product=ai-crew) | Visible in the hero CTA row; current main now prefills Inquiry Type and product for AI Crew |
| Hero | 活用事例を見る | 활용 사례 보기 | [#use-cases](https://stage.querypie.ai/solutions/ai-crew#use-cases) | Visible in the hero CTA row |
| White Paper CTA | ホワイトペーパーを読む | 화이트페이퍼 읽기 | [/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan) | Visible in the highlighted whitepaper CTA block |
| Use Cases card - SEO分析 | 詳しく見る | 자세히 보기 | [/features/demo/use-cases/29/seo-analyst](https://www.querypie.com/ja/features/demo/use-cases/29/seo-analyst) | Visible on the SEO分析 card |
| Use Cases card - 見積業務 / 見積分析 tab | 詳しく見る | 자세히 보기 | [/features/demo/use-cases/28/quotation-analyze-ai-agent](https://www.querypie.com/ja/features/demo/use-cases/28/quotation-analyze-ai-agent) | Visible on the quotation card default tab |
| Use Cases card - 見積業務 / 見積書作成 tab | 詳しく見る | 자세히 보기 | [/features/demo/use-cases/27/quotation-ai-agent](https://www.querypie.com/ja/features/demo/use-cases/27/quotation-ai-agent) | In the quotation card alternate tab; currently hidden until the second tab is selected |
| Use Cases card - 開発インサイト | 詳しく見る | 자세히 보기 | [/features/demo/use-cases/16/dev-insight-ai-agent](https://www.querypie.com/ja/features/demo/use-cases/16/dev-insight-ai-agent) | Visible on the 開発インサイト card |
| Use Cases card - データ分析 | 詳しく見る | 자세히 보기 | [/features/demo/use-cases/7/data-analytics-agent](https://www.querypie.com/ja/features/demo/use-cases/7/data-analytics-agent) | Visible on the データ分析 card |
| Use Cases footer | すべての活用事例を見る | 모든 활용 사례 보기 | [/demo/use-cases](https://stage.querypie.ai/demo/use-cases) | Visible below the use-case cards; local redirect endpoint to `https://www.querypie.com/ja/features/demo?category=use-cases` |
| Use Cases footer | 業務に合うAI活用を相談する | 업무에 맞는 AI 활용을 상담하기 | [/contact-us?inquiry=ai-consulting&product=ai-crew](https://stage.querypie.ai/contact-us?inquiry=ai-consulting&product=ai-crew) | Visible below the use-case cards |
| Process CTA card | 進め方を相談する | 진행 방식을 상담하기 | [/contact-us?inquiry=ai-consulting&product=ai-crew](https://stage.querypie.ai/contact-us?inquiry=ai-consulting&product=ai-crew) | Visible in the final process card; current main now prefills Inquiry Type and product for AI Crew |
| Process CTA card | 活用事例を見る | 활용 사례 보기 | [#use-cases](https://stage.querypie.ai/solutions/ai-crew#use-cases) | Visible in the final process card |
| Contact CTA panel | 業務に合うAI活用を相談する | 업무에 맞는 AI 활용을 상담하기 | [/contact-us?inquiry=ai-consulting&product=ai-crew](https://stage.querypie.ai/contact-us?inquiry=ai-consulting&product=ai-crew) | Visible in the contact CTA panel |
| Contact CTA panel | 活用事例を見る | 활용 사례 보기 | [#use-cases](https://stage.querypie.ai/solutions/ai-crew#use-cases) | Visible in the contact CTA panel |
| Partner CTA panel | 自社サービスAI化の進め方を見る | 자사 서비스 AI화 진행 방식을 보기 | [/solutions/ai-dashi](https://stage.querypie.ai/solutions/ai-dashi) | Visible in the partner CTA panel below the contact CTA panel |

## AI Dashi ([`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi))

| Section | CTA name | Korean translation | Current link | Comments |
| --- | --- | --- | --- | --- |
| Hero | 無料で導入相談・お見積り | 무료 도입 상담 및 견적 요청 | [/contact-us?inquiry=ai-consulting&product=ai-dashi](https://stage.querypie.ai/contact-us?inquiry=ai-consulting&product=ai-dashi) | Visible in the hero CTA row |
| Hero | 資料をダウンロード | 자료 다운로드 | [/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution) | Visible in the hero CTA row |
| White Paper section | 無料ダウンロード | 무료 다운로드 | [/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution) | Visible on the SaaS whitepaper card |
| FAQ accordion answer | お問い合わせ | 문의하기 | [/contact-us?inquiry=ai-consulting&product=ai-dashi](https://stage.querypie.ai/contact-us?inquiry=ai-consulting&product=ai-dashi) | In the FAQ accordion answer area; currently hidden because all FAQ items start collapsed by default |
| Final CTA | 無料で導入相談・お見積もりをする | 무료로 도입 상담 및 견적 요청하기 | [/contact-us?inquiry=ai-consulting&product=ai-dashi](https://stage.querypie.ai/contact-us?inquiry=ai-consulting&product=ai-dashi) | Visible in the final CTA section |

## Use Cases endpoint ([`/demo/use-cases`](https://stage.querypie.ai/demo/use-cases))

Latest `main` no longer contains a dedicated local `page.tsx` for this route. The route is now a redirect endpoint.

| Section | CTA name | Korean translation | Current link | Comments |
| --- | --- | --- | --- | --- |
| Route redirect | ユースケース / 活用事例 | 유스케이스 / 활용 사례 | [/demo/use-cases](https://stage.querypie.ai/demo/use-cases) | 307-redirects to [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) |

## Blog ([`/blog`](https://stage.querypie.ai/blog))

No dedicated CTA buttons on the page body.

CTA-like navigation / links:

| Section | CTA name | Korean translation | Current link | Notes |
| --- | --- | --- | --- | --- |
| Sidebar navigation | 全て | 전체 | [/resources](https://stage.querypie.ai/resources) | Visible in the category sidebar |
| Sidebar navigation | 紹介資料 | 소개 자료 | [/introduction-deck](https://stage.querypie.ai/introduction-deck) | Visible in the category sidebar |
| Sidebar navigation | 用語集 | 용어집 | [/glossary](https://stage.querypie.ai/glossary) | Visible in the category sidebar |
| Sidebar navigation | マニュアル | 매뉴얼 | [/manuals](https://stage.querypie.ai/manuals) | Visible in the category sidebar |
| Sidebar navigation | ホワイトペーパー | 화이트페이퍼 | [/whitepapers](https://stage.querypie.ai/whitepapers) | Visible in the category sidebar |
| Sidebar navigation | ブログ | 블로그 | [/blog](https://stage.querypie.ai/blog) | Visible in the category sidebar as the active item |
| Card list | AIセキュリティ脅威マップ2026｜CxOが備えるべき7つの攻撃ベクトルと実務対策フレームワーク | AI 보안 위협 맵 2026 | [/features/documentation/blog/28/ai-security-threat-map-2026-cxo](https://www.querypie.com/ja/features/documentation/blog/28/ai-security-threat-map-2026-cxo) | Visible as the first blog card link |
| Card list | 【2026年最新】シャドーAIリスクの全貌｜情報漏洩・コンプライアンス違反を防ぐCxOの5つの対策 | 섀도우 AI 리스크 개요 | [/features/documentation/blog/27/shadow-ai-risk-cxo-countermeasures](https://www.querypie.com/ja/features/documentation/blog/27/shadow-ai-risk-cxo-countermeasures) | Visible as the second blog card link |
| Card list | QueryPie AI、株式会社テラスカイと協業しAIエージェント「mitoco Buddy」を発表 | QueryPie AI, 테라스카이 협업 발표 | [/features/documentation/blog/25/terrasky-mitoco-buddy](https://www.querypie.com/ja/features/documentation/blog/25/terrasky-mitoco-buddy) | Visible as the third blog card link |
| Card list | 株式会社ペイロールとQueryPieがAIセキュリティ分野で技術提携 | 페이로ール과 QueryPie 기술 제휴 | [/features/documentation/blog/23/querypie-payroll-partnership](https://www.querypie.com/ja/features/documentation/blog/23/querypie-payroll-partnership) | Visible as the fourth blog card link |
| Card list | AIはどこまで信じていいのか？Replit事件から振り返るAIエージェントセキュリティの現実 | AI 에이전트 보안 현실 | [/features/documentation/blog/22/ai-agent-security-replit-case](https://www.querypie.com/ja/features/documentation/blog/22/ai-agent-security-replit-case) | Visible as the fifth blog card link |
| Card list | AIが命令を聞かなかった：なぜAI Red Teamingが必要なのか | 왜 AI 레드티밍이 필요한가 | [/features/documentation/blog/21/why-we-need-ai-red-teaming](https://www.querypie.com/ja/features/documentation/blog/21/why-we-need-ai-red-teaming) | Visible as the sixth blog card link |

## Whitepapers ([`/whitepapers`](https://stage.querypie.ai/whitepapers))

No dedicated CTA buttons on the page body.

CTA-like navigation / links:

| Section | CTA name | Korean translation | Current link | Notes |
| --- | --- | --- | --- | --- |
| Sidebar navigation | 全て | 전체 | [/resources](https://stage.querypie.ai/resources) | Visible in the category sidebar |
| Sidebar navigation | 紹介資料 | 소개 자료 | [/introduction-deck](https://stage.querypie.ai/introduction-deck) | Visible in the category sidebar |
| Sidebar navigation | 用語集 | 용어집 | [/glossary](https://stage.querypie.ai/glossary) | Visible in the category sidebar |
| Sidebar navigation | マニュアル | 매뉴얼 | [/manuals](https://stage.querypie.ai/manuals) | Visible in the category sidebar |
| Sidebar navigation | ホワイトペーパー | 화이트페이퍼 | [/whitepapers](https://stage.querypie.ai/whitepapers) | Visible in the category sidebar as the active item |
| Sidebar navigation | ブログ | 블로그 | [/blog](https://stage.querypie.ai/blog) | Visible in the category sidebar |
| Card list | AIエージェント時代のガードレール設計（2026年版）── 前編：思想・設計編 | AI 에이전트 시대의 가드레일 설계 | [/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026](https://www.querypie.com/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026) | Visible as the first whitepaper card link |
| Card list | コード生成およびAgentic RAGタスクを中心とした特定ドメインのためのLLM比較評価【前編】 | 코드 생성 및 Agentic RAG LLM 비교 평가 | [/features/documentation/white-paper/26/llm-evaluation-agentic-rag-part1](https://www.querypie.com/ja/features/documentation/white-paper/26/llm-evaluation-agentic-rag-part1) | Visible as the second whitepaper card link |
| Card list | なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか | 왜 지금 일본 기업이 AI 트랜스포메이션에 나서야 하는가 | [/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan) | Visible as the third whitepaper card link |
| Card list | RAG 2.0 セキュリティ – Microsoft・Metaの戦略、QueryPieが繋ぐ | RAG 2.0 보안 | [/features/documentation/white-paper/23/rag-security-querypie-builds-the-bridge](https://www.querypie.com/ja/features/documentation/white-paper/23/rag-security-querypie-builds-the-bridge) | Visible as the fourth whitepaper card link |
| Card list | MCPとAIエージェントが対決：あなたの設計は安全か？ | MCP와 AI 에이전트 설계 안전성 | [/features/documentation/white-paper/22/your-architect-vs-ai-agents](https://www.querypie.com/ja/features/documentation/white-paper/22/your-architect-vs-ai-agents) | Visible as the fifth whitepaper card link |
| Card list | コードは止まり、エージェントが動く – AgentSecOpsの時代へ | AgentSecOps의 시대 | [/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops](https://www.querypie.com/ja/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops) | Visible as the sixth whitepaper card link |

## Events ([`/events`](https://stage.querypie.ai/events))

Latest `main` currently returns `notFound()` unless the `unblock` query parameter is present.

When exposed, the page has no dedicated CTA buttons on the page body.

CTA-like navigation / links:

| Section | CTA name | Korean translation | Current link | Notes |
| --- | --- | --- | --- | --- |
| Sidebar navigation | 全て | 전체 | [/resources](https://stage.querypie.ai/resources) | In the `Events` resource page sidebar navigation; currently hidden because `/events` returns `notFound()` unless `?unblock` is present |
| Sidebar navigation | 紹介資料 | 소개 자료 | [/introduction-deck](https://stage.querypie.ai/introduction-deck) | In the `Events` resource page sidebar navigation; currently hidden because `/events` returns `notFound()` unless `?unblock` is present |
| Sidebar navigation | 用語集 | 용어집 | [/glossary](https://stage.querypie.ai/glossary) | In the `Events` resource page sidebar navigation; currently hidden because `/events` returns `notFound()` unless `?unblock` is present |
| Sidebar navigation | マニュアル | 매뉴얼 | [/manuals](https://stage.querypie.ai/manuals) | In the `Events` resource page sidebar navigation; currently hidden because `/events` returns `notFound()` unless `?unblock` is present |
| Sidebar navigation | ホワイトペーパー | 화이트페이퍼 | [/whitepapers](https://stage.querypie.ai/whitepapers) | In the `Events` resource page sidebar navigation; currently hidden because `/events` returns `notFound()` unless `?unblock` is present |
| Sidebar navigation | ブログ | 블로그 | [/blog](https://stage.querypie.ai/blog) | In the `Events` resource page sidebar navigation; currently hidden because `/events` returns `notFound()` unless `?unblock` is present |
| Card list | 【ウェビナー】AIエージェント導入の現場から──失敗しない進め方と組織変革のリアル | AI 에이전트 도입 웨비나 | [/posts/event/1](https://stage.querypie.ai/posts/event/1) | In the `Events` resource page card list; currently hidden because `/events` returns `notFound()` unless `?unblock` is present |
| Card list | 【オンラインセミナー】企業AIのセキュリティ設計入門──ゼロトラストとRAGの組み合わせ | 기업 AI 보안 설계 입문 세미나 | [/posts/event/2](https://stage.querypie.ai/posts/event/2) | In the `Events` resource page card list; currently hidden because `/events` returns `notFound()` unless `?unblock` is present |
| Card list | 【東京開催】QueryPie AI Summit 2026──AIガバナンスと競争優位の新地平 | QueryPie AI Summit 2026 | [/posts/event/3](https://stage.querypie.ai/posts/event/3) | In the `Events` resource page card list; currently hidden because `/events` returns `notFound()` unless `?unblock` is present |
| Card list | 【ハンズオン】AIP×MCP実践ワークショップ──エージェントを30分で動かす | AIP×MCP 핸즈온 워크숍 | [/posts/event/4](https://stage.querypie.ai/posts/event/4) | In the `Events` resource page card list; currently hidden because `/events` returns `notFound()` unless `?unblock` is present |
| Card list | 【ウェビナー録画】SaaSベンダー向けAI出汁活用戦略──自社プロダクトにAIを組み込む方法 | SaaS 벤더용 AI Dashi 전략 | [/posts/event/5](https://stage.querypie.ai/posts/event/5) | In the `Events` resource page card list; currently hidden because `/events` returns `notFound()` unless `?unblock` is present |
| Card list | 【大阪開催】関西AI実践ミートアップ Vol.3──現場エンジニアが語るLLMの本音 | 간사이 AI 실천 밋업 Vol.3 | [/posts/event/6](https://stage.querypie.ai/posts/event/6) | In the `Events` resource page card list; currently hidden because `/events` returns `notFound()` unless `?unblock` is present |

## Event post detail ([`/posts/[category]/[slug]`](https://stage.querypie.ai/posts/%5Bcategory%5D/%5Bslug%5D))

Currently used for local event posts on latest `main`.

| Section | CTA name | Korean translation | Current link | Comments |
| --- | --- | --- | --- | --- |
| Sidebar contact CTA | 今すぐお問い合わせ | 지금 바로 문의하기 | [#contact](https://stage.querypie.ai/posts/%5Bcategory%5D/%5Bslug%5D#contact) | Visible in the sidebar CTA box; note that no `id="contact"` is defined within the event post route content, so this relative anchor has no local target in the current implementation |
| Sidebar related content | Each related content card title | 각 관련 콘텐츠 카드 제목 | Each card uses its parsed `relatedItems[].href` value | Per-post dynamic related content links rendered in the sidebar list |

## Source files checked

- `src/app/page.tsx`
- `src/app/solutions/ai-crew/page.tsx`
- `src/app/solutions/ai-dashi/page.tsx`
- `src/app/demo/use-cases/route.ts`
- `src/app/blog/page.tsx`
- `src/app/whitepapers/page.tsx`
- `src/app/events/page.tsx`
- `src/app/posts/[category]/[slug]/page.tsx`
- `src/app/about-us/route.ts`
- `src/app/certifications/route.ts`
- `src/app/contact-us/route.ts`
- `src/app/demo/acp/route.ts`
- `src/app/demo/aip/route.ts`
- `src/app/glossary/route.ts`
- `src/app/introduction-deck/route.ts`
- `src/app/manuals/route.ts`
- `src/app/news/route.ts`
- `src/app/resources/route.ts`
- `src/app/cookie-preference/route.ts`
- `src/app/terms-of-service/route.ts`
- `src/app/privacy-policy/route.ts`
- `src/app/eula/route.ts`
- `src/app/services/acp/route.ts`
- `src/app/services/aip/route.ts`
- `src/app/services/fde/route.ts`
- `src/content/top-page.ts`
- `src/content/ai-dashi-links.ts`
- `src/content/home.ts`
- `src/content/whitepapers.ts`
- `src/content/resources/blog.ts`
- `src/content/resources/events.ts`
- `src/lib/resource-posts.ts`
- `src/components/sections/top-page-sections.tsx`
- `src/components/sections/home-page-sections.tsx`
- `src/components/sections/use-case-showcase.tsx`
- `src/components/sections/ai-crew-floating-guide.tsx`
- `src/components/sections/resource-page.tsx`
- `src/components/sections/resource-post-page.tsx`
- `src/components/sections/ai-dashi-faq.tsx`
