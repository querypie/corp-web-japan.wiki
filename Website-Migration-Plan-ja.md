# Website Migration Plan (JA)

## 目的

このページは、現在の `querypie.com/ja` ウェブサイトを `corp-web-japan` に置き換えるための migration dashboard です。

素早く状況を把握できるよう、次の観点を中心に整理します。
- 現在 `corp-web-japan` がすでに local で所有している範囲
- 一部のみ migration されている範囲
- まだ `querypie.com/ja` への依存が残っている範囲
- 重要度の優先順位に従って次に migration すべき範囲

## 基準時点

- 目標: 現在の日本サイト `https://www.querypie.com/ja` を `corp-web-japan` に置き換える
- 基準 snapshot: 2026-05-05 時点の latest `origin/main`
- 基準 SHA: `47399e816dd2a6a6de8badc26b831a0baa4f66ea`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

この文書は古い planning note ではなく、上記 SHA 時点の実際の repository 実装を基準にしています。

## 要約

2026-05-05 時点の latest `main` では、このサイトはもはや単純な redirect shell だけではありません。
公開サイトの重要な一部はすでに local ownership に移行していますが、多くの top-level public entrypoint が依然として `querypie.com/ja` へ redirect しているため、完全な replacement 準備が完了した状態ではありません。

readiness の要点:

- `corp-web-japan` がすでに local で所有している public entrypoint: 7
  - `/`
  - `/solutions/ai-crew`
  - `/solutions/ai-dashi`
  - `/blog`
  - `/whitepapers`
  - `/news`
  - `/contact-us`
- 依然として `querypie.com/ja` に依存する public redirect-backed entrypoint: 16
  - services: 3
  - demo list entrypoints: 3
  - resource entrypoints: 4
  - company entrypoints: 2
  - legal entrypoints: 4
- すでに `/t/*` 配下で用意されている preview/local-only migration entrypoint: 13
- すでに実装済みの local detail-route family: 7
  - `/blog/:id/:slug`
  - `/whitepapers/:id/:slug`
  - `/news/:id/:slug`
  - `/use-cases/:id/:slug`
  - `/demo/aip/:id/:slug`
  - `/demo/acp/:id/:slug`
  - `/events/:id/:slug`

結論:
- content migration 自体はかなり進んでいます。
- public entrypoint migration が依然として最大の blocker です。
- replacement を最も速く前進させる方法は、preview が十分に整った section を public canonical route に昇格し、family ごとの redirect 依存を除去することです。

## Dashboard

| 領域 | 2026-05-05 時点の public 状態 | 基準根拠 | Replacement readiness | 次の action | 優先順位 |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | `/` | ready | 現状維持 | Done |
| Solutions | local public pages | `/solutions/ai-crew`, `/solutions/ai-dashi` | ready | 現状維持 | Done |
| Contact | local public page + local submit flow | `/contact-us`, `/contact-us/submit` | ready | 現状維持 | Done |
| Blog | local public list + local detail family | MDX 29件, hidden 3件, redirect record 2件 | mostly ready | 完全な local ownership が必要なら redirect/shadow record の縮小を検討 | P1 |
| Whitepapers | local public list + local detail family | MDX 28件, hidden redirect shadow 1件, gated 15件 | mostly ready | 残る redirect shadow を維持するか判断 | P1 |
| News | local public list, local/external detail の混在 | MDX 14件, redirect record 12件 | partial | local ownership が必要なら external-style record の追加 migration を検討 | P1 |
| Use cases | public list はまだ redirect, local detail family は完了 | MDX 29件, `/demo/use-cases` は依然 redirect | partial | local list を public canonical route として rollout | P0 |
| AIP demos | public list はまだ redirect, local detail family は開始段階 | MDX 1件, `/demo/aip` は依然 redirect | partial | content corpus を拡張して local list を public rollout | P0 |
| ACP demos | public list はまだ redirect, local detail family は完了 | MDX 26件, `/demo/acp` は依然 redirect | partial | local list を public canonical route として rollout | P0 |
| Events | local detail family は存在, public list は launch-gated | MDX 22件, `/events` は `unblock` なしで `notFound()` | partial | launch gate を外して実際の public list を rollout | P0 |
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
- [`/whitepapers`](https://stage.querypie.ai/whitepapers)
  - local public list
  - local detail family: `/whitepapers/:id/:slug`
  - 基準時点 MDX 28件
- [`/news`](https://stage.querypie.ai/news)
  - local public list
  - local detail family: `/news/:id/:slug`
  - 基準時点 MDX 14件
  - ただし多くの record は frontmatter `redirectUrl` により外部 redirect を維持

### 一部は migration 済みだが、public entrypoint レイヤーでまだ詰まっている範囲

- Demo / showcase families
  - [`/demo/use-cases`](https://stage.querypie.ai/demo/use-cases)
    - 依然として `querypie.com/ja` へ redirect
    - local detail family: `/use-cases/:id/:slug`
    - 基準時点 local MDX 29件
  - [`/demo/aip`](https://stage.querypie.ai/demo/aip)
    - 依然として `querypie.com/ja` へ redirect
    - local detail family: `/demo/aip/:id/:slug`
    - 基準時点 local MDX 1件
  - [`/demo/acp`](https://stage.querypie.ai/demo/acp)
    - 依然として `querypie.com/ja` へ redirect
    - local detail family: `/demo/acp/:id/:slug`
    - 基準時点 local MDX 26件
- Events
  - [`/events`](https://stage.querypie.ai/events)
    - route は存在するが、現在の実装は launch-gated
    - local detail family: `/events/:id/:slug`
    - 基準時点 local MDX 22件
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
    - preview/local 対応 route が存在
    - 基準時点 local corpus:
      - introduction deck: MDX 2件
      - glossary: MDX 1件
      - manuals: MDX 1件

### 依然として外部依存が大きい範囲

- Legal / policy entrypoints
  - [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)
  - [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
  - [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)
  - [`/eula`](https://stage.querypie.ai/eula)
- 基準 snapshot ではすべて pure redirect route です。
- これは単なる抜け漏れではなく、明示的に scope を決めるべき項目です。

## 推奨 migration 順序

### P0 — replacement を妨げる public entrypoint blocker

現在の public navigation は依然としてユーザーを `querypie.com/ja` に送っています。
そのため、この範囲が最優先です。
ここが migration されるまで、`corp-web-japan` は現在の Japan site を完全には置き換えられません。

1. Services public rollout
   - `/t/services/aip` -> `/services/aip`
   - `/t/services/acp` -> `/services/acp`
   - `/t/services/fde` -> `/services/fde`
2. Company public rollout
   - `/t/about-us` -> `/about-us`
   - `/t/certifications` -> `/certifications`
3. Demo list public rollout
   - redirect-backed `/demo/use-cases`, `/demo/aip`, `/demo/acp` entrypoint を local list page に置き換える
   - すでに migration された local detail family を canonical target として維持する
4. Events public rollout
   - `/events` の temporary launch gate を外す
   - 既存 event corpus をベースに実際の local public list を提供する
5. Resource public rollout
   - `/resources`, `/introduction-deck`, `/glossary`, `/manuals` の最終 public IA を決める
   - redirect-backed entrypoint を local list/detail flow に置き換える

### P1 — すでに local 化された family の ownership をさらに深める

重要な作業ですが、P0 ほど直接的に public site shell replacement を妨げるものではありません。

1. News detail ownership
   - 現在 `/news` は local だが、14件中 12件が外部 redirect
   - replacement 目標として fully local detail page 化が必要か判断する
2. Blog detail cleanup
   - 現在は全体として strong local ownership
   - full local archive ownership が重要な場合に限り redirect/shadow case の縮小を検討
3. Whitepaper cleanup
   - 現在は全体として strong local ownership
   - 残る redirect shadow record が長期的にも必要か確認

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
    D4[Publications<br/>/blog<br/>/whitepapers]
    D5[News shell<br/>/news]
  end

  subgraph P0[P0 / must migrate to replace querypie.com/ja]
    P01[Services public rollout<br/>/services/aip<br/>/services/acp<br/>/services/fde]
    P02[Company public rollout<br/>/about-us<br/>/certifications]
    P03[Demo list rollout<br/>/demo/use-cases<br/>/demo/aip<br/>/demo/acp]
    P04[Events public rollout<br/>/events]
    P05[Resource hub rollout<br/>/resources<br/>/introduction-deck<br/>/glossary<br/>/manuals]
  end

  subgraph P1[P1 / deepen local ownership]
    P11[News detail localization<br/>12 redirect records remain]
    P12[Blog cleanup<br/>2 redirect records remain]
    P13[Whitepaper cleanup<br/>1 redirect shadow remains]
  end

  subgraph P2[P2 / optional or scope decision]
    P21[Legal localization<br/>cookie-preference<br/>terms-of-service<br/>privacy-policy<br/>eula]
  end
```

## 実務上の解釈

質問が「2026-05-05 時点で `corp-web-japan` はすでに `querypie.com/ja` を置き換えられるか？」であれば、

答えは次のとおりです。
- 全面的な replacement としてはまだ不可
- 重要な public family のいくつかはすでに可能
- 最も近い blocker は detail content の不足ではなく、redirect-backed top-level public entrypoint

つまり、
- content layer は大きく前進しており
- route rollout layer が残る核心課題です。

## Related pages

- [Website-Migration-Plan](Website-Migration-Plan)
- [Website-Migration-Plan-ko](Website-Migration-Plan-ko)
- [Website-Migration-Plan-ja](Website-Migration-Plan-ja)
- [Sitemap](Sitemap)
- [Route-Local-Authoring](Route-Local-Authoring)
- [Blog](Blog)
- [WhitePapers](WhitePapers)
- [Events](Events)
