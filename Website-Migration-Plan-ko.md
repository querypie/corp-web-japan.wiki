# Website Migration Plan (KO)

## 목적

이 페이지는 현재 `https://www.querypie.com/ja` 웹사이트를 `corp-web-japan`으로 대체하기 위한 migration dashboard입니다.

판정 기준은 단순한 콘텐츠 양이 아니라, 기존 `querypie.com/ja`의 public content/functionality가 `corp-web-japan`의 local public route로 실제 대체되었는지입니다.

## 기준 시점

- 목표: 현재 일본 웹사이트 `https://www.querypie.com/ja` 를 `corp-web-japan`으로 대체
- 기준 snapshot: 2026-05-17 22:11:28 KST의 latest `origin/main`
- 기준 SHA: `62cd9dc800df86c90eca967e8fb4fe37464394e5`
- 기준 commit time: `2026-05-17 22:11:28 KST`
- 기준 commit title: `fix: align ACP child FAQ UI with live page (#570)`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

이 문서는 오래된 기획 문서나 README의 stale 문구가 아니라, 위 SHA 시점의 실제 route/content/sitemap 구현 상태를 기준으로 작성합니다.

## 핵심 결론

latest `main` 기준으로 replacement readiness는 이전 문서보다 다시 한 단계 전진했습니다.

- ACP child pages 4개가 preview-only 상태에서 public local route로 승격되었습니다.
- `/platform/security/*` public routes도 이제 upstream `querypie.com/ja`가 아니라 local `/platforms/acp/*` canonical routes로 redirect합니다.
- Plans/pricing preview도 `/plans`, `/plans/aip`, `/plans/acp` public local route로 승격되었고, `/pricing`은 `/plans`로 redirect합니다.
- company pages, legal/policy pages, AIP/ACP/FDE platform-service pages, publication/resource/demo/event families는 계속 local public route 체계를 유지합니다.
- 현재 남은 migration blocker는 더 좁아졌습니다.
  - `/services/aip`와 `/platform/ai/aihub`는 아직 upstream AIP page로 redirect됩니다.
  - `key-values`는 public replacement 범위에 포함할지 scope decision이 필요합니다.
  - `/privacy-policy`와 `/terms-of-service`는 public local page이지만 sitemap static entry에는 아직 없어서 indexing policy 확인이 남아 있습니다.

즉, 현재는 “사이트 대부분의 public surface와 plans/pricing까지 local로 이동했고, 남은 작업은 AIP legacy/service alias와 key-values scope 결정” 단계입니다.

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
- 여전히 upstream `querypie.com/ja`로 redirect되는 public route: 2개
  - `/services/aip`
  - `/platform/ai/aihub`
- public local canonical route로 redirect되는 주요 compatibility route:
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

## 이번 latest main에서 이전 문서 대비 달라진 점

- ACP child rollout 완료
  - `/platforms/acp/database-access-controller`, `/platforms/acp/kubernetes-access-controller`, `/platforms/acp/system-access-controller`, `/platforms/acp/web-access-controller`가 public local `page.tsx` route입니다.
  - 기존 `/platform/security/*` routes는 더 이상 upstream redirect가 아니라 대응 `/platforms/acp/*` route로 307 redirect합니다.
  - 해당 4개 public local route는 `src/app/sitemap.ts` static routes에도 포함되어 있습니다.
- Plans/pricing rollout 완료
  - `/plans`, `/plans/aip`, `/plans/acp`가 public local `page.tsx` route입니다.
  - `/pricing`은 `/plans`로 307 redirect합니다.
  - `/pricing/calculator`는 여전히 `notFound()` helper page이므로 별도 public calculator implementation으로 보지 않습니다.
- 남은 upstream redirect 범위 축소
  - `/services/aip`와 `/platform/ai/aihub`만 upstream AIP page로 redirect되는 주요 public replacement gap으로 남았습니다.
- Preview `/t/*` migration backlog 해소
  - 이전 문서에서 `/t/*` 아래에 남아 있던 ACP child pages와 plans/pricing preview routes는 모두 public route로 승격되었습니다.
- 기존 완료 상태 유지
  - company, legal/policy, publications, resources, use-cases/demos, events, AIP main/integrations/feature pages, ACP main/integrations, FDE는 local public 체계를 유지합니다.

## Dashboard

| 영역 | latest main의 public 상태 | 기준 근거 | Replacement readiness | 다음 액션 | 우선순위 |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | [`/`](https://stage.querypie.ai/) | ready | 현재 상태 유지 | Done |
| Solutions | local public pages | [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew), [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | ready | 현재 상태 유지 | Done |
| Contact | local public page + local submit flow | [`/contact-us`](https://stage.querypie.ai/contact-us), `/contact-us/submit` | ready | 현재 상태 유지 | Done |
| Company | local public pages | [`/about-us`](https://stage.querypie.ai/about-us), [`/certifications`](https://stage.querypie.ai/certifications) | migrated | 현재 상태 유지 | Done |
| Legal / policy | local public pages | [`/cookie-preference`](https://stage.querypie.ai/cookie-preference), [`/eula`](https://stage.querypie.ai/eula), [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) | migrated | sitemap/indexing policy만 별도 확인 | Done / follow-up |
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
| AIP platform | local public pages, two upstream aliases remain | [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations), [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway); `/services/aip`, `/platform/ai/aihub` upstream redirect | mostly migrated | AIP alias 정책 결정 | P0 / policy |
| ACP platform | landing/integrations/child pages local | [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations), `/platforms/acp/*` child pages | migrated | 현재 상태 유지 | Done |
| FDE service | local public page | [`/services/fde`](https://stage.querypie.ai/services/fde) | migrated | 현재 상태 유지 | Done |
| Key values | local 대응 page 없음 | latest main에서 전용 route 없음 | scope decision needed | 일본 사이트 범위 포함 여부 결정 | P2 |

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
- [`/cookie-preference`](https://stage.querypie.ai/cookie-preference), [`/eula`](https://stage.querypie.ai/eula), [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
  - legal/policy pages가 public local route로 승격됨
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

- [`/services/aip`](https://stage.querypie.ai/services/aip)
  - latest main에서 upstream `https://www.querypie.com/ja/solutions/aip`로 redirect됩니다.
  - `/platforms/aip`가 이미 local canonical 역할을 하므로, `/services/aip` alias를 local로 돌릴지 정책 결정이 필요합니다.
- [`/platform/ai/aihub`](https://stage.querypie.ai/platform/ai/aihub)
  - upstream AIP page로 redirect됩니다.

### Scope decision이 필요한 범위

- Key values
  - latest main에서 일본 사이트용 local public 대응 page가 없습니다.
  - 현재 `querypie.com/ja` replacement 범위에 반드시 포함해야 하는지 결정이 필요합니다.

## 권장 migration 순서

### P0 — 남은 public replacement blocker

1. AIP legacy/service aliases 정책 결정
   - `/services/aip`
   - `/platform/ai/aihub`

### P1 — public scope / indexing follow-up

1. `key-values`를 일본 사이트 replacement 범위에 포함할지 결정
2. sitemap/indexing policy follow-up
   - `/privacy-policy`와 `/terms-of-service`는 public local page이지만 latest `src/app/sitemap.ts` static entry에는 없습니다. 의도된 indexing 정책인지 별도 확인이 필요합니다.

### P2 — 선택적 scope

1. long-tail compatibility redirect는 실제 오류나 잘못된 target이 확인될 때만 정리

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

## 실무적 해석

질문이 “latest `origin/main` 기준으로 `corp-web-japan`이 이미 `querypie.com/ja`를 대체할 수 있는가?”라면 답은 다음과 같습니다.

- 대부분의 public surface는 이미 local로 대체되었습니다.
- 이전 blocker였던 ACP child pages와 plans/pricing도 public local route로 승격되었습니다.
- 전체 replacement 기준으로는 `/services/aip`, `/platform/ai/aihub` upstream redirects와 `key-values` scope decision이 남아 있습니다.
- `/privacy-policy`, `/terms-of-service` sitemap 포함 여부는 migration blocker라기보다 indexing policy follow-up입니다.

## 참고한 latest main 근거 파일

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
