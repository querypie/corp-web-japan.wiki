# Vercel Runtime Log - Jun 13

날짜: 2026-06-13
감사 수행 시각: 2026-06-13 18:02 KST
저장소 위키: `querypie/corp-web-japan`
제품 저장소 `origin/main` 스냅샷: `3ce6674` (`docs: Fix OpenSpec validation (#611)`)
제품 저장소 `origin/main` 전체 SHA: `3ce667442faff4d405ee7199c4ac547b82dda2c9`
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-13 00:00 KST ~ 2026-06-13 18:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-13T00:00:00+09:00`부터 `2026-06-13T18:02:24+09:00`까지
- 실제 데이터 범위: KST 당일 시작부터 감사 시각까지의 rolling daily window입니다. 현재 환경의 최근 24시간 접근 제약 안에 포함됩니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI 확인: 현재 `vercel logs --help`에서 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--level`, `--json`, `--no-branch`, `--scope` 옵션을 사용할 수 있음을 확인했습니다.

## 요약

- production 5xx Runtime Log는 확인되지 않았습니다. direct `500`/`502`/`503`/`504` status query와 `--level error` client-side 5xx 필터가 모두 `0`건입니다.
- current-day status-specific query에서 `404`는 dedupe 후 `20`행, `307`은 dedupe 후 `50`행이 확인되었습니다. `308`은 `0`행입니다.
- `307` query는 raw JSON line `1000`행에 도달했지만 dedupe 후 unique row가 `50`행으로 plateau되었습니다. 따라서 `307` 수치는 전체 redirect 총량이 아니라 capped/sampled evidence입니다.
- `404` sample은 WordPress/config/discovery probe와 일부 legacy/content-like path가 섞여 있습니다. scanner/probe noise는 redirect 후보로 보지 않습니다.
- 24시간 existence check는 정상적으로 로그를 반환했습니다(`50` unique rows, status mix: `200` 35건, `307` 12건, `404` 3건). 따라서 이번 결과는 인증/쿼리 실패가 아니라 production Runtime Log에서 관측된 current-day evidence입니다.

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
| 307 | 50 | raw `1000` JSON lines가 limit/cap에 닿았고 dedupe 후 `50` unique rows로 plateau; legacy route redirect/missing-redirect sample로 해석 |
| 308 | 0 | 감사 시각까지 current-day window에서 확인된 permanent redirect 행 없음 |
| 404 | 20 | runtime-visible 404 sample; scanner/probe noise와 일부 legacy/content-like path가 혼재 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 전체 `0`행, client-side 5xx 필터 결과 `0`건 |

## 주요 404 / 리다이렉트 패턴

| 반복 | 상태 | 경로 | 분류 | 비고 |
|---:|---:|---|---|---|
| 3 | 404 | `/ip` | 검토 후보 또는 일반 runtime 경로 | 짧은 burst 3회; 일반 앱 navigation보다는 probe 가능성 |
| 2 | 404 | `/newsroom` | 검토 후보 또는 일반 runtime 경로 | 2회 관측; referer가 직접 URL/외부 도메인으로 나타난 path-specific 404 |
| 2 | 404 | `/.vscode/sftp.json` | 검토 후보 또는 일반 runtime 경로 | runtime-visible 404 sample |
| 2 | 404 | `/sftp-config.json` | scanner-noise / config-secret-probe | scanner/probe noise로 분류; redirect 후보 아님 |
| 1 | 404 | `/xmlrpc.php` | scanner-noise / exploit-probe | scanner/probe noise로 분류; redirect 후보 아님 |
| 1 | 404 | `/wp-json` | scanner-noise / exploit-probe | scanner/probe noise로 분류; redirect 후보 아님 |
| 1 | 404 | `/posts/event/4` | 검토 후보 또는 일반 runtime 경로 | legacy `/posts/event/:id` 계열 unfurl/crawler hit로 보임; canonical `/events/:id/:slug` 정책과 구분 필요 |
| 1 | 404 | `/posts/event/5` | 검토 후보 또는 일반 runtime 경로 | legacy `/posts/event/:id` 계열 unfurl/crawler hit로 보임; canonical `/events/:id/:slug` 정책과 구분 필요 |
| 1 | 404 | `/contacts` | 검토 후보 또는 일반 runtime 경로 | runtime-visible 404 sample |
| 1 | 404 | `/about` | 검토 후보 또는 일반 runtime 경로 | runtime-visible 404 sample |
| 1 | 404 | `/contact` | 검토 후보 또는 일반 runtime 경로 | runtime-visible 404 sample |
| 1 | 404 | `/.well-known/traffic-advice` | scanner-noise / discovery-probe | scanner/probe noise로 분류; redirect 후보 아님 |
| 4 | 307 | `/solutions/aip/integrations` | 검토 후보 또는 일반 runtime 경로 | legacy solution path redirect 계열 |
| 2 | 307 | `/features/demo/acp-features/24/register-databases` | 검토 후보 또는 일반 runtime 경로 | legacy demo path redirect 계열 |
| 2 | 307 | `/solutions/aip/usage-based-llm` | 검토 후보 또는 일반 runtime 경로 | legacy solution path redirect 계열 |
| 2 | 307 | `/solutions/acp/integrations` | 검토 후보 또는 일반 runtime 경로 | legacy solution path redirect 계열 |
| 1 | 307 | `/features/documentation/blog/15/zero-trust-security` | 검토 후보 또는 일반 runtime 경로 | legacy documentation/content redirect 계열 |
| 1 | 307 | `/features/documentation` | 검토 후보 또는 일반 runtime 경로 | legacy documentation/content redirect 계열 |
| 1 | 307 | `/features/demo/webinars/7/querypie-integrations-scim-slack-vault-ko` | 검토 후보 또는 일반 runtime 경로 | legacy demo path redirect 계열 |
| 1 | 307 | `/features/documentation/white-paper/3/parsing-sql-query-structural-interface` | 검토 후보 또는 일반 runtime 경로 | legacy documentation/content redirect 계열 |
| 1 | 307 | `/ja/features/documentation/blog/10/customer-centric-tpm-life` | 검토 후보 또는 일반 runtime 경로 | legacy documentation/content redirect 계열 |
| 1 | 307 | `/whitepapers/24/ai-tranformation-japan` | 검토 후보 또는 일반 runtime 경로 | runtime redirect/missing-redirect sample |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 운영적 해석

1. 현재 snapshot 기준으로 5xx나 error-level runtime exception evidence는 없습니다. production runtime 장애 신호는 낮습니다.
2. `307`은 legacy redirect 계열이 계속 runtime-visible하게 관측됩니다. 이번 query는 capped/sampled evidence이므로 총량 산정에는 사용하지 않고 반복 경로 패턴만 참고해야 합니다.
3. `404`는 `/xmlrpc.php`, `/wp-json`, `/.well-known/traffic-advice`, `/sftp-config.json`처럼 scanner/probe noise가 포함되어 있습니다. 이 계열은 redirect/rewrite보다 WAF 또는 reporting filter 관점에서 다루는 것이 적합합니다.
4. `/posts/event/:id`, `/resources/discover/white-paper/...`, `/events/6/kansai-ai-meetup-vol-3`, `/newsroom` 같은 content-like 404는 stale external link, crawler/unfurl, 또는 과거 route 계약일 가능성이 있으나 이번 snapshot만으로 신규 redirect를 권장하지 않습니다.
5. Runtime Logs는 edge/static 404를 모두 포함하지 않을 수 있으므로, 사용자 제보형 특정 404가 있으면 별도 synthetic check와 path-specific log query로 확인해야 합니다.

## 권장 다음 조치

- 5xx 관련 즉시 조치는 필요 없어 보입니다. 다음 cron run에서 same-day page를 계속 갱신해 당일 누적 변화를 확인합니다.
- scanner/probe 404는 redirect 후보에서 제외하고, 노이즈 저감이 목표라면 Vercel Firewall/WAF 또는 모니터링 후처리 필터에서 다루는 것이 적합합니다.
- content-like 404 중 반복이 커지는 path가 있으면 current production HTML/sitemap과 Git history를 대조해 현재 in-site emission인지 stale external/cached traffic인지 분리합니다.
- `307` query가 cap에 닿았으므로 이후 run에서도 dedupe 후 sampled evidence로만 해석하고 전체 traffic volume으로 보고하지 않습니다.
- 2026-06-13 전체 일자 보존이 필요하다면, 이 cron이 접근 가능한 24h window 안에서 계속 wiki를 갱신하거나 별도의 지속 수집 파이프라인으로 원본 로그를 아카이브해야 합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
