# Route-Local Authoring (한국어)

## 목적

이 문서는 `corp-web-japan`에서 말하는 `route-local authoring`의 의미를 최신 `origin/main` 기준으로 다시 정리하고, 일본 사이트 이관 범위 중 아직 남아 있는 비-MDX 공개 페이지 작업만 별도로 추적하기 위한 기준 문서입니다.

핵심 질문은 다음 하나입니다.

- `corp-web-japan`에서 아직 공개 로컬 페이지로 마무리해야 하는 비-MDX 페이지는 무엇인가?

이 문서는 전체 사이트 migration 대시보드가 아닙니다. 이미 별도 publication / MDX 체계로 관리되는 콘텐츠 계열은 의도적으로 제외합니다.

## 기준 스냅샷

- 대상 저장소: `querypie/corp-web-japan`
- latest `origin/main`: `87a7f583fdd2af747a624d83f4f81cc8a993b187`
- commit time: `2026-05-14 12:39:46 +0900`
- commit title: `docs: add route-local refactoring guides for developers (#470)`
- 기준 확인 URL: [https://stage.querypie.ai/](https://stage.querypie.ai/)
- 참조 사이트: [https://www.querypie.com/ja](https://www.querypie.com/ja)

이번 판정은 오래된 wiki 서술이나 과거 PR 상태가 아니라, 최신 `origin/main` 트리를 기준으로 했습니다.

## 이 문서에서 말하는 route-local authoring

이 저장소에서 `route-local authoring`은 다음을 뜻합니다.

- `src/app/**/page.tsx`가 사용자에게 보이는 실제 카피와 페이지 구성을 직접 소유한다.
- 주요 섹션 순서가 route 파일 안에서 직접 보인다.
- 리뷰어가 route 파일을 먼저 열었을 때 페이지의 핵심 메시지와 흐름을 이해할 수 있다.
- `src/components/sections/**`는 UI 구조, 스타일, 상호작용, 재사용 presentation primitive를 담당한다.
- 페이지 의미를 숨기는 거대한 content registry, data blob, wrapper/orchestrator 레이어는 필요할 때 줄인다.

목표는 모든 것을 route 파일에 넣는 것이 아닙니다. 목표는 페이지의 의미를 route 파일에서 읽을 수 있게 만들고, 구현 세부사항은 section component에 남기는 것입니다.

## 현재 저장소 기준 문서

최신 main에는 이 패턴을 설명하는 개발자용 문서가 추가되어 있습니다.

- `docs/route-local-refactoring-for-developers.md`
- `docs/route-local-refactoring-for-developers.ko.md`
- `docs/static-page-route-local-authoring.md`
- `docs/code-location-conventions.md`
- `.agents/skills/static-page-route-local-authoring/SKILL.md`

새 개발자용 문서는 현재 기준 route로 다음 파일을 직접 언급합니다.

- `src/app/page.tsx`
- `src/app/about-us/page.tsx`
- `src/app/t/platforms/acp/page.tsx`

## 명시적 제외 범위

다음 계열은 이미 publication / MDX migration 축으로 관리되므로 이 문서의 대상이 아닙니다.

- `/blog`, `/blog/:id/:slug`
- `/whitepapers`, `/whitepapers/:id/:slug`
- `/news`, `/news/:id/:slug`
- `/events`, `/events/:id/:slug`
- `/demo/use-cases`
- `/demo/aip`
- `/demo/acp`
- `/resources`
- `/introduction-deck`
- `/glossary`
- `/manuals`
- 관련 preview/internal/demo list routes

또한 다음은 일반적인 route-local authoring 대상이 아닙니다.

- `src/app/api/**`
- `src/app/internal/**`
- `src/app/[...missing]/page.tsx`
- helper용 redirect route 자체
- launch-gated internal 검증 페이지

## latest main 기준 현재 구현 요약

### 이미 공개 로컬 페이지로 정착한 비-MDX 페이지

최신 main에서 다음 경로는 이미 공개 로컬 페이지입니다.

- [`/`](https://stage.querypie.ai/)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)
- [`/about-us`](https://stage.querypie.ai/about-us)
- [`/certifications`](https://stage.querypie.ai/certifications)
- [`/contact-us`](https://stage.querypie.ai/contact-us)

중요한 변화는 `/about-us`와 `/certifications`가 더 이상 `/t/*` preview-only 상태가 아니라는 점입니다. 최신 main에는 두 경로 모두 public `page.tsx`, canonical metadata, sitemap entry가 있습니다.

`/contact-us`도 단순 redirect가 아니라 `/contact-us/submit`을 포함한 실제 로컬 page + submit flow를 보유합니다.

### preview 구현은 있으나 public canonical이 아직 upstream redirect인 페이지

다음 경로는 로컬 preview 구현이 있지만, 대응 public route는 아직 `www.querypie.com/ja`로 redirect되거나 공개 canonical 결정이 끝나지 않았습니다.

- [`/t/cookie-preference`](https://stage.querypie.ai/t/cookie-preference), public [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)는 upstream redirect
- [`/t/eula`](https://stage.querypie.ai/t/eula), public [`/eula`](https://stage.querypie.ai/eula)는 upstream redirect
- [`/t/privacy-policy`](https://stage.querypie.ai/t/privacy-policy) 및 [`/t/privacy-policy/:slug`](https://stage.querypie.ai/t/privacy-policy), public [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)는 upstream redirect
- [`/t/terms-of-service`](https://stage.querypie.ai/t/terms-of-service), public [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)는 upstream redirect
- [`/t/platforms/aip`](https://stage.querypie.ai/t/platforms/aip), public [`/services/aip`](https://stage.querypie.ai/services/aip)와 [`/platform/ai/aip`](https://stage.querypie.ai/platform/ai/aip)는 upstream redirect
- [`/t/platforms/acp`](https://stage.querypie.ai/t/platforms/acp), public [`/services/acp`](https://stage.querypie.ai/services/acp)는 upstream redirect
- [`/t/services/fde`](https://stage.querypie.ai/t/services/fde), public [`/services/fde`](https://stage.querypie.ai/services/fde)와 [`/platform/ai/aip/fde-services`](https://stage.querypie.ai/platform/ai/aip/fde-services)는 upstream redirect
- [`/t/platforms/aip/usage-based-llm`](https://stage.querypie.ai/t/platforms/aip/usage-based-llm), public [`/platform/ai/aip/usage-based-llm`](https://stage.querypie.ai/platform/ai/aip/usage-based-llm)는 upstream redirect
- [`/t/platforms/aip/mcp-gateway`](https://stage.querypie.ai/t/platforms/aip/mcp-gateway), public [`/platform/ai/aip/mcp-gateway`](https://stage.querypie.ai/platform/ai/aip/mcp-gateway)는 upstream redirect
- [`/t/platforms/aip/integrations`](https://stage.querypie.ai/t/platforms/aip/integrations), public [`/platform/ai/aip/integrations`](https://stage.querypie.ai/platform/ai/aip/integrations)는 upstream redirect
- [`/t/plans`](https://stage.querypie.ai/t/plans), public canonical은 아직 product decision 필요

중요한 최신 main 변화: AIP/ACP preview route는 이제 `/t/services/aip`, `/t/services/acp`가 아니라 `/t/platforms/aip`, `/t/platforms/acp`입니다.

### 아직 standalone 비-MDX 로컬 페이지가 없는 항목

다음은 redirect-only 또는 scope decision 상태로 남아 있습니다.

- ACP 하위 페이지 `/platform/security/*`
  - `/platform/security/database-access-controller`
  - `/platform/security/kubernetes-access-controller`
  - `/platform/security/system-access-controller`
  - `/platform/security/web-access-controller`
- ACP integrations page
- 일본 사이트에 계속 필요하다면 `corp-web-app` 전용 `/ja/key-values`의 로컬 대응 페이지
- 현재 `/t/plans` preview를 넘어서는 pricing/plans 공개 route 전략

## 비-MDX 공개 페이지 인벤토리

| 페이지군 | latest main의 로컬 상태 | 현재 상태 | 다음 단계 |
| --- | --- | --- | --- |
| Home | [`/`](https://stage.querypie.ai/) | migrated | route-local 기준점으로 유지 |
| AI Crew solution | [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew) | migrated | 특정 섹션이 아직 의미 있는 구조를 숨길 때만 cleanup |
| AI Dashi solution | [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | migrated | 특정 섹션의 primitive 경계가 필요할 때만 cleanup |
| About Us | [`/about-us`](https://stage.querypie.ai/about-us) | migrated | 이제 public route가 로컬이므로 company-page 기준점으로 사용 |
| Certifications | [`/certifications`](https://stage.querypie.ai/certifications) | migrated | 이제 public route가 로컬이므로 필요한 경우 작은 cleanup만 수행 |
| Contact Us | [`/contact-us`](https://stage.querypie.ai/contact-us), `/contact-us/submit` | migrated | 로컬 form + submit-flow contract 유지 |
| Cookie preference | preview [`/t/cookie-preference`](https://stage.querypie.ai/t/cookie-preference), public redirect [`/cookie-preference`](https://stage.querypie.ai/cookie-preference) | partial | consent/settings 동작 계약 확인 후 public route 승격 또는 교체 |
| EULA | preview [`/t/eula`](https://stage.querypie.ai/t/eula), public redirect [`/eula`](https://stage.querypie.ai/eula) | partial | 준비되면 preview를 public canonical로 승격 |
| Privacy Policy | preview [`/t/privacy-policy`](https://stage.querypie.ai/t/privacy-policy)와 version routes, public redirect [`/privacy-policy`](https://stage.querypie.ai/privacy-policy) | partial | versioned local policy 구현 기반으로 public rollout 완료 |
| Terms of Service | preview [`/t/terms-of-service`](https://stage.querypie.ai/t/terms-of-service), public redirect [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) | partial | 준비되면 preview를 public canonical로 승격 |
| AIP platform main | preview [`/t/platforms/aip`](https://stage.querypie.ai/t/platforms/aip), public redirects [`/services/aip`](https://stage.querypie.ai/services/aip), [`/platform/ai/aip`](https://stage.querypie.ai/platform/ai/aip) | partial | canonical public path 결정 후 로컬 page 연결 |
| ACP platform main | preview [`/t/platforms/acp`](https://stage.querypie.ai/t/platforms/acp), public redirect [`/services/acp`](https://stage.querypie.ai/services/acp) | partial | canonical public path 결정 후 로컬 page 연결 |
| FDE service | preview [`/t/services/fde`](https://stage.querypie.ai/t/services/fde), public redirects [`/services/fde`](https://stage.querypie.ai/services/fde), [`/platform/ai/aip/fde-services`](https://stage.querypie.ai/platform/ai/aip/fde-services) | partial | canonical route taxonomy 정리 후 하나의 로컬 route 승격 |
| AIP usage-based LLM | preview [`/t/platforms/aip/usage-based-llm`](https://stage.querypie.ai/t/platforms/aip/usage-based-llm), public redirect [`/platform/ai/aip/usage-based-llm`](https://stage.querypie.ai/platform/ai/aip/usage-based-llm) | partial | preview를 public canonical로 승격 |
| AIP MCP gateway | preview [`/t/platforms/aip/mcp-gateway`](https://stage.querypie.ai/t/platforms/aip/mcp-gateway), public redirect [`/platform/ai/aip/mcp-gateway`](https://stage.querypie.ai/platform/ai/aip/mcp-gateway) | partial | preview를 public canonical로 승격 |
| AIP integrations | preview [`/t/platforms/aip/integrations`](https://stage.querypie.ai/t/platforms/aip/integrations), public redirect [`/platform/ai/aip/integrations`](https://stage.querypie.ai/platform/ai/aip/integrations) | partial | preview를 public canonical로 승격 |
| ACP child pages | `/platform/security/*` public redirect routes | not yet migrated | route taxonomy 확정 후 필요한 page부터 로컬 구현 |
| ACP integrations | latest main에서 dedicated local preview/public page 없음 | not yet migrated | route와 첫 구현 범위 결정 |
| Plans / pricing | preview [`/t/plans`](https://stage.querypie.ai/t/plans), `/pricing/calculator`는 helper/not-found route | partial / scope decision | public pricing/plans route 전략 결정 |
| Key values | latest main에서 로컬 대응 page 없음 | scope decision needed | 일본 사이트 범위 포함 여부 결정 |

## 현재 우선순위

latest main 기준으로는 다음 순서가 가장 자연스럽습니다.

1. 이미 local preview가 있는 법률/설정 페이지의 public rollout 완료
   - `/cookie-preference`
   - `/eula`
   - `/privacy-policy`
   - `/terms-of-service`
2. platform/service page의 public route taxonomy 결정 및 적용
   - AIP: `/t/platforms/aip`
   - ACP: `/t/platforms/acp`
   - FDE: `/t/services/fde`
3. AIP 하위 preview page를 public canonical로 승격
   - `/t/platforms/aip/usage-based-llm`
   - `/t/platforms/aip/mcp-gateway`
   - `/t/platforms/aip/integrations`
4. ACP 하위 / integrations page가 launch scope에 남아 있다면 첫 로컬 구현 시작
5. `/t/plans`, pricing, `key-values`를 로컬 공개 페이지로 가져갈지 결정

## 현재 route-local 기준점

다음 공개/preview 로컬 페이지는 현재 repo에서 좋은 기준점입니다.

- [`/`](https://stage.querypie.ai/)
- [`/about-us`](https://stage.querypie.ai/about-us)
- [`/t/platforms/acp`](https://stage.querypie.ai/t/platforms/acp)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)

이 경로들은 route가 authored copy와 composition을 소유하고, section file은 styling, layout primitive, media, interaction을 담당하는 방향을 보여줍니다.

## 오래된 wiki 문구에서 수정해야 할 latest-main 기준점

- `/about-us`, `/certifications`를 preview-only로 설명하면 안 됩니다. 이제 public local page입니다.
- AIP/ACP preview route를 `/t/services/aip`, `/t/services/acp`로 설명하면 안 됩니다. 최신 main은 `/t/platforms/aip`, `/t/platforms/acp`를 사용합니다.
- 문서형 publication family를 route-local authoring backlog로 취급하면 안 됩니다. 해당 범위는 MDX/publication track입니다.
- 삭제된 legacy `/posts/**` route를 남은 public migration candidate처럼 다루면 안 됩니다.
- legal, company, platform/service, pricing page를 하나의 generic primitive family로 합치면 안 됩니다. route-local authoring 원칙은 공유하지만, 각 family의 UI와 interaction contract는 다릅니다.

## 핵심 결론

`Route-Local Authoring` 문서는 이제 좁은 의미의 비-MDX page authoring 및 public rollout tracker로 읽어야 합니다.

최신 main에서는 주요 기준 페이지, company page, 개발자용 guidance가 이미 의도한 모델에 많이 가까워졌습니다. 남은 작업은 주로 existing preview의 public rollout, platform/service page의 route taxonomy 결정, 그리고 ACP/pricing/key-values 후보군의 첫 로컬 구현 여부 결정입니다.
