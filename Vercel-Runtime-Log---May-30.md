# Vercel Runtime Log - May 30

날짜: 2026-05-30
감사 수행 시각: 2026-05-30 21:00 KST
저장소 위키: `querypie/corp-web-japan`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `845a2dd` (`Lingo 링크의 QueryPie.ai 정책을 문서화하고 반영 (#588)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-05-30 00:00 KST ~ 2026-05-30 21:00 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-30T00:00:00+09:00`부터 `2026-05-30T21:00:34+09:00`까지
- 실제 데이터 범위: 현재 KST calendar day의 시작부터 감사 시각까지의 rolling 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- 선행 존재 확인: `vercel logs --project corp-web-japan --environment production --since 24h --json --no-branch --scope querypie --limit 50`에서 production runtime log `50` unique rows가 반환되었습니다. 선행 샘플의 상태 구성은 `200=44`, `307=6`이었습니다.

## 요약

- `2026-05-30 00:00:00`부터 `2026-05-30 21:00:34 KST`까지 접근 가능한 production Runtime Log 기준으로 확인된 5xx는 없습니다.
- status-specific `404` query에서 `38` unique rows가 확인되었습니다. 이전 window의 discovery/security/auth/admin/config/PHP/WordPress probe 및 legacy content/asset direct hit에 더해 `/ip` 3건과 `/feed` 1건이 새로 확인되었습니다.
- status-specific `307` query는 `1000` raw rows에 도달했지만 dedupe 후 `50` unique rows였습니다. 이는 Vercel CLI가 같은 row를 반복 반환하며 plateau/cap에 닿은 evidence로, 정확한 전체 redirect traffic total이 아니라 sampled top-set으로 해석해야 합니다.
- `308`, `500`, `502`, `503`, `504`, `--level error` query는 모두 `0` rows였습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 window의 status-specific query 중 `307`은 raw `1000` rows / dedupe 후 `50` unique rows로 cap 및 반복-row plateau가 관찰되었습니다. `404`는 dedupe 후 `38` unique rows였고, `308`, `500`, `502`, `503`, `504`, `--level error`는 `0` rows였습니다.
- Runtime Logs는 모든 user-visible 404를 포괄하지 않습니다. edge/static layer에서 처리된 404는 Runtime Log에 없을 수 있습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 unique / raw 1000 capped | legacy/canonical path를 현재 local 또는 upstream URL로 보내는 Runtime redirect 샘플. 반복-row plateau 때문에 exact total로 보지 않습니다. |
| 308 | 0 | 이 window에서 trailing-slash/canonical redirect 행 없음 |
| 404 | 38 | discovery/security/auth/admin/config/PHP/WordPress probe, `/ip`/`/feed` bot/direct hit, 낮은 volume의 legacy content/asset direct hit |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` query 반환 row 없음; client-side 5xx filter도 0 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 3 | `/ip` | scanner-noise / environment-probe | `19:10 KST` 전후 `referer: null` 형태의 직접 probe입니다. redirect-review 후보가 아닙니다. |
| 3 | `/.well-known/traffic-advice`, `/.well-known/security.txt`, `/security.txt` | scanner-noise / discovery-probe | web/security discovery probe입니다. redirect-review 후보가 아닙니다. |
| 7 | `/login`, `/admin`, `/register`, `/user/login`, `/administrator` | scanner-noise / auth-admin-probe | auth/admin discovery probe입니다. redirect-review 후보가 아닙니다. |
| 7 | `/php.php`, `/test.php`, `/i.php`, `/pi.php`, `/info.php`, `/pinfo.php`, `/phpinfo.php` | scanner-noise / exploit-probe | PHP probe 묶음입니다. redirect-review 후보가 아닙니다. |
| 3 | `/settings.json`, `/.config.json`, `/api/credentials.json` | scanner-noise / config/secret-probe | config/credential discovery probe로 보이며 redirect-review 후보가 아닙니다. |
| 3 | `/posts/event/1`, `/posts/event/5`, `/posts/event/6` | legacy path / crawler direct hit | `[runtime-404]`, `referer: null`, crawler/direct 요청입니다. 현재 in-site navigation 이슈로 단정할 근거는 없습니다. |
| 2 | `/assets/images/07-blog/event-thumb-3.png`, `/assets/images/07-blog/event-thumb-6.png` | legacy image path / crawler direct hit | `[runtime-404]`, `referer: null`, `Googlebot-Image/1.0`의 직접 요청입니다. 낮은 volume의 stale asset crawl로 보입니다. |
| 2 | `/resources/discover/white-paper/5-preventing-command-bypass`, `/jahttps:/www.querypie.com/resources/discover/white-paper/19/google-agentspace-vs-querypie-mcp-pam` | stale/malformed content path | legacy 또는 malformed URL direct hit입니다. 반복량이 낮고 `referer: null`이므로 즉시 redirect 추가 필요로 판단하지 않습니다. |
| 2 | `/sites/favicon.png`, `/sites/favicon.ico` | scanner-noise / icon-probe | `referer: null`, 오래된 Windows/IE 계열 user-agent 형태의 직접 요청입니다. |
| 2 | `/wp-admin`, `/wp-login.php` | scanner-noise / WordPress-probe | WordPress admin/login probe로 보이며 redirect-review 후보가 아닙니다. |
| 1 | `/feed` | bot/crawler direct hit | `FeedBot/1.0` user-agent와 `https://querypie.ai/feed/` referer가 있는 direct hit입니다. 현재 1건이므로 route-policy 변경 후보로 보지 않습니다. |
| 1 | `/xmlrpc.php` | scanner-noise / exploit-probe | WordPress XML-RPC probe로 보이며 redirect-review 후보가 아닙니다. |
| 1 | `/en` | crawler direct hit / 낮은 volume | Amazonbot 계열 `referer: null` 직접 요청입니다. 1건이므로 route-policy 변경 후보로 보지 않습니다. |

### 307 / 308 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 2 | `/solutions/aip/integrations` | intended redirect | `https://querypie.ai/platforms/aip/integrations?category=3` 등으로 redirect되었습니다. |
| 2 | `/ja/features/documentation/white-paper/29/ai-agent-guardrails-governance-2026-implementation` | intended redirect / crawler | `https://querypie.ai/whitepapers/29/ai-agent-guardrails-governance-2026-implementation`로 redirect되었습니다. |
| 2 | `/solutions/acp` | maintained missing-path redirect / crawler | upstream `https://www.querypie.com/solutions/acp`로 external redirect되었습니다. |
| 2 | `/features/documentation/blog/18/why-is-sso-important` | intended redirect | local legacy blog path가 `https://querypie.ai/blog/18/why-is-sso-important`로 redirect되었습니다. |
| 2 | `/features/documentation/blog/22/ai-agent-security-replit-case` | intended redirect | local legacy blog path가 `https://querypie.ai/blog/22/ai-agent-security-replit-case`로 redirect되었습니다. |
| 2 | `/features/demo/acp-features/10/use-web-terminal` | maintained missing-path redirect / crawler | upstream `https://www.querypie.com/features/demo/acp-features/10/use-web-terminal`로 external redirect되었습니다. |
| 1 | `/features/documentation/white-paper/1/personal-data-identification-analysis-ai`, `/ja/features/documentation/white-paper/12/querypie-grpc-dast-security` | intended redirect | legacy whitepaper path가 local canonical `/whitepapers/...` URL로 redirect되었습니다. |
| 1 | `/solutions/aip/usage-based-llm` | maintained missing-path redirect | upstream `https://www.querypie.com/solutions/aip/usage-based-llm`로 external redirect되었습니다. |
| 1 | `/features/demo/acp-features/7/review-audit-logs`, `/features/demo`, `/features/documentation` | maintained missing-path redirect | upstream QueryPie URL 계열 redirect evidence입니다. |
| 1 | `/whitepapers/2`, `/whitepapers/11`, `/whitepapers/29`, `/blog/2`, `/blog/28` | canonical redirect | ID-only publication route가 canonical slug route로 redirect된 evidence입니다. |
| 1 | `/events/5/ai-dashi-saas-webinar-recording`, `/use-cases/29`, `/news/12` | canonical/local redirect evidence | current local route policy에 따른 redirect evidence입니다. |
| 1 | `/ja/solutions/acp/integrations`, `/ko/features/documentation/white-paper/1/personal-data-identification-analysis-ai`, `/ko/features/documentation/blog/22/ai-agent-security-replit-case` | locale/upstream redirect evidence | localized upstream QueryPie URL로 보내는 redirect evidence입니다. |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx row 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 Runtime Log 기준으로 이 window에 없습니다. direct `500`/`502`/`503`/`504` query와 `--level error` client-side filter 모두 `0`건입니다.
2. `404`는 전반적으로 scanner/probe 또는 crawler direct hit 성격입니다. 특히 auth/admin, config/PHP/WordPress/security discovery probe 묶음은 redirect나 app route 조치가 아니라 WAF/monitoring filter 관점에서 다루는 편이 적절합니다.
3. `/posts/event/*`, `/assets/images/07-blog/event-thumb-*.png`, `/resources/discover/white-paper/*` 계열은 legacy/stale crawler hit로 보이지만 현재 로그만으로 내부 링크 오류를 입증하지 않습니다. 같은 path가 반복되거나 referer가 있는 사용자 흐름으로 확인될 때 조치 후보로 올리는 것이 안전합니다.
4. `307`은 dedupe 후 `50` unique rows가 확인되었으나 raw `1000` rows cap에 닿았습니다. 이 값은 exact total이 아니라 Vercel CLI 반복-row plateau가 포함된 redirect evidence 샘플입니다.
5. 선행 24h existence check에서는 최근 production logs가 정상적으로 반환되었으므로, 이번 `0` count들은 인증/조회 실패가 아니라 해당 status-specific window에서의 미검출로 해석합니다.

## 권장 다음 조치

- 현재 접근 가능한 Runtime Log 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
- `/.well-known/*`, `/security.txt`, `/ip`, `/login`, `/admin`, `/register`, `/user/login`, `/administrator`, `/settings.json`, `/.config.json`, `/api/credentials.json`, `/php*.php`, `/wp-*`, `/xmlrpc.php`, `/sites/favicon.*` 같은 scanner/probe성 404는 redirect-review queue에서 제외합니다.
- `/feed`, `/posts/event/*`, `/assets/images/07-blog/event-thumb-*.png`, `/resources/discover/white-paper/*` 계열은 같은 path가 반복되거나 referer가 있는 실제 사용자 흐름으로 확인될 때만 redirect 또는 route-policy 검토 후보로 올립니다.
- 다음 cron 실행에서 같은 `May 30` 페이지를 업데이트하여 `00:00 KST`부터 새 감사 시각까지의 rolling daily window를 확장합니다.
- 완료된 full-day authoritative report가 필요하면, Vercel의 최근 24h 접근 제약을 우회할 별도 log archival pipeline이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
