# Vercel Runtime Log - Jun 10

날짜: 2026-06-10
감사 수행 시각: 2026-06-10 21:02 KST
저장소 위키: `querypie/corp-web-japan`
제품 저장소 `origin/main` 스냅샷: `57e317c` (`[Webinar] AI Agent Webinar hosted by AIR Corp (2026-06-18) (#606)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-10 00:00 KST ~ 2026-06-10 21:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-10T00:00:00+09:00`부터 `2026-06-10T21:02:03+09:00`까지
- 실제 데이터 범위: KST 당일 시작부터 감사 시각까지의 rolling daily window입니다. 현재 환경의 최근 24시간 접근 제약 안에 포함됩니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI 확인: 현재 `vercel logs --help`에서 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--level`, `--json`, `--no-branch`, `--scope` 옵션을 사용할 수 있음을 확인했습니다.

## 요약

- 현재 KST 당일 window에서 production 5xx Runtime Log는 확인되지 않았습니다.
- direct `500`/`502`/`503`/`504` status query는 모두 `0`행이었고, `--level error` client-side 5xx 필터도 `0`건입니다.
- runtime-visible `404`는 raw JSON line `1000`개가 반환됐지만 dedupe 후 `50` unique row로 수렴했습니다. 따라서 `50`은 exact total이 아니라 sampled/capped evidence입니다.
- runtime-visible `307`도 raw JSON line `1000`개가 반환됐지만 dedupe 후 `50` unique row로 수렴했습니다. 주로 legacy/canonical redirect evidence입니다.
- runtime-visible `308`은 `/demo/use-cases` 1건이 확인됐으며 trailing-slash canonicalization으로 보입니다.
- 이번 run의 `404` top-set에서 가장 반복된 경로는 `/events/29-air-company-ai-agent-build-knowledge-base-webinar`와 `/events/29/air-company-ai-agent-build-knowledge-base-webinar`입니다. 수동 확인 결과 canonical `/events/29/air-company-ai-agent-build-knowledge-base-webinar`는 현재 `200`, `/events/29`는 canonical URL로 `307`, id와 slug가 붙은 malformed `/events/29-air-company-ai-agent-build-knowledge-base-webinar`는 `404`입니다.
- 24시간 existence check는 정상적으로 로그를 반환했습니다(`50` unique rows, status mix: `200` 45건, `307` 5건). 따라서 이번 결과는 인증/쿼리 실패가 아니라 current-day production Runtime Log evidence입니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- `307` status-specific query는 `--limit 1000`으로 실행했고 raw JSON line `1000`개를 받았지만 dedupe 후 `50` unique row만 남았습니다. 이는 exact total이 아니라 sampled top-set/capped evidence로 해석합니다.
- `404` status-specific query도 `--limit 1000`으로 실행했고 raw JSON line `1000`개를 받았지만 dedupe 후 `50` unique row만 남았습니다. 이는 exact total이 아니라 sampled top-set/capped evidence로 해석합니다.
- 각 query에는 Vercel CLI progress line으로 보이는 non-JSON line이 있을 수 있으므로 JSON line만 파싱했습니다.
- 24시간 existence check는 로그 접근성과 최근 status mix 확인용 sanity check이며, 아래 상태 코드별 current-day 집계에는 포함하지 않았습니다.
- Runtime Logs는 edge/static 404를 모두 포착하지 않을 수 있습니다. 아래 404 수치는 runtime-visible 404 evidence로만 해석해야 합니다.
- 이번 run의 수동 live check는 로그 수집 후 2026-06-10 21:05 KST에 실행했으며, log-derived counts에는 포함되지 않습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 | raw 1000 rows가 dedupe 후 50개 top-set으로 수렴하여 sampled/capped evidence로 해석 |
| 308 | 1 | `/demo/use-cases` trailing-slash canonicalization sample |
| 404 | 50 | raw 1000 rows가 dedupe 후 50개 top-set으로 수렴; event malformed/stale path, WordPress/API probe, debug/PHP probe가 혼재 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 전체 0행, client-side 5xx 필터 결과 0건 |

## 주요 404 / 리다이렉트 패턴

| 반복 | 상태 | 경로 | 분류 | 비고 |
|---:|---:|---|---|---|
| 15 | 404 | `/events/29-air-company-ai-agent-build-knowledge-base-webinar` | malformed/stale event URL | id와 slug 사이 `/`가 없는 형태입니다. 현재 live 확인에서도 `404`이며 redirect 후보로 볼 수 있지만, 우선 current in-site emission 여부 확인이 필요합니다. |
| 6 | 404 | `/events/29/air-company-ai-agent-build-knowledge-base-webinar` | event canonical route로 보이는 sampled 404 | 로그 window 초반 deployment에서는 404였으나, 21:05 KST live check에서는 현재 `200`입니다. 이후 deployment에서 해결됐거나 window 내 stale/cached traffic일 가능성이 있습니다. |
| 2 | 404 | `/events/29` | event id-only entry URL | 21:05 KST live check에서는 canonical `/events/29/air-company-ai-agent-build-knowledge-base-webinar`로 `307`입니다. |
| 2 | 404 | `/wp-json/gravitysmtp/v1/tests/mock-data` | scanner-noise | WordPress plugin probe로 보이며 redirect-review 후보 아님 |
| 1+ | 404 | `/wp-json/wp/v2/settings`, `/wp-json/gravitysmtp/v1/settings`, `/wp-json/gravitysmtp/v1/config` | scanner-noise | WordPress/API discovery probe |
| 2 | 404 | `/.DS_Store` | scanner/probe | macOS metadata discovery probe 성격; redirect 대상 아님 |
| 2 | 404 | `/web.config` | scanner/probe | config discovery probe; redirect 대상 아님 |
| 2 | 404 | `/web/app_dev.php`, `/app_dev.php/_profiler`, `/app_dev.php`, `/test.php`, `/php_info.php`, `/php-info.php` | exploit/config probe | PHP/Symfony debug 또는 phpinfo probe; redirect 대상 아님 |
| 2 | 404 | `/web/debug`, `/debug/test` | exploit/config probe | debug endpoint probe; redirect 대상 아님 |
| 1 | 404 | `/posts/event/3` | stale-path / crawler unfurl | `meta-externalagent` 직접 요청. legacy `/posts/event/*` 계열로 보입니다. |
| 1 | 404 | `/%EB%A1%9C` | malformed/unfurl | Slackbot unfurl 요청. 경로 일부만 인코딩된 malformed URL로 보입니다. |
| 5 | 307 | `/solutions/acp/integrations` | redirect | legacy/canonical redirect sampled evidence |
| 3 | 307 | `/solutions/aip/integrations` | redirect | legacy/canonical redirect sampled evidence |
| 2 | 307 | `/features/documentation/white-paper/18/uncovering-mcp-security` | redirect | local whitepaper canonical route redirect sampled evidence |
| 2 | 307 | `/ja/solutions/acp/integrations` | redirect | locale-prefixed external/canonical redirect sampled evidence |
| 2 | 307 | `/ja` | redirect | locale root redirect sampled evidence |
| 2 | 307 | `/solutions/aip/usage-based-llm` | redirect | legacy/canonical redirect sampled evidence |
| 1 | 308 | `/demo/use-cases` | redirect | trailing-slash canonicalization sample |

## 대표 404 / 307 / 308 샘플

| 상태 | 시각(KST) | 경로 | 메시지 요약 | deploymentId |
|---:|---|---|---|---|
| 404 | 2026-06-10 18:34:35 | `/posts/event/3` | `[runtime-404] {"requestedPath":"/posts/event/3","host":"querypie.ai","referer":null,"userAgent":"meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/crawler)"}` | `dpl_e2T4wQUUF6zNMjk4o5B2RWXZBrkG` |
| 404 | 2026-06-10 18:11:26 | `/%EB%A1%9C` | `[runtime-404] {"requestedPath":"/%EB%A1%9C","host":"querypie.ai","referer":null,"userAgent":"Slackbot-LinkExpanding 1.0 (+https://api.slack.com/robots)"}` | `dpl_e2T4wQUUF6zNMjk4o5B2RWXZBrkG` |
| 404 | 2026-06-10 17:58:46 | `/wp-json/gravitysmtp/v1/tests/mock-data` | `[runtime-404] {"requestedPath":"/wp-json/gravitysmtp/v1/tests/mock-data","host":"querypie.ai","referer":"https://www.querypie.ai/wp-json/gravitysmtp/v1/tests/mock-data?page=gravitysmtp-settings",...}` | `dpl_e2T4wQUUF6zNMjk4o5B2RWXZBrkG` |
| 404 | 2026-06-10 17:47:30 | `/events/29-air-company-ai-agent-build-knowledge-base-webinar` | Vercel Runtime Log row는 404 status를 반환했으나 message body는 비어 있음 | `dpl_e2T4wQUUF6zNMjk4o5B2RWXZBrkG` |
| 404 | 2026-06-10 17:45:06 | `/events/29/air-company-ai-agent-build-knowledge-base-webinar` | Vercel Runtime Log row는 404 status를 반환했으나 message body는 비어 있음 | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 20:30:53 | `/features/documentation/white-paper/18/uncovering-mcp-security` | `[runtime-redirect] {"requestedPath":"/features/documentation/white-paper/18/uncovering-mcp-security","redirectTarget":"https://querypie.ai/whitepapers/18/uncovering-mcp-security",...}` | `dpl_e2T4wQUUF6zNMjk4o5B2RWXZBrkG` |
| 307 | 2026-06-10 19:39:25 | `/features/demo/acp-features/16/connect-database-querypie-agent` | `[runtime-missing-redirect] {"requestedPath":"/features/demo/acp-features/16/connect-database-querypie-agent","redirectTarget":"https://www.querypie.com/features/demo/acp-features/16/connect-database-querypie-agent",...}` | `dpl_e2T4wQUUF6zNMjk4o5B2RWXZBrkG` |
| 307 | 2026-06-10 19:37:05 | `/ja/features/documentation/blog/2/querypie-cracking-global-markets` | `[runtime-redirect] {"requestedPath":"/ja/features/documentation/blog/2/querypie-cracking-global-markets","redirectTarget":"https://querypie.ai/blog/2/querypie-cracking-global-markets",...}` | `dpl_e2T4wQUUF6zNMjk4o5B2RWXZBrkG` |
| 308 | 2026-06-10 16:28:29 | `/demo/use-cases` | Vercel Runtime Log row는 308 status를 반환했으나 message body는 비어 있음 | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 수동 live check

로그 수집 후 2026-06-10 21:05 KST에 반복 event 경로를 redirect follow 없이 `HEAD`로 확인했습니다. 이 확인 요청은 위 log-derived counts 이후에 발생한 별도 검증입니다.

| 경로 | 확인 결과 | 비고 |
|---|---:|---|
| `/events/29` | 307 | `location: /events/29/air-company-ai-agent-build-knowledge-base-webinar`, `x-matched-path: /events/[id]` |
| `/events/29/air-company-ai-agent-build-knowledge-base-webinar` | 200 | 현재 canonical event detail route는 정상 응답 |
| `/events/29-air-company-ai-agent-build-knowledge-base-webinar` | 404 | id와 slug 사이 slash가 없는 malformed path는 현재도 404 |

## 운영적 해석

1. 5xx나 error-level runtime exception evidence는 없습니다. 현재 snapshot 기준으로 production runtime 장애 신호는 낮습니다.
2. `307`은 대부분 의도된 legacy/canonical redirect evidence로 보입니다. 다만 Vercel CLI가 1000 raw rows를 50 unique row로 반복 반환했으므로 exact redirect volume으로 해석하지 않습니다.
3. `308`은 `/demo/use-cases` 1건이며 trailing-slash canonicalization으로 보입니다.
4. `404` 중 WordPress/API/PHP/debug/config probe 계열은 scanner noise로 보며 redirect 규칙으로 처리할 대상이 아닙니다.
5. `/events/29/air-company-ai-agent-build-knowledge-base-webinar`는 current live check에서 `200`이므로 현재 production의 canonical event detail은 살아 있습니다. 로그의 404는 이전 deployment 시점, stale/cached request, 또는 deploy 전후 전환 window evidence일 가능성이 있습니다.
6. `/events/29-air-company-ai-agent-build-knowledge-base-webinar`는 현재도 404인 malformed event URL입니다. 반복이 계속되면 현재 HTML/sitemap/외부 게시물에서 이 잘못된 형태가 방출되는지 확인한 뒤 redirect 정책 여부를 판단하는 것이 좋습니다.

## 권장 다음 조치

- 5xx 관련 즉시 조치는 필요 없어 보입니다. 다음 cron run에서 same-day page를 계속 갱신해 누적 변화를 확인합니다.
- scanner/probe 계열 404는 redirect 규칙으로 처리하지 말고, 런타임 로그 노이즈 저감이 목표일 때만 Vercel Firewall/WAF deny/challenge 후보로 검토합니다.
- `/events/29-air-company-ai-agent-build-knowledge-base-webinar`가 다음 run에서도 반복되면 current production HTML, sitemap, SNS/외부 게시 링크에서 slash 없는 event URL이 생성되는지 별도 확인합니다.
- `/events/29/air-company-ai-agent-build-knowledge-base-webinar` canonical route는 현재 live `200`이므로, 같은 404가 이후 window에 재발하는지 deployment ID와 함께 관찰합니다.
- 2026-06-10 24:00 KST 이후 완료된 당일 전체 데이터가 필요하다면, 이 cron은 접근 가능한 24h window 안에서만 동작하므로 별도의 지속 수집 파이프라인이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
