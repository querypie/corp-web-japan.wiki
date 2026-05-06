# Website Migration Plan (KO)

## 목적

이 페이지는 현재 `querypie.com/ja` 웹사이트를 `corp-web-japan`으로 대체하기 위한 migration dashboard입니다.

빠르게 현황을 파악할 수 있도록 다음을 중심으로 정리합니다.
- 현재 `corp-web-japan`에서 이미 local로 소유한 범위
- 일부만 migration된 범위
- 아직 `querypie.com/ja` 의존성이 남아 있는 범위
- 중요도 우선순위에 따라 다음으로 migration해야 할 범위

## 기준 시점

- 목표: 현재 일본 웹사이트 `https://www.querypie.com/ja` 를 `corp-web-japan`으로 대체
- 기준 snapshot: 2026-05-06 시점 latest `origin/main`
- 기준 SHA: `7f232ea46cd8a368e27de44dcde5815684ee322b`
- Product repo: `querypie/corp-web-japan`
- Wiki repo: `querypie/corp-web-japan.wiki`

이 문서는 오래된 기획 문서가 아니라, 위 기준 SHA 시점의 실제 repository 구현 상태를 기준으로 작성합니다.

## 요약

2026-05-06 기준 latest `main`에서 이 사이트는 더 이상 단순 redirect shell만으로 구성되어 있지는 않습니다.
공개 사이트의 의미 있는 일부 범위는 이미 local ownership으로 전환되었지만, 다수의 top-level public entrypoint가 여전히 `querypie.com/ja` 로 redirect되므로 전체 replacement 준비가 끝난 상태는 아닙니다.

한눈에 보는 readiness:

- `corp-web-japan`이 이미 local로 소유한 public entrypoint: 7개
  - `/`
  - `/solutions/ai-crew`
  - `/solutions/ai-dashi`
  - `/blog`
  - `/whitepapers`
  - `/news`
  - `/contact-us`
- 여전히 `querypie.com/ja` 에 의존하는 public redirect-backed entrypoint: 16개
  - services: 3
  - demo list entrypoints: 3
  - resource entrypoints: 4
  - company entrypoints: 2
  - legal entrypoints: 4
- 이미 `/t/*` 아래에 준비된 preview/local-only migration entrypoint: 10개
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
- 이미 구현된 local detail-route family: 7개
  - `/blog/:id/:slug`
  - `/whitepapers/:id/:slug`
  - `/news/:id/:slug`
  - `/use-cases/:id/:slug`
  - `/demo/aip/:id/:slug`
  - `/demo/acp/:id/:slug`
  - `/events/:id/:slug`

핵심 결론:
- content migration 자체는 상당히 진척되었습니다.
- public entrypoint migration이 여전히 가장 큰 blocker입니다.
- replacement를 가장 빠르게 진전시키는 방법은 preview가 충분히 준비된 섹션을 public canonical route로 승격시키고, family별 redirect 의존성을 제거하는 것입니다.

## Dashboard

| 영역 | 2026-05-06 기준 public 상태 | 기준 근거 | Replacement readiness | 다음 액션 | 우선순위 |
| --- | --- | --- | --- | --- | --- |
| Top page | local public page | `/` | ready | 현재 상태 유지 | Done |
| Solutions | local public pages | `/solutions/ai-crew`, `/solutions/ai-dashi` | ready | 현재 상태 유지 | Done |
| Contact | local public page + local submit flow | `/contact-us`, `/contact-us/submit` | ready | 현재 상태 유지 | Done |
| Blog | local public list + local detail family | MDX 29개, hidden 3개, redirect record 2개 | mostly ready | 완전 local ownership이 필요하다면 redirect/shadow record 축소 검토 | P1 |
| Whitepapers | local public list + local detail family | MDX 28개, hidden redirect shadow 1개, gated 15개 | mostly ready | 남은 redirect shadow 유지 여부 결정 | P1 |
| News | local public list, local/external detail 혼합 | MDX 14개, redirect record 12개 | partial | local ownership이 필요하면 외부 redirect형 record 추가 이관 검토 | P1 |
| Use cases | public list는 아직 redirect, local detail family는 완료 | MDX 29개, `/demo/use-cases` 는 여전히 redirect | partial | local list를 public canonical route로 rollout | P0 |
| AIP demos | public list는 아직 redirect, local detail family는 시작 단계 | MDX 1개, `/demo/aip` 는 여전히 redirect | partial | content corpus 확장 후 local list public rollout | P0 |
| ACP demos | public list는 아직 redirect, local detail family는 완료 | MDX 26개, `/demo/acp` 는 여전히 redirect | partial | local list를 public canonical route로 rollout | P0 |
| Events | local detail family 존재, public list는 launch-gated | MDX 22개, `/events` 는 `unblock` 없으면 `notFound()` | partial | launch gate 제거 후 실제 public list rollout | P0 |
| Services | public routes는 아직 redirect, preview pages 존재 | `/services/aip`, `/services/acp`, `/services/fde` redirect; `/t/services/*` 존재 | partial | preview pages를 public routes로 승격 | P0 |
| Company | public routes는 아직 redirect, preview pages 존재 | `/about-us`, `/certifications` redirect; `/t/about-us`, `/t/certifications` 존재 | partial | preview pages를 public routes로 승격 | P0 |
| Resource hubs | public routes는 아직 redirect, preview/local content 존재 | `/resources`, `/introduction-deck`, `/glossary`, `/manuals` redirect; `/t/*` 대응 존재 | partial | 최종 public IA 결정 후 local list/detail rollout | P0 |
| Legal | redirect-only | `/cookie-preference`, `/terms-of-service`, `/privacy-policy`, `/eula` | not started locally | replacement 범위에 local legal pages 포함 여부 결정 | P2 |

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
- [`/whitepapers`](https://stage.querypie.ai/whitepapers)
  - local public list
  - local detail family: `/whitepapers/:id/:slug`
  - 기준 시점 MDX 28개
- [`/news`](https://stage.querypie.ai/news)
  - local public list
  - local detail family: `/news/:id/:slug`
  - 기준 시점 MDX 14개
  - 단, 대부분의 record는 frontmatter `redirectUrl`을 통해 외부 redirect 동작을 유지함

### 일부 migration되었지만 public entrypoint 단계에서 아직 막혀 있는 범위

- Demo / showcase families
  - [`/demo/use-cases`](https://stage.querypie.ai/demo/use-cases)
    - 여전히 `querypie.com/ja` 로 redirect
    - local detail family: `/use-cases/:id/:slug`
    - 기준 시점 local MDX 29개
  - [`/demo/aip`](https://stage.querypie.ai/demo/aip)
    - 여전히 `querypie.com/ja` 로 redirect
    - local detail family: `/demo/aip/:id/:slug`
    - 기준 시점 local MDX 1개
  - [`/demo/acp`](https://stage.querypie.ai/demo/acp)
    - 여전히 `querypie.com/ja` 로 redirect
    - local detail family: `/demo/acp/:id/:slug`
    - 기준 시점 local MDX 26개
- Events
  - [`/events`](https://stage.querypie.ai/events)
    - route는 존재하지만 현재 구현은 launch-gated 상태
    - local detail family: `/events/:id/:slug`
    - 기준 시점 local MDX 22개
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
- Resource hubs
  - [`/resources`](https://stage.querypie.ai/resources)
  - [`/introduction-deck`](https://stage.querypie.ai/introduction-deck)
  - [`/glossary`](https://stage.querypie.ai/glossary)
  - [`/manuals`](https://stage.querypie.ai/manuals)
    - 모두 public에서는 redirect 유지
    - `/t/resources`, `/t/introduction-deck`, `/t/glossary`, `/t/manuals` 대응 route 존재
    - 기준 시점 local corpus:
      - introduction deck: MDX 2개
      - glossary: MDX 1개
      - manuals: MDX 1개
      - source root: `src/content/documentation/*`

### 여전히 외부 의존성이 큰 범위

- Legal / policy entrypoints
  - [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)
  - [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
  - [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)
  - [`/eula`](https://stage.querypie.ai/eula)
- 기준 snapshot에서 모두 pure redirect route입니다.
- 이는 단순 누락이 아니라, 명시적으로 범위를 결정해야 하는 항목으로 봐야 합니다.

## 권장 migration 순서

### P0 — replacement를 막는 public entrypoint blocker

현재 public navigation이 여전히 사용자를 `querypie.com/ja` 로 보내고 있기 때문에, 이 범위가 최우선입니다.
이 범위가 migration되기 전까지는 `corp-web-japan`이 현재 Japan site를 완전히 대체할 수 없습니다.

1. Services public rollout
   - `/t/services/aip` -> `/services/aip`
   - `/t/services/acp` -> `/services/acp`
   - `/t/services/fde` -> `/services/fde`
2. Company public rollout
   - `/t/about-us` -> `/about-us`
   - `/t/certifications` -> `/certifications`
3. Demo list public rollout
   - redirect-backed `/demo/use-cases`, `/demo/aip`, `/demo/acp` entrypoint를 local list page로 교체
   - 이미 migration된 local detail family를 canonical target으로 유지
4. Events public rollout
   - `/events` 의 temporary launch gate 제거
   - 기존 event corpus를 기반으로 실제 local public list 제공
5. Resource public rollout
   - `/resources`, `/introduction-deck`, `/glossary`, `/manuals` 의 최종 public IA 결정
   - redirect-backed entrypoint를 local list/detail flow로 교체

### P1 — 이미 local인 family 내부의 ownership 심화

중요한 작업이지만, P0만큼 기본 public site shell replacement를 직접 막는 범위는 아닙니다.

1. News detail ownership
   - 현재 `/news` 는 local이지만, 14개 중 12개 record가 외부 redirect
   - replacement 목표상 이들을 fully local detail page로 바꿔야 하는지 결정 필요
2. Blog detail cleanup
   - 현재 전반적으로 strong local ownership 상태
   - full local archive ownership이 중요할 때만 redirect/shadow case 축소 검토
3. Whitepaper cleanup
   - 현재 전반적으로 strong local ownership 상태
   - 남은 redirect shadow record가 장기적으로도 필요한지 확인

### P2 — 선택적이거나 별도 scope 결정이 필요한 항목

1. Legal page localization
2. Compatibility 및 long-tail redirect 정리
3. Public migration 완료 후 sitemap/indexing policy 마무리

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

## 실무적 해석

질문이 "2026-05-06 기준으로 `corp-web-japan`이 이미 `querypie.com/ja` 를 대체할 수 있는가?" 라면,

답은 다음과 같습니다.
- 전체 replacement 기준으로는 아직 아님
- 중요한 몇몇 public family는 이미 가능함
- 가장 가까운 blocker는 detail content 부족이 아니라 redirect-backed top-level public entrypoint임

즉,
- content layer는 많이 진척되었고
- route rollout layer가 남은 핵심 과제입니다.

## 참고한 최신 main 근거 파일

- `src/app/page.tsx`
- `src/app/solutions/ai-crew/page.tsx`
- `src/app/solutions/ai-dashi/page.tsx`
- `src/app/blog/page.tsx`
- `src/app/whitepapers/page.tsx`
- `src/app/news/page.tsx`
- `src/app/contact-us/page.tsx`
- `src/app/demo/use-cases/route.ts`
- `src/app/demo/aip/route.ts`
- `src/app/demo/acp/route.ts`
- `src/app/events/page.tsx`
- `src/app/services/*/route.ts`
- `src/app/about-us/route.ts`
- `src/app/certifications/route.ts`
- `src/app/resources/route.ts`
- `src/app/introduction-deck/route.ts`
- `src/app/glossary/route.ts`
- `src/app/manuals/route.ts`
- `src/app/t/**/page.tsx`
- `src/content/blog/*.mdx`
- `src/content/whitepapers/*.mdx`
- `src/content/news/*.mdx`
- `src/content/use-cases/*.mdx`
- `src/content/demo/aip/*.mdx`
- `src/content/demo/acp/*.mdx`
- `src/content/events/*.mdx`
- `src/content/documentation/{introduction-deck,glossary,manuals}/*.mdx`

## Related pages

- [Website-Migration-Plan](Website-Migration-Plan)
- [Website-Migration-Plan-ko](Website-Migration-Plan-ko)
- [Website-Migration-Plan-ja](Website-Migration-Plan-ja)
- [Sitemap](Sitemap)
- [Route-Local-Authoring](Route-Local-Authoring)
- [Blog](Blog)
- [WhitePapers](WhitePapers)
- [Events](Events)
