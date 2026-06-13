# Vercel Runtime Log - Jun 14

날짜: 2026-06-14
감사 수행 시각: 2026-06-14 03:02:30 KST
저장소 위키: `querypie/corp-web-japan`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `3ce6674` (`docs: Fix OpenSpec validation (#611)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-14 00:00:00 KST ~ 2026-06-14 03:02:30 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-14T00:00:00+09:00`부터 `2026-06-14T03:02:30+09:00`까지
- 실제 데이터 범위: 현재 KST calendar day의 00:00부터 감사 시각까지 접근 가능한 same-day rolling window입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 요약

- 24시간 existence check는 정상적으로 Runtime Log를 반환했습니다. 최근 24시간 샘플은 50 raw rows / 50 unique rows였고, query/auth/tool failure는 확인되지 않았습니다.
- 이번 same-day window(`00:00:00`~`03:02:30 KST`)에서 status-specific query 기준으로 307은 8건, 404는 1건 확인되었습니다. 308/500/502/503/504는 모두 0건입니다.
- `--level error` query는 0건이었고, client-side 5xx 필터에서도 실제 5xx 행은 0건입니다. 따라서 이번 확인 범위에서 production runtime-visible 5xx는 발견되지 않았습니다.
- 확인된 404는 `/posts/event/6` 1건이며 `referer: null`, user agent는 `meta-externalagent`입니다. 현재 증거만으로는 in-site navigation 문제라기보다 외부 crawler/unfurl 또는 stale legacy URL 접근으로 해석하는 것이 안전합니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 run의 status-specific query들은 capped evidence에 도달하지 않았고, dedupe로 제거된 중복 row도 없었습니다.
- Runtime Logs는 edge/static layer에서 처리된 모든 user-visible 404를 보장하지 않습니다. 이번 수치는 application runtime-visible log evidence입니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 8 | legacy 또는 allowlist redirect runtime rows가 확인되었습니다. 대부분 crawler user agent 또는 referer 없는 접근입니다. |
| 308 | 0 | 이번 same-day query window에서는 canonicalization redirect rows가 확인되지 않았습니다. |
| 404 | 1 | `/posts/event/6` 1건입니다. `meta-externalagent` crawler/unfurl 성격이며 referer는 없습니다. |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 결과를 client-side status filter로 확인했으며 5xx 없음 |

## 주요 404 / 리다이렉트 패턴

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 1 | `/posts/event/6` | stale/external crawler 404 | `[runtime-404]`, `referer: null`, user agent `meta-externalagent/1.1`; 현재 증거만으로 redirect 추가 후보로 보기는 이릅니다. |
| 1 | `/features/documentation/blog/9` | legacy external redirect | `https://www.querypie.com/features/documentation/blog/9`로 307; AhrefsBot 접근 |
| 1 | `/features/documentation` | legacy external redirect | `https://www.querypie.com/features/documentation?category=blog`로 307; Sogou spider 접근 |
| 1 | `/features/documentation/blog/12/internal-data-leaks` | same-origin redirect | `https://querypie.ai/blog/12/internal-data-leaks`로 307; Sogou spider 접근 |
| 1 | `/ja/features/documentation/blog/2/querypie-cracking-global-markets` | same-origin redirect | `https://querypie.ai/blog/2/querypie-cracking-global-markets`로 307; Applebot 접근 |
| 1 | `/features/documentation/blog/8` | legacy external redirect | `https://www.querypie.com/features/documentation/blog/8`로 307; AhrefsBot 접근 |
| 1 | `/ja/features/documentation/blog/22/ai-agent-security-replit-case` | same-origin redirect | `https://querypie.ai/blog/22/ai-agent-security-replit-case`로 307; Applebot 접근 |
| 1 | `/events/4/aip-mcp-hands-on-workshop` | redirect row | status 307 row는 확인되었으나 structured runtime message는 비어 있습니다. |
| 1 | `/features/demo/webinars/2/okta-paloalto-querypie-webinar` | redirect row | status 307 row는 확인되었으나 structured runtime message는 비어 있습니다. |

## 5xx / error 로그

이번 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | `-` | 확인된 5xx 없음 | `-` |

## 운영적 해석

1. 이번 확인 범위에서는 Vercel production Runtime Log 기준 5xx 이슈가 없습니다. direct `500`/`502`/`503`/`504` query와 `--level error` client-side 5xx filter가 모두 0건입니다.
2. 307 rows는 기존 `features/documentation` 계열과 일부 event/webinar 계열 legacy URL 접근에 대한 redirect evidence입니다. structured message가 있는 행은 대부분 crawler user agent와 `referer: null`을 동반합니다.
3. 404 row는 `/posts/event/6` 단일 hit이며 `meta-externalagent` user agent입니다. 반복성이 아직 낮고 referer도 없어 현재 in-site link 문제로 단정하지 않습니다.
4. 이 page는 하루 동안 3시간 간격으로 같은 날짜 report를 업데이트하는 rolling daily report입니다. 이후 run에서 당일 window가 넓어지면 404/redirect pattern과 error summary가 계속 갱신됩니다.

## 권장 다음 조치

- 현재 접근 가능한 same-day window 기준으로는 5xx 조치가 필요하지 않습니다.
- `/posts/event/6`이 이후 run에서도 반복되거나 실제 user referer가 붙는 경우에만 canonical event route 또는 redirect 정책 검토 후보로 올립니다.
- 307 legacy redirect rows는 현시점에서 정상적인 allowlist/redirect evidence로 보고, crawler성 접근과 실제 사용자 유입을 다음 run에서 계속 구분합니다.
- 완료된 full-day authoritative total이 필요하면 Runtime Logs 만료 전에 별도 archival pipeline으로 raw log evidence를 보존해야 합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
