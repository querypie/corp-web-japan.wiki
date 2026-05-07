# Website Migration Plan (JA)

## 目的

このページは、現在の `https://www.querypie.com/ja` ウェブサイトを `corp-web-japan` に置き換えるための migration dashboard です。

素早く状況を把握できるよう、次の観点を中心に整理します。
- 現在 `corp-web-japan` がすでに local public surface として所有している範囲
- public entrypoint は local だが、corpus や launch policy がまだ transitional な範囲
- 依然として `querypie.com/ja` への依存が残っている範囲
- latest `origin/main` を基準に、次にどこへ優先順位を置くべきか

## 基準時点

- 目標: 現在の日本サイト `https://www.querypie.com/ja` を `corp-web-japan` に置き換える
- 基準 snapshot: 2026-05-07 16:35:20 KST 時点の latest `origin/main`
- 基準 SHA: `84725af81416957d014427cc2b13a619da1c22ae`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

この文書は古い planning note ではなく、上記 SHA 時点の実際の repository 実装を基準にしています。

## 要約

2026-05-07 16:35 KST 時点の latest `main` では、このサイトはもはや resources 系が preview / redirect 中心の状態ではありません。
`/resources`, `/introduction-deck`, `/glossary`, `/manuals` はすべて public canonical page に昇格しており、各 detail route も public canonical path で公開されています。
一方で、services / company / legal 系の top-level entrypoint は依然として redirect-backed のままで、`/events` は local 実装と corpus を持ちながら public list はまだ query-gated です。

readiness の要点:

- `corp-web-japan` がすでに local で所有している public entrypoint: 14
  - `/`
  - `/solutions/ai-crew`
  - `/solutions/ai-dashi`
  - `/blog`
  - `/whitepapers`
  - `/news`
  - `/resources`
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
- すでに `/t/*` 配下で用意されている preview/local-only migration entrypoint: 6
  - `/t/about-us`
  - `/t/certifications`
  - `/t/events`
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
- 以前の文書時点で主要 blocker だった resource hub rollout は、latest main ではすでにかなり解消されています。
- 現在の最大 blocker は services / company / events list rollout です。
- publications 側では blog / whitepapers / news がすべて local public list を持ち、resources 4種も public canonical route に上がっています。
- replacement を最も速く前進させる方法は、`/t/*` 配下に残る services / company preview を public canonical route に昇格し、`/events` の launch gate を外すことです。

## 今回の latest main で前回基準から変わった点

- Resource public rollout
  - `/resources`, `/introduction-deck`, `/glossary`, `/manuals` はすべて public canonical page になりました。
  - 各 family の detail route も `/introduction-deck/:id/:slug`, `/glossary/:id/:slug`, `/manuals/:id/:slug` という public canonical path に昇格しました。
  - `src/app/sitemap.ts` にも resource list/detail route が反映されています。
- Preview-only resource routes の縮小
  - `/t/resources`, `/t/introduction-deck`, `/t/glossary`, `/t/manuals` は latest main では存在しません。
  - preview-only `/t/*` の残りは company / services / events 中心まで縮小しました。
- Events 状態はまだ同じ
  - MDX corpus は 26 件で、local detail family と sitemap detail entry は存在します。
  - ただし `/events` list はまだ `unblock` query なしでは `notFound()` になります。
- Content file naming normalization
  - blog / news / whitepapers / use-cases / demos / events の MDX ファイル名は numeric-only から `id-slug` ベースへ正規化されました。
  - これは ownership 範囲が変わったというより、content storage の整理です。

## Dashboard

| 領域 | 2026-05-07 16:35 KST 時点の public 状態 | 基準根拠 | Replacement readiness | 次の action | 優先順位 |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | `/` | ready | 現状維持 | Done |
| Solutions | local public pages | `/solutions/ai-crew`, `/solutions/ai-dashi` | ready | 現状維持 | Done |
| Contact | local public page + local submit flow | `/contact-us`, `/contact-us/submit` | ready | 現状維持 | Done |
| Blog | local public list + local detail family | MDX 29件, hidden 3件, redirect record 3件 | mostly ready | redirect/shadow 性格の record を長期的に維持するか検討 | P1 |
| Whitepapers | local public list + local detail family | MDX 30件, hidden 1件, redirect record 1件, gated 2件 | mostly ready | 残る redirect/shadow と gating policy の維持範囲だけ整理 | P1 |
| News | local public list + local detail family | MDX 14件, latest main 基準 redirect record 0件 | ready | 現状維持 | Done |
| Resources hub | local public list | `/resources` local public | mostly ready | リソース IA / card policy の細部だけ見直し可能 | P1 |
| Introduction deck | local public list + local detail family | MDX 2件, `/introduction-deck` public canonical | mostly ready | 現状維持 | Done |
| Glossary | local public list + local detail family | MDX 1件, `/glossary` public canonical | mostly ready | 現状維持 | Done |
| Manuals | local public list + local detail family | MDX 7件, `/manuals` public canonical | mostly ready | corpus 品質 / card policy の細部だけ見直し可能 | P1 |
| Use cases | local public list + local detail family | MDX 29件, `/demo/use-cases` local public, detail は `/use-cases/:id/:slug` | mostly ready | corpus 補強が必要かどうかだけ別途判断 | P1 |
| AIP demos | local public list + local detail family | MDX 1件, `/demo/aip` local public | partial | route rollout は完了し、corpus 拡張が残る | P1 |
| ACP demos | local public list + local detail family | MDX 26件, `/demo/acp` local public | mostly ready | current shape 維持、必要なら redirect/shadow を整理 | P1 |
| Events | local detail family は存在, public list は launch-gated | MDX 26件, `/events` は `unblock` なしで `notFound()` | partial | launch gate を外して実際の public list を rollout | P0 |
| Services | public routes はまだ redirect, preview pages は存在 | `/services/aip`, `/services/acp`, `/services/fde` redirect; `/t/services/*` 存在 | partial | preview pages を public routes に昇格 | P0 |
| Company | public routes はまだ redirect, preview pages は存在 | `/about-us`, `/certifications` redirect; `/t/about-us`, `/t/certifications` 存在 | partial | preview pages を public routes に昇格 | P0 |
| Legal | redirect-only | `/cookie-preference`, `/terms-of-service`, `/privacy-policy`, `/eula` | not started locally | replacement scope に local legal pages を含めるか判断 | P2 |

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

- Events
  - [`/events`](https://stage.querypie.ai/events)
    - route は存在するが、現在の実装は launch-gated
    - `searchParams.unblock` がなければ `notFound()`
    - local detail family: `/events/:id/:slug`
    - 基準時点 local MDX 26件
    - `sitemap.ts` には detail route のみ含まれ、list route は除外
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
- これは単なる抜け漏れではなく、replacement scope に実際の local page が必要かを先に決めるべき項目です。

## 推奨 migration 順序

### P0 — まだ残っている public entrypoint blocker

以前の文書と異なり、demo list rollout だけでなく resource public rollout も latest main でかなり完了しました。
現在、replacement を直接妨げている優先領域は次の 3 つです。

1. Services public rollout
   - `/t/services/aip` -> `/services/aip`
   - `/t/services/acp` -> `/services/acp`
   - `/t/services/fde` -> `/services/fde`
2. Company public rollout
   - `/t/about-us` -> `/about-us`
   - `/t/certifications` -> `/certifications`
3. Events public rollout
   - `/events` の temporary launch gate を外す
   - 既存 event corpus 26件を基盤に、実際の local public list を提供する

### P1 — すでに local 化された family の ownership をさらに深める

現在の public shell replacement を直接妨げるわけではありませんが、長期的に local ownership completeness を高める作業です。

1. AIP demo corpus expansion
   - public route はすでに local 化されたが、corpus は 1件のみ
2. Blog cleanup
   - hidden 3件, redirect record 3件の維持必要性を検討
3. Whitepaper cleanup
   - hidden 1件, redirect record 1件, gated 2件の維持範囲を検討
4. Resource / publication card policy cleanup
   - resources / manuals / introduction deck / glossary が public 化されたので、card policy と related linking の一貫性を点検可能
5. ACP / Use-case redirect-shadow cleanup
   - current route structure は十分 public-ready に近いが、必要なら record を整理可能

### P2 — 任意、または別途 scope 判断が必要な項目

1. Legal page localization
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

  subgraph P0[P0 / remaining public rollout blockers]
    P01[Services public rollout<br/>/services/aip<br/>/services/acp<br/>/services/fde]
    P02[Company public rollout<br/>/about-us<br/>/certifications]
    P03[Events public rollout<br/>/events launch gate removal]
  end

  subgraph P1[P1 / deepen local ownership]
    P11[AIP demo corpus expansion<br/>currently 1 local MDX]
    P12[Blog cleanup<br/>hidden 3 / redirect 3]
    P13[Whitepaper cleanup<br/>hidden 1 / redirect 1 / gated 2]
    P14[Resource / publication policy cleanup]
  end

  subgraph P2[P2 / optional or scope decision]
    P21[Legal localization<br/>cookie-preference<br/>terms-of-service<br/>privacy-policy<br/>eula]
  end
```

## 実務上の解釈

質問が「2026-05-07 16:35 KST 時点で `corp-web-japan` はすでに `querypie.com/ja` を置き換えられるか？」であれば、

答えは次のとおりです。
- demo / publication / resources / contact / top / solutions の観点では以前よりさらに近づいている
- ただし全面的な replacement としてはまだ不十分
- 現在の最大 blocker は services / company / events list rollout

つまり、
- content layer は継続的に進み
- public route rollout layer も resource 領域でさらに一段進み
- 残る核心課題は company / services preview を public canonical route に昇格し、events list を実際に公開することです。

## latest main で参照した根拠ファイル

- `README.md`
- `src/app/page.tsx`
- `src/app/solutions/ai-crew/page.tsx`
- `src/app/solutions/ai-dashi/page.tsx`
- `src/app/blog/page.tsx`
- `src/app/whitepapers/page.tsx`
- `src/app/news/page.tsx`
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
