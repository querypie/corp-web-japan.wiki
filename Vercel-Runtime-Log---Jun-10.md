# Vercel Runtime Log - Jun 10

날짜: 2026-06-10
감사 수행 시각: 2026-06-10 00:02 KST
저장소 위키: `querypie/corp-web-japan`
제품 저장소 `origin/main` 스냅샷: `2084d32` (`docs: Add deployed-origin metadata OpenSpec (#603)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-10 00:00 KST ~ 2026-06-10 00:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-10T00:00:00+09:00`부터 `2026-06-10T00:02:12+09:00`까지
- 실제 데이터 범위: KST 당일 시작부터 감사 시각까지의 rolling daily window입니다. 현재 환경의 최근 24시간 접근 제약 안에 포함됩니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI 확인: 현재 `vercel logs --help`에서 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--level`, `--json`, `--no-branch`, `--scope` 옵션을 사용할 수 있음을 확인했습니다.

## 요약

- 현재 KST 당일 window에서 Runtime Log JSON 행은 아직 확인되지 않았습니다.
- status-specific query 기준 production `5xx`가 확인되지 않았습니다.
- `--level error` query는 `0`행이었고, client-side 5xx 필터 결과도 `0`건입니다.
- 24시간 existence check는 정상적으로 로그를 반환했습니다(`50` unique rows, status mix: `200` 50건). 따라서 이번 결과는 인증/쿼리 실패가 아니라 감사 시각 직후의 매우 짧은 current-day window에 Runtime Log 행이 없었던 것으로 해석합니다.
- 이번 보고서는 00:02 KST 기준 첫 rolling daily snapshot이므로 completed full-day metrics가 아닙니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 실행의 current-day window는 `2026-06-10 00:00`부터 `00:02`까지 약 2분입니다. 아직 로그 행이 없으므로 404/307/308 패턴 분석은 다음 cron 실행에서 갱신될 가능성이 큽니다.
- 각 query에는 Vercel CLI progress line으로 보이는 non-JSON line이 있을 수 있으므로 JSON line만 파싱했습니다.
- 24시간 existence check는 로그 접근성과 최근 status mix 확인용 sanity check이며, 아래 상태 코드별 current-day 집계에는 포함하지 않았습니다.
- Runtime Logs는 edge/static 404를 모두 포착하지 않을 수 있습니다. 아래 404 수치는 runtime-visible 404 evidence로만 해석해야 합니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 0 | current-day window에서 runtime redirect 행이 아직 확인되지 않음 |
| 308 | 0 | current-day window에서 permanent redirect 행이 아직 확인되지 않음 |
| 404 | 0 | current-day window에서 runtime-visible 404 행이 아직 확인되지 않음 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 전체 `0`행, 5xx 필터 결과 `0`건 |

## 주요 404 / 리다이렉트 패턴

| 반복 | 상태 | 경로 | 분류 | 비고 |
|---:|---:|---|---|---|
| - | - | - | - | current-day window에서 분석할 Runtime Log 행이 아직 없습니다. |

## 대표 404 / 307 / 308 샘플

| 상태 | 시각(KST) | 경로 | 메시지 요약 | deploymentId |
|---:|---|---|---|---|
| - | - | - | current-day window에서 확인된 샘플 없음 | - |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 Runtime Log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.
2. current-day window가 매우 짧아 404/307/308 패턴은 아직 관찰되지 않았습니다. 다음 3시간 cron 실행에서 같은 `Jun 10` 페이지가 갱신되면 더 의미 있는 패턴이 나올 수 있습니다.
3. 24시간 existence check가 정상적으로 최근 production 로그를 반환했으므로, 현재 결과는 인증 또는 Vercel CLI failure가 아니라 해당 시간대의 current-day Runtime Log 부재로 봅니다.
4. 이번 report는 KST 당일 00:02까지의 rolling snapshot입니다. completed full-day metrics로 해석하지 않습니다.

## 권장 다음 조치

- 다음 3시간 cron 실행에서 같은 `Jun 10` 페이지를 갱신해 current-day window를 계속 누적 확인합니다.
- 현재 확인 범위에서는 production 5xx incident 대응이 필요하지 않습니다.
- 404/307/308 패턴은 아직 행이 없으므로 redirect-review 또는 WAF 조치 후보를 만들지 않습니다.
- completed full-day 수치가 필요하면 Vercel의 최근 24시간 접근 제약 때문에 별도 archival pipeline으로 사전 수집해야 합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
