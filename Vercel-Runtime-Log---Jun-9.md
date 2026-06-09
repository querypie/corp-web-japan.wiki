# Vercel Runtime Log - Jun 9

날짜: 2026-06-09
감사 수행 시각: 2026-06-09 21:07 KST
저장소 위키: `querypie/corp-web-japan`
제품 저장소 `origin/main` 스냅샷: `2084d32` (`docs: Add deployed-origin metadata OpenSpec (#603)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-09 00:00 KST ~ 2026-06-09 21:07 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-09T00:00:00+09:00`부터 `2026-06-09T21:07:29+09:00`까지
- 실제 데이터 범위: KST 당일 시작부터 감사 시각까지의 rolling daily window입니다. 현재 환경의 최근 24시간 접근 제약 안에 포함됩니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI 확인: 현재 `vercel logs --help`에서 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--level`, `--json`, `--no-branch`, `--scope` 옵션을 사용할 수 있음을 확인했습니다.

## 요약

- 현재 KST 당일 window에서 status-specific query 기준 production `5xx`가 확인되지 않았습니다.
- `--level error` query는 `0`행이었고, client-side 5xx 필터 결과도 `0`건입니다.
- Runtime-visible `404`는 `38`건, `308`은 `1`건 확인되었습니다.
- `307` query는 75초 timeout 전에 raw JSON `300`행, dedupe 후 `50` unique rows를 확보했습니다. 따라서 `307`은 전체량이 아니라 timeout/sampled evidence로 해석해야 합니다.
- 404 top pattern은 `/privacy-policy-en`, WordPress/plugin probe(`/wp-json/gravitysmtp/...`), `/sitemap_index.xml`, `/news/15/...`, `/ip`입니다.
- `/news/15/iso-42001-certification-press-release`와 `/news/15/thumbnail.png`는 stale news URL/asset 후보로 보이며, 다음 실행에서도 반복되면 current production emission 여부를 확인할 가치가 있습니다.
- 24시간 existence check는 정상적으로 로그를 반환했습니다(`50` unique rows, status mix: `307` 13건, `200` 35건, `404` 2건). 따라서 이번 결과는 인증/쿼리 실패가 아니라 접근 가능한 production Runtime Log 기반 결과입니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 실행에서 `307` status-specific query는 timeout 전 `300` raw rows / `50` unique rows만 확보했습니다. 아래 `307` 패턴은 전체 트래픽 총량이 아니라 sampled top-set입니다.
- `404`, `308`, `500`, `502`, `503`, `504`, `--level error` query는 이번 실행에서 cap에 도달하지 않았습니다.
- 각 query에는 Vercel CLI progress line으로 보이는 non-JSON line이 있을 수 있으므로 JSON line만 파싱했습니다.
- 24시간 existence check는 로그 접근성과 최근 status mix 확인용 sanity check이며, 아래 상태 코드별 current-day 집계에는 포함하지 않았습니다.
- Runtime Logs는 edge/static 404를 모두 포착하지 않을 수 있습니다. 아래 404 수치는 runtime-visible 404 evidence로만 해석해야 합니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 unique / raw 300 before timeout | runtime redirect 행이 확인됨. timeout과 dedupe plateau가 있어 전체량이 아닌 sampled evidence |
| 308 | 1 | `/demo/use-cases` permanent redirect evidence 1건 확인 |
| 404 | 38 | runtime-visible 404 행이 확인됨. scanner/probe, sitemap discovery, stale content/asset 후보가 섞임 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 전체 `0`행, 5xx 필터 결과 `0`건 |

## 주요 404 / 리다이렉트 패턴

| 반복 | 상태 | 경로 | 분류 | 비고 |
|---:|---:|---|---|---|
| 4 | 404 | `/privacy-policy-en` | stale-path | legacy/stale legal path 가능성이 있습니다. 반복 추이를 관찰할 후보입니다. |
| 4 | 404 | `/wp-json/gravitysmtp/v1/tests/mock-data` | exploit-probe | WordPress/plugin 또는 exploit scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 4 | 404 | `/sitemap_index.xml` | crawler-discovery | sitemap discovery/crawler fetch로 보입니다. 현재는 incident 신호보다 discovery evidence로 분류합니다. |
| 3 | 404 | `/news/15/thumbnail.png` | stale-content-or-asset | news 관련 stale URL/asset fetch로 보입니다. current emission 여부는 별도 확인 후보입니다. |
| 3 | 404 | `/ip` | scanner-or-stale | 일반 probe 또는 legacy 탐색 가능성이 있습니다. 반복 증가 전까지 redirect 후보로 단정하지 않습니다. |
| 2 | 404 | `/news/15/iso-42001-certification-press-release` | stale-content-or-asset | news 관련 stale URL/asset fetch로 보입니다. current emission 여부는 별도 확인 후보입니다. |
| 2 | 404 | `/.well-known/traffic-advice` | well-known-probe | well-known discovery probe입니다. 앱 링크 수정 후보로 보기는 어렵습니다. |
| 2 | 404 | `/wp-login.php` | exploit-probe | WordPress/plugin 또는 exploit scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 2 | 404 | `/wp-json/gravitysmtp/v1/settings` | exploit-probe | WordPress/plugin 또는 exploit scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 2 | 404 | `/wp-json/gravitysmtp/v1/config` | exploit-probe | WordPress/plugin 또는 exploit scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 2 | 404 | `/wp-json/wp/v2/settings` | exploit-probe | WordPress/plugin 또는 exploit scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 1 | 404 | `/assets/images/07-blog/event-thumb-2.png` | runtime-404 | runtime-visible 404 evidence입니다. 반복 여부를 계속 확인합니다. |
| 1 | 404 | `/products` | scanner-or-stale | 일반 probe 또는 legacy 탐색 가능성이 있습니다. 반복 증가 전까지 redirect 후보로 단정하지 않습니다. |
| 1 | 404 | `/terms-of-use` | stale-path | legacy/stale legal path 가능성이 있습니다. 반복 추이를 관찰할 후보입니다. |
| 1 | 404 | `/posts/event/4` | stale-content | legacy/stale content path 후보입니다. 반복 증가 시 provenance 확인이 필요합니다. |
| 1 | 404 | `/wp-includes/core.php` | exploit-probe | WordPress/plugin 또는 exploit scanner noise로 보이며 redirect-review 후보가 아닙니다. |
| 3 | 307 | `/solutions/aip/integrations` | redirect-runtime-evidence | redirect/canonicalization runtime evidence입니다. 307 query는 timeout/plateau가 있어 샘플로만 해석합니다. |
| 2 | 307 | `/ja/features/demo/acp-features/15/review-audit-logs` | redirect-runtime-evidence | redirect/canonicalization runtime evidence입니다. 307 query는 timeout/plateau가 있어 샘플로만 해석합니다. |
| 2 | 307 | `/ja/company/certifications` | redirect-runtime-evidence | redirect/canonicalization runtime evidence입니다. 307 query는 timeout/plateau가 있어 샘플로만 해석합니다. |
| 2 | 307 | `/features/documentation/blog/1/agentless-philosophy` | redirect-runtime-evidence | redirect/canonicalization runtime evidence입니다. 307 query는 timeout/plateau가 있어 샘플로만 해석합니다. |
| 2 | 307 | `/ja/features/demo/acp-features/22/use-web-editor` | redirect-runtime-evidence | redirect/canonicalization runtime evidence입니다. 307 query는 timeout/plateau가 있어 샘플로만 해석합니다. |
| 2 | 307 | `/whitepapers/25/ai-transformation-japan` | redirect-runtime-evidence | redirect/canonicalization runtime evidence입니다. 307 query는 timeout/plateau가 있어 샘플로만 해석합니다. |
| 1 | 307 | `/features/demo/acp-features/10/use-web-terminal` | redirect-runtime-evidence | redirect/canonicalization runtime evidence입니다. 307 query는 timeout/plateau가 있어 샘플로만 해석합니다. |
| 1 | 307 | `/features/documentation/blog/16/healthcare-data-security` | redirect-runtime-evidence | redirect/canonicalization runtime evidence입니다. 307 query는 timeout/plateau가 있어 샘플로만 해석합니다. |
| 1 | 308 | `/demo/use-cases` | canonicalization | permanent redirect evidence입니다. |

## 대표 404 / 307 / 308 샘플

| 상태 | 시각(KST) | 경로 | 메시지 요약 | deploymentId |
|---:|---|---|---|---|
| 307 | 2026-06-09 21:04:19 KST | `/ja/features/demo/acp-features/15/review-audit-logs` | [runtime-redirect] {"requestedPath":"/ja/features/demo/acp-features/15/review-audit-logs","redirectTarget":"https://www.querypie.com/ja/feat… | `dpl_2V6rAE8dFWSXbyK4J77Uc1CaEpTx` |
| 307 | 2026-06-09 20:56:02 KST | `/ja/company/certifications` | [runtime-redirect] {"requestedPath":"/ja/company/certifications","redirectTarget":"https://www.querypie.com/ja/company/certifications","redi… | `dpl_2V6rAE8dFWSXbyK4J77Uc1CaEpTx` |
| 307 | 2026-06-09 20:55:38 KST | `/features/documentation/blog/1/agentless-philosophy` | [runtime-redirect] {"requestedPath":"/features/documentation/blog/1/agentless-philosophy","redirectTarget":"https://querypie.ai/blog/1/agent… | `dpl_2V6rAE8dFWSXbyK4J77Uc1CaEpTx` |
| 404 | 2026-06-09 20:52:17 KST | `/assets/images/07-blog/event-thumb-2.png` | [runtime-404] {"requestedPath":"/assets/images/07-blog/event-thumb-2.png","host":"querypie.ai","referer":null,"userAgent":"Googlebot-Image/1… | `dpl_2V6rAE8dFWSXbyK4J77Uc1CaEpTx` |
| 307 | 2026-06-09 20:48:25 KST | `/features/demo/acp-features/10/use-web-terminal` | [runtime-missing-redirect] {"requestedPath":"/features/demo/acp-features/10/use-web-terminal","redirectTarget":"https://www.querypie.com/fea… | `dpl_2V6rAE8dFWSXbyK4J77Uc1CaEpTx` |
| 307 | 2026-06-09 20:46:40 KST | `/solutions/aip/integrations` | [runtime-redirect] {"requestedPath":"/solutions/aip/integrations","redirectTarget":"https://querypie.ai/platforms/aip/integrations?category=… | `dpl_2V6rAE8dFWSXbyK4J77Uc1CaEpTx` |
| 307 | 2026-06-09 20:45:30 KST | `/features/documentation/blog/16/healthcare-data-security` | [runtime-redirect] {"requestedPath":"/features/documentation/blog/16/healthcare-data-security","redirectTarget":"https://querypie.ai/blog/16… | `dpl_2V6rAE8dFWSXbyK4J77Uc1CaEpTx` |
| 404 | 2026-06-09 20:19:11 KST | `/products` | [runtime-404] {"requestedPath":"/products","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; Googlebot/2.1; +http://… | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 19:40:08 KST | `/news/15/thumbnail.png` | (message 없음) | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 19:40:08 KST | `/news/15/iso-42001-certification-press-release` | (message 없음) | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 19:39:28 KST | `/news/15/iso-42001-certification-press-release` | (message 없음) | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 404 | 2026-06-09 19:39:12 KST | `/news/15/thumbnail.png` | (message 없음) | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 308 | 2026-06-09 08:44:27 KST | `/demo/use-cases` | (message 없음) | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 Runtime Log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.
2. 404는 WordPress/plugin scanner probe, sitemap discovery, stale news/legal path 후보가 섞여 있습니다. scanner/probe noise는 redirect나 rewrite보다 모니터링 필터 또는 WAF 정책 검토 대상으로 보는 것이 적절합니다.
3. `/news/15/iso-42001-certification-press-release`와 `/news/15/thumbnail.png`는 news publication/asset 관련 stale fetch 후보입니다. 반복되면 current production HTML/sitemap emission 여부를 확인하는 것이 안전합니다.
4. `/privacy-policy-en`, `/products`, `/terms-of-use`, `/posts/event/4` 같은 경로는 stale external/bookmark/crawler 가능성이 있으며, 이번 snapshot만으로 redirect 추가를 권장하지는 않습니다.
5. 307은 기존 redirect/canonicalization 흐름에 따른 runtime evidence가 많습니다. 이번 query는 timeout/plateau가 있었으므로 307 전체량이나 top path 순위를 authoritative metric으로 보지 않아야 합니다.
6. 이번 report는 KST 당일 21:07까지의 rolling snapshot입니다. 일중 cron 실행이 누적 갱신하므로 completed full-day metrics로 해석하지 않습니다.

## 권장 다음 조치

- 다음 3시간 cron 실행에서 같은 `Jun 9` 페이지를 갱신해 current-day window를 계속 누적 확인합니다.
- 현재 확인 범위에서는 production 5xx incident 대응이 필요하지 않습니다.
- `/news/15/iso-42001-certification-press-release`, `/news/15/thumbnail.png`, `/privacy-policy-en`이 계속 반복되면, 별도 경로 특정 감사에서 current production emission 여부와 외부 stale link 가능성을 분리 확인합니다.
- WordPress/plugin scanner probe 계열은 redirect-review 후보로 올리지 말고, 필요 시 Vercel Firewall/WAF 또는 monitoring post-filter 정책으로 관리합니다.
- completed full-day 수치가 필요하면 Vercel의 최근 24시간 접근 제약 때문에 별도 archival pipeline으로 사전 수집해야 합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
