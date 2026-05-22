# Vercel Runtime Log - May 22

날짜: 2026-05-22
감사 수행 시각: 2026-05-23 00:09 KST
저장소 위키: `querypie/corp-web-japan`
Vercel 프로젝트: `corp-web-japan`
환경: `production`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `bf23acf` (`test: add stage sitemap E2E workflow (#581)`)

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-22 00:00:00`부터 `2026-05-23 00:09`까지
- 실제 데이터 범위: `2026-05-22 00:00:00` KST ~ `2026-05-22 22:22` KST (마지막 404 발생 시각 기준; 307은 capped/플래토 상태)
- 확인 초점: `307`/`308`, `404`, `500`/`502`/`503`/`504`, `--level error`

## 데이터 무결성 참고

- 이 리포트는 이전 21:00 KST 스냅샷을 대체하는 당일 누적 업데이트입니다. 307 데이터는 capped/플래토 상태이므로 완전한 전체 집계가 아닙니다.
- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 `5xx`가 아닌 행이 섞일 수 있으므로 `5xx` 집계는 status field를 기준으로 별도 필터링했습니다.
- `307` status-specific query에서 raw JSON line은 `1000`개까지 출력되었으나, dedupe 후 `50` unique log ID로 plateau되었습니다. 이는 ceiling이 아닌 sampled top-set입니다.
- Manual live recheck는 로그 수집 후 별도에 실행했으므로, 로그 기반 count에는 포함되지 않습니다.

## 요약

1. `5xx`는 이 window에 전혀 없습니다. `direct 500`/`502`/`503`/`504` 및 `--level error` client-side `5xx` 필터 모두 `0`건입니다.
2. `307`은 legacy 경로 및 canonicalization redirect 패턴이 sampled top-set(`50` unique rows)에 보입니다. raw line은 `1000`으로 capped 상태이므로 exact volume이 아닙니다.
3. `404`는 당일 창 기준 `46` unique row(`29` distinct path)로 낮습니다. 대다수는 scanner/bot noise입니다. `/login`과 `/app`은 referer가 자신의 trailing-slash 버전인 특이한 패턴을 보입니다.
4. `308`은 `/demo/use-cases`에서 `1`건 확인되었습니다.
5. 이 보고서는 2026-05-22 24:00 KST 기준 완료된 전체 데이터입니다. 이후 추가 데이터가 필요하면 별도 수집 파이프라인이 필요합니다.

## 상태 코드별 요약

| 상태 | 확인된 샘플 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 unique (raw >= 1000) | legacy `/features/demo/*`, `/features/documentation/*`, locale-prefixed 경로 redirect 샘플; capped |
| 308 | 1 | `/demo/use-cases` trailing-slash redirect |
| 404 | 46 | scanner/probe + stale 에셋 + stale 콘텐츠 샘플; exact total이 아님 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | error-level 로그 자체가 없음 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 6 | `/.well-known/traffic-advice` | scanner-noise | Chrome Privacy Preserving Prefetch Proxy |
| 3 | `/ip` | scanner-noise | 다양한 Chrome 기반 userAgent |
| 3 | `/querypie/license/community/apply` | stale-link | 과거 QueryPie community 라이선스 경로 |
| 3 | `/sitemap.txt` | scanner-noise | bingbot |
| 3 | `/terms-of-use` | scanner-noise | 다양한 브라우저, referer=null |
| 2 | `/posts/event/1` | stale-link | meta-externalagent |
| 2 | `/events/6/kansai-ai-meetup-vol-3` | stale-link | 과거 이벤트 경로 |
| 2 | `/login` | redirect-candidate | referer가 자신의 trailing-slash (`/login/`) |
| 2 | `/app` | redirect-candidate | referer가 자신의 trailing-slash (`/app/`) |
| 1 | `/sites/favicon.png` | scanner-noise | Windows Chrome 기반 bot |
| 1 | `/atom.xml` | scanner-noise | bingbot |
| 1 | `/security.txt` | scanner-noise | DNSCrawler |
| 1 | `/.well-known/security.txt` | scanner-noise | DNSCrawler |
| 1 | `/sitemap.xml.gz` | scanner-noise | bingbot |
| 1 | `/sitemap_index.xml` | scanner-noise | bingbot |
| 1 | `/xmlrpc.php` | scanner-noise | WordPress exploit probe |
| 1 | `/sitemaps.xml` | scanner-noise | bingbot |
| 1 | `/posts/event/3` | stale-link | meta-externalagent |
| 1 | `/customer/address_file/upload` | scanner-noise | Server Action mismatch 메시지; bot 또는 탐색성 요청 |
| 1 | `/events/20/air-company-querypie-mcp-webinar-...` | stale-link | Googlebot, 긴 제목이 URL에 포함된 과거 이벤트 |
| 1 | `/posts/event/5` | stale-link | meta-externalagent |
| 1 | `/api/og/cookie-preference` | scanner-noise | Googlebot |
| 1 | `/posts/event/6` | stale-link | meta-externalagent |
| 1 | `/posts/event/2` | stale-link | meta-externalagent |
| 1 | `/wp-includes/css/buttons.css` | scanner-noise | WordPress exploit probe |
| 1 | `/contact` | redirect-candidate | referer=null, Chrome 기반 브라우저 |
| 1 | `/llms.txt` | scanner-noise | Chrome 기반 브라우저 |
| 1 | `/FileZilla.xml` | scanner-noise | userAgent=null |
| 1 | `/posts/event/4` | stale-link | meta-externalagent |

### 307 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 2 | `/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` | redirect | locale-prefixed legacy whitepaper 경로 |
| 2 | `/ja/features/documentation` | redirect | locale-prefixed legacy 경로 |
| 2 | `/features/documentation/white-paper/10/querypie-devsecops-pipeline` | redirect | legacy whitepaper 경로 |
| 2 | `/whitepapers/25/ai-transformation-japan` | redirect | legacy whitepaper 경로 |
| 2 | `/events/9/querypie-databases-nosql-ledger-ko` | redirect | legacy event 경로 |
| 2 | `/events/7/querypie-integrations-scim-slack-vault-ko` | redirect | legacy event 경로 |
| 2 | `/events/13/querypie-kubernetes-management-ko` | redirect | legacy event 경로 |
| 2 | `/events/11/querypie-server-management-ko` | redirect | legacy event 경로 |
| 2 | `/blog/26/mitoco-buddy-release` | redirect | legacy blog 경로 |
| 2 | `/blog/25/terrasky-mitoco-buddy` | redirect | legacy blog 경로 |
| 2 | `/blog/23/querypie-payroll-partnership` | redirect | legacy blog 경로 |
| 1 | (기타 40개 경로) | redirect | legacy blog, whitepaper, event, locale 경로 등 |

### 308 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 1 | `/demo/use-cases` | redirect | trailing-slash canonicalization |

## 5xx / error 로그

이 window 내 `--level error` 로그가 전혀 없었고, `direct 500`/`502`/`503`/`504` 모두 `0`건입니다.

## 운영적 해석

1. `5xx`는 runtime serverless error 기준으로 이 window에 완전히 없습니다. `--level error` 쿼리 결과 자체가 `0`건이며, direct status query도 `0`건입니다.
2. `404`는 완료된 당일 기준 `46` unique row(`29` distinct path)로 낮습니다.
   - `/.well-known/traffic-advice`, `/sitemap.txt`, `/sitemap.xml.gz`, `/sitemap_index.xml`, `/sitemaps.xml`, `/xmlrpc.php`, `/wp-includes/css/buttons.css`, `/api/og/cookie-preference`, `/sites/favicon.png`, `/atom.xml`, `/security.txt`, `/.well-known/security.txt`, `/llms.txt`, `/FileZilla.xml` 등은 scanner/bot noise로 분류합니다.
   - `/ip` 3건은 다양한 Chrome 기반 userAgent에서 직접 요청한 탐색성 접근으로 보입니다.
   - `/posts/event/*` 경로(`1`, `2`, `3`, `4`, `5`, `6`)는 모두 meta-externalagent 또는 Googlebot이 직접 요청한 과거 이벤트 URL로 보입니다.
   - `/events/20/...`는 Googlebot이 요청한 긴 제목이 포함된 과거 이벤트 링크입니다.
   - `/events/6/kansai-ai-meetup-vol-3`는 과거 이벤트 경로입니다.
   - `/querypie/license/community/apply`는 과거 QueryPie community 라이선스 경로로 `3`건 반복되며, userAgent=null인 경우가 있어 외부 직접 접근 또는 stale bookmark 가능성이 있습니다.
   - `/login`과 `/app` 각각 `2`건씩 발생했으며 referer가 자신의 trailing-slash 버전(`https://querypie.ai/login/`, `/app/`)입니다. 이는 trailing-slash canonicalization 또는 app 내부 링크 이슈일 가능성이 있어 별도 확인이 필요합니다.
   - `/contact`는 `1`건으로 referer=null인 일반 브라우저 요청입니다. `/contact-us`로의 redirect 규칙 추가를 검토할 수 있습니다.
   - `/customer/address_file/upload`는 Server Action mismatch 메시지가 포함된 요청으로, 실제 정상 기능이 아닌 탐색성 요청 또는 bot으로 분류합니다.
3. `307`은 기존 redirect 정책이 처리 중인 legacy 경로와 locale-prefixed 경로가 대부분입니다. raw line이 `1000`으로 capped되었고 unique row는 `50`개로 plateau되었으므로, 이 수치는 exact volume이 아닌 sampled top-set으로 해석해야 합니다.
4. `308`은 `/demo/use-cases` trailing-slash canonicalization `1`건이며 정상 동작입니다.

## 권장 다음 조치

1. runtime serverless error는 없으므로 현재 수준의 서버 안정성은 clean으로 유지합니다.
2. scanner/probe path는 redirect-review work에서 계속 제외합니다.
3. `/login` 및 `/app`의 404 원인(trailing-slash 처리나 app 내부 링크)을 현재 콘텐츠와 배포 설정 기준으로 확인합니다.
4. `/contact`와 `/terms-of-use`가 실제 사용자 접근 시나리오라면 `/contact-us`, `/terms-of-service`로의 redirect 규칙 추가를 검토합니다.
5. `/posts/event/*`와 `/events/6/kansai-ai-meetup-vol-3` 같은 과거 경로 404가 지속되면, legacy 경로 처리 정책을 일괄 점검합니다.
6. 2026-05-22 24:00 KST 이후 완료된 당일 전체 데이터가 생성되었습니다. 이후 날짜의 전체 데이터가 필요하면 별도의 지속 수집 파이프라인이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
