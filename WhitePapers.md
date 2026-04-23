# WhitePapers

## Writing guidelines

- This page must reflect the latest `origin/main` implementation of `corp-web-japan`, not an in-progress feature branch.
- Use the live local hub route as the source of truth for the corp-web-japan side.
- The current local whitepaper surface is the index page [`/whitepapers`](https://stage.querypie.ai/whitepapers).
- Do not document local detail URLs under `/posts/whitepaper/*` as active pages. In the current implementation, whitepaper detail pages are not served locally.
- For each whitepaper item, document the local hub page and the actual external destination configured in `src/content/whitepapers.ts`.
- When titles, descriptions, or link targets change in code, update this page from these sources first:
  - `src/app/whitepapers/page.tsx`
  - `src/content/whitepapers.ts`
  - `src/components/sections/resource-page.tsx`
  - `src/components/layout/site-header.tsx`
  - `src/components/layout/site-footer.tsx`

Base URL (corp-web-japan): https://stage.querypie.ai
Reference repo revision: `origin/main` @ `875f805` (`fix: align issue 53 navigation links with final release plan (#60)`)
Primary external destination pattern: `https://www.querypie.com/ja/features/documentation/white-paper/...`

## Current implementation summary

### Local page
- Whitepaper hub: [`/whitepapers`](https://stage.querypie.ai/whitepapers)
- Metadata title: `ホワイトペーパー | QueryPie AI`
- Metadata description: `AI Staff に関する資料や導入検討向けホワイトペーパーをまとめたページです。`
- Page heading: `ホワイトペーパー`
- Page body copy: `包括的なガイド、技術マニュアル、業界ホワイトペーパー 、専門家ブログを見ることができます。基本概念から高度な実装まで、すべてのドキュメントを一か所で見ることができます。`

### Local navigation entry points
- Header resource menu: [`/whitepapers`](https://stage.querypie.ai/whitepapers)
- Footer resource menu: [`/whitepapers`](https://stage.querypie.ai/whitepapers)
- Resource sidebar category tab: [`/whitepapers`](https://stage.querypie.ai/whitepapers)

### Route policy
- Local whitepaper detail pages: not active
- Local detail route pattern kept in app code but excluded from static generation for whitepapers: `/posts/whitepaper/[slug]`
- Current behavior for `/posts/whitepaper/*`: not found
- Whitepaper cards on the local hub link directly to external documentation pages on `querypie.com/ja`

### Related whitepaper surface outside the hub
- Home page whitepaper CTA title: `なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか`
- Home page CTA destination: [external whitepaper 24](https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan)
- Note: this home CTA currently uses `querypie.ai` rather than `querypie.com`

## Whitepaper items currently shown on `/whitepapers`

### 1. AIエージェント時代のガードレール設計（2026年版）── 前編：思想・設計編
- Local hub page: [`/whitepapers`](https://stage.querypie.ai/whitepapers)
- Card destination: [white-paper/28](https://www.querypie.com/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026)
- Thumbnail asset: `/assets/image/whitepapers/28/thumbnail.png`
- Badge: `ホワイトペーパー`
- Date: `2026年2月27日`
- Card description: `AIエージェントが「実行するAI」に変わりつつある今、企業が最優先で整備すべき権限・承認・監査ログ・停止手順の実務フレームを体系的に解説します。`

### 2. コード生成およびAgentic RAGタスクを中心とした特定ドメインのためのLLM比較評価【前編】
- Local hub page: [`/whitepapers`](https://stage.querypie.ai/whitepapers)
- Card destination: [white-paper/26](https://www.querypie.com/ja/features/documentation/white-paper/26/llm-evaluation-agentic-rag-part1)
- Thumbnail asset: `/assets/image/whitepapers/26/thumbnail.png`
- Badge: `ホワイトペーパー`
- Date: `2026年2月13日`
- Card description: `コード生成・Agentic RAGタスクに特化したLLM比較評価。研究背景・システムアーキテクチャ・実験設計を前編で詳解します。`

### 3. なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか
- Local hub page: [`/whitepapers`](https://stage.querypie.ai/whitepapers)
- Card destination: [white-paper/24](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan)
- Thumbnail asset: `/assets/image/whitepapers/24/thumbnail.png`
- Badge: `ホワイトペーパー`
- Date: `2025年11月17日`
- Card description: `事業責任者向けに、世界の先進事例・日本の課題・10ステップの導入プロセスとAI導入準備度チェックリストを体系的に解説します。`

### 4. RAG 2.0 セキュリティ – Microsoft・Metaの戦略、QueryPieが繋ぐ
- Local hub page: [`/whitepapers`](https://stage.querypie.ai/whitepapers)
- Card destination: [white-paper/23](https://www.querypie.com/ja/features/documentation/white-paper/23/rag-security-querypie-builds-the-bridge)
- Thumbnail asset: `/assets/image/whitepapers/23/thumbnail.png`
- Badge: `ホワイトペーパー`
- Date: `2025年5月28日`
- Card description: `RAGアーキテクチャの構造的欠陥を分析し、Microsoft・Metaのセキュリティ戦略とQueryPieが提供するソリューションを詳説します。`

### 5. MCPとAIエージェントが対決：あなたの設計は安全か？
- Local hub page: [`/whitepapers`](https://stage.querypie.ai/whitepapers)
- Card destination: [white-paper/22](https://www.querypie.com/ja/features/documentation/white-paper/22/your-architect-vs-ai-agents)
- Thumbnail asset: `/assets/image/whitepapers/22/thumbnail.png`
- Badge: `ホワイトペーパー`
- Date: `2025年5月21日`
- Card description: `MCP・AIエージェントアーキテクチャの設計上の安全性を徹底解剖。役割分離・インターフェース設計の違いを実例で解説します。`

### 6. コードは止まり、エージェントが動く – AgentSecOpsの時代へ
- Local hub page: [`/whitepapers`](https://stage.querypie.ai/whitepapers)
- Card destination: [white-paper/21](https://www.querypie.com/ja/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops)
- Thumbnail asset: `/assets/image/whitepapers/21/thumbnail.png`
- Badge: `ホワイトペーパー`
- Date: `2025年5月13日`
- Card description: `DevSecOpsを超えるAgentSecOpsの必要性。AIエージェント時代のセキュリティ設計とパイプライン防御を体系的に解説します。`
