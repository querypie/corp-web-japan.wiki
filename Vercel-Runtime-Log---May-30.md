# Vercel Runtime Log - May 30

날짜: 2026-05-30
감사 수행 시각: 2026-05-30 00:02 KST
저장소 위키: `querypie/corp-web-japan`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `845a2dd` (`Lingo 링크의 QueryPie.ai 정책을 문서화하고 반영 (#588)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-05-30 00:00 KST ~ 2026-05-30 00:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-30 00:00:00+09:00`부터 `2026-05-30 00:02:05+09:00`까지
- 실제 데이터 범위: 현재 KST calendar day의 시작부터 감사 시각까지의 rolling 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- 선행 존재 확인: `vercel logs --project corp-web-japan --environment production --since 24h --json --no-branch --scope querypie --limit 50`에서 production runtime log `50` unique rows가 반환되었습니다.

## 요약

- `2026-05-30 00:00:00`부터 `00:02:05 KST`까지 접근 가능한 production Runtime Log 기준으로 확인된 5xx는 없습니다.
- status-specific `404` query에서 `2` unique rows가 확인되었으며, 둘 다 `/sites/favicon.*` icon path 직접 요청입니다.
- `307`/`308` redirect 샘플은 이 window의 status-specific query에서 확인되지 않았습니다.
- 이 보고서는 일일 rolling report의 첫 구간에 가까운 매우 짧은 window이므로, 이후 cron 실행에서 같은 페이지가 누적 업데이트되어야 합니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 window의 status-specific query들은 cap에 도달하지 않았고, dedupe 후 `404`는 `2` unique rows, 나머지 status는 `0` rows였습니다.
- Runtime Logs는 모든 user-visible 404를 포괄하지 않습니다. edge/static layer에서 처리된 404는 Runtime Log에 없을 수 있습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 0 | 이 window에서 redirect runtime-log 행 없음 |
| 308 | 0 | 이 window에서 trailing-slash/canonical redirect 행 없음 |
| 404 | 2 | `/sites/favicon.*` icon path 직접 요청 샘플 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` query 반환 row 없음; client-side 5xx filter도 0 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 1 | `/sites/favicon.png` | scanner-noise / icon-probe | `referer: null`, 오래된 Windows/IE 계열 user-agent 형태의 직접 요청 |
| 1 | `/sites/favicon.ico` | scanner-noise / icon-probe | `referer: null`, 오래된 Windows/IE 계열 user-agent 형태의 직접 요청 |

### 307 / 308 샘플

이 window에서 확인된 `307` 또는 `308` status-specific Runtime Log 행이 없습니다.

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx row 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 Runtime Log 기준으로 이 window에 없습니다. direct `500`/`502`/`503`/`504` query와 `--level error` client-side filter 모두 `0`건입니다.
2. 확인된 `404` 2건은 `/sites/favicon.*` direct icon probe이며, 현재로서는 redirect-review 후보로 보지 않습니다.
3. 선행 24h existence check에서는 최근 production logs가 정상적으로 반환되었으므로, 이번 `0` count들은 인증/조회 실패가 아니라 해당 status-specific window에서의 미검출로 해석합니다.
4. 이번 실행은 KST 자정 직후 수행되어 window가 약 2분으로 짧습니다. 당일 전체 경향은 이후 3시간 주기 업데이트에서 같은 wiki page에 누적 반영되어야 합니다.

## 권장 다음 조치

- 현재 접근 가능한 Runtime Log 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
- `/sites/favicon.*` 같은 icon/probe성 404는 redirect-review queue에서 제외합니다.
- 다음 cron 실행에서 같은 `May 30` 페이지를 업데이트하여 `00:00 KST`부터 새 감사 시각까지의 rolling daily window를 확장합니다.
- 완료된 full-day authoritative report가 필요하면, Vercel의 최근 24h 접근 제약을 우회할 별도 log archival pipeline이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
