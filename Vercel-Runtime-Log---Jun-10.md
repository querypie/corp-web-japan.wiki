# Vercel Runtime Log - Jun 10

날짜: 2026-06-10
감사 수행 시각: 2026-06-10 03:02 KST
저장소 위키: `querypie/corp-web-japan`
제품 저장소 `origin/main` 스냅샷: `95d8e04` (`Clarify publication author guidance (#605)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-10 00:00 KST ~ 2026-06-10 03:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-10T00:00:00+09:00`부터 `2026-06-10T03:02:19+09:00`까지
- 실제 데이터 범위: KST 당일 시작부터 감사 시각까지의 rolling daily window입니다. 현재 환경의 최근 24시간 접근 제약 안에 포함됩니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI 확인: 현재 `vercel logs --help`에서 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--level`, `--json`, `--no-branch`, `--scope` 옵션을 사용할 수 있음을 확인했습니다.

## 요약

- 현재 KST 당일 window에서 production 5xx Runtime Log는 확인되지 않았습니다.
- direct `500`/`502`/`503`/`504` status query는 모두 `0`행이었고, `--level error` client-side 5xx 필터도 `0`건입니다.
- runtime-visible `404`는 `16`개 unique row가 확인되었습니다. 대부분 `/firebase*.json`, `/service-account.json`, `/credentials.json`, `/appsettings.json`, `/actuator/env`, `/api/config`, `/secrets.json` 등 config/secret/API discovery probe 성격입니다.
- `307`은 `50`개 unique row가 확인되었으며, `/solutions/aip/integrations`, `/solutions/acp/integrations`, `/plans`, legacy `/features/documentation/*` 및 `/features/demo/*` redirect 샘플이 주로 보입니다.
- 24시간 existence check는 정상적으로 로그를 반환했습니다(`50` unique rows, status mix: `200` 16건, `307` 34건). 따라서 이번 결과는 인증/쿼리 실패가 아니라 current-day production Runtime Log evidence입니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- `307` status-specific query는 `--limit 1000`으로 실행했지만 dedupe 후 `50` unique row만 반환되었습니다. 이는 exact total이 아니라 sampled top-set으로 해석합니다.
- 각 query에는 Vercel CLI progress line으로 보이는 non-JSON line이 있을 수 있으므로 JSON line만 파싱했습니다.
- 24시간 existence check는 로그 접근성과 최근 status mix 확인용 sanity check이며, 아래 상태 코드별 current-day 집계에는 포함하지 않았습니다.
- Runtime Logs는 edge/static 404를 모두 포착하지 않을 수 있습니다. 아래 404 수치는 runtime-visible 404 evidence로만 해석해야 합니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 | 확인된 unique row 50건; `--limit 1000`에도 50개 top-set만 반환되어 sampled evidence로 해석 |
| 308 | 0 | 확인된 행 없음 |
| 404 | 16 | runtime-visible 404 16건; 대부분 config/secret/API discovery 및 scanner/bot 성격, asset 단건 포함 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 전체 0행, client-side 5xx 필터 결과 0건 |

## 주요 404 / 리다이렉트 패턴

| 반복 | 상태 | 경로 | 분류 | 비고 |
|---:|---:|---|---|---|
| 1 | 404 | `/assets/images/07-blog/event-thumb-3.png` | legacy/static-asset | Googlebot-Image가 요청한 legacy/static asset 경로; 필요 시 현행 HTML 방출 여부를 별도 확인 |
| 1 | 404 | `/wordpress` | exploit-probe | WordPress/exploit scan 성격의 요청으로 보임 |
| 1 | 404 | `/firebase.json` | credential-probe | credential/config discovery probe로 보이며 redirect 대상 아님 |
| 1 | 404 | `/firebase-adminsdk.json` | credential-probe | credential/config discovery probe로 보이며 redirect 대상 아님 |
| 1 | 404 | `/service-account.json` | credential-probe | credential/config discovery probe로 보이며 redirect 대상 아님 |
| 1 | 404 | `/appsettings.json` | config-probe | config/API discovery probe로 보이며 redirect 대상 아님 |
| 1 | 404 | `/actuator/env` | config-probe | config/API discovery probe로 보이며 redirect 대상 아님 |
| 1 | 404 | `/key.json` | credential-probe | credential/config discovery probe로 보이며 redirect 대상 아님 |
| 1 | 404 | `/api/config` | api-probe | config/API discovery probe로 보이며 redirect 대상 아님 |
| 1 | 404 | `/secrets.json` | secret-probe | secret-file probe로 보이며 redirect 대상 아님 |
| 1 | 404 | `/account.json` | credential-probe | credential/config discovery probe로 보이며 redirect 대상 아님 |
| 1 | 404 | `/keyfile.json` | credential-probe | credential/config discovery probe로 보이며 redirect 대상 아님 |
| 1 | 404 | `/credentials.json` | credential-probe | credential/config discovery probe로 보이며 redirect 대상 아님 |
| 1 | 404 | `/google-credentials.json` | credential-probe | credential/config discovery probe로 보이며 redirect 대상 아님 |
| 1 | 404 | `/gcp-credentials.json` | credential-probe | credential/config discovery probe로 보이며 redirect 대상 아님 |
| 9 | 307 | `/solutions/aip/integrations` | redirect | integration category query를 포함한 redirect 샘플 |
| 4 | 307 | `/solutions/acp/integrations` | redirect | integration category query를 포함한 redirect 샘플 |
| 2 | 307 | `/plans` | redirect | 상위 pricing/plans legacy 경로 redirect 샘플 |
| 1 | 307 | `/features/demo/webinars/16/air-company-querypie-zerotrust-webinar` | redirect | legacy documentation/demo 경로 redirect 샘플 |
| 1 | 307 | `/features/documentation/blog/10/customer-centric-tpm-life` | redirect | legacy documentation/demo 경로 redirect 샘플 |

## 대표 404 / 307 / 308 샘플

| 상태 | 시각(KST) | 경로 | 메시지 요약 | deploymentId |
|---:|---|---|---|---|
| 404 | 2026-06-10 02:41:32 | `/assets/images/07-blog/event-thumb-3.png` | [runtime-404] {"requestedPath":"/assets/images/07-blog/event-thumb-3.png","host":"querypie.ai","referer":null,"userAgent":"Googlebot-Image/1.0"} | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 02:31:04 | `/wordpress` | [runtime-404] {"requestedPath":"/wordpress","host":"querypie.ai","referer":"https://querypie.ai/wordpress/","userAgent":"curl/7.83.1"} | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 00:44:30 | `/firebase.json` | [runtime-404] {"requestedPath":"/firebase.json","host":"querypie.ai","referer":null,"userAgent":"CCBot/2.0 (https://commoncrawl.org/faq/)"} | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 00:44:30 | `/firebase-adminsdk.json` | [runtime-404] {"requestedPath":"/firebase-adminsdk.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; xAI-SearchBot/1.0; +https://x.ai)"} | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 404 | 2026-06-10 00:44:30 | `/service-account.json` | [runtime-404] {"requestedPath":"/service-account.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; Baiduspider/2.0; +http://www.baidu.com/search/spider.html)"} | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 02:50:51 | `/plans` | - | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 02:50:47 | `/solutions/acp/integrations` | [runtime-missing-redirect] {"requestedPath":"/solutions/acp/integrations","redirectTarget":"https://www.querypie.com/solutions/acp/integrations?category=7","redirectScope":"external","statusCode":307,"host":"querypie.ai… | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 02:50:44 | `/solutions/acp/integrations` | [runtime-missing-redirect] {"requestedPath":"/solutions/acp/integrations","redirectTarget":"https://www.querypie.com/solutions/acp/integrations?category=2","redirectScope":"external","statusCode":307,"host":"querypie.ai… | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 02:50:01 | `/solutions/acp/integrations` | [runtime-missing-redirect] {"requestedPath":"/solutions/acp/integrations","redirectTarget":"https://www.querypie.com/solutions/acp/integrations?category=3","redirectScope":"external","statusCode":307,"host":"querypie.ai… | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |
| 307 | 2026-06-10 02:49:58 | `/solutions/aip/integrations` | [runtime-redirect] {"requestedPath":"/solutions/aip/integrations","redirectTarget":"https://querypie.ai/platforms/aip/integrations?category=7","redirectScope":"same-origin","statusCode":307,"host":"querypie.ai","referer… | `dpl_EnNrLr7pJGemtxUv54iGdALLygnp` |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx runtime-log 행 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 Runtime Log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.
2. `404`는 대부분 scanner/bot 또는 credential/config discovery probe로 보입니다. 이런 probe path는 redirect-review 후보로 다루지 않는 것이 안전합니다.
3. `/assets/images/07-blog/event-thumb-3.png`는 Googlebot-Image의 단건 legacy/static asset 요청입니다. 반복되거나 현재 HTML에서 방출되는 증거가 생기면 별도 콘텐츠 asset 확인 대상으로 볼 수 있습니다.
4. `307`은 기존 missing-path redirect/canonicalization 정책이 runtime-visible하게 남은 샘플입니다. 현재 evidence만으로는 장애 신호가 아니라 운영 중인 redirect 정책 동작으로 해석합니다.
5. 이번 report는 KST 당일 03:02까지의 rolling snapshot입니다. completed full-day metrics로 해석하지 않습니다.

## 권장 다음 조치

- 다음 3시간 cron 실행에서 같은 `Jun 10` 페이지를 갱신해 current-day window를 계속 누적 확인합니다.
- 현재 확인 범위에서는 production 5xx incident 대응이 필요하지 않습니다.
- config/secret/API discovery probe는 redirect-review work에서 제외하고, 필요 시 Vercel Firewall/WAF 레이어에서 차단 또는 challenge 후보로 별도 검토합니다.
- `/assets/images/07-blog/event-thumb-3.png`가 이후 반복되면 현재 production HTML/sitemap에서 해당 asset path가 방출되는지 별도 확인합니다.
- completed full-day 수치가 필요하면 Vercel의 최근 24시간 접근 제약 때문에 별도 archival pipeline으로 사전 수집해야 합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
