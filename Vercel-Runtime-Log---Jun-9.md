# Vercel Runtime Log - Jun 9

날짜: 2026-06-09
감사 수행 시각: 2026-06-09 12:01 KST
저장소 위키: `querypie/corp-web-japan`
제품 저장소 `origin/main` 스냅샷: `2455ca5` (`feat: Add Component Name Debug page markers (#597)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-09 00:00 KST ~ 2026-06-09 12:01 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-09T00:00:00+09:00`부터 `2026-06-09T12:01:54+09:00`까지
- 실제 데이터 범위: KST 당일 시작부터 감사 시각까지의 rolling daily window입니다. 현재 환경의 최근 24시간 접근 제약 안에 포함됩니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 요약

- 현재 KST 당일 window에서 status-specific query 기준 production `5xx`가 확인되지 않았습니다.
- `--level error` query는 `0`행이었고, client-side 5xx 필터 결과는 `0`건입니다.
- Runtime-visible `404`는 `24`건, `307`은 `48`건, `308`은 `1`건 확인되었습니다.
- 404 top pattern은 `/sitemap_index.xml` `4`건, WordPress `wp-json` probe 계열, `/ip` `3`건, `/privacy-policy-en` `2`건입니다.
- 307에는 legacy/canonical redirect evidence, locale-prefixed 경로 redirect, external missing-path redirect, malformed markdown-link 형태의 외부/cached URL 가능성이 섞여 있습니다.
- 24시간 existence check는 정상적으로 로그를 반환했습니다(`50` unique rows). 따라서 이번 결과는 인증/쿼리 실패가 아니라 접근 가능한 production Runtime Log 기반 결과입니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 실행의 status-specific query는 raw rows와 dedupe 후 unique rows가 동일했고, `1000`행 cap에 도달한 query는 없습니다.
- 각 query에는 Vercel CLI progress line으로 보이는 non-JSON line이 있었으며, JSON line만 파싱했습니다.
- 24시간 existence check는 로그 접근성과 최근 status mix 확인용 sanity check이며, 아래 상태 코드별 current-day 집계에는 포함하지 않았습니다.
- Runtime Logs는 edge/static 404를 모두 포착하지 않을 수 있습니다. 아래 404 수치는 runtime-visible 404 evidence로만 해석해야 합니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 48 | runtime redirect 행이 확인됨. 반복 경로는 아래 패턴 표 참고 |
| 308 | 1 | `/demo/use-cases` permanent redirect evidence 1건 확인 |
| 404 | 24 | runtime-visible 404 행이 확인됨. sitemap discovery, WordPress/plugin probe, `/ip` probe가 주된 패턴 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 전체 `0`행, 5xx 필터 결과 `0`건 |

## 주요 404 / 리다이렉트 패턴

| 반복 | 상태 | 경로 | 분류 | 비고 |
|---:|---:|---|---|---|
| 4 | 404 | `/sitemap_index.xml` | scanner-noise | sitemap discovery probe입니다. 반복은 있으나 현재는 incident 신호보다 crawler discovery evidence로 분류합니다. |
| 4 | 404 | `/wp-json/gravitysmtp/v1/tests/mock-data` | exploit-probe | WordPress/plugin 계열 scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 3 | 404 | `/ip` | scanner-noise | IP 확인 endpoint probe로 보입니다. 제품 경로 redirect 후보로 보기는 어렵습니다. |
| 2 | 404 | `/privacy-policy-en` | stale-path | legacy/stale content path 가능성이 있습니다. 다음 실행에서도 반복되면 current emission 여부 확인 후보입니다. |
| 2 | 404 | `/wp-json/gravitysmtp/v1/config` | exploit-probe | WordPress/plugin 계열 scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 2 | 404 | `/wp-json/gravitysmtp/v1/settings` | exploit-probe | WordPress/plugin 계열 scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 2 | 404 | `/wp-json/wp/v2/settings` | exploit-probe | WordPress REST API discovery/exploit probe로 보이며 redirect-review 후보가 아닙니다. |
| 2 | 404 | `/wp-login.php` | exploit-probe | WordPress login exploit probe입니다. redirect-review 후보가 아닙니다. |
| 1 | 404 | `/.well-known/traffic-advice` | scanner-noise | Chrome Privacy Preserving Prefetch Proxy 계열 well-known discovery입니다. |
| 1 | 404 | `/events/6/kansai-ai-meetup-vol-3` | stale-path | 존재하지 않는 이벤트 경로 단건입니다. 반복 증가 시 route/link provenance 확인 후보입니다. |
| 3 | 307 | `/features/demo/acp-features/17/submit-sql-export-workflow` | app-or-content | `runtime-missing-redirect` 또는 redirect evidence입니다. crawler user agent와 `referer=null` 행이 관찰되었습니다. |
| 2 | 307 | `/api/og/ja` | crawler/bot | `runtime-missing-redirect`로 upstream `www.querypie.com`에 보내진 evidence입니다. Bytespider 계열 요청으로 보입니다. |
| 2 | 307 | `/features/demo/acp-features/10/use-web-terminal` | app-or-content | application/content 경로 redirect 또는 canonicalization evidence입니다. |
| 2 | 307 | `/features/demo/use-cases/17/aircraft-maintenance-ai-agent` | app-or-content | `/use-cases/17/...`로 향하는 same-origin canonical redirect evidence입니다. |
| 2 | 307 | `/features/demo/use-cases/17/aircraft-maintenance-ai-agent%5D(https%3A/www.querypie.ai/features/demo/use-cases/17/aircraft-maintenance-ai-agent` | malformed/stale | markdown link fragment가 path에 섞인 malformed external/cached URL 가능성이 있습니다. |
| 2 | 307 | `/features/demo/use-cases/20/military-hr-ai-agent` | app-or-content | `/use-cases/20/...`로 향하는 same-origin canonical redirect evidence입니다. |
| 2 | 307 | `/ja` | stale-path | locale-prefixed legacy/stale 경로 또는 locale redirect evidence입니다. |
| 1 | 308 | `/demo/use-cases` | canonicalization | permanent redirect evidence입니다. |
| 1 | 307 | `/resources/discover/white-paper/17/ai-autonomous-access-control` | app-or-content | legacy resource 경로 redirect evidence입니다. |
| 1 | 307 | `/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` | app-or-content | `/whitepapers/28/...`로 향하는 same-origin canonical redirect evidence입니다. |
| 1 | 307 | `/features/documentation/blog/29/ai-attack-tool-firewall-breach-data-protection` | app-or-content | `/blog/29/...`로 향하는 same-origin canonical redirect evidence입니다. |
| 1 | 307 | `/company/about-us` | stale-path | company namespace의 upstream/external redirect evidence입니다. |
| 1 | 307 | `/company/news` | stale-path | company namespace의 upstream/external redirect evidence입니다. |

## 대표 404 / 307 / 308 샘플

| 상태 | 시각(KST) | 경로 | 메시지 요약 | deploymentId |
|---:|---|---|---|---|
| 404 | 2026-06-09 11:56:54 KST | `/events/6/kansai-ai-meetup-vol-3` | message 없음; 존재하지 않는 이벤트 경로 단건 | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 11:53:04 KST | `/privacy-policy-en` | `[runtime-404]` legacy/stale content path 가능성 | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 11:43:06 KST | `/.well-known/traffic-advice` | `[runtime-404]` Chrome Privacy Preserving Prefetch Proxy | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 11:33:14 KST | `/wp-login.php` | `[runtime-404]` WordPress exploit probe | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 11:03:10 KST | `/wp-login.php` | `[runtime-404]` WordPress exploit probe | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 12:01:06 KST | `/features/demo/use-cases/20/military-hr-ai-agent` | `[runtime-redirect]` same-origin use-case canonical redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 11:55:14 KST | `/blog/8/secure-login-token-management` | blog canonical redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 11:55:14 KST | `/features/documentation/blog/8/secure-login-token-management` | `[runtime-redirect]` same-origin blog canonical redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 11:49:07 KST | `/ja/features/documentation/white-paper/19/google-agentspace-vs-querypie-mcp-pam` | `[runtime-redirect]` whitepaper canonical redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 307 | 2026-06-09 11:43:10 KST | `/features/demo/use-cases/17/aircraft-maintenance-ai-agent` | `[runtime-redirect]` same-origin use-case canonical redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 308 | 2026-06-09 08:44:27 KST | `/demo/use-cases` | permanent redirect evidence | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 Runtime Log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.
2. 404는 sitemap discovery, WordPress/plugin scanner probe, `/ip` endpoint probe가 중심입니다. scanner/probe noise는 redirect나 rewrite보다 모니터링 필터 또는 WAF 정책 검토 대상으로 보는 것이 적절합니다.
3. `/privacy-policy-en`은 이번 window에서 `2`건으로 증가했고 `/events/6/kansai-ai-meetup-vol-3`은 단건입니다. 다음 실행에서도 반복되면 current production emission 여부와 stale external link 가능성을 분리 확인하는 것이 안전합니다.
4. 307은 기존 redirect/canonicalization 흐름에 따른 runtime evidence가 많습니다. malformed markdown-link 형태의 path는 외부 캐시, bot fetch, 과거 잘못된 링크 가능성이 있으므로 반복 증가 시 현재 production HTML/sitemap emission 여부를 별도로 확인하는 것이 좋습니다.
5. 이번 report는 KST 당일 12:01까지의 rolling snapshot입니다. 일중 cron 실행이 누적 갱신하므로 completed full-day metrics로 해석하지 않습니다.

## 권장 다음 조치

- 다음 3시간 cron 실행에서 같은 `Jun 9` 페이지를 갱신해 current-day window를 계속 누적 확인합니다.
- 현재 확인 범위에서는 production 5xx incident 대응이 필요하지 않습니다.
- `/sitemap_index.xml`, `/ip`, `/privacy-policy-en`, `/events/6/kansai-ai-meetup-vol-3`, malformed markdown-link path가 계속 반복되면, 별도 경로 특정 감사에서 current production emission 여부와 외부 stale link 가능성을 분리 확인합니다.
- WordPress/plugin scanner probe 계열은 redirect-review 후보로 올리지 말고, 필요 시 Vercel Firewall/WAF 또는 monitoring post-filter 정책으로 관리합니다.
- completed full-day 수치가 필요하면 Vercel의 최근 24시간 접근 제약 때문에 별도 archival pipeline으로 사전 수집해야 합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
