# Vercel Runtime Log - May 31

날짜: 2026-05-31
감사 수행 시각: 2026-05-31 00:02 KST
저장소 위키: `querypie/corp-web-japan`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `845a2dd` (`Lingo 링크의 QueryPie.ai 정책을 문서화하고 반영 (#588)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-05-31 00:00 KST ~ 2026-05-31 00:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-31T00:00:00+09:00`부터 `2026-05-31T00:02:02+09:00`까지
- 실제 데이터 범위: 현재 KST calendar day의 시작부터 감사 시각까지의 rolling 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- 선행 존재 확인: `vercel logs --project corp-web-japan --environment production --since 24h --json --no-branch --scope querypie --limit 50`에서 production runtime log `50` unique rows가 반환되었습니다. 선행 샘플의 상태 구성은 `200=42`, `307=7`, `404=1`이었습니다.

## 요약

- `2026-05-31 00:00:00`부터 `2026-05-31 00:02:02 KST`까지 접근 가능한 production Runtime Log 기준으로 확인된 5xx는 없습니다.
- status-specific query에서 확인된 행은 `307` 1건(`/company/news`)뿐이며, `404`, `308`, `500`, `502`, `503`, `504`, `--level error`는 모두 `0` rows였습니다.
- 이번 실행은 자정 직후 약 2분 window의 첫 rolling daily snapshot입니다. 선행 24h existence check는 로그 접근과 production log 반환이 정상임을 확인하기 위한 보조 evidence이며, 상태 코드별 요약은 현재 KST day window만 집계했습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 window의 status-specific query는 모두 정상 종료했습니다. `307`은 raw `1` row / dedupe 후 `1` unique row였고, 나머지 status-specific query 및 `--level error`는 `0` rows였습니다.
- Runtime Logs는 모든 user-visible 404를 포괄하지 않습니다. edge/static layer에서 처리된 404는 Runtime Log에 없을 수 있습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 1 | `/company/news` 1건의 runtime redirect evidence입니다. |
| 308 | 0 | 이 window에서 trailing-slash/canonical redirect 행 없음 |
| 404 | 0 | 이 KST day window에서 runtime-visible 404 행 없음 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` query 반환 row 없음; client-side 5xx filter도 0 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

이 window에서 확인된 runtime-visible 404 행이 없습니다.

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| - | - | - | 확인된 404 row 없음 |

### 307 / 308 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 1 | `/company/news` | maintained redirect | `2026-05-31 00:01:33 KST`, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`에서 확인된 307 row입니다. |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx row 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 Runtime Log 기준으로 이 window에 없습니다. direct `500`/`502`/`503`/`504` query와 `--level error` client-side filter 모두 `0`건입니다.
2. 현재 KST day window가 자정 직후 약 2분으로 매우 짧아, 404/redirect 패턴을 일일 경향으로 해석하기에는 아직 이릅니다.
3. 유일한 status-specific row는 `/company/news` 307 redirect 1건입니다. 현재 evidence만으로 별도 조치가 필요한 비정상 패턴은 보이지 않습니다.
4. 선행 24h existence check에서는 최근 production logs가 정상적으로 반환되었으므로, 이번 `0` count들은 인증/조회 실패가 아니라 해당 status-specific window에서의 미검출로 해석합니다.

## 권장 다음 조치

- 현재 접근 가능한 Runtime Log 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
- 다음 cron 실행에서 같은 `May 31` 페이지를 업데이트하여 `00:00 KST`부터 새 감사 시각까지의 rolling daily window를 확장합니다.
- 이후 실행에서 404가 확인되면 scanner/probe noise와 application/content path를 분리해 redirect-review 후보만 별도로 추적합니다.
- 완료된 full-day authoritative report가 필요하면, Vercel의 최근 24h 접근 제약을 우회할 별도 log archival pipeline이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
