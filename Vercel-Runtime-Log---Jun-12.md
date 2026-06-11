# Vercel Runtime Log - Jun 12

날짜: 2026-06-12
감사 수행 시각: 2026-06-12 00:01 KST
저장소 위키: `querypie/corp-web-japan`
제품 저장소 `origin/main` 스냅샷: `3ce6674` (`docs: Fix OpenSpec validation (#611)`)
제품 저장소 `origin/main` 전체 SHA: `3ce667442faff4d405ee7199c4ac547b82dda2c9`
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-12 00:00 KST ~ 2026-06-12 00:01 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-12T00:00:00+09:00`부터 `2026-06-12T00:01:45+09:00`까지
- 실제 데이터 범위: KST 당일 시작부터 감사 시각까지의 rolling daily window입니다. 현재 환경의 최근 24시간 접근 제약 안에 포함됩니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI 확인: 현재 `vercel logs --help`에서 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--level`, `--json`, `--no-branch`, `--scope` 옵션을 사용할 수 있음을 확인했습니다.

## 요약

- 이번 KST 당일 rolling window는 하루가 시작된 직후의 짧은 구간입니다. status-specific query 결과 `307`, `308`, `404`, `500`, `502`, `503`, `504` 모두 0행이었습니다.
- production 5xx Runtime Log는 확인되지 않았습니다. direct `500`/`502`/`503`/`504` status query와 `--level error` client-side 5xx 필터가 모두 `0`건입니다.
- 24시간 existence check는 정상적으로 로그를 반환했습니다(`50` unique rows, status mix: `200` 32건, `307` 17건, `404` 1건). 따라서 이번 current-day 0행 결과는 인증/쿼리 실패가 아니라 감사 시각까지의 짧은 당일 window에서 status-specific Runtime Log가 없었던 것으로 해석합니다.
- 아직 당일 누적 시간이 매우 짧으므로 이 페이지는 이후 cron run에서 같은 Jun 12 report로 계속 갱신되어야 합니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 각 query에는 Vercel CLI progress line으로 보이는 non-JSON line이 있을 수 있으므로 JSON line만 파싱했습니다.
- 24시간 existence check는 로그 접근성과 최근 status mix 확인용 sanity check이며, 아래 상태 코드별 current-day 집계에는 포함하지 않았습니다.
- Runtime Logs는 edge/static 404를 모두 포착하지 않을 수 있습니다. 아래 404 수치는 runtime-visible 404 evidence로만 해석해야 합니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 0 | 감사 시각까지 current-day window에서 확인된 runtime-visible redirect 행 없음 |
| 308 | 0 | 감사 시각까지 current-day window에서 확인된 permanent redirect 행 없음 |
| 404 | 0 | 감사 시각까지 current-day window에서 확인된 runtime-visible 404 행 없음 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 전체 0행, client-side 5xx 필터 결과 0건 |

## 주요 404 / 리다이렉트 패턴

이번 current-day window에서는 404/307/308 status-specific query가 모두 0행이어서 반복 경로 패턴을 산출하지 않았습니다.

| 반복 | 상태 | 경로 | 분류 | 비고 |
|---:|---:|---|---|---|
| - | - | - | - | 확인된 404/307/308 runtime-log 행 없음 |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 운영적 해석

1. 현재 snapshot 기준으로 5xx나 error-level runtime exception evidence는 없습니다. production runtime 장애 신호는 낮습니다.
2. 이번 run은 KST 하루 시작 직후 실행되어 current-day window가 약 1분 45초로 매우 짧습니다. 307/308/404가 0건인 것은 당일 운영 안정성의 초기 신호일 뿐, 하루 전체 추세를 대표하지 않습니다.
3. 24시간 existence check가 정상적으로 로그를 반환했으므로 Vercel 인증, project scope, production log query 자체는 동작했습니다.
4. Runtime Logs는 edge/static 404를 모두 포함하지 않을 수 있으므로, 사용자 제보형 특정 404가 있으면 별도 synthetic check와 path-specific log query로 확인해야 합니다.

## 권장 다음 조치

- 5xx 관련 즉시 조치는 필요 없어 보입니다. 다음 cron run에서 same-day page를 계속 갱신해 당일 누적 변화를 확인합니다.
- 이번 window에는 scanner/probe 404 sample도 확인되지 않았으므로 신규 redirect 또는 WAF 후보를 만들지 않습니다.
- 이후 run에서 404 또는 307 query가 raw 1000행 cap에 닿는 경우, dedupe 후 sampled evidence로만 해석하고 전체 트래픽 총량으로 보지 않습니다.
- 2026-06-12 전체 일자 보존이 필요하다면, 이 cron이 접근 가능한 24h window 안에서 계속 wiki를 갱신하거나 별도의 지속 수집 파이프라인으로 원본 로그를 아카이브해야 합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
