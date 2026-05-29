# Vercel Runtime Log - May 29

날짜: 2026-05-29
감사 수행 시각: 2026-05-29 21:03 KST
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
실제 로그 확인 범위: 2026-05-29 00:00 KST ~ 2026-05-29 21:03 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-29 00:00:00+09:00`부터 `2026-05-29 21:03:29+09:00`까지
- 실제 데이터 범위: 당일 진행 중인 rolling daily report이며 감사 시각(`21:03 KST`)까지의 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI historical query syntax 확인: 현재 CLI는 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--level`, `--json`, `--no-branch`, `--scope` 옵션을 지원합니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Broad existence check(`--since 24h --limit 50`)는 production log가 존재함을 확인했으며, 샘플 status mix는 `200` 49건과 `307` 1건이었습니다.
- Status-specific query 결과는 log `id`/`requestId`/stable fallback 기준으로 dedupe했습니다.
- 이번 window에서 `307` 및 `404` query는 각각 `--limit 200`을 요청했으나 raw 200행이 dedupe 후 `50` unique row로 정리되었습니다. 이는 Vercel Runtime Log query의 top-set/plateau 가능성을 보이는 sampled evidence이며 exact total이 아닙니다.
- `308` 및 5xx status-specific query는 `0`건이었습니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다. 이번 window에서는 `--level error` 자체도 `0`건이었습니다.
- Runtime Log는 모든 user-visible 404를 포괄하지 않습니다. edge/static layer에서 처리된 404는 runtime log에 없을 수 있습니다.
- 이번 감사에서는 manual live `curl` 재확인을 수행하지 않았으므로, 아래 수치는 log-derived query 결과만 반영합니다.

## 요약

1. `2026-05-29 00:00~21:03 KST` 접근 가능한 Vercel Runtime Log 기준으로 production `5xx` entry가 보이지 않았습니다.
   - direct `500`: `0`
   - direct `502`: `0`
   - direct `503`: `0`
   - direct `504`: `0`
   - `--level error` client-side `5xx` filter: `0`

2. `404`는 dedupe 후 `50`건 확인되었습니다. 상위 샘플은 `/.well-known/traffic-advice`, credential/secret JSON, `/api/env`, `/actuator/env` 등 scanner/bot probe 중심입니다. 최신 샘플에는 `/posts/event/2`, `/posts/event/3`, `/lingo` 같은 application/content 후보도 단건으로 포함되었습니다.

3. `307`은 dedupe 후 `50`건 확인되었습니다. legacy `/features/documentation/*`, `/features/demo/*`, locale-prefixed 경로, 기존 content/canonicalization redirect가 중심입니다.

4. `308`은 `0`건으로 이번 window에는 확인되지 않았습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 | legacy/canonicalization redirect sampled top-set; exact total이 아님 |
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
| 4 | `/.well-known/traffic-advice` | scanner-noise | web standard / Chrome prefetch discovery probe |
| 2 | `/credentials.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/google-credentials.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/key.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/secrets.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/firebase-adminsdk.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/firebase.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/gcp-credentials.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/service-account.json` | scanner-noise | credential/secret discovery probe |
| 2 | `/keyfile.json` | scanner-noise | credential/secret discovery probe |
| 1 | `/posts/event/2` | content/stale-link 후보 | `meta-externalagent` fetch, referer 없음 |
| 1 | `/posts/event/3` | content/stale-link 후보 | `meta-externalagent` fetch, referer 없음 |
| 1 | `/lingo` | application/content 후보 | referer 없음, 단건 샘플 |
| 1 | `/api/env` | scanner-noise | config/API discovery probe |
| 1 | `/actuator/env` | scanner-noise | config/API discovery probe |

### 307 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 6 | `/features/documentation/white-paper/17` | redirect | legacy whitepaper/documentation redirect |
| 5 | `/features/demo/acp-features/25/review-audit-logs` | redirect | legacy demo/use-case redirect |
| 3 | `/blog/25/terrasky-mitoco-buddy` | redirect | content canonicalization redirect |
| 3 | `/ja/features/documentation/blog/25/terrasky-mitoco-buddy` | redirect | locale-prefixed legacy redirect |
| 2 | `/ja/features/documentation/blog/1/agentless-philosophy` | redirect | locale-prefixed legacy redirect |
| 2 | `/features/demo/use-cases/7/data-analytics-agent` | redirect | legacy demo/use-case redirect |
| 2 | `/features/documentation/blog/27/shadow-ai-risk-cxo-countermeasures` | redirect | legacy/canonicalization redirect sample |
| 1 | `/ko/company/about-us` | redirect | locale-prefixed external redirect |
| 1 | `/ko/features/documentation` | redirect | locale-prefixed external redirect |
| 1 | `/features/documentation/white-paper/22/your-architect-vs-ai-agents` | redirect | legacy whitepaper/documentation redirect |
| 1 | `/ja/solutions/acp/integrations` | redirect | locale-prefixed external redirect |
| 1 | `/features/demo/use-cases/6/querypie-ai-agent-demo` | redirect | legacy demo/use-case redirect |
| 1 | `/features/demo/acp-features/5/grant-roles-users` | redirect | legacy demo/use-case redirect |
| 1 | `/features/demo/acp-features/2/integrating-querypie-with-metabase` | redirect | legacy demo/use-case redirect |
| 1 | `/company/certifications` | redirect | legacy/canonicalization redirect sample |

## 대표 Runtime Log 샘플

### 최신 404 샘플

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| 2026-05-29 20:32:18 | 404 | `/posts/event/2` | [runtime-404] {"requestedPath":"/posts/event/2","host":"querypie.ai","referer":null,"userAgent":"meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/crawler)"} | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 2026-05-29 20:31:18 | 404 | `/.well-known/traffic-advice` | [runtime-404] {"requestedPath":"/.well-known/traffic-advice","host":"querypie.ai","referer":null,"userAgent":"Chrome Privacy Preserving Prefetch Proxy"} | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 2026-05-29 20:24:35 | 404 | `/lingo` | [runtime-404] {"requestedPath":"/lingo","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 ..."} | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 20:15:47 | 404 | `/posts/event/3` | [runtime-404] {"requestedPath":"/posts/event/3","host":"querypie.ai","referer":null,"userAgent":"meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/crawler)"} | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 17:14:16 | 404 | `/api/env` | [runtime-404] {"requestedPath":"/api/env","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; Googlebot/2.1; +http://www.google.com/bot.html)"} | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |

### 최신 307 샘플

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| 2026-05-29 20:43:31 | 307 | `/ko/company/about-us` | [runtime-redirect] {"requestedPath":"/ko/company/about-us","redirectTarget":"https://www.querypie.com/ko/company/about-us","redirectScope":"external","statusCode":307,..."} | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 2026-05-29 20:36:46 | 307 | `/blog/25/terrasky-mitoco-buddy` | content canonicalization redirect row | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 2026-05-29 20:36:46 | 307 | `/ja/features/documentation/blog/25/terrasky-mitoco-buddy` | [runtime-redirect] {"requestedPath":"/ja/features/documentation/blog/25/terrasky-mitoco-buddy","redirectTarget":"https://querypie.ai/blog/25/terrasky-mitoco-buddy",..."} | `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 2026-05-29 20:13:30 | 307 | `/ja/features/documentation/blog/1/agentless-philosophy` | [runtime-redirect] {"requestedPath":"/ja/features/documentation/blog/1/agentless-philosophy","redirectTarget":"https://querypie.ai/blog/1/agentless-philosophy",..."} | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 20:08:09 | 307 | `/ko/features/documentation` | [runtime-redirect] {"requestedPath":"/ko/features/documentation","redirectTarget":"https://www.querypie.com/ko/features/documentation","redirectScope":"external","statusCode":307,..."} | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |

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

3. `/posts/event/2`, `/posts/event/3`는 legacy `/posts/...` 계열 stale external/cached 후보로 보입니다. 이번 샘플에서는 `meta-externalagent` user agent와 `referer: null`이 함께 관찰되어 정상 in-site navigation보다 unfurl/bot fetch 가능성이 더 높습니다.

4. `/lingo`는 단건 404로 확인되었습니다. 이번 감사에서는 manual live check를 수행하지 않았으므로 현재 production HTML에서 발생하는 in-site link인지 여부는 별도 확인이 필요합니다.

5. `307`은 기존 redirect 정책에 따른 legacy/canonicalization 동작으로 보입니다. 특히 `/features/documentation/white-paper/17` 및 `/features/demo/acp-features/25/review-audit-logs`가 반복 샘플로 확인되었습니다.

6. `307`/`404` query 모두 50 unique rows에서 멈췄으므로 이 값은 full-day total이 아니라 현재 접근 가능한 Runtime Log sampled evidence입니다.

## 권장 다음 조치

1. 현재 접근 가능한 runtime logs 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
2. scanner/probe path는 redirect-review work에서 제외합니다.
3. credential/config probe noise를 runtime log에서 줄이는 것이 목적이라면 Vercel Firewall/WAF deny/challenge rule을 검토합니다. app-level redirect나 rewrite는 권장하지 않습니다.
4. `/posts/event/2`, `/posts/event/3`, `/lingo`가 다음 cron run에서도 반복되는지 관찰합니다. 단건 외부/unfurl fetch로 유지되면 redirect rule 추가보다는 monitoring note로 충분합니다.
5. `/features/documentation/white-paper/17` 및 `/features/demo/acp-features/25/review-audit-logs` 같은 반복 redirect path는 다음 cron run에서도 증가하는지 관찰합니다.
6. 2026-05-29 전체 완료 일자 데이터를 보존해야 한다면, 현재 cron처럼 24h 접근 가능 window 안에서 계속 누적 업데이트하거나 별도 archival job이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
