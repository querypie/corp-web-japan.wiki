# Vercel Runtime Log - Jun 9

날짜: 2026-06-09
감사 수행 시각: 2026-06-09 00:02 KST
저장소 위키: `querypie/corp-web-japan`
제품 저장소 `origin/main` 스냅샷: `2455ca5` (`feat: Add Component Name Debug page markers (#597)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-09 00:00 KST ~ 2026-06-09 00:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-09 00:00:00+09:00`부터 `2026-06-09 00:02:02+09:00`까지
- 실제 데이터 범위: 당일 시작 직후 실행된 감사이므로 `2026-06-09 00:02:02 KST`까지의 매우 이른 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 요약

- 현재 KST 당일 window에서 status-specific query 기준 production `5xx`가 확인되지 않았습니다.
- 현재 KST 당일 window에서 `307`, `308`, `404`도 확인되지 않았습니다.
- `--level error` query도 `0`행이었고, client-side 5xx 필터 결과 역시 `0`건입니다.
- 24시간 existence check는 정상적으로 로그를 반환했습니다(`50` unique rows: `200` 46건, `404` 2건, `307` 2건). 따라서 이번 `0`건 결과는 인증/쿼리 실패가 아니라, 감사 시각까지의 current-day status-specific window에서 확인된 이상 로그가 없다는 의미입니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 실행은 KST 자정 직후에 수행되어 실제 current-day 확인 범위가 약 2분입니다. 이후 cron 실행에서 같은 wiki 페이지를 갱신해야 합니다.
- 24시간 existence check는 로그 접근성과 최근 status mix 확인용 sanity check이며, 아래 상태 코드별 current-day 집계에는 포함하지 않았습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 0 | current-day window에서 확인된 runtime redirect 행 없음 |
| 308 | 0 | current-day window에서 확인된 permanent redirect 행 없음 |
| 404 | 0 | current-day window에서 확인된 runtime 404 행 없음 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 자체도 0행이며 5xx 필터 결과도 0 |

## 주요 404 / 리다이렉트 패턴

현재 KST 당일 확인 범위에서 404/307/308 status-specific query가 모두 `0`행이므로, 반복 경로나 redirect-review 후보가 없습니다.

24시간 existence check의 sampled top-set에는 이전 KST 날짜를 포함해 `404` 2건과 `307` 2건이 섞여 있었지만, 이 리포트의 current-day 상태 코드별 집계에는 포함하지 않았습니다.

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 runtime log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.
2. 현재 리포트는 자정 직후의 rolling daily snapshot이므로, 당일 전체 안정성을 판단하기에는 아직 window가 짧습니다.
3. 24시간 existence check가 정상 로그를 반환했으므로 Vercel CLI historical query와 production log 접근은 동작 중입니다.
4. Runtime Logs는 edge/static 404를 모두 포착하지 않을 수 있습니다. 이번 `404 = 0`은 runtime-visible 404가 없었다는 의미로 해석해야 합니다.

## 권장 다음 조치

- 다음 3시간 cron 실행에서 같은 `Jun 9` 페이지를 갱신해 current-day window를 누적 확인합니다.
- 현재 확인 범위에서는 별도 incident 대응이나 redirect-review 후보가 없습니다.
- completed full-day 수치가 필요하면 Vercel의 최근 24시간 접근 제약 때문에 별도 archival pipeline으로 사전 수집해야 합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
