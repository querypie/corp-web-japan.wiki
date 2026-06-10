# Vercel Runtime Log - Jun 10

날짜: 2026-06-10
감사 수행 시각: 2026-06-10 09:02 KST
저장소 위키: `querypie/corp-web-japan`
제품 저장소 `origin/main` 스냅샷: `95d8e04` (`Clarify publication author guidance (#605)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-10 00:00 KST ~ 2026-06-10 09:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-10T00:00:00+09:00`부터 `2026-06-10T09:02:44+09:00`까지
- 실제 데이터 범위: KST 당일 시작부터 감사 시각까지의 rolling daily window입니다. 현재 환경의 최근 24시간 접근 제약 안에 포함됩니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI 확인: 현재 `vercel logs --help`에서 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--level`, `--json`, `--no-branch`, `--scope` 옵션을 사용할 수 있음을 확인했습니다.

## 요약

- 현재 KST 당일 window에서 production 5xx Runtime Log는 확인되지 않았습니다.
- direct `500`/`502`/`503`/`504` status query는 모두 `0`행이었고, `--level error` client-side 5xx 필터도 `0`건입니다.
- runtime-visible `404`는 raw 기준 `35`개 unique row가 확인되었습니다. 이 중 `2`개는 이전 06:06 KST 수동 live check에서 발생한 것으로 식별되어, 운영 해석상 clean 404 evidence는 `33`개로 보는 것이 안전합니다.
- `404`에는 malformed URL, legacy `/posts/event/1`, locale probe(`/en`), `.well-known`/LLM/security/ads discovery, WordPress/PHP exploit probe, config/secret/API discovery probe, legacy/static asset 요청이 섞여 있습니다.
- `307`은 `50`개 unique row가 확인되었습니다. `/solutions/aip/integrations`, `/solutions/acp/integrations`, `/ja/platform/ai/aip/mcp-gateway`, `/company/news`, legacy `/features/documentation/*` 및 `/features/demo/*` redirect 샘플이 주로 보입니다.
- 24시간 existence check는 정상적으로 로그를 반환했습니다(`50` unique rows, status mix: `200` 45건, `307` 3건, `404` 2건). 따라서 이번 결과는 인증/쿼리 실패가 아니라 current-day production Runtime Log evidence입니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- `307` status-specific query는 `--limit 1000`으로 실행했고 raw JSON line `1000`개를 받았지만 dedupe 후 `50` unique row만 남았습니다. 이는 exact total이 아니라 sampled top-set/capped evidence로 해석합니다.
- 각 query에는 Vercel CLI progress line으로 보이는 non-JSON line이 있을 수 있으므로 JSON line만 파싱했습니다.
- 24시간 existence check는 로그 접근성과 최근 status mix 확인용 sanity check이며, 아래 상태 코드별 current-day 집계에는 포함하지 않았습니다.
- Runtime Logs는 edge/static 404를 모두 포착하지 않을 수 있습니다. 아래 404 수치는 runtime-visible 404 evidence로만 해석해야 합니다.
- 이번 raw 404 query에는 이전 cron run의 2026-06-10 06:06 KST 수동 `curl/8.7.1` 확인 요청 2건(`/.well-known/llms.txt`, `/assets/images/07-blog/event-thumb-6.png`)이 포함되어 있습니다. 별도 `--until`으로 제외하지 않았으므로 raw count에는 포함하고, 운영 해석에서만 clean evidence를 병기합니다.
- 이번 run의 수동 live check는 로그 수집 후 2026-06-10 09:05 KST에 실행했으며, log-derived counts에는 포함되지 않습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 | 확인된 unique row 50건; `--limit 1000` raw rows가 dedupe 후 50개 top-set으로 수렴하여 sampled evidence로 해석 |
| 308 | 0 | 확인된 행 없음 |
| 404 | 35 | raw runtime-visible 404 35건; 이전 수동 확인 2건을 제외하면 clean evidence 33건 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 전체 0행, client-side 5xx 필터 결과 0건 |

## 주요 404 / 리다이렉트 패턴

| 반복 | 상태 | 경로 | 분류 | 비고 |
|---:|---:|---|---|---|
| 2 | 404 | `/.well-known/llms.txt` | llm-discovery-probe / prior-manual-check 포함 | 1건은 이전 06:06 KST 수동 curl 확인으로 식별됨; redirect-review 후보 아님 |
| 2 | 404 | `/assets/images/07-blog/event-thumb-6.png` | legacy/static-asset / prior-manual-check 포함 | 1건은 이전 06:06 KST 수동 curl 확인으로 식별됨; 다른 1건은 Googlebot-Image 계열로 보임 |
| 1 | 404 | `/jahttps%3A/www.querypie.com/resources/discover/white-paper/16` | malformed external/cached URL | `ja` prefix와 encoded upstream URL이 붙은 malformed 요청; current in-site emission 증거는 없음 |
| 1 | 404 | `/posts/event/1` | legacy content path / external unfurl | `meta-externalagent` 요청; 현 canonical event route 정책과 다르므로 stale external/unfurl 가능성 높음 |
| 1 | 404 | `/.well-known/traffic-advice` | browser/platform discovery probe | Chrome Privacy Preserving Prefetch Proxy 요청; redirect-review 후보 아님 |
| 1 | 404 | `/en` | locale probe / crawler | TikTokSpider 요청; 현재 site locale route로 보이지 않아 즉시 조치 후보 낮음 |
| 6 | 404 | `/*.php`, `/wp-*`, `/wp-content/*` | exploit-probe | WordPress/PHP scanner noise로 보이며 redirect 대상 아님 |
| 1 | 404 | `/llms.txt` | llm-discovery-probe | LLM discovery probe 성격; 정책적으로 파일 제공 여부만 별도 판단 가능 |
| 1 | 404 | `/ads.txt` | ad-discovery-probe | ads.txt discovery probe 성격; 현재 evidence만으로 장애 아님 |
| 2 | 404 | `/security.txt`, `/.well-known/security.txt` | security-discovery-probe | 필요 시 보안 정책 문서 제공 여부만 별도 판단 가능 |
| 1 | 404 | `/assets/images/07-blog/event-thumb-3.png` | legacy/static-asset | Googlebot-Image 요청 asset 1건; 반복되면 현재 HTML 방출 여부 확인 후보 |
| 1 | 404 | `/wordpress` | exploit-probe | WordPress/exploit scan 성격의 요청으로 보임 |
| 8+ | 404 | `/firebase.json`, `/firebase-adminsdk.json`, `/service-account.json`, `/appsettings.json`, `/actuator/env`, `/key.json`, `/api/config`, `/secrets.json` 등 | credential/config-probe | credential/config/API discovery probe로 보이며 redirect 대상 아님 |
| 10 | 307 | `/solutions/aip/integrations` | redirect | integration category query를 포함한 redirect sampled evidence; live check에서는 `/platforms/aip/integrations`로 307 확인 |
| 4 | 307 | `/solutions/acp/integrations` | redirect | integration category query를 포함한 redirect sampled evidence |
| 3 | 307 | `/ja/platform/ai/aip/mcp-gateway` | redirect | external canonical redirect sampled evidence |
| 2 | 307 | `/company/news` | redirect | legacy company/news redirect sampled evidence |
| 2 | 307 | `/features/documentation/querypie-install-guide` | redirect | legacy documentation 경로 redirect sampled evidence |
| 2 | 307 | `/plans` | redirect | 상위 pricing/plans legacy 경로 redirect sampled evidence |
| 1+ | 307 | `/features/demo/*`, `/features/documentation/*` | redirect | legacy documentation/demo 경로 redirect sampled evidence |

## 대표 404 / 307 / 308 샘플

| 상태 | 시각(KST) | 경로 | 메시지 요약 | deploymentId |
|---:|---|---|---|---|
| 404 | 2026-06-10 09:00:55 | `/jahttps%3A/www.querypie.com/resources/discover/white-paper/16` | `[runtime-404] {"requestedPath":"/jahttps%3A/www.querypie.com/resources/discover/white-paper/16","host":"querypie.ai","referer":null,...}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 08:24:28 | `/posts/event/1` | `[runtime-404] {"requestedPath":"/posts/event/1","host":"querypie.ai","referer":null,"userAgent":"meta-externalagent/1.1 ..."}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 08:19:49 | `/.well-known/traffic-advice` | `[runtime-404] {"requestedPath":"/.well-known/traffic-advice","host":"querypie.ai","referer":null,"userAgent":"Chrome Privacy Preserving Prefetch Proxy"}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 06:26:53 | `/en` | `[runtime-404] {"requestedPath":"/en","host":"querypie.ai","referer":null,"userAgent":"...TikTokSpider..."}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 06:06:05 | `/.well-known/llms.txt` | 이전 06:06 KST 수동 `curl/8.7.1` live check에서 발생한 행 | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 06:06:04 | `/assets/images/07-blog/event-thumb-6.png` | 이전 06:06 KST 수동 `curl/8.7.1` live check에서 발생한 행 | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 06:04:11 | `/xb.php` | `[runtime-404] {"requestedPath":"/xb.php","host":"querypie.ai","referer":null,"userAgent":null}` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 05:31:31 | `/assets/images/07-blog/event-thumb-6.png` | Googlebot-Image 요청 asset 1건 | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 08:52:43 | `/features/demo/acp-features/11/use-web-terminal` | `[runtime-missing-redirect] ... redirectTarget="https://www.querypie.com/features/demo/acp-features/11/use-web-terminal" ...` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 08:35:20 | `/features/documentation/white-paper/17` | `[runtime-missing-redirect] ... redirectTarget="https://www.querypie.com/features/documentation/white-paper/17" ...` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 08:21:25 | `/features/documentation/blog/3/querypie-team-success-secrets` | `[runtime-redirect] ... redirectTarget="https://querypie.ai/blog/3/querypie-team-success-secrets" ...` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 07:57:10 | `/company/about-us` | `[runtime-missing-redirect] ... redirectTarget="https://www.querypie.com/company/about-us" ...` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 07:35:42 | `/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops` | `[runtime-redirect] ... redirectTarget="https://querypie.ai/whitepapers/21/welcome-to-the-age-of-agentsecops" ...` | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 수동 live check

로그 수집 후 2026-06-10 09:05 KST에 대표 경로를 redirect follow 없이 `HEAD`로 확인했습니다. 이 확인 요청은 위 log-derived counts 이후에 발생한 별도 검증입니다.

| 경로 | 확인 결과 | 비고 |
|---|---:|---|
| `/solutions/aip/integrations` | 307 | `location: https://querypie.ai/platforms/aip/integrations`, `x-matched-path: /solutions/aip/integrations` |
| `/jahttps%3A/www.querypie.com/resources/discover/white-paper/16` | 404 | `x-matched-path: /[...missing]`; malformed URL은 현재도 404 |
| `/assets/images/07-blog/event-thumb-6.png` | 404 | `x-matched-path: /[...missing]`; legacy/static asset 요청은 현재도 404 |
| `/.well-known/traffic-advice` | 404 | `x-matched-path: /[...missing]`; platform discovery probe는 현재도 404 |

## 운영적 해석

1. 5xx나 error-level runtime exception evidence는 없습니다. 현재 snapshot 기준으로 production runtime 장애 신호는 낮습니다.
2. `307`은 대부분 의도된 legacy/canonical redirect evidence로 보입니다. 다만 Vercel CLI가 1000 raw rows를 50 unique row로 반복 반환했으므로 exact redirect volume으로 해석하지 않습니다.
3. `404`는 scanner/probe와 외부/cached malformed 요청이 대부분입니다. `/posts/event/1`은 legacy external unfurl로 보이며, current in-site navigation bug로 단정할 evidence는 없습니다.
4. `/assets/images/07-blog/event-thumb-3.png` 및 `/assets/images/07-blog/event-thumb-6.png`는 Googlebot-Image 계열 asset 404가 보입니다. 반복 추세가 커지면 현재 HTML 또는 sitemap/image reference에서 여전히 방출되는지 별도 확인할 가치가 있습니다.

## 권장 다음 조치

- 5xx 관련 즉시 조치는 필요 없어 보입니다. 다음 cron run에서 same-day page를 계속 갱신해 누적 변화를 확인합니다.
- scanner/probe 계열 404는 redirect 규칙으로 처리하지 말고, 런타임 로그 노이즈 저감이 목표일 때만 Vercel Firewall/WAF deny/challenge 후보로 검토합니다.
- `/assets/images/07-blog/event-thumb-*.png` asset 404가 반복 증가하면 current production HTML/sitemap에서 해당 이미지 경로가 여전히 방출되는지 확인합니다.
- malformed `/jahttps%3A/...` 및 `/posts/event/1`은 현재 evidence만으로 redirect 추가보다 stale external/cached traffic으로 분류합니다. 반복성과 referrer evidence가 쌓일 때만 route-policy 후보로 재검토합니다.

---
*Report generated by Hermes Agent.*
