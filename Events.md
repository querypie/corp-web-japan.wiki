# Events

## Writing guidelines

- This page tracks the currently implemented event detail content in `corp-web-japan` and compares each item against the closest equivalent content under `querypie.com/ja`.
- Use the latest `origin/main` implementation in the main repository as the source of truth.
- On the current main branch, the `/events` index route exists in code but immediately returns `notFound()`. Do not document `/events` here as an implemented user-facing page unless that implementation changes.
- Document only the currently implemented event detail pages generated from `content/source-posts/event/*.html`.
- For each item, list the `corp-web-japan` URL first, then the matched `querypie.com/ja` URL, then a brief matching note when the mapping is approximate.
- Titles should follow the current `src/content/resources/events.ts` entries so the wiki stays aligned with the visible resource cards.

Base URL (corp-web-japan): https://stage.querypie.ai/
Reference site: https://www.querypie.com/ja

## Current implementation notes

- Event detail pages are implemented at `/posts/event/{slug}`.
- The current static event slugs are `1`, `2`, `3`, `4`, `5`, and `6`.
- Static generation is currently enabled only for the `event` resource category via `src/lib/resource-posts.ts`.
- The `/events` route is currently disabled in `src/app/events/page.tsx` by an unconditional `notFound()` call.

## 【ウェビナー】AIエージェント導入の現場から──失敗しない進め方と組織変革のリアル
- corp-web-japan: https://stage.querypie.ai/posts/event/1
- querypie.com/ja: https://www.querypie.com/ja/features/demo/webinars/26/air-company-querypie-ai-usecase-webinar
- Matching note: closest equivalent found. The Japanese webinar page is the strongest event-type match around internal AI adoption and practical use cases.

## 【オンラインセミナー】企業AIのセキュリティ設計入門──ゼロトラストとRAGの組み合わせ
- corp-web-japan: https://stage.querypie.ai/posts/event/2
- querypie.com/ja: https://www.querypie.com/ja/features/demo/webinars/16/air-company-querypie-zerotrust-webinar
- Supporting related content: https://www.querypie.com/ja/features/documentation/white-paper/23/rag-security-querypie-builds-the-bridge
- Matching note: no single Japanese event page covers both Zero Trust and RAG in one title. The webinar is the closest event-type match for the Zero Trust angle, and the white paper is the closest content match for the RAG/security angle.

## 【東京開催】QueryPie AI Summit 2026──AIガバナンスと競争優位の新地平
- corp-web-japan: https://stage.querypie.ai/posts/event/3
- querypie.com/ja: https://www.querypie.com/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026
- Supporting related content: https://www.querypie.com/ja/features/documentation/white-paper/29/ai-agent-guardrails-governance-2026-implementation
- Matching note: no clearly corresponding Japanese event page was found. The strongest current equivalents are the two Japanese AI governance / guardrails white papers.

## 【ハンズオン】AIP×MCP実践ワークショップ──エージェントを30分で動かす
- corp-web-japan: https://stage.querypie.ai/posts/event/4
- querypie.com/ja: https://www.querypie.com/ja/features/demo/webinars/22/air-company-querypie-mcp-webinar
- Supporting related content: https://www.querypie.com/ja/features/documentation/white-paper/22/your-architect-vs-ai-agents
- Matching note: closest equivalent found. The webinar is the strongest Japanese event-type match around MCP usage, and the white paper is the closest conceptual companion page.

## 【ウェビナー録画】SaaSベンダー向けAI出汁活用戦略──自社プロダクトにAIを組み込む方法
- corp-web-japan: https://stage.querypie.ai/posts/event/5
- querypie.com/ja: https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution
- Matching note: strongest current equivalent found for the SaaS-vendor and AI-product strategy theme.

## 【大阪開催】関西AI実践ミートアップ Vol.3──現場エンジニアが語るLLMの本音
- corp-web-japan: https://stage.querypie.ai/posts/event/6
- querypie.com/ja: https://www.querypie.com/ja/features/documentation/white-paper/26/llm-evaluation-agentic-rag-part1
- Supporting related content: https://www.querypie.com/ja/features/documentation/white-paper/27/llm-evaluation-agentic-rag-part2
- Matching note: no clearly corresponding Japanese meetup/event page was found. The strongest current equivalents are the Japanese LLM evaluation white papers.
