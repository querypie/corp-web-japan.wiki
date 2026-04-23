# Sitemap

## Writing guidelines

- This page lists implemented site content except blog post detail content.
- Base URL for all links in this document: `https://stage.querypie.ai/`.
- This document must be updated from the current code implementation, not from assumptions or design drafts.
- Organize the document from higher-level pages to lower-level indexes.
- Keep dedicated comparison pages separate when they already exist, such as `[[WhitePapers]]`, `[[Events]]`, and `[[Blog]]`.
- In `## Main pages`, use a path-first nested bullet list.
- `## Main pages` must include implemented index pages such as the blog index, white-paper index, and event index when those routes exist in the site.
- For each main page, the top-level bullet must be the URI path, and the link must be applied only to the URI path bullet text.
- Under each URI path bullet, add nested bullets in this order:
  - `Original title:` exact Japanese page title from the implemented page metadata or visible page title
  - `Korean translation:` natural Korean translation of the Japanese title
- Prefer the implemented page metadata title as the source of truth. If the metadata title is dynamic, use the source content that feeds it.
- Use one entry per implemented main page route.
- Exclude blog/article/detail content lists from this page unless a separate section explicitly requires them.
- When a route exists in code but is not part of the main site structure, do not add it to `## Main pages` unless the document scope is expanded.

Base URL: https://stage.querypie.ai/

## Main pages
- [`/`](https://stage.querypie.ai/)
  - Original title: 信頼できるAIが、現場を動かす｜QueryPie AI
  - Korean translation: 신뢰할 수 있는 AI가 현장을 움직인다｜QueryPie AI
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
  - Original title: 作業を減らし、成果を増やす。| AI Crew | QueryPie AI
  - Korean translation: 작업을 줄이고, 성과를 늘린다.| AI Crew | QueryPie AI
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)
  - Original title: 自社サービスをAI搭載SaaSへ最短で進化させる | AI Dashi | QueryPie AI
  - Korean translation: 자사 서비스를 AI 탑재 SaaS로 가장 빠르게 진화시킨다 | AI Dashi | QueryPie AI
- [`/demo/use-cases`](https://stage.querypie.ai/demo/use-cases)
  - Original title: ~~ユースケース | AI Crew~~ => 活用事例 | QueryPie AI
  - Korean translation: 유스케이스 | ~~AI Crew~~QueryPie AI
- [`/blog`](https://stage.querypie.ai/blog)
  - Original title: ブログ | ~~AI Staff~~QueryPie AI
  - Korean translation: 블로그 | ~~AI Staff~~QueryPie AI
- [`/whitepaper`](https://stage.querypie.ai/whitepaper)
  - Original title: ホワイトペーパー | ~~AI Staff~~QueryPie AI
  - Korean translation: 화이트페이퍼 | ~~AI Staff~~QueryPie AI
- [`/events`](https://stage.querypie.ai/events)
  - Original title: イベント | ~~AI Staff~~QueryPie AI
  - Korean translation: 이벤트 | ~~AI Staff~~QueryPie AI

## Separated comparison pages

- [[WhitePapers]] — corp-web-japan WhitePaper URLs mapped to equivalent querypie.com/ja content when available
- [[Events]] — corp-web-japan Event URLs mapped to equivalent querypie.com/ja content when available
- [[Blog]] — corp-web-japan Blog URLs mapped to equivalent querypie.com/ja content when available
