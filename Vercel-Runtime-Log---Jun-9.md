# Vercel Runtime Log - Jun 9

날짜: 2026-06-09
감사 수행 시각: 2026-06-09 15:01 KST
저장소 위키: `querypie/corp-web-japan`
제품 저장소 `origin/main` 스냅샷: `2455ca5` (`feat: Add Component Name Debug page markers (#597)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-09 00:00 KST ~ 2026-06-09 15:01 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-09T00:00:00+09:00`부터 `2026-06-09T15:01:42+09:00`까지
- 실제 데이터 범위: KST 당일 시작부터 감사 시각까지의 rolling daily window입니다. 현재 환경의 최근 24시간 접근 제약 안에 포함됩니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 요약

- 현재 KST 당일 window에서 status-specific query 기준 production `5xx`가 확인되지 않았습니다.
- `--level error` query는 `0`행이었고, client-side 5xx 필터 결과도 `0`건입니다.
- Runtime-visible `404`는 `27`건, `308`은 `1`건 확인되었습니다.
- `307` query는 raw JSON `1000`행 cap에 도달했고 dedupe 후 `50` unique rows만 확인되었습니다. 따라서 `307`은 전체량이 아니라 capped/sampled evidence로 해석해야 합니다.
- 404 top pattern은 WordPress/plugin probe(`/wp-json/gravitysmtp/...`)와 `/sitemap_index.xml`, `/privacy-policy-en`, `/ip`, `/wp-login.php`입니다.
- 307에는 legacy/canonical redirect evidence, locale-prefixed 경로 redirect, external missing-path redirect, crawler/bot fetch가 섞여 있습니다.
- 24시간 existence check는 정상적으로 로그를 반환했습니다(`50` unique rows, status mix: `200` 45건, `307` 5건). 따라서 이번 결과는 인증/쿼리 실패가 아니라 접근 가능한 production Runtime Log 기반 결과입니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 실행에서 `307` status-specific query는 raw JSON `1000`행 cap에 도달했으나 dedupe 후 `50` unique rows만 남았습니다. 아래 `307` 패턴은 전체 트래픽 총량이 아니라 capped/sampled top-set입니다.
- `404`, `308`, `500`, `502`, `503`, `504`, `--level error` query는 이번 실행에서 cap에 도달하지 않았습니다.
- 각 query에는 Vercel CLI progress line으로 보이는 non-JSON line이 있을 수 있으므로 JSON line만 파싱했습니다.
- 24시간 existence check는 로그 접근성과 최근 status mix 확인용 sanity check이며, 아래 상태 코드별 current-day 집계에는 포함하지 않았습니다.
- Runtime Logs는 edge/static 404를 모두 포착하지 않을 수 있습니다. 아래 404 수치는 runtime-visible 404 evidence로만 해석해야 합니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 unique / raw 1000 capped | runtime redirect 행이 확인됨. CLI cap과 dedupe plateau가 있어 전체량이 아닌 capped/sampled evidence |
| 308 | 1 | `/demo/use-cases` permanent redirect evidence 1건 확인 |
| 404 | 27 | runtime-visible 404 행이 확인됨. WordPress/plugin probe, sitemap discovery, stale-path 후보가 섞임 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 전체 `0`행, 5xx 필터 결과 `0`건 |

## 주요 404 / 리다이렉트 패턴

| 반복 | 상태 | 경로 | 분류 | 비고 |
|---:|---:|---|---|---|
| 4 | 404 | `/wp-json/gravitysmtp/v1/tests/mock-data` | exploit-probe | WordPress/plugin 계열 scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 4 | 404 | `/sitemap_index.xml` | scanner-noise | sitemap discovery probe입니다. 반복은 있으나 현재는 incident 신호보다 crawler discovery evidence로 분류합니다. |
| 3 | 404 | `/privacy-policy-en` | stale-path | legacy/stale content path 가능성이 있습니다. 다음 실행에서도 반복되면 current emission 여부 확인 후보입니다. |
| 3 | 404 | `/ip` | scanner-noise | IP 확인 endpoint probe로 보입니다. 제품 경로 redirect 후보로 보기는 어렵습니다. |
| 2 | 404 | `/wp-login.php` | exploit-probe | WordPress login exploit probe입니다. redirect-review 후보가 아닙니다. |
| 2 | 404 | `/wp-json/gravitysmtp/v1/settings` | exploit-probe | WordPress/plugin 계열 scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 2 | 404 | `/wp-json/gravitysmtp/v1/config` | exploit-probe | WordPress/plugin 계열 scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 2 | 404 | `/wp-json/wp/v2/settings` | exploit-probe | WordPress REST API discovery/exploit probe로 보이며 redirect-review 후보가 아닙니다. |
| 1 | 404 | `/wp-includes/core.php` | exploit-probe | WordPress exploit probe입니다. redirect-review 후보가 아닙니다. |
| 1 | 404 | `/posts/event/3` | stale-path | legacy `/posts/event` path 단건입니다. Meta crawler user agent로 관찰되어 외부 공유/캐시 가능성이 있습니다. |
| 1 | 404 | `/events/6/kansai-ai-meetup-vol-3` | stale-path | 존재하지 않는 이벤트 경로 단건입니다. 반복 증가 시 route/link provenance 확인 후보입니다. |
| 1 | 404 | `/.well-known/traffic-advice` | scanner-noise | Chrome Privacy Preserving Prefetch Proxy 계열 well-known discovery입니다. |
| 1 | 404 | `/t/platforms/aip/integrations` | stale-or-external | 제품/플랫폼 관련 path처럼 보이나 단건입니다. 반복되면 current production emission 여부 확인 후보입니다. |
| 3 | 307 | `/features/demo/acp-features/17/submit-sql-export-workflow` | app-or-content | legacy demo/acp-features 경로 redirect evidence입니다. |
| 2 | 307 | `/features/demo/use-cases/17/aircraft-maintenance-ai-agent` | app-or-content | `/use-cases/17/...`로 향하는 same-origin canonical redirect evidence입니다. |
| 2 | 307 | `/ja/features/documentation/blog/17/privileged-access-management-pam` | app-or-content | locale-prefixed legacy blog path에서 `/blog/17/...`로 향하는 redirect evidence입니다. |
| 2 | 307 | `/ja/features/documentation/blog/6/integration-connection-paradigm` | app-or-content | locale-prefixed legacy blog path에서 `/blog/6/...`로 향하는 redirect evidence입니다. |
| 2 | 307 | `/features/demo/use-cases/16/dev-insight-ai-agent` | app-or-content | `/use-cases/16/...`로 향하는 same-origin canonical redirect evidence입니다. |
| 2 | 307 | `/company/about-us` | stale-path | company namespace의 upstream/external redirect evidence입니다. |
| 2 | 307 | `/solutions/acp/integrations` | stale-path | solution/integration path redirect evidence입니다. 반복되면 current link emission 여부 확인 후보입니다. |
| 2 | 307 | `/features/demo/use-cases/20/military-hr-ai-agent` | app-or-content | `/use-cases/20/...`로 향하는 same-origin canonical redirect evidence입니다. |
| 2 | 307 | `/api/og/ja` | crawler/bot | upstream `www.querypie.com`으로 보내진 redirect evidence입니다. crawler/bot 요청 가능성이 큽니다. |
| 1 | 308 | `/demo/use-cases` | canonicalization | permanent redirect evidence입니다. |

## 대표 404 / 307 / 308 샘플

| 상태 | 시각(KST) | 경로 | 메시지 요약 | deploymentId |
|---:|---|---|---|---|
| 404 | 2026-06-09 13:48:55 KST | `/wp-includes/core.php` | `[runtime-404]` WordPress exploit probe | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 13:32:29 KST | `/posts/event/3` | `[runtime-404]` Meta crawler fetch; legacy event path 단건 | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 12:31:17 KST | `/privacy-policy-en` | `[runtime-404]` legacy/stale content path 가능성 | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 11:56:54 KST | `/events/6/kansai-ai-meetup-vol-3` | message 없음; 존재하지 않는 이벤트 경로 단건 | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 11:43:06 KST | `/.well-known/traffic-advice` | `[runtime-404]` Chrome Privacy Preserving Prefetch Proxy | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 11:33:14 KST | `/wp-login.php` | `[runtime-404]` WordPress exploit probe | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 15:00:55 KST | `/features/demo/use-cases/17/aircraft-maintenance-ai-agent` | `[runtime-redirect]` same-origin use-case canonical redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 14:58:50 KST | `/features/documentation/white-paper/6/kubernetes-access-control` | `[runtime-redirect]` same-origin whitepaper canonical redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 14:44:09 KST | `/ko/features/documentation/white-paper/3/parsing-sql-query-structural-interface` | `[runtime-redirect]` external Korean legacy whitepaper path; bingbot request | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 14:43:07 KST | `/ja/features/documentation/blog/17/privileged-access-management-pam` | `[runtime-redirect]` same-origin blog canonical redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 14:26:33 KST | `/features/demo/use-cases/19/aircrew-scheduler-ai-agent` | `[runtime-redirect]` same-origin use-case canonical redirect evidence; Bytespider request | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 308 | 2026-06-09 08:44:27 KST | `/demo/use-cases` | permanent redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 Runtime Log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.
2. 404는 WordPress/plugin scanner probe, sitemap discovery, `/ip` endpoint probe가 중심입니다. scanner/probe noise는 redirect나 rewrite보다 모니터링 필터 또는 WAF 정책 검토 대상으로 보는 것이 적절합니다.
3. `/privacy-policy-en`은 이번 window에서 `3`건, `/events/6/kansai-ai-meetup-vol-3`, `/posts/event/3`, `/t/platforms/aip/integrations`는 각각 단건입니다. 다음 실행에서도 반복되면 current production emission 여부와 stale external link 가능성을 분리 확인하는 것이 안전합니다.
4. 307은 기존 redirect/canonicalization 흐름에 따른 runtime evidence가 많습니다. 이번 query는 raw `1000`행 cap에 도달했으므로 307 전체량이나 top path 순위를 authoritative metric으로 보지 않아야 합니다.
5. 이번 report는 KST 당일 15:01까지의 rolling snapshot입니다. 일중 cron 실행이 누적 갱신하므로 completed full-day metrics로 해석하지 않습니다.

## 권장 다음 조치

- 다음 3시간 cron 실행에서 같은 `Jun 9` 페이지를 갱신해 current-day window를 계속 누적 확인합니다.
- 현재 확인 범위에서는 production 5xx incident 대응이 필요하지 않습니다.
- `/privacy-policy-en`, `/events/6/kansai-ai-meetup-vol-3`, `/posts/event/3`, `/t/platforms/aip/integrations`가 계속 반복되면, 별도 경로 특정 감사에서 current production emission 여부와 외부 stale link 가능성을 분리 확인합니다.
- WordPress/plugin scanner probe 계열은 redirect-review 후보로 올리지 말고, 필요 시 Vercel Firewall/WAF 또는 monitoring post-filter 정책으로 관리합니다.
- completed full-day 수치가 필요하면 Vercel의 최근 24시간 접근 제약 때문에 별도 archival pipeline으로 사전 수집해야 합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
