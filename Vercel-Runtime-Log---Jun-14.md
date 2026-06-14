# Vercel Runtime Log - Jun 14

날짜: 2026-06-14
감사 수행 시각: 2026-06-14 09:04:09 KST
저장소 위키: `querypie/corp-web-japan`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `3ce6674` (`docs: Fix OpenSpec validation (#611)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-14 00:00:00 KST ~ 2026-06-14 09:04:09 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-14T00:00:00+09:00`부터 `2026-06-14T09:04:09+09:00`까지
- 실제 데이터 범위: 현재 KST calendar day의 00:00부터 감사 시각까지 접근 가능한 same-day rolling window입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 요약

- Runtime Log existence check는 정상적으로 데이터를 반환했습니다. 같은 window의 broad sample은 50 raw rows / 50 unique rows였고, status mix는 200 47건, 307 3건이었습니다.
- 이번 same-day window(`00:00:00`~`09:04:09 KST`)에서 status-specific query 기준으로 307은 50 unique rows, 404는 4 unique rows 확인되었습니다. 308/500/502/503/504는 모두 0건입니다.
- 307 query는 1000 raw rows에 도달했지만 dedupe 후 50 unique rows로 plateau가 관찰되었습니다. 따라서 307 수치는 전체 트래픽 총량이 아니라 capped/sampled runtime-log evidence입니다.
- `--level error` query는 0건이었고, client-side 5xx 필터에서도 실제 5xx 행은 0건입니다. 따라서 이번 확인 범위에서 production runtime-visible 5xx는 발견되지 않았습니다.
- 404 4건 중 1건은 `/.well-known/security.txt` scanner/discovery noise입니다. 나머지는 `/posts/event/6`, `/jahttps%3A/www.querypie.com/resources/discover/white-paper/17`, `/cyberark.com`처럼 외부 crawler, malformed URL, stale URL 성격으로 보이며 반복적인 app runtime failure 증거는 없습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 run에서 307 status-specific query는 `--limit 1000`에 도달했고, dedupe 후 50 unique rows만 남았습니다. broad sample과 404/5xx query는 cap에 도달하지 않았습니다.
- Runtime Logs는 edge/static layer에서 처리된 모든 user-visible 404를 보장하지 않습니다. 이번 수치는 application runtime-visible log evidence입니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 unique rows, raw query capped at 1000 | legacy/allowlist redirect runtime rows입니다. `features/documentation`, `features/demo`, `solutions/aip/integrations`, `/api/og/ja` 등이 보이며 crawler user agent와 `referer: null`이 많습니다. |
| 308 | 0 | 이번 same-day query window에서는 canonicalization redirect rows가 확인되지 않았습니다. |
| 404 | 4 | scanner/discovery 1건과 stale/external/malformed URL 성격 3건입니다. 반복적인 app path failure는 확인되지 않았습니다. |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 결과 자체가 0건이며, client-side 5xx filter에서도 5xx 없음 |

## 주요 404 / 리다이렉트 패턴

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 4 | `/features/documentation/white-paper/27/llm-evaluation-agentic-rag-part2` | same-origin redirect | `https://querypie.ai/whitepapers/27/llm-evaluation-agentic-rag-part2`로 307; Bytespider 등 crawler성 접근이 포함됩니다. |
| 3 | `/api/og/ja` | external redirect | `https://www.querypie.com/api/og/ja`로 307; `runtime-missing-redirect` row이며 `referer: null`, Bytespider 접근이 보입니다. |
| 3 | `/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` | same-origin redirect | `https://querypie.ai/whitepapers/28/ai-agent-guardrails-governance-2026`로 307; crawler성 접근이 보입니다. |
| 2 | `/company/news` | redirect row | status 307 row는 확인되었으나 structured runtime message는 비어 있습니다. |
| 2 | `/solutions/aip/integrations` | same-origin redirect | `https://querypie.ai/platforms/aip/integrations?category=8`로 307; Sogou spider 접근이 확인됩니다. |
| 2 | `/features/demo` | redirect row | legacy demo 계열 redirect evidence입니다. |
| 1 | `/cyberark.com` | external crawler 404 | `[runtime-404]`, `referer: null`, user agent `SemrushBot`; 현재 증거만으로 redirect 추가 후보로 보기는 이릅니다. |
| 1 | `/jahttps%3A/www.querypie.com/resources/discover/white-paper/17` | malformed URL 404 | URL 문자열이 path에 붙은 형태입니다. `referer`도 동일한 malformed path라 current in-site emission 문제로 단정하지 않습니다. |
| 1 | `/.well-known/security.txt` | scanner/discovery noise | security.txt discovery 요청입니다. redirect 후보가 아니라 noise로 분류합니다. |
| 1 | `/posts/event/6` | stale/external crawler 404 | `[runtime-404]`, `referer: null`, user agent `meta-externalagent/1.1`; legacy unfurl 또는 stale URL 접근으로 해석하는 것이 안전합니다. |

## 5xx / error 로그

이번 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | `-` | 확인된 5xx 없음 | `-` |

## 운영적 해석

1. 이번 확인 범위에서는 Vercel production Runtime Log 기준 5xx 이슈가 없습니다. direct `500`/`502`/`503`/`504` query와 `--level error` client-side 5xx filter가 모두 0건입니다.
2. 307 rows는 기존 legacy URL allowlist와 canonical redirect evidence로 보입니다. 다만 307 query가 raw 1000 rows cap에 도달하고 50 unique rows로 plateau되어, 현재 수치는 전체 redirect volume이 아니라 sampled top-set입니다.
3. 404 rows는 총 4건으로 낮은 편입니다. `/.well-known/security.txt`는 scanner/discovery noise이고, `/cyberark.com`과 `/posts/event/6`은 referer 없는 bot/unfurl 접근입니다. `/jahttps%3A/...`는 malformed URL 패턴입니다.
4. 현재 증거만으로 신규 redirect rule이나 app fix가 필요한 반복 장애는 보이지 않습니다. 동일 path가 이후 run에서 반복되거나 실제 user referer가 붙는 경우에만 별도 route/redirect 검토 대상으로 올리는 것이 적절합니다.
5. 이 page는 하루 동안 3시간 간격으로 같은 날짜 report를 업데이트하는 rolling daily report입니다. 이후 run에서 당일 window가 넓어지면 404/redirect pattern과 error summary가 계속 갱신됩니다.

## 권장 다음 조치

- 현재 접근 가능한 same-day window 기준으로는 5xx 조치가 필요하지 않습니다.
- `/posts/event/6` 또는 malformed `/jahttps%3A/...` path가 이후 run에서도 반복되거나 실제 사용자 referer가 붙는 경우에만 canonical route 또는 redirect 정책 검토 후보로 올립니다.
- `/.well-known/security.txt` 같은 discovery/scanner path는 redirect로 처리하지 말고 monitoring/reporting에서 noise로 분류합니다.
- 307 legacy redirect rows는 현시점에서 정상적인 allowlist/redirect evidence로 보고, crawler성 접근과 실제 사용자 유입을 다음 run에서 계속 구분합니다.
- 완료된 full-day authoritative total이 필요하면 Runtime Logs 만료 전에 별도 archival pipeline으로 raw log evidence를 보존해야 합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
