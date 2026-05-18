# Website Migration Plan (KO)

## 목적

이 페이지는 현재 `https://www.querypie.com/ja` 웹사이트를 `corp-web-japan`으로 대체하기 위한 migration dashboard입니다.

판정 기준은 단순한 콘텐츠 양이 아니라, 기존 `querypie.com/ja`의 public content/functionality가 `corp-web-japan`의 local public route로 실제 대체되었는지입니다.

## 기준 시점

- 목표: 현재 일본 웹사이트 `https://www.querypie.com/ja` 를 `corp-web-japan`으로 대체
- 기준 snapshot: 2026-05-18 11:03:44 KST의 latest `origin/main`
- 기준 SHA: `558a679ab8e22be5e07d6ee8d75e3b975e1a4235`
- 기준 commit time: `2026-05-18 01:07:44 KST`
- 기준 commit title: `fix: route legacy content redirects to local pages (#573)`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

이 문서는 오래된 기획 문서나 README의 stale 문구가 아니라, 위 SHA 시점의 실제 route/content/sitemap 구현 상태를 기준으로 작성합니다.

## 핵심 결론

latest `main` 기준으로 `corp-web-japan`의 일본 사이트 replacement readiness는 “주요 public surface가 local replacement 상태”입니다.

- `/services/aip`, `/platform/ai/aihub`, `/platform/ai/aip`는 upstream `querypie.com/ja`로 나가지 않고 local `/platforms/aip` canonical page로 redirect합니다.
- ACP child pages, `/platform/security/*` compatibility routes, Plans/pricing, company pages, legal/policy pages, AIP/ACP/FDE platform-service pages, publication/resource/demo/event families는 local public route 체계를 유지합니다.
- `/privacy-policy`와 `/terms-of-service`는 public local page입니다. latest `src/app/sitemap.ts`는 두 legal page를 의도적으로 noindex public page로 주석 처리하고 sitemap에서 제외합니다.
- `key-values`는 별도 local page가 없지만, 실제 콘텐츠가 AIP page의 value-card section과 동일하므로 `/platforms/aip`의 해당 섹션으로 covered로 분류합니다. 별도 `/key-values` endpoint를 둘지는 route-policy/redirect 선택 사항입니다.
- public replacement 관점의 주요 upstream blocker는 현재 0개입니다.
- 남은 항목은 migration blocker라기보다 optional route-policy follow-up입니다.
  - `key-values` exact legacy URL을 local alias/redirect로 보존할지 여부만 별도 판단 대상입니다.
  - 그 외 long-tail redirect는 실제 404/잘못된 target이 확인될 때만 다루면 됩니다.

즉, 현재는 “일본 사이트의 주요 public surface는 local replacement 상태이고, 남은 작업은 long-tail compatibility 정책 확인” 단계입니다.

## Readiness at a glance

- `corp-web-japan`이 이미 local로 소유한 주요 public entrypoint: 35개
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
- 여전히 upstream `querypie.com/ja`로 redirect되는 주요 public replacement route: 0개
- public local canonical route로 redirect되는 주요 compatibility route:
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
- 아직 `/t/*` 아래에 남아 있는 preview/local-only migration entrypoint: 0개
  - 이전 `/t/platforms/acp/*` routes는 `/platforms/acp/*` public pages로 승격되었습니다.
  - 이전 `/t/plans/*` routes는 `/plans/*` public pages로 승격되었습니다.
- 이미 구현된 local/public detail-route family: 11개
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

## 이번 latest main에서 직전 문서 대비 달라진 점

- Legacy content redirects local 전환
  - `/company`가 local `/about-us`로 redirect합니다.
  - `/company/news`가 local `/news`로 redirect합니다.
  - `/ja/company/news`도 local `/news`로 redirect합니다.
  - `/api-docs.html`은 실제 replacement target인 `https://docs.querypie.com/ja/api-reference`로 redirect합니다.
- Legal sitemap/indexing policy 명확화
  - `src/app/sitemap.ts`에 `/privacy-policy`와 `/terms-of-service`가 public local legal page이지만 의도적으로 noindex이므로 sitemap에서 제외한다는 주석이 추가되었습니다.
  - 따라서 이전 문서의 “sitemap/indexing policy 확인 필요”는 더 이상 migration follow-up으로 보지 않습니다.
- 기존 완료 상태 유지
  - `/services/aip`, `/platform/ai/aihub`, `/platform/ai/aip`는 local `/platforms/aip` redirect 체계를 유지합니다.
  - ACP child pages와 `/platform/security/*` compatibility routes는 public local `/platforms/acp/*` 체계를 유지합니다.
  - Plans/pricing은 `/plans`, `/plans/aip`, `/plans/acp` public local route와 `/pricing` → `/plans` redirect 체계를 유지합니다.
  - company, legal/policy, publications, resources, use-cases/demos, events, AIP main/integrations/feature pages, ACP main/integrations, FDE는 local public 체계를 유지합니다.
- Preview `/t/*` migration backlog 없음
  - latest main에는 `src/app/t` route tree가 없습니다.

## Dashboard

| 영역 | latest main의 public 상태 | 기준 근거 | Replacement readiness | 다음 액션 | 우선순위 |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | [`/`](https://stage.querypie.ai/) | ready | 현재 상태 유지 | Done |
| Solutions | local public pages | [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew), [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | ready | 현재 상태 유지 | Done |
| Contact | local public page + local submit flow | [`/contact-us`](https://stage.querypie.ai/contact-us), `/contact-us/submit` | ready | 현재 상태 유지 | Done |
| Company | local public pages + local compatibility redirects | [`/about-us`](https://stage.querypie.ai/about-us), [`/certifications`](https://stage.querypie.ai/certifications); `/company` → `/about-us`, `/company/news` → `/news` | migrated | 현재 상태 유지 | Done |
| Legal / policy | local public pages; legal docs intentionally noindex | [`/cookie-preference`](https://stage.querypie.ai/cookie-preference), [`/eula`](https://stage.querypie.ai/eula), [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) | migrated | noindex/sitemap exclusion policy 유지 | Done |
| Blog | local public list + local detail family | MDX 29개, hidden 3개, redirect record 3개 | migrated | intentional hidden/redirect policy 유지 | Done |
| Whitepapers | local public list + local detail/download flow | MDX 30개, hidden 1개, redirect record 1개, gated 2개 | migrated | gating policy 유지 | Done |
| News | local public list + local detail family | MDX 14개, redirect record 0개 | migrated | 현재 상태 유지 | Done |
| Resources hub | local public list | [`/resources`](https://stage.querypie.ai/resources) | migrated | 현재 상태 유지 | Done |
| Introduction deck | local public list + local detail family | MDX 2개, gated 2개 | migrated | gating policy 유지 | Done |
| Glossary | local public list + local detail family | MDX 1개 | migrated | 현재 상태 유지 | Done |
| Manuals | local public list + local detail family | MDX 7개 | migrated | 현재 상태 유지 | Done |
| Use cases | local public list + local detail family | MDX 29개, [`/use-cases`](https://stage.querypie.ai/use-cases) | migrated | legacy `/demo/use-cases` redirect 유지 | Done |
| AIP demos | local public list + local detail family | MDX 1개, [`/demo/aip`](https://stage.querypie.ai/demo/aip) | migrated | 현재 상태 유지 | Done |
| ACP demos | local public list + local detail family | MDX 26개, [`/demo/acp`](https://stage.querypie.ai/demo/acp) | migrated | 현재 상태 유지 | Done |
| Events | local public list + local detail family | MDX 27개, hidden/redirect record 4개 | migrated | intentional redirect records 유지 | Done |
| Plans / pricing | local public pages | [`/plans`](https://stage.querypie.ai/plans), [`/plans/aip`](https://stage.querypie.ai/plans/aip), [`/plans/acp`](https://stage.querypie.ai/plans/acp); `/pricing` redirects to `/plans` | migrated | 현재 상태 유지; `/pricing/calculator`는 helper `notFound()`로 유지 | Done |
| AIP platform | local public pages + local compatibility redirects | [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations), [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway); `/services/aip`, `/platform/ai/aihub`, `/platform/ai/aip` → `/platforms/aip` | migrated | 현재 상태 유지 | Done |
| ACP platform | landing/integrations/child pages local | [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations), `/platforms/acp/*` child pages | migrated | 현재 상태 유지 | Done |
| FDE service | local public page | [`/services/fde`](https://stage.querypie.ai/services/fde) | migrated | 현재 상태 유지 | Done |
| Key values | AIP value section으로 covered | `/platforms/aip`의 value-card section이 live `/ja/key-values`와 동일 콘텐츠를 포함 | covered | exact legacy endpoint 보존 여부만 별도 route-policy 판단 | Optional |

## Family별 상세 상태

### 완료된 public local surfaces

- [`/`](https://stage.querypie.ai/)
  - local public top page
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew), [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)
  - local public solution pages
- [`/contact-us`](https://stage.querypie.ai/contact-us)
  - local public page와 `/contact-us/submit` submit flow 존재
- [`/about-us`](https://stage.querypie.ai/about-us), [`/certifications`](https://stage.querypie.ai/certifications)
  - company pages가 public local route로 승격됨
  - `/company`와 `/company/news`는 각각 local `/about-us`, `/news`로 redirect함
- [`/cookie-preference`](https://stage.querypie.ai/cookie-preference), [`/eula`](https://stage.querypie.ai/eula), [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
  - legal/policy pages가 public local route로 승격됨
  - `/privacy-policy`와 `/terms-of-service`는 의도적으로 noindex이며 sitemap에서 제외됨
- [`/blog`](https://stage.querypie.ai/blog), [`/whitepapers`](https://stage.querypie.ai/whitepapers), [`/news`](https://stage.querypie.ai/news)
  - publication list/detail routes가 local public 체계로 운영됨
- [`/resources`](https://stage.querypie.ai/resources), [`/introduction-deck`](https://stage.querypie.ai/introduction-deck), [`/glossary`](https://stage.querypie.ai/glossary), [`/manuals`](https://stage.querypie.ai/manuals)
  - resource hub와 resource detail families가 local public route로 운영됨
- [`/use-cases`](https://stage.querypie.ai/use-cases), [`/demo/aip`](https://stage.querypie.ai/demo/aip), [`/demo/acp`](https://stage.querypie.ai/demo/acp)
  - use-case/demo list/detail routes가 local public 체계로 운영됨
- [`/events`](https://stage.querypie.ai/events)
  - local public list와 `/events/:id/:slug` detail family가 존재함
- [`/plans`](https://stage.querypie.ai/plans), [`/plans/aip`](https://stage.querypie.ai/plans/aip), [`/plans/acp`](https://stage.querypie.ai/plans/acp)
  - plans/pricing page가 public local route로 승격됨
- [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations), [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway)
  - AIP platform 계열의 핵심 public local routes
- [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations), [`/platforms/acp/database-access-controller`](https://stage.querypie.ai/platforms/acp/database-access-controller), [`/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/platforms/acp/kubernetes-access-controller), [`/platforms/acp/system-access-controller`](https://stage.querypie.ai/platforms/acp/system-access-controller), [`/platforms/acp/web-access-controller`](https://stage.querypie.ai/platforms/acp/web-access-controller)
  - ACP landing/integrations/child pages가 public local route로 승격됨
- [`/services/fde`](https://stage.querypie.ai/services/fde)
  - FDE public local route

### 아직 upstream redirect가 남은 public routes

- latest main 기준 주요 public replacement route 중 upstream `querypie.com/ja`로 남아 있는 항목은 없습니다.
- [`/services/aip`](https://stage.querypie.ai/services/aip), [`/platform/ai/aihub`](https://stage.querypie.ai/platform/ai/aihub), [`/platform/ai/aip`](https://stage.querypie.ai/platform/ai/aip)는 local `/platforms/aip`로 307 redirect합니다.
- [`/company`](https://stage.querypie.ai/company)와 [`/company/news`](https://stage.querypie.ai/company/news)는 각각 local `/about-us`, `/news`로 307 redirect합니다.

### Scope / route-policy decision이 필요한 범위

- Key values
  - live `https://www.querypie.com/ja/key-values`는 standalone URL이지만, 실제 shipped content는 AIP page의 value-card section입니다.
  - latest main의 [`/platforms/aip`](https://stage.querypie.ai/platforms/aip)가 같은 `成果にこだわるエンタープライズAI` / `AI導入を、ワンストップで実現する３つの価値` section을 포함하므로 migration completeness 관점에서는 covered로 봅니다.
  - 별도 `/key-values` local alias/redirect를 둘지는 migration blocker가 아니라 long-tail compatibility 정책입니다.

## 권장 migration 순서

### P0 — 남은 public replacement blocker

- latest main 기준 주요 public replacement blocker는 없습니다.

### P1 — route-policy follow-up

1. `key-values` exact legacy URL 보존 여부 결정
   - 콘텐츠는 `/platforms/aip`의 value section으로 covered입니다.
   - 별도 `/key-values` alias/redirect는 long-tail compatibility 관점에서만 판단하면 됩니다.

### P2 — 선택적 scope

1. 그 외 long-tail compatibility redirect는 실제 오류나 잘못된 target이 확인될 때만 정리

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

## 실무적 해석

질문이 “latest `origin/main` 기준으로 `corp-web-japan`이 이미 `querypie.com/ja`를 대체할 수 있는가?”라면 답은 다음과 같습니다.

- 대부분의 public surface는 이미 local로 대체되었습니다.
- 이전 blocker였던 ACP child pages, plans/pricing, `/services/aip`, `/platform/ai/aihub`, `/platform/ai/aip`는 모두 local route 체계로 정리되었습니다.
- `/company`와 `/company/news`도 local replacement route로 redirect합니다.
- `/privacy-policy`, `/terms-of-service`는 public local page이며, sitemap 제외는 의도된 noindex 정책입니다.
- `key-values`는 `/platforms/aip` value section으로 covered이며, exact URL 보존 여부만 optional route-policy follow-up입니다.

## 참고한 latest main 근거 파일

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
