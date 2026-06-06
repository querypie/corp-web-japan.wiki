# Vercel Runtime Log - Jun 7

날짜: 2026-06-07
감사 수행 시각: 2026-06-07 03:03 KST
저장소 위키: `querypie/corp-web-japan`
참고 페이지:
- [Vercel Runtime Log - Jun 5](Vercel-Runtime-Log---Jun-5)
- [Vercel Runtime Log - Jun 6](Vercel-Runtime-Log---Jun-6)
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `2455ca5` (`feat: Add Component Name Debug page markers (#597)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-07 00:00 KST ~ 2026-06-07 03:03 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-07T00:00:00+09:00`부터 `2026-06-07T03:03:26+09:00`까지
- 실제 데이터 범위: 당일 진행 중인 로그이며 감사 시각(`03:03 KST`)까지의 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 요약

- 접근 가능한 `production` Runtime Log window에서 5xx가 확인되지 않았습니다. direct `500`/`502`/`503`/`504` query와 `--level error` client-side 5xx 필터 모두 `0`건입니다.
- 당일 window에서 `307` runtime redirect는 `18` unique rows 확인되었습니다. 대부분 legacy `/features/documentation/white-paper/*`, `/features/demo/use-cases/*`, `/blog/:id`, `/platform/ai/aip/usage-based-llm` 계열에서 현재 canonical route로 이동하는 유지 redirect입니다.
- 당일 window에서 `308`과 Runtime Log `404`는 확인되지 않았습니다.
- 로그 접근성 확인용 broad existence check(`--since 24h --limit 50`)는 정상적으로 50 unique rows를 반환했으며 status mix는 `200`: 48, `307`: 2였습니다. 이 check는 최근 24시간 존재 확인용이며 아래 당일 status-specific 집계에는 합산하지 않았습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 run의 status-specific query는 모두 정상 종료했고 duplicate row나 cap 도달은 관찰되지 않았습니다.
- broad existence check는 로그 접근 가능 여부와 최근 상태 mix 확인용으로만 사용했습니다. 해당 50 rows는 `2026-06-07 00:00 KST` 이전 행을 포함할 수 있으므로 아래 당일 상태 코드별 요약에는 합산하지 않았습니다.
- 이 run에서는 로그 수집 후 manual live recheck를 실행하지 않았습니다.
- Runtime Logs는 edge/static 404 전체를 보장하지 않습니다. 따라서 Runtime Log `404`가 `0`건이라는 사실은 사용자-visible 404 전체 부재를 의미하지 않습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 18 | legacy/content path에서 canonical route로 이동하는 runtime redirect 샘플 |
| 308 | 0 | 당일 window에서 확인된 canonicalization 행 없음 |
| 404 | 0 | 당일 window에서 확인된 Runtime Log 404 행 없음 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` query도 0 rows |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

이번 KST 당일 window에서는 status-specific `404` query 결과가 `0`건이어서 상위 404 path pattern을 만들 수 없습니다.

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| - | - | - | 확인된 Runtime Log 404 행 없음 |

### 307 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 2 | `/features/documentation/white-paper/6/kubernetes-access-control` | redirect | `https://querypie.ai/whitepapers/6/kubernetes-access-control`로 same-origin canonical redirect |
| 1 | `/features/demo/use-cases/10/kubernetes-manager-agent` | redirect | `https://querypie.ai/use-cases/10/kubernetes-manager-agent`로 same-origin canonical redirect |
| 1 | `/features/documentation/white-paper/2/shell-native-command-control-ssh-proxy-architecture` | redirect | `https://querypie.ai/whitepapers/2/shell-native-command-control-ssh-proxy-architecture`로 same-origin canonical redirect |
| 1 | `/features/documentation/white-paper/9/penetration-testing-standard` | redirect | `https://querypie.ai/whitepapers/9/penetration-testing-standard`로 same-origin canonical redirect |
| 1 | `/blog/28` | redirect | ID-only blog 경로에서 canonical blog detail로 redirect되는 정상 패턴 |
| 1 | `/features/documentation/white-paper/5/preventing-command-bypass` | redirect | `https://querypie.ai/whitepapers/5/preventing-command-bypass`로 same-origin canonical redirect |
| 1 | `/features/documentation/white-paper/14/reverse-tunneling-jumphost-solution` | redirect | `https://querypie.ai/whitepapers/14/reverse-tunneling-jumphost-solution`로 same-origin canonical redirect |
| 1 | `/features/demo/use-cases/6/querypie-ai-agent-demo` | redirect | `https://querypie.ai/use-cases/6/querypie-ai-agent-demo`로 same-origin canonical redirect |
| 1 | `/blog/16` | redirect | ID-only blog 경로에서 canonical blog detail로 redirect되는 정상 패턴 |
| 1 | `/blog/1` | redirect | ID-only blog 경로에서 canonical blog detail로 redirect되는 정상 패턴 |
| 1 | `/platform/ai/aip/usage-based-llm` | redirect | legacy platform path redirect |
| 1 | `/features/documentation/white-paper/10/querypie-devsecops-pipeline` | redirect | `https://querypie.ai/whitepapers/10/querypie-devsecops-pipeline`로 same-origin canonical redirect |
| 1 | `/features/documentation/white-paper/1/personal-data-identification-analysis-ai` | redirect | `https://querypie.ai/whitepapers/1/personal-data-identification-analysis-ai`로 same-origin canonical redirect |
| 1 | `/features/documentation/white-paper/4/transaction-free-change-data-capture-system` | redirect | `https://querypie.ai/whitepapers/4/transaction-free-change-data-capture-system`로 same-origin canonical redirect |
| 1 | `/blog/10` | redirect | ID-only blog 경로에서 canonical blog detail로 redirect되는 정상 패턴 |

### 308 샘플

이번 KST 당일 window에서는 status-specific `308` query 결과가 `0`건입니다.

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| - | - | - | 확인된 308 runtime-log 행 없음 |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 Runtime Log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.
2. 이번 감사는 KST 당일 03:03까지의 rolling daily window입니다. 이후 3시간 간격 run에서 같은 Jun 7 페이지를 갱신해야 당일 evidence가 계속 누적됩니다.
3. 확인된 `307`은 scanner/probe noise가 아니라 기존 route migration 및 canonicalization을 위한 유지 redirect로 보입니다. 현재 수량도 cap에 닿지 않았고 duplicate도 없어 별도 장애 신호로 보이지 않습니다.
4. Runtime Log `404`는 `0`건입니다. 다만 edge/static layer에서 처리되는 사용자-visible 404는 Runtime Logs에 나타나지 않을 수 있습니다.
5. broad 24h existence check에서 Runtime Log 접근성은 정상으로 확인되었습니다. 따라서 status-specific `0`건은 인증/도구 실패가 아니라, 선택한 Jun 7 당일 window에서 해당 status row가 없었다는 의미로 해석합니다.

## 권장 다음 조치

- 현재 접근 가능한 Runtime Log 기준으로 `5xx` clean 상태를 유지합니다.
- 이후 scheduled run에서 같은 `Vercel Runtime Log - Jun 7` 페이지를 갱신하여 당일 307/308/404 sampled evidence를 누적합니다.
- 확인된 `307` 유지 redirect는 현재 장애 조치 대상이 아닙니다. 반복량이 급증하거나 redirect target이 잘못된 증거가 나오면 별도 route-policy 감사로 분리합니다.
- scanner/probe path가 이후 run에서 나타나면 redirect-review 후보가 아니라 WAF/monitoring noise bucket으로 우선 분류합니다.
- Jun 7 완료일 전체 데이터가 필요하면 Vercel Runtime Log의 최근 24h 제약 때문에 당일 중 cron 누적 또는 별도 archival pipeline이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
