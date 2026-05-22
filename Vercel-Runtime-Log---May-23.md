# Vercel Runtime Log - May 23

날짜: 2026-05-23
감사 수행 시각: 2026-05-23 00:12 KST
저장소 위키: `querypie/corp-web-japan`
Vercel 프로젝트: `corp-web-japan`
환경: `production`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `bf23acf` (`test: add stage sitemap E2E workflow (#581)`)

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-23 00:00:00`부터 `2026-05-23 00:12`까지
- 실제 데이터 범위: `2026-05-23 00:00:00` KST ~ `2026-05-23 00:12` KST (당일 부분 데이터, 이전 24h 전체가 아님)
- 확인 초점: `307`/`308`, `404`, `500`/`502`/`503`/`504`, `--level error`

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 `5xx`가 아닌 행이 섞일 수 있으므로 `5xx` 집계는 status field를 기준으로 별도 필터링했습니다.
- 당일 00:12 시점 데이터는 매우 적으므로 이 수치는 안정적인 결론이 아닙니다. 이후 cron 실행(3시간 간격)에서 추가 샘플이 누적됩니다.
- Manual live recheck는 로그 수집 후 별도에 실행했으므로, 로그 기반 count에는 포함되지 않습니다.

## 요약

1. `5xx`는 이 window에 전혀 없습니다. `direct 500`/`502`/`503`/`504` 및 `--level error` client-side `5xx` 필터 모두 `0`건입니다.
2. `404`는 00:12까지 `2` unique row(`2` distinct path)로 매우 적습니다.
3. `307`과 `308`은 이 window에서 `0`건입니다.

## 상태 코드별 요약

| 상태 | 확인된 샘플 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 0 | 당일 부분 window, 샘플 없음 |
| 308 | 0 | 당일 부분 window, 샘플 없음 |
| 404 | 2 | iOS Safari Web Clip / PWA 에셋 탐색; exact total이 아님 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | error-level 로그 자체가 없음 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 1 | `/apple-touch-icon-precomposed.png` | scanner-noise | iOS Safari Web Clip / PWA 에셋 탐색 |
| 1 | `/apple-touch-icon.png` | scanner-noise | iOS Safari Web Clip / PWA 에셋 탐색 |

## 5xx / error 로그

이 window 내 `--level error` 로그가 전혀 없었고, `direct 500`/`502`/`503`/`504` 모두 `0`건입니다.

## 운영적 해석

1. `5xx`는 runtime serverless error 기준으로 이 window에 완전히 없습니다. `--level error` 쿼리 결과 자체가 `0`건이며, direct status query도 `0`건입니다.
2. `404`는 00:12까지 `2` unique row(`2` distinct path)로 매우 적습니다. 모두 iOS `NetworkingExtension` 에셋 탐색으로 보이며 scanner/noise로 분류합니다.
3. `307`/`308`은 이 window에서 `0`건이며, 이는 매우 짧은 부분 window이므로 의미가 제한적입니다. 이후 cron에서 누적 샘플을 확인해야 합니다.

## 권장 다음 조치

1. runtime serverless error는 없으므로 현재 수준의 서버 안정성은 clean으로 유지합니다.
2. 이 보고서는 당일 00:12 부분 데이터이므로, 이후 3시간 간격 cron에서 추가 샘플이 누적될 때까지 404/307/308 패턴에 대한 안정적 해석은 보류합니다.
3. 2026-05-23 24:00 KST 이후 완료된 당일 전체 데이터가 필요하다면, 이 cron은 접근 가능한 24h window 안에서만 동작하므로 별도의 지속 수집 파이프라인이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
