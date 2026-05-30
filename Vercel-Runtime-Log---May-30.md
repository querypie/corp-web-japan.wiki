# Vercel Runtime Log - May 30

날짜: 2026-05-30
감사 수행 시각: 2026-05-30 09:02 KST
저장소 위키: `querypie/corp-web-japan`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `845a2dd` (`Lingo 링크의 QueryPie.ai 정책을 문서화하고 반영 (#588)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-05-30 00:00 KST ~ 2026-05-30 09:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-30T00:00:00+09:00`부터 `2026-05-30T09:02:11+09:00`까지
- 실제 데이터 범위: 현재 KST calendar day의 시작부터 감사 시각까지의 rolling 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- 선행 존재 확인: `vercel logs --project corp-web-japan --environment production --since 24h --json --no-branch --scope querypie --limit 50`에서 production runtime log `50` unique rows가 반환되었습니다. 선행 샘플의 상태 구성은 `200=44`, `307=5`, `404=1`이었습니다.

## 요약

- `2026-05-30 00:00:00`부터 `09:02:11 KST`까지 접근 가능한 production Runtime Log 기준으로 확인된 5xx는 없습니다.
- status-specific `404` query에서 `7` unique rows가 확인되었습니다. 기존 `/posts/event/1`, `/posts/event/5`, `/xmlrpc.php`, `/sites/favicon.*` 외에 Googlebot Image가 직접 요청한 `/assets/images/07-blog/event-thumb-3.png`, `/assets/images/07-blog/event-thumb-6.png` 2건이 추가되었습니다.
- status-specific `307` query에서 `25` unique rows가 확인되었습니다. 대부분 legacy `features/documentation`, `features/demo`, `/ko`, `/ja`, `/solutions/aip`, `/events`, `/company/news` 계열을 현재 local 또는 upstream QueryPie URL로 보내는 의도된 Runtime redirect evidence입니다.
- `308`, `500`, `502`, `503`, `504`, `--level error` query는 모두 `0` rows였습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 window의 status-specific query들은 cap에 도달하지 않았고, dedupe 후 `307`은 `25` unique rows, `404`는 `7` unique rows, 나머지 status는 `0` rows였습니다.
- Runtime Logs는 모든 user-visible 404를 포괄하지 않습니다. edge/static layer에서 처리된 404는 Runtime Log에 없을 수 있습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 25 | legacy/canonical path를 현재 local 또는 upstream URL로 보내는 Runtime redirect 샘플 |
| 308 | 0 | 이 window에서 trailing-slash/canonical redirect 행 없음 |
| 404 | 7 | social crawler의 legacy event path 2건, Googlebot Image의 legacy image path 2건, scanner/exploit probe 1건, icon probe 2건 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` query 반환 row 없음; client-side 5xx filter도 0 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 1 | `/assets/images/07-blog/event-thumb-6.png` | legacy image path / crawler direct hit | `[runtime-404]`, `referer: null`, `Googlebot-Image/1.0`의 직접 요청입니다. 현재 in-site emission 여부는 이 로그만으로 단정하지 않습니다. |
| 1 | `/assets/images/07-blog/event-thumb-3.png` | legacy image path / crawler direct hit | `[runtime-404]`, `referer: null`, `Googlebot-Image/1.0`의 직접 요청입니다. 낮은 volume의 stale asset crawl로 보입니다. |
| 1 | `/posts/event/1` | legacy path / crawler direct hit | `[runtime-404]`, `referer: null`, `meta-externalagent`가 직접 요청한 legacy event path입니다. 현재 in-site navigation 이슈로 단정할 근거는 없습니다. |
| 1 | `/posts/event/5` | legacy path / crawler direct hit | `[runtime-404]`, `referer: null`, `meta-externalagent`가 직접 요청한 legacy event path입니다. 반복 감시 후보이지만 단일 row만으로 redirect 추가 필요로 판단하지 않습니다. |
| 1 | `/xmlrpc.php` | scanner-noise / exploit-probe | WordPress XML-RPC probe로 보이며 redirect-review 후보가 아닙니다. |
| 1 | `/sites/favicon.png` | scanner-noise / icon-probe | `referer: null`, 오래된 Windows/IE 계열 user-agent 형태의 직접 요청입니다. |
| 1 | `/sites/favicon.ico` | scanner-noise / icon-probe | `referer: null`, 오래된 Windows/IE 계열 user-agent 형태의 직접 요청입니다. |

### 307 / 308 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 2 | `/features/documentation/white-paper/15/redefining-pam-for-the-mcp-era` | intended redirect | local legacy whitepaper path가 `https://querypie.ai/whitepapers/...`로 redirect되었습니다. |
| 2 | `/features/demo/acp-features/10/use-web-terminal` | maintained missing-path redirect / crawler | upstream `https://www.querypie.com/features/demo/acp-features/10/use-web-terminal`로 external redirect되었습니다. |
| 1 | `/ja/solutions/aip/fde-services` | maintained missing-path redirect / crawler | upstream `https://www.querypie.com/ja/solutions/aip/fde-services`로 external redirect되었습니다. |
| 1 | `/ja/features/demo/webinars/20/air-company-querypie-mcp-webinar` | maintained missing-path redirect / crawler | upstream `https://www.querypie.com/ja/features/demo/webinars/20/air-company-querypie-mcp-webinar`로 external redirect되었습니다. |
| 1 | `/features/demo/use-cases/27/quotation-ai-agent` | intended redirect / crawler | `https://querypie.ai/use-cases/27/quotation-ai-agent`로 redirect되었습니다. |
| 1 | `/features/documentation/blog/18/why-is-sso-important` | intended redirect | local legacy blog path가 `https://querypie.ai/blog/...`로 redirect되었습니다. |
| 1 | `/features/documentation/blog/22/ai-agent-security-replit-case` | intended redirect | local legacy blog path가 `https://querypie.ai/blog/...`로 redirect되었습니다. |
| 6 | `/features/documentation/white-paper/...` | intended redirect | 여러 local legacy whitepaper path가 `https://querypie.ai/whitepapers/...`로 redirect되었습니다. |
| 2 | `/ko/features/documentation/white-paper/...` | maintained missing-path redirect / crawler | upstream `https://www.querypie.com/ko/features/documentation/white-paper/...`로 external redirect되었습니다. |
| 2 | `/solutions/aip/...` | maintained missing-path redirect / crawler | `/solutions/aip/mcp-gateway`, `/solutions/aip/usage-based-llm`가 upstream QueryPie URL로 external redirect되었습니다. |
| 2 | `/features/demo/use-cases/...` | intended redirect / crawler | legacy use-case paths가 `https://querypie.ai/use-cases/...`로 redirect되었습니다. |
| 2 | `/events/...` | canonical redirect | `/events/2/enterprise-ai-security-design-seminar`, `/events/3/querypie-ai-summit-2026`이 status-specific query에서 `307`로 확인되었습니다. |
| 1 | `/whitepapers/25/thumbnail.png` | content asset canonicalization | status-specific query에서 `307`로 확인되었습니다. |
| 1 | `/company/news` | maintained missing-path redirect | upstream `https://www.querypie.com/company/news` 계열 redirect evidence입니다. |
| 1 | `/ko` | maintained missing-path redirect | upstream `https://www.querypie.com/ko` 계열 redirect evidence입니다. |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx row 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 Runtime Log 기준으로 이 window에 없습니다. direct `500`/`502`/`503`/`504` query와 `--level error` client-side filter 모두 `0`건입니다.
2. `404`는 낮은 volume입니다. `/xmlrpc.php`와 `/sites/favicon.*`는 scanner/probe noise로 분리하고, `/posts/event/1`, `/posts/event/5`, `/assets/images/07-blog/event-thumb-*.png`는 `referer: null`인 crawler direct hit로 보아 현재 사이트 내부 링크 문제로 단정하지 않습니다.
3. `307` 25건은 legacy path 또는 missing-path allowlist 기반 redirect가 의도대로 동작한 evidence입니다. 일부 `/ja/...` upstream redirect가 추가되었지만 반복량이 낮고 `referer: null` 성격이어서 즉시 조치 후보는 아닙니다.
4. 선행 24h existence check에서는 최근 production logs가 정상적으로 반환되었으므로, 이번 `0` count들은 인증/조회 실패가 아니라 해당 status-specific window에서의 미검출로 해석합니다.

## 권장 다음 조치

- 현재 접근 가능한 Runtime Log 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
- `/xmlrpc.php`, `/sites/favicon.*` 같은 scanner/probe성 404는 redirect-review queue에서 제외합니다.
- `/posts/event/1`, `/posts/event/5`, `/assets/images/07-blog/event-thumb-*.png`는 같은 path가 반복되거나 referer가 있는 실제 사용자 흐름으로 확인될 때만 redirect 또는 route-policy 검토 후보로 올립니다.
- 다음 cron 실행에서 같은 `May 30` 페이지를 업데이트하여 `00:00 KST`부터 새 감사 시각까지의 rolling daily window를 확장합니다.
- 완료된 full-day authoritative report가 필요하면, Vercel의 최근 24h 접근 제약을 우회할 별도 log archival pipeline이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
