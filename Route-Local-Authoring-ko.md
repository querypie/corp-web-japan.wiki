# Route-Local Authoring (한국어)

## 목적

이 문서는 `corp-web-japan`에서 말하는 `route-local authoring`의 의미를 다시 정리하고,
`../corp-web-app` + `../corp-web-contents`가 현재 또는 과거에 제공해 온 일본 사이트용 웹페이지 가운데
`corp-web-japan`으로 이관해야 하는 대상을 최신 기준으로 다시 도출하기 위한 기준 문서입니다.

이 문서의 기본 전제는 다음과 같습니다.

- 최종 목표는 `../corp-web-app`, `../corp-web-contents`가 제공하던 일본 웹사이트용 공개 페이지를 `corp-web-japan` 로컬 경로로 대체하는 것입니다.
- 다만 모든 페이지가 같은 방식으로 이관되는 것은 아닙니다.
- 정적 회사/서비스/정책 페이지는 보통 `route-local authoring` 패턴으로 옮깁니다.
- 블로그/화이트페이퍼/뉴스/이벤트/데모/리소스 계열은 MDX 기반 리스트/디테일 구조로 옮깁니다.
- API, sitemap, docs/wiki proxy, 내부 실험 페이지는 이 문서의 “웹페이지 이관 대상”에서 제외합니다.

## 기준 스냅샷

- `corp-web-japan` latest `origin/main`: `978cb192bbe502a92778ccfc7db20dc1a0d77df0`
- `corp-web-app` latest `origin/main`: `969331880acb79a5282124e86c8c841a1ffdb357`
- `corp-web-contents` latest `origin/main`: `5d426a02e86cbc55f99dcfb7e8710789898c5340`
- 기준 확인 URL: [https://stage.querypie.ai/](https://stage.querypie.ai/)
- 참조 사이트: [https://www.querypie.com/ja](https://www.querypie.com/ja)

## 이 문서에서 말하는 route-local authoring

이 저장소에서 `route-local authoring`은 다음을 뜻합니다.

- `src/app/**/page.tsx`가 사용자에게 보이는 실제 마케팅/정책 카피를 직접 소유한다.
- `src/app/**/page.tsx`만 읽어도 주요 섹션 순서와 페이지 의도를 리뷰할 수 있다.
- `src/components/sections/**`는 UI 구조, 스타일, 인터랙션, 클라이언트 동작을 담당한다.
- 페이지별 거대한 copy registry, helper orchestrator, 데이터 blob 레이어는 점진적으로 줄인다.

즉, 이 패턴은 “정적 페이지를 로컬 라우트 안에서 읽히게 만들기”에 관한 규칙입니다.
블로그/화이트페이퍼/뉴스/이벤트/데모 같은 발행물 계열 전체를 이 패턴 하나로 설명하려고 하면 범위가 너무 넓어집니다.

## 소스 도출 원칙

이 문서의 소스 판정은 다음 순서를 따릅니다.

1. `../corp-web-contents`
   - 원문 카피, 페이지 계층, 콘텐츠 군을 확인하는 1차 소스
2. `../corp-web-app`
   - 실제 제공 라우트, 동작 계약, 별도 구현 페이지, redirect/locale 구조를 확인하는 2차 소스
3. `corp-web-japan`
   - 현재 이관 완료 여부, preview-only 여부, redirect-only 여부를 확인하는 타깃 소스

## 전체 분류 요약

### A. route-local authoring의 직접 대상

다음 계열은 최종적으로 `corp-web-japan` 안의 공개 `page.tsx` 또는 그에 준하는 로컬 페이지로 대체되어야 하는 정적/회사/서비스/정책 페이지입니다.

- 홈
- 회사 소개
- 인증/인증서
- 쿠키 설정
- 서비스 랜딩 (`AIP`, `ACP`, `FDE`)
- AIP/ACP 하위 솔루션 상세 페이지
- 약관/정책 페이지
- 그 외 `corp-web-app`에만 남아 있는 공개성 페이지 (`plans`, `pricing`, `key-values` 등)

### B. MDX/리소스 이관 대상

다음 계열은 최종적으로 로컬 콘텐츠 시스템으로 이관되어야 하지만, 구현 방식은 route-local 정적 페이지보다는 “리스트 + 디테일 + 콘텐츠 레코드”에 가깝습니다.

- 블로그
- 화이트페이퍼
- 뉴스
- 이벤트
- use-cases
- AIP demo
- ACP demo
- introduction deck
- glossary
- manuals

### C. 비대상 또는 별도 판단 대상

다음은 “공개 웹페이지 전체 이관” 문맥과 별도로 취급해야 합니다.

- `corp-web-app`의 API 라우트
- `corp-web-app`의 sitemap, docs, wiki proxy, public file proxy
- `corp-web-app`의 `en/internal/**` 실험/비교 페이지
- `corp-web-contents/pages/internal/**`
- 운영/백오피스/임시 실험용 경로

## 1. 정적/회사/서비스/정책 페이지 인벤토리

이 표는 `route-local authoring`의 직접 관리 대상이 되는 페이지군을 정리한 것입니다.

| 소스 페이지군 | 소스 근거 | 현재 `corp-web-japan` 대응 | 현재 상태 | 최종 목표 / 메모 |
| --- | --- | --- | --- | --- |
| 홈 `/ja` | `corp-web-contents/pages/ja`, `corp-web-app/src/app/page.tsx` | [`/`](https://stage.querypie.ai/) | migrated | 공개 로컬 홈으로 이미 대체됨 |
| 회사 소개 `/ja/company/about-us` | `corp-web-contents/pages/company/about-us` | preview [`/t/about-us`](https://stage.querypie.ai/t/about-us), public [`/about-us`](https://stage.querypie.ai/about-us) -> upstream redirect | partial | preview를 공개 로컬 페이지로 승격하고 `/about-us` redirect를 제거하는 것이 목표 |
| 인증 `/ja/company/certifications` | `corp-web-contents/pages/company/certifications` | preview [`/t/certifications`](https://stage.querypie.ai/t/certifications), public [`/certifications`](https://stage.querypie.ai/certifications) -> upstream redirect | partial | `/certifications` 공개 로컬화 필요 |
| 쿠키 설정 `/ja/cookie-preference` | `corp-web-contents/pages/cookie-preference`, `corp-web-app` 동작 계약 | preview [`/t/cookie-preference`](https://stage.querypie.ai/t/cookie-preference), public [`/cookie-preference`](https://stage.querypie.ai/cookie-preference) -> upstream redirect | partial | 로컬 공개 승격 + app 동작 계약 유지 필요 |
| 문의 `/ja/company/contact-us` | `corp-web-contents/pages/company/contact-us`, `corp-web-app/src/app/ja/company/contact-us/page.tsx` | [`/contact-us`](https://stage.querypie.ai/contact-us) | migrated | 이미 로컬 공개 페이지 + submit flow 보유 |
| 뉴스 허브 `/ja/company/news` | `corp-web-contents/pages/company/news` | [`/news`](https://stage.querypie.ai/news) | migrated | 뉴스는 정적 페이지라기보다 MDX 발행물 허브로 이관 완료 |
| AIP 서비스 메인 `/ja/solutions/aip` | `corp-web-contents/pages/solutions/aip` | preview [`/t/services/aip`](https://stage.querypie.ai/t/services/aip), public [`/services/aip`](https://stage.querypie.ai/services/aip) -> upstream redirect | partial | `/services/aip` 공개 로컬화 필요 |
| ACP 서비스 메인 `/ja/solutions/acp` | `corp-web-contents/pages/solutions/acp` | preview [`/t/services/acp`](https://stage.querypie.ai/t/services/acp), public [`/services/acp`](https://stage.querypie.ai/services/acp) -> upstream redirect | partial | `/services/acp` 공개 로컬화 필요 |
| FDE 서비스 `/ja/solutions/aip/fde-services` | `corp-web-contents/pages/solutions/aip/fde-services` | preview [`/t/services/fde`](https://stage.querypie.ai/t/services/fde), public [`/services/fde`](https://stage.querypie.ai/services/fde) -> upstream redirect | partial | `/services/fde` 공개 로컬화 필요 |
| AIP 하위 `/ja/solutions/aip/usage-based-llm` | `corp-web-contents/pages/solutions/aip/usage-based-llm` | preview [`/t/solutions/aip/usage-based-llm`](https://stage.querypie.ai/t/solutions/aip/usage-based-llm) | partial | 공개 canonical 경로 결정 후 승격 필요 |
| AIP 하위 `/ja/solutions/aip/mcp-gateway` | `corp-web-contents/pages/solutions/aip/mcp-gateway` | preview [`/t/solutions/aip/mcp-gateway`](https://stage.querypie.ai/t/solutions/aip/mcp-gateway) | partial | 공개 canonical 경로 결정 후 승격 필요 |
| AIP 하위 `/ja/solutions/aip/integrations` | `corp-web-contents/pages/solutions/aip/integrations`, `corp-web-app` locale route | public [`/platform/ai/aip/integrations`](https://stage.querypie.ai/platform/ai/aip/integrations) -> upstream redirect | not yet migrated | 로컬 공개 페이지가 아직 없음 |
| ACP 하위 `/ja/solutions/acp/database-access-controller` | `corp-web-contents/pages/solutions/acp/database-access-controller` | public [`/platform/security/database-access-controller`](https://stage.querypie.ai/platform/security/database-access-controller) -> upstream redirect | not yet migrated | 로컬 공개 페이지 필요 |
| ACP 하위 `/ja/solutions/acp/kubernetes-access-controller` | `corp-web-contents/pages/solutions/acp/kubernetes-access-controller` | public [`/platform/security/kubernetes-access-controller`](https://stage.querypie.ai/platform/security/kubernetes-access-controller) -> upstream redirect | not yet migrated | 로컬 공개 페이지 필요 |
| ACP 하위 `/ja/solutions/acp/system-access-controller` | `corp-web-contents/pages/solutions/acp/system-access-controller` | public [`/platform/security/system-access-controller`](https://stage.querypie.ai/platform/security/system-access-controller) -> upstream redirect | not yet migrated | 로컬 공개 페이지 필요 |
| ACP 하위 `/ja/solutions/acp/web-access-controller` | `corp-web-contents/pages/solutions/acp/web-access-controller` | public [`/platform/security/web-access-controller`](https://stage.querypie.ai/platform/security/web-access-controller) -> upstream redirect | not yet migrated | 로컬 공개 페이지 필요 |
| ACP 하위 `/ja/solutions/acp/integrations` | `corp-web-contents/pages/solutions/acp/integrations` | 별도 로컬 공개 페이지 없음 | not yet migrated | 공개 경로 설계부터 필요 |
| EULA `/ja/eula` | `corp-web-contents/pages/eula` | [`/eula`](https://stage.querypie.ai/eula) -> upstream redirect | not yet migrated | 로컬 법률 페이지 필요 |
| 개인정보처리방침 `/ja/privacy-policy` 계열 | `corp-web-contents/pages/privacy-policy-*` versioned roots 35개 | [`/privacy-policy`](https://stage.querypie.ai/privacy-policy) -> upstream redirect | scope decision needed | 최신 단일 공개본만 로컬화할지, 버전 아카이브까지 가져올지 결정 필요 |
| 이용약관 `/ja/terms-of-service` 계열 | `corp-web-contents/pages/terms-of-service-*` roots 3개 | [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) -> upstream redirect | scope decision needed | 최신 공개본만 로컬화할지 다국어/버전 보존이 필요한지 결정 필요 |
| `corp-web-app` 전용 `/ja/plans` | `corp-web-app/src/app/ja/plans/page.tsx` | 대응 로컬 페이지 없음 | scope decision needed | 일본 사이트 범위에 포함할지 먼저 판단 필요 |
| `corp-web-app` 전용 `/ja/key-values` | `corp-web-app/src/app/ja/key-values/page.tsx` | 대응 로컬 페이지 없음 | scope decision needed | 일본 사이트 범위에 포함할지 먼저 판단 필요 |
| `corp-web-app` 전용 `/pricing` | `corp-web-app/src/app/pricing/page.tsx`, `corp-web-japan/src/app/pricing/calculator/page.tsx` | [`/pricing/calculator`](https://stage.querypie.ai/pricing/calculator) only | scope decision needed | 어떤 공개 가격/계산기 UX를 목표로 할지 별도 결정 필요 |

## 2. 발행물 / 리소스 / 데모 이관 인벤토리

이 표는 소스 콘텐츠 군과 현재 `corp-web-japan` 대응 상태를 요약한 것입니다.
이들은 “모두 이관 대상”이지만, 구현의 중심은 route-local 정적 페이지가 아니라 MDX/레코드/리스트/디테일 구조입니다.

| 콘텐츠 군 | `corp-web-contents` 기준 | 현재 `corp-web-japan` 대응 | 현재 상태 | 메모 |
| --- | --- | --- | --- | --- |
| 블로그 | `features/documentation/blog` 29개 | [`/blog`](https://stage.querypie.ai/blog) + [`/blog/:id/:slug`](https://stage.querypie.ai/blog) | migrated | 로컬 MDX 기반 |
| 화이트페이퍼 | `features/documentation/white-paper` 30개 + download 3개 | [`/whitepapers`](https://stage.querypie.ai/whitepapers) + detail/download routes | migrated | 로컬 detail / gated download 구조 보유 |
| 뉴스 | `company/news` 허브 + 로컬 MDX corpus | [`/news`](https://stage.querypie.ai/news) + detail | migrated | 외부 기사 direct open이 아니라 로컬 detail 우선 |
| 이벤트 | `features/demo/webinars` 27개 | [`/events`](https://stage.querypie.ai/events) + detail | partial | detail/corpus는 존재하지만 list 공개 정책은 아직 gated 성격이 남아 있음 |
| use-cases | `features/demo/use-cases` 29개 | [`/demo/use-cases`](https://stage.querypie.ai/demo/use-cases) + detail | migrated | 로컬 MDX 기반 |
| AIP demo | `features/demo/aip-features` 1개 | [`/demo/aip`](https://stage.querypie.ai/demo/aip) + detail | migrated | 현재 corpus는 1개 |
| ACP demo | `features/demo/acp-features` 26개 | [`/demo/acp`](https://stage.querypie.ai/demo/acp) + detail | migrated | 로컬 MDX 기반 |
| introduction deck | `features/documentation` 계열에서 분리된 리소스 | [`/introduction-deck`](https://stage.querypie.ai/introduction-deck) + detail | migrated | 로컬 리소스 계열 |
| glossary | `features/documentation/glossary-items` | [`/glossary`](https://stage.querypie.ai/glossary) + detail | migrated | 로컬 리소스 계열 |
| manuals | 설치/문서 계열 일부 대체 | [`/manuals`](https://stage.querypie.ai/manuals) + detail | migrated | 로컬 리소스 계열 |
| resources hub | 여러 리소스 군 집계 | [`/resources`](https://stage.querypie.ai/resources) | migrated | 로컬 허브 |

## 3. route-local authoring 관점의 현재 우선순위

정적/서비스/정책 페이지만 놓고 보면, 현재 가장 직접적인 작업 순서는 다음과 같습니다.

1. [`/t/services/aip`](https://stage.querypie.ai/t/services/aip) -> `/services/aip` 공개 승격
2. [`/t/services/acp`](https://stage.querypie.ai/t/services/acp) -> `/services/acp` 공개 승격
3. [`/t/services/fde`](https://stage.querypie.ai/t/services/fde) -> `/services/fde` 공개 승격
4. [`/t/about-us`](https://stage.querypie.ai/t/about-us) -> `/about-us` 공개 승격
5. [`/t/certifications`](https://stage.querypie.ai/t/certifications) -> `/certifications` 공개 승격
6. [`/t/cookie-preference`](https://stage.querypie.ai/t/cookie-preference) -> `/cookie-preference` 공개 승격
7. [`/t/solutions/aip/usage-based-llm`](https://stage.querypie.ai/t/solutions/aip/usage-based-llm) 공개 canonical 결정 및 승격
8. [`/t/solutions/aip/mcp-gateway`](https://stage.querypie.ai/t/solutions/aip/mcp-gateway) 공개 canonical 결정 및 승격
9. AIP/ACP integrations 및 ACP 하위 보안 페이지군 공개 로컬 페이지 신설
10. EULA / privacy-policy / terms-of-service 로컬 법률 페이지 전략 확정

## 4. 현재 route-local authoring의 좋은 기준점

다음 페이지들은 이미 `corp-web-japan` 안에서 비교적 좋은 기준점 역할을 합니다.

- [`/`](https://stage.querypie.ai/)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)

이들은 “페이지에서 섹션 순서와 카피를 읽을 수 있어야 한다”는 원칙을 설명하는 레퍼런스로 쓰기에 적합합니다.
반대로 preview-only 정적 페이지들은 아직 “소스는 이미 로컬로 옮겼지만 public canonical 승격이 남은 상태”로 보는 편이 정확합니다.

## 5. 비대상 / 별도 추적 대상

다음은 이번 문서의 “웹사이트 페이지 이관 목표”에서는 분리해서 보는 것이 맞습니다.

### `corp-web-app` 쪽 비대상

- `src/app/api/**`
- `src/app/docs/**`
- `src/app/wiki/**`
- `src/app/public/[...pathname]/route.ts`
- `src/app/*sitemap*`
- `src/app/en/internal/**`

### `corp-web-contents` 쪽 비대상

- `pages/internal/**`
- 운영/실험용 가이드성 문서
- 루트 없는 내부 MDX 작성 가이드

## 핵심 결론

요약하면 다음과 같습니다.

1. `corp-web-contents`와 `corp-web-app`이 제공하던 일본 사이트용 공개 페이지군은 이미 `corp-web-japan`에서 상당 부분 흡수되었습니다.
2. 발행물/리소스/데모 계열은 대체로 로컬화가 많이 진행되었습니다.
3. 반면 정적 회사/서비스/정책 페이지는 아직 preview-only 또는 upstream redirect 상태가 많습니다.
4. 따라서 현재 `Route-Local Authoring`의 핵심 남은 범위는 “새 static-page refactor 후보를 더 찾는 것”보다,
   이미 preview 또는 redirect로 존재하는 정적 페이지군을 공개 로컬 canonical 페이지로 마무리하는 것입니다.
5. 특히 `/about-us`, `/certifications`, `/cookie-preference`, `/services/aip`, `/services/acp`, `/services/fde`와 AIP/ACP 하위 솔루션 페이지군이 우선 정리 대상입니다.
