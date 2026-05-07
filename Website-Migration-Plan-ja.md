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
- 基準 snapshot: 2026-05-07 13:13:01 KST 時点の latest `origin/main`
- 基準 SHA: `11d0548bfc1632938e17ef1b58f048ae5db75c97`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

この文書は古い planning note ではなく、上記 SHA 時点の実際の repository 実装を基準にしています。

## 要約

2026-05-07 時点の latest `main` では、このサイトはもはや「demo list はすべて外部 redirect」という状態ではありません。
`/demo/use-cases`, `/demo/aip`, `/demo/acp` はすべて local public list として上がっており、`sitemap.ts` にも含まれています。
一方で、services / company / resources / legal 系の top-level entrypoint は依然として redirect-backed のままです。
`/events` は local 実装と corpus を持っていますが、public list はまだ query-gated です。

readiness の要点:

- `corp-web-japan` がすでに local で所有している public entrypoint: 10
  - `/`
  - `/solutions/ai-crew`
  - `/solutions/ai-dashi`
  - `/blog`
  - `/whitepapers`
  - `/news`
  - `/contact-us`
  - `/demo/use-cases`
  - `/demo/aip`
  - `/demo/acp`
- 依然として `querypie.com/ja` に依存する public redirect-backed entrypoint: 13
  - services: 3
  - resource entrypoints: 4
  - company entrypoints: 2
  - legal entrypoints: 4
- すでに `/t/*` 配下で用意されている preview/local-only migration entrypoint: 10
  - `/t/about-us`
  - `/t/certifications`
  - `/t/glossary`
  - `/t/introduction-deck`
  - `/t/manuals`
  - `/t/resources`
  - `/t/events`
  - `/t/services/aip`
  - `/t/services/acp`
  - `/t/services/fde`
- すでに実装済みの local detail-route family: 7
  - `/blog/:id/:slug`
  - `/whitepapers/:id/:slug`
  - `/news/:id/:slug`
  - `/use-cases/:id/:slug`
  - `/demo/aip/:id/:slug`
  - `/demo/acp/:id/:slug`
  - `/events/:id/:slug`

結論:
- 最大の状態変化は、demo list 3種がすでに public local ownership に移ったことです。
- したがって、現在の最大 blocker は demo list ではなく、services / company / resources / events list rollout です。
- publications 側では blog / whitepapers / news がすべて local public list を持っており、news ももはや redirect-record 中心の状態ではありません。
- replacement を最も速く前進させる方法は、`/t/*` 配下で準備済みの services / company / resource preview を public canonical route に昇格し、`/events` の launch gate を外すことです。

## 今回の latest main で前回基準から変わった点

- `/demo/use-cases`, `/demo/aip`, `/demo/acp`
  - もはや external redirect route ではなく、local public page です。
  - `src/app/sitemap.ts` にも含まれています。
- Whitepapers corpus
  - MDX 28件 -> 30件
  - 現在の visible list は local ですが、`redirectUrl` 1件、`hidden` 1件、`gated` 2件が残っています。
- News corpus
  - 件数は 14件のままですが、以前の文書と異なり latest main では `redirectUrl` record がありません。
  - local list + local detail family として扱うのが正しい状態です。
- Events corpus
  - MDX 22件 -> 26件
  - local detail family と sitemap detail entry は存在しますが、`/events` list はまだ `unblock` query なしでは `notFound()` になります。
- Resource preview corpus
  - 文書/リソースの source root は `src/content/documentation/*` 中心の説明から外れ、
    `src/content/introduction-deck`, `src/content/glossary`, `src/content/manuals` に分かれました。
  - manuals corpus も 1件 -> 7件に増えました。

## Dashboard

| 領域 | 2026-05-07 時点の public 状態 | 基準根拠 | Replacement readiness | 次の action | 優先順位 |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | `/` | ready | 現状維持 | Done |
| Solutions | local public pages | `/solutions/ai-crew`, `/solutions/ai-dashi` | ready | 現状維持 | Done |
| Contact | local public page + local submit flow | `/contact-us`, `/contact-us/submit` | ready | 現状維持 | Done |
| Blog | local public list + local detail family | MDX 29件, hidden 3件, redirect record 3件 | mostly ready | redirect/shadow 性格の record を長期的に維持するか検討 | P1 |
| Whitepapers | local public list + local detail family | MDX 30件, hidden 1件, redirect record 1件, gated 2件 | mostly ready | 残る redirect/shadow と gating policy の維持範囲だけ整理 | P1 |
| News | local public list + local detail family | MDX 14件, latest main 基準 redirect record 0件 | ready | 現状維持 | Done |
| Use cases | local public list + local detail family | MDX 29件, `/demo/use-cases` local public, detail は `/use-cases/:id/:slug` | mostly ready | corpus 補強が必要かどうかだけ別途判断 | P1 |
| AIP demos | local public list + local detail family | MDX 1件, `/demo/aip` local public | partial | route rollout は完了し、corpus 拡張が残る | P1 |
| ACP demos | local public list + local detail family | MDX 26件, `/demo/acp` local public | mostly ready | current shape 維持、必要なら redirect/shadow を整理 | P1 |
| Events | local detail family は存在, public list は launch-gated | MDX 26件, `/events` は `unblock` なしで `notFound()` | partial | launch gate を外して実際の public list を rollout | P0 |
| Services | public routes はまだ redirect, preview pages は存在 | `/services/aip`, `/services/acp`, `/services/fde` redirect; `/t/services/*` 存在 | partial | preview pages を public routes に昇格 | P0 |
| Company | public routes はまだ redirect, preview pages は存在 | `/about-us`, `/certifications` redirect; `/t/about-us`, `/t/certifications` 存在 | partial | preview pages を public routes に昇格 | P0 |
| Resource hubs | public routes はまだ redirect, preview/local content は存在 | `/resources`, `/introduction-deck`, `/glossary`, `/manuals` redirect; `/t/*` 対応あり | partial | 最終 public IA を決めて local list/detail を rollout | P0 |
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
- Resource hubs
  - [`/resources`](https://stage.querypie.ai/resources)
  - [`/introduction-deck`](https://stage.querypie.ai/introduction-deck)
  - [`/glossary`](https://stage.querypie.ai/glossary)
  - [`/manuals`](https://stage.querypie.ai/manuals)
    - いずれも public では redirect のまま
    - `/t/resources`, `/t/introduction-deck`, `/t/glossary`, `/t/manuals` 対応 route が存在
    - 基準時点 local corpus:
      - introduction deck: MDX 2件
      - glossary: MDX 1件
      - manuals: MDX 7件
    - source root:
      - `src/content/introduction-deck/*`
      - `src/content/glossary/*`
      - `src/content/manuals/*`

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

以前の文書と異なり、demo list rollout は latest main ですでに完了しています。
現在、replacement を直接妨げている優先領域は次の 4 つです。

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
4. Resource public rollout
   - `/resources`, `/introduction-deck`, `/glossary`, `/manuals` の最終 public IA を決める
   - redirect-backed entrypoint を local list/detail flow に置き換える

### P1 — すでに local 化された family の ownership をさらに深める

現在の public shell replacement を直接妨げるわけではありませんが、長期的に local ownership completeness を高める作業です。

1. AIP demo corpus expansion
   - public route はすでに local 化されたが、corpus は 1件のみ
2. Blog cleanup
   - hidden 3件, redirect record 3件の維持必要性を検討
3. Whitepaper cleanup
   - hidden 1件, redirect record 1件, gated 2件の維持範囲を検討
4. ACP / Use-case redirect-shadow cleanup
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
    D5[Demo lists<br/>/demo/use-cases<br/>/demo/aip<br/>/demo/acp]
  end

  subgraph P0[P0 / remaining public rollout blockers]
    P01[Services public rollout<br/>/services/aip<br/>/services/acp<br/>/services/fde]
    P02[Company public rollout<br/>/about-us<br/>/certifications]
    P03[Events public rollout<br/>/events launch gate removal]
    P04[Resource hub rollout<br/>/resources<br/>/introduction-deck<br/>/glossary<br/>/manuals]
  end

  subgraph P1[P1 / deepen local ownership]
    P11[AIP demo corpus expansion<br/>currently 1 local MDX]
    P12[Blog cleanup<br/>hidden 3 / redirect 3]
    P13[Whitepaper cleanup<br/>hidden 1 / redirect 1 / gated 2]
  end

  subgraph P2[P2 / optional or scope decision]
    P21[Legal localization<br/>cookie-preference<br/>terms-of-service<br/>privacy-policy<br/>eula]
  end
```

## 実務上の解釈

質問が「2026-05-07 時点で `corp-web-japan` はすでに `querypie.com/ja` を置き換えられるか？」であれば、

答えは次のとおりです。
- demo / publication / contact / top / solutions の観点ではかなり近づいている
- ただし全面的な replacement としてはまだ不十分
- 現在の最大 blocker は demo list ではなく、services / company / resource hubs / events list rollout

つまり、
- content layer は以前の文書時点よりさらに進み
- public route rollout layer も demo 領域で一段前進し
- 残る核心課題は preview を public canonical route に昇格することです。

## latest main で参照した根拠ファイル

- `README.md`
- `src/app/page.tsx`
- `src/app/solutions/ai-crew/page.tsx`
- `src/app/solutions/ai-dashi/page.tsx`
- `src/app/blog/page.tsx`
- `src/app/whitepapers/page.tsx`
- `src/app/news/page.tsx`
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
- `src/app/services/*/route.ts`
- `src/app/about-us/route.ts`
- `src/app/certifications/route.ts`
- `src/app/resources/route.ts`
- `src/app/introduction-deck/route.ts`
- `src/app/glossary/route.ts`
- `src/app/manuals/route.ts`
- `src/app/t/**/page.tsx`
- `src/app/sitemap.ts`
- `src/lib/publications/blog-publication-records.ts`
- `src/lib/publications/whitepaper-publication-records.ts`
- `src/lib/publications/news-publication-records.ts`
- `src/lib/publications/use-case-publication-records.ts`
- `src/lib/publications/aip-demo-publication-records.ts`
- `src/lib/publications/acp-demo-publication-records.ts`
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
