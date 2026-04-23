# Links

## Writing guidelines

- This page must reflect the latest `origin/main` implementation of `corp-web-japan`, not an in-progress feature branch.
- Document only links and interactive navigation behavior that are actually implemented in the live code.
- Use the current source of truth in this order:
  - `src/components/layout/site-header.tsx`
  - `src/components/layout/site-footer.tsx`
  - route files under `src/app/**/page.tsx`
  - referenced content files such as `src/content/top-page.ts`, `src/content/home.ts`, `src/content/resources/blog.ts`, and `src/content/whitepapers.ts`
- Record internal links with full stage URLs based on `https://stage.querypie.ai`.
- Record external links with their full destination URL.
- If an item opens, closes, expands, filters, scrolls, switches tabs, or zooms in place, describe it as an in-place interaction and note that it has no destination URL.
- If a route exists in code but currently returns `notFound()` or is intentionally excluded from shared navigation, document that in the route policy section instead of listing it as a normal destination.
- For resource hubs, document both the shared sidebar links and the card destinations configured in structured content.

Base URL: https://stage.querypie.ai
Reference repo revision: `origin/main` @ `c48bef2` (`Fix AI Dashi value diagram (#51)`)

## Common — Header / GNB
- Logo — internal link — https://stage.querypie.ai/
- サービス — menu toggle — opens/closes in place; no destination
  - AIプラットフォーム｜AIP — external link — https://www.querypie.com/ja/solutions/aip
  - アクセス制御プラットフォーム｜ACP — external link — https://www.querypie.com/ja/solutions/acp
  - AI専門家伴走支援｜FDE — external link — https://www.querypie.com/ja/solutions/aip/fde-services
- ソリューション — menu toggle — opens/closes in place; no destination
  - 社内業務効率化｜AI Crew — internal link — https://stage.querypie.ai/solutions/ai-crew
  - 自社サービスAI化｜AI Dashi — internal link — https://stage.querypie.ai/solutions/ai-dashi
- デモ — menu toggle — opens/closes in place; no destination
  - ユースケース — external link — https://www.querypie.com/ja/features/demo?category=use-cases
  - AIP機能 — external link — https://www.querypie.com/ja/features/demo?category=aip-features
  - ACP機能 — external link — https://www.querypie.com/ja/features/demo?category=acp-features
- リソース — menu toggle — opens/closes in place; no destination
  - 紹介資料 — external link — https://www.querypie.com/features/ja/documentation?category=introduction-deck
  - 用語集 — external link — https://www.querypie.com/ja/features/documentation?category=glossary
  - マニュアル — external link — https://www.querypie.com/ja/features/documentation?category=manual
  - ホワイトペーパー — internal link — https://stage.querypie.ai/whitepapers
  - ブログ — internal link — https://stage.querypie.ai/blog
- 会社情報 — menu toggle — opens/closes in place; no destination
  - 私たちについて — external link — https://www.querypie.com/ja/company/about-us
  - 認証情報 — external link — https://www.querypie.com/ja/company/certifications
  - ニュース — external link — https://www.querypie.com/ja/company/news
  - お問い合わせ — external link — https://www.querypie.com/ja/company/contact-us
- Header CTA: お問い合わせ — external link — https://www.querypie.com/ja/company/contact-us
- Backdrop close button — dismiss action — closes open menu in place; no destination

## Common — Footer
- Social: LinkedIn — external link — https://kr.linkedin.com/company/querypie-01
- Social: YouTube — external link — https://www.youtube.com/@querypie
- Social: X — external link — https://x.com/querypie
- Social: Facebook — external link — https://www.facebook.com/querypie
- Social: Instagram — external link — https://www.instagram.com/querypie.ai/
- サービス > AIプラットフォーム｜AIP — external link — https://www.querypie.com/ja/solutions/aip
- サービス > アクセス制御プラットフォーム｜ACP — external link — https://www.querypie.com/ja/solutions/acp
- サービス > AI専門家伴走支援｜FDE — external link — https://www.querypie.com/ja/solutions/aip/fde-services
- ソリューション > 社内業務効率化｜AI Crew — internal link — https://stage.querypie.ai/solutions/ai-crew
- ソリューション > 自社サービスAI化｜AI Dashi — internal link — https://stage.querypie.ai/solutions/ai-dashi
- デモ > 活用事例 — external link — https://www.querypie.com/ja/features/demo?category=use-cases
- デモ > AIP 機能 — external link — https://www.querypie.com/ja/features/demo?category=aip-features
- デモ > ACP 機能 — external link — https://www.querypie.com/ja/features/demo?category=acp-features
- リソース > 紹介資料 — external link — https://www.querypie.com/features/ja/documentation?category=introduction-deck
- リソース > 用語集 — external link — https://www.querypie.com/ja/features/documentation?category=glossary
- リソース > マニュアル — external link — https://www.querypie.com/ja/features/documentation?category=manual
- リソース > ホワイトペーパー — internal link — https://stage.querypie.ai/whitepapers
- リソース > ブログ — internal link — https://stage.querypie.ai/blog
- 会社情報 > 会社概要 — external link — https://www.querypie.com/ja/company/about-us
- 会社情報 > 認定・認証 — external link — https://www.querypie.com/ja/company/certifications
- 会社情報 > ニュース — external link — https://www.querypie.com/ja/company/news
- 会社情報 > お問い合わせ — external link — https://www.querypie.com/ja/company/contact-us
- Legal > Cookie設定 — external link — https://www.querypie.com/ja/cookie-preference
- Legal > 利用規約 — external link — https://www.querypie.com/ja/terms-of-service
- Legal > プライバシーポリシー — external link — https://www.querypie.com/ja/privacy-policy
- Legal > EULA — external link — https://www.querypie.com/ja/eula

## Home — /
- Floating CTA: 導入相談・デモ依頼 — in-page anchor — https://stage.querypie.ai/#contact
- Hero CTA: お問い合わせ — in-page anchor — https://stage.querypie.ai/#contact
- Hero CTA: 資料をダウンロード — in-page anchor — https://stage.querypie.ai/#download
- Solution card: 社内業務効率化の進め方を見る — internal link — https://stage.querypie.ai/solutions/ai-crew
- Solution card: 自社サービスAI化の進め方を見る — internal link — https://stage.querypie.ai/solutions/ai-dashi
- Roadmap tab: 社内業務効率化 — tab switch — switches content in place; no destination
- Roadmap tab: 自社サービスAI化 — tab switch — switches content in place; no destination
- Roadmap link card: 社内業務効率化の進め方を見る — internal link — https://stage.querypie.ai/solutions/ai-crew
- Roadmap link card: 自社サービスAI化の進め方を見る — internal link — https://stage.querypie.ai/solutions/ai-dashi
- Campaign CTA: 無料でダウンロードする — in-page anchor — https://stage.querypie.ai/#contact
- Security CTA: セキュリティ・コンプライアンス（Trust Center）の詳細を見る — external link — https://trust.querypie.com/
- Whitepaper card: なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか — external link — https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan
- Whitepaper card action: 目次を見る — expand/collapse action — toggles in place; no destination
- Whitepaper card CTA: 無料ダウンロード — external link — https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan
- Whitepaper card: SaaSの終焉か、進化か 〜AIエージェント時代にSaaS企業が取るべき戦略〜 — external link — https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution
- Whitepaper card action: 目次を見る — expand/collapse action — toggles in place; no destination
- Whitepaper card CTA: 無料ダウンロード — external link — https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution
- Final CTA: デモを依頼 — in-page anchor — https://stage.querypie.ai/#contact
- Final CTA: 資料をダウンロード — in-page anchor — https://stage.querypie.ai/#download
- Final CTA: 導入について相談する — in-page anchor — https://stage.querypie.ai/#contact

## AI Crew — /solutions/ai-crew
- Floating CTA: 導入相談・デモ依頼 — in-page anchor — https://stage.querypie.ai/solutions/ai-crew#contact
- Hero CTA: 業務に合うAI活用を相談する — in-page anchor — https://stage.querypie.ai/solutions/ai-crew#contact
- Hero CTA: 活用事例を見る — in-page anchor — https://stage.querypie.ai/solutions/ai-crew#roles
- Whitepaper CTA: ホワイトペーパーを読む — external link — https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan
- Use case cards — video modal trigger — opens YouTube modal in place; no destination
- Use case tab switches inside selected cards — in-place state switch — no destination
- Use case detail: SEO分析 — external link — https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst
- Use case detail: 見積分析 — external link — https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent
- Use case detail: 見積書作成 — external link — https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent
- Use case detail: 開発インサイト — external link — https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent
- Use case detail: データ分析 — external link — https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent
- Showcase CTA: すべての活用事例を見る — external link — https://www.querypie.ai/ja/features/demo?category=use-cases
- Showcase CTA: 業務に合うAI活用を相談する — in-page anchor — https://stage.querypie.ai/solutions/ai-crew#contact
- Process CTA: 進め方を相談する — in-page anchor — https://stage.querypie.ai/solutions/ai-crew#contact
- Process CTA: 活用事例を見る — external link — https://www.querypie.ai/ja/features/demo?category=use-cases
- Contact CTA: 業務に合うAI活用を相談する — in-page anchor — https://stage.querypie.ai/solutions/ai-crew#contact
- Contact CTA: 活用事例を見る — external link — https://www.querypie.ai/ja/features/demo?category=use-cases
- Partner CTA: 自社サービスAI化の進め方を見る — internal link — https://stage.querypie.ai/solutions/ai-dashi

## AI Dashi — /solutions/ai-dashi
- Floating CTA: 導入相談・デモ依頼 — in-page anchor — https://stage.querypie.ai/solutions/ai-dashi#ai-dashi-cta
- Hero CTA: 無料で導入相談・お見積り — in-page anchor — https://stage.querypie.ai/solutions/ai-dashi#ai-dashi-cta
- Hero CTA: 資料をダウンロード — internal link — https://stage.querypie.ai/whitepapers
- Value diagram — zoom action — opens expanded image modal in place; no destination
- Embedded whitepaper card: SaaSの終焉か、進化か 〜AIエージェント時代にSaaS企業が取るべき戦略〜 — external link — https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution
- Final CTA: 今すぐお問い合わせ — internal link to home contact section — https://stage.querypie.ai/#contact

## Use cases — /demo/use-cases
- Use case cards — video modal trigger — opens YouTube modal in place; no destination
- Use case tab switches inside selected cards — in-place state switch — no destination
- Use case detail: SEO分析 — external link — https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst
- Use case detail: 見積分析 — external link — https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent
- Use case detail: 見積書作成 — external link — https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent
- Use case detail: 開発インサイト — external link — https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent
- Use case detail: データ分析 — external link — https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent
- Showcase CTA: すべての活用事例を見る — external link — https://www.querypie.ai/ja/features/demo?category=use-cases
- Showcase CTA: 業務に合うAI活用を相談する — in-page anchor — https://stage.querypie.ai/demo/use-cases#contact
- Note link inside showcase note — external link — https://www.querypie.ai/ja/features/demo?category=use-cases

## Blog index — /blog
### Shared sidebar links
- 全て — external link — https://www.querypie.com/ja/features/documentation?category=all
- 紹介資料 — external link — https://www.querypie.com/features/ja/documentation?category=introduction-deck
- 用語集 — external link — https://www.querypie.com/ja/features/documentation?category=glossary
- マニュアル — external link — https://www.querypie.com/ja/features/documentation?category=manual
- ホワイトペーパー — internal link — https://stage.querypie.ai/whitepapers
- ブログ — internal link — https://stage.querypie.ai/blog

### Blog cards
- AIセキュリティ脅威マップ2026｜CxOが備えるべき7つの攻撃ベクトルと実務対策フレームワーク — external link — https://www.querypie.com/ja/features/documentation/blog/28/ai-security-threat-map-2026-cxo
- 【2026年最新】シャドーAIリスクの全貌｜情報漏洩・コンプライアンス違反を防ぐCxOの5つの対策 — external link — https://www.querypie.com/ja/features/documentation/blog/27/shadow-ai-risk-cxo-countermeasures
- QueryPie AI、株式会社テラスカイと協業しAIエージェント「mitoco Buddy」を発表 — external link — https://www.querypie.com/ja/features/documentation/blog/25/terrasky-mitoco-buddy
- 株式会社ペイロールとQueryPieがAIセキュリティ分野で技術提携 — external link — https://www.querypie.com/ja/features/documentation/blog/23/querypie-payroll-partnership
- AIはどこまで信じていいのか？Replit事件から振り返るAIエージェントセキュリティの現実 — external link — https://www.querypie.com/ja/features/documentation/blog/22/ai-agent-security-replit-case
- AIが命令を聞かなかった：なぜAI Red Teamingが必要なのか — external link — https://www.querypie.com/ja/features/documentation/blog/21/why-we-need-ai-red-teaming

## Whitepaper index — /whitepapers
### Shared sidebar links
- 全て — external link — https://www.querypie.com/ja/features/documentation?category=all
- 紹介資料 — external link — https://www.querypie.com/features/ja/documentation?category=introduction-deck
- 用語集 — external link — https://www.querypie.com/ja/features/documentation?category=glossary
- マニュアル — external link — https://www.querypie.com/ja/features/documentation?category=manual
- ホワイトペーパー — internal link — https://stage.querypie.ai/whitepapers
- ブログ — internal link — https://stage.querypie.ai/blog

### Whitepaper cards
- AIエージェント時代のガードレール設計（2026年版）── 前編：思想・設計編 — external link — https://www.querypie.com/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026
- コード生成およびAgentic RAGタスクを中心とした特定ドメインのためのLLM比較評価【前編】 — external link — https://www.querypie.com/ja/features/documentation/white-paper/26/llm-evaluation-agentic-rag-part1
- なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか — external link — https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan
- RAG 2.0 セキュリティ – Microsoft・Metaの戦略、QueryPieが繋ぐ — external link — https://www.querypie.com/ja/features/documentation/white-paper/23/rag-security-querypie-builds-the-bridge
- MCPとAIエージェントが対決：あなたの設計は安全か？ — external link — https://www.querypie.com/ja/features/documentation/white-paper/22/your-architect-vs-ai-agents
- コードは止まり、エージェントが動く – AgentSecOpsの時代へ — external link — https://www.querypie.com/ja/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops

## Route policy and excluded surfaces
- `/events` exists in `src/app/events/page.tsx` but currently returns `notFound()` and is not part of the user-facing navigation.
- `/pricing/calculator` exists in `src/app/pricing/calculator/page.tsx` but currently returns `notFound()`.
- Local resource detail route family exists at `/posts/[category]/[slug]`.
- Current static local resource post generation is limited to categories included in `STATIC_ROUTE_CATEGORIES` in `src/lib/resource-posts.ts`.
- Latest `origin/main` does not keep blog or whitepaper detail pages in local shared navigation. The local `/blog` and `/whitepapers` hubs link directly to external `querypie.com/ja` destinations for each card.
- If someone directly visits a non-static category under `/posts/[category]/[slug]`, the route returns `notFound()`.
