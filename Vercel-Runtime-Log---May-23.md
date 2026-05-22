# Vercel Runtime Log - May 23

날짜: 2026-05-23
감사 수행 시각: 2026-05-23 03:00 KST
저장소 위키: `querypie/corp-web-japan`
Vercel 프로젝트: `corp-web-japan`
환경: `production`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `bf23acf` (`test: add stage sitemap E2E workflow (#581)`)

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-23 00:00:00`부터 `2026-05-23 23:59:59`까지
- 실제 데이터 범위: `2026-05-23 00:00:00` KST ~ `2026-05-23 03:00` KST (당일 부분 데이터, 이전 24h 전체가 아님)
- 확인 초점: `307`/`308`, `404`, `500`/`502`/`503`/`504`, `--level error`

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 `5xx`가 아닌 행이 섞일 수 있으므로 `5xx` 집계는 status field를 기준으로 별도 필터링했습니다.
- `404` 및 `307` status-specific query에서 dedupe 후 `42`/`50` unique log ID가 확인되었습니다. 이는 exact total이 아닌 sampled top-set입니다.
- Manual live recheck는 로그 수집 후 별도에 실행했으므로, 로그 기반 count에는 포함되지 않습니다.

## 요약

1. `5xx`는 이 window에 전혀 없습니다. `direct 500`/`502`/`503`/`504` 및 `--level error` client-side `5xx` 필터 모두 `0`건입니다.
2. `404`는 `42` unique row, `26` distinct path로 scanner/probe noise와 소수의 stale 경로가 sampled top-set에 보입니다.
3. `307`은 `50` unique row로 legacy `/features/documentation/*`, `/features/demo/*`, locale-prefixed 경로 redirect 샘플이 확인되었습니다.
4. `308`은 `/demo/use-cases`에서 `1`건 확인되었습니다.

## 상태 코드별 요약

| 상태 | 확인된 샘플 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 | legacy `/features/documentation/*`, `/features/demo/*`, locale-prefixed 경로 redirect 샘플 |
| 308 | 1 | `/demo/use-cases` trailing-slash redirect 샘플 |
| 404 | 42 | scanner/probe + stale 경로 샘플; exact total이 아님 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | error-level 로그 자체가 없음 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 6 | `/.well-known/traffic-advice` | scanner-noise | Chrome Privacy Preserving Prefetch Proxy |
| 3 | `/ip` | scanner-noise | 직접 IP 프로브 |
| 3 | `/sitemap.txt` | scanner-noise | 검색엔진 sitemaps probe |
| 3 | `/terms-of-use` | scanner-noise/stale | 구형 경로 탐색 |
| 2 | `/posts/event/1` | stale-path | legacy `/posts/event/*` 경로 |
| 2 | `/events/6/kansai-ai-meetup-vol-3` | stale-path | 존재하지 않는 이벤트 경로 |
| 2 | `/login` | stale-path | 구형 앱 경로 탐색 |
| 2 | `/app` | stale-path | 구형 앱 경로 탐색 |
| 1 | `/features/demo/webinars/6/querypie-side-kick-teaser-ko` | stale-path | 존재하지 않는 웨비나 경로 |
| 1 | `/apple-touch-icon-precomposed.png` | scanner-noise | iOS Safari Web Clip / PWA 에셋 탐색 |
| 1 | `/apple-touch-icon.png` | scanner-noise | iOS Safari Web Clip / PWA 에셋 탐색 |
| 1 | `/sites/favicon.png` | scanner-noise | favicon probe |
| 1 | `/atom.xml` | scanner-noise | feed probe |
| 1 | `/security.txt` | scanner-noise | web standard discovery probe |
| 1 | `/.well-known/security.txt` | scanner-noise | web standard discovery probe |
| 1 | `/sitemap.xml.gz` | scanner-noise | 검색엔진 sitemaps probe |
| 1 | `/sitemap_index.xml` | scanner-noise | 검색엔진 sitemaps probe |
| 1 | `/xmlrpc.php` | scanner-noise | WordPress exploit probe |
| 1 | `/sitemaps.xml` | scanner-noise | 검색엔진 sitemaps probe |
| 1 | `/posts/event/3` | stale-path | legacy `/posts/event/*` 경로 |
| 1 | `/customer/address_file/upload` | scanner-noise | exploit probe |
| 1 | `/querypie/license/community/apply` | stale-path | 구형 라이선스 경로 |
| 1 | `/events/20/air-company-querypie-mcp-webinar-...` | malformed/stale | URL-encoded 오버롱 이벤트 타이틀; 직접 접근 |
| 1 | `/posts/event/5` | stale-path | legacy `/posts/event/*` 경로 |
| 1 | `/api/og/cookie-preference` | stale-path | 구형 OG/API 경로 |
| 1 | `/posts/event/6` | stale-path | legacy `/posts/event/*` 경로 |
| 1 | `/posts/event/2` | stale-path | legacy `/posts/event/*` 경로 |

### 307 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 2 | `/features/demo/acp-features/10/use-web-terminal` | redirect | `https://www.querypie.com/...` 외부 redirect |
| 2 | `/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` | redirect | `https://querypie.ai/whitepapers/28/...` same-origin redirect |
| 2 | `/ja/features/documentation` | redirect | `https://www.querypie.com/ja/features/documentation` 외부 redirect |
| 2 | `/whitepapers/25/ai-transformation-japan` | redirect | same-origin redirect |
| 2 | `/events/9/querypie-databases-nosql-ledger-ko` | redirect | same-origin redirect |
| 2 | `/events/7/querypie-integrations-scim-slack-vault-ko` | redirect | same-origin redirect |
| 2 | `/events/13/querypie-kubernetes-management-ko` | redirect | same-origin redirect |
| 1 | `/events/4/aip-mcp-hands-on-workshop` | redirect | same-origin redirect |
| 1 | `/querypie/license/community/apply` | redirect | same-origin redirect |
| 1 | `/ja/solutions/acp` | redirect | `https://www.querypie.com/ja/solutions/acp` 외부 redirect |
| 1 | `/features/documentation/blog/1/agentless-philosophy` | redirect | `https://querypie.ai/blog/1/...` same-origin redirect |
| 1 | `/ja/features/documentation/white-paper/14/reverse-tunneling-jumphost-solution` | redirect | `https://querypie.ai/whitepapers/14/...` same-origin redirect |
| 1 | `/ko/features/documentation/white-paper/15/redefining-pam-for-the-mcp-era` | redirect | `https://www.querypie.com/ko/...` 외부 redirect |
| 1 | `/events/1/ai-agent-adoption-webinar` | redirect | same-origin redirect |
| 1 | `/ko/features/documentation` | redirect | `https://www.querypie.com/ko/features/documentation` 외부 redirect |
| 1 | `/ja/company/contact-us` | redirect | `https://www.querypie.com/ja/company/contact-us` 외부 redirect |
| 1 | `/ja/features/demo/use-cases/29/seo-analyst` | redirect | `https://querypie.ai/use-cases/29/...` same-origin redirect |
| 1 | `/news/4/querypie-partners-with-typed-...` | redirect | same-origin redirect |
| 1 | `/features/documentation/white-paper/27/llm-evaluation-agentic-rag-part2` | redirect | `https://querypie.ai/whitepapers/27/...` same-origin redirect |
| 1 | `/features/demo/acp-features/12/grant-permissions-users-2` | redirect | `https://www.querypie.com/...` 외부 redirect |
| 1 | `/features/documentation/white-paper/30/saas-end-or-evolution` | redirect | `https://querypie.ai/whitepapers/30/...` same-origin redirect |
| 1 | `/features/demo/webinars/13/querypie-kubernetes-management-ko` | redirect | same-origin redirect |
| 1 | `/features/demo/use-cases/2/lovo-ai-tom-lee` | redirect | `https://querypie.ai/use-cases/2/...` same-origin redirect |
| 1 | `/features/documentation/blog/18/why-is-sso-important` | redirect | `https://querypie.ai/blog/18/...` same-origin redirect |
| 1 | `/features/documentation/white-paper/10/querypie-devsecops-pipeline` | redirect | `https://querypie.ai/whitepapers/10/...` same-origin redirect |
| 1 | `/ja/platform/ai/aip/mcp-gateway` | redirect | `https://www.querypie.com/ja/...` 외부 redirect |
| 1 | `/features/documentation/blog/21/why-we-need-ai-red-teaming` | redirect | `https://querypie.ai/blog/21/...` same-origin redirect |
| 1 | `/features/demo/use-cases/10/kubernetes-manager-agent` | redirect | `https://querypie.ai/use-cases/10/...` same-origin redirect |
| 1 | `/ja/features/documentation/white-paper/29/ai-agent-guardrails-governance-2026-implementation` | redirect | `https://querypie.ai/whitepapers/29/...` same-origin redirect |
| 1 | `/ja/features/documentation/white-paper/11/efficient-audit-log-management` | redirect | `https://querypie.ai/whitepapers/11/...` same-origin redirect |
| 1 | `/use-cases/3/air-company-mori-takeshi-...` | redirect | same-origin redirect |
| 1 | `/company/news` | redirect | same-origin redirect |
| 1 | `/features/demo/use-cases/27/quotation-ai-agent` | redirect | `https://querypie.ai/use-cases/27/...` same-origin redirect |
| 1 | `/ja/features/documentation/white-paper/15/redefining-pam-for-the-mcp-era` | redirect | `https://querypie.ai/whitepapers/15/...` same-origin redirect |
| 1 | `/features/documentation/white-paper/17/ai-autonomous-access-control` | redirect | `https://querypie.ai/whitepapers/17/...` same-origin redirect |
| 1 | `/features/documentation/blog/22/ai-agent-security-replit-case` | redirect | `https://querypie.ai/blog/22/...` same-origin redirect |
| 1 | `/resources/discover/white-paper/19/google-agentspace-vs-querypie-mcp-pam` | redirect | same-origin redirect |
| 1 | `/ja/features/documentation/blog/6/integration-connection-paradigm` | redirect | `https://querypie.ai/blog/6/...` same-origin redirect |
| 1 | `/resources/discover/white-paper/15/redefining-pam-for-the-mcp-era` | redirect | same-origin redirect |
| 1 | `/events/11/querypie-server-management-ko` | redirect | same-origin redirect |

### 308 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 1 | `/demo/use-cases` | redirect | trailing-slash canonicalization |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

## 운영적 해석

1. `5xx`는 runtime log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.

2. `404`는 대부분 scanner/bot noise이며, 현재 사이트 구조상 새로운 반복적 콘텐츠 404는 없습니다.
   - `/.well-known/traffic-advice`, `/xmlrpc.php`, `/security.txt`, `/apple-touch-icon*.png`, `/atom.xml`, `/sites/favicon.png`, `/sitemap*.xml` 등은 scanner noise로 분류합니다.
   - `/ip`, `/customer/address_file/upload` 등은 직접 프로브/공격 시도로 분류합니다.
   - `/posts/event/1`, `/posts/event/2`, `/posts/event/3`, `/posts/event/5`, `/posts/event/6`, `/events/6/kansai-ai-meetup-vol-3` 등은 stale-path로 분류합니다.
   - `/events/20/...long-encoded...`는 malformed 외부/직접 접근으로 분류합니다.
   - `/login`, `/app`, `/terms-of-use` 등은 구형 경로 탐색으로 분류합니다.

3. `307`은 legacy `/features/documentation/*`, `/features/demo/*`, locale-prefixed 경로, whitepaper/blog canonicalization redirect가 대부분입니다.
   - 일부는 `querypie.ai` same-origin redirect, 일부는 `www.querypie.com` 외부 redirect입니다.
   - 이는 기존에 운영 중인 redirect 정책의 정상 동작으로 보입니다.

4. `308`은 `/demo/use-cases` trailing-slash redirect `1`건이며, 정상 canonicalization입니다.

## 권장 다음 조치

1. 현재 접근 가능한 runtime logs 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
2. scanner/probe path는 redirect-review work에서 제외합니다.
3. `/posts/event/6` 또는 `/events/6/kansai-ai-meetup-vol-3` 같은 stale-path는 별도의 콘텐츠/라우팅 정책 감사에서 first-party 링크 여부를 확인합니다.
4. 2026-05-23 24:00 KST 이후 완료된 당일 전체 데이터가 필요하다면, 이 cron은 접근 가능한 24h window 안에서만 동작하므로 별도의 지속 수집 파이프라인이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
