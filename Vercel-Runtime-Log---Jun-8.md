# Vercel Runtime Log - Jun 8

날짜: 2026-06-08
감사 수행 시각: 2026-06-08 15:03 KST
저장소 위키: `querypie/corp-web-japan`
참고 페이지:
- [Vercel Runtime Log - Jun 7](Vercel-Runtime-Log---Jun-7)

제품 저장소 `origin/main` 스냅샷: `2455ca5` (`feat: Add Component Name Debug page markers (#597)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-08 00:00 KST ~ 2026-06-08 15:03 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-08T00:00:00+09:00`부터 `2026-06-08T15:03:02+09:00`까지
- 실제 데이터 범위: 현재 KST calendar day의 00:00부터 감사 시각까지이며, 전체 창이 최근 24시간 접근 가능 범위 안에 있습니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 요약

- 감사 창에서 production Runtime Log 기준 확인된 5xx는 없습니다. direct `500`/`502`/`503`/`504`와 `--level error` client-side 5xx filter가 모두 `0`입니다.
- 최근 24시간 존재 확인 query는 unique `50`행을 반환했고, status mix는 `200` 49행, `307` 1행이었습니다. 이는 logs가 접근 가능하며 쿼리/인증이 정상임을 확인하기 위한 작은 표본입니다.
- 상태별 direct query에서 307은 raw JSON `1000`행이 반환되었지만 dedupe 후 unique `50`행으로 plateau되었습니다. 따라서 307 수치는 exact total이 아니라 capped/sampled evidence입니다.
- 404는 dedupe 후 `8`행이 확인되었습니다. `/ip`, `/.well-known/traffic-advice`, `/ads.txt`, `/xmlrpc.php` 같은 probe/noise와 `/posts/event/3`, `/api/og/solutions/aip` 같은 stale 또는 검토 후보가 섞여 있습니다.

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
| 404 | 8 | `/ip` 3건과 단건 stale/probe 경로가 섞임 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` unique row도 `0`; client-side 5xx filter 결과 `0` |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 3 | `/ip` | scanner/probe-noise | 동일 시각 반복 요청; 앱 경로로 보이지 않음 |
| 1 | `/.well-known/traffic-advice` | scanner/probe-noise | Chrome Privacy Preserving Prefetch Proxy 계열 discovery 요청 |
| 1 | `/posts/event/3` | stale-path | `meta-externalagent` 직접 fetch; legacy `/posts/event/*` 형태 |
| 1 | `/ads.txt` | scanner/probe-noise | crawler 직접 fetch |
| 1 | `/xmlrpc.php` | scanner-noise | WordPress exploit probe |
| 1 | `/api/og/solutions/aip` | 검토 후보 | referer가 `https://www.querypie.ai/solutions/aip`; 구형 OG endpoint 또는 외부 캐시 가능성 |

### 307 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 2 | `/solutions/aip/usage-based-llm` | redirect | `https://www.querypie.com/solutions/aip/usage-based-llm` external redirect; capped sample 내 반복 |
| 2 | `/solutions/aip/integrations` | redirect | platform/integration 계열 redirect; capped sample 내 반복 |
| 2 | `/whitepapers/24` | redirect | whitepaper ID-only canonicalization으로 해석 |
| 2 | `/ja` | redirect | locale/root 계열 redirect |
| 2 | `/whitepapers/17` | redirect | whitepaper ID-only canonicalization으로 해석 |
| 2 | `/whitepapers/3` | redirect | whitepaper ID-only canonicalization으로 해석 |
| 2 | `/features/demo/acp-features/10/use-web-terminal` | redirect | legacy demo 경로 redirect; Amazonbot 샘플 포함 |
| 1 | `/events/4/aip-mcp-hands-on-workshop` | redirect | event detail canonicalization 또는 redirect |
| 1 | `/features/documentation/white-paper/13/seamless-ssh-connection` | redirect | local `/whitepapers/13/...` same-origin redirect |
| 1 | `/features/documentation` | redirect | `https://www.querypie.com/features/documentation?category=introduction-deck` external redirect |

## 5xx / error 로그

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 감사 창에서 확인된 5xx Runtime Log 없음 | - |

## 운영적 해석

1. 감사 창에서 server-side 5xx Runtime Log가 확인되지 않아, 현재 production runtime error incident 신호는 없습니다.
2. 307은 주로 의도된 redirect/canonicalization evidence로 보이지만, 이번 실행에서는 Vercel CLI가 raw `1000`행을 반환하면서 unique `50`행에 plateau되었으므로 전체 redirect traffic 총량으로 해석하면 안 됩니다.
3. 307과 404의 대표 행은 동일 deployment `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`에서 관찰되었습니다.
4. 404 중 `/xmlrpc.php`, `/.well-known/traffic-advice`, `/ads.txt`, `/ip`는 scanner/probe 성격이 강하므로 redirect rule 후보로 보지 않는 것이 안전합니다.
5. `/api/og/solutions/aip`는 referer가 `www.querypie.ai`의 solution page로 남아 있어, 반복되면 현재 HTML 또는 캐시된 외부 preview/OG 링크 관점에서 별도 확인할 가치가 있습니다.
6. `/posts/event/3`는 meta crawler의 직접 fetch이며 legacy route stale traffic 가능성이 큽니다.

## 권장 다음 조치

- 5xx는 현재 조치 불필요: 다음 cron 실행에서도 direct 5xx와 `--level error` filter가 계속 `0`인지 확인합니다.
- 307 query가 `1000` raw cap / `50` unique plateau를 보였으므로, 307 총량이 필요한 경우 별도 archival 또는 request-log API pagination 검증이 필요합니다.
- `/api/og/solutions/aip`가 다음 실행에서도 반복되면 production HTML 또는 sitemap에서 해당 endpoint가 현재도 노출되는지 별도 확인합니다.
- scanner/probe noise(`/xmlrpc.php`, `/.well-known/traffic-advice`, `/ads.txt`, `/ip`)는 redirect로 처리하지 말고, 운영 모니터링에서 noise bucket으로 분류합니다.
- Vercel Runtime Log는 모든 edge/static 404를 포괄하지 않으므로, 사용자 제보형 404는 별도의 synthetic `curl -I`와 path-specific log query로 확인합니다.

---
*Report generated by Hermes Agent.*
