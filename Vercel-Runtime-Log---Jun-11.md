# Vercel Runtime Log - Jun 11

날짜: 2026-06-11
감사 수행 시각: 2026-06-11 18:03 KST
저장소 위키: `querypie/corp-web-japan`
제품 저장소 `origin/main` 스냅샷: `3ce6674` (`docs: Fix OpenSpec validation (#611)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-11 00:00 KST ~ 2026-06-11 18:03 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-11T00:00:00+09:00`부터 `2026-06-11T18:03:09+09:00`까지
- 실제 데이터 범위: KST 당일 시작부터 감사 시각까지의 rolling daily window입니다. 현재 환경의 최근 24시간 접근 제약 안에 포함됩니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI 확인: 현재 `vercel logs --help`에서 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--level`, `--json`, `--no-branch`, `--scope` 옵션을 사용할 수 있음을 확인했습니다.

## 요약

- 이번 KST 당일 rolling window에서 production Runtime Log status-specific query는 `307` raw 1000행 capped / dedupe 후 50 unique rows, `308` 1행, `404` raw 1000행 capped / dedupe 후 50 unique rows를 반환했습니다.
- production 5xx Runtime Log는 확인되지 않았습니다. direct `500`/`502`/`503`/`504` status query와 `--level error` client-side 5xx 필터가 모두 `0`건입니다.
- 24시간 existence check는 정상적으로 로그를 반환했습니다(`50` unique rows, status mix: `200` 35건, `307` 15건). 따라서 이번 결과는 인증/쿼리 실패가 아니라 접근 가능한 production Runtime Log evidence로 해석합니다.
- `307`과 `404` query는 각각 raw JSON line 1000행을 반환했지만 dedupe 후 50 unique rows에 머물렀습니다. 이는 Vercel Runtime Log query의 limit/plateau 특성으로 보이며, 해당 수치는 전체 트래픽 총량이 아닌 capped/sampled evidence입니다.
- 404 sample은 `/sftp*.json`, `/.aws/config`, dotfile, IDE/build/config 파일명 등 config/secret discovery probe가 대부분입니다. `/terms-of-use` 1건도 `referer: null` 및 MJ12bot user agent로 관측되어 현재 evidence만으로는 신규 redirect-review 후보로 보기 어렵습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 각 query에는 Vercel CLI progress line으로 보이는 non-JSON line이 있을 수 있으므로 JSON line만 파싱했습니다.
- 24시간 existence check는 로그 접근성과 최근 status mix 확인용 sanity check이며, 아래 상태 코드별 current-day 집계에는 포함하지 않았습니다.
- Runtime Logs는 edge/static 404를 모두 포착하지 않을 수 있습니다. 아래 404 수치는 runtime-visible 404 evidence로만 해석해야 합니다.
- `VERCEL_TEAM_ID` 환경 변수는 출력 가능한 기본 shell 환경에서 확인되지 않았지만, Vercel CLI 로그인과 `--scope querypie` project query는 정상 동작했습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 unique rows (`1000` raw capped) | legacy/content/canonical redirect 샘플. capped/sampled evidence이며 exact total이 아닙니다. |
| 308 | 1 | `/demo/use-cases`에서 확인된 canonical redirect 샘플 |
| 404 | 50 unique rows (`1000` raw capped) | 대부분 config/secret/build-file discovery probe 성격의 runtime-visible 404 sample. capped/sampled evidence이며 exact total이 아닙니다. |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 전체 0행, client-side 5xx 필터 결과 0건 |

## 주요 404 / 리다이렉트 패턴

| 반복 | 상태 | 경로 | 분류 | 비고 |
|---:|---:|---|---|---|
| 3 | 307 | `/features/demo` | redirect | category query가 붙은 external redirect 샘플 |
| 2 | 307 | `/resources/discover/white-paper/17/mcp-security-threats` | redirect | legacy whitepaper route redirect 샘플 |
| 2 | 307 | `/features/documentation/white-paper/29/ai-agent-guardrails-governance-2026-implementation` | redirect | legacy whitepaper route redirect 샘플 |
| 1 | 308 | `/demo/use-cases` | redirect | canonical redirect 샘플 |
| 1 | 307 | `/company/contact-us` | redirect | external company/contact-us redirect 샘플 |
| 1 | 307 | `/ko/features/documentation` | redirect | external localized documentation redirect 샘플 |
| 1 | 307 | `/company/certifications` | redirect | external company/certifications redirect 샘플 |
| 1 | 307 | `/features/demo/use-cases/4/superb-ai-hyun-kim` | redirect | `/use-cases/4/superb-ai-hyun-kim`로 향하는 same-origin redirect 샘플 |
| 1 | 307 | `/features/demo/use-cases/12/work-collaboration-agent` | redirect | `/use-cases/12/work-collaboration-agent`로 향하는 same-origin redirect 샘플 |
| 1 | 307 | `/events/16` | redirect | event detail canonicalization 또는 redirect 샘플 |
| 1 | 404 | `/terms-of-use` | crawler/stale-path | `referer: null`, MJ12bot user agent; 현재 evidence만으로 redirect 후보로 보지 않음 |
| 1 | 404 | `/prevlaravel/sftp-config.json` | secret/config-probe | `referer: null`, scanner user agent; redirect 후보 아님 |
| 1 | 404 | `/sftp.json` | secret/config-probe | `referer: null`, scanner user agent; redirect 후보 아님 |
| 1 | 404 | `/sftp-config.json` | secret/config-probe | `referer: null`, scanner user agent; redirect 후보 아님 |
| 1 | 404 | `/config/aws.json` | config-probe | cloud/config discovery probe 성격 |
| 1 | 404 | `/aws.json` | config-probe | cloud/config discovery probe 성격 |
| 1 | 404 | `/.aws/config` | secret/config-probe | sensitive config discovery probe 성격 |
| 1 | 404 | `/nuget.config` | config-probe | build/package config discovery probe 성격 |
| 1 | 404 | `/bundleconfig.json` | config-probe | build/config discovery probe 성격 |
| 1 | 404 | `/.stylelintrc` | config-probe | dotfile/config discovery probe 성격 |
| 1 | 404 | `/.prettierrc` | config-probe | dotfile/config discovery probe 성격 |
| 1 | 404 | `/.eslintrc.json` | config-probe | dotfile/config discovery probe 성격 |
| 1 | 404 | `/.idea/workspace.xml` | config-probe | IDE config discovery probe 성격 |
| 1 | 404 | `/.vscode/launch.json` | config-probe | IDE config discovery probe 성격 |
| 1 | 404 | `/.vscode/settings.json` | config-probe | IDE config discovery probe 성격 |
| 1 | 404 | `/tsconfig.json` | config-probe | build/config discovery probe 성격 |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 운영적 해석

1. 현재 snapshot 기준으로 5xx나 error-level runtime exception evidence는 없습니다. production runtime 장애 신호는 낮습니다.
2. 307/308은 legacy route, canonical route, same-origin 또는 external redirect 정책의 runtime-visible evidence로 보입니다. 다만 307 query가 raw 1000행 cap에 닿았으므로 전체량 추정에는 사용할 수 없습니다.
3. 404 sample은 config/secret/build metadata discovery probe가 대부분이며, 정상 사용자 journey에서 나온 broken link evidence로 보기 어렵습니다.
4. scanner/probe 성격의 404는 redirect로 처리하지 않는 편이 안전합니다. Runtime Log 노이즈를 줄이는 목적이라면 redirect/rewrite보다 Vercel Firewall/WAF의 exact path 또는 prefix rule이 더 적합합니다.
5. Runtime Logs는 edge/static 404를 모두 포함하지 않을 수 있으므로, 사용자 제보형 특정 404가 있으면 별도 synthetic check와 path-specific log query로 확인해야 합니다.

## 권장 다음 조치

- 5xx 관련 즉시 조치는 필요 없어 보입니다. 다음 cron run에서 same-day page를 계속 갱신해 당일 누적 변화를 확인합니다.
- 이번 window의 404는 scanner/config discovery probe 중심이므로 redirect 후보를 새로 만들지 않습니다.
- 307 capped evidence가 계속 1000 raw rows에 닿는다면, 대표 path별 redirect 정책이 의도된 것인지 별도 샘플링으로만 확인하고 전체 트래픽 총량으로 해석하지 않습니다.
- probe noise를 Runtime Logs에서 줄이는 것이 목표라면 `/sftp*.json`, `/.aws/*`, dotfile/config 파일명 계열을 Vercel Firewall/WAF 후보로 검토합니다.
- 2026-06-11 24:00 KST 이후 완료된 당일 전체 데이터가 필요하다면, 이 cron은 접근 가능한 24h window 안에서만 동작하므로 별도의 지속 수집 파이프라인이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
