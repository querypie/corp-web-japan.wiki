# Vercel Runtime Log - May 20

날짜: 2026-05-20
감사 수행 시각: 2026-05-20 21:01 KST
저장소 위키: `querypie/corp-web-japan`
참고 페이지:
- [Vercel Runtime Log - Apr 25](Vercel-Runtime-Log---Apr-25)
- [Vercel Runtime Log - Apr 25 through Apr 27](Vercel-Runtime-Log---Apr-25-and-Apr-27)
- [Vercel Runtime Log - Apr 28 through May 5](Vercel-Runtime-Log---Apr-28-through-May-5)
- [Vercel Runtime Log - May 6](Vercel-Runtime-Log---May-6)
- [Vercel Runtime Log - May 7](Vercel-Runtime-Log---May-7)
- [Vercel Runtime Log - May 8](Vercel-Runtime-Log---May-8)
- [Vercel Runtime Log - May 13](Vercel-Runtime-Log---May-13)
- [Vercel Runtime Log - May 14](Vercel-Runtime-Log---May-14)
- [Vercel Runtime Log - May 15](Vercel-Runtime-Log---May-15)
- [Vercel Runtime Log - May 16](Vercel-Runtime-Log---May-16)
- [Vercel Runtime Log - May 17](Vercel-Runtime-Log---May-17)
- [Vercel Runtime Log - May 19](Vercel-Runtime-Log---May-19)
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `78e44b5` (`fix: offset publication detail sidebar (#579)`)
Vercel 프로젝트: `corp-web-japan`

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-20 00:00:00`부터 `2026-05-20 23:59:59`까지
- 실제 데이터 범위: 당일 진행 중인 로그이며 감사 시각(`21:01 KST`)까지의 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- `404` 및 `307` status-specific query에서 raw JSON line은 `1000`개까지 출력되었으나, dedupe 후 `50` unique log ID로 plateau되었습니다. 이는 ceiling이 아닌 sampled top-set입니다.
- Manual live recheck는 로그 수집 후 별도에 실행했으므로, 로그 기반 count에는 포함되지 않습니다.

## 요약

1. `2026-05-20` 접근 가능한 Vercel runtime logs 기준으로 production `5xx` entry가 보이지 않았습니다.
   - direct `500`: `0`
   - direct `502`: `0`
   - direct `503`: `0`
   - direct `504`: `0`
   - `--level error` client-side `5xx` filter: `0`

2. `307`은 legacy 경로 및 canonicalization redirect 패턴이 sampled top-set(`50` unique rows)에 보입니다. `308`은 `/demo/use-cases`에서 `2`건 확인되었습니다.

3. `404`는 scanner/probe noise와 소수의 stale 경로가 sampled top-set(`50` unique rows)에 보입니다. 대부분은 scanner/bot 기반 요청(`/.well-known/traffic-advice`, `/actuator/env`, `/api/config`, `/api/env`, `/secrets.json`, `/xmlrpc.php` 등)입니다.

4. 구체적인 5xx runtime error 신호가 없으므로, 현재까지 server-error 불안정성은 없는 것으로 판단됩니다.

## 상태 코드별 요약

| 상태 | 확인된 샘플 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 | legacy `/features/documentation/*`, `/features/demo/*`, locale-prefixed 경로 redirect 샘플 |
| 308 | 2 | `/demo/use-cases` trailing-slash redirect 샘플 |
| 404 | 50 | scanner/probe + stale 경로 샘플; exact total이 아님 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | 5xx 없음 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 4 | `/events/20/air-company-querypie-mcp-webinar-%E3%80%909/25(...)MCP활용사례` | malformed/stale | URL-encoded 오버롱 이벤트 타이틀; 직접 접근 |
| 3 | `/.well-known/traffic-advice` | scanner-noise | Chrome Privacy Preserving Prefetch Proxy |
| 2 | `/xmlrpc.php` | scanner-noise | WordPress exploit probe |
| 2 | `/cgi-bin/mt/mt-xmlrpc.cgi` | scanner-noise | Movable Type exploit probe |
| 2 | `/mt/mt-xmlrpc.cgi` | scanner-noise | Movable Type exploit probe |
| 2 | `/posts/event/1` | stale-path | legacy `/posts/event/*` 경로 |
| 2 | `/t/platforms/aip/integrations` | stale-path | 구형 경로 패턴 |
| 2 | `/api/og/ja/company/news` | stale-path | 구형 OG/API 경로 |
| 2 | `/events/6/kansai-ai-meetup-vol-3` | stale-path | 존재하지 않는 이벤트 경로 |
| 2 | `/api/config` | scanner-noise | config probe |
| 2 | `/appsettings.json` | scanner-noise | config probe |
| 2 | `/secrets.json` | scanner-noise | config/secret probe |
| 2 | `/api/env` | scanner-noise | config/secret probe |
| 2 | `/actuator/env` | scanner-noise | config/secret probe |
| 2 | `/posts/event/6` | stale-path | legacy `/posts/event/*` 경로 |
| 1 | `/feed` | scanner-noise | feed probe |
| 1 | `/apple-touch-icon-precomposed.png` | scanner-noise | icon probe |
| 1 | `/apple-touch-icon.png` | scanner-noise | icon probe |
| 1 | `/jahttps:/www.querypie.com/resources/discover/white-paper/16/next-step-mcp-pam` | malformed | 잘못된 scheme concat |
| 1 | `/kohttps:/www.querypie.com/resources/discover/white-paper/16/next-step-mcp-pam` | malformed | 잘못된 scheme concat |
| 1 | `/kohttps:/www.querypie.com/resources/discover/white-paper/15/redefining-pam-for-the-mcp-era` | malformed | 잘못된 scheme concat |
| 1 | `/jahttps:/www.querypie.com/resources/discover/white-paper/15/redefining-pam-for-the-mcp-era` | malformed | 잘못된 scheme concat |
| 1 | `/kohttps:/www.querypie.com/resources/discover/white-paper/18/uncovering-mcp-security` | malformed | 잘못된 scheme concat |
| 1 | `/jahttps:/www.querypie.com/resources/discover/white-paper/18/uncovering-mcp-security` | malformed | 잘못된 scheme concat |
| 1 | `/ipfs/bafkreicyqcbhpicbos7ev4mrxofwqx6hvvge7pahpta6xuspr44crai5by` | scanner-noise | IPFS probe |
| 1 | `/t/platforms/aip` | stale-path | 구형 경로 패턴 |
| 1 | `/t/platforms/aip/mcp-gateway` | stale-path | 구형 경로 패턴 |
| 1 | `/t/services/fde` | stale-path | 구형 경로 패턴 |
| 1 | `/t/platforms/acp` | stale-path | 구형 경로 패턴 |
| 1 | `/t/platforms/aip/usage-based-llm` | stale-path | 구형 경로 패턴 |
| 1 | `/demo/1` | stale-path | 구형 경로 패턴 |
| 1 | `/%E2%80%9C/features/demo/use-cases/24/aws-solutions-architect-ai-agent%E2%80%9D` | malformed | 잘못된 인코딩/인용부호 포함 |

### 307 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 2 | `/features/demo` | redirect | `https://www.querypie.com/features/demo?category=use-cases` 외부 redirect |
| 2 | `/features/documentation/white-paper/30/saas-end-or-evolution/download` | redirect | `https://www.querypie.com/...` 외부 redirect |
| 2 | `/ko/cookie-preference` | redirect | `https://www.querypie.com/ko/cookie-preference` 외부 redirect |
| 2 | `/ja/plans` | redirect | `https://www.querypie.com/ja/plans` 외부 redirect |
| 2 | `/ja/solutions/acp` | redirect | `https://www.querypie.com/ja/solutions/acp` 외부 redirect |
| 1 | `/features/documentation/white-paper/8/secure-login-token-management` | redirect | `https://querypie.ai/whitepapers/8/...` same-origin redirect |
| 1 | `/features/demo/acp-features/22/use-web-editor` | redirect | `https://www.querypie.com/...` 외부 redirect |
| 1 | `/features/documentation` | redirect | `https://www.querypie.com/features/documentation?category=whitepaper` 외부 redirect |
| 1 | `/features/demo/acp-features/14/register-servers` | redirect | `https://www.querypie.com/...` 외부 redirect |
| 1 | `/features/documentation/white-paper/27/llm-evaluation-agentic-rag-part2` | redirect | `https://querypie.ai/whitepapers/27/...` same-origin redirect |
| 1 | `/solutions/acp/integrations` | redirect | `https://querypie.ai/...` same-origin redirect |
| 1 | `/ja` | redirect | `https://www.querypie.com/ja` 외부 redirect |
| 1 | `/solutions/aip/integrations` | redirect | `https://querypie.ai/...` same-origin redirect |
| 1 | `/features/documentation/glossary-items` | redirect | same-origin redirect |
| 1 | `/company/news` | redirect | same-origin redirect |
| 1 | `/ja/features/documentation/blog/22/ai-agent-security-replit-case` | redirect | `https://querypie.ai/blog/22/...` same-origin redirect |
| 1 | `/features/demo/use-cases/16/dev-insight-ai-agent` | redirect | `https://querypie.ai/use-cases/16/...` same-origin redirect |
| 1 | `/ja/features/documentation/white-paper/15/redefining-pam-for-the-mcp-era` | redirect | `https://querypie.ai/whitepapers/15/...` same-origin redirect |
| 1 | `/ko/features/demo/acp-features/7/review-audit-logs` | redirect | 외부 redirect |
| 1 | `/features/documentation/blog/28/ai-security-threat-map-2026-cxo` | redirect | same-origin redirect |
| 1 | `/ko/platform/ai/aip/mcp-gateway` | redirect | 외부 redirect |
| 1 | `/ja/cookie-preference` | redirect | 외부 redirect |
| 1 | `/ko/plans` | redirect | 외부 redirect |
| 1 | `/ja/features/demo/acp-features/6/register-kubernetes-protect` | redirect | 외부 redirect |
| 1 | `/ja/company/certifications` | redirect | 외부 redirect |
| 1 | `/ja/features/documentation` | redirect | 외부 redirect |
| 1 | `/ko/features/demo` | redirect | 외부 redirect |
| 1 | `/features/documentation/blog/29/ai-attack-tool-firewall-breach-data-protection` | redirect | same-origin redirect |
| 1 | `/ja/company/about-us` | redirect | 외부 redirect |
| 1 | `/ko/privacy-policy` | redirect | 외부 redirect |
| 1 | `/ja/solutions/aip` | redirect | 외부 redirect |
| 1 | `/ja/company/news` | redirect | 외부 redirect |
| 1 | `/features/documentation/blog/27/shadow-ai-risk-cxo-countermeasures` | redirect | same-origin redirect |
| 1 | `/ja/features/demo/acp-features/7/review-audit-logs` | redirect | 외부 redirect |
| 1 | `/ko/company/about-us` | redirect | 외부 redirect |
| 1 | `/ja/features/demo/webinars/22/air-company-querypie-mcp-webinar` | redirect | 외부 redirect |
| 1 | `/ko/solutions/acp` | redirect | 외부 redirect |
| 1 | `/ja/terms-of-service` | redirect | 외부 redirect |
| 1 | `/features/documentation/white-paper/26/llm-evaluation-agentic-rag-part1` | redirect | same-origin redirect |
| 1 | `/ko/solutions/aip` | redirect | 외부 redirect |
| 1 | `/ja/features/demo` | redirect | 외부 redirect |
| 1 | `/ko/features/demo/acp-features/5/grant-roles-users` | redirect | 외부 redirect |
| 1 | `/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` | redirect | same-origin redirect |
| 1 | `/ja/platform/ai/aip/usage-based-llm` | redirect | 외부 redirect |
| 1 | `/ja/search` | redirect | 외부 redirect |

### 308 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 2 | `/demo/use-cases` | redirect | trailing-slash canonicalization |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

## 운영적 해석

1. `5xx` 이슈는 runtime log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.

2. `404`는 대부분 scanner/bot noise이며, 현재 사이트 구조상 새로운 반복적 콘텐츠 404는 없습니다.
   - `/.well-known/traffic-advice`, `/actuator/env`, `/api/config`, `/api/env`, `/secrets.json`, `/xmlrpc.php`, `/cgi-bin/*`, `/mt/*`, `/feed`, `/apple-touch-icon*.png` 등은 scanner noise로 분류합니다.
   - `/posts/event/1`, `/posts/event/6`, `/events/6/kansai-ai-meetup-vol-3`, `/api/og/ja/company/news`, `/t/platforms/*`, `/demo/1` 등은 stale-path로 분류합니다.
   - `/events/20/...long-encoded...`는 malformed 외부/직접 접근으로 분류합니다.
   - scheme concat (`/jahttps:/...`, `/kohttps:/...`) 및 인용부호 포함 경로는 malformed로 분류합니다.

3. `307`은 legacy `/features/documentation/*`, `/features/demo/*`, locale-prefixed 경로, introduction-deck alias, whitepaper canonicalization redirect가 대부분입니다.
   - 일부는 `querypie.ai` same-origin redirect, 일부는 `www.querypie.com` 외부 redirect입니다.
   - 이는 기존에 운영 중인 redirect 정책의 정상 동작으로 보입니다.

4. `308`은 `/demo/use-cases` trailing-slash redirect `2`건이며, 정상 canonicalization입니다.

## 권장 다음 조치

1. 현재 접근 가능한 runtime logs 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
2. scanner/probe path는 redirect-review work에서 제외합니다.
3. `/posts/event/6` 또는 `/events/6/kansai-ai-meetup-vol-3` 같은 stale-path는 별도의 콘텐츠/라우팅 정책 감사에서 first-party 링크 여부를 확인합니다.
4. 2026-05-20 24:00 KST 이후 완료된 당일 전체 데이터가 필요하다면, 이 cron은 접근 가능한 24h window 안에서만 동작하므로 별도의 지속 수집 파이프라인이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
