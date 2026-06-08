# Vercel Runtime Log - Jun 8

날짜: 2026-06-08
감사 수행 시각: 2026-06-08 21:02 KST
저장소 위키: `querypie/corp-web-japan`
참고 페이지:
- [Vercel Runtime Log - Jun 7](Vercel-Runtime-Log---Jun-7)

제품 저장소 `origin/main` 스냅샷: `2455ca5` (`feat: Add Component Name Debug page markers (#597)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-08 00:00 KST ~ 2026-06-08 21:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-08T00:00:00+09:00`부터 `2026-06-08T21:02:23+09:00`까지
- 실제 데이터 범위: 현재 KST calendar day의 00:00부터 감사 시각까지이며, 전체 창이 최근 24시간 접근 가능 범위 안에 있습니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 요약

- 감사 창에서 production Runtime Log 기준 확인된 5xx는 없습니다. direct `500`/`502`/`503`/`504`와 `--level error` client-side 5xx filter가 모두 `0`입니다.
- 최근 24시간 존재 확인 query는 unique `50`행을 반환했고, status mix는 `200` 42행, `307` 4행, `404` 4행이었습니다. 이는 logs가 접근 가능하며 쿼리/인증이 정상임을 확인하기 위한 작은 표본입니다.
- 상태별 direct query에서 307은 raw JSON `1000`행이 반환되었지만 dedupe 후 unique `50`행으로 plateau되었습니다. 따라서 307 수치는 exact total이 아니라 capped/sampled evidence입니다.
- 404는 dedupe 후 `26`행이 확인되었습니다. `/xmlrpc.php`, `/wp-admin`, `/wp-login.php`, `/.well-known/traffic-advice` 같은 scanner/probe noise와 `/posts/event/*`, `/privacy`, `/about`, `/contact` 같은 stale 또는 검토 후보가 섞여 있습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 실행에서 307 query는 raw JSON `1000`행을 반환했지만 dedupe 후 unique `50`행으로 제한되었습니다. 이는 exact 307 총량이 아니라 상위/반복 샘플로 해석해야 합니다.
- 404, 308, 500, 502, 503, 504, `--level error` query는 이번 실행에서 `1000` cap에 도달하지 않았습니다.
- Runtime Logs는 edge/static layer에서 처리된 모든 사용자 가시 404를 포착하지 않을 수 있습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 unique / 1000 raw capped | legacy 또는 canonical redirect 경로가 관찰됨; plateau로 인해 exact total 아님 |
| 308 | 0 | 감사 창에서 확인된 308 없음 |
| 404 | 26 | scanner/probe noise, auth/admin probe, stale content path, generic path probe가 섞임 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` unique row도 `0`; client-side 5xx filter 결과 `0` |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 3 | `/ip` | scanner/probe-noise | IP 확인 또는 bot probe 성격의 짧은 경로 반복 |
| 2 | `/privacy` | stale-or-generic-path | `/privacy`는 현재 local public route가 아니며, 단건이 아닌 반복이므로 외부/구형 링크 가능성 |
| 2 | `/about` | generic-probe-or-stale-path | 일반 사이트 구조 탐색 또는 `/about-us` 이전/외부 링크 가능성 |
| 2 | `/xmlrpc.php` | scanner/exploit-noise | WordPress XML-RPC probe |
| 2 | `/.well-known/traffic-advice` | scanner/discovery-noise | Chrome Privacy Preserving Prefetch Proxy 계열 discovery 요청 |
| 2 | `/login` | scanner/auth-probe | 일반 CMS/auth endpoint 탐색으로 보이며 현재 앱 경로로 보이지 않음 |
| 2 | `/admin` | scanner/auth-probe | admin endpoint 탐색으로 보이며 redirect 후보 아님 |
| 1 | `/posts/event/6` | stale-path | legacy `/posts/event/*` 형태; 반복되면 canonical `/events/*` 정책과 대조 필요 |
| 1 | `/contact` | stale-or-generic-path | 현재 public CTA는 `/contact-us` 계약을 사용하므로 외부/구형 링크 가능성 |
| 1 | `/team` | generic-probe-or-stale-path | 일반 사이트 구조 탐색으로 보이며 단건 |
| 1 | `/register` | scanner/auth-probe | auth endpoint 탐색으로 보이며 redirect 후보 아님 |
| 1 | `/user/login` | scanner/auth-probe | auth endpoint 탐색으로 보이며 redirect 후보 아님 |
| 1 | `/administrator` | scanner/auth-probe | admin endpoint 탐색으로 보이며 redirect 후보 아님 |
| 1 | `/wp-admin` | scanner/exploit-noise | WordPress admin probe |
| 1 | `/wp-login.php` | scanner/exploit-noise | WordPress login probe |
| 1 | `/posts/event/3` | stale-path | legacy `/posts/event/*` 형태; crawler 또는 cached external path 가능성 |
| 1 | `/ads.txt` | scanner/discovery-noise | ads/crawler discovery 요청 |
| 1 | `/api/og/solutions/aip` | 검토 후보 | 반복되면 current HTML, metadata, 외부 preview cache 중 어디서 유입되는지 확인 필요 |

### 307 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 3 | `/company/about-us` | redirect | company/about 계열 redirect; capped sample 내 최다 반복 |
| 2 | `/solutions/aip/usage-based-llm` | redirect | QueryPie.com 또는 canonical route로 보내는 legacy solution redirect 계열 |
| 2 | `/solutions/aip/integrations` | redirect | platform/integration 계열 redirect; capped sample 내 반복 |
| 1 | `/features/documentation/blog/9/data-discovery-privacy-management` | redirect | legacy blog path에서 `/blog/9/...` same-origin redirect |
| 1 | `/features/documentation/blog/10/customer-centric-tpm-life` | redirect | legacy blog path에서 `/blog/10/...` same-origin redirect |
| 1 | `/ja/solutions/acp/integrations` | redirect | localized solution/integration 계열 external redirect |
| 1 | `/features/documentation/white-paper/17/ai-autonomous-access-control` | redirect | legacy whitepaper path에서 `/whitepapers/17/...` same-origin redirect |
| 1 | `/features/demo/acp-features/12/grant-permissions-users-2` | redirect | legacy demo 경로 external redirect |
| 1 | `/features/demo/acp-features/8/connect-servers-agent` | redirect | legacy demo 경로 external redirect |
| 1 | `/ja/features/documentation/aip-introduction-download` | redirect | localized documentation path external redirect |
| 1 | `/ko/features/documentation/white-paper/23/rag-security-querypie-builds-the-bridge` | redirect | localized whitepaper path external redirect |
| 1 | `/ja/features/demo/use-cases/7/data-analytics-agent` | redirect | legacy localized demo/use-case path redirect |
| 1 | `/features/demo/acp-features/11/use-web-terminal` | redirect | legacy demo 경로 redirect |
| 1 | `/features/documentation/white-paper/10/querypie-devsecops-pipeline` | redirect | legacy whitepaper path redirect |
| 1 | `/solutions/acp/integrations` | redirect | solution/integration 계열 redirect |

## 5xx / error 로그

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 감사 창에서 확인된 5xx Runtime Log 없음 | - |

## 운영적 해석

1. 감사 창에서 server-side 5xx Runtime Log가 확인되지 않아, 현재 production runtime error incident 신호는 없습니다.
2. 307은 주로 의도된 redirect/canonicalization evidence로 보이지만, 이번 실행에서는 Vercel CLI가 raw `1000`행을 반환하면서 unique `50`행에 plateau되었으므로 전체 redirect traffic 총량으로 해석하면 안 됩니다.
3. 404 중 `/xmlrpc.php`, `/wp-admin`, `/wp-login.php`, `/.well-known/traffic-advice`, `/ads.txt`, `/ip`는 scanner/probe 성격이 강하므로 redirect rule 후보로 보지 않는 것이 안전합니다.
4. `/login`, `/admin`, `/register`, `/user/login`, `/administrator`도 일반 auth/admin scan 성격이 강해 앱 내 broken link로 단정하지 않습니다.
5. `/posts/event/3` 및 `/posts/event/6`은 legacy route stale traffic 가능성이 있습니다. 현재 정책상 event content는 canonical `/events/:id/:slug` 형태가 기준이므로 반복 추세가 보일 때만 redirect/allowlist 정책과 대조합니다.
6. `/privacy`, `/about`, `/contact`는 generic probe일 수도 있고 stale external link일 수도 있습니다. 이번 샘플에서는 소량이므로 redirect rule을 즉시 추가하기보다는 다음 실행에서 반복성을 확인하는 편이 안전합니다.
7. `/api/og/solutions/aip`는 단건이지만 앱/metadata 관련 endpoint처럼 보이므로 다음 실행에서도 반복되면 production HTML 또는 metadata emission 여부를 별도 확인할 가치가 있습니다.

## 권장 다음 조치

- 5xx는 현재 조치 불필요: 다음 cron 실행에서도 direct 5xx와 `--level error` filter가 계속 `0`인지 확인합니다.
- 307 query가 `1000` raw cap / `50` unique plateau를 보였으므로, 307 총량이 필요한 경우 별도 archival 또는 request-log API pagination 검증이 필요합니다.
- `/privacy`, `/about`, `/contact`, `/api/og/solutions/aip`가 다음 실행에서도 반복되면 production HTML 또는 sitemap에서 해당 endpoint가 현재도 노출되는지 별도 확인합니다.
- scanner/probe noise(`/xmlrpc.php`, `/wp-admin`, `/wp-login.php`, `/.well-known/traffic-advice`, `/ads.txt`, `/ip`, generic auth/admin paths)는 redirect로 처리하지 말고, 운영 모니터링에서 noise bucket으로 분류합니다.
- Vercel Runtime Log는 모든 edge/static 404를 포괄하지 않으므로, 사용자 제보형 404는 별도의 synthetic `curl -I`와 path-specific log query로 확인합니다.

---
*Report generated by Hermes Agent.*
