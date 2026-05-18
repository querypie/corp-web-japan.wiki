# Route-Local Authoring (한국어)

## 목적

이 문서는 `corp-web-japan`에서 말하는 `route-local authoring`의 의미를 최신 `origin/main` 기준으로 다시 정리하고, 일본 사이트 이관 범위 중 아직 남아 있는 **비-MDX public page authoring / rollout** 작업만 별도로 추적하기 위한 기준 문서입니다.

핵심 질문은 다음 하나입니다.

- `corp-web-japan`에서 아직 public local page로 마무리해야 하는 비-MDX 페이지는 무엇인가?

이 문서는 전체 사이트 migration 대시보드가 아닙니다. 이미 별도 publication / MDX 체계로 관리되는 콘텐츠 계열은 의도적으로 제외합니다.

## 기준 스냅샷

- 대상 저장소: `querypie/corp-web-japan`
- latest `origin/main`: `558a679ab8e22be5e07d6ee8d75e3b975e1a4235`
- commit time: `2026-05-18 01:07:44 +0900`
- commit title: `fix: route legacy content redirects to local pages (#573)`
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

MDX collection inventory 문서도 있습니다.

- `docs/mdx-collection-inventory.md`
- `docs/mdx-collection-inventory.ko.md`

이 MDX inventory 문서들은 인접 참고 자료로는 유용하지만, 해당 publication/content 계열은 이 문서의 비-MDX route-local backlog 범위 밖입니다.

최신 main에서 현재 기준 route로 볼 수 있는 대표 파일은 다음과 같습니다.

- `src/app/page.tsx`
- `src/app/about-us/page.tsx`
- `src/app/certifications/page.tsx`
- `src/app/contact-us/page.tsx`
- `src/app/cookie-preference/page.tsx`
- `src/app/eula/page.tsx`
- `src/app/privacy-policy/page.tsx`
- `src/app/terms-of-service/page.tsx`
- `src/app/platforms/aip/page.tsx`
- `src/app/platforms/acp/page.tsx`
- `src/app/platforms/acp/database-access-controller/page.tsx`
- `src/app/plans/aip/page.tsx`
- `src/app/plans/acp/page.tsx`
- `src/app/services/fde/page.tsx`

## 명시적 제외 범위

이 문서는 비-MDX static/service/policy/company page authoring tracker입니다. 따라서 다음 콘텐츠 계열은 이 문서의 backlog에 넣지 않습니다.

- Blog
- Whitepapers
- News
- Events / webinars
- Use cases
- AIP demo
- ACP demo
- Introduction deck
- Glossary
- Manuals
- Resources hub와 resource publication detail pages

이 계열은 `src/content/**`와 publication/resource loader를 사용하는 별도 MDX/publication migration track에서 다룹니다.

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
- [`/platforms/aip`](https://stage.querypie.ai/platforms/aip)
- [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations)
- [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm)
- [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway)
- [`/platforms/acp`](https://stage.querypie.ai/platforms/acp)
- [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations)
- [`/platforms/acp/database-access-controller`](https://stage.querypie.ai/platforms/acp/database-access-controller)
- [`/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/platforms/acp/kubernetes-access-controller)
- [`/platforms/acp/system-access-controller`](https://stage.querypie.ai/platforms/acp/system-access-controller)
- [`/platforms/acp/web-access-controller`](https://stage.querypie.ai/platforms/acp/web-access-controller)
- [`/plans`](https://stage.querypie.ai/plans)
- [`/plans/aip`](https://stage.querypie.ai/plans/aip)
- [`/plans/acp`](https://stage.querypie.ai/plans/acp)
- [`/services/fde`](https://stage.querypie.ai/services/fde)

중요한 최신 main 기준점은 다음과 같습니다.

- `/cookie-preference`는 `/t/cookie-preference` preview-only page가 아니라 public `page.tsx` route입니다.
- `/eula`와 `/terms-of-service`는 public route이며 route-adjacent `content.mdx`를 사용합니다.
- `/privacy-policy`와 `/privacy-policy/:slug`도 public route이며 `src/content/privacy-policy/*.mdx` version records를 사용합니다.
- `/privacy-policy`와 `/terms-of-service`는 public local page이지만, `src/app/sitemap.ts`가 의도적으로 noindex page라고 주석 처리하고 sitemap에서 제외합니다.
- `/contact-us`는 단순 redirect가 아니라 `/contact-us/submit`을 포함한 실제 local page + submit flow를 보유합니다.
- `src/app/sitemap.ts`에는 `/cookie-preference`, `/eula`, `/plans`, `/plans/aip`, `/plans/acp`, `/platforms/aip`, `/platforms/aip/integrations`, `/platforms/acp`, `/platforms/acp/integrations`, `/platforms/acp/database-access-controller`, `/platforms/acp/kubernetes-access-controller`, `/platforms/acp/system-access-controller`, `/platforms/acp/web-access-controller`, `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway`, `/services/fde` 등이 포함되어 있습니다.

### public replacement 결정이 남은 비-MDX 페이지

latest main에서 주요 public replacement blocker는 없습니다.

- `/services/aip`는 local `/platforms/aip`로 307 redirect합니다.
- `/platform/ai/aihub`는 local `/platforms/aip`로 307 redirect합니다.
- `/platform/ai/aip`는 local `/platforms/aip`로 307 redirect합니다.
- `/services/acp`는 local `/platforms/acp`로 307 redirect합니다.
- `/company`는 local `/about-us`로 307 redirect합니다.
- `/company/news`와 `/ja/company/news`는 local `/news`로 307 redirect합니다.

### 아직 standalone 비-MDX local page가 없는 항목

다음은 migration blocker가 아니라 route-policy 또는 scope decision 상태입니다.

- `key-values` — latest main에 standalone local page는 없지만, `/platforms/aip`의 value-card section이 live `/ja/key-values`와 같은 콘텐츠를 포함합니다. 별도 `/key-values` alias/redirect를 둘지는 long-tail compatibility 정책으로 판단하면 됩니다.
- `/pricing/calculator` — 현재 `notFound()` helper page이므로 public pricing implementation으로 보지 않습니다.

## 비-MDX public page 인벤토리

| 페이지군 | latest main의 local 상태 | 현재 상태 | 다음 단계 |
| --- | --- | --- | --- |
| Home | [`/`](https://stage.querypie.ai/) | migrated | route-local 기준점으로 유지 |
| AI Crew solution | [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew) | migrated | 특정 섹션이 아직 의미 있는 구조를 숨길 때만 cleanup |
| AI Dashi solution | [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | migrated | 특정 섹션의 primitive 경계가 필요할 때만 cleanup |
| About Us | [`/about-us`](https://stage.querypie.ai/about-us), `/company` → `/about-us` | migrated | company-page 기준점으로 유지 |
| Certifications | [`/certifications`](https://stage.querypie.ai/certifications) | migrated | company-page layout contract 유지 |
| Contact Us | [`/contact-us`](https://stage.querypie.ai/contact-us), `/contact-us/submit` | migrated | local form + submit-flow contract 유지 |
| Cookie preference | [`/cookie-preference`](https://stage.querypie.ai/cookie-preference) | migrated | consent/settings interaction contract 유지 |
| EULA | [`/eula`](https://stage.querypie.ai/eula) with `src/app/eula/content.mdx` | migrated | legal document route-local MDX contract 유지 |
| Privacy Policy | [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/privacy-policy/:slug`](https://stage.querypie.ai/privacy-policy/2026-01-15), `src/content/privacy-policy/*.mdx` | migrated | public noindex legal-page policy 유지 |
| Terms of Service | [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) with `src/app/terms-of-service/content.mdx` | migrated | public noindex legal-page policy 유지 |
| AIP platform main | public [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), legacy redirects `/services/aip`, `/platform/ai/aihub`, `/platform/ai/aip` → `/platforms/aip` | migrated | public local route와 sitemap entry 유지 |
| AIP integrations | public [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations) | migrated | public local route와 sitemap entry 유지 |
| AIP usage-based LLM | public [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), legacy redirect [`/platform/ai/aip/usage-based-llm`](https://stage.querypie.ai/platform/ai/aip/usage-based-llm) | migrated | public local route와 sitemap entry 유지 |
| AIP MCP gateway | public [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway), legacy redirect [`/platform/ai/aip/mcp-gateway`](https://stage.querypie.ai/platform/ai/aip/mcp-gateway) | migrated | public local route와 sitemap entry 유지 |
| ACP platform main | public [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), local redirect [`/services/acp`](https://stage.querypie.ai/services/acp) | migrated | public local route와 sitemap entry 유지 |
| ACP integrations | public [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations) | migrated | public local route와 sitemap entry 유지 |
| ACP DAC | public [`/platforms/acp/database-access-controller`](https://stage.querypie.ai/platforms/acp/database-access-controller), legacy redirect [`/platform/security/database-access-controller`](https://stage.querypie.ai/platform/security/database-access-controller) | migrated | public local route와 sitemap entry 유지 |
| ACP KAC | public [`/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/platforms/acp/kubernetes-access-controller), legacy redirect [`/platform/security/kubernetes-access-controller`](https://stage.querypie.ai/platform/security/kubernetes-access-controller) | migrated | public local route와 sitemap entry 유지 |
| ACP SAC | public [`/platforms/acp/system-access-controller`](https://stage.querypie.ai/platforms/acp/system-access-controller), legacy redirect [`/platform/security/system-access-controller`](https://stage.querypie.ai/platform/security/system-access-controller) | migrated | public local route와 sitemap entry 유지 |
| ACP WAC | public [`/platforms/acp/web-access-controller`](https://stage.querypie.ai/platforms/acp/web-access-controller), legacy redirect [`/platform/security/web-access-controller`](https://stage.querypie.ai/platform/security/web-access-controller) | migrated | public local route와 sitemap entry 유지 |
| Plans / pricing | public [`/plans`](https://stage.querypie.ai/plans), [`/plans/aip`](https://stage.querypie.ai/plans/aip), [`/plans/acp`](https://stage.querypie.ai/plans/acp); `/pricing`은 `/plans`로 redirect, `/pricing/calculator`는 `notFound()` helper page | migrated | public local route와 sitemap entry 유지 |
| FDE service | public [`/services/fde`](https://stage.querypie.ai/services/fde), legacy redirect [`/platform/ai/aip/fde-services`](https://stage.querypie.ai/platform/ai/aip/fde-services) | migrated | public local route와 sitemap entry 유지 |
| Key values | standalone local page 없음; `/platforms/aip` value section으로 covered | optional route-policy decision | exact legacy endpoint 보존 여부만 별도 판단 |

## Route-local authoring 평가 결과

평가 기준:

- `High`: route가 주요 카피, CTA 의도, section 순서, page composition을 직접 보여 주며, section module은 UI primitive / layout / interaction에 집중한다.
- `Medium`: route가 기본 카피를 소유하지만, 큰 data blob, generated 형태의 catalog, 또는 압축된 helper contract 때문에 reviewer가 페이지 의미를 읽기 어렵다.
- `Scope decision`: 아직 public local page 또는 local 대응 route의 범위 결정이 필요하여 authoring 점수만으로 다음 작업을 정하기 어렵다.
- `N/A`: 이 문서의 비-MDX route-local page 평가 대상이 아니거나, local page가 아직 없다.

| 페이지군 | route-local authoring 평가 | 근거 |
| --- | --- | --- |
| Home | High | `src/app/page.tsx`가 hero, solution choices, roadmap, platform requirements, security, whitepaper, final CTA 흐름을 직접 구성한다. |
| AI Crew solution | High | `src/app/solutions/ai-crew/page.tsx`가 주요 섹션 카피와 순서를 route에서 직접 보여 주고, section files는 UI primitive와 interaction을 담당한다. |
| AI Dashi solution | High | `src/app/solutions/ai-dashi/page.tsx`가 release flow, risk, support, enterprise-ready 등 주요 narrative를 route-local JSX로 유지한다. |
| About Us | High | company page primitive는 UI만 담당하고, timeline / leadership / location copy가 route의 JSX composition으로 읽힌다. |
| Certifications | High | 인증 페이지 copy와 인증 card data가 route에 있고, shared company/certification section module은 rendering shell을 담당한다. |
| Contact Us | High | `src/app/contact-us/page.tsx`가 page intro와 form composition을 소유하고, form implementation은 section module로 분리되어 있다. |
| Cookie preference | High | route가 legal-style intro와 preference list composition을 소유하고, toggle state는 client section module에 격리되어 있다. |
| EULA | High | route-adjacent `content.mdx`가 문서 본문을 소유하고, `page.tsx`는 legal document shell과 metadata를 얇게 연결한다. |
| Privacy Policy | High | versioned MDX records가 document body를 소유하고, route는 latest alias, version canonical, metadata, document shell을 담당한다. |
| Terms of Service | High | route-adjacent `content.mdx` frontmatter/body가 문서 컨텐츠를 소유하고, route는 legal shell 연결에 집중한다. |
| AIP platform main | High | `/platforms/aip` route가 platform narrative와 CTA composition을 직접 보여 주며, AIP section module은 layout primitive를 담당한다. |
| AIP integrations | High | route가 hero, category catalog, product catalog, filtering entrypoint를 소유하고, shared integration section module은 filter/grid UI를 담당한다. |
| AIP usage-based LLM | High | route가 page copy와 feature composition을 직접 보유하고, section module은 rendering primitive와 media layout을 담당한다. |
| AIP MCP gateway | High | route가 MCP gateway copy, media, feature composition을 소유하고, section module은 UI primitive를 담당한다. |
| ACP platform main | High | route가 ACP narrative와 feature browser composition을 소유하고, interactive browser state는 dedicated client section module에 격리되어 있다. |
| ACP integrations | High | route가 integration catalog와 section composition을 직접 소유하고, catalog 표현도 normal TypeScript object literals 기준으로 정리되었다. |
| FDE service | High | route가 FDE service copy와 section composition을 직접 소유하고, section module은 page-specific layout primitive에 집중한다. |
| ACP DAC | High | `/platforms/acp/database-access-controller` public route는 route-authored JSX와 ACP static primitives를 사용한다. |
| ACP KAC | High | `/platforms/acp/kubernetes-access-controller` public route는 route-authored JSX와 ACP static primitives를 사용한다. |
| ACP SAC | High | `/platforms/acp/system-access-controller` public route는 route-authored JSX와 ACP static primitives를 사용한다. |
| ACP WAC | High | `/platforms/acp/web-access-controller` public route는 route-authored JSX와 ACP static primitives를 사용한다. |
| Plans / pricing | High | `/plans/aip`와 `/plans/acp`는 pricing cards와 comparison composition을 route-local JSX로 보유하고, `/plans`는 기본 AIP view와 legacy query redirect를 담당한다. |
| Key values | N/A / Scope decision | standalone local page가 없고, 현재는 `/platforms/aip` value section으로 covered 상태다. exact endpoint 보존 여부만 결정하면 된다. |

## 현재 우선순위

latest main 기준으로는 남은 public replacement blocker가 없습니다. 따라서 우선순위는 다음처럼 축소됩니다.

1. `key-values` exact legacy URL 보존 여부 결정
   - 콘텐츠 자체는 `/platforms/aip` value section으로 covered입니다.
   - 별도 `/key-values` alias/redirect는 long-tail compatibility 관점에서만 판단하면 됩니다.
2. 그 외 long-tail compatibility redirect는 실제 404나 잘못된 target이 확인될 때만 정리

## 현재 route-local 기준점

다음 public local page는 현재 repo에서 좋은 기준점입니다.

- [`/`](https://stage.querypie.ai/)
- [`/about-us`](https://stage.querypie.ai/about-us)
- [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)
- [`/eula`](https://stage.querypie.ai/eula)
- [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)
- [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
- [`/platforms/aip`](https://stage.querypie.ai/platforms/aip)
- [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations)
- [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm)
- [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway)
- [`/platforms/acp`](https://stage.querypie.ai/platforms/acp)
- [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations)
- [`/platforms/acp/database-access-controller`](https://stage.querypie.ai/platforms/acp/database-access-controller)
- [`/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/platforms/acp/kubernetes-access-controller)
- [`/platforms/acp/system-access-controller`](https://stage.querypie.ai/platforms/acp/system-access-controller)
- [`/platforms/acp/web-access-controller`](https://stage.querypie.ai/platforms/acp/web-access-controller)
- [`/plans`](https://stage.querypie.ai/plans)
- [`/plans/aip`](https://stage.querypie.ai/plans/aip)
- [`/plans/acp`](https://stage.querypie.ai/plans/acp)
- [`/services/fde`](https://stage.querypie.ai/services/fde)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)

이 경로들은 route가 authored copy와 composition을 소유하고, section file은 styling, layout primitive, media, interaction을 담당하는 방향을 보여줍니다.

단, legal / company / platform / pricing 계열은 같은 primitive family로 합치지 않습니다. route-local authoring 원칙은 공유하지만 각 page family의 UI, interaction, document-body contract는 별도로 다룹니다.

## 오래된 wiki 문구에서 수정해야 할 latest-main 기준점

- `/cookie-preference`, `/eula`, `/privacy-policy`, `/terms-of-service`를 preview-only 또는 upstream redirect-only로 설명하면 안 됩니다. 최신 main에서는 public local page입니다.
- `/privacy-policy`와 `/terms-of-service`가 sitemap에 없다는 점을 migration gap으로 설명하면 안 됩니다. 최신 main은 두 legal page를 intentional noindex로 문서화하고 sitemap에서 제외합니다.
- `/about-us`, `/certifications`를 preview-only로 설명하면 안 됩니다. public local page입니다.
- `/company`와 `/company/news`를 upstream-only로 설명하면 안 됩니다. 각각 local `/about-us`, `/news`로 redirect합니다.
- AIP/ACP landing page를 `/t/platforms/aip`, `/t/platforms/acp` preview-only로 설명하면 안 됩니다. 최신 main은 `/platforms/aip`, `/platforms/acp` public local pages를 사용합니다.
- `/services/aip`, `/platform/ai/aihub`, `/platform/ai/aip`를 upstream redirect blocker로 설명하면 안 됩니다. 최신 main에서는 모두 local `/platforms/aip`로 redirect합니다.
- AIP integrations와 ACP integrations를 preview-only 또는 route-decision 상태로 설명하면 안 됩니다. 최신 main은 `/platforms/aip/integrations`, `/platforms/acp/integrations` public local pages를 사용합니다.
- FDE를 `/t/services/fde` preview-only 또는 upstream redirect-only로 설명하면 안 됩니다. 최신 main은 `/services/fde` public local page를 사용합니다.
- ACP child pages를 preview-only, not yet migrated, 또는 upstream redirect-only로 설명하면 안 됩니다. 최신 main에는 `/platforms/acp/*` public local pages가 있고, public `/platform/security/*` routes는 해당 canonical routes로 redirect합니다.
- plans/pricing을 preview-only 또는 scope decision으로 설명하면 안 됩니다. 최신 main에는 `/plans`, `/plans/aip`, `/plans/acp` public local pages가 있고, `/pricing`은 `/plans`로 redirect합니다.
- AIP usage-based LLM과 MCP gateway를 아직 `/t/platforms/aip/*` preview-only page로 설명하면 안 됩니다. 최신 main에서는 `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway`가 indexable public local page이고, legacy `/platform/ai/aip/*` 경로는 해당 public local route로 redirect합니다.
- 문서형 publication family를 route-local authoring backlog로 취급하면 안 됩니다. 해당 범위는 MDX/publication track입니다.
- MDX collection inventory 문서가 이 문서의 scope를 바꾸는 것으로 보면 안 됩니다. 그 문서들은 이 문서에서 제외한 publication/content track을 설명합니다.
- 삭제된 legacy `/posts/**` route를 남은 public migration candidate처럼 다루면 안 됩니다.
- legal, company, platform/service, pricing page를 하나의 generic primitive family로 합치면 안 됩니다. route-local authoring 원칙은 공유하지만, 각 family의 UI와 interaction contract는 다릅니다.

## 핵심 결론

`Route-Local Authoring` 문서는 이제 좁은 의미의 비-MDX page authoring 및 public rollout tracker로 읽어야 합니다.

최신 main에서는 주요 기준 페이지, company page, legal/policy pages, contact flow, AIP/ACP/FDE platform-service public pages, AIP/ACP integrations/child public pages, plans/pricing public pages, 개발자용 guidance가 의도한 모델에 더 가까워졌습니다. 이전 문서에서 남은 작업으로 분류했던 법률/쿠키 페이지, AIP landing/integrations, ACP landing/integrations/child pages, FDE, plans/pricing, `/services/aip`, `/platform/ai/aihub`는 public local page 또는 local redirect 체계로 정리되었습니다.

남은 작업은 주로 `key-values` exact legacy URL을 별도 local alias/redirect로 보존할지에 대한 optional route-policy decision입니다.

## Related pages

- [Route-Local-Authoring](Route-Local-Authoring)
- [Route-Local-Authoring-ko](Route-Local-Authoring-ko)
- [Route-Local-Authoring-ja](Route-Local-Authoring-ja)
- [Website-Migration-Plan](Website-Migration-Plan)
- [Website-Migration-Plan-ko](Website-Migration-Plan-ko)
- [Website-Migration-Plan-ja](Website-Migration-Plan-ja)
