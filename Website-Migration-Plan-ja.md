# Website Migration Plan (JA)

## 目的

このページは、現在の `https://www.querypie.com/ja` ウェブサイトを `corp-web-japan` に置き換えるための migration dashboard です。

判定基準は単なるコンテンツ量ではなく、既存の `querypie.com/ja` の public content/functionality が、`corp-web-japan` の local public route によって実際に置き換えられているかどうかです。

## 基準時点

- 目標: 現在の日本サイト `https://www.querypie.com/ja` を `corp-web-japan` に置き換える
- 基準 snapshot: 2026-05-18 11:03:44 KST の latest `origin/main`
- 基準 SHA: `558a679ab8e22be5e07d6ee8d75e3b975e1a4235`
- 基準 commit time: `2026-05-18 01:07:44 KST`
- 基準 commit title: `fix: route legacy content redirects to local pages (#573)`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

この文書は古い planning note や README の stale な記述ではなく、上記 SHA 時点の実際の route/content/sitemap 実装を基準にしています。

## 要約

latest `main` 時点で、`corp-web-japan` の日本サイト replacement readiness は「主要な public surface が local replacement 済み」の状態です。

- `/services/aip`, `/platform/ai/aihub`, `/platform/ai/aip` は upstream `querypie.com/ja` には遷移せず、local `/platforms/aip` canonical page に redirect します。
- ACP child pages、`/platform/security/*` compatibility routes、Plans/pricing、company pages、legal/policy pages、AIP/ACP/FDE platform-service pages、publication/resource/demo/event families は local public route 体系を維持しています。
- `/privacy-policy` と `/terms-of-service` は public local page です。latest `src/app/sitemap.ts` では、この2つの legal page は意図的な noindex public page であるため sitemap から除外する、と明示されています。
- `key-values` は別個の local page を持ちませんが、実際のコンテンツは AIP page の value-card section と同一であるため、`/platforms/aip` の該当 section によって covered と分類します。別途 `/key-values` endpoint を維持するかどうかは route-policy/redirect の選択事項です。
- public replacement 観点の主要 upstream blocker は現在 0件です。
- 残っている項目は migration blocker ではなく optional route-policy follow-up です。
  - `key-values` exact legacy URL を local alias/redirect として保存するかどうかを判断します。
  - その他の long-tail redirect は、実際の 404 や誤った target が確認された場合のみ扱えば十分です。

つまり、現在は「日本サイトの主要 public surface は local replacement 済みで、残作業は long-tail compatibility policy の確認」という段階です。

## Readiness at a glance

- `corp-web-japan` がすでに local で所有している主要 public entrypoint: 35件
  - `/`
  - `/solutions/ai-crew`, `/solutions/ai-dashi`
  - `/blog`, `/whitepapers`, `/news`, `/resources`, `/events`
  - `/introduction-deck`, `/glossary`, `/manuals`
  - `/use-cases`, `/demo/aip`, `/demo/acp`
  - `/contact-us`
  - `/about-us`, `/certifications`
  - `/cookie-preference`, `/eula`, `/privacy-policy`, `/terms-of-service`
  - `/plans`, `/plans/aip`, `/plans/acp`
  - `/platforms/aip`, `/platforms/aip/integrations`, `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway`
  - `/platforms/acp`, `/platforms/acp/integrations`
  - `/platforms/acp/database-access-controller`, `/platforms/acp/kubernetes-access-controller`, `/platforms/acp/system-access-controller`, `/platforms/acp/web-access-controller`
  - `/services/fde`
- まだ upstream `querypie.com/ja` に redirect される主要 public replacement route: 0件
- public local canonical route に redirect される主要 compatibility route:
  - `/services/aip` → `/platforms/aip`
  - `/services/acp` → `/platforms/acp`
  - `/platform/ai/aihub` → `/platforms/aip`
  - `/platform/ai/aip` → `/platforms/aip`
  - `/platform/ai/aip/fde-services` → `/services/fde`
  - `/platform/ai/aip/usage-based-llm` → `/platforms/aip/usage-based-llm`
  - `/platform/ai/aip/mcp-gateway` → `/platforms/aip/mcp-gateway`
  - `/platform/security/database-access-controller` → `/platforms/acp/database-access-controller`
  - `/platform/security/kubernetes-access-controller` → `/platforms/acp/kubernetes-access-controller`
  - `/platform/security/system-access-controller` → `/platforms/acp/system-access-controller`
  - `/platform/security/web-access-controller` → `/platforms/acp/web-access-controller`
  - `/pricing` → `/plans`
  - `/company` → `/about-us`
  - `/company/news` → `/news`
- まだ `/t/*` 配下に残っている preview/local-only migration entrypoint: 0件
  - 以前の `/t/platforms/acp/*` routes は `/platforms/acp/*` public pages に昇格しました。
  - 以前の `/t/plans/*` routes は `/plans/*` public pages に昇格しました。
- 実装済みの local/public detail-route family: 11件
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
  - `/privacy-policy/:slug`

## 今回の latest main で前回文書から変わった点

- Legacy content redirects が local に切り替わりました
  - `/company` は local `/about-us` に redirect します。
  - `/company/news` は local `/news` に redirect します。
  - `/ja/company/news` も local `/news` に redirect します。
  - `/api-docs.html` は実際の replacement target である `https://docs.querypie.com/ja/api-reference` に redirect します。
- Legal sitemap/indexing policy が明確化されました
  - `src/app/sitemap.ts` に、`/privacy-policy` と `/terms-of-service` は public local legal page だが意図的に noindex であるため sitemap から除外する、というコメントが追加されています。
  - そのため、前回文書の「sitemap/indexing policy 確認」は migration follow-up としては扱いません。
- 既存の完了状態は維持されています
  - `/services/aip`, `/platform/ai/aihub`, `/platform/ai/aip` は local `/platforms/aip` redirect 体系を維持しています。
  - ACP child pages と `/platform/security/*` compatibility routes は public local `/platforms/acp/*` 体系を維持しています。
  - Plans/pricing は `/plans`, `/plans/aip`, `/plans/acp` public local route と `/pricing` → `/plans` redirect 体系を維持しています。
  - company、legal/policy、publications、resources、use-cases/demos、events、AIP main/integrations/feature pages、ACP main/integrations、FDE は local public 体系を維持しています。
- Preview `/t/*` migration backlog はありません
  - latest main には `src/app/t` route tree がありません。

## Dashboard

| 領域 | latest main の public 状態 | 根拠 | Replacement readiness | 次のアクション | 優先度 |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | [`/`](https://stage.querypie.ai/) | ready | 現状維持 | Done |
| Solutions | local public pages | [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew), [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | ready | 現状維持 | Done |
| Contact | local public page + local submit flow | [`/contact-us`](https://stage.querypie.ai/contact-us), `/contact-us/submit` | ready | 現状維持 | Done |
| Company | local public pages + local compatibility redirects | [`/about-us`](https://stage.querypie.ai/about-us), [`/certifications`](https://stage.querypie.ai/certifications); `/company` → `/about-us`, `/company/news` → `/news` | migrated | 現状維持 | Done |
| Legal / policy | local public pages; legal docs intentionally noindex | [`/cookie-preference`](https://stage.querypie.ai/cookie-preference), [`/eula`](https://stage.querypie.ai/eula), [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) | migrated | noindex/sitemap exclusion policy を維持 | Done |
| Blog | local public list + local detail family | MDX 29件、hidden 3件、redirect record 3件 | migrated | intentional hidden/redirect policy を維持 | Done |
| Whitepapers | local public list + local detail/download flow | MDX 30件、hidden 1件、redirect record 1件、gated 2件 | migrated | gating policy を維持 | Done |
| News | local public list + local detail family | MDX 14件、redirect record 0件 | migrated | 現状維持 | Done |
| Resources hub | local public list | [`/resources`](https://stage.querypie.ai/resources) | migrated | 現状維持 | Done |
| Introduction deck | local public list + local detail family | MDX 2件、gated 2件 | migrated | gating policy を維持 | Done |
| Glossary | local public list + local detail family | MDX 1件 | migrated | 現状維持 | Done |
| Manuals | local public list + local detail family | MDX 7件 | migrated | 現状維持 | Done |
| Use cases | local public list + local detail family | MDX 29件、[`/use-cases`](https://stage.querypie.ai/use-cases) | migrated | legacy `/demo/use-cases` redirect を維持 | Done |
| AIP demos | local public list + local detail family | MDX 1件、[`/demo/aip`](https://stage.querypie.ai/demo/aip) | migrated | 現状維持 | Done |
| ACP demos | local public list + local detail family | MDX 26件、[`/demo/acp`](https://stage.querypie.ai/demo/acp) | migrated | 現状維持 | Done |
| Events | local public list + local detail family | MDX 27件、hidden/redirect record 4件 | migrated | intentional redirect records を維持 | Done |
| Plans / pricing | local public pages | [`/plans`](https://stage.querypie.ai/plans), [`/plans/aip`](https://stage.querypie.ai/plans/aip), [`/plans/acp`](https://stage.querypie.ai/plans/acp); `/pricing` redirects to `/plans` | migrated | 現状維持; `/pricing/calculator` は helper `notFound()` のまま維持 | Done |
| AIP platform | local public pages + local compatibility redirects | [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations), [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway); `/services/aip`, `/platform/ai/aihub`, `/platform/ai/aip` → `/platforms/aip` | migrated | 現状維持 | Done |
| ACP platform | landing/integrations/child pages local | [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations), `/platforms/acp/*` child pages | migrated | 現状維持 | Done |
| FDE service | local public page | [`/services/fde`](https://stage.querypie.ai/services/fde) | migrated | 現状維持 | Done |
| Key values | AIP value section で covered | `/platforms/aip` の value-card section が live `/ja/key-values` と同一コンテンツを含む | covered | exact legacy endpoint を保存するかどうかだけ別途 route-policy 判断 | Optional |

## Family 別の詳細状態

### 完了した public local surfaces

- [`/`](https://stage.querypie.ai/)
  - local public top page
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew), [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)
  - local public solution pages
- [`/contact-us`](https://stage.querypie.ai/contact-us)
  - local public page と `/contact-us/submit` submit flow が存在します。
- [`/about-us`](https://stage.querypie.ai/about-us), [`/certifications`](https://stage.querypie.ai/certifications)
  - company pages は public local route に昇格済みです。
  - `/company` と `/company/news` はそれぞれ local `/about-us`, `/news` に redirect します。
- [`/cookie-preference`](https://stage.querypie.ai/cookie-preference), [`/eula`](https://stage.querypie.ai/eula), [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
  - legal/policy pages は public local route に昇格済みです。
  - `/privacy-policy` と `/terms-of-service` は意図的に noindex であり、sitemap から除外されています。
- [`/blog`](https://stage.querypie.ai/blog), [`/whitepapers`](https://stage.querypie.ai/whitepapers), [`/news`](https://stage.querypie.ai/news)
  - publication list/detail routes は local public 体系で運用されています。
- [`/resources`](https://stage.querypie.ai/resources), [`/introduction-deck`](https://stage.querypie.ai/introduction-deck), [`/glossary`](https://stage.querypie.ai/glossary), [`/manuals`](https://stage.querypie.ai/manuals)
  - resource hub と resource detail families は local public route として運用されています。
- [`/use-cases`](https://stage.querypie.ai/use-cases), [`/demo/aip`](https://stage.querypie.ai/demo/aip), [`/demo/acp`](https://stage.querypie.ai/demo/acp)
  - use-case/demo list/detail routes は local public 体系で運用されています。
- [`/events`](https://stage.querypie.ai/events)
  - local public list と `/events/:id/:slug` detail family が存在します。
- [`/plans`](https://stage.querypie.ai/plans), [`/plans/aip`](https://stage.querypie.ai/plans/aip), [`/plans/acp`](https://stage.querypie.ai/plans/acp)
  - plans/pricing page は public local route に昇格済みです。
- [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations), [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway)
  - AIP platform 系列の主要 public local routes です。
- [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations), [`/platforms/acp/database-access-controller`](https://stage.querypie.ai/platforms/acp/database-access-controller), [`/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/platforms/acp/kubernetes-access-controller), [`/platforms/acp/system-access-controller`](https://stage.querypie.ai/platforms/acp/system-access-controller), [`/platforms/acp/web-access-controller`](https://stage.querypie.ai/platforms/acp/web-access-controller)
  - ACP landing/integrations/child pages は public local route に昇格済みです。
- [`/services/fde`](https://stage.querypie.ai/services/fde)
  - FDE public local route です。

### まだ upstream redirect が残っている public routes

- latest main 基準で、主要 public replacement route のうち upstream `querypie.com/ja` に残っているものはありません。
- [`/services/aip`](https://stage.querypie.ai/services/aip), [`/platform/ai/aihub`](https://stage.querypie.ai/platform/ai/aihub), [`/platform/ai/aip`](https://stage.querypie.ai/platform/ai/aip) は local `/platforms/aip` に 307 redirect します。
- [`/company`](https://stage.querypie.ai/company) と [`/company/news`](https://stage.querypie.ai/company/news) はそれぞれ local `/about-us`, `/news` に 307 redirect します。

### Scope / route-policy decision が必要な範囲

- Key values
  - live `https://www.querypie.com/ja/key-values` は standalone URL ですが、実際の shipped content は AIP page の value-card section です。
  - latest main の [`/platforms/aip`](https://stage.querypie.ai/platforms/aip) は同じ `成果にこだわるエンタープライズAI` / `AI導入を、ワンストップで実現する３つの価値` section を含むため、migration completeness 観点では covered と見なします。
  - 別途 `/key-values` local alias/redirect を置くかどうかは migration blocker ではなく long-tail compatibility policy です。

## 推奨 migration 順序

### P0 — 残っている public replacement blocker

- latest main 基準で、主要 public replacement blocker はありません。

### P1 — route-policy follow-up

1. `key-values` exact legacy URL を保存するかどうかを決定
   - コンテンツは `/platforms/aip` の value section で covered です。
   - 別途 `/key-values` alias/redirect を置くかどうかは long-tail compatibility 観点でのみ判断すれば十分です。

### P2 — 選択的 scope

1. その他の long-tail compatibility redirect は、実際のエラーや誤った target が確認された場合のみ整理します。

## Suggested swim-lane view

```mermaid
flowchart LR
  subgraph Done[Done / strong local ownership]
    D1[Top + solutions]
    D2[Company + contact]
    D3[Legal / policy]
    D4[Publications]
    D5[Resources]
    D6[Use cases + demos]
    D7[Events]
    D8[Plans / pricing]
    D9[AIP / ACP main + integrations]
    D10[ACP child pages]
    D11[FDE]
  end

  subgraph P0[P0 / remaining public replacement blocker]
    P01[None on latest main]
  end

  subgraph P1[P1 / route-policy decision]
    P11[Key values exact URL policy]
  end

  subgraph P2[P2 / optional]
    P21[Other long-tail redirects]
  end
```

## 実務的な解釈

質問が「latest `origin/main` 基準で `corp-web-japan` はすでに `querypie.com/ja` を置き換えられるか？」であれば、答えは以下です。

- ほとんどの public surface はすでに local に置き換えられています。
- 以前 blocker だった ACP child pages、plans/pricing、`/services/aip`、`/platform/ai/aihub`、`/platform/ai/aip` はすべて local route 体系に整理されています。
- `/company` と `/company/news` も local replacement route に redirect します。
- `/privacy-policy` と `/terms-of-service` は public local page であり、sitemap からの除外は意図された noindex policy です。
- `key-values` は `/platforms/aip` value section で covered であり、exact URL を保存するかどうかだけが optional route-policy follow-up です。

## 参照した latest main の根拠ファイル

- `README.md`
- `src/app/page.tsx`
- `src/app/sitemap.ts`
- `src/app/about-us/page.tsx`
- `src/app/certifications/page.tsx`
- `src/app/contact-us/page.tsx`
- `src/app/contact-us/submit/route.ts`
- `src/app/company/route.ts`
- `src/app/company/news/route.ts`
- `src/app/cookie-preference/page.tsx`
- `src/app/eula/page.tsx`
- `src/app/privacy-policy/page.tsx`
- `src/app/privacy-policy/[slug]/page.tsx`
- `src/app/terms-of-service/page.tsx`
- `src/app/plans/page.tsx`
- `src/app/plans/aip/page.tsx`
- `src/app/plans/acp/page.tsx`
- `src/app/pricing/route.ts`
- `src/app/pricing/calculator/page.tsx`
- `src/app/platforms/aip/page.tsx`
- `src/app/platforms/aip/integrations/page.tsx`
- `src/app/platforms/aip/usage-based-llm/page.tsx`
- `src/app/platforms/aip/mcp-gateway/page.tsx`
- `src/app/platforms/acp/page.tsx`
- `src/app/platforms/acp/integrations/page.tsx`
- `src/app/platforms/acp/database-access-controller/page.tsx`
- `src/app/platforms/acp/kubernetes-access-controller/page.tsx`
- `src/app/platforms/acp/system-access-controller/page.tsx`
- `src/app/platforms/acp/web-access-controller/page.tsx`
- `src/app/services/aip/route.ts`
- `src/app/services/acp/route.ts`
- `src/app/services/fde/page.tsx`
- `src/app/platform/ai/aihub/route.ts`
- `src/app/platform/ai/aip/route.ts`
- `src/app/platform/security/*/route.ts`
- `src/app/blog/page.tsx`, `src/app/whitepapers/page.tsx`, `src/app/news/page.tsx`
- `src/app/resources/page.tsx`, `src/app/introduction-deck/page.tsx`, `src/app/glossary/page.tsx`, `src/app/manuals/page.tsx`
- `src/app/use-cases/page.tsx`, `src/app/demo/aip/page.tsx`, `src/app/demo/acp/page.tsx`, `src/app/events/page.tsx`
- `src/app/api-docs.html/route.ts`
- `src/content/**/*.mdx`

## Related pages

- [Website-Migration-Plan](Website-Migration-Plan)
- [Website-Migration-Plan-ko](Website-Migration-Plan-ko)
- [Website-Migration-Plan-ja](Website-Migration-Plan-ja)
- [Sitemap](Sitemap)
- [Route-Local-Authoring](Route-Local-Authoring)
- [Route-Local-Authoring-ko](Route-Local-Authoring-ko)
- [Blog](Blog)
- [WhitePapers](WhitePapers)
- [Events](Events)
