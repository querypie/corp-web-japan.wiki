# Vercel Runtime Log - May 29

날짜: 2026-05-29
감사 수행 시각: 2026-05-29 18:02 KST
저장소 위키: `querypie/corp-web-japan`
참고 페이지:
- [Vercel Runtime Log - May 20](Vercel-Runtime-Log---May-20)
- [Vercel Runtime Log - May 21](Vercel-Runtime-Log---May-21)
- [Vercel Runtime Log - May 22](Vercel-Runtime-Log---May-22)
- [Vercel Runtime Log - May 23](Vercel-Runtime-Log---May-23)
- [Vercel Runtime Log - May 25](Vercel-Runtime-Log---May-25)
- [Vercel Runtime Log - May 26](Vercel-Runtime-Log---May-26)
- [Vercel Runtime Log - May 27](Vercel-Runtime-Log---May-27)
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `845a2dd` (`Lingo 링크의 QueryPie.ai 정책을 문서화하고 반영 (#588)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-05-29 00:00 KST ~ 2026-05-29 18:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-29 00:00:00`부터 `2026-05-29 18:02:01`까지
- 실제 데이터 범위: 당일 진행 중인 rolling daily report이며 감사 시각(`18:02 KST`)까지의 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI historical query syntax 확인: 현재 CLI는 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--level`, `--json`, `--no-branch`, `--scope` 옵션을 지원합니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Broad existence check(`--since 24h --limit 50`)는 production log가 존재함을 확인했으며, 샘플 status mix는 `200` 50건이었습니다.
- Status-specific query 결과는 log `id`/`requestId`/stable fallback 기준으로 dedupe했습니다.
- 이번 window에서 `404` query는 `--limit 1000`을 요청했지만 dedupe 후 `50` unique row만 확인되었습니다. Vercel Runtime Log query의 top-set/plateau 가능성이 있으므로 exact total이 아니라 sampled evidence로 해석해야 합니다.
- `307`은 dedupe 후 `47` unique row로 확인되었고, `308` 및 5xx status-specific query는 `0`건이었습니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- Runtime Log는 모든 user-visible 404를 포괄하지 않습니다. edge/static layer에서 처리된 404는 runtime log에 없을 수 있습니다.
- 이번 감사에서는 manual live `curl` 재확인을 수행하지 않았으므로, 아래 수치는 log-derived query 결과만 반영합니다.

## 요약

1. `2026-05-29 00:00~18:02 KST` 접근 가능한 Vercel Runtime Log 기준으로 production `5xx` entry가 보이지 않았습니다.
   - direct `500`: `0`
   - direct `502`: `0`
   - direct `503`: `0`
   - direct `504`: `0`
   - `--level error` client-side `5xx` filter: `0`

2. `404`는 dedupe 후 `50`건 확인되었습니다. 상위 샘플은 `/.well-known/traffic-advice`, credential/secret JSON, `/api/env`, `/actuator/env` 등 scanner/bot probe 중심입니다. 새롭게 반복되는 application/content path 404는 top-set에서 확인되지 않았습니다.

3. `307`은 dedupe 후 `47`건 확인되었습니다. legacy `/features/documentation/*`, `/features/demo/*`, locale-prefixed 경로, slug 없는 content route, 일부 same-origin canonicalization redirect가 중심입니다.

4. `308`은 `0`건으로 이번 window에는 확인되지 않았습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 47 | legacy/canonicalization redirect 샘플 |
| 308 | 0 | 이번 window에서 확인된 행 없음 |
| 404 | 50 | scanner/probe noise 중심 sampled top-set; exact total이 아님 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | 5xx 없음 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 3 | `/.well-known/traffic-advice` | scanner-noise | web standard / Chrome prefetch discovery probe |
| 2 | `/credentials.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/google-credentials.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/key.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/secrets.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/firebase-adminsdk.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/firebase.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/gcp-credentials.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/service-account.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/keyfile.json` | scanner-noise | credential/secret discovery probe |
| 1 | `/api/env` | scanner-noise | config/API discovery probe |
| 1 | `/actuator/env` | scanner-noise | config/API discovery probe |

### 307 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 6 | `/features/documentation/white-paper/17` | redirect | legacy whitepaper/documentation redirect |
| 6 | `/features/demo/acp-features/25/review-audit-logs` | redirect | legacy demo/use-case redirect |
| 2 | `/features/demo/use-cases/7/data-analytics-agent` | redirect | legacy demo/use-case redirect |
| 2 | `/features/documentation/blog/27/shadow-ai-risk-cxo-countermeasures` | redirect | legacy/canonicalization redirect sample |
| 2 | `/blog/25/terrasky-mitoco-buddy` | redirect | content canonicalization redirect |
| 2 | `/ja/features/documentation/blog/25/terrasky-mitoco-buddy` | redirect | locale-prefixed legacy redirect |
| 1 | `/features/demo/acp-features/2/integrating-querypie-with-metabase` | redirect | legacy demo/use-case redirect |
| 1 | `/company/certifications` | redirect | legacy/canonicalization redirect sample |
| 1 | `/features/demo/acp-features/23/grant-permissions-users` | redirect | legacy demo/use-case redirect |
| 1 | `/solutions/aip` | redirect | legacy/canonicalization redirect sample |
| 1 | `/ja/features/demo/webinars/11/querypie-server-management-ko` | redirect | locale-prefixed legacy redirect |
| 1 | `/features/demo/acp-features/16/connect-database-querypie-agent` | redirect | legacy demo/use-case redirect |

## 대표 Runtime Log 샘플

### 최신 404 샘플

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| 2026-05-29 17:14:16 | 404 | `/api/env` | [runtime-404] {"requestedPath":"/api/env","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)"} | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 17:14:16 | 404 | `/credentials.json` | [runtime-404] {"requestedPath":"/credentials.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; Baiduspider/2.0; +http://www.baidu.com/search/spider.h… | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 17:14:16 | 404 | `/google-credentials.json` | [runtime-404] {"requestedPath":"/google-credentials.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; GPTBot/1.… | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 17:14:16 | 404 | `/key.json` | [runtime-404] {"requestedPath":"/key.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; Google-CloudVertexBot; +https://cloud.google.com/vertex-ai-bot… | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 17:14:16 | 404 | `/secrets.json` | [runtime-404] {"requestedPath":"/secrets.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; Baiduspider/2.0; +http://www.baidu.com/search/spider.html)… | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |

### 최신 307 샘플

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| 2026-05-29 16:42:15 | 307 | `/features/demo/acp-features/2/integrating-querypie-with-metabase` | [runtime-missing-redirect] {"requestedPath":"/features/demo/acp-features/2/integrating-querypie-with-metabase","redirectTarget":"https://www.querypie.com/features/demo/acp-feature… | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 15:49:02 | 307 | `/features/documentation/white-paper/17` | [runtime-missing-redirect] {"requestedPath":"/features/documentation/white-paper/17","redirectTarget":"https://www.querypie.com/features/documentation/white-paper/17","redirectSco… | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 15:46:00 | 307 | `/features/demo/use-cases/7/data-analytics-agent` | [runtime-redirect] {"requestedPath":"/features/demo/use-cases/7/data-analytics-agent","redirectTarget":"https://querypie.ai/use-cases/7/data-analytics-agent","redirectScope":"same… | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 15:37:13 | 307 | `/company/certifications` | [runtime-missing-redirect] {"requestedPath":"/company/certifications","redirectTarget":"https://www.querypie.com/company/certifications","redirectScope":"external","statusCode":30… | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 15:31:38 | 307 | `/features/documentation/white-paper/17` | [runtime-missing-redirect] {"requestedPath":"/features/documentation/white-paper/17","redirectTarget":"https://www.querypie.com/features/documentation/white-paper/17","redirectSco… | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`
- `--level error` 결과 중 status가 5xx로 시작하는 행: `0`

## 운영적 해석

1. `5xx` 이슈는 runtime log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.

2. `404` 대부분은 credential/secret discovery, config/API discovery, web-standard discovery 계열의 scanner/bot noise입니다. 이 계열은 redirect-review 후보가 아니며, 노이즈 억제가 목적이라면 app redirect보다 Vercel Firewall/WAF 계층에서 deny/challenge를 검토하는 것이 적절합니다.

3. 이전 15:01 KST report에서 stale external/cached 후보로 보였던 `/events/6/kansai-ai-meetup-vol-3`는 이번 18:02 KST top-set에는 반복 상위 패턴으로 나타나지 않았습니다. 현재 window의 주요 404 증가는 credential/config probe 계열입니다.

4. `307`은 기존 redirect 정책에 따른 legacy/canonicalization 동작으로 보입니다. 특히 `/features/documentation/white-paper/17` 및 `/features/demo/acp-features/25/review-audit-logs`가 각각 `6`건으로 가장 많이 확인되었습니다.

5. `404` query가 50 unique rows에서 멈췄으므로 이 값은 full-day total이 아니라 현재 접근 가능한 Runtime Log sampled evidence입니다.

## 권장 다음 조치

1. 현재 접근 가능한 runtime logs 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
2. scanner/probe path는 redirect-review work에서 제외합니다.
3. credential/config probe noise를 runtime log에서 줄이는 것이 목적이라면 Vercel Firewall/WAF deny/challenge rule을 검토합니다. app-level redirect나 rewrite는 권장하지 않습니다.
4. `/features/documentation/white-paper/17` 및 `/features/demo/acp-features/25/review-audit-logs` 같은 반복 redirect path는 다음 cron run에서도 증가하는지 관찰합니다.
5. 2026-05-29 전체 완료 일자 데이터를 보존해야 한다면, 현재 cron처럼 24h 접근 가능 window 안에서 계속 누적 업데이트하거나 별도 archival job이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
