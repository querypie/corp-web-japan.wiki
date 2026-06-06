# Vercel Runtime Log - Jun 7

날짜: 2026-06-07
감사 수행 시각: 2026-06-07 00:02 KST
저장소 위키: `querypie/corp-web-japan`
참고 페이지:
- [Vercel Runtime Log - Jun 5](Vercel-Runtime-Log---Jun-5)
- [Vercel Runtime Log - Jun 6](Vercel-Runtime-Log---Jun-6)
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `2455ca5` (`feat: Add Component Name Debug page markers (#597)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-07 00:00 KST ~ 2026-06-07 00:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-07T00:00:00+09:00`부터 `2026-06-07T00:02:55+09:00`까지
- 실제 데이터 범위: 당일 시작 직후 감사 시각(`00:02 KST`)까지의 매우 이른 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 요약

- 접근 가능한 `production` Runtime Log window에서 5xx가 확인되지 않았습니다. direct `500`/`502`/`503`/`504` query와 `--level error` client-side 5xx 필터 모두 `0`건입니다.
- 현재 KST 당일 window가 2분 55초로 매우 짧아, status-specific query의 확인 행은 모두 `0`건입니다. 이는 당일 전체 상태를 대표하지 않습니다.
- 로그 접근성 확인용 broad existence check(`--since 24h --limit 50`)는 정상적으로 50 unique rows를 반환했으며 status mix는 `200`: 40, `307`: 8, `404`: 2였습니다. 이 check는 최근 24시간 존재 확인용이며 Jun 7 당일 집계에 포함하지 않았습니다.
- 이번 run에서는 반복적 runtime exception이나 5xx deployment failure 신호가 없습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 run의 status-specific query는 모두 정상 종료했고 duplicate row나 cap 도달은 관찰되지 않았습니다.
- broad existence check는 로그 접근 가능 여부와 최근 상태 mix 확인용으로만 사용했습니다. 해당 50 rows는 `2026-06-07 00:00 KST` 이전 행을 포함할 수 있으므로 아래 당일 상태 코드별 요약에는 합산하지 않았습니다.
- 이 run에서는 로그 수집 후 manual live recheck를 실행하지 않았습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 0 | 당일 시작 직후 window에서 확인된 redirect 행 없음 |
| 308 | 0 | 당일 시작 직후 window에서 확인된 canonicalization 행 없음 |
| 404 | 0 | 당일 시작 직후 window에서 확인된 Runtime Log 404 행 없음 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` query도 0 rows |

## 주요 404 / 리다이렉트 패턴

이번 KST 당일 window에서는 status-specific `404`, `307`, `308` query 결과가 모두 `0`건이어서 상위 path pattern을 만들 수 없습니다.

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| - | - | - | 확인된 404/307/308 runtime-log 행 없음 |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 Runtime Log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.
2. 이번 감사는 KST 당일 시작 직후 수행되어 관찰 window가 매우 짧습니다. 이후 3시간 간격 run에서 같은 Jun 7 페이지를 갱신해야 당일 evidence가 누적됩니다.
3. broad 24h existence check에서 Runtime Log 접근성은 정상으로 확인되었습니다. 따라서 status-specific `0`건은 인증/도구 실패가 아니라, 선택한 Jun 7 당일 window에서 해당 status row가 없었다는 의미로 해석합니다.
4. Runtime Logs는 edge/static 404 전체를 보장하지 않으므로, “Runtime Log 404가 없다”가 사용자-visible 404 전체 부재를 의미하지는 않습니다.

## 권장 다음 조치

- 현재 접근 가능한 Runtime Log 기준으로 `5xx` clean 상태를 유지합니다.
- 이후 scheduled run에서 같은 `Vercel Runtime Log - Jun 7` 페이지를 갱신하여 당일 307/308/404 sampled evidence를 누적합니다.
- scanner/probe path가 이후 run에서 나타나면 redirect-review 후보가 아니라 WAF/monitoring noise bucket으로 우선 분류합니다.
- Jun 7 완료일 전체 데이터가 필요하면 Vercel Runtime Log의 최근 24h 제약 때문에 당일 중 cron 누적 또는 별도 archival pipeline이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
