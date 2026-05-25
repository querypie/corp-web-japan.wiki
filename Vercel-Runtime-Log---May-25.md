# Vercel Runtime Log - May 25

날짜: 2026-05-25
감사 수행 시각: 2026-05-25 21:00 KST
저장소 위키: `querypie/corp-web-japan`
Vercel 프로젝트: `corp-web-japan`
환경: `production`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `bf23acf` (`test: add stage sitemap E2E workflow (#581)`)

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-25 00:00:00`부터 `2026-05-25 23:59:59`까지
- 실제 데이터 범위: `2026-05-25 00:00:00` KST ~ `2026-05-25 21:00` KST (당일 부분 데이터)
- 확인 초점: `307`/`308`, `404`, `500`/`502`/`503`/`504`, `--level error`

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 `5xx`가 아닌 행이 섞일 수 있으므로 `5xx` 집계는 status field를 기준으로 별도 필터링했습니다.
- `307` 및 `404` status-specific query에서 dedupe 후 각각 `50`/`45` unique log ID가 확인되었습니다. 이는 exact total이 아닌 sampled top-set입니다.

## 요약

1. `5xx`는 이 window에 전혀 없습니다. `direct 500`/`502`/`503`/`504` 및 `--level error` client-side `5xx` 필터 모두 `0`건입니다.
2. `404`는 `45` unique row, `22` distinct path로 scanner/probe noise와 stale 경로가 대부분입니다. 새로운 반복적 콘텐츠 404는 없습니다.
3. `307`은 `50` unique row로 legacy `/features/documentation/*`, `/features/demo/*`, `/solutions/*`, `/company/*` 등의 redirect 샘플이 확인되었습니다.
4. `308`은 `1`건(`/demo/use-cases`)으로 same-origin redirect 샘플입니다.

## 상태 코드별 요약

| 상태 | 확인된 샘플 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 | legacy `/features/documentation/*`, `/features/demo/*`, `/solutions/*`, `/company/*` 등 redirect 샘플 |
| 308 | 1 | `/demo/use-cases` same-origin redirect 샘플 |
| 404 | 45 | scanner/probe noise + stale 경로 샘플; exact total이 아님 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | error-level 로그 자체가 없음 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 7 | `/ip` | scanner-noise | macOS Chrome/114 generic UA; 반복 probe |
| 5 | `/.well-known/traffic-advice` | scanner-noise | Chrome Privacy Preserving Prefetch Proxy |
| 3 | `/contact` | scanner-noise | SankaGrowthDryRun bot |
| 2 | `/contacts` | scanner-noise | SankaGrowthDryRun bot |
| 2 | `/sitemap_index.xml` | scanner-noise | generic UA; sitemap probe |
| 2 | `/posts/event/1` | stale-path | legacy `/posts/event/*` 경로; meta-externalagent, AhrefsBot |
| 2 | `/google-services.json` | scanner-noise | Windows generic UA; config probe |
| 2 | `/backup.sql` | scanner-noise | Windows generic UA; config probe |
| 2 | `/.aws/credentials` | scanner-noise | Windows generic UA; secret probe |
| 2 | `/wp-config.php.bak` | scanner-noise | Windows generic UA; exploit probe |
| 2 | `/posts/event/3` | stale-path | legacy `/posts/event/*` 경로; meta-externalagent, AhrefsBot |
| 2 | `/events/6/kansai-ai-meetup-vol-3` | stale-path | legacy 이벤트 경로 |
| 2 | `/` | uncertain | referer/UA 없음; root 404는 이례적이므로 noise로 분류 |
| 1 | `/_rNd9xZ7kL3` | uncertain | Google 검색 결과 referer; 일회성 랜덤 경로 |
| 1 | `/en` | scanner-noise | Android 5.0 generic UA; locale prefix probe |
| 1 | `/assets/images/07-blog/event-thumb-2.png` | scanner-noise | Googlebot-Image; 구 블로그 에셋 탐색 |
| 1 | `/posts/event/2` | stale-path | legacy `/posts/event/*` 경로; AhrefsBot |
| 1 | `/posts/event/4` | stale-path | legacy `/posts/event/*` 경로; AhrefsBot |
| 1 | `/posts/event/5` | stale-path | legacy `/posts/event/*` 경로; AhrefsBot |
| 1 | `/posts/event/6` | stale-path | legacy `/posts/event/*` 경로; AhrefsBot |
| 1 | `/security.txt` | scanner-noise | DNSCrawler |
| 1 | `/sitemap.xml.gz` | scanner-noise | bingbot |
| 1 | `/sitemaps.xml` | scanner-noise | bingbot |

### 307 상위 샘플

| 반복 | 경로 | redirectTarget | 분류 | 비고 |
|---:|---|---|---|---|
| 2 | `/features/demo/use-cases/14/credit-check-ai-agent` | `https://querypie.ai/use-cases/14/credit-check-ai-agent` | redirect | same-origin redirect |
| 2 | `/features/documentation/blog/4/multi-cloud-kubernetes-access-control` | `https://querypie.ai/blog/4/multi-cloud-kubernetes-access-control` | redirect | same-origin redirect |
| 1 | `/features/documentation/white-paper/6/kubernetes-access-control` | `https://querypie.ai/whitepapers/6/kubernetes-access-control` | redirect | same-origin redirect |
| 1 | `/ja/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops` | `https://querypie.ai/whitepapers/21/welcome-to-the-age-of-agentsecops` | redirect | same-origin redirect |
| 1 | `/ja/features/documentation/blog/22/ai-agent-security-replit-case` | `https://querypie.ai/blog/22/ai-agent-security-replit-case` | redirect | same-origin redirect |
| 1 | `/features/documentation/white-paper/8/secure-login-token-management` | `https://querypie.ai/whitepapers/8/secure-login-token-management` | redirect | same-origin redirect |
| 1 | `/features/documentation/white-paper/1/personal-data-identification-analysis-ai` | `https://querypie.ai/whitepapers/1/personal-data-identification-analysis-ai` | redirect | same-origin redirect |
| 1 | `/features/documentation/blog/16/healthcare-data-security` | `https://querypie.ai/blog/16/healthcare-data-security` | redirect | same-origin redirect |
| 1 | `/features/documentation/blog/15/zero-trust-security` | `https://querypie.ai/blog/15/zero-trust-security` | redirect | same-origin redirect |
| 1 | `/features/documentation/acp-introduction-download` | `https://querypie.ai/introduction-deck/2/querypie-acp` | redirect | same-origin redirect |
| 1 | `/features/documentation/white-paper/17/ai-autonomous-access-control` | `https://querypie.ai/whitepapers/17/ai-autonomous-access-control` | redirect | same-origin redirect |
| 1 | `/features/documentation/white-paper/11/efficient-audit-log-management` | `https://querypie.ai/whitepapers/11/efficient-audit-log-management` | redirect | same-origin redirect |
| 1 | `/features/documentation/white-paper/3/parsing-sql-query-structural-interface` | `https://querypie.ai/whitepapers/3/parsing-sql-query-structural-interface` | redirect | same-origin redirect |
| 1 | `/features/documentation/white-paper/20/beyond-mcp-to-mcps` | `https://querypie.ai/whitepapers/20/beyond-mcp-to-mcps` | redirect | same-origin redirect |
| 1 | `/features/documentation/blog/10/customer-centric-tpm-life` | `https://querypie.ai/blog/10/customer-centric-tpm-life` | redirect | same-origin redirect |
| 1 | `/features/documentation/blog/21/why-we-need-ai-red-teaming` | `https://querypie.ai/blog/21/why-we-need-ai-red-teaming` | redirect | same-origin redirect |
| 1 | `/features/documentation/white-paper/10/querypie-devsecops-pipeline` | `https://querypie.ai/whitepapers/10/querypie-devsecops-pipeline` | redirect | same-origin redirect |
| 1 | `/features/documentation/blog/5/technology-humanity-convergence` | `https://querypie.ai/blog/5/technology-humanity-convergence` | redirect | same-origin redirect |
| 1 | `/features/documentation/white-paper/18/uncovering-mcp-security` | `https://querypie.ai/whitepapers/18/uncovering-mcp-security` | redirect | same-origin redirect |
| 1 | `/features/demo/use-cases/28/quotation-analyze-ai-agent` | `https://querypie.ai/use-cases/28/quotation-analyze-ai-agent` | redirect | same-origin redirect |
| 1 | `/features/demo/use-cases/15/factory-iot-ai-agent` | `https://querypie.ai/use-cases/15/factory-iot-ai-agent` | redirect | same-origin redirect |
| 1 | `/features/demo/use-cases/26/investment-analyst-ai-agent` | `https://querypie.ai/use-cases/26/investment-analyst-ai-agent` | redirect | same-origin redirect |
| 1 | `/features/demo` | `https://www.querypie.com/features/demo` | redirect | external redirect |
| 1 | `/solutions/acp` | `https://www.querypie.com/solutions/acp` | redirect | external redirect |
| 1 | `/solutions/aip` | `https://www.querypie.com/solutions/aip` | redirect | external redirect |
| 1 | `/solutions/aip/mcp-gateway` | `https://www.querypie.com/solutions/aip/mcp-gateway` | redirect | external redirect |
| 1 | `/solutions/aip/fde-services` | `https://www.querypie.com/solutions/aip/fde-services` | redirect | external redirect |
| 1 | `/ja/solutions/acp/integrations` | `https://www.querypie.com/ja/solutions/acp/integrations` | redirect | external redirect |
| 1 | `/company/about-us` | `https://www.querypie.com/company/about-us` | redirect | external redirect |
| 1 | `/company/contact-us` | `https://www.querypie.com/company/contact-us` | redirect | external redirect |
| 1 | `/features/documentation` | `https://www.querypie.com/features/documentation?category=introduction-deck` | redirect | external redirect |
| 1 | `/features/documentation/querypie-install-guide` | `https://www.querypie.com/features/documentation/querypie-install-guide` | redirect | external redirect |
| 1 | `/features/documentation/acp-introduction-download` | `https://querypie.ai/introduction-deck/2/querypie-acp` | redirect | same-origin redirect |
| 1 | `/features/demo/acp-features/16/connect-database-querypie-agent` | `https://www.querypie.com/features/demo/acp-features/16/connect-database-querypie-agent` | redirect | external redirect |
| 1 | `/features/demo/acp-features/4/connect-kubernetes-agent` | `https://www.querypie.com/features/demo/acp-features/4/connect-kubernetes-agent` | redirect | external redirect |
| 1 | `/features/demo/acp-features/22/use-web-editor` | `https://www.querypie.com/features/demo/acp-features/22/use-web-editor` | redirect | external redirect |
| 1 | `/features/demo/acp-features/8/connect-servers-agent` | `https://www.querypie.com/features/demo/acp-features/8/connect-servers-agent` | redirect | external redirect |
| 1 | `/features/demo/acp-features/13/grant-permissions-users` | `https://www.querypie.com/features/demo/acp-features/13/grant-permissions-users` | redirect | external redirect |
| 1 | `/features/demo/acp-features/7/review-audit-logs` | `https://www.querypie.com/features/demo/acp-features/7/review-audit-logs` | redirect | external redirect |
| 1 | `/events/3/querypie-ai-summit-2026` | — | redirect | same-origin redirect |
| 1 | `/features/demo/webinars/16/air-company-querypie-zerotrust-webinar` | — | redirect | same-origin redirect |
| 1 | `/features/demo/webinars/7/querypie-integrations-scim-slack-vault-ko` | — | redirect | same-origin redirect |
| 1 | `/features/demo/webinars/8/querypie-integrations-scim-slack-vault-ja` | — | redirect | same-origin redirect |
| 1 | `/use-cases/2` | — | redirect | same-origin redirect |
| 1 | `/api-docs.html` | — | redirect | same-origin redirect |

- 나머지 `307` 샘플 중 `1`회씩만 기록된 경로는 legacy `/features/documentation/*`, `/features/demo/*`, `/solutions/*`, `/company/*` 등의 redirect입니다.

### 308 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 1 | `/demo/use-cases` | redirect | same-origin redirect |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

## 운영적 해석

1. `5xx`는 runtime log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.

2. `404`는 대부분 scanner/bot noise와 stale 경로이며, 현재 사이트 구조상 새로운 반복적 콘텐츠 404는 없습니다.
   - `/ip`가 `7`회 반복되며 macOS Chrome/114 generic UA로 접근하는 것이 확인되었습니다. 이는 특정 bot/scanner의 반복 probe로 보입니다.
   - `/.well-known/traffic-advice`가 `5`회로 증가했으며, Chrome Privacy Preserving Prefetch Proxy의 정상적인 prefetch probe입니다.
   - `/contact`, `/contacts`는 SankaGrowthDryRun bot의 probe로 분류합니다.
   - `/sitemap_index.xml`이 `2`회, `/sitemap.xml.gz`, `/sitemaps.xml`은 bingbot/generic UA의 sitemap probe입니다.
   - `/posts/event/*` 계열(`1`~`6`)과 `/events/6/kansai-ai-meetup-vol-3`는 legacy event 경로로, 크롤러가 과거에 색인된 URL을 참조하고 있어 stale-path로 분류합니다.
   - `/`가 `2`회 404로 기록되었으나 referer/UA 정보가 없고 root 404는 이례적이므로 noise/uncertain로 분류합니다.
   - `/_rNd9xZ7kL3`는 Google 검색 결과 referer가 있으나 일회성 랜덤 경로이므로 uncertain로 분류합니다.
   - `/en`는 Android 5.0 generic UA의 locale prefix probe로 보입니다.

3. `307`은 legacy `/features/documentation/*`, `/features/demo/*`, `/solutions/*`, `/company/*` 등의 redirect 샘플이 대부분입니다.
   - 일부는 `querypie.ai` same-origin redirect, 일부는 `www.querypie.com` external redirect입니다.
   - 이는 기존에 운영 중인 redirect 정책의 정상 동작으로 보입니다.

4. `308`은 `/demo/use-cases` `1`건으로 same-origin redirect 샘플입니다.

## 권장 다음 조치

1. 현재 접근 가능한 runtime logs 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
2. scanner/probe path는 redirect-review work에서 제외합니다.
3. `/posts/event/*` 같은 stale-path는 별도의 콘텐츠/라우팅 정책 감사에서 first-party 링크 여부를 확인합니다.
4. 반복적인 `/ip` probe가 지속되는지 모니터링합니다. 지속된다면 Vercel Firewall/WAF에서 해당 패턴을 차단하는 것을 검토합니다.
5. 2026-05-25 24:00 KST 이후 완료된 당일 전체 데이터가 필요하다면, 이 cron은 접근 가능한 24h window 안에서만 동작하므로 별도의 지속 수집 파이프라인이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
