# Vercel Runtime Log - Jun 10

날짜: 2026-06-10
감사 수행 시각: 2026-06-10 15:01 KST
저장소 위키: `querypie/corp-web-japan`
제품 저장소 `origin/main` 스냅샷: `57e317c` (`[Webinar] AI Agent Webinar hosted by AIR Corp (2026-06-18) (#606)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-10 00:00 KST ~ 2026-06-10 15:01 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-10T00:00:00+09:00`부터 `2026-06-10T15:01:07+09:00`까지
- 실제 데이터 범위: KST 당일 시작부터 감사 시각까지의 rolling daily window입니다. 현재 환경의 최근 24시간 접근 제약 안에 포함됩니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI 확인: 현재 `vercel logs --help`에서 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--level`, `--json`, `--no-branch`, `--scope` 옵션을 사용할 수 있음을 확인했습니다.

## 요약

- 현재 KST 당일 window에서 production 5xx Runtime Log는 확인되지 않았습니다.
- direct `500`/`502`/`503`/`504` status query는 모두 `0`행이었고, `--level error` client-side 5xx 필터도 `0`건입니다.
- runtime-visible `404`는 raw JSON line `1000`개가 반환됐지만 dedupe 후 `50` unique row로 수렴했습니다. 따라서 `50`은 exact total이 아니라 sampled/capped evidence입니다.
- runtime-visible `307`도 raw JSON line `1000`개가 반환됐지만 dedupe 후 `50` unique row로 수렴했습니다. `/solutions/aip/integrations`, `/solutions/aip/usage-based-llm`, `/company/news`, `/ja/platform/ai/aip/mcp-gateway`, legacy documentation/demo route redirect 샘플이 주로 보입니다.
- `404`의 주요 패턴은 `/.well-known/traffic-advice`, `/ip`, legacy image `/assets/images/07-blog/event-thumb-6.png`, malformed `/jahttps%3A/...`, 그리고 `/events/_next/static/chunks/*` stale chunk 계열입니다.
- `/events/_next/static/chunks/*` 샘플은 12:04 KST의 curl 검증 요청과 11:30 KST의 `referer: http://querypie.ai`가 섞여 있어, 일부는 이전 수동 검증 트래픽이고 일부는 stale client/HTML/chunk reference 가능성이 있습니다.
- 24시간 existence check는 정상적으로 로그를 반환했습니다(`50` unique rows, status mix: `200` 50건). 따라서 이번 결과는 인증/쿼리 실패가 아니라 current-day production Runtime Log evidence입니다.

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
- 이번 run의 수동 live check는 로그 수집 후 2026-06-10 15:04 KST에 실행했으며, log-derived counts에는 포함되지 않습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 | raw 1000 rows가 dedupe 후 50개 top-set으로 수렴하여 sampled/capped evidence로 해석 |
| 308 | 0 | 확인된 행 없음 |
| 404 | 50 | raw 1000 rows가 dedupe 후 50개 top-set으로 수렴; scanner/probe, malformed URL, legacy asset, stale chunk 샘플이 혼재 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 전체 0행, client-side 5xx 필터 결과 0건 |

## 주요 404 / 리다이렉트 패턴

| 반복 | 상태 | 경로 | 분류 | 비고 |
|---:|---:|---|---|---|
| 5 | 404 | `/.well-known/traffic-advice` | browser/platform discovery probe | platform discovery probe로 보이며 redirect-review 후보 아님 |
| 4 | 404 | `/ip` | scanner/probe 또는 diagnostic path | referrer 없는 반복 요청; 현재 앱 route가 아니며 redirect 후보로 보기 어려움 |
| 4 | 404 | `/assets/images/07-blog/event-thumb-6.png` | legacy/static-asset | legacy image reference 성격; 반복 추세가 커지면 current HTML/sitemap emission 확인 후보 |
| 4 | 404 | `/jahttps%3A/www.querypie.com/resources/discover/white-paper/16` | malformed external/cached URL | `ja` prefix와 encoded upstream URL이 붙은 malformed 요청; current in-site emission 증거는 없음 |
| 3 | 404 | `/events/_next/static/chunks/11r_e6mj7w325.js` | stale application asset / verification traffic mixed | 12:04 KST curl 검증 요청과 11:30 KST referer 포함 요청이 혼재; 다음 run에서 자체 검증 제외 후 지속 여부 확인 필요 |
| 2 | 404 | `/events/_next/static/chunks/12c~8ghi75t8x.js` | stale application asset | `/events` 아래 `_next/static/chunks` 요청; stale chunk family로 묶어 관찰 필요 |
| 2 | 404 | `/events/_next/static/chunks/turbopack-0dcspnq0iqhd9.js` | stale application asset | stale chunk family로 묶어 관찰 필요 |
| 2 | 404 | `/events/_next/static/chunks/0ndo9gs9bq1e1.js` | stale application asset | stale chunk family로 묶어 관찰 필요 |
| 2 | 404 | `/events/_next/static/chunks/0wad4l9oy4f69.js` | stale application asset | stale chunk family로 묶어 관찰 필요 |
| 2 | 404 | `/events/_next/static/chunks/0qh~u7hwml0bg.js` | stale application asset | stale chunk family로 묶어 관찰 필요 |
| 1+ | 404 | `/*.php`, `/wp-*` | exploit-probe | WordPress/PHP scanner noise로 보이며 redirect 대상 아님 |
| 4 | 307 | `/solutions/aip/integrations` | redirect | `/platforms/aip/integrations` canonical redirect sampled evidence |
| 3 | 307 | `/solutions/aip/usage-based-llm` | redirect | upstream QueryPie route로 보내는 legacy solution redirect sampled evidence |
| 3 | 307 | `/company/news` | redirect | legacy company/news redirect sampled evidence |
| 3 | 307 | `/ja/platform/ai/aip/mcp-gateway` | redirect | external canonical redirect sampled evidence |
| 2 | 307 | `/features/documentation/white-paper/6/kubernetes-access-control` | redirect | local whitepaper canonical route로 보내는 legacy documentation redirect sampled evidence |
| 1+ | 307 | `/features/documentation/*`, `/features/demo/*`, `/events/*` | redirect | legacy documentation/demo/event 경로 redirect sampled evidence |

## 대표 404 / 307 / 308 샘플

| 상태 | 시각(KST) | 경로 | 메시지 요약 | deploymentId |
|---:|---|---|---|---|
| 404 | 2026-06-10 12:47:07 | `/ip` | `[runtime-404] {"requestedPath":"/ip","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)..."}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 12:04:39 | `/events/_next/static/chunks/11r_e6mj7w325.js` | `[runtime-404] {"requestedPath":"/events/_next/static/chunks/11r_e6mj7w325.js","host":"querypie.ai","referer":null,"userAgent":"curl/8.7.1"}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 12:04:39 | `/.well-known/traffic-advice` | `[runtime-404] {"requestedPath":"/.well-known/traffic-advice","host":"querypie.ai","referer":null,"userAgent":"curl/8.7.1"}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 12:04:38 | `/assets/images/07-blog/event-thumb-6.png` | `[runtime-404] {"requestedPath":"/assets/images/07-blog/event-thumb-6.png","host":"querypie.ai","referer":null,"userAgent":"curl/8.7.1"}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 12:04:38 | `/jahttps%3A/www.querypie.com/resources/discover/white-paper/16` | `[runtime-404] {"requestedPath":"/jahttps%3A/www.querypie.com/resources/discover/white-paper/16","host":"querypie.ai","referer":null,"userAgent":"curl/8.7.1"}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 11:30:32 | `/events/_next/static/chunks/12c~8ghi75t8x.js` | `[runtime-404] {"requestedPath":"/events/_next/static/chunks/12c~8ghi75t8x.js","host":"querypie.ai","referer":"http://querypie.ai",...}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 14:59:14 | `/ja` | `[runtime-redirect] {"requestedPath":"/ja","redirectTarget":"https://querypie.ai/","redirectScope":"same-origin","statusCode":307,...}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 14:50:59 | `/events/17` | Vercel Runtime Log row는 307 status를 반환했으나 message body는 비어 있음 | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 14:47:26 | `/solutions/acp` | `[runtime-missing-redirect] {"requestedPath":"/solutions/acp","redirectTarget":"https://www.querypie.com/solutions/acp","redirectScope":"external",...}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 수동 live check

로그 수집 후 2026-06-10 15:04 KST에 대표 경로를 redirect follow 없이 `HEAD`로 확인했습니다. 이 확인 요청은 위 log-derived counts 이후에 발생한 별도 검증입니다.

| 경로 | 확인 결과 | 비고 |
|---|---:|---|
| `/solutions/aip/integrations` | 307 | `location: https://querypie.ai/platforms/aip/integrations`, `x-matched-path: /solutions/aip/integrations` |
| `/.well-known/traffic-advice` | 404 | `x-matched-path: /[...missing]`; platform discovery probe는 현재도 404 |
| `/ip` | 404 | `x-matched-path: /[...missing]`; diagnostic/probe path는 현재도 404 |
| `/assets/images/07-blog/event-thumb-6.png` | 404 | `x-matched-path: /[...missing]`; legacy/static asset 요청은 현재도 404 |
| `/jahttps%3A/www.querypie.com/resources/discover/white-paper/16` | 404 | `x-matched-path: /[...missing]`; malformed URL은 현재도 404 |
| `/events/_next/static/chunks/11r_e6mj7w325.js` | 404 | `x-matched-path: /[...missing]`; sampled stale chunk path는 현재도 404 |

## 운영적 해석

1. 5xx나 error-level runtime exception evidence는 없습니다. 현재 snapshot 기준으로 production runtime 장애 신호는 낮습니다.
2. `307`은 대부분 의도된 legacy/canonical redirect evidence로 보입니다. 다만 Vercel CLI가 1000 raw rows를 50 unique row로 반복 반환했으므로 exact redirect volume으로 해석하지 않습니다.
3. `404` 중 scanner/probe와 malformed external/cached 요청은 redirect 규칙으로 처리할 대상이 아닙니다.
4. `/events/_next/static/chunks/*` 404는 이전 수동 검증 트래픽으로 보이는 `curl/8.7.1` 행과 실제 stale client/HTML 가능성이 있는 `referer: http://querypie.ai` 행이 섞여 있습니다. 다음 run에서는 15:04 KST 이후 자체 검증 트래픽을 구분해 지속 여부를 확인하는 것이 좋습니다.
5. `/assets/images/07-blog/event-thumb-6.png` 및 유사 legacy image 경로는 crawler 또는 오래된 content reference 가능성이 있습니다. 반복 추세가 커지면 current production HTML/sitemap에서 여전히 방출되는지 별도 확인 후보입니다.

## 권장 다음 조치

- 5xx 관련 즉시 조치는 필요 없어 보입니다. 다음 cron run에서 same-day page를 계속 갱신해 누적 변화를 확인합니다.
- scanner/probe 계열 404는 redirect 규칙으로 처리하지 말고, 런타임 로그 노이즈 저감이 목표일 때만 Vercel Firewall/WAF deny/challenge 후보로 검토합니다.
- `/events/_next/static/chunks/*` 404가 다음 run에서도 자체 검증 트래픽 외부에서 반복되면, 최근 deployment와 `/events` 페이지 HTML/cache/asset reference를 별도 점검합니다.
- `/assets/images/07-blog/event-thumb-*.png` asset 404가 반복 증가하면 current production HTML/sitemap에서 해당 이미지 경로가 여전히 방출되는지 확인합니다.
- malformed `/jahttps%3A/...`는 현재 evidence만으로 redirect 추가보다 stale external/cached traffic으로 분류합니다. 반복성과 referrer evidence가 쌓일 때만 route-policy 후보로 재검토합니다.

---
*Report generated by Hermes Agent.*
