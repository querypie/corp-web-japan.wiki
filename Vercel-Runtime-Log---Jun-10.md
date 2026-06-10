# Vercel Runtime Log - Jun 10

날짜: 2026-06-10
감사 수행 시각: 2026-06-10 12:02 KST
저장소 위키: `querypie/corp-web-japan`
제품 저장소 `origin/main` 스냅샷: `95d8e04` (`Clarify publication author guidance (#605)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-10 00:00 KST ~ 2026-06-10 12:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-10T00:00:00+09:00`부터 `2026-06-10T12:02:11+09:00`까지
- 실제 데이터 범위: KST 당일 시작부터 감사 시각까지의 rolling daily window입니다. 현재 환경의 최근 24시간 접근 제약 안에 포함됩니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI 확인: 현재 `vercel logs --help`에서 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--level`, `--json`, `--no-branch`, `--scope` 옵션을 사용할 수 있음을 확인했습니다.

## 요약

- 현재 KST 당일 window에서 production 5xx Runtime Log는 확인되지 않았습니다.
- direct `500`/`502`/`503`/`504` status query는 모두 `0`행이었고, `--level error` client-side 5xx 필터도 `0`건입니다.
- runtime-visible `404`는 raw JSON line `1000`개가 반환됐지만 dedupe 후 `50` unique row로 수렴했습니다. 따라서 `50`은 exact total이 아니라 sampled/capped evidence입니다.
- `404`의 새 주요 패턴은 `/events/_next/static/chunks/*` legacy/stale chunk 404입니다. 2026-06-10 11:30 KST 전후에 다수의 chunk 경로가 `referer: http://querypie.ai`로 관찰되어 scanner noise보다 실제 stale asset/client cache 또는 오래된 HTML/route 진입 가능성이 큽니다.
- 그 외 `404`에는 `/.well-known/traffic-advice`, malformed `/jahttps%3A/...`, legacy `/assets/images/07-blog/event-thumb-6.png`, WordPress/PHP exploit probe, config/API/credential discovery probe가 섞여 있습니다.
- `307`도 raw JSON line `1000`개가 반환됐지만 dedupe 후 `50` unique row로 수렴했습니다. `/solutions/aip/integrations`, `/solutions/acp/integrations`, `/company/news`, `/ja/platform/ai/aip/mcp-gateway`, legacy documentation/demo route redirect 샘플이 주로 보입니다.
- 24시간 existence check는 정상적으로 로그를 반환했습니다(`50` unique rows, status mix: `200` 47건, `307` 3건). 따라서 이번 결과는 인증/쿼리 실패가 아니라 current-day production Runtime Log evidence입니다.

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
- 이번 run의 수동 live check는 로그 수집 후 2026-06-10 12:04 KST에 실행했으며, log-derived counts에는 포함되지 않습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 | raw 1000 rows가 dedupe 후 50개 top-set으로 수렴하여 sampled/capped evidence로 해석 |
| 308 | 0 | 확인된 행 없음 |
| 404 | 50 | raw 1000 rows가 dedupe 후 50개 top-set으로 수렴; `/events/_next/static/chunks/*` stale chunk 404가 새 주요 패턴 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 전체 0행, client-side 5xx 필터 결과 0건 |

## 주요 404 / 리다이렉트 패턴

| 반복 | 상태 | 경로 | 분류 | 비고 |
|---:|---:|---|---|---|
| 4 | 404 | `/.well-known/traffic-advice` | browser/platform discovery probe | Chrome Privacy Preserving Prefetch Proxy 계열 probe로 보이며 redirect-review 후보 아님 |
| 4 | 404 | `/assets/images/07-blog/event-thumb-6.png` | legacy/static-asset | Googlebot-Image 또는 legacy image reference 성격; 반복 추세가 커지면 current HTML/sitemap emission 확인 후보 |
| 3 | 404 | `/jahttps%3A/www.querypie.com/resources/discover/white-paper/16` | malformed external/cached URL | `ja` prefix와 encoded upstream URL이 붙은 malformed 요청; current in-site emission 증거는 없음 |
| 2 | 404 | `/events/_next/static/chunks/11r_e6mj7w325.js` | stale application asset | `referer: http://querypie.ai`가 있어 scanner보다 stale client/HTML/chunk reference 가능성이 높음 |
| 2 | 404 | `/events/_next/static/chunks/12c~8ghi75t8x.js` | stale application asset | `/events` 아래 `_next/static/chunks` 요청; current deployment asset hash와 불일치한 stale chunk 가능성 |
| 2 | 404 | `/events/_next/static/chunks/turbopack-0dcspnq0iqhd9.js` | stale application asset | stale chunk family로 묶어 관찰 필요 |
| 2 | 404 | `/events/_next/static/chunks/0ndo9gs9bq1e1.js` | stale application asset | stale chunk family로 묶어 관찰 필요 |
| 2 | 404 | `/events/_next/static/chunks/0wad4l9oy4f69.js` | stale application asset | stale chunk family로 묶어 관찰 필요 |
| 2 | 404 | `/events/_next/static/chunks/0qh~u7hwml0bg.js` | stale application asset | stale chunk family로 묶어 관찰 필요 |
| 2 | 404 | `/events/_next/static/chunks/03~yq9q893hmn.js` | stale application asset | stale chunk family로 묶어 관찰 필요 |
| 1+ | 404 | `/*.php`, `/wp-*`, `/wp-content/*` | exploit-probe | WordPress/PHP scanner noise로 보이며 redirect 대상 아님 |
| 1+ | 404 | `/firebase.json`, `/firebase-adminsdk.json`, `/service-account.json`, `/appsettings.json`, `/actuator/env`, `/key.json`, `/api/config`, `/secrets.json` 등 | credential/config-probe | credential/config/API discovery probe로 보이며 redirect 대상 아님 |
| 12 | 307 | `/solutions/aip/integrations` | redirect | integration category query를 포함한 redirect sampled evidence; live check에서도 `/platforms/aip/integrations`로 307 확인 |
| 4 | 307 | `/solutions/acp/integrations` | redirect | integration category query를 포함한 redirect sampled evidence |
| 3 | 307 | `/company/news` | redirect | legacy company/news redirect sampled evidence |
| 3 | 307 | `/ja/platform/ai/aip/mcp-gateway` | redirect | external canonical redirect sampled evidence |
| 2 | 307 | `/plans` | redirect | 상위 pricing/plans legacy 경로 redirect sampled evidence |
| 1+ | 307 | `/features/documentation/*`, `/features/demo/*` | redirect | legacy documentation/demo 경로 redirect sampled evidence |

## 대표 404 / 307 / 308 샘플

| 상태 | 시각(KST) | 경로 | 메시지 요약 | deploymentId |
|---:|---|---|---|---|
| 404 | 2026-06-10 11:30:32 | `/events/_next/static/chunks/11r_e6mj7w325.js` | `[runtime-404] {"requestedPath":"/events/_next/static/chunks/11r_e6mj7w325.js","host":"querypie.ai","referer":"http://querypie.ai",...}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 11:30:32 | `/events/_next/static/chunks/12c~8ghi75t8x.js` | `[runtime-404] {"requestedPath":"/events/_next/static/chunks/12c~8ghi75t8x.js","host":"querypie.ai","referer":"http://querypie.ai",...}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 11:30:32 | `/events/_next/static/chunks/turbopack-0dcspnq0iqhd9.js` | `[runtime-404] {"requestedPath":"/events/_next/static/chunks/turbopack-0dcspnq0iqhd9.js","host":"querypie.ai","referer":"http://querypie.ai",...}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 09:00:55 | `/jahttps%3A/www.querypie.com/resources/discover/white-paper/16` | `[runtime-404] {"requestedPath":"/jahttps%3A/www.querypie.com/resources/discover/white-paper/16","host":"querypie.ai","referer":null,...}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 08:19:49 | `/.well-known/traffic-advice` | `[runtime-404] {"requestedPath":"/.well-known/traffic-advice","host":"querypie.ai","referer":null,"userAgent":"Chrome Privacy Preserving Prefetch Proxy"}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 11:55:54 | `/features/documentation/white-paper/6/kubernetes-access-control` | `[runtime-redirect] {"requestedPath":"/features/documentation/white-paper/6/kubernetes-access-control","redirectTarget":"https://querypie.ai/whitepapers/6/kubernetes-access-control",...}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 11:55:53 | `/features/demo/webinars/11/querypie-server-management-ko` | Vercel Runtime Log row는 307 status를 반환했으나 message body는 비어 있음 | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 11:43:55 | `/events/4/aip-mcp-hands-on-workshop` | Vercel Runtime Log row는 307 status를 반환했으나 message body는 비어 있음 | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 10:25:16 | `/ja/solutions/acp/integrations` | `[runtime-redirect] {"requestedPath":"/ja/solutions/acp/integrations","redirectTarget":"https://www.querypie.com/ja/solutions/acp/integrations",...}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 10:11:11 | `/company/news` | Vercel Runtime Log row는 307 status를 반환했으나 message body는 비어 있음 | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 수동 live check

로그 수집 후 2026-06-10 12:04 KST에 대표 경로를 redirect follow 없이 `HEAD`로 확인했습니다. 이 확인 요청은 위 log-derived counts 이후에 발생한 별도 검증입니다.

| 경로 | 확인 결과 | 비고 |
|---|---:|---|
| `/solutions/aip/integrations` | 307 | `location: https://querypie.ai/platforms/aip/integrations`, `x-matched-path: /solutions/aip/integrations` |
| `/jahttps%3A/www.querypie.com/resources/discover/white-paper/16` | 404 | `x-matched-path: /[...missing]`; malformed URL은 현재도 404 |
| `/assets/images/07-blog/event-thumb-6.png` | 404 | `x-matched-path: /[...missing]`; legacy/static asset 요청은 현재도 404 |
| `/.well-known/traffic-advice` | 404 | `x-matched-path: /[...missing]`; platform discovery probe는 현재도 404 |
| `/events/_next/static/chunks/11r_e6mj7w325.js` | 404 | `x-matched-path: /[...missing]`; sampled stale chunk path는 현재도 404 |

## 운영적 해석

1. 5xx나 error-level runtime exception evidence는 없습니다. 현재 snapshot 기준으로 production runtime 장애 신호는 낮습니다.
2. `307`은 대부분 의도된 legacy/canonical redirect evidence로 보입니다. 다만 Vercel CLI가 1000 raw rows를 50 unique row로 반복 반환했으므로 exact redirect volume으로 해석하지 않습니다.
3. `404` 중 scanner/probe와 malformed external/cached 요청은 redirect 규칙으로 처리할 대상이 아닙니다.
4. `/events/_next/static/chunks/*` 404는 `referer: http://querypie.ai`와 동일 시각 다중 chunk 요청이 있어, 단순 scanner noise가 아니라 stale client cache, 오래된 HTML, 혹은 deploy 전후 asset hash mismatch 가능성이 있습니다. 현재 샘플만으로 사용자 영향 규모를 정량화할 수는 없지만 다음 run에서 지속 여부를 확인할 가치가 있습니다.
5. `/assets/images/07-blog/event-thumb-6.png` 및 유사 legacy image 경로는 Googlebot/Image crawler 또는 오래된 content reference 가능성이 있습니다. 반복 추세가 커지면 current production HTML/sitemap에서 여전히 방출되는지 별도 확인 후보입니다.

## 권장 다음 조치

- 5xx 관련 즉시 조치는 필요 없어 보입니다. 다음 cron run에서 same-day page를 계속 갱신해 누적 변화를 확인합니다.
- scanner/probe 계열 404는 redirect 규칙으로 처리하지 말고, 런타임 로그 노이즈 저감이 목표일 때만 Vercel Firewall/WAF deny/challenge 후보로 검토합니다.
- `/events/_next/static/chunks/*` 404가 다음 run에서도 반복되면, 최근 deployment와 `/events` 페이지 HTML/cache/asset reference를 별도 점검합니다.
- `/assets/images/07-blog/event-thumb-*.png` asset 404가 반복 증가하면 current production HTML/sitemap에서 해당 이미지 경로가 여전히 방출되는지 확인합니다.
- malformed `/jahttps%3A/...`는 현재 evidence만으로 redirect 추가보다 stale external/cached traffic으로 분류합니다. 반복성과 referrer evidence가 쌓일 때만 route-policy 후보로 재검토합니다.

---
*Report generated by Hermes Agent.*
