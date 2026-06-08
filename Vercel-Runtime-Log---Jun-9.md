# Vercel Runtime Log - Jun 9

날짜: 2026-06-09
감사 수행 시각: 2026-06-09 06:02 KST
저장소 위키: `querypie/corp-web-japan`
제품 저장소 `origin/main` 스냅샷: `2455ca5` (`feat: Add Component Name Debug page markers (#597)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-09 00:00 KST ~ 2026-06-09 06:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-09T00:00:00+09:00`부터 `2026-06-09T06:02:04+09:00`까지
- 실제 데이터 범위: KST 당일 시작부터 감사 시각까지의 rolling daily window입니다. 현재 환경의 최근 24시간 접근 제약 안에 포함됩니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 요약

- 현재 KST 당일 window에서 status-specific query 기준 production `5xx`가 확인되지 않았습니다.
- `--level error` query는 `0`행이었고, client-side 5xx 필터 결과는 `0`건입니다.
- Runtime-visible `404`는 `11`건, `307`은 `29`건, `308`은 `0`건 확인되었습니다.
- 404 top pattern은 `/sitemap_index.xml` 4건, WordPress `wp-json` probe 계열 5건, `/t/platforms/aip/integrations` 1건, `/privacy-policy-en` 1건입니다.
- 307에는 legacy/canonical redirect evidence와 id-only whitepaper redirect, malformed markdown-link 형태의 외부/cached URL 가능성이 섞여 있습니다.
- 24시간 existence check는 정상적으로 로그를 반환했습니다(`50` unique rows: 200 45건, 307 5건). 따라서 이번 결과는 인증/쿼리 실패가 아니라 접근 가능한 production Runtime Log 기반 결과입니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 실행의 status-specific query는 raw rows와 dedupe 후 unique rows가 동일했고, `1000`행 cap에 도달한 query는 없습니다.
- 24시간 existence check는 로그 접근성과 최근 status mix 확인용 sanity check이며, 아래 상태 코드별 current-day 집계에는 포함하지 않았습니다.
- Runtime Logs는 edge/static 404를 모두 포착하지 않을 수 있습니다. 아래 404 수치는 runtime-visible 404 evidence로만 해석해야 합니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 29 | runtime redirect 행이 확인됨. 반복 경로는 아래 패턴 표 참고 |
| 308 | 0 | current-day window에서 확인된 permanent redirect 행 없음 |
| 404 | 11 | runtime-visible 404 행이 확인됨. sitemap discovery와 scanner/bot probe가 주된 패턴 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 전체 `0`행, 5xx 필터 결과 `0`건 |

## 주요 404 / 리다이렉트 패턴

| 반복 | 상태 | 경로 | 분류 | 비고 |
|---:|---:|---|---|---|
| 4 | 404 | `/sitemap_index.xml` | scanner-noise | sitemap discovery probe입니다. 반복은 있으나 현재는 incident 신호보다 crawler discovery evidence로 분류합니다. |
| 2 | 404 | `/wp-json/gravitysmtp/v1/tests/mock-data` | exploit-probe | WordPress/plugin 계열 scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 1 | 404 | `/t/platforms/aip/integrations` | app-or-content | bot/crawler가 요청한 비정상 prefix 경로입니다. 현재는 단건 action-review evidence입니다. |
| 1 | 404 | `/wp-json/gravitysmtp/v1/config` | exploit-probe | WordPress/plugin 계열 scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 1 | 404 | `/wp-json/gravitysmtp/v1/settings` | exploit-probe | WordPress/plugin 계열 scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 1 | 404 | `/wp-json/wp/v2/settings` | exploit-probe | WordPress/plugin 계열 scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 1 | 404 | `/privacy-policy-en` | app-or-content | legacy/stale content path 가능성이 있습니다. 반복 증가 시 current emission 여부 확인 후보입니다. |
| 2 | 307 | `/features/demo/acp-features/10/use-web-terminal` | app-or-content | application/content 경로 redirect 또는 canonicalization evidence입니다. |
| 2 | 307 | `/features/demo/acp-features/17/submit-sql-export-workflow` | app-or-content | application/content 경로 redirect 또는 canonicalization evidence입니다. |
| 2 | 307 | `/ja` | app-or-content | locale-prefixed legacy/stale 경로 또는 locale redirect evidence입니다. |
| 2 | 307 | `/features/demo/use-cases/17/aircraft-maintenance-ai-agent%5D(https%3A/www.querypie.ai/features/demo/use-cases/17/aircraft-maintenance-ai-agent` | app-or-content | markdown link fragment가 path에 섞인 malformed external/cached URL 가능성이 있습니다. |
| 1 | 307 | `/solutions/aip/integrations` | app-or-content | application/content 경로 redirect 또는 canonicalization evidence입니다. |
| 1 | 307 | `/features/demo/webinars/5/ztna-security-prisma-access` | app-or-content | application/content 경로 redirect 또는 canonicalization evidence입니다. |
| 1 | 307 | `/company/certifications` | app-or-content | application/content 경로 redirect 또는 canonicalization evidence입니다. |
| 1 | 307 | `/whitepapers/28` | app-or-content | id-only whitepaper 경로의 canonical redirect evidence입니다. |
| 1 | 307 | `/solutions/aip/usage-based-llm` | app-or-content | application/content 경로 redirect 또는 canonicalization evidence입니다. |
| 1 | 307 | `/ja/features/documentation/blog/19/optimize-ec2-costs` | app-or-content | locale-prefixed legacy/stale 경로 또는 locale redirect evidence입니다. |
| 1 | 307 | `/whitepapers/20` | app-or-content | id-only whitepaper 경로의 canonical redirect evidence입니다. |
| 1 | 307 | `/features/documentation/white-paper/23/rag-security-querypie-builds-the-bridge` | app-or-content | application/content 경로 redirect 또는 canonicalization evidence입니다. |

## 대표 404 / 307 샘플

| 상태 | 시각(KST) | 경로 | 메시지 요약 | deploymentId |
|---:|---|---|---|---|
| 404 | 2026-06-09 04:00:39 KST | `/t/platforms/aip/integrations` | [runtime-404] referer=null 기반 runtime-visible 404 evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 01:44:04 KST | `/wp-json/gravitysmtp/v1/config` | [runtime-404] referer=null 기반 runtime-visible 404 evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 01:44:04 KST | `/wp-json/gravitysmtp/v1/settings` | [runtime-404] referer=null 기반 runtime-visible 404 evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 01:44:04 KST | `/wp-json/wp/v2/settings` | [runtime-404] referer=null 기반 runtime-visible 404 evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 01:44:04 KST | `/wp-json/gravitysmtp/v1/tests/mock-data` | [runtime-404] referer=null 기반 runtime-visible 404 evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 01:44:04 KST | `/wp-json/gravitysmtp/v1/tests/mock-data` | [runtime-404] referer=null 기반 runtime-visible 404 evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 01:29:24 KST | `/privacy-policy-en` | [runtime-404] referer=null 기반 runtime-visible 404 evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 00:22:48 KST | `/sitemap_index.xml` | [runtime-404] referer=null 기반 runtime-visible 404 evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 05:55:29 KST | `/solutions/aip/integrations` | [runtime-redirect] canonical redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 05:38:52 KST | `/features/demo/webinars/5/ztna-security-prisma-access` | runtime redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 05:26:24 KST | `/company/certifications` | [runtime-missing-redirect] redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 05:12:55 KST | `/whitepapers/28` | runtime redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 05:11:53 KST | `/solutions/aip/usage-based-llm` | [runtime-missing-redirect] redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 04:33:53 KST | `/ja/features/documentation/blog/19/optimize-ec2-costs` | [runtime-redirect] canonical redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 Runtime Log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.
2. 404는 `/sitemap_index.xml` discovery, WordPress/plugin scanner probe, bot이 요청한 비정상 prefix 경로가 중심입니다. scanner/probe noise는 redirect나 rewrite보다 모니터링 필터 또는 WAF 정책 검토 대상으로 보는 것이 적절합니다.
3. 307은 기존 redirect/canonicalization 흐름에 따른 runtime evidence로 보입니다. malformed markdown-link 형태의 path는 외부 캐시, bot fetch, 과거 잘못된 링크 가능성이 있으므로 반복 증가 시 현재 production HTML/sitemap emission 여부를 별도로 확인하는 것이 좋습니다.
4. 이번 report는 KST 당일 06:02까지의 rolling snapshot입니다. 일중 cron 실행이 누적 갱신하므로 completed full-day metrics로 해석하지 않습니다.

## 권장 다음 조치

- 다음 3시간 cron 실행에서 같은 `Jun 9` 페이지를 갱신해 current-day window를 계속 누적 확인합니다.
- 현재 확인 범위에서는 production 5xx incident 대응이 필요하지 않습니다.
- `/sitemap_index.xml`, `/privacy-policy-en`, malformed markdown-link path가 계속 반복되면, 별도 경로 특정 감사에서 current production emission 여부와 외부 stale link 가능성을 분리 확인합니다.
- WordPress/plugin scanner probe 계열은 redirect-review 후보로 올리지 말고, 필요 시 Vercel Firewall/WAF 또는 monitoring post-filter 정책으로 관리합니다.
- completed full-day 수치가 필요하면 Vercel의 최근 24시간 접근 제약 때문에 별도 archival pipeline으로 사전 수집해야 합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
