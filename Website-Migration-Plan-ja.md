# Website Migration Plan (JA)

## 目的

このページは、現在の `https://www.querypie.com/ja` ウェブサイトを `corp-web-japan` に置き換えるための migration dashboard です。

判定基準は単なるコンテンツ量ではなく、既存の `querypie.com/ja` の public content/functionality が、`corp-web-japan` の local public route によって実際に置き換えられているかどうかです。

## 基準時点

- 目標: 現在の日本サイト `https://www.querypie.com/ja` を `corp-web-japan` に置き換える
- 基準 snapshot: 2026-05-17 01:30:49 KST に確認した latest `origin/main`
- 基準 SHA: `ec651e16a2ea65978023bc415645ebedbc65a479`
- 基準 commit time: `2026-05-17 00:57:53 KST`
- 基準 commit title: `feat: publish ACP platform pages (#559)`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

この文書は古い planning note や README の stale な記述ではなく、上記 SHA 時点の実際の route/content/sitemap 実装を基準にしています。

## 要約

latest `main` では replacement readiness が大きく前進しています。

- company pages、legal/policy pages、AIP/ACP/FDE platform-service pages が public local route に昇格しました。
- resource、publication、demo、event 系はすでに local public list/detail flow を持っています。
- 現在残っている migration blocker はかなり限定されています。
  - ACP child pages 4件は preview page があるものの、public `/platform/security/*` route はまだ upstream `querypie.com/ja` に redirect します。
  - `/services/aip` と `/platform/ai/aihub` はまだ upstream AIP page に redirect します。
  - pricing/plans と key-values は public scope decision が必要です。

つまり、現在は「site の大部分の public surface は local に移行済みで、残作業は一部の platform/security alias と pricing/key-values の scope decision に集中している」段階です。

## Readiness at a glance

- `corp-web-japan` がすでに local で所有している主要 public entrypoint: 28件
  - `/`
  - `/solutions/ai-crew`, `/solutions/ai-dashi`
  - `/blog`, `/whitepapers`, `/news`, `/resources`, `/events`
  - `/introduction-deck`, `/glossary`, `/manuals`
  - `/use-cases`, `/demo/aip`, `/demo/acp`
  - `/contact-us`
  - `/about-us`, `/certifications`
  - `/cookie-preference`, `/eula`, `/privacy-policy`, `/terms-of-service`
  - `/platforms/aip`, `/platforms/aip/integrations`, `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway`
  - `/platforms/acp`, `/platforms/acp/integrations`
  - `/services/fde`
- まだ upstream `querypie.com/ja` に redirect する public route: 6件
  - `/services/aip`
  - `/platform/ai/aihub`
  - `/platform/security/database-access-controller`
  - `/platform/security/kubernetes-access-controller`
  - `/platform/security/system-access-controller`
  - `/platform/security/web-access-controller`
- まだ `/t/*` 配下に残る preview/local-only entrypoint: 7件
  - `/t/platforms/acp/database-access-controller`
  - `/t/platforms/acp/kubernetes-access-controller`
  - `/t/platforms/acp/system-access-controller`
  - `/t/platforms/acp/web-access-controller`
  - `/t/plans`, `/t/plans/aip`, `/t/plans/acp`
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

- Company rollout が完了しました。
  - `/about-us`, `/certifications` は public local `page.tsx` route です。
- Legal / policy rollout が完了しました。
  - `/cookie-preference`, `/eula`, `/privacy-policy`, `/privacy-policy/:slug`, `/terms-of-service` は public local route です。
  - `/eula` と `/terms-of-service` は route-adjacent `content.mdx` を使用します。
  - `/privacy-policy` は `src/content/privacy-policy/*.mdx` の version records を使用します。
- Platform/service rollout が大きく進みました。
  - `/platforms/aip`, `/platforms/aip/integrations`, `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway` は public local route です。
  - `/platforms/acp`, `/platforms/acp/integrations` は public local route です。
  - `/services/fde` は public local route です。
  - `/services/acp`, `/platform/ai/aip`, `/platform/ai/aip/fde-services`, `/platform/ai/aip/usage-based-llm`, `/platform/ai/aip/mcp-gateway` は local canonical route に redirect します。
- 残る upstream redirect 範囲は縮小しました。
  - `/services/aip` と `/platform/ai/aihub` はまだ upstream AIP page に redirect します。
  - ACP child public routes である `/platform/security/*` 4件はまだ upstream ACP solution pages に redirect します。
- Preview `/t/*` の範囲も縮小しました。
  - 残る public-rollout candidate は ACP child pages 4件と plans/pricing preview 3件です。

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
| AIP platform | local public pages, one upstream alias remains | [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations); `/services/aip` redirects upstream | mostly migrated | `/services/aip` alias policy を決定 | P0 / policy |
| ACP platform | landing/integrations local; child pages partial | [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations); `/platform/security/*` redirects upstream | partial | ACP child pages public rollout を決定 | P0 |
| FDE service | local public page | [`/services/fde`](https://stage.querypie.ai/services/fde) | migrated | 現状維持 | Done |
| Plans / pricing | preview only | [`/t/plans`](https://stage.querypie.ai/t/plans), [`/t/plans/aip`](https://stage.querypie.ai/t/plans/aip), [`/t/plans/acp`](https://stage.querypie.ai/t/plans/acp); `/pricing/calculator` は `notFound()` | scope decision needed | public pricing/plans route strategy を決定 | P1 |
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
- [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations), [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway) — core AIP platform public local routes
- [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations) — ACP landing/integrations public local routes
- [`/services/fde`](https://stage.querypie.ai/services/fde) — FDE public local route

### まだ upstream redirect が残る public routes

- [`/services/aip`](https://stage.querypie.ai/services/aip) は upstream `https://www.querypie.com/ja/solutions/aip` に redirect します。
- [`/platform/ai/aihub`](https://stage.querypie.ai/platform/ai/aihub) は upstream AIP page に redirect します。
- ACP child pages はまだ upstream に redirect します。
  - [`/platform/security/database-access-controller`](https://stage.querypie.ai/platform/security/database-access-controller)
  - [`/platform/security/kubernetes-access-controller`](https://stage.querypie.ai/platform/security/kubernetes-access-controller)
  - [`/platform/security/system-access-controller`](https://stage.querypie.ai/platform/security/system-access-controller)
  - [`/platform/security/web-access-controller`](https://stage.querypie.ai/platform/security/web-access-controller)

### Scope decision が必要な範囲

- Plans / pricing: `/t/plans`, `/t/plans/aip`, `/t/plans/acp` は preview routes として存在します。`/pricing/calculator` は `notFound()` helper page です。
- Key values: latest main には Japan-site local public counterpart がありません。

## 推奨 migration 順序

### P0 — 残る public replacement blockers

1. ACP child page public rollout を決定する。
2. `/services/aip` と `/platform/ai/aihub` の AIP legacy/service alias policy を決定する。

### P1 — public scope decisions

1. plans/pricing の public route strategy を決定する。
2. sitemap/indexing policy を follow-up する。`/privacy-policy` と `/terms-of-service` は public local pages ですが、latest `src/app/sitemap.ts` の static entry には含まれていません。

### P2 — optional scope

1. `key-values` を Japan-site replacement scope に含めるか決定する。
2. long-tail compatibility redirects は、target が誤っている、または broken である証拠がある場合のみ整理する。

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
    D8[AIP / ACP main + integrations]
    D9[FDE]
  end

  subgraph P0[P0 / remaining public replacement blockers]
    P01[ACP child pages<br/>/platform/security/*]
    P02[AIP aliases<br/>/services/aip<br/>/platform/ai/aihub]
  end

  subgraph P1[P1 / scope decision]
    P11[Plans / pricing<br/>/t/plans/*]
    P12[Sitemap / indexing policy]
  end

  subgraph P2[P2 / optional]
    P21[Key values]
    P22[Long-tail redirects]
  end
```

## 実務上の解釈

「latest `origin/main` 基準で `corp-web-japan` はすでに `querypie.com/ja` を置き換えられるか？」という問いへの答えは次のとおりです。

- ほとんどの public surface はすでに local に置き換えられています。
- ただし full replacement には、まだいくつかの upstream redirect と scope decision が残っています。
- 最も重要な blocker は ACP child page public rollout と AIP legacy/service alias policy です。
- pricing/plans と key-values は明確な migration blocker というより public-scope decision です。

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
- `src/app/platforms/aip/page.tsx`
- `src/app/platforms/aip/integrations/page.tsx`
- `src/app/platforms/aip/usage-based-llm/page.tsx`
- `src/app/platforms/aip/mcp-gateway/page.tsx`
- `src/app/platforms/acp/page.tsx`
- `src/app/platforms/acp/integrations/page.tsx`
- `src/app/services/aip/route.ts`
- `src/app/services/acp/route.ts`
- `src/app/services/fde/page.tsx`
- `src/app/platform/ai/aihub/route.ts`
- `src/app/platform/security/*/route.ts`
- `src/app/t/platforms/acp/*/page.tsx`
- `src/app/t/plans/page.tsx`
- `src/app/t/plans/aip/page.tsx`
- `src/app/t/plans/acp/page.tsx`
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
