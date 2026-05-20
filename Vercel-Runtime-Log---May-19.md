# Vercel Runtime Log - May 19

날짜: 2026-05-19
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
  - `2026-05-19 00:00:00`부터 `2026-05-20 00:00:00`까지
- 실제 데이터 범위:
  - 완료된 KST 기준 하루 창입니다.
- 확인 초점:
  - `(uri, http code)` 기준 non-`200` runtime-log 응답
  - production `5xx` 이슈가 runtime log에 보이는지 여부
  - 접근 가능한 top-set 안의 주요 `404`/`307` 패턴

데이터 무결성 참고:
- Vercel historical log output은 broad/high-volume status query에서 JSON row를 반복 출력하거나 제한된 unique ID 수에서 plateau가 생길 수 있습니다.
- 아래 count는 보이는 행을 dedupe한 top-set count이며, 권위 있는 full-day traffic total이 아닙니다.
- Manual live recheck는 5월 20일에 실행했으므로 5월 19일 로그 집계 창에는 포함되지 않습니다.

## 수집 방법과 조회 동작

이 문서는 현재 Vercel CLI의 historical query 경로를 사용했습니다:

```bash
vercel logs --project corp-web-japan --environment production \
  --since '2026-05-19T00:00:00+09:00' \
  --until '2026-05-20T00:00:00+09:00' \
  --json --no-branch --scope querypie
```

`307`, `404`, `500`, `502`, `503`, `504`는 status-specific query로 별도 확인했습니다. `--level error` 결과는 client-side에서 `5xx` 행만 다시 필터링했습니다.

이번 수집의 측정 메모:
- broad `all` query는 `104` JSON rows를 출력했고, dedupe 후 `50` unique log IDs였습니다.
- broad sample status mix: `307`: 9, `200`: 36, `404`: 5.
- direct `307` query는 `71` JSON rows를 출력했고, dedupe 후 `50` unique log IDs였습니다.
- direct `404` query는 `20` JSON rows를 출력했고, dedupe 후 `20` unique log IDs였습니다.
- direct `500`, `502`, `503`, `504` query는 각각 `0`, `0`, `0`, `0` unique rows를 반환했습니다.
- `--level error` 결과의 client-side `5xx` filter는 `0` unique rows를 반환했습니다.

## 요약

1. 2026-05-19의 현재 접근 가능한 Vercel runtime logs에서는 production `5xx` entry가 보이지 않았습니다.
- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`
- `--level error` client-side `5xx` filter: `0`
- 현재 보이는 신호는 redirect/404 정리 대상, scanner/stale-path noise, 정상 production traffic이며 server-error 불안정성은 아닙니다.

2. May 19 broad sample은 대부분 정상 `200` traffic이며 일부 redirect/canonicalization 및 `404` 행이 보입니다.
- broad unique sample: `50` rows
- broad status mix: `307`: 9, `200`: 36, `404`: 5
- 주요 `200` 예시는 `/`, `/platforms/aip/integrations`, `/contact-us`, introduction deck pages, solutions pages, policy/legal pages입니다.
- 보이는 `404` 행은 config/API/secret probes, WordPress/XML-RPC probes, legacy `/posts/event/*`, malformed quoted legacy URLs, removed preview-style paths입니다.

3. Direct `307` findings는 주로 redirect/canonicalization 증거입니다.
- 보이는 direct `307` top-set: `50` rows
- 반복 경로는 `/solutions/aip/integrations`, `/solutions/acp/integrations`, `/plans`, typo/canonical whitepaper URLs, legacy `/features/...` routes입니다.

4. Direct `404` findings는 저빈도이며 대부분 scanner/stale-path 형태입니다.
- 보이는 direct `404` top-set: `20` rows
- scanner/probe 예시: `/actuator/env`, `/api/env`, `/secrets.json`, `/appsettings.json`, `/api/config`, `/xmlrpc.php`, `/.well-known/traffic-advice`.
- stale/route-policy 예시: `/posts/event/1`, `/posts/event/4`, `/demo/1`, `/t/platforms/aip/integrations`, `/api/og/cookie-preference`.

## 상태별 확인

### A. Broad production top-set

- 출력된 raw JSON lines: `104`
- Unique log IDs: `50`
- unique broad sample의 status mix: `307`: 9, `200`: 36, `404`: 5

Broad sample에서 보이는 상위 `(uri, http code)` pair:

| URI | HTTP code | 보이는 수 |
|---|---:|---:|
| `/` | `200` | 8 |
| `/platforms/aip/integrations` | `200` | 5 |
| `/contact-us` | `200` | 4 |
| `/introduction-deck/1/querypie-aip` | `200` | 3 |
| `/solutions/ai-dashi` | `200` | 3 |
| `/privacy-policy` | `200` | 2 |
| `/terms-of-service` | `200` | 2 |
| `/introduction-deck/2/querypie-acp` | `200` | 2 |
| `/solutions/ai-crew` | `200` | 2 |
| `/ko/features/documentation` | `307` | 1 |
| `/features/documentation/white-paper/17/mcp-security-threats` | `307` | 1 |
| `/features/documentation/blog/9` | `307` | 1 |
| `/features/documentation/blog/9/penetration-testing-standard` | `307` | 1 |
| `/features/documentation/blog/8/secure-login-token-management` | `307` | 1 |
| `/features/documentation/blog/8` | `307` | 1 |
| `/whitepapers/11/efficient-audit-log-management` | `200` | 1 |
| `/ja` | `307` | 1 |
| `/whitepapers/8/secure-login-token-management` | `200` | 1 |
| `/blog` | `200` | 1 |
| `/solutions/aip/integrations` | `307` | 1 |

대표적인 최신 broad rows:

- `2026-05-19 23:59:08 KST` — `307` `/ko/features/documentation` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-redirect] {"requestedPath":"/ko/features/documentation","redirectTarget":"https://www.querypie.com/ko/features/documentation","redirectScope":"external","statusCode":307,"host":"querypie.ai","referer":null,"user`
- `2026-05-19 23:53:10 KST` — `307` `/features/documentation/white-paper/17/mcp-security-threats` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-redirect] {"requestedPath":"/features/documentation/white-paper/17/mcp-security-threats","redirectTarget":"https://querypie.ai/whitepapers/17/mcp-security-threats","redirectScope":"same-origin","statusCode":307,`
- `2026-05-19 23:53:08 KST` — `307` `/features/documentation/blog/9` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-missing-redirect] {"requestedPath":"/features/documentation/blog/9","redirectTarget":"https://www.querypie.com/features/documentation/blog/9","redirectScope":"external","statusCode":307,"host":"querypie.ai","ref`
- `2026-05-19 23:53:07 KST` — `307` `/features/documentation/blog/9/penetration-testing-standard` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-redirect] {"requestedPath":"/features/documentation/blog/9/penetration-testing-standard","redirectTarget":"https://querypie.ai/blog/9/penetration-testing-standard","redirectScope":"same-origin","statusCode":307,`
- `2026-05-19 23:53:05 KST` — `307` `/features/documentation/blog/8/secure-login-token-management` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-redirect] {"requestedPath":"/features/documentation/blog/8/secure-login-token-management","redirectTarget":"https://querypie.ai/blog/8/secure-login-token-management","redirectScope":"same-origin","statusCode":30`
- `2026-05-19 23:53:04 KST` — `307` `/features/documentation/blog/8` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-missing-redirect] {"requestedPath":"/features/documentation/blog/8","redirectTarget":"https://www.querypie.com/features/documentation/blog/8","redirectScope":"external","statusCode":307,"host":"querypie.ai","ref`
- `2026-05-19 23:52:50 KST` — `200` `/privacy-policy` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT`
- `2026-05-19 23:52:50 KST` — `200` `/terms-of-service` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT`

### B. Direct `307` findings

Direct `307` visible top-set: `50` unique rows

| URI | HTTP code | 보이는 수 |
|---|---:|---:|
| `/solutions/aip/integrations` | `307` | 11 |
| `/solutions/acp/integrations` | `307` | 4 |
| `/plans` | `307` | 3 |
| `/whitepapers/24/ai-tranformation-japan` | `307` | 3 |
| `/features/documentation/blog/8/secure-login-token-management` | `307` | 2 |
| `/features/documentation/white-paper/24/ai-tranformation-japan` | `307` | 2 |
| `/ko/features/documentation` | `307` | 1 |
| `/features/documentation/white-paper/17/mcp-security-threats` | `307` | 1 |
| `/features/documentation/blog/9` | `307` | 1 |
| `/features/documentation/blog/9/penetration-testing-standard` | `307` | 1 |
| `/features/documentation/blog/8` | `307` | 1 |
| `/ja` | `307` | 1 |
| `/features/demo/acp-features/23/grant-permissions-users` | `307` | 1 |
| `/events/2/enterprise-ai-security-design-seminar` | `307` | 1 |
| `/blog/8/secure-login-token-management` | `307` | 1 |
| `/api/og/ja` | `307` | 1 |
| `/ja/cookie-preference` | `307` | 1 |
| `/ja/plans` | `307` | 1 |
| `/whitepapers/22/your-architect-vs-ai-agents-MCP%E3%81%A8AI%E3%82%A8%E3%83%BC%E3%82%B8%E3%82%A7%E3%83%B3%E3%83%88%E3%81%8C%E5%AF%BE%E6%B1%BA%EF%BC%9A%E3%81%82%E3%81%AA%E3%81%9F%E3%81%AE%E8%A8%AD%E8%A8%88%E3%81%AF%E5%AE%89%E5%85%A8%E3%81%8B%EF%BC%9F` | `307` | 1 |
| `/features/demo` | `307` | 1 |

대표적인 최신 `307` rows:

- `2026-05-19 23:59:08 KST` — `307` `/ko/features/documentation` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-redirect] {"requestedPath":"/ko/features/documentation","redirectTarget":"https://www.querypie.com/ko/features/documentation","redirectScope":"external","statusCode":307,"host":"querypie.ai","referer":null,"user`
- `2026-05-19 23:53:10 KST` — `307` `/features/documentation/white-paper/17/mcp-security-threats` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-redirect] {"requestedPath":"/features/documentation/white-paper/17/mcp-security-threats","redirectTarget":"https://querypie.ai/whitepapers/17/mcp-security-threats","redirectScope":"same-origin","statusCode":307,`
- `2026-05-19 23:53:08 KST` — `307` `/features/documentation/blog/9` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-missing-redirect] {"requestedPath":"/features/documentation/blog/9","redirectTarget":"https://www.querypie.com/features/documentation/blog/9","redirectScope":"external","statusCode":307,"host":"querypie.ai","ref`
- `2026-05-19 23:53:07 KST` — `307` `/features/documentation/blog/9/penetration-testing-standard` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-redirect] {"requestedPath":"/features/documentation/blog/9/penetration-testing-standard","redirectTarget":"https://querypie.ai/blog/9/penetration-testing-standard","redirectScope":"same-origin","statusCode":307,`
- `2026-05-19 23:53:05 KST` — `307` `/features/documentation/blog/8/secure-login-token-management` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-redirect] {"requestedPath":"/features/documentation/blog/8/secure-login-token-management","redirectTarget":"https://querypie.ai/blog/8/secure-login-token-management","redirectScope":"same-origin","statusCode":30`
- `2026-05-19 23:53:04 KST` — `307` `/features/documentation/blog/8` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-missing-redirect] {"requestedPath":"/features/documentation/blog/8","redirectTarget":"https://www.querypie.com/features/documentation/blog/8","redirectScope":"external","statusCode":307,"host":"querypie.ai","ref`
- `2026-05-19 23:33:21 KST` — `307` `/ja` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-redirect] {"requestedPath":"/ja","redirectTarget":"https://querypie.ai/","redirectScope":"same-origin","statusCode":307,"host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Linux; Android 6.0.1; Nexus 5`
- `2026-05-19 23:23:49 KST` — `307` `/solutions/aip/integrations` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-redirect] {"requestedPath":"/solutions/aip/integrations","redirectTarget":"https://querypie.ai/platforms/aip/integrations?category=0","redirectScope":"same-origin","statusCode":307,"host":"querypie.ai","referer"`

해석:
- `/solutions/aip/integrations` currently redirects to the local `/platforms/aip/integrations` page.
- `/solutions/acp/integrations` still forwards to upstream `www.querypie.com` as of the live recheck.
- `/whitepapers/24/ai-tranformation-japan` is a typo/canonicalization redirect to `/whitepapers/24/ai-transformation-japan`.
- `/plans` returned `200` in the later live recheck, so earlier `307` rows should be treated as time/deployment-specific redirect evidence, not necessarily current behavior.
- legacy `/features/...` rows are forwarding/canonicalization entries and do not indicate application failure by themselves.

### C. Direct `404` findings

Direct `404` visible top-set: `20` unique rows

| URI | HTTP code | 보이는 수 |
|---|---:|---:|
| `/xmlrpc.php` | `404` | 2 |
| `/.well-known/traffic-advice` | `404` | 2 |
| `/actuator/env` | `404` | 1 |
| `/api/env` | `404` | 1 |
| `/secrets.json` | `404` | 1 |
| `/appsettings.json` | `404` | 1 |
| `/api/config` | `404` | 1 |
| `/posts/event/1` | `404` | 1 |
| `/demo/1` | `404` | 1 |
| `/t/platforms/aip/integrations` | `404` | 1 |
| `/%E2%80%9C/features/demo/use-cases/24/aws-solutions-architect-ai-agent%E2%80%9D` | `404` | 1 |
| `/debug` | `404` | 1 |
| `/tmp/http4kexample` | `404` | 1 |
| `/render_html` | `404` | 1 |
| `/greet` | `404` | 1 |
| `/touch_file` | `404` | 1 |
| `/api/og/cookie-preference` | `404` | 1 |
| `/posts/event/4` | `404` | 1 |

대표적인 최신 `404` rows:

- `2026-05-19 23:16:19 KST` — `404` `/actuator/env` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/actuator/env","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; ClaudeBot/1.0; +claudebot@anthropic.com)"}`
- `2026-05-19 23:16:19 KST` — `404` `/api/env` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/api/env","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)"}`
- `2026-05-19 23:16:19 KST` — `404` `/secrets.json` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/secrets.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; YandexBot/3.0; +http://yandex.com/bots)"}`
- `2026-05-19 23:16:19 KST` — `404` `/appsettings.json` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/appsettings.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; ClaudeBot/1.0; +claudebot@anthropic.com)"}`
- `2026-05-19 23:16:19 KST` — `404` `/api/config` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/api/config","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (compatible; ClaudeBot/1.0; +claudebot@anthropic.com)"}`
- `2026-05-19 22:41:50 KST` — `404` `/posts/event/1` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/posts/event/1","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Linux; Android 6.0.1; Nexus 5X Build/MMB29P) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/148.0.7778.96 Mobil`
- `2026-05-19 21:05:13 KST` — `404` `/xmlrpc.php` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/xmlrpc.php","host":"querypie.ai","referer":null,"userAgent":"Jetpack by WordPress.com"}`
- `2026-05-19 20:28:16 KST` — `404` `/xmlrpc.php` — source `serverless`, deployment `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` — `[runtime-404] {"requestedPath":"/xmlrpc.php","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Windows NT 6.2; x64) AppleWebKit/537.36 (KHTML, like Gecko) Opera/61.0.0.0 Safari/537.36"}`

해석:
- The config/API/secret paths are scanner/probe noise and should not become redirects.
- `/xmlrpc.php` is WordPress exploit/discovery noise.
- `/posts/event/*` rows are legacy-route shaped and remain 404 in the live recheck; treat them as stale external/bookmarked/crawler traffic unless a separate current-link audit proves first-party emission.
- `/demo/1` and `/t/platforms/aip/integrations` are not current public routes and remain 404 in the live recheck.
- The malformed smart-quoted legacy use-case URL should be treated as malformed inbound traffic, not a redirect candidate by default.

### D. Direct `5xx` findings

- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`
- `--level error` client-side `5xx` filter: `0`

확인한 status-specific query 기준으로 이 window에서는 production `5xx` runtime-log entry가 보이지 않았습니다.

## 로그 수집 후 manual live recheck

Manual live recheck는 5월 20일에 실행했으므로 5월 19일 로그 집계 창에는 포함되지 않습니다.

- [production] `/solutions/aip/integrations` -> `307 -> https://querypie.ai/platforms/aip/integrations -> 200`
- [production] `/solutions/acp/integrations` -> `307 -> https://www.querypie.com/solutions/acp/integrations -> 200`
- [production] `/plans` -> `200`
- [production] `/whitepapers/24/ai-tranformation-japan` -> `307 -> /whitepapers/24/ai-transformation-japan -> 200`
- [production] `/features/documentation/blog/8/secure-login-token-management` -> `307 -> https://querypie.ai/blog/8/secure-login-token-management -> 307 -> /blog/8/querypie-product-managers -> 200`
- [production] `/posts/event/1` -> `404`
- [production] `/demo/1` -> `404`
- [production] `/t/platforms/aip/integrations` -> `404`
- [production] `/xmlrpc.php` -> `404`
- [production] `/.well-known/traffic-advice` -> `404`
- [production] `/actuator/env` -> `404`
- [production] `/api/env` -> `404`
- [production] `/secrets.json` -> `404`
- [production] `/appsettings.json` -> `404`
- [production] `/api/config` -> `404`

해석:
- The representative redirect rows mostly still resolve to either local canonical pages or upstream forwarding targets.
- The representative scanner/probe and stale legacy paths remain 404.
- `/plans` differs from the sampled direct `307` evidence and returned `200` in the later live check, so it should not be treated as a current redirect issue based only on the historical sample.

## 실무적 결론

1. 2026-05-19 접근 가능한 runtime logs 기준으로 active production server-error incident를 보이지 않습니다.

2. 주요 운영 신호는 redirect/canonicalization 및 저빈도 404 housekeeping입니다.
- redirect/canonicalization: `/solutions/aip/integrations`, `/solutions/acp/integrations`, `/whitepapers/24/...`, `/features/...`, `/ja`, and locale-prefixed forwarding rows
- 404/probe: config/API/secret discovery, WordPress/XML-RPC probing, `/.well-known/traffic-advice`
- stale/malformed inbound paths: `/posts/event/*`, `/demo/1`, `/t/platforms/aip/integrations`, malformed smart-quoted legacy use-case URL

3. Vercel CLI historical output은 high-volume query에서 행을 반복 출력하거나 plateau가 생길 수 있으므로, 보이는 count는 sampled top-set evidence로 해석해야 합니다.

## 권장 다음 조치

1. 현재 접근 가능한 runtime logs 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.

2. 명시적인 product evidence가 없으면 scanner/probe path는 redirect-review work에서 제외합니다.

3. If route-policy follow-up is desired, review only product-relevant redirect decisions such as `/solutions/acp/integrations` upstream forwarding or whitepaper 24 canonicalization; do not turn scanner/probe paths into redirects.

---

*Hermes Agent가 생성한 보고서입니다.*
