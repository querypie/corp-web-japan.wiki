# Vercel Runtime Log - Jun 6

날짜: 2026-06-06
감사 수행 시각: 2026-06-06 21:02 KST
저장소 위키: `querypie/corp-web-japan`
참고 페이지:
- [Vercel Runtime Log - May 31](Vercel-Runtime-Log---May-31)
- [Vercel Runtime Log - Jun 1](Vercel-Runtime-Log---Jun-1)
- [Vercel Runtime Log - Jun 5](Vercel-Runtime-Log---Jun-5)
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `2455ca5` (`feat: Add Component Name Debug page markers (#597)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-06 00:00 KST ~ 2026-06-06 21:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-06T00:00:00+09:00`부터 `2026-06-06T21:02:21+09:00`까지
- 실제 데이터 범위: 당일 진행 중인 로그이며 감사 시각(`21:02 KST`)까지의 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 요약

- 접근 가능한 `production` Runtime Log window에서 5xx가 확인되지 않았습니다. direct `500`/`502`/`503`/`504` query와 `--level error` client-side 5xx 필터 모두 `0`건입니다.
- `307` query는 raw 1000 lines에 도달했고 dedupe 후 50 unique rows로 plateau되었습니다. legacy publication/demo/solution 경로를 현재 canonical 또는 upstream 경로로 보내는 redirect evidence로 해석해야 하며, 전체 redirect 총량은 아닙니다.
- `404` query도 raw 1000 lines에 도달했고 dedupe 후 50 unique rows로 plateau되었습니다. 이번 21:02 run의 최신 404 sampled top-set은 `/posts/event/6`, `/terms-of-use`, DB/backup/docker 설정 파일 probe, `/actuator/*`, `/api/settings` 등이 포함됩니다.
- 반복적 runtime exception이나 5xx deployment failure 신호는 없습니다. 404 대부분은 scanner/bot noise 또는 stale/external crawl 후보이며 즉시 redirect 후보로 보기는 어렵습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 run의 `307` query와 `404` query는 각각 raw JSON line `1000`개에 도달했지만 dedupe 후 `50` unique log ID로 plateau되었습니다. 따라서 두 수치는 exact total이 아니라 sampled top-set입니다.
- broad existence check(`--since 24h --limit 50`)는 정상적으로 50 unique rows를 반환했고 status mix는 `200`: 32, `404`: 13, `307`: 5였습니다.
- 이 run에서는 로그 수집 후 manual live recheck를 실행하지 않았습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 unique / raw 1000 capped | legacy publication/demo/solution 및 locale-prefixed 경로 redirect 샘플; exact total 아님 |
| 308 | 1 | `/demo/use-cases` trailing-slash canonicalization 샘플 |
| 404 | 50 unique / raw 1000 capped | scanner/probe 및 일부 stale/content-like path가 섞인 sampled top-set; exact total 아님 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` query도 0 rows |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 2 | `/public/_profiler/open` | scanner-noise | Symfony/PHP profiler probe |
| 1 | `/posts/event/6` | stale/application-candidate | Meta crawler user agent, referer 없음; legacy `/posts/event/*` 형태의 단발성 content-like 404 |
| 1 | `/terms-of-use` | stale/application-candidate | DotBot crawler, referer 없음; 현재 route 정책과 별도 확인 필요 |
| 1 | `/db.sql` | scanner-noise | DB dump discovery probe |
| 1 | `/docker-compose.yaml` | scanner-noise | config-file discovery probe |
| 1 | `/docker-compose.yml` | scanner-noise | config-file discovery probe |
| 1 | `/dump.sql` | scanner-noise | DB dump discovery probe |
| 1 | `/backup.sql` | scanner-noise | backup-file discovery probe |
| 1 | `/backup.zip` | scanner-noise | backup-file discovery probe |
| 1 | `/backup.sql.gz` | scanner-noise | backup-file discovery probe |
| 1 | `/actuator/configprops` | scanner-noise | Spring actuator discovery probe |
| 1 | `/actuator/env` | scanner-noise | Spring actuator/env discovery probe |
| 1 | `/admin/config` | scanner-noise | admin/config discovery probe |
| 1 | `/api/debug` | scanner-noise | debug endpoint discovery probe |
| 1 | `/api/settings` | scanner-noise | API settings discovery probe |

### 307 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 2 | `/solutions/aip/mcp-gateway` | redirect | `runtime-missing-redirect`; upstream `www.querypie.com` 외부 redirect |
| 2 | `/solutions/aip/usage-based-llm` | redirect | solution 경로 redirect 샘플 |
| 2 | `/features/documentation/blog/19/optimize-ec2-costs` | redirect | legacy blog 경로에서 local `/blog/19/...` canonical 경로로 redirect |
| 2 | `/company/news` | redirect | same-origin/local canonical redirect |
| 2 | `/solutions/aip/integrations` | redirect | solution 경로 redirect 샘플 |
| 2 | `/ja/features/documentation/white-paper/29/ai-agent-guardrails-governance-2026-implementation` | redirect | locale-prefixed legacy whitepaper 경로 redirect |
| 1 | `/ko/features/documentation/white-paper/3/parsing-sql-query-structural-interface` | redirect | locale-prefixed legacy whitepaper 경로 redirect |
| 1 | `/features/documentation/blog/1/agentless-philosophy` | redirect | legacy blog 경로에서 canonical 경로로 redirect |
| 1 | `/events/2/enterprise-ai-security-design-seminar` | redirect | event canonicalization/redirect 샘플 |
| 1 | `/resources/discover/white-paper/15/redefining-pam-for-the-mcp-era` | redirect | legacy resource 경로 redirect |
| 1 | `/ko/features/documentation/blog/19/optimize-ec2-costs` | redirect | locale-prefixed legacy blog 경로 redirect |
| 1 | `/features/documentation/white-paper/9/penetration-testing-standard` | redirect | legacy whitepaper 경로에서 `/whitepapers/9/...`로 redirect |
| 1 | `/features/documentation/blog/2/querypie-cracking-global-markets` | redirect | legacy blog 경로에서 `/blog/2/...`로 redirect |
| 1 | `/features/documentation/white-paper/11/efficient-audit-log-management` | redirect | legacy whitepaper 경로에서 canonical 경로로 redirect |
| 1 | `/features/documentation/blog/18/why-is-sso-important` | redirect | legacy blog 경로에서 canonical 경로로 redirect |

### 308 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 1 | `/demo/use-cases` | redirect | trailing-slash canonicalization |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 Runtime Log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.
2. `404` sampled top-set은 scanner/bot noise가 중심입니다. DB dump, backup, docker-compose, actuator, config/API discovery probe는 redirect-review 후보가 아니라 WAF/monitoring noise bucket으로 다루는 것이 적절합니다.
3. `/posts/event/6`와 `/terms-of-use`는 content-like 또는 stale route 후보로 보이지만, 이번 evidence에서는 referer가 없고 crawler user agent입니다. 즉시 redirect를 추가하기보다 반복 여부와 first-party 링크/외부 캐시 출처를 별도 확인하는 것이 안전합니다.
4. `307`은 기존 redirect allowlist/canonicalization 흐름이 runtime-visible하게 남은 것으로 보이며, server error와 직접 연결되는 신호는 없습니다.
5. Runtime Logs는 edge/static 404 전체를 보장하지 않으므로, “Runtime Log 404가 적다/없다”가 사용자-visible 404 전체 부재를 의미하지는 않습니다.

## 권장 다음 조치

- 현재 접근 가능한 Runtime Log 기준으로 `5xx` clean 상태를 유지합니다.
- scanner/probe path는 redirect-review work에서 제외하고, 필요한 경우 Vercel Firewall/WAF 또는 monitoring post-filter bucket으로 관리합니다.
- `/posts/event/6`와 `/terms-of-use`는 다음 감사에서도 반복되거나 referer evidence가 확인될 때 stale route 후보로 별도 추적합니다.
- 2026-06-06 전체 완료일 데이터가 필요하면, Vercel Runtime Log의 최근 24h 제약 때문에 이 cron의 후속 run 또는 별도 archival pipeline이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
