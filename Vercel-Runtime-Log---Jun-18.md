# Vercel Runtime Log - Jun 18

날짜: 2026-06-18
감사 수행 시각: 2026-06-18 00:03:43 KST
저장소 위키: `querypie/corp-web-japan`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `3ccb947` (`Port minute-based spotlight positioning (#650)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-18 00:00:00 KST ~ 2026-06-18 00:03:43 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-18T00:00:00+09:00`부터 `2026-06-18T00:03:43+09:00`까지
- 실제 데이터 범위: 현재 KST calendar day의 00:00부터 감사 시각까지 접근 가능한 same-day rolling window입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 요약

- Vercel CLI는 project-scoped historical query 옵션(`--project`, `--environment`, `--since`, `--until`, `--status-code`, `--json`, `--no-branch`)을 지원하는 것으로 확인했습니다.
- Runtime Log existence check는 정상적으로 데이터를 반환했습니다. 최근 24h broad sample은 50 raw rows / 50 unique rows였고, status mix는 200 41건, 307 4건, 308 1건, 404 4건이었습니다.
- 이번 same-day window(`00:00:00`~`00:03:43 KST`)의 status-specific query 기준으로 307, 308, 404, 500, 502, 503, 504는 모두 0 unique rows였습니다.
- `--level error` query도 0 unique rows였고, client-side status filter 기준 5xx는 0건입니다.
- 감사 시각이 KST 자정 직후라 same-day window가 매우 짧습니다. 이 리포트는 이후 3시간 간격 run에서 같은 날짜 page가 확장 업데이트되는 rolling daily report입니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 run의 status-specific query들은 cap에 도달하지 않았고, 각 query는 non-JSON progress line을 제외한 JSON row 0건을 반환했습니다.
- Runtime Logs는 edge/static layer에서 처리된 모든 user-visible 404를 보장하지 않습니다. 이번 수치는 application runtime-visible log evidence입니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 0 | 이번 same-day query window에서는 확인되지 않았습니다. |
| 308 | 0 | 이번 same-day query window에서는 확인되지 않았습니다. |
| 404 | 0 | 이번 same-day query window에서는 runtime-visible 404가 확인되지 않았습니다. 최근 24h existence sample에는 전일 late-window 404가 포함되어 있어 query/auth failure는 아닙니다. |
| 500 | 0 | direct status query에서 확인되지 않았습니다. |
| 502 | 0 | direct status query에서 확인되지 않았습니다. |
| 503 | 0 | direct status query에서 확인되지 않았습니다. |
| 504 | 0 | direct status query에서 확인되지 않았습니다. |
| `--level error` 중 5xx | 0 | `--level error` raw result도 0 unique rows였고, client-side 5xx filter 결과도 0건입니다. |

## 주요 404 / 리다이렉트 패턴

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 0 | `-` | 해당 없음 | 이번 same-day window에서는 404/307/308 status-specific rows가 확인되지 않았습니다. |

참고로 최근 24h broad existence sample에는 `/ip` 404 3건, `/japr%40querypie.com` 404 1건, `/demo/use-cases` 308 1건, legacy Korean whitepaper path 307 1건 등이 포함되어 있었습니다. 이는 log 접근성과 parser 동작을 확인하기 위한 broad sample이며, Jun 18 same-day status-specific 집계에는 포함하지 않았습니다.

## 5xx / error 로그

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | `-` | 이번 same-day window에서는 5xx 또는 `--level error` 5xx가 확인되지 않았습니다. | `-` |

## 운영적 해석

1. 이번 확인 범위에서는 production runtime-visible 5xx가 확인되지 않았습니다. direct 500/502/503/504 query와 `--level error` client-side 5xx filter가 모두 0건입니다.
2. status-specific 404/307/308도 0건입니다. 다만 감사가 자정 직후에 수행되어 same-day window가 약 3분 43초뿐이므로, 오늘 전체 경향을 판단하기에는 아직 이릅니다.
3. 최근 24h existence check는 50 unique rows를 정상 반환했기 때문에, 이번 0건 결과는 Vercel auth/query failure가 아니라 선택한 Jun 18 same-day window에 해당 status rows가 아직 없었던 evidence로 해석합니다.
4. 전일 late-window broad sample에 보이는 `/ip`, `/japr%40querypie.com` 등은 bot/scanner 또는 crawler성 접근 가능성이 높아 보이며, 이번 Jun 18 page의 action candidate로 올리지는 않습니다.
5. 이 page는 하루 동안 3시간 간격으로 같은 날짜 report를 업데이트하는 rolling daily report입니다. 이후 run에서 당일 window가 넓어지면 404/redirect pattern과 error summary가 계속 갱신됩니다.

## 권장 다음 조치

- 다음 scheduled run에서 Jun 18 same-day window가 넓어진 뒤 404/307/308/5xx가 새로 나타나는지 확인합니다.
- 5xx가 발견되면 direct status query 결과와 `--level error` client-side 5xx filter를 함께 비교하고, 메시지 signature와 deploymentId를 별도 표에 기록합니다.
- scanner/probe 성격의 path는 redirect 후보로 다루지 말고 monitoring/reporting에서 noise로 분류합니다.
- 완료된 full-day authoritative total이 필요하면 Runtime Logs 만료 전에 별도 archival pipeline으로 raw log evidence를 보존해야 합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
