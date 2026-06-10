# Vercel Runtime Log - Jun 11

날짜: 2026-06-11
감사 수행 시각: 2026-06-11 03:02 KST
저장소 위키: `querypie/corp-web-japan`
제품 저장소 `origin/main` 스냅샷: `6cf8c1f` (`Prevent reviewer debug controls from leaking into production (#608)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-11 00:00 KST ~ 2026-06-11 03:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-11T00:00:00+09:00`부터 `2026-06-11T03:02:37+09:00`까지
- 실제 데이터 범위: KST 당일 시작부터 감사 시각까지의 rolling daily window입니다. 현재 환경의 최근 24시간 접근 제약 안에 포함됩니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI 확인: 현재 `vercel logs --help`에서 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--level`, `--json`, `--no-branch`, `--scope` 옵션을 사용할 수 있음을 확인했습니다.

## 요약

- 이번 KST 당일 rolling window에서 production Runtime Log의 status-specific query는 `307` 17행, `308` 0행, `404` 0행을 반환했습니다.
- production 5xx Runtime Log는 확인되지 않았습니다. direct `500`/`502`/`503`/`504` status query와 `--level error` client-side 5xx 필터가 모두 `0`건입니다.
- 24시간 existence check는 정상적으로 로그를 반환했습니다(`50` unique rows, status mix: `200` 40건, `307` 10건). 따라서 current-day 집계는 인증/쿼리 실패가 아니라 접근 가능한 production Runtime Log evidence로 해석합니다.
- 현재 확인된 307은 legacy 또는 canonical redirect 동작이며, 404 sample은 없습니다. scanner/bot noise나 신규 redirect-review 후보는 이번 window에서 확인되지 않았습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 각 query에는 Vercel CLI progress line으로 보이는 non-JSON line이 있을 수 있으므로 JSON line만 파싱했습니다.
- 24시간 existence check는 로그 접근성과 최근 status mix 확인용 sanity check이며, 아래 상태 코드별 current-day 집계에는 포함하지 않았습니다.
- Runtime Logs는 edge/static 404를 모두 포착하지 않을 수 있습니다. 아래 404 수치는 runtime-visible 404 evidence로만 해석해야 합니다.
- `VERCEL_TEAM_ID` 환경 변수는 설정되어 있지 않았지만, Vercel CLI 로그인과 `--scope querypie` project query는 정상 동작했습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 17 | legacy/content/canonical redirect 샘플 |
| 308 | 0 | current-day status-specific query에서 확인된 행 없음 |
| 404 | 0 | current-day status-specific query에서 확인된 runtime-visible 404 없음 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 전체 0행, client-side 5xx 필터 결과 0건 |

## 주요 404 / 리다이렉트 패턴

| 반복 | 상태 | 경로 | 분류 | 비고 |
|---:|---:|---|---|---|
| 2 | 307 | `/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` | redirect | 운영 중인 redirect 정책 샘플; latest `2026-06-11 00:31:14 KST` |
| 1 | 307 | `/features/documentation` | redirect | missing-path allowlist redirect 샘플; latest `2026-06-11 03:02:22 KST` |
| 1 | 307 | `/features/demo` | redirect | missing-path allowlist redirect 샘플; latest `2026-06-11 02:40:36 KST` |
| 1 | 307 | `/features/documentation/white-paper/17/mcp-security-threats` | redirect | 운영 중인 redirect 정책 샘플; latest `2026-06-11 02:35:25 KST` |
| 1 | 307 | `/features/documentation/blog/9` | redirect | missing-path allowlist redirect 샘플; latest `2026-06-11 02:35:00 KST` |
| 1 | 307 | `/features/documentation/blog/9/penetration-testing-standard` | redirect | 운영 중인 redirect 정책 샘플; latest `2026-06-11 02:34:34 KST` |
| 1 | 307 | `/features/documentation/blog/8/secure-login-token-management` | redirect | 운영 중인 redirect 정책 샘플; latest `2026-06-11 02:34:12 KST` |
| 1 | 307 | `/features/documentation/blog/8` | redirect | missing-path allowlist redirect 샘플; latest `2026-06-11 02:33:26 KST` |
| 1 | 307 | `/whitepapers/17/mcp-security-threats` | redirect | canonical/trailing-slash redirect로 보이는 샘플; latest `2026-06-11 02:30:36 KST` |
| 1 | 307 | `/blog/9/penetration-testing-standard` | redirect | canonical/trailing-slash redirect로 보이는 샘플; latest `2026-06-11 02:30:11 KST` |
| 1 | 307 | `/blog/8/secure-login-token-management` | redirect | canonical/trailing-slash redirect로 보이는 샘플; latest `2026-06-11 02:29:48 KST` |
| 1 | 307 | `/events/3/querypie-ai-summit-2026` | redirect | canonical/trailing-slash redirect로 보이는 샘플; latest `2026-06-11 01:23:01 KST` |
| 1 | 307 | `/company/certifications` | redirect | missing-path allowlist redirect 샘플; latest `2026-06-11 00:44:57 KST` |
| 1 | 307 | `/ko/features/documentation` | redirect | 운영 중인 redirect 정책 샘플; latest `2026-06-11 00:42:43 KST` |
| 1 | 307 | `/features/documentation/blog/9/data-discovery-privacy-management` | redirect | 운영 중인 redirect 정책 샘플; latest `2026-06-11 00:25:13 KST` |
| 1 | 307 | `/features/documentation/white-paper/17/ai-autonomous-access-control` | redirect | 운영 중인 redirect 정책 샘플; latest `2026-06-11 00:14:02 KST` |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 운영적 해석

1. 현재 snapshot 기준으로 5xx나 error-level runtime exception evidence는 없습니다. production runtime 장애 신호는 낮습니다.
2. 307은 `/features/documentation/*`, `/features/demo`, `/whitepapers/*`, `/blog/*`, `/events/*`, locale-prefixed 경로 등에서 관측됐으며, 기존 redirect/canonicalization 정책의 runtime-visible evidence로 보입니다.
3. 404는 이번 current-day status-specific query에서 확인되지 않았습니다. 따라서 scanner/bot noise 또는 실제 조치 후보로 분류할 신규 404 sample은 없습니다.
4. 24시간 existence check와 status-specific query가 모두 정상 종료됐으므로, 이번 결과는 도구 실패가 아닌 접근 가능한 Runtime Log window의 운영 스냅샷입니다.

## 권장 다음 조치

- 5xx 관련 즉시 조치는 필요 없어 보입니다. 다음 cron run에서 same-day page를 계속 갱신해 당일 누적 변화를 확인합니다.
- current-day 404 pattern은 확인되지 않았으므로 redirect 또는 WAF 조치 후보를 새로 만들지 않습니다.
- 307 redirect 샘플은 기존 정책으로 보이며, 반복량이 비정상적으로 증가하지 않는 한 별도 조치는 필요 없어 보입니다.
- 2026-06-11 24:00 KST 이후 완료된 당일 전체 데이터가 필요하다면, 이 cron은 접근 가능한 24h window 안에서만 동작하므로 별도의 지속 수집 파이프라인이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
