# Vercel Runtime Log - May 20

날짜: 2026-05-20
감사 수행 시각: 2026-05-20 12:27:36 KST
저장소 위키: `querypie/corp-web-japan`
참고 페이지:
- [Vercel Runtime Log - Apr 25](Vercel-Runtime-Log---Apr-25)
- [Vercel Runtime Log - Apr 25 through Apr 27](Vercel-Runtime-Log---Apr-25-and-Apr-27)
- [Vercel Runtime Log - Apr 28 through May 5](Vercel-Runtime-Log---Apr-28-through-May-5)
- [Vercel Runtime Log - May 6](Vercel-Runtime-Log---May-6)
- [Vercel Runtime Log - May 7](Vercel-Runtime-Log---May-7)
- [Vercel Runtime Log - May 8](Vercel-Runtime-Log---May-8)
- [Vercel Runtime Log - May 13](Vercel-Runtime-Log---May-13)
- [Vercel Runtime Log - May 14](Vercel-Runtime-Log---May-14)
- [Vercel Runtime Log - May 15](Vercel-Runtime-Log---May-15)
- [Vercel Runtime Log - May 16](Vercel-Runtime-Log---May-16)
- [Vercel Runtime Log - May 17](Vercel-Runtime-Log---May-17)
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `204556be37619990b33b6fd99ec2f42794eb8f0e` (`docs: document search and analytics consoles (#577)`)
Vercel 프로젝트: `corp-web-japan`

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창:
  - `2026-05-20 00:00:00`부터 `2026-05-21 00:00:00`까지
- 실제 데이터 범위:
  - 당일 진행 중인 로그이며 감사 시각까지의 부분 데이터입니다. broad sample에서 확인된 최신 행은 `2026-05-20 12:25:00 KST` 부근입니다.
- 확인 초점:
  - `(uri, http code)` 기준 non-`200` runtime-log 응답
  - production `5xx` 이슈가 runtime log에 보이는지 여부
  - 접근 가능한 top-set 안의 주요 `404`/`307` 패턴

데이터 무결성 참고:
- Vercel historical log output은 broad/high-volume status query에서 JSON row를 반복 출력하거나 제한된 unique ID 수에서 plateau가 생길 수 있습니다.
- 아래 count는 보이는 행을 dedupe한 top-set count이며, 권위 있는 full-day traffic total이 아닙니다.
- Manual live recheck는 로그 수집 후 실행했으므로, 5월 20일 창을 나중에 재계산하면 일부 self-check 요청이 포함될 수 있습니다.

## 수집 방법과 조회 동작

이 문서는 현재 Vercel CLI의 historical query 경로를 사용했습니다:

```bash
vercel logs --project corp-web-japan --environment production \
  --since '2026-05-20T00:00:00+09:00' \
  --until '2026-05-21T00:00:00+09:00' \
  --json --no-branch --scope querypie
```

`307`, `404`, `500`, `502`, `503`, `504`는 status-specific query로 별도 확인했습니다. `--level error` 결과는 client-side에서 `5xx` 행만 다시 필터링했습니다.

이번 수집의 측정 메모:
- broad `all` query는 `121` JSON rows를 출력했고, dedupe 후 `50` unique log IDs였습니다.
- broad sample status mix: `200`: 47, `307`: 3.
- direct `307` query는 `66` JSON rows를 출력했고, dedupe 후 `50` unique log IDs였습니다.
- direct `404` query는 `14` JSON rows를 출력했고, dedupe 후 `14` unique log IDs였습니다.
- direct `500`, `502`, `503`, `504` query는 각각 `0`, `0`, `0`, `0` unique rows를 반환했습니다.
- `--level error` 결과의 client-side `5xx` filter는 `0` unique rows를 반환했습니다.

## 요약

1. 2026-05-20의 현재 접근 가능한 Vercel runtime logs에서는 production `5xx` entry가 보이지 않았습니다.
- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`
- `--level error` client-side `5xx` filter: `0`
- 현재 보이는 신호는 redirect/404 정리 대상, scanner/stale-path noise, 정상 production traffic이며 server-error 불안정성은 아닙니다.

2. May 20 broad sample은 대부분 정상 `200` traffic이며 일부 redirect/canonicalization 행이 보입니다.
- broad unique sample: `50` rows
- broad status mix: `200`: 47, `307`: 3
- 주요 `200` 예시는 `/`, `/manuals`, platform pages, solution pages, use-cases/demo indexes, event details, manual details입니다.
- broad sample에는 `404`가 없었지만, direct `404` query에서 소수의 runtime-visible 404 행이 확인됐습니다.

3. Direct `307` findings는 주로 redirect/canonicalization 증거입니다.
- 보이는 direct `307` top-set: `50` rows
- 반복 경로는 introduction-deck aliases, `/features/documentation`, `/features/demo`, legacy use-case/whitepaper/blog routes 및 typo/canonical whitepaper URLs입니다.

4. Direct `404` findings는 저빈도이며 대부분 scanner/stale-path 형태입니다.
- 보이는 direct `404` top-set: `14` rows
- scanner/probe 예시: `/appsettings.json`, `/actuator/env`, `/api/config`, `/api/env`, `/secrets.json`, `/.well-known/traffic-advice`, XML-RPC/WordPress-shaped paths.
- stale/route-policy 예시: `/posts/event/6`, `/events/6/kansai-ai-meetup-vol-3`, `/api/og/ja/company/news`, 그리고 long encoded event URL 1건입니다.

## 상태별 확인

### A. Broad production top-set

- 출력된 raw JSON lines: `121`
- Unique log IDs: `50`
- unique broad sample의 status mix: `200`: 47, `307`: 3

Broad sample에서 보이는 상위 `(uri, http code)` pair:

| URI | HTTP code | 보이는 수 |
|---|---:|---:|
| `/` | `200` | 3 |
| `/manuals` | `200` | 2 |
| `/platforms/aip` | `200` | 2 |
| `/platforms/acp` | `200` | 2 |
| `/services/fde` | `200` | 2 |
| `/solutions/ai-crew` | `200` | 2 |
| `/solutions/ai-dashi` | `200` | 2 |
| `/use-cases` | `200` | 2 |
| `/demo/aip` | `200` | 2 |
| `/demo/acp` | `200` | 2 |
| `/events/21/air-company-querypie-ai-webinar` | `200` | 1 |
| `/manuals/5/acp-manual` | `200` | 1 |
| `/manuals/6/aip-manual` | `200` | 1 |
| `/manuals/4/acp-api-reference` | `200` | 1 |
| `/manuals/7/acp-release-notes` | `200` | 1 |
| `/events/16/air-company-querypie-zerotrust-webinar` | `200` | 1 |
| `/events/23/air-company-querypie-ai-webinar` | `200` | 1 |
| `/events/28/air-company-ai-agent-security-webinar` | `200` | 1 |
| `/events/24/air-company-querypie-ai-webinar` | `200` | 1 |
| `/use-cases/11/security-audit-agent` | `200` | 1 |

대표적인 최신 broad rows:

- `2026-05-20 12:25:00 KST` — `200` `/events/21/air-company-querypie-ai-webinar` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT`
- `2026-05-20 12:24:08 KST` — `200` `/manuals/5/acp-manual` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT`
- `2026-05-20 12:24:08 KST` — `200` `/manuals/6/aip-manual` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT`
- `2026-05-20 12:24:08 KST` — `200` `/manuals/4/acp-api-reference` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT`
- `2026-05-20 12:24:08 KST` — `200` `/manuals/7/acp-release-notes` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT`
- `2026-05-20 12:24:05 KST` — `200` `/manuals` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT`
- `2026-05-20 12:22:05 KST` — `200` `/` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT`
- `2026-05-20 12:22:04 KST` — `200` `/` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT`

### B. Direct `307` findings

Direct `307` visible top-set: `50` unique rows

| URI | HTTP code | 보이는 수 |
|---|---:|---:|
| `/features/documentation/acp-introduction-download` | `307` | 4 |
| `/features/documentation` | `307` | 4 |
| `/features/demo` | `307` | 2 |
| `/ja/features/demo/use-cases/11/security-audit-agent` | `307` | 1 |
| `/ja/features/documentation/white-paper/16/next-step-mcp-pam` | `307` | 1 |
| `/features/demo/webinars/5/ztna-security-prisma-access` | `307` | 1 |
| `/whitepapers/24/null` | `307` | 1 |
| `/whitepapers/24/ai-tranformation-japan` | `307` | 1 |
| `/features/documentation/white-paper/24/ai-tranformation-japan` | `307` | 1 |
| `/features/demo/use-cases/1/allganize-changsu-lee` | `307` | 1 |
| `/ja/features/documentation/aip-introduction-download` | `307` | 1 |
| `/features/documentation/white-paper/15/redefining-pam-for-the-mcp-era` | `307` | 1 |
| `/ja/features/documentation/white-paper/15/redefining-pam-for-the-mcp-era` | `307` | 1 |
| `/plans` | `307` | 1 |
| `/features/documentation/aip-introduction-download` | `307` | 1 |
| `/features/documentation/blog/28/ai-security-threat-map-2026-cxo` | `307` | 1 |
| `/features/demo/use-cases/28/quotation-analyze-ai-agent` | `307` | 1 |
| `/ja/features/documentation/white-paper/17/ai-autonomous-access-control` | `307` | 1 |
| `/ja/features/documentation/blog/24/top-pam-solutions` | `307` | 1 |
| `/features/documentation/blog/24/top-pam-solutions` | `307` | 1 |

대표적인 최신 `307` rows:

- `2026-05-20 12:08:06 KST` — `307` `/ja/features/demo/use-cases/11/security-audit-agent` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-redirect] {"requestedPath":"/ja/features/demo/use-cases/11/security-audit-agent","redirectTarget":"https://querypie.ai/use-cases/11/security-audit-agent","redirectScope":"same-origin","statusCode":307,"host":"qu`
- `2026-05-20 12:08:01 KST` — `307` `/ja/features/documentation/white-paper/16/next-step-mcp-pam` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-redirect] {"requestedPath":"/ja/features/documentation/white-paper/16/next-step-mcp-pam","redirectTarget":"https://querypie.ai/whitepapers/16/next-step-mcp-pam","redirectScope":"same-origin","statusCode":307,"ho`
- `2026-05-20 12:03:23 KST` — `307` `/features/demo` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-missing-redirect] {"requestedPath":"/features/demo","redirectTarget":"https://www.querypie.com/features/demo?category=aip-features","redirectScope":"external","statusCode":307,"host":"querypie.ai","referer":null`
- `2026-05-20 11:56:09 KST` — `307` `/features/demo/webinars/5/ztna-security-prisma-access` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT`
- `2026-05-20 11:23:35 KST` — `307` `/whitepapers/24/null` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT`
- `2026-05-20 11:23:07 KST` — `307` `/whitepapers/24/ai-tranformation-japan` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT`
- `2026-05-20 11:23:05 KST` — `307` `/features/documentation/white-paper/24/ai-tranformation-japan` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-redirect] {"requestedPath":"/features/documentation/white-paper/24/ai-tranformation-japan","redirectTarget":"https://querypie.ai/whitepapers/24/ai-tranformation-japan","redirectScope":"same-origin","statusCode":`
- `2026-05-20 11:12:19 KST` — `307` `/features/demo/use-cases/1/allganize-changsu-lee` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-redirect] {"requestedPath":"/features/demo/use-cases/1/allganize-changsu-lee","redirectTarget":"https://querypie.ai/use-cases/1/allganize-changsu-lee","redirectScope":"same-origin","statusCode":307,"host":"query`

해석:
- `/features/documentation/acp-introduction-download` redirects to the local introduction-deck detail page.
- `/features/documentation` and `/features/demo` still forward to upstream `www.querypie.com` as of the live recheck.
- `/whitepapers/24/null` and `/whitepapers/24/ai-tranformation-japan` are canonicalization/typo-shaped rows around whitepaper 24.
- legacy `/features/...` and locale-prefixed rows are forwarding/canonicalization entries and do not indicate application failure by themselves.

### C. Direct `404` findings

Direct `404` visible top-set: `14` unique rows

| URI | HTTP code | 보이는 수 |
|---|---:|---:|
| `/posts/event/6` | `404` | 1 |
| `/.well-known/traffic-advice` | `404` | 1 |
| `/appsettings.json` | `404` | 1 |
| `/actuator/env` | `404` | 1 |
| `/api/config` | `404` | 1 |
| `/api/env` | `404` | 1 |
| `/secrets.json` | `404` | 1 |
| `/events/20/air-company-querypie-mcp-webinar-%E3%80%909/25(%E6%9C%A8)%E3%82%A6%E3%82%A7%E3%83%93%E3%83%8A%E3%83%BC%E3%80%91%E3%80%8C%E6%88%90%E6%9E%9C%E3%81%AB%E7%9B%B4%E7%B5%90%EF%BC%81MCP%E6%B4%BB%E7%94%A8%E4%BA%8B%E4%BE%8B%E3%80%8D` | `404` | 1 |
| `/cgi-bin/mt/mt-xmlrpc.cgi` | `404` | 1 |
| `/mt/mt-xmlrpc.cgi` | `404` | 1 |
| `/%E2%80%9C/features/demo/use-cases/24/aws-solutions-architect-ai-agent%E2%80%9D` | `404` | 1 |
| `/api/og/ja/company/news` | `404` | 1 |
| `/events/6/kansai-ai-meetup-vol-3` | `404` | 1 |
| `/wp-includes/css/buttons.css` | `404` | 1 |

대표적인 최신 `404` rows:

- `2026-05-20 11:30:31 KST` — `404` `/posts/event/6` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/posts/event/6","host":"querypie.ai","referer":null,"userAgent":"meta-externalagent/1.1 (+https://developers.facebook.com/docs/sharing/webmasters/crawler)"}`
- `2026-05-20 09:27:57 KST` — `404` `/.well-known/traffic-advice` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/.well-known/traffic-advice","host":"querypie.ai","referer":null,"userAgent":"Chrome Privacy Preserving Prefetch Proxy"}`
- `2026-05-20 04:40:14 KST` — `404` `/appsettings.json` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/appsettings.json","host":"querypie.ai","referer":"https://www.querypie.ai/appsettings.json","userAgent":"Mozilla/5.0 (compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)"`
- `2026-05-20 04:40:14 KST` — `404` `/actuator/env` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/actuator/env","host":"querypie.ai","referer":"https://www.querypie.ai/actuator/env","userAgent":"Mozilla/5.0 (compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)"}`
- `2026-05-20 04:40:14 KST` — `404` `/api/config` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/api/config","host":"querypie.ai","referer":"https://www.querypie.ai/api/config","userAgent":"Mozilla/5.0 (compatible; Google-CloudVertexBot; +https://cloud.google.com/vertex-ai-bot)"}`
- `2026-05-20 04:40:14 KST` — `404` `/api/env` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/api/env","host":"querypie.ai","referer":"https://www.querypie.ai/api/env","userAgent":"Mozilla/5.0 (compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)"}`
- `2026-05-20 04:40:14 KST` — `404` `/secrets.json` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/secrets.json","host":"querypie.ai","referer":"https://www.querypie.ai/secrets.json","userAgent":"Mozilla/5.0 (compatible; YandexBot/3.0; +http://yandex.com/bots)"}`
- `2026-05-20 04:24:43 KST` — `404` `/events/20/air-company-querypie-mcp-webinar-%E3%80%909/25(%E6%9C%A8)%E3%82%A6%E3%82%A7%E3%83%93%E3%83%8A%E3%83%BC%E3%80%91%E3%80%8C%E6%88%90%E6%9E%9C%E3%81%AB%E7%9B%B4%E7%B5%90%EF%BC%81MCP%E6%B4%BB%E7%94%A8%E4%BA%8B%E4%BE%8B%E3%80%8D` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/events/20/air-company-querypie-mcp-webinar-%E3%80%909/25(%E6%9C%A8)%E3%82%A6%E3%82%A7%E3%83%93%E3%83%8A%E3%83%BC%E3%80%91%E3%80%8C%E6%88%90%E6%9E%9C%E3%81%AB%E7%9B%B4%E7%B5%90%EF%BC%81MCP`

해석:
- The config/API/secret paths are scanner/probe noise and should not become redirects.
- `/posts/event/6` is legacy `/posts/` shaped traffic and remains 404 in the live recheck.
- `/events/6/kansai-ai-meetup-vol-3` also remains 404 in the live recheck; treat it as a route/content follow-up candidate only if an explicit source-link audit shows current first-party or required external usage.
- `/api/og/ja/company/news` remains 404 and looks like stale OG-image/API probing for a legacy company news route.
- XML-RPC/WordPress-shaped paths and `/.well-known/traffic-advice` are scanner/crawler noise.

### D. Direct `5xx` findings

- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`
- `--level error` client-side `5xx` filter: `0`

확인한 status-specific query 기준으로 이 window에서는 production `5xx` runtime-log entry가 보이지 않았습니다.

## 로그 수집 후 manual live recheck

Manual live recheck는 로그 수집 후 실행했으므로, 5월 20일 창을 나중에 재계산하면 일부 self-check 요청이 포함될 수 있습니다.

- [production] `/features/documentation/acp-introduction-download` -> `307 -> https://querypie.ai/introduction-deck/2/querypie-acp -> 200`
- [production] `/features/documentation` -> `307 -> https://www.querypie.com/features/documentation -> 200`
- [production] `/features/demo` -> `307 -> https://www.querypie.com/features/demo -> 200`
- [production] `/whitepapers/24/ai-tranformation-japan` -> `307 -> /whitepapers/24/ai-transformation-japan -> 200`
- [production] `/solutions/aip/integrations` -> `307 -> https://querypie.ai/platforms/aip/integrations -> 200`
- [production] `/solutions/acp/integrations` -> `307 -> https://www.querypie.com/solutions/acp/integrations -> 200`
- [production] `/posts/event/6` -> `404`
- [production] `/.well-known/traffic-advice` -> `404`
- [production] `/appsettings.json` -> `404`
- [production] `/actuator/env` -> `404`
- [production] `/api/config` -> `404`
- [production] `/api/env` -> `404`
- [production] `/secrets.json` -> `404`
- [production] `/events/6/kansai-ai-meetup-vol-3` -> `404`
- [production] `/api/og/ja/company/news` -> `404`

해석:
- The representative redirect rows mostly still resolve to either local canonical pages or upstream forwarding targets.
- The representative scanner/probe and stale legacy paths remain 404.
- Because this is a current-day partial report, later same-day runtime-log recomputation may include these manual checks.

## 실무적 결론

1. 2026-05-20 접근 가능한 runtime logs 기준으로 active production server-error incident를 보이지 않습니다.

2. 주요 운영 신호는 redirect/canonicalization 및 저빈도 404 housekeeping입니다.
- redirect/canonicalization: introduction-deck aliases, `/features/documentation`, `/features/demo`, legacy use-case/whitepaper/blog routes, and whitepaper 24 canonicalization rows
- 404/probe: config/API/secret discovery, XML-RPC/WordPress-shaped paths, `/.well-known/traffic-advice`
- stale/route-policy candidates: `/posts/event/6`, `/events/6/kansai-ai-meetup-vol-3`, `/api/og/ja/company/news`

3. Vercel CLI historical output은 high-volume query에서 행을 반복 출력하거나 plateau가 생길 수 있으므로, 보이는 count는 sampled top-set evidence로 해석해야 합니다.

## 권장 다음 조치

1. 현재 접근 가능한 runtime logs 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.

2. 명시적인 product evidence가 없으면 scanner/probe path는 redirect-review work에서 제외합니다.

3. If route-policy follow-up is desired, separately audit whether `/events/6/kansai-ai-meetup-vol-3` or `/api/og/ja/company/news` are emitted by any current first-party page before deciding on a redirect or content fix.

---

*Hermes Agent가 생성한 보고서입니다.*
