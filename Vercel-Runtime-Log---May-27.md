# Vercel Runtime Log - May 27

날짜: 2026-05-27
감사 수행 시각: 2026-05-27 15:00 KST
저장소 위키: `querypie/corp-web-japan`
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-05-27 00:00:00 KST ~ 2026-05-27 15:00:00 KST
저장소 `origin/main` 컨텍스트: `bf23acf` — test: add stage sitemap E2E workflow (#581)

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-27 00:00:00`부터 감사 시각(`15:00 KST`)까지
- 실제 데이터 범위: 당일 진행 중인 로그이며 감사 시각까지의 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 본 감사는 당일 15:00 KST에 수행되었으므로, 보고된 수치는 00:00~15:00 구간의 부분 데이터입니다.

## 요약

1. `2026-05-27` 00:00~15:00 KST 접근 가능한 Vercel runtime logs 기준으로 production `5xx` entry가 보이지 않았습니다.
   - direct `500`: `0`
   - direct `502`: `0`
   - direct `503`: `0`
   - direct `504`: `0`
   - `--level error` client-side `5xx` filter: `0`

2. `307`은 legacy 경로 및 canonicalization redirect 패턴이 `50` unique rows로 확인되었습니다. `308`은 없습니다.

3. `404`는 현재일 00:00~15:00 창에서 `10` unique rows입니다. 대부분 scanner/bot noise이며, `/en`은 14:23 KST에 발생한 단일 요청입니다. `/assets/image/whitepapers/24/thumbnail.png`는 Google referrer를 가진 단일 stale asset 링크입니다.

4. 구체적인 5xx runtime error 신호가 없으므로, 현재까지 server-error 불안정성은 없는 것으로 판단됩니다.

## 상태 코드별 요약

| 상태 | 확인된 샘플 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 | legacy `/features/documentation/*`, `/features/demo/*`, `/solutions/*`, `/plans` 등 콘텐츠 경로 redirect |
| 308 | 0 | 없음 |
| 404 | 10 | scanner noise (`/.well-known/traffic-advice` 4건, `/sitemaps.xml`, `/sitemap.xml.gz`, `/posts/event/3`, `/internal.`), 단일 언어 접근 (`/en`), stale asset (`/assets/image/whitepapers/24/thumbnail.png`) |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | 5xx 없음 |

## 주요 307 / 리다이렉트 패턴

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 10 | `/solutions/aip/integrations` | redirect | same-origin `https://querypie.ai/platforms/aip/integrations?category=*` |
| 4 | `/solutions/acp/integrations` | redirect | external `https://www.querypie.com/solutions/acp/integrations?category=*` |
| 2 | `/company/news` | redirect | empty message |
| 2 | `/plans` | redirect | empty message |
| 1 | `/whitepapers/5` | redirect | empty message |
| 1 | `/api/og/ja` | redirect | external `https://www.querypie.com/api/og/ja` — `bingbot/2.0` |
| 1 | `/events/4/aip-mcp-hands-on-workshop` | redirect | empty message |
| 1 | `/features/documentation/white-paper/5-preventing-command-bypass` | redirect | external `https://www.querypie.com/...` — `LinkupBot` |
| 1 | `/features/documentation/white-paper/2-shell-native-command-control` | redirect | external `https://www.querypie.com/...` — `LinkupBot` |
| 1 | `/ja/solutions/aip` | redirect | external `https://www.querypie.com/ja/solutions/aip` |
| 1 | `/solutions/aip/usage-based-llm` | redirect | external `https://www.querypie.com/solutions/aip/usage-based-llm` |
| 1 | `/ja/features/demo/webinars/27/air-company-ai-agent-security-webinar` | redirect | external `https://www.querypie.com/ja/...` |
| 1 | `/ko/company/about-us` | redirect | external `https://www.querypie.com/ko/company/about-us` |
| 1 | `/features/demo/acp-features/10/submit-server-access-workflow` | redirect | external `https://www.querypie.com/...` |
| 1 | `/features/documentation/white-paper/16/next-step-mcp-pam` | redirect | same-origin `https://querypie.ai/whitepapers/16/next-step-mcp-pam` |
| 1 | `/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` | redirect | same-origin `https://querypie.ai/whitepapers/28/ai-agent-guardrails-governance-2026` |
| 1 | `/events/13/querypie-kubernetes-management-ko` | redirect | empty message |
| 1 | `/whitepapers/25/ai-transformation-japan` | redirect | empty message |
| 1 | `/events/9/querypie-databases-nosql-ledger-ko` | redirect | empty message |
| 1 | `/events/7/querypie-integrations-scim-slack-vault-ko` | redirect | empty message |
| 1 | `/blog/26/mitoco-buddy-release` | redirect | empty message |
| 1 | `/blog/25/terrasky-mitoco-buddy` | redirect | empty message |
| 1 | `/events/11/querypie-server-management-ko` | redirect | empty message |
| 1 | `/blog/23/querypie-payroll-partnership` | redirect | empty message |
| 1 | `/whitepapers/24/ai-tranformation-japan` | redirect | empty message |
| 1 | `/features/demo` | redirect | external `https://www.querypie.com/features/demo` |
| 1 | `/features/documentation` | redirect | external `https://www.querypie.com/features/documentation` |
| 1 | `/ja/features/documentation` | redirect | external `https://www.querypie.com/ja/features/documentation` |
| 1 | `/events/3/querypie-ai-summit-2026` | redirect | empty message |
| 1 | `/ja/plans` | redirect | external `https://www.querypie.com/ja/plans` |
| 1 | `/ko/features/documentation/white-paper/16/next-step-mcp-pam` | redirect | external `https://www.querypie.com/ko/...` |
| 1 | `/whitepapers/17/mcp-security-threats` | redirect | empty message |
| 1 | `/blog/9/penetration-testing-standard` | redirect | empty message |
| 1 | `/blog/8/secure-login-token-management` | redirect | empty message |
| 1 | `/features/documentation/white-paper/17/mcp-security-threats` | redirect | same-origin `https://querypie.ai/whitepapers/17/mcp-security-threats` |
| 1 | `/features/documentation/blog/9` | redirect | external `https://www.querypie.com/features/documentation/blog/9` |

## 주요 404 패턴

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 4 | `/.well-known/traffic-advice` | scanner-noise | `Chrome Privacy Preserving Prefetch Proxy` |
| 1 | `/en` | unknown | `Mozilla/5.0 ... Chrome/148...` 단일 요청, referrer 없음 |
| 1 | `/internal.` | scanner-noise | 단일 요청, referrer 없음 |
| 1 | `/assets/image/whitepapers/24/thumbnail.png` | stale-asset | referrer `https://google.com` |
| 1 | `/sitemaps.xml` | scanner-noise | `bingbot/2.0` crawler |
| 1 | `/posts/event/3` | scanner-noise | `meta-externalagent/1.1` crawler |
| 1 | `/sitemap.xml.gz` | scanner-noise | `bingbot/2.0` crawler |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

## 운영적 해석

1. `5xx` 이슈는 runtime log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.

2. `404`는 현재일 00:00~15:00 구간에서 `10`건 확인되었으며, 대부분 크롤러/bot noise(`/.well-known/traffic-advice` 4건, `/sitemaps.xml`, `/sitemap.xml.gz`, `/posts/event/3`)와 단일 접미사 오류(`/internal.`), 단일 언어 접근(`/en`), 그리고 Google referrer를 가진 stale asset 링크(`/assets/image/whitepapers/24/thumbnail.png`)로 구성됩니다. 콘텐츠/애플리케이션 관련 반복 404는 없습니다. 09:00 시점에는 `3`건, 12:00 시점에는 `7`건, 15:00 시점에는 `10`건으로 점진적으로 증가하고 있습니다.

3. `307`은 legacy `/features/documentation/*`, `/features/demo/*`, `/solutions/*` 경로의 redirect가 대부분입니다. `/solutions/aip/integrations`는 same-origin redirect(10건), `/solutions/acp/integrations`는 external redirect(4건)로, 기존 redirect 정책의 정상 동작으로 보입니다. `/plans`(2건), `/company/news`(2건)는 단순 redirect입니다. `/api/og/ja`는 `bingbot`의 외부 redirect 요청입니다.

4. `308`은 이 window에서 확인되지 않았습니다.

## 권장 다음 조치

1. 현재 접근 가능한 runtime logs 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
2. scanner/probe path는 redirect-review work에서 제외합니다.
3. `/assets/image/whitepapers/24/thumbnail.png`는 단일 stale 외부 링크로 runtime log 기준 반복되지 않으므로 별도 조치 없이 monitoring으로 충분합니다.
4. `/en`은 단일 요청이며 referrer가 없어서 외부 직접 접근이나 검색 엔진 크롤링일 가능성이 높습니다. 반복될 경우 `/en`에 대한 redirect 정책 검토를 고려합니다.
5. 2026-05-27 24:00 KST 이후 완료된 당일 전체 데이터가 필요하다면, 이 cron은 접근 가능한 24h window 안에서만 동작하므로 별도의 지속 수집 파이프라인이 필요합니다.

---

*Report generated by Hermes Agent.*
