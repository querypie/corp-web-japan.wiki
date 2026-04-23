# Links

## Writing guidelines

- This page documents implemented interactive links and navigation actions based on the latest `main` branch code.
- Base URL for internal links in this document: `https://stage.querypie.ai/`.
- Start from the Sitemap structure, then document shared navigation first and page-specific links second.
- Treat shared elements such as Header / GNB and Footer as separate common sections at the top of the page.
- For each page section, list only the links and interaction elements that are unique to that page’s own content.
- Record internal links with full stage URLs.
- Record external links with their full destination URL.
- If an item expands or collapses content in place, label it as `folded item` or `toggle action` and note that it has no destination.
- If an item switches tabs, slides, or filtered states in place, label it as `tab switch` or `state switch` and note that it has no destination.
- If an index page renders cards from structured content, document the card links as part of that index page section.
- If a route family exists in code but is intentionally excluded from the current site architecture, note that explicitly instead of listing it as a normal navigation destination.
- This document should be kept aligned with the latest `main` branch implementation, not with older wiki text or planning notes.

Base URL: https://stage.querypie.ai/

## Common — Header / GNB
- Logo — internal link — https://stage.querypie.ai/
- サービス — folded menu toggle — expands in place; no destination
  - AIプラットフォーム｜AIP — external link — https://www.querypie.com/ja/solutions/aip
  - アクセス制御プラットフォーム｜ACP — external link — https://www.querypie.com/ja/solutions/acp
  - AI専門家伴走支援｜FDE — external link — https://www.querypie.com/ja/solutions/aip/fde-services
- ソリューション — folded menu toggle — expands in place; no destination
  - 社内業務効率化｜AI Crew — internal link — https://stage.querypie.ai/solutions/ai-crew
  - 自社サービスAI化｜AI Dashi — internal link — https://stage.querypie.ai/solutions/ai-dashi
- デモ — folded menu toggle — expands in place; no destination
  - ユースケース — internal link — https://stage.querypie.ai/demo/use-cases
  - AIP機能 — external link — https://www.querypie.com/ja/solutions/aip
  - ACP機能 — external link — https://www.querypie.com/ja/solutions/acp
- リソース — folded menu toggle — expands in place; no destination
  - 紹介資料 — external link — https://www.querypie.com/ja/features/documentation/aip-introduction-download
  - 用語集 — external link — https://www.querypie.com/ja/features/documentation/glossary-items
  - マニュアル — external link — https://www.querypie.com/ja/features/documentation/querypie-install-guide
  - ホワイトペーパー — internal link — https://stage.querypie.ai/whitepapers
  - ブログ — internal link — https://stage.querypie.ai/blog
  - イベント — internal link — https://stage.querypie.ai/events
- 会社情報 — folded menu toggle — expands in place; no destination
  - 私たちについて — external link — https://www.querypie.com/ja/company/about-us
  - 認証情報 — external link — https://www.querypie.com/ja/company/certifications
  - ニュース — external link — https://www.querypie.com/ja/company/news
  - お問い合わせ — external link — https://www.querypie.com/ja/company/contact-us
- お問い合わせ — header CTA — external link — https://www.querypie.com/ja/company/contact-us
- Backdrop close — dismiss action — closes open menu; no destination

## Common — Footer
- ソーシャル: LinkedIn — external link — https://kr.linkedin.com/company/querypie-01
- ソーシャル: YouTube — external link — https://www.youtube.com/@querypie
- ソーシャル: X — external link — https://x.com/querypie
- ソーシャル: Facebook — external link — https://www.facebook.com/querypie
- ソーシャル: Instagram — external link — https://www.instagram.com/querypie.ai/
- サービス > AIプラットフォーム｜AIP — external link — https://www.querypie.com/ja/solutions/aip
- サービス > アクセス制御プラットフォーム｜ACP — external link — https://www.querypie.com/ja/solutions/acp
- サービス > AI専門家伴走支援｜FDE — external link — https://www.querypie.com/ja/solutions/aip/fde-services
- ソリューション > 社内業務効率化｜AI Crew — internal link — https://stage.querypie.ai/solutions/ai-crew
- ソリューション > 自社サービスAI化｜AI Dashi — internal link — https://stage.querypie.ai/solutions/ai-dashi
- デモ > 活用事例 — internal link — https://stage.querypie.ai/demo/use-cases
- デモ > AIP 機能 — external link — https://www.querypie.com/ja/solutions/aip
- デモ > ACP 機能 — external link — https://www.querypie.com/ja/solutions/acp
- リソース > 紹介資料 — external link — https://www.querypie.com/ja/features/documentation/aip-introduction-download
- リソース > 用語集 — external link — https://www.querypie.com/ja/features/documentation/glossary-items
- リソース > マニュアル — external link — https://www.querypie.com/ja/features/documentation/querypie-install-guide
- リソース > ホワイトペーパー — internal link — https://stage.querypie.ai/whitepapers
- リソース > ブログ — internal link — https://stage.querypie.ai/blog
- リソース > イベント — internal link — https://stage.querypie.ai/events
- 会社情報 > 会社概要 — external link — https://www.querypie.com/ja/company/about-us
- 会社情報 > 認定・認証 — external link — https://www.querypie.com/ja/company/certifications
- 会社情報 > ニュース — external link — https://www.querypie.com/ja/company/news
- 会社情報 > お問い合わせ — external link — https://www.querypie.com/ja/company/contact-us
- Legal > Cookie設定 — external link — https://www.querypie.com/ja/cookie-preference
- Legal > 利用規約 — external link — https://www.querypie.com/ja/terms-of-service
- Legal > プライバシーポリシー — external link — https://www.querypie.com/ja/privacy-policy
- Legal > EULA — external link — https://www.querypie.com/ja/eula

## Home — /
- 導入相談・デモ依頼 — floating in-page CTA — #contact
- お問い合わせ — hero CTA — #contact
- 資料をダウンロード — hero CTA — #download
- AI Crew card — clickable card / internal link — https://stage.querypie.ai/solutions/ai-crew
- AI Dashi card — clickable card / internal link — https://stage.querypie.ai/solutions/ai-dashi
- Roadmap tab: 社内業務効率化 — tab switch — switches content in place; no destination
- Roadmap tab: 自社サービスAI化 — tab switch — switches content in place; no destination
- Roadmap link card: 社内業務効率化の進め方を見る — clickable card / internal link — https://stage.querypie.ai/solutions/ai-crew
- Roadmap link card: 自社サービスAI化の進め方を見る — clickable card / internal link — https://stage.querypie.ai/solutions/ai-dashi
- Security CTA — external link — https://trust.querypie.com/
- Whitepaper card: なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか — external link — https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan
- Whitepaper card fold: 目次を見る — folded item — expands in place; no destination
- Whitepaper card: SaaSの終焉か、進化か 〜AIエージェント時代にSaaS企業が取るべき戦略〜 — external link — https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution
- Whitepaper card fold: 目次を見る — folded item — expands in place; no destination
- Final CTA: デモを依頼 — in-page anchor — #contact
- Final CTA: 資料をダウンロード — in-page anchor — #download
- Final CTA: 導入について相談する — in-page anchor — #contact

## AI Crew — /solutions/ai-crew
- 導入相談・デモ依頼 — floating in-page CTA — #contact
- 業務に合うAI活用を相談する — hero CTA — #contact
- 活用事例を見る — hero CTA — #roles
- ホワイトペーパーを読む — external link — https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan
- Use case cards — video modal trigger — opens YouTube modal in place; no destination
- Use case tabs inside selected cards — tab switch — switches use-case variant in place; no destination
- Use case detail: SEO分析 — external link — https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst
- Use case detail: 見積分析 — external link — https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent
- Use case detail: 見積書作成 — external link — https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent
- Use case detail: 開発インサイト — external link — https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent
- Use case detail: データ分析 — external link — https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent
- すべての活用事例を見る — external link — https://www.querypie.ai/ja/features/demo?category=use-cases
- 業務に合うAI活用を相談する — section CTA — #contact
- 進め方を相談する — process CTA — #contact
- 活用事例を見る — process CTA / external link — https://www.querypie.ai/ja/features/demo?category=use-cases
- 業務に合うAI活用を相談する — contact CTA — #contact
- 活用事例を見る — contact CTA / external link — https://www.querypie.ai/ja/features/demo?category=use-cases
- 自社サービスAI化の進め方を見る — internal link — https://stage.querypie.ai/solutions/ai-dashi

## AI Dashi — /solutions/ai-dashi
- 導入相談・デモ依頼 — floating in-page CTA — #ai-dashi-cta
- Hero CTA: 無料で導入相談・お見積り — in-page anchor — #ai-dashi-cta
- Hero CTA: 資料をダウンロード — internal link — https://stage.querypie.ai/whitepapers
- Final CTA: 今すぐお問い合わせ — in-page anchor — #ai-dashi-cta

## Use cases — /demo/use-cases
- Use case cards — video modal trigger — opens YouTube modal in place; no destination
- Use case tabs inside selected cards — tab switch — switches use-case variant in place; no destination
- Use case detail: SEO分析 — external link — https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst
- Use case detail: 見積分析 — external link — https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent
- Use case detail: 見積書作成 — external link — https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent
- Use case detail: 開発インサイト — external link — https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent
- Use case detail: データ分析 — external link — https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent
- すべての活用事例を見る — external link — https://www.querypie.ai/ja/features/demo?category=use-cases
- 業務に合うAI活用を相談する — internal anchor inherited from shared CTA data — #contact

## Blog index — /blog
- Category: 全て — state placeholder link — #
- Category: 紹介資料 — state placeholder link — #
- Category: 用語集 — state placeholder link — #
- Category: マニュアル — state placeholder link — #
- Category: ホワイトペーパー — internal link — https://stage.querypie.ai/whitepapers
- Category: ブログ — internal link — https://stage.querypie.ai/blog
- Category: イベント — internal link — https://stage.querypie.ai/events
- Blog card: AIセキュリティ脅威マップ2026｜CxOが備えるべき7つの攻撃ベクトルと実務対策フレームワーク — internal link — https://stage.querypie.ai/posts/blog/b-001
- Blog card: 【2026年最新】シャドーAIリスクの全貌｜情報漏洩・コンプライアンス違反を防ぐCxOの5つの対策 — internal link — https://stage.querypie.ai/posts/blog/b-002
- Blog card: QueryPie AI、株式会社テラスカイと協業しAIエージェント「mitoco Buddy」を発表 — internal link — https://stage.querypie.ai/posts/blog/b-010
- Blog card: 株式会社ペイロールとQueryPieがAIセキュリティ分野で技術提携 — internal link — https://stage.querypie.ai/posts/blog/b-003
- Blog card: AIはどこまで信じていいのか？Replit事件から振り返るAIエージェントセキュリティの現実 — internal link — https://stage.querypie.ai/posts/blog/b-004
- Blog card: AIが命令を聞かなかった：なぜAI Red Teamingが必要なのか — internal link — https://stage.querypie.ai/posts/blog/b-005

## Whitepaper index — /whitepapers
- Category: 全て — state placeholder link — #
- Category: 紹介資料 — state placeholder link — #
- Category: 用語集 — state placeholder link — #
- Category: マニュアル — state placeholder link — #
- Category: ホワイトペーパー — internal link — https://stage.querypie.ai/whitepapers
- Category: ブログ — internal link — https://stage.querypie.ai/blog
- Category: イベント — internal link — https://stage.querypie.ai/events
- Whitepaper card: AIエージェント時代のガードレール設計（2026年版）── 前編：思想・設計編 — external link — https://www.querypie.com/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026
- Whitepaper card: コード生成およびAgentic RAGタスクを中心とした特定ドメインのためのLLM比較評価【前編】 — external link — https://www.querypie.com/ja/features/documentation/white-paper/26/llm-evaluation-agentic-rag-part1
- Whitepaper card: なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか — external link — https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan
- Whitepaper card: RAG 2.0 セキュリティ – Microsoft・Metaの戦略、QueryPieが繋ぐ — external link — https://www.querypie.com/ja/features/documentation/white-paper/23/rag-security-querypie-builds-the-bridge
- Whitepaper card: MCPとAIエージェントが対決：あなたの設計は安全か？ — external link — https://www.querypie.com/ja/features/documentation/white-paper/22/your-architect-vs-ai-agents
- Whitepaper card: コードは止まり、エージェントが動く – AgentSecOpsの時代へ — external link — https://www.querypie.com/ja/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops
- Note: latest `main` does not keep local whitepaper article detail routes in normal navigation; the whitepaper index links directly to `querypie.com/ja`.

## Events index — /events
- Category: 全て — state placeholder link — #
- Category: 紹介資料 — state placeholder link — #
- Category: 用語集 — state placeholder link — #
- Category: マニュアル — state placeholder link — #
- Category: ホワイトペーパー — internal link — https://stage.querypie.ai/whitepapers
- Category: ブログ — internal link — https://stage.querypie.ai/blog
- Category: イベント — internal link — https://stage.querypie.ai/events
- Event card: 【ウェビナー】AIエージェント導入の現場から──失敗しない進め方と組織変革のリアル — internal link — https://stage.querypie.ai/posts/event/ev-001
- Event card: 【オンラインセミナー】企業AIのセキュリティ設計入門──ゼロトラストとRAGの組み合わせ — internal link — https://stage.querypie.ai/posts/event/ev-002
- Event card: 【東京開催】QueryPie AI Summit 2026──AIガバナンスと競争優位の新地平 — internal link — https://stage.querypie.ai/posts/event/ev-003
- Event card: 【ハンズオン】AIP×MCP実践ワークショップ──エージェントを30分で動かす — internal link — https://stage.querypie.ai/posts/event/ev-004
- Event card: 【ウェビナー録画】SaaSベンダー向けAI出汁活用戦略──自社プロダクトにAIを組み込む方法 — internal link — https://stage.querypie.ai/posts/event/ev-005
- Event card: 【大阪開催】関西AI実践ミートアップ Vol.3──現場エンジニアが語るLLMの本音 — internal link — https://stage.querypie.ai/posts/event/ev-006

## Local detail route policy
- Local post detail route family exists at `/posts/[category]/[slug]`.
- Latest `main` statically serves only `blog` and `event` categories from this route family.
- `whitepaper` is excluded from static local article routing in current `main` and is not linked from the local whitepaper index.
- `pricing/calculator` exists in code as a `notFound()` stub and is not part of the user-facing link architecture.
