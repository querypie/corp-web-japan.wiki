# Vercel Runtime Log - Jun 14

날짜: 2026-06-14
감사 수행 시각: 2026-06-14 00:01:40 KST
저장소 위키: `querypie/corp-web-japan`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `3ce6674` (`docs: Fix OpenSpec validation (#611)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-14 00:00:00 KST ~ 2026-06-14 00:01:40 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-14T00:00:00+09:00`부터 `2026-06-14T00:01:40+09:00`까지
- 실제 데이터 범위: 현재 KST calendar day가 시작된 직후 실행된 same-day rolling window입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 요약

- 24시간 existence check는 정상적으로 Runtime Log를 반환했습니다. 최근 24시간 샘플 50 unique rows의 status mix는 `200` 45건, `307` 5건입니다.
- 이번 same-day window(`00:00:00`~`00:01:40 KST`)에서는 status-specific query 기준으로 307/308/404/500/502/503/504 행이 모두 `0`건입니다.
- `--level error` query에서도 실제 5xx로 필터링되는 행은 `0`건입니다. 따라서 이번 확인 범위에서 production runtime-visible 5xx는 발견되지 않았습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 cron run은 KST 일자 시작 직후 실행되어 actual same-day query window가 약 1분 40초로 매우 짧습니다. 따라서 당일 전체 결과가 아니라 같은 날짜 wiki page의 첫 rolling snapshot입니다.
- Runtime Logs는 edge/static layer에서 처리된 모든 user-visible 404를 보장하지 않습니다. 이번 수치는 application runtime-visible log evidence입니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 0 | 이번 same-day query window에서는 redirect runtime rows가 확인되지 않았습니다. |
| 308 | 0 | 이번 same-day query window에서는 canonicalization redirect rows가 확인되지 않았습니다. |
| 404 | 0 | 이번 same-day query window에서는 runtime-visible 404 rows가 확인되지 않았습니다. |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 결과를 client-side status filter로 확인했으며 5xx 없음 |

## 주요 404 / 리다이렉트 패턴

이번 actual window에서 404/307/308 status-specific query가 모두 0건이므로 반복 path pattern은 확인되지 않았습니다.

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 0 | `-` | 없음 | 이번 window에서 확인된 404/redirect sample 없음 |

## 5xx / error 로그

이번 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | `-` | 확인된 5xx 없음 | `-` |

## 운영적 해석

1. 이번 확인 범위에서는 Vercel production Runtime Log 기준 5xx 이슈가 없습니다. direct `500`/`502`/`503`/`504` query와 `--level error` client-side 5xx filter가 모두 0건입니다.
2. same-day window가 매우 짧아 404/307/308 패턴을 판단할 샘플이 아직 없습니다. 24시간 existence check는 로그 접근과 CLI query 자체가 정상임을 확인하기 위한 보조 증거로만 사용했습니다.
3. 이 page는 하루 동안 3시간 간격으로 같은 날짜 report를 업데이트하는 rolling daily report입니다. 이후 run에서 당일 window가 넓어지면 404/redirect pattern과 error summary가 더 의미 있게 갱신됩니다.

## 권장 다음 조치

- 현재 접근 가능한 same-day window 기준으로는 5xx 조치가 필요하지 않습니다.
- 다음 scheduled run에서 같은 `Vercel Runtime Log - Jun 14` page를 업데이트해 당일 누적 runtime-visible pattern을 확장합니다.
- 완료된 full-day authoritative total이 필요하면 Runtime Logs 만료 전에 별도 archival pipeline으로 raw log evidence를 보존해야 합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
