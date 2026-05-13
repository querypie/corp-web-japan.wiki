# Route-Local Authoring (한국어)

## 목적

이 문서는 `corp-web-japan`에서 말하는 `route-local authoring`의 의미를 최신 `origin/main` 기준으로 다시 정리하고,
일본 사이트 이관 범위 중에서 아직 남아 있는 비-MDX 공개 페이지 작업만 별도로 추적하기 위한 기준 문서입니다.

이 문서의 핵심 질문은 다음 하나입니다.

- `corp-web-japan`에서 아직 공개 로컬 페이지로 마무리해야 하는 비-MDX 페이지는 무엇인가?

이 문서는 전체 사이트 migration 대시보드가 아닙니다.
이미 별도 publication / MDX 체계로 관리되는 콘텐츠 계열은 의도적으로 제외합니다.

## 핵심 범위 규칙

다음 계열은 이 문서의 대상이 아닙니다.

- blog
- whitepapers
- news
- events 문서형 게시물
- use-cases
- AIP demo
- ACP demo
- introduction deck
- glossary
- manuals
- resources hub

이 문서가 추적하는 것은 위와 같은 문서형 콘텐츠가 아니라, 아직 정적 페이지 / 서비스 페이지 / 정책 페이지로 남아 있는 비-MDX 공개 페이지입니다.

## 기준 스냅샷

- `corp-web-japan` latest `origin/main`: `5bcbc929e1210fdab205d2a0d8f5a6489534abc1`
- `corp-web-japan` 기준 commit time: `2026-05-13 13:05:46 +0900`
- `corp-web-app` latest `origin/main`: `969331880acb79a5282124e86c8c841a1ffdb357`
- `corp-web-contents` latest `origin/main`: `5d426a02e86cbc55f99dcfb7e8710789898c5340`
- 기준 확인 URL: [https://stage.querypie.ai/](https://stage.querypie.ai/)
- 참조 사이트: [https://www.querypie.com/ja](https://www.querypie.com/ja)

## 이 문서에서 말하는 route-local authoring

이 저장소에서 `route-local authoring`은 다음을 뜻합니다.

- `src/app/**/page.tsx`가 사용자에게 보이는 실제 카피와 섹션 순서를 직접 소유한다.
- `page.tsx`만 읽어도 페이지의 핵심 메시지와 섹션 흐름을 리뷰할 수 있다.
- `src/components/sections/**`는 UI 구조, 스타일, 상호작용, 클라이언트 동작을 담당한다.
- 거대한 copy registry, page 전용 helper orchestrator, 데이터 blob 레이어는 점진적으로 줄인다.

즉, 이 패턴은 비-MDX 정적 페이지를 로컬 route 안에서 읽히게 만드는 규칙입니다.
publication/list/detail 체계는 별도 문서와 별도 skill/loader 체계로 관리합니다.

## 소스 도출 원칙

이번 문서의 판정은 다음 순서를 따릅니다.

1. `../corp-web-contents`
   - 원문 카피와 원래 페이지군을 확인하는 1차 소스
2. `../corp-web-app`
   - 과거/기존 공개 라우트와 동작 계약을 확인하는 2차 소스
3. `corp-web-japan` latest `origin/main`
   - 현재 이관 완료 여부, preview-only 여부, redirect-only 여부를 확인하는 최종 소스

최신 main 기준 문서이므로, 오래된 wiki 서술이나 과거 PR 상태보다 현재 코드 상태를 우선합니다.

## latest main 기준 현재 구현 요약

### 이미 공개 로컬 페이지로 정착한 비-MDX 기준점

- [`/`](https://stage.querypie.ai/)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)
- [`/contact-us`](https://stage.querypie.ai/contact-us)

이 네 경로는 현재 `corp-web-japan`에서 공개 로컬 페이지로 동작하는 대표 기준점입니다.
특히 `/contact-us`는 단순 redirect가 아니라 로컬 page + submit route를 이미 보유합니다.
또한 latest main에서는 top page가 `src/content/home.ts` 의존성을 제거해, route-local authoring의 기준점으로 더 강해졌습니다.

### preview 구현은 있으나 public canonical 승격이 남은 페이지군

- [`/t/about-us`](https://stage.querypie.ai/t/about-us)
- [`/t/certifications`](https://stage.querypie.ai/t/certifications)
- [`/t/cookie-preference`](https://stage.querypie.ai/t/cookie-preference)
- [`/t/privacy-policy`](https://stage.querypie.ai/t/privacy-policy)
- [`/t/eula`](https://stage.querypie.ai/t/eula)
- [`/t/terms-of-service`](https://stage.querypie.ai/t/terms-of-service)
- [`/t/plans`](https://stage.querypie.ai/t/plans)
- [`/t/services/aip`](https://stage.querypie.ai/t/services/aip)
- [`/t/services/acp`](https://stage.querypie.ai/t/services/acp)
- [`/t/services/fde`](https://stage.querypie.ai/t/services/fde)
- [`/t/services/aip/integrations`](https://stage.querypie.ai/t/services/aip/integrations)
- [`/t/solutions/aip/usage-based-llm`](https://stage.querypie.ai/t/solutions/aip/usage-based-llm)
- [`/t/solutions/aip/mcp-gateway`](https://stage.querypie.ai/t/solutions/aip/mcp-gateway)
- [`/t/solutions/aip/fde-services`](https://stage.querypie.ai/t/solutions/aip/fde-services)

위 페이지들은 이미 로컬 `page.tsx` 구현이 존재하지만, 대응 public 경로는 아직 upstream redirect이거나 공개 canonical 미정 상태입니다.

### 최신 main에서 새로 반영해야 하는 점

직전 문서 이후 latest main에서 다음 변화가 있었습니다.

- `privacy-policy`는 기존처럼 preview + versioned local content를 유지하며, 관련 local content/loader가 계속 정리되었습니다.
- [`/t/eula`](https://stage.querypie.ai/t/eula) preview가 새로 생겼습니다.
- [`/t/terms-of-service`](https://stage.querypie.ai/t/terms-of-service) preview가 새로 생겼습니다.
- [`/t/plans`](https://stage.querypie.ai/t/plans) preview가 새로 생겼습니다.
- `src/content/home.ts`가 latest main에서 제거되어, top page는 이제 `page.tsx`가 copy/composition을 더 직접 소유하는 기준점이 되었습니다.
- `docs/static-page-route-local-authoring.md`와 `docs/code-location-conventions.md`도 현재 route-local authoring 원칙에 맞게 갱신되었습니다.
- 여러 preview/static 페이지의 section 구현이 `src/components/sections/<family>/...` 디렉터리 구조로 정리되었지만, 이 문서의 public/preview 인벤토리 판정 자체는 크게 바뀌지 않았습니다.
- legacy `/posts/**` route는 latest main에서 제거되었습니다. 이는 이 문서의 대상 public non-MDX 페이지군에는 포함되지 않지만, 더 이상 남은 공개 이관 후보처럼 취급하면 안 됩니다.
- 따라서 `eula`, `terms-of-service`, `plans`는 더 이상 단순 "not yet migrated" 또는 "scope decision only"만으로 적는 것이 부정확합니다.

## 명시적 제외 범위

다음은 이미 publication / MDX migration 축으로 관리되므로, 이 문서에서 제외합니다.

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

또한 다음은 공개 비-MDX 페이지 이관 대상이 아닙니다.

- `src/app/api/**`
- `src/app/internal/**`
- `src/app/[...missing]/page.tsx`
- helper용 redirect route
- launch-gated internal 검증 페이지

## 비-MDX 공개 페이지 인벤토리

| 페이지군 | 소스 근거 | latest main의 `corp-web-japan` 상태 | 현재 상태 | 다음 단계 |
| --- | --- | --- | --- | --- |
| 홈 `/ja` | `corp-web-contents/pages/ja`, `corp-web-app/src/app/page.tsx` | [`/`](https://stage.querypie.ai/) | migrated | 공개 로컬 홈으로 이미 정착 |
| 회사 소개 `/ja/company/about-us` | `corp-web-contents/pages/company/about-us` | preview [`/t/about-us`](https://stage.querypie.ai/t/about-us), public [`/about-us`](https://stage.querypie.ai/about-us) -> upstream redirect | partial | `/about-us`를 공개 로컬 페이지로 승격 |
| 인증 `/ja/company/certifications` | `corp-web-contents/pages/company/certifications` | preview [`/t/certifications`](https://stage.querypie.ai/t/certifications), public [`/certifications`](https://stage.querypie.ai/certifications) -> upstream redirect | partial | `/certifications` 공개 로컬화 |
| 쿠키 설정 `/ja/cookie-preference` | `corp-web-contents/pages/cookie-preference`, `corp-web-app` 동작 계약 | preview [`/t/cookie-preference`](https://stage.querypie.ai/t/cookie-preference), public [`/cookie-preference`](https://stage.querypie.ai/cookie-preference) -> upstream redirect | partial | 로컬 공개 승격 + 현재 동작 계약 유지 |
| 문의 `/ja/company/contact-us` | `corp-web-contents/pages/company/contact-us`, `corp-web-app/src/app/ja/company/contact-us/page.tsx` | [`/contact-us`](https://stage.querypie.ai/contact-us), `/contact-us/submit` | migrated | 공개 로컬 page + submit flow 이미 보유 |
| AIP 서비스 메인 `/ja/solutions/aip` | `corp-web-contents/pages/solutions/aip` | preview [`/t/services/aip`](https://stage.querypie.ai/t/services/aip), public [`/services/aip`](https://stage.querypie.ai/services/aip) -> upstream redirect | partial | `/services/aip` 공개 로컬화 |
| ACP 서비스 메인 `/ja/solutions/acp` | `corp-web-contents/pages/solutions/acp` | preview [`/t/services/acp`](https://stage.querypie.ai/t/services/acp), public [`/services/acp`](https://stage.querypie.ai/services/acp) -> upstream redirect | partial | `/services/acp` 공개 로컬화 |
| FDE 서비스 `/ja/solutions/aip/fde-services` | `corp-web-contents/pages/solutions/aip/fde-services` | preview [`/t/services/fde`](https://stage.querypie.ai/t/services/fde), additional preview [`/t/solutions/aip/fde-services`](https://stage.querypie.ai/t/solutions/aip/fde-services), public [`/services/fde`](https://stage.querypie.ai/services/fde) -> upstream redirect | partial | public canonical을 먼저 확정하고 preview 중복을 정리 |
| AIP 하위 `/ja/solutions/aip/usage-based-llm` | `corp-web-contents/pages/solutions/aip/usage-based-llm` | preview [`/t/solutions/aip/usage-based-llm`](https://stage.querypie.ai/t/solutions/aip/usage-based-llm), public [`/platform/ai/aip/usage-based-llm`](https://stage.querypie.ai/platform/ai/aip/usage-based-llm) -> upstream redirect | partial | public canonical 경로 결정 후 공개 승격 |
| AIP 하위 `/ja/solutions/aip/mcp-gateway` | `corp-web-contents/pages/solutions/aip/mcp-gateway` | preview [`/t/solutions/aip/mcp-gateway`](https://stage.querypie.ai/t/solutions/aip/mcp-gateway), public [`/platform/ai/aip/mcp-gateway`](https://stage.querypie.ai/platform/ai/aip/mcp-gateway) -> upstream redirect | partial | public canonical 경로 결정 후 공개 승격 |
| AIP 하위 `/ja/solutions/aip/integrations` | `corp-web-contents/pages/solutions/aip/integrations`, `corp-web-app` locale route | preview [`/t/services/aip/integrations`](https://stage.querypie.ai/t/services/aip/integrations), public [`/platform/ai/aip/integrations`](https://stage.querypie.ai/platform/ai/aip/integrations) -> upstream redirect | partial | preview 구현을 public canonical로 연결 |
| ACP 하위 `/ja/solutions/acp/database-access-controller` | `corp-web-contents/pages/solutions/acp/database-access-controller` | public [`/platform/security/database-access-controller`](https://stage.querypie.ai/platform/security/database-access-controller) -> upstream redirect | not yet migrated | 첫 로컬 page 구현 필요 |
| ACP 하위 `/ja/solutions/acp/kubernetes-access-controller` | `corp-web-contents/pages/solutions/acp/kubernetes-access-controller` | public [`/platform/security/kubernetes-access-controller`](https://stage.querypie.ai/platform/security/kubernetes-access-controller) -> upstream redirect | not yet migrated | 첫 로컬 page 구현 필요 |
| ACP 하위 `/ja/solutions/acp/system-access-controller` | `corp-web-contents/pages/solutions/acp/system-access-controller` | public [`/platform/security/system-access-controller`](https://stage.querypie.ai/platform/security/system-access-controller) -> upstream redirect | not yet migrated | 첫 로컬 page 구현 필요 |
| ACP 하위 `/ja/solutions/acp/web-access-controller` | `corp-web-contents/pages/solutions/acp/web-access-controller` | public [`/platform/security/web-access-controller`](https://stage.querypie.ai/platform/security/web-access-controller) -> upstream redirect | not yet migrated | 첫 로컬 page 구현 필요 |
| ACP 하위 `/ja/solutions/acp/integrations` | `corp-web-contents/pages/solutions/acp/integrations` | 대응 로컬 preview/public page 없음 | not yet migrated | route 설계부터 필요 |
| EULA `/ja/eula` | `corp-web-contents/pages/eula` | preview [`/t/eula`](https://stage.querypie.ai/t/eula), public [`/eula`](https://stage.querypie.ai/eula) -> upstream redirect | partial | preview를 기반으로 `/eula` 공개 로컬화 |
| 개인정보처리방침 `/ja/privacy-policy` 계열 | `corp-web-contents/pages/privacy-policy-*`, local `src/content/privacy-policy/*.mdx` | preview [`/t/privacy-policy`](https://stage.querypie.ai/t/privacy-policy) + versioned preview routes, public [`/privacy-policy`](https://stage.querypie.ai/privacy-policy) -> upstream redirect | partial | content migration은 진행 중이며, 남은 핵심 과제는 public rollout |
| 이용약관 `/ja/terms-of-service` 계열 | `corp-web-contents/pages/terms-of-service-ja` 및 타 locale 버전 | preview [`/t/terms-of-service`](https://stage.querypie.ai/t/terms-of-service), public [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) -> upstream redirect | partial | preview를 기반으로 공개 canonical 승격 |
| `corp-web-app` 전용 `/ja/plans` | `corp-web-app/src/app/ja/plans/page.tsx` | preview [`/t/plans`](https://stage.querypie.ai/t/plans), public canonical 없음 | partial | 일본 사이트에서 공개 pricing/plans 경로로 승격할지 결정 |
| `corp-web-app` 전용 `/ja/key-values` | `corp-web-app/src/app/ja/key-values/page.tsx` | 대응 로컬 page 없음 | scope decision needed | 일본 사이트 범위에 실제 포함할지 먼저 결정 |
| pricing 계열 | `corp-web-app/src/app/pricing/page.tsx`, `corp-web-japan/src/app/pricing/calculator/page.tsx` | `corp-web-japan`의 `/pricing/calculator`는 `notFound()` helper 상태 | scope decision needed | `/t/plans`와 별개로 공개 pricing UX를 로컬로 가질지 결정 |

## 현재 우선순위

latest main 기준으로 보면, 실제 남은 작업 우선순위는 다음과 같이 정리하는 것이 가장 자연스럽습니다.

1. 이미 preview 구현이 존재하는 public redirect 페이지를 먼저 공개 승격
   - `/about-us`
   - `/certifications`
   - `/cookie-preference`
   - `/services/aip`
   - `/services/acp`
   - `/services/fde`
   - `/privacy-policy`
   - `/eula`
   - `/terms-of-service`
2. AIP 하위 preview 구현을 public canonical로 정리
   - `/t/solutions/aip/usage-based-llm`
   - `/t/solutions/aip/mcp-gateway`
   - `/t/services/aip/integrations`
3. ACP 하위 보안/통합 페이지군의 첫 로컬 구현 시작
4. 새 preview가 생긴 pricing/plans 계열의 공개 전략 정리
   - `/t/plans`
   - `/pricing` 또는 `/plans` 계열 공개 canonical 여부
5. 아직 로컬 page가 없는 `corp-web-app` 공개성 페이지 범위 여부 결정
   - `/ja/key-values`

## route-local authoring의 현재 좋은 기준점

다음 공개 로컬 페이지들은 현재 repo에서 좋은 기준점입니다.

- [`/`](https://stage.querypie.ai/)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)
- [`/contact-us`](https://stage.querypie.ai/contact-us)

이 경로들은 `page.tsx`가 실제 페이지 의도와 섹션 구성을 드러내는 방향으로 정리되어 있어,
향후 다른 비-MDX 페이지를 공개 승격할 때의 기준점으로 삼기 좋습니다.

## 이 문서에서 의도적으로 다루지 않는 것

다음은 중요하지 않아서가 아니라, 이미 다른 이관 축으로 관리되므로 제외하는 것입니다.

- blog / whitepapers / news / events detail/list
- use-cases
- AIP demo / ACP demo
- resources / introduction-deck / glossary / manuals
- preview/internal publication list UX

필요하면 이 범위는 publication/MDX migration 문서에서 별도로 관리해야 합니다.

## 핵심 결론

요약하면 다음과 같습니다.

1. `Route-Local Authoring` 문서는 더 이상 문서형 콘텐츠 migration 범위를 설명하는 문서가 아닙니다.
2. latest main 기준으로 이 문서가 추적해야 할 실제 범위는 비-MDX 정적 / 서비스 / 정책 페이지입니다.
3. `privacy-policy`는 이미 로컬 preview + local content를 보유하고 있고, `eula`, `terms-of-service`, `plans`도 이제 preview 구현이 존재합니다.
4. 따라서 법률/가격 계열도 이전처럼 단순 미구현으로 적기보다, preview 존재 여부와 public rollout 남은 범위를 구분해서 써야 합니다.
5. 현재 가장 직접적인 남은 일은 preview가 있는 페이지들을 public canonical로 승격하고, 아직 로컬 구현이 없는 ACP 하위 페이지와 `key-values` 같은 잔여 공개 페이지 범위를 정리하는 것입니다.
