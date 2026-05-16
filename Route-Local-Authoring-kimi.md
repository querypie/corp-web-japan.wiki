# Route-Local Authoring (Kimi)

## 목적

이 문서는 `corp-web-japan`에서 말하는 `route-local authoring`의 의미를 최신 `origin/main` 기준으로 다시 정리하고, 일본 사이트 이관 범위 중 아직 남아 있는 **비-MDX public page authoring / rollout** 작업만 별도로 추적하기 위한 기준 문서입니다.

핵심 질문은 다음 하나입니다.

- `corp-web-japan`에서 아직 public local page로 마무리해야 하는 비-MDX 페이지는 무엇인가?

이 문서는 전체 사이트 migration 대시보드가 아닙니다. 이미 별도 publication / MDX 체계로 관리되는 콘텐츠 계열은 의도적으로 제외합니다.

## 기준 스냅샷

- 대상 저장소: `querypie/corp-web-japan`
- latest `origin/main`: `6f312a2f6f06c6177589bcfc56821194f2377728`
- commit time: `2026-05-16 22:42:00 +0900`
- commit title: `refactor: center AIP integrations hero heading and lead (#555)`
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

최신 main에는 이 패턴을 설명하는 개발자용 문서와 사례 문서가 있습니다.

- `docs/route-local-refactoring-for-developers.md`
- `docs/route-local-refactoring-for-developers.ko.md`
- `docs/route-local-refactoring-examples.md`
- `docs/route-local-refactoring-examples.ko.md`
- `docs/static-page-route-local-authoring.md`
- `docs/code-location-conventions.md`
- `.agents/skills/static-page-route-local-authoring/SKILL.md`

관련 page-family / adjacent guidance도 있습니다.

- `docs/company-page-layout-contract.md`
- `docs/legal-mdx-refactoring-rules.md`
- `docs/route-aligned-mdx-authoring-for-developers.md`
- `docs/route-aligned-mdx-authoring-for-developers.ko.md`
- `docs/browser-render-parity-comparison.md`
- `.agents/skills/browser-render-parity-comparison/SKILL.md`

최신 main에는 MDX collection inventory 문서도 추가되어 있습니다.

- `docs/mdx-collection-inventory.md`
- `docs/mdx-collection-inventory.ko.md`

이 MDX inventory 문서들은 인접 참고 자료로는 유용하지만, 해당 publication/content 계열은 이 문서의 비-MDX route-local backlog 범위 밖입니다.

route-local 개발자용 문서는 현재 기준 route로 다음 파일을 직접 언급합니다.

- `src/app/page.tsx`
- `src/app/about-us/page.tsx`
- `src/app/t/platforms/acp/page.tsx`

## 명시적 제외 범위

다음 계열은 이미 publication / MDX migration 축으로 관리되므로 이 문서의 대상이 아닙니다.

- `/blog`, `/blog/:id/:slug`
- `/whitepapers`, `/whitepapers/:id/:slug`
- `/news`, `/news/:id/:slug`
- `/events`, `/events/:id/:slug`
- `/use-cases`, `/use-cases/:id/:slug` (`/demo/use-cases*`는 legacy redirect)
- `/demo/aip`, `/demo/aip/:id/:slug`
- `/demo/acp`, `/demo/acp/:id/:slug`
- `/resources`
- `/introduction-deck`, `/introduction-deck/:id/:slug`
- `/glossary`, `/glossary/:id/:slug`
- `/manuals`, `/manuals/:id/:slug`
- 관련 preview/internal/demo list routes

또한 다음은 일반적인 route-local authoring 대상이 아닙니다.

- `src/app/api/**`
- `src/app/internal/**`
- `src/app/[...missing]/page.tsx`
- helper용 redirect route 자체
- launch-gated internal 검증 페이지

## latest main 기준 현재 구현 요약

### 이미 public local page로 정착한 비-MDX 페이지

최신 main에서 다음 경로는 이미 public local page입니다.

- [`/`](https://stage.querypie.ai/)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)
- [`/about-us`](https://stage.querypie.ai/about-us)
- [`/certifications`](https://stage.querypie.ai/certifications)
- [`/contact-us`](https://stage.querypie.ai/contact-us)
- [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)
- [`/eula`](https://stage.querypie.ai/eula)
- [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)
- [`/privacy-policy/:slug`](https://stage.querypie.ai/privacy-policy/2026-01-15)
- [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
- [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm)
- [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway)

중요한 최신 main 기준점은 다음과 같습니다.

- `/cookie-preference`는 `/t/cookie-preference` preview-only page가 아니라 public `page.tsx` route입니다.
- `/eula`와 `/terms-of-service`는 public route이며 route-adjacent `content.mdx`를 사용합니다.
- `/privacy-policy`와 `/privacy-policy/:slug`도 public route이며 `src/content/privacy-policy/*.mdx` version records를 사용합니다.
- `/contact-us`는 단순 redirect가 아니라 `/contact-us/submit`을 포함한 실제 local page + submit flow를 보유합니다.
- `src/app/sitemap.ts`에는 static route로 `/cookie-preference`, `/eula`, `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway`, `/use-cases`가 포함되어 있습니다. `/privacy-policy`와 `/terms-of-service`는 현재 local public page이지만, sitemap static entry에는 아직 포함되어 있지 않습니다.

### preview 구현은 있으나 public canonical이 아직 upstream redirect인 페이지

다음 경로는 local preview 구현이 있지만, 대응 public route는 아직 `www.querypie.com/ja`로 redirect되거나 public canonical 결정이 끝나지 않았습니다.

- [`/t/platforms/aip`](https://stage.querypie.ai/t/platforms/aip), public redirects [`/services/aip`](https://stage.querypie.ai/services/aip), [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platform/ai/aip`](https://stage.querypie.ai/platform/ai/aip)
- [`/t/platforms/acp`](https://stage.querypie.ai/t/platforms/acp), public redirects [`/services/acp`](https://stage.querypie.ai/services/acp), [`/platforms/acp`](https://stage.querypie.ai/platforms/acp)
- [`/t/services/fde`](https://stage.querypie.ai/t/services/fde), public redirects [`/services/fde`](https://stage.querypie.ai/services/fde), [`/platform/ai/aip/fde-services`](https://stage.querypie.ai/platform/ai/aip/fde-services)
- [`/t/platforms/aip/integrations`](https://stage.querypie.ai/t/platforms/aip/integrations), public redirect [`/platform/ai/aip/integrations`](https://stage.querypie.ai/platform/ai/aip/integrations)
- [`/t/platforms/acp/database-access-controller`](https://stage.querypie.ai/t/platforms/acp/database-access-controller), public redirect [`/platform/security/database-access-controller`](https://stage.querypie.ai/platform/security/database-access-controller)
- [`/t/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/t/platforms/acp/kubernetes-access-controller), public redirect [`/platform/security/kubernetes-access-controller`](https://stage.querypie.ai/platform/security/kubernetes-access-controller)
- [`/t/platforms/acp/system-access-controller`](https://stage.querypie.ai/t/platforms/acp/system-access-controller), public redirect [`/platform/security/system-access-controller`](https://stage.querypie.ai/platform/security/system-access-controller)
- [`/t/platforms/acp/web-access-controller`](https://stage.querypie.ai/t/platforms/acp/web-access-controller), public redirect [`/platform/security/web-access-controller`](https://stage.querypie.ai/platform/security/web-access-controller)
- [`/t/platforms/acp/integrations`](https://stage.querypie.ai/t/platforms/acp/integrations), public canonical route는 아직 미정
- [`/t/plans`](https://stage.querypie.ai/t/plans), [`/t/plans/aip`](https://stage.querypie.ai/t/plans/aip), [`/t/plans/acp`](https://stage.querypie.ai/t/plans/acp), public canonical route는 아직 미정

중요한 최신 main 기준점은 다음과 같습니다.

- AIP/ACP preview route는 `/t/services/aip`, `/t/services/acp`가 아니라 `/t/platforms/aip`, `/t/platforms/acp`입니다.
- 최신 main에는 upstream으로 redirect되는 top-level alias `/platforms/aip`, `/platforms/acp`도 있습니다.
- FDE는 AIP child가 아니라 `/t/services/fde` preview route로 유지됩니다.
- ACP child pages는 더 이상 “preview 없음”이 아닙니다. `/t/platforms/acp/*` preview pages가 존재하지만, public canonical은 아직 redirect-only 상태입니다.
- AIP usage-based LLM과 MCP gateway는 preview-only 상태에서 public local route `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway`로 승격되었습니다. 기존 `/platform/ai/aip/usage-based-llm`, `/platform/ai/aip/mcp-gateway`는 local canonical route로 307 redirect합니다.
- plans preview는 이제 `/t/plans/aip`, `/t/plans/acp`로 분리되어 있습니다. `/t/plans`는 AIP view를 기본으로 보여주고, legacy `?aip` / `?acp` query 사용은 해당 child preview route로 redirect합니다.

### 아직 standalone 비-MDX local page가 없는 항목

다음은 route decision 또는 scope decision 상태로 남아 있습니다.

- ACP integrations의 public canonical route
- 일본 사이트에 계속 필요하다면 `corp-web-app` 전용 `/ja/key-values`의 local 대응 페이지
- 현재 `/t/plans`, `/t/plans/aip`, `/t/plans/acp` preview를 넘어서는 pricing/plans public route 전략
- `/pricing/calculator`는 현재 `notFound()` helper page이므로 public pricing implementation으로 보지 않습니다.

## 비-MDX public page 인벤토리

| 페이지군 | latest main의 local 상태 | 현재 상태 | 다음 단계 |
| --- | --- | --- | --- |
| Home | [`/`](https://stage.querypie.ai/) | migrated | route-local 기준점으로 유지 |
| AI Crew solution | [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew) | migrated | 특정 섹션이 아직 의미 있는 구조를 숨길 때만 cleanup |
| AI Dashi solution | [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | migrated | 특정 섹션의 primitive 경계가 필요할 때만 cleanup |
| About Us | [`/about-us`](https://stage.querypie.ai/about-us) | migrated | company-page 기준점으로 유지 |
| Certifications | [`/certifications`](https://stage.querypie.ai/certifications) | migrated | company-page layout contract 유지 |
| Contact Us | [`/contact-us`](https://stage.querypie.ai/contact-us), `/contact-us/submit` | migrated | local form + submit-flow contract 유지 |
| Cookie preference | [`/cookie-preference`](https://stage.querypie.ai/cookie-preference) | migrated | consent/settings interaction contract 유지 |
| EULA | [`/eula`](https://stage.querypie.ai/eula) with `src/app/eula/content.mdx` | migrated | legal document route-local MDX contract 유지 |
| Privacy Policy | [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/privacy-policy/:slug`](https://stage.querypie.ai/privacy-policy/2026-01-15), `src/content/privacy-policy/*.mdx` | migrated | versioned policy records와 canonical metadata 유지 |
| Terms of Service | [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) with `src/app/terms-of-service/content.mdx` | migrated | legal document route-local MDX contract 유지 |
| AIP platform main | preview [`/t/platforms/aip`](https://stage.querypie.ai/t/platforms/aip), public redirects [`/services/aip`](https://stage.querypie.ai/services/aip), [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), [`/platform/ai/aip`](https://stage.querypie.ai/platform/ai/aip) | partial | canonical public path 결정 후 local page 연결 |
| ACP platform main | preview [`/t/platforms/acp`](https://stage.querypie.ai/t/platforms/acp), public redirects [`/services/acp`](https://stage.querypie.ai/services/acp), [`/platforms/acp`](https://stage.querypie.ai/platforms/acp) | partial | canonical public path 결정 후 local page 연결 |
| FDE service | preview [`/t/services/fde`](https://stage.querypie.ai/t/services/fde), public redirects [`/services/fde`](https://stage.querypie.ai/services/fde), [`/platform/ai/aip/fde-services`](https://stage.querypie.ai/platform/ai/aip/fde-services) | partial | canonical route taxonomy 정리 후 하나의 local route 승격 |
| AIP usage-based LLM | public [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), legacy redirect [`/platform/ai/aip/usage-based-llm`](https://stage.querypie.ai/platform/ai/aip/usage-based-llm) | migrated | public local route와 sitemap entry 유지 |
| AIP MCP gateway | public [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway), legacy redirect [`/platform/ai/aip/mcp-gateway`](https://stage.querypie.ai/platform/ai/aip/mcp-gateway) | migrated | public local route와 sitemap entry 유지 |
| AIP integrations | preview [`/t/platforms/aip/integrations`](https://stage.querypie.ai/t/platforms/aip/integrations), public redirect [`/platform/ai/aip/integrations`](https://stage.querypie.ai/platform/ai/aip/integrations) | partial | preview를 public canonical로 승격 |
| ACP DAC | preview [`/t/platforms/acp/database-access-controller`](https://stage.querypie.ai/t/platforms/acp/database-access-controller), public redirect [`/platform/security/database-access-controller`](https://stage.querypie.ai/platform/security/database-access-controller) | partial | preview를 public canonical로 승격 |
| ACP KAC | preview [`/t/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/t/platforms/acp/kubernetes-access-controller), public redirect [`/platform/security/kubernetes-access-controller`](https://stage.querypie.ai/platform/security/kubernetes-access-controller) | partial | preview를 public canonical로 승격 |
| ACP SAC | preview [`/t/platforms/acp/system-access-controller`](https://stage.querypie.ai/t/platforms/acp/system-access-controller), public redirect [`/platform/security/system-access-controller`](https://stage.querypie.ai/platform/security/system-access-controller) | partial | preview를 public canonical로 승격 |
| ACP WAC | preview [`/t/platforms/acp/web-access-controller`](https://stage.querypie.ai/t/platforms/acp/web-access-controller), public redirect [`/platform/security/web-access-controller`](https://stage.querypie.ai/platform/security/web-access-controller) | partial | preview를 public canonical로 승격 |
| ACP integrations | preview [`/t/platforms/acp/integrations`](https://stage.querypie.ai/t/platforms/acp/integrations) | partial / route decision | public canonical path 결정 |
| Plans / pricing | preview [`/t/plans`](https://stage.querypie.ai/t/plans), [`/t/plans/aip`](https://stage.querypie.ai/t/plans/aip), [`/t/plans/acp`](https://stage.querypie.ai/t/plans/acp); `/pricing/calculator`는 `notFound()` helper page | partial / scope decision | public pricing/plans route 전략 결정 |
| Key values | latest main에서 local 대응 page 없음 | scope decision needed | 일본 사이트 범위 포함 여부 결정 |

## 현재 우선순위

latest main 기준으로는 다음 순서가 가장 자연스럽습니다.

1. platform/service page의 public route taxonomy 결정 및 적용
   - AIP: `/t/platforms/aip`, 현재 public redirect alias는 `/services/aip`, `/platforms/aip`, `/platform/ai/aip`
   - ACP: `/t/platforms/acp`, 현재 public redirect alias는 `/services/acp`, `/platforms/acp`
   - FDE: `/t/services/fde`, 현재 public redirect alias는 `/services/fde`, `/platform/ai/aip/fde-services`
2. 남은 AIP 하위 preview page를 public canonical로 승격
   - `/t/platforms/aip/integrations`
   - `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway`는 이미 public local route로 승격됨
3. ACP 하위 preview page를 public canonical로 승격
   - `/t/platforms/acp/database-access-controller`
   - `/t/platforms/acp/kubernetes-access-controller`
   - `/t/platforms/acp/system-access-controller`
   - `/t/platforms/acp/web-access-controller`
4. ACP integrations의 public canonical route 결정
5. `/t/plans`, `/t/plans/aip`, `/t/plans/acp`, pricing, `key-values`를 local public page로 가져갈지 결정
6. sitemap/SEO policy follow-up
   - latest main의 sitemap static routes에는 `/cookie-preference`, `/eula`, `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway`, `/use-cases`가 포함되어 있지만, `/privacy-policy`와 `/terms-of-service`는 아직 포함되어 있지 않습니다. 이것이 의도된 indexing 정책인지 별도 확인이 필요합니다.

## 현재 route-local 기준점

다음 public/preview local page는 현재 repo에서 좋은 기준점입니다.

- [`/`](https://stage.querypie.ai/)
- [`/about-us`](https://stage.querypie.ai/about-us)
- [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)
- [`/eula`](https://stage.querypie.ai/eula)
- [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)
- [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
- [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm)
- [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway)
- [`/t/platforms/acp`](https://stage.querypie.ai/t/platforms/acp)
- [`/t/plans/aip`](https://stage.querypie.ai/t/plans/aip)
- [`/t/plans/acp`](https://stage.querypie.ai/t/plans/acp)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)

이 경로들은 route가 authored copy와 composition을 소유하고, section file은 styling, layout primitive, media, interaction을 담당하는 방향을 보여줍니다.

단, legal / company / platform / pricing 계열은 같은 primitive family로 합치지 않습니다. route-local authoring 원칙은 공유하지만 각 page family의 UI, interaction, document-body contract는 별도로 다룹니다.

## 오래된 wiki 문구에서 수정해야 할 latest-main 기준점

- `/cookie-preference`, `/eula`, `/privacy-policy`, `/terms-of-service`를 preview-only 또는 upstream redirect-only로 설명하면 안 됩니다. 최신 main에서는 public local page입니다.
- `/about-us`, `/certifications`를 preview-only로 설명하면 안 됩니다. public local page입니다.
- AIP/ACP preview route를 `/t/services/aip`, `/t/services/acp`로 설명하면 안 됩니다. 최신 main은 `/t/platforms/aip`, `/t/platforms/acp`를 사용합니다.
- 현재 public redirect alias를 문서화할 때 `/platforms/aip`, `/platforms/acp`를 빠뜨리면 안 됩니다. 최신 main에 해당 top-level alias가 추가되어 있습니다.
- ACP child pages를 “preview 없음” 또는 “not yet migrated”로 설명하면 안 됩니다. 최신 main에는 `/t/platforms/acp/*` preview pages가 있습니다.
- `/t/plans`를 하나의 뭉뚱그린 preview page로만 취급하면 안 됩니다. 최신 main에는 `/t/plans/aip`, `/t/plans/acp` child preview가 있고, `/t/plans`는 AIP 기본 view 및 legacy product query redirect 역할을 합니다.
- AIP usage-based LLM과 MCP gateway를 아직 `/t/platforms/aip/*` preview-only page로 설명하면 안 됩니다. 최신 main에서는 `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway`가 indexable public local page이고, legacy `/platform/ai/aip/*` 경로는 해당 public local route로 redirect합니다.
- 문서형 publication family를 route-local authoring backlog로 취급하면 안 됩니다. 해당 범위는 MDX/publication track입니다.
- 새 MDX collection inventory 문서가 이 문서의 scope를 바꾸는 것으로 보면 안 됩니다. 그 문서들은 이 문서에서 제외한 publication/content track을 설명합니다.
- 삭제된 legacy `/posts/**` route를 남은 public migration candidate처럼 다루면 안 됩니다.
- legal, company, platform/service, pricing page를 하나의 generic primitive family로 합치면 안 됩니다. route-local authoring 원칙은 공유하지만, 각 family의 UI와 interaction contract는 다릅니다.

## 핵심 결론

`Route-Local Authoring` 문서는 이제 좁은 의미의 비-MDX page authoring 및 public rollout tracker로 읽어야 합니다.

최신 main에서는 주요 기준 페이지, company page, legal/policy pages, contact flow, AIP usage-based LLM / MCP gateway public pages, 개발자용 guidance가 의도한 모델에 더 가까워졌습니다. 이전 문서에서 남은 작업으로 분류했던 법률/쿠키 페이지와 일부 AIP 하위 페이지는 public local page로 승격되었습니다.

남은 작업은 주로 platform/service landing page의 public route taxonomy 결정, AIP integrations와 ACP preview pages의 public canonical rollout, ACP integrations route 선택, 그리고 pricing/plans 및 key-values 후보군에 대한 scope decision입니다.