# Website Migration Plan (JA)

## 目的

このページは、現在の `https://www.querypie.com/ja` ウェブサイトを `corp-web-japan` に置き換えるための migration dashboard です。

素早く状況を把握できるよう、次の観点を中心に整理します。
- 現在 `corp-web-japan` がすでに local public surface として所有している範囲
- public surface は存在するが、まだ既存サイトを完全には置き換えられていない範囲
- 依然として `querypie.com/ja` への依存が残っている範囲
- latest `origin/main` を基準に、次にどこへ優先順位を置くべきか

## 基準時点

- 目標: 現在の日本サイト `https://www.querypie.com/ja` を `corp-web-japan` に置き換える
- 基準 snapshot: 2026-05-08 01:05:49 KST 時点の latest `origin/main`
- 基準 SHA: `0d098245cc273e873bd9015e2ad150c7e14162b9`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

この文書は古い planning note ではなく、上記 SHA 時点の実際の repository 実装を基準にしています。

## 要約

2026-05-07 22:41 KST 時点の latest `main` では、このサイトはもはや resource 系が preview / redirect 中心の状態ではありません。
`/resources`, `/introduction-deck`, `/glossary`, `/manuals` はすべて public canonical page に昇格しており、各 detail route も public canonical path で公開されています。
さらに `/events` list も latest main で canonical public route に昇格しました。一方で、services / company / legal 系の top-level entrypoint は依然として redirect-backed のままです。また local news detail page も sitemap/indexable surface に昇格しました。

readiness の要点:

- `corp-web-japan` がすでに local で所有している public entrypoint: 15
  - `/`
  - `/solutions/ai-crew`
  - `/solutions/ai-dashi`
  - `/blog`
  - `/whitepapers`
  - `/news`
  - `/resources`
  - `/events`
  - `/introduction-deck`
  - `/glossary`
  - `/manuals`
  - `/contact-us`
  - `/demo/use-cases`
  - `/demo/aip`
  - `/demo/acp`
- 依然として `querypie.com/ja` に依存する public redirect-backed entrypoint: 9
  - services: 3
  - company entrypoints: 2
  - legal entrypoints: 4
- すでに `/t/*` 配下で用意されている preview/local-only migration entrypoint: 5
  - `/t/about-us`
  - `/t/certifications`
  - `/t/services/aip`
  - `/t/services/acp`
  - `/t/services/fde`
- すでに実装済みの local/public detail-route family: 10
  - `/blog/:id/:slug`
  - `/whitepapers/:id/:slug`
  - `/news/:id/:slug`
  - `/use-cases/:id/:slug`
  - `/demo/aip/:id/:slug`
  - `/demo/acp/:id/:slug`
  - `/events/:id/:slug`
  - `/introduction-deck/:id/:slug`
  - `/glossary/:id/:slug`
  - `/manuals/:id/:slug`

結論:
- 以前の文書で主要 blocker だった resource hub rollout は、latest main ではすでにかなり解消されています。
- 現在の最大 blocker は services / company rollout です。
- publications 側では blog / whitepapers / news がすべて local public list を持ち、resources 4種も public canonical route に上がっています。
- replacement を最も速く前進させる方法は、`/t/*` 配下に残る services / company preview を public canonical route に昇格することです。

## 今回の latest main で前回基準から変わった点

- Resource public rollout
  - `/resources`, `/introduction-deck`, `/glossary`, `/manuals` はすべて public canonical page になりました。
  - 各 family の detail route も `/introduction-deck/:id/:slug`, `/glossary/:id/:slug`, `/manuals/:id/:slug` という public canonical path に昇格しました。
  - `src/app/sitemap.ts` にも resource list/detail route が反映されています。
- News detail indexing rollout
  - redirect 対象ではない local news detail route が sitemap に含まれるようになりました。
  - `src/app/news/[id]/[slug]/page.tsx` metadata も `robots.index = true`, `robots.follow = true` に変わりました。
- Events public rollout
  - `/events` list が canonical public route に昇格しました。
  - `src/app/events/page.tsx` はもう `unblock` gate を使わず、upcoming / past event 構成で public list を提供します。
  - preview-only `/t/events` route は latest main で削除されました。
- Preview-only resource routes の縮小
  - `/t/resources`, `/t/introduction-deck`, `/t/glossary`, `/t/manuals` は latest main では存在しません。
  - preview-only `/t/*` の残りは company / services 中心まで縮小しました。
- Content file naming normalization
  - blog / news / whitepapers / use-cases / demos / events の MDX ファイル名は numeric-only から `id-slug` ベースへ正規化されました。
  - これは ownership 範囲が変わったというより、content storage の整理です。

## Dashboard

| 領域 | 2026-05-07 22:41 KST 時点の public 状態 | 基準根拠 | Replacement readiness | 次の action | 優先順位 |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | `/` | ready | 現状維持 | Done |
| Solutions | local public pages | `/solutions/ai-crew`, `/solutions/ai-dashi` | ready | 現状維持 | Done |
| Contact | local public page + local submit flow | `/contact-us`, `/contact-us/submit` | ready | 現状維持 | Done |
| Blog | local public list + local detail family | MDX 29件, hidden/redirect policy を含む | migrated | 現状維持 | Done |
| Whitepapers | local public list + local detail family | MDX 30件, hidden/redirect/gated policy を含む | migrated | 現状維持 | Done |
| News | local public list + local detail family | MDX 14件, latest main 基準 redirect record 0件, local detail sitemap を含む | migrated | 現状維持 | Done |
| Resources hub | local public list | `/resources` local public | migrated | 現状維持 | Done |
| Introduction deck | local public list + local detail family | MDX 2件, `/introduction-deck` public canonical | migrated | 現状維持 | Done |
| Glossary | local public list + local detail family | MDX 1件, `/glossary` public canonical | migrated | 現状維持 | Done |
| Manuals | local public list + local detail family | MDX 7件, `/manuals` public canonical | migrated | 現状維持 | Done |
| Use cases | local public list + local detail family | MDX 29件, `/demo/use-cases` local public, detail は `/use-cases/:id/:slug` | migrated | 現状維持 | Done |
| AIP demos | local public list + local detail family | `/demo/aip` local public, detail は `/demo/aip/:id/:slug` | migrated | 現状維持 | Done |
| ACP demos | local public list + local detail family | MDX 26件, `/demo/acp` local public | migrated | 現状維持 | Done |
| Events | local public list + local detail family | MDX 26件, `/events` public canonical | migrated | 現状維持 | Done |
| Services | public routes はまだ redirect, preview pages は存在 | `/services/aip`, `/services/acp`, `/services/fde` redirect; `/t/services/*` 存在 | not yet migrated | preview pages を public routes に昇格 | P0 |
| Company | public routes はまだ redirect, preview pages は存在 | `/about-us`, `/certifications` redirect; `/t/about-us`, `/t/certifications` 存在 | not yet migrated | preview pages を public routes に昇格 | P0 |
| Legal | redirect-only | `/cookie-preference`, `/terms-of-service`, `/privacy-policy`, `/eula` | scope decision needed | replacement 範囲に local legal pages を含めるか判断 | P2 |

## Family ごとの詳細

### 完了済み、またはほぼ完了

- [`/`](https://stage.querypie.ai/)
  - local public top page
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
  - local public page
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)
  - local public page
- [`/contact-us`](https://stage.querypie.ai/contact-us)
  - local public page
  - local submit flow あり
- [`/blog`](https://stage.querypie.ai/blog)
  - local public list
  - local detail family: `/blog/:id/:slug`
  - 基準時点 MDX 29件
  - hidden 3件, redirect record 3件
- [`/whitepapers`](https://stage.querypie.ai/whitepapers)
  - local public list
  - local detail family: `/whitepapers/:id/:slug`
  - 基準時点 MDX 30件
  - hidden 1件, redirect record 1件, gated 2件
- [`/news`](https://stage.querypie.ai/news)
  - local public list
  - local detail family: `/news/:id/:slug`
  - 基準時点 MDX 14件
  - latest main 基準 redirect record なし
  - latest main 基準で non-redirect local detail route が sitemap に含まれる
- [`/resources`](https://stage.querypie.ai/resources)
  - local public list
  - resources hub が public canonical route に昇格
- [`/introduction-deck`](https://stage.querypie.ai/introduction-deck)
  - local public list
  - local detail family: `/introduction-deck/:id/:slug`
  - 基準時点 local MDX 2件
- [`/glossary`](https://stage.querypie.ai/glossary)
  - local public list
  - local detail family: `/glossary/:id/:slug`
  - 基準時点 local MDX 1件
- [`/manuals`](https://stage.querypie.ai/manuals)
  - local public list
  - local detail family: `/manuals/:id/:slug`
  - 基準時点 local MDX 7件
- [`/events`](https://stage.querypie.ai/events)
  - local public list
  - local detail family: `/events/:id/:slug`
  - 基準時点 local MDX 26件
  - canonical public route に昇格し、upcoming / past event 構成を提供
- [`/demo/use-cases`](https://stage.querypie.ai/demo/use-cases)
  - local public list
  - local detail family: `/use-cases/:id/:slug`
  - 基準時点 local MDX 29件
- [`/demo/aip`](https://stage.querypie.ai/demo/aip)
  - local public list
  - local detail family: `/demo/aip/:id/:slug`
  - 基準時点 local MDX 1件
- [`/demo/acp`](https://stage.querypie.ai/demo/acp)
  - local public list
  - local detail family: `/demo/acp/:id/:slug`
  - 基準時点 local MDX 26件

### 一部は migration 済みだが、public replacement 観点ではまだ残る範囲

- Services
  - [`/services/aip`](https://stage.querypie.ai/services/aip)
  - [`/services/acp`](https://stage.querypie.ai/services/acp)
  - [`/services/fde`](https://stage.querypie.ai/services/fde)
    - いずれも public では redirect のまま
    - `/t/services/*` 配下に local preview pages が存在
- Company
  - [`/about-us`](https://stage.querypie.ai/about-us)
  - [`/certifications`](https://stage.querypie.ai/certifications)
    - いずれも public では redirect のまま
    - `/t/about-us`, `/t/certifications` 配下に local preview pages が存在

### 依然として外部依存が大きい範囲

- Legal / policy entrypoints
  - [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)
  - [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
  - [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)
  - [`/eula`](https://stage.querypie.ai/eula)
- 基準 snapshot ではすべて pure redirect route です。
- これは単なる抜け漏れではなく、replacement 範囲に実際の local page が必要かを先に決めるべき項目です。

## 推奨 migration 順序

### P0 — まだ残っている public migration blocker

以前の文書と異なり、demo list rollout, resource public rollout, events public rollout も latest main でかなり完了しました。
現在、既存の querypie.com/ja public surface を corp-web-japan が完全には置き換えられていない領域は、次の 2 つのまとまりです。

1. Services public rollout
   - `/t/services/aip` -> `/services/aip`
   - `/t/services/acp` -> `/services/acp`
   - `/t/services/fde` -> `/services/fde`
2. Company public rollout
   - `/t/about-us` -> `/about-us`
   - `/t/certifications` -> `/certifications`

### P2 — 任意、または別途 scope 判断が必要な項目

1. Legal page localization
   - `/cookie-preference`, `/terms-of-service`, `/privacy-policy`, `/eula` を local page にまで置き換える必要があるか scope 判断
2. Compatibility と long-tail redirect の整理
3. Public migration 完了後の sitemap/indexing policy の仕上げ

## Suggested swim-lane view

```mermaid
flowchart LR
  subgraph Done[Done / strong local ownership]
    D1[Top page<br/>/]
    D2[Solutions<br/>/solutions/ai-crew<br/>/solutions/ai-dashi]
    D3[Contact<br/>/contact-us]
    D4[Publications<br/>/blog<br/>/whitepapers<br/>/news]
    D5[Resources<br/>/resources<br/>/introduction-deck<br/>/glossary<br/>/manuals]
    D6[Demo lists<br/>/demo/use-cases<br/>/demo/aip<br/>/demo/acp]
  end

  subgraph P0[P0 / remaining public migration blockers]
    P01[Services public rollout<br/>/services/aip<br/>/services/acp<br/>/services/fde]
    P02[Company public rollout<br/>/about-us<br/>/certifications]
  end

  subgraph P2[P2 / optional or scope decision]
    P21[Legal localization<br/>cookie-preference<br/>terms-of-service<br/>privacy-policy<br/>eula]
  end
```

## 実務上の解釈

質問が「2026-05-07 22:41 KST 時点で `corp-web-japan` はすでに `querypie.com/ja` を置き換えられるか？」であれば、

答えは次のとおりです。
- demo / publication / resources / events / contact / top / solutions の観点では以前よりさらに近づいている
- ただし全面的な replacement としてはまだ不十分
- 現在の最大 blocker は services / company rollout

つまり、
- content layer は継続的に進み
- public route rollout layer も resource 領域と events list 領域でさらに前進し
- 残る核心課題は company / services preview を public canonical route に昇格することです。

## latest main で参照した根拠ファイル

- `README.md`
- `src/app/page.tsx`
- `src/app/solutions/ai-crew/page.tsx`
- `src/app/solutions/ai-dashi/page.tsx`
- `src/app/blog/page.tsx`
- `src/app/whitepapers/page.tsx`
- `src/app/news/page.tsx`
- `src/app/news/[id]/[slug]/page.tsx`
- `src/app/resources/page.tsx`
- `src/app/introduction-deck/page.tsx`
- `src/app/glossary/page.tsx`
- `src/app/manuals/page.tsx`
- `src/app/contact-us/page.tsx`
- `src/app/contact-us/submit/route.ts`
- `src/app/demo/use-cases/page.tsx`
- `src/app/demo/aip/page.tsx`
- `src/app/demo/acp/page.tsx`
- `src/app/use-cases/[id]/page.tsx`
- `src/app/use-cases/[id]/[slug]/page.tsx`
- `src/app/demo/aip/[id]/page.tsx`
- `src/app/demo/aip/[id]/[slug]/page.tsx`
- `src/app/demo/acp/[id]/page.tsx`
- `src/app/demo/acp/[id]/[slug]/page.tsx`
- `src/app/events/page.tsx`
- `src/app/events/[id]/page.tsx`
- `src/app/events/[id]/[slug]/page.tsx`
- `src/app/resources/discover/white-paper/route.ts`
- `src/app/resources/discover/whitepapers/route.ts`
- `src/app/services/*/route.ts`
- `src/app/about-us/route.ts`
- `src/app/certifications/route.ts`
- `src/app/sitemap.ts`
- `src/lib/publications/blog-publication-records.ts`
- `src/lib/publications/whitepaper-publication-records.ts`
- `src/lib/publications/news-publication-records.ts`
- `src/lib/publications/use-case-publication-records.ts`
- `src/lib/publications/aip-demo-publication-records.ts`
- `src/lib/publications/acp-demo-publication-records.ts`
- `src/lib/publications/event-publication-records.ts`
- `src/lib/resources/introduction-deck-publications.ts`
- `src/lib/resources/glossary-publications.ts`
- `src/lib/resources/manual-publications.ts`
- `src/lib/resources/resource-preview-items.ts`
- `src/content/blog/*.mdx`
- `src/content/whitepapers/*.mdx`
- `src/content/news/*.mdx`
- `src/content/use-cases/*.mdx`
- `src/content/demo/aip/*.mdx`
- `src/content/demo/acp/*.mdx`
- `src/content/events/*.mdx`
- `src/content/introduction-deck/*.mdx`
- `src/content/glossary/*.mdx`
- `src/content/manuals/*.mdx`

## Related pages

- [Website-Migration-Plan](Website-Migration-Plan)
- [Website-Migration-Plan-ko](Website-Migration-Plan-ko)
- [Website-Migration-Plan-ja](Website-Migration-Plan-ja)
- [Sitemap](Sitemap)
- [Route-Local-Authoring](Route-Local-Authoring)
- [Blog](Blog)
- [WhitePapers](WhitePapers)
- [Events](Events)
