# Website Migration Plan (JA)

## 目的

このページは、現在の `https://www.querypie.com/ja` ウェブサイトを `corp-web-japan` に置き換えるための migration dashboard です。

判定基準は単なるコンテンツ量ではなく、既存の `querypie.com/ja` の public content/functionality が、`corp-web-japan` の local public route によって実際に置き換えられているかどうかです。

## 基準時点

- 目標: 現在の日本サイト `https://www.querypie.com/ja` を `corp-web-japan` に置き換える
- 基準 snapshot: 2026-05-17 22:11:28 KST の latest `origin/main`
- 基準 SHA: `62cd9dc800df86c90eca967e8fb4fe37464394e5`
- 基準 commit time: `2026-05-17 22:11:28 KST`
- 基準 commit title: `fix: align ACP child FAQ UI with live page (#570)`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

この文書は古い planning note や README の stale な記述ではなく、上記 SHA 時点の実際の route/content/sitemap 実装を基準にしています。

## 要約

latest `main` では replacement readiness がさらに一段階進みました。

- ACP child pages 4件が preview-only route から public local route に昇格しました。
- public `/platform/security/*` routes も、upstream `querypie.com/ja` ではなく local `/platforms/acp/*` canonical routes に redirect します。
- Plans/pricing preview も `/plans`, `/plans/aip`, `/plans/acp` の public local route に昇格し、`/pricing` は `/plans` に redirect します。
- company pages、legal/policy pages、AIP/ACP/FDE platform-service pages、publication/resource/demo/event families は引き続き local public route 体系を維持しています。
- 現在残っている migration blocker はさらに限定されています。
  - `/services/aip` と `/platform/ai/aihub` はまだ upstream AIP page に redirect します。
  - `key-values` は public replacement scope に含めるかどうかの scope decision が必要です。
  - `/privacy-policy` と `/terms-of-service` は public local page ですが、まだ sitemap static entry には含まれていないため、indexing policy の確認が必要です。

つまり、現在は「site の大部分の public surface と plans/pricing まで local に移行済みで、残作業は AIP legacy/service alias と key-values の scope decision に集中している」段階です。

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
- まだ upstream `querypie.com/ja` に redirect する public route: 2件
  - `/services/aip`
  - `/platform/ai/aihub`
- local public canonical route に redirect する主な compatibility route:
  - `/services/acp` → `/platforms/acp`
  - `/platform/ai/aip` → `/platforms/aip`
  - `/platform/ai/aip/fde-services` → `/services/fde`
  - `/platform/ai/aip/usage-based-llm` → `/platforms/aip/usage-based-llm`
  - `/platform/ai/aip/mcp-gateway` → `/platforms/aip/mcp-gateway`
  - `/platform/security/database-access-controller` → `/platforms/acp/database-access-controller`
  - `/platform/security/kubernetes-access-controller` → `/platforms/acp/kubernetes-access-controller`
  - `/platform/security/system-access-controller` → `/platforms/acp/system-access-controller`
  - `/platform/security/web-access-controller` → `/platforms/acp/web-access-controller`
  - `/pricing` → `/plans`
- まだ `/t/*` 配下に残る preview/local-only migration entrypoint: 0件
  - 以前の `/t/platforms/acp/*` routes は `/platforms/acp/*` public pages に昇格しました。
  - 以前の `/t/plans/*` routes は `/plans/*` public pages に昇格しました。
- すでに実装済みの local/public detail-route family: 11件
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

## 今回の latest main で前回版から変わった点

- ACP child rollout が完了しました。
  - `/platforms/acp/database-access-controller`, `/platforms/acp/kubernetes-access-controller`, `/platforms/acp/system-access-controller`, `/platforms/acp/web-access-controller` は public local `page.tsx` route です。
  - 既存の `/platform/security/*` routes は upstream redirect ではなく、対応する `/platforms/acp/*` route に 307 redirect します。
  - この4件の public local route は `src/app/sitemap.ts` の static routes にも含まれています。
- Plans/pricing rollout が完了しました。
  - `/plans`, `/plans/aip`, `/plans/acp` は public local `page.tsx` route です。
  - `/pricing` は `/plans` に 307 redirect します。
  - `/pricing/calculator` は引き続き `notFound()` helper page であり、別個の public calculator implementation とは見なしません。
- 残る upstream redirect 範囲は縮小しました。
  - `/services/aip` と `/platform/ai/aihub` だけが、upstream AIP page に redirect する主要な public replacement gap として残っています。
- Preview `/t/*` migration backlog は解消されました。
  - 以前 `/t/*` 配下にあった ACP child pages と plans/pricing preview routes はすべて public routes に昇格しました。
- 既存の完了状態は維持されています。
  - company、legal/policy、publications、resources、use-cases/demos、events、AIP main/integrations/feature pages、ACP main/integrations、FDE は local public 体系を維持しています。

## Dashboard

| 領域 | latest main の public 状態 | 根拠 | Replacement readiness | 次の action | 優先度 |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | [`/`](https://stage.querypie.ai/) | ready | 現状維持 | Done |
| Solutions | local public pages | [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew), [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | ready | 現状維持 | Done |
| Contact | local public page + local submit flow | [`/contact-us`](https://stage.querypie.ai/contact-us), `/contact-us/submit` | ready | 現状維持 | Done |
| Company | local public pages | [`/about-us`](https://stage.querypie.ai/about-us), [`/certifications`](https://stage.querypie.ai/certifications) | migrated | 現状維持 | Done |
| Legal / policy | local public pages | [`/cookie-preference`](https://stage.querypie.ai/cookie-preference), [`/eula`](https://stage.querypie.ai/eula), [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) | migrated | sitemap/indexing policy を別途確認 | Done / follow-up |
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
| Plans / pricing | local public pages | [`/plans`](https://stage.querypie.ai/plans), [`/plans/aip`](https://stage.querypie.ai/plans/aip), [`/plans/acp`](https://stage.querypie.ai/plans/acp); `/pricing` は `/plans` に redirect | migrated | 現状維持; `/pricing/calculator` は helper `notFound()` として維持 | Done |
| AIP platform | local public pages, two upstream aliases remain | [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations), [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway); `/services/aip`, `/platform/ai/aihub` redirect upstream | mostly migrated | AIP alias policy を決定 | P0 / policy |
| ACP platform | landing/integrations/child pages local | [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations), `/platforms/acp/*` child pages | migrated | 現状維持 | Done |
| FDE service | local public page | [`/services/fde`](https://stage.querypie.ai/services/fde) | migrated | 現状維持 | Done |
| Key values | local page なし | latest main に dedicated route なし | scope decision needed | Japan-site scope に含めるか決定 | P2 |

## Family別詳細

### 完了した public local surfaces

- [`/`](https://stage.querypie.ai/) — local public top page
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew), [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) — local public solution pages
- [`/contact-us`](https://stage.querypie.ai/contact-us) — `/contact-us/submit` を持つ local public page
- [`/about-us`](https://stage.querypie.ai/about-us), [`/certifications`](https://stage.querypie.ai/certifications) — company pages は public local routes に昇格済み
- [`/cookie-preference`](https://stage.querypie.ai/cookie-preference), [`/eula`](https://stage.querypie.ai/eula), [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) — legal/policy pages は public local routes に昇格済み
- [`/blog`](https://stage.querypie.ai/blog), [`/whitepapers`](https://stage.querypie.ai/whitepapers), [`/news`](https://stage.querypie.ai/news) — local public publication list/detail routes
- [`/resources`](https://stage.querypie.ai/resources), [`/introduction-deck`](https://stage.querypie.ai/introduction-deck), [`/glossary`](https://stage.querypie.ai/glossary), [`/manuals`](https://stage.querypie.ai/manuals) — local public resource hub and resource detail families
- [`/use-cases`](https://stage.querypie.ai/use-cases), [`/demo/aip`](https://stage.querypie.ai/demo/aip), [`/demo/acp`](https://stage.querypie.ai/demo/acp) — local public use-case/demo list/detail routes
- [`/events`](https://stage.querypie.ai/events) — local public list plus `/events/:id/:slug` detail family
- [`/plans`](https://stage.querypie.ai/plans), [`/plans/aip`](https://stage.querypie.ai/plans/aip), [`/plans/acp`](https://stage.querypie.ai/plans/acp) — plans/pricing pages は public local routes に昇格済み
- [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations), [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway) — core AIP platform public local routes
- [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations), [`/platforms/acp/database-access-controller`](https://stage.querypie.ai/platforms/acp/database-access-controller), [`/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/platforms/acp/kubernetes-access-controller), [`/platforms/acp/system-access-controller`](https://stage.querypie.ai/platforms/acp/system-access-controller), [`/platforms/acp/web-access-controller`](https://stage.querypie.ai/platforms/acp/web-access-controller) — ACP landing/integrations/child pages は public local routes に昇格済み
- [`/services/fde`](https://stage.querypie.ai/services/fde) — FDE public local route

### まだ upstream redirect が残る public routes

- [`/services/aip`](https://stage.querypie.ai/services/aip) は upstream `https://www.querypie.com/ja/solutions/aip` に redirect します。
- [`/platform/ai/aihub`](https://stage.querypie.ai/platform/ai/aihub) は upstream AIP page に redirect します。

### Scope decision が必要な範囲

- Key values: latest main には Japan-site local public counterpart がありません。現在の `querypie.com/ja` replacement scope に必ず含めるべきかを決定する必要があります。

## 推奨 migration 順序

### P0 — 残る public replacement blocker

1. `/services/aip` と `/platform/ai/aihub` の AIP legacy/service alias policy を決定する。

### P1 — public scope / indexing follow-up

1. `key-values` を Japan-site replacement scope に含めるか決定する。
2. sitemap/indexing policy を follow-up する。`/privacy-policy` と `/terms-of-service` は public local pages ですが、latest `src/app/sitemap.ts` の static entry には含まれていません。

### P2 — optional scope

1. long-tail compatibility redirects は、target が誤っている、または broken である証拠がある場合のみ整理する。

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
    P01[AIP aliases<br/>/services/aip<br/>/platform/ai/aihub]
  end

  subgraph P1[P1 / scope / indexing decision]
    P11[Key values]
    P12[Sitemap / indexing policy]
  end

  subgraph P2[P2 / optional]
    P21[Long-tail redirects]
  end
```

## 実務上の解釈

「latest `origin/main` 基準で `corp-web-japan` はすでに `querypie.com/ja` を置き換えられるか？」という問いへの答えは次のとおりです。

- ほとんどの public surface はすでに local に置き換えられています。
- 以前 blocker だった ACP child pages と plans/pricing も public local routes に昇格しました。
- full replacement には、`/services/aip` と `/platform/ai/aihub` の upstream redirects、および `key-values` の scope decision が残っています。
- `/privacy-policy` と `/terms-of-service` の sitemap inclusion は migration blocker ではなく indexing-policy follow-up です。

## 確認した latest main 根拠ファイル

- `README.md`
- `src/app/page.tsx`
- `src/app/sitemap.ts`
- `src/app/about-us/page.tsx`
- `src/app/certifications/page.tsx`
- `src/app/contact-us/page.tsx`
- `src/app/contact-us/submit/route.ts`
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
- `src/app/platform/security/*/route.ts`
- `src/app/blog/page.tsx`, `src/app/whitepapers/page.tsx`, `src/app/news/page.tsx`
- `src/app/resources/page.tsx`, `src/app/introduction-deck/page.tsx`, `src/app/glossary/page.tsx`, `src/app/manuals/page.tsx`
- `src/app/use-cases/page.tsx`, `src/app/demo/aip/page.tsx`, `src/app/demo/acp/page.tsx`, `src/app/events/page.tsx`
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
