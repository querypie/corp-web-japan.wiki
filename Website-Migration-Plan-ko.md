# Website Migration Plan (KO)

## 목적

이 페이지는 현재 `https://www.querypie.com/ja` 웹사이트를 `corp-web-japan`으로 대체하기 위한 migration dashboard입니다.

빠르게 현황을 파악할 수 있도록 다음을 중심으로 정리합니다.
- 현재 `corp-web-japan`이 이미 local public surface로 소유한 범위
- public surface는 존재하지만 아직 기존 사이트를 완전히 대체하지 못한 범위
- 여전히 `querypie.com/ja` 의존성이 남아 있는 범위
- latest `origin/main` 기준으로 다음 우선순위를 어디에 둬야 하는지

## 기준 시점

- 목표: 현재 일본 웹사이트 `https://www.querypie.com/ja` 를 `corp-web-japan`으로 대체
- 기준 snapshot: 2026-05-13 13:01:13 KST 시점 latest `origin/main`
- 기준 SHA: `069503a001669c9b13a98e10f2cc2db5e6f79e71`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

이 문서는 오래된 기획 문서가 아니라, 위 기준 SHA 시점의 실제 repository 구현 상태를 기준으로 작성합니다.

## 요약

2026-05-13 13:01 KST 기준 latest `main`에서 이 사이트는 더 이상 resource 계열이 preview/redirect 중심인 상태가 아닙니다.
`/resources`, `/introduction-deck`, `/glossary`, `/manuals` 가 모두 public canonical page로 승격되었고, 각 detail route도 public canonical 경로로 노출됩니다.
추가로 `/events` list도 latest main에서 canonical public route로 승격되었습니다. 반면 services / company / legal 계열 top-level entrypoint는 여전히 redirect-backed입니다. 또한 local news detail page는 sitemap/indexable surface로 승격되었습니다.

한눈에 보는 readiness:

- `corp-web-japan`이 이미 local로 소유한 public entrypoint: 15개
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
- 여전히 `querypie.com/ja` 에 의존하는 public redirect-backed entrypoint: 9개
  - services: 3
  - company entrypoints: 2
  - legal entrypoints: 4
- 이미 `/t/*` 아래에 준비된 preview/local-only migration entrypoint: 6개
  - `/t/about-us`
  - `/t/certifications`
  - `/t/cookie-preference`
  - `/t/services/aip`
  - `/t/services/acp`
  - `/t/services/fde`
- 이미 구현된 local/public detail-route family: 10개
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

핵심 결론:
- 이전 문서 기준의 핵심 blocker였던 resource hub rollout은 이미 latest main에서 상당 부분 해소되었습니다.
- 현재 가장 큰 blocker는 services / company rollout입니다.
- publications 쪽은 blog / whitepapers / news가 모두 local public list를 가지고 있고, resources 4종도 public canonical route로 올라왔습니다.
- replacement를 가장 빠르게 진전시키는 방법은 `/t/*` 아래에 남아 있는 services / company preview를 public canonical route로 승격하는 것입니다.

## 이번 latest main에서 이전 기준 대비 달라진 점

- Resource public rollout
  - `/resources`, `/introduction-deck`, `/glossary`, `/manuals` 가 모두 public canonical page가 되었습니다.
  - 각 family의 detail route도 `/introduction-deck/:id/:slug`, `/glossary/:id/:slug`, `/manuals/:id/:slug` 형태의 public canonical 경로로 승격되었습니다.
  - `src/app/sitemap.ts`에도 resource list/detail route가 반영되었습니다.
- News detail indexing rollout
  - redirect 대상이 아닌 local news detail route가 sitemap에 포함되기 시작했습니다.
  - `src/app/news/[id]/[slug]/page.tsx` metadata도 `robots.index = true`, `robots.follow = true`로 바뀌었습니다.
- Events public rollout
  - `/events` list가 canonical public route로 승격되었습니다.
  - `src/app/events/page.tsx` 는 더 이상 `unblock` gate를 사용하지 않으며 upcoming/past event 구성으로 public list를 제공합니다.
  - preview-only `/t/events` route는 latest main에서 제거되었습니다.
  - 이번 latest main 기준 event MDX corpus는 27개로 1개 증가했습니다.
- Additional preview-only migration surfaces
  - latest main에는 `/t/cookie-preference` preview route와 일부 AIP solution/service 하위 preview route가 추가되었습니다.
  - 이는 migration completeness 자체를 바꾸지는 않지만, 남은 preview surface inventory에는 반영해야 합니다.
- Preview-only resource routes 축소
  - `/t/resources`, `/t/introduction-deck`, `/t/glossary`, `/t/manuals` 는 latest main에서 더 이상 존재하지 않습니다.
  - preview-only `/t/*` 잔여 범위는 company / services 중심으로 줄었습니다.
- Content file naming normalization
  - blog / news / whitepapers / use-cases / demos / events MDX 파일명이 numeric-only에서 `id-slug` 기반으로 정규화되었습니다.
  - 이는 ownership 범위를 바꾸는 변화라기보다 content storage 정리 성격의 변화입니다.

## Dashboard

| 영역 | 2026-05-13 13:01 KST 기준 public 상태 | 기준 근거 | Replacement readiness | 다음 액션 | 우선순위 |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | `/` | ready | 현재 상태 유지 | Done |
| Solutions | local public pages | `/solutions/ai-crew`, `/solutions/ai-dashi` | ready | 현재 상태 유지 | Done |
| Contact | local public page + local submit flow | `/contact-us`, `/contact-us/submit` | ready | 현재 상태 유지 | Done |
| Blog | local public list + local detail family | MDX 29개, hidden/redirect policy 포함 | migrated | 현재 상태 유지 | Done |
| Whitepapers | local public list + local detail family | MDX 30개, hidden/redirect/gated policy 포함 | migrated | 현재 상태 유지 | Done |
| News | local public list + local detail family | MDX 14개, latest main 기준 redirect record 0개, local detail sitemap 포함 | migrated | 현재 상태 유지 | Done |
| Resources hub | local public list | `/resources` local public | migrated | 현재 상태 유지 | Done |
| Introduction deck | local public list + local detail family | MDX 2개, `/introduction-deck` public canonical | migrated | 현재 상태 유지 | Done |
| Glossary | local public list + local detail family | MDX 1개, `/glossary` public canonical | migrated | 현재 상태 유지 | Done |
| Manuals | local public list + local detail family | MDX 7개, `/manuals` public canonical | migrated | 현재 상태 유지 | Done |
| Use cases | local public list + local detail family | MDX 29개, `/demo/use-cases` local public, detail은 `/use-cases/:id/:slug` | migrated | 현재 상태 유지 | Done |
| AIP demos | local public list + local detail family | `/demo/aip` local public, detail은 `/demo/aip/:id/:slug` | migrated | 현재 상태 유지 | Done |
| ACP demos | local public list + local detail family | MDX 26개, `/demo/acp` local public | migrated | 현재 상태 유지 | Done |
| Events | local public list + local detail family | MDX 27개, `/events` public canonical | migrated | 현재 상태 유지 | Done |
| Services | public routes는 아직 redirect, preview pages 존재 | `/services/aip`, `/services/acp`, `/services/fde` redirect; `/t/services/*` 존재 | not yet migrated | preview pages를 public routes로 승격 | P0 |
| Company | public routes는 아직 redirect, preview pages 존재 | `/about-us`, `/certifications` redirect; `/t/about-us`, `/t/certifications` 존재 | not yet migrated | preview pages를 public routes로 승격 | P0 |
| Legal | redirect-only | `/cookie-preference`, `/terms-of-service`, `/privacy-policy`, `/eula` | scope decision needed | replacement 범위에 local legal pages 포함 여부 결정 | P2 |

## Family별 상세 상태

### 완료 또는 거의 완료

- [`/`](https://stage.querypie.ai/)
  - local public top page
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
  - local public page
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)
  - local public page
- [`/contact-us`](https://stage.querypie.ai/contact-us)
  - local public page
  - local submit flow 존재
- [`/blog`](https://stage.querypie.ai/blog)
  - local public list
  - local detail family: `/blog/:id/:slug`
  - 기준 시점 MDX 29개
  - hidden 3개, redirect record 3개
- [`/whitepapers`](https://stage.querypie.ai/whitepapers)
  - local public list
  - local detail family: `/whitepapers/:id/:slug`
  - 기준 시점 MDX 30개
  - hidden 1개, redirect record 1개, gated 2개
- [`/news`](https://stage.querypie.ai/news)
  - local public list
  - local detail family: `/news/:id/:slug`
  - 기준 시점 MDX 14개
  - latest main 기준 redirect record 없음
  - latest main 기준 non-redirect local detail route가 sitemap에 포함됨
- [`/resources`](https://stage.querypie.ai/resources)
  - local public list
  - resources hub가 public canonical route로 승격됨
- [`/introduction-deck`](https://stage.querypie.ai/introduction-deck)
  - local public list
  - local detail family: `/introduction-deck/:id/:slug`
  - 기준 시점 local MDX 2개
- [`/glossary`](https://stage.querypie.ai/glossary)
  - local public list
  - local detail family: `/glossary/:id/:slug`
  - 기준 시점 local MDX 1개
- [`/manuals`](https://stage.querypie.ai/manuals)
  - local public list
  - local detail family: `/manuals/:id/:slug`
  - 기준 시점 local MDX 7개
- [`/events`](https://stage.querypie.ai/events)
  - local public list
  - local detail family: `/events/:id/:slug`
  - 기준 시점 local MDX 27개
  - canonical public route로 승격되었고 upcoming / past event 구성을 제공
- [`/demo/use-cases`](https://stage.querypie.ai/demo/use-cases)
  - local public list
  - local detail family: `/use-cases/:id/:slug`
  - 기준 시점 local MDX 29개
- [`/demo/aip`](https://stage.querypie.ai/demo/aip)
  - local public list
  - local detail family: `/demo/aip/:id/:slug`
  - 기준 시점 local MDX 1개
- [`/demo/acp`](https://stage.querypie.ai/demo/acp)
  - local public list
  - local detail family: `/demo/acp/:id/:slug`
  - 기준 시점 local MDX 26개

### 일부 migration되었지만 public replacement 관점에서 아직 남은 범위

- Services
  - [`/services/aip`](https://stage.querypie.ai/services/aip)
  - [`/services/acp`](https://stage.querypie.ai/services/acp)
  - [`/services/fde`](https://stage.querypie.ai/services/fde)
    - 모두 public에서는 redirect 유지
    - `/t/services/*` 아래 local preview pages 존재
- Company
  - [`/about-us`](https://stage.querypie.ai/about-us)
  - [`/certifications`](https://stage.querypie.ai/certifications)
    - 모두 public에서는 redirect 유지
    - `/t/about-us`, `/t/certifications` 아래 local preview pages 존재

### 여전히 외부 의존성이 큰 범위

- Legal / policy entrypoints
  - [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)
  - [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
  - [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)
  - [`/eula`](https://stage.querypie.ai/eula)
- 기준 snapshot에서 모두 pure redirect route입니다.
- 이는 단순 누락이 아니라, replacement 범위에 실제 local page가 필요한지 먼저 결정해야 하는 항목입니다.

## 권장 migration 순서

### P0 — 아직 남아 있는 public migration blocker

이전 문서와 달리 demo list rollout, resource public rollout, events public rollout도 latest main에서 이미 상당 부분 끝났습니다.
현재 기존 querypie.com/ja public surface를 corp-web-japan이 온전히 대체하지 못한 축은 아래 두 묶음입니다.

1. Services public rollout
   - `/t/services/aip` -> `/services/aip`
   - `/t/services/acp` -> `/services/acp`
   - `/t/services/fde` -> `/services/fde`
2. Company public rollout
   - `/t/about-us` -> `/about-us`
   - `/t/certifications` -> `/certifications`

### P2 — 선택적이거나 별도 scope 결정이 필요한 항목

1. Legal page localization
   - `/cookie-preference`, `/terms-of-service`, `/privacy-policy`, `/eula` 를 local page로까지 대체해야 하는지 scope 판단 필요
2. Compatibility 및 long-tail redirect 정리
3. Public migration 완료 후 sitemap/indexing policy 마무리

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

## 실무적 해석

질문이 "2026-05-13 13:01 KST 기준으로 `corp-web-japan`이 이미 `querypie.com/ja` 를 대체할 수 있는가?" 라면,

답은 다음과 같습니다.
- demo / publication / resources / events / contact / top / solutions 기준으로는 이전보다 더 가까워졌음
- 하지만 전체 replacement 기준으로는 아직 아님
- 현재 가장 큰 blocker는 services / company rollout임

즉,
- content layer는 계속 진척되었고
- public route rollout layer도 resource 영역과 events list 영역에서 추가로 전진했으며
- 남은 핵심 과제는 company / services preview를 public canonical route로 승격하는 것입니다.

## 참고한 latest main 근거 파일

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
