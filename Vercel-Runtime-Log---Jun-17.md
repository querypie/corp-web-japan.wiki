# Vercel Runtime Log - Jun 17

날짜: 2026-06-17
감사 수행 시각: 2026-06-17 12:05:40 KST
저장소 위키: `querypie/corp-web-japan`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `0ac5f40` (`fix(forms): pause Salesforce delivery for form submissions (#647)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-17 00:00:00 KST ~ 2026-06-17 12:05:40 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-17T00:00:00+09:00`부터 `2026-06-17T12:05:40+09:00`까지
- 실제 데이터 범위: 현재 KST calendar day의 00:00부터 감사 시각까지 접근 가능한 same-day rolling window입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 요약

- Runtime Log existence check는 정상적으로 데이터를 반환했습니다. 최근 24h broad sample은 50 raw rows / 50 unique rows였고, status mix는 200 50건이었습니다.
- 이번 same-day window(`00:00:00`~`12:05:40 KST`)에서 status-specific query 기준으로 307은 50 unique rows, 308은 1 unique row, 404는 18 unique rows 확인되었습니다.
- 307 query는 1000 raw rows에 도달했지만 dedupe 후 50 unique rows로 plateau가 관찰되었습니다. 따라서 307 수치는 전체 redirect traffic 총량이 아니라 capped/sampled runtime-log evidence입니다.
- 500은 direct status query와 `--level error` client-side 5xx filter에서 모두 1건 확인되었습니다. 메시지는 `/` 경로의 `The router state header was sent but could not be parsed`이며, 502/503/504는 0건입니다.
- 404는 `/case-studies`와 `/case-study`가 각각 4건으로 가장 많고, 나머지는 WordPress/scanner probe, discovery path, malformed URL, stale `/posts/event/6`, Server Action mismatch 성격의 isolated evidence가 섞여 있습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 run에서 307 status-specific query는 `--limit 1000`에 도달했고, dedupe 후 50 unique rows만 남았습니다. broad sample, 308/404/5xx query는 cap에 도달하지 않았습니다.
- Runtime Logs는 edge/static layer에서 처리된 모든 user-visible 404를 보장하지 않습니다. 이번 수치는 application runtime-visible log evidence입니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 unique rows, raw query capped at 1000 | legacy/allowlist redirect runtime rows입니다. `features/documentation`, `features/demo`, `/ja/...`, `/solutions/...`, `/api/og/ja` 등이 보이며 crawler user agent와 `referer: null` evidence가 섞여 있습니다. |
| 308 | 1 | `/demo/use-cases` 1건의 canonical redirect row가 확인되었습니다. |
| 404 | 18 | 18 unique rows입니다. `/case-studies`와 `/case-study`가 각각 4건이며, scanner/discovery/malformed/stale URL 성격의 low-volume rows가 함께 확인되었습니다. |
| 500 | 1 | `/` 경로에서 router state header parse error 1건이 확인되었습니다. direct 500 query와 `--level error` 결과가 일치합니다. |
| 502 | 0 | 이번 same-day query window에서는 확인되지 않았습니다. |
| 503 | 0 | 이번 same-day query window에서는 확인되지 않았습니다. |
| 504 | 0 | 이번 same-day query window에서는 확인되지 않았습니다. |
| `--level error` 중 5xx | 1 | client-side status filter 기준 500 1건입니다. |

## 주요 404 / 리다이렉트 패턴

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 3 | `/ja/features/demo/use-cases/19/aircrew-scheduler-ai-agent` | external/upstream redirect | allowlist 기반 upstream redirect row로 보이며 crawler성 접근이 섞여 있습니다. |
| 2 | `/api/og/ja` | external redirect | `runtime-missing-redirect` row이며 upstream `www.querypie.com` 대상으로 307 처리되었습니다. |
| 2 | `/features/documentation/blog/2/querypie-cracking-global-markets` | legacy content redirect | 기존 content URL 계열이 canonical local route 또는 upstream URL로 307 처리된 evidence입니다. |
| 2 | `/company/news` | external/upstream redirect | allowlist 기반 upstream redirect row로 보이며 crawler성 접근이 섞여 있습니다. |
| 2 | `/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` | external/upstream redirect | allowlist 기반 upstream redirect row로 보이며 crawler성 접근이 섞여 있습니다. |
| 2 | `/ja/plans` | external/upstream redirect | allowlist 기반 upstream redirect row로 보이며 crawler성 접근이 섞여 있습니다. |
| 2 | `/ko` | external/upstream redirect | allowlist 기반 upstream redirect row로 보이며 crawler성 접근이 섞여 있습니다. |
| 2 | `/solutions/acp` | external/upstream redirect | allowlist 기반 upstream redirect row로 보이며 crawler성 접근이 섞여 있습니다. |
| 4 | `/case-studies` | app/content-candidate | 반복 4건씩 확인되었습니다. user agent는 ShapBot/Shap-User 계열 HEAD 요청으로 보이며 다음 run에서 반복 여부를 계속 확인합니다. |
| 4 | `/case-study` | app/content-candidate | 반복 4건씩 확인되었습니다. user agent는 ShapBot/Shap-User 계열 HEAD 요청으로 보이며 다음 run에서 반복 여부를 계속 확인합니다. |
| 2 | `/xmlrpc.php` | scanner/exploit noise | WordPress/exploit 계열 probe입니다. redirect 후보가 아니라 noise로 분류합니다. |
| 1 | `/.well-known/traffic-advice` | scanner/discovery noise | 표준 discovery 또는 bot probe입니다. redirect 후보가 아닙니다. |
| 1 | `/llms.txt` | scanner/discovery noise | 표준 discovery 또는 bot probe입니다. redirect 후보가 아닙니다. |
| 1 | `/ads.txt` | app/content-candidate | 반복 여부와 referer evidence를 다음 run에서 확인합니다. |
| 1 | `/jahttps%3A/www.querypie.com/resources/discover/white-paper/19` | malformed URL 404 | URL 문자열이 path에 붙은 malformed URL입니다. 현재 evidence만으로 in-site emission 문제로 단정하지 않습니다. |
| 1 | `/posts/event/6` | stale/external crawler 404 | legacy `/posts/...` event URL unfurl 또는 stale external 접근으로 보입니다. |
| 1 | `/` | stale action/request mismatch | Server Action ID mismatch 메시지입니다. 배포 전후 오래된 client/action 요청 가능성이 있어 isolated evidence로 봅니다. |
| 1 | `/wp-json` | scanner/exploit noise | WordPress/exploit 계열 probe입니다. redirect 후보가 아니라 noise로 분류합니다. |
| 1 | `/jahttps:/www.querypie.com/resources/discover/white-paper/16/next-step-mcp-pam` | malformed URL 404 | URL 문자열이 path에 붙은 malformed URL입니다. 현재 evidence만으로 in-site emission 문제로 단정하지 않습니다. |

## 5xx / error 로그

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| 2026-06-17 07:16:07 | 500 | `/` | Error: The router state header was sent but could not be parsed. at ignore-listed frames | `dpl_8xNwAi2faHN2qFeiRHT3LVtB44dh` |

## 운영적 해석

1. 이번 확인 범위에서는 production runtime-visible 5xx가 1건 확인되었습니다. 동일 window의 502/503/504는 0건이고, 500도 단일 row라 현재 evidence만으로 지속 장애로 보기는 어렵지만 다음 run에서 동일 signature 반복 여부를 확인해야 합니다.
2. 500 메시지 `The router state header was sent but could not be parsed`는 `/` 경로의 Next.js router state header parse failure입니다. 배포 전후 오래된 client request, malformed navigation request, 또는 bot/비정상 header 가능성이 있으므로 재발하면 request header/user agent 수준의 추가 확인이 필요합니다.
3. 307 rows는 기존 legacy URL allowlist와 canonical/upstream redirect evidence로 보입니다. 다만 307 query가 raw 1000 rows cap에 도달하고 50 unique rows로 plateau되어, 현재 수치는 전체 redirect volume이 아니라 sampled top-set입니다.
4. 404 rows 중 `/case-studies`와 `/case-study`가 각각 4건으로 상대적으로 반복되었습니다. 다만 확인된 user agent는 crawler성 HEAD 요청으로 보여, 현시점에서는 즉시 redirect 추가보다 다음 run에서 반복성과 referer 유무를 보는 것이 안전합니다.
5. `/xmlrpc.php`, `/wp-json`, `/.well-known/traffic-advice`, `/llms.txt`는 scanner/discovery noise로 분류합니다. `/jahttps...` 계열은 malformed URL이고 `/posts/event/6`은 stale external/unfurl 가능성이 큽니다.
6. 이 page는 하루 동안 3시간 간격으로 같은 날짜 report를 업데이트하는 rolling daily report입니다. 이후 run에서 당일 window가 넓어지면 404/redirect pattern과 error summary가 계속 갱신됩니다.

## 권장 다음 조치

- 다음 scheduled run에서 동일 500 signature가 반복되는지 확인합니다. 반복되지 않으면 isolated malformed/stale navigation request로 취급하고 별도 app fix는 보류합니다.
- `/case-studies`와 `/case-study`가 이후 run에서도 증가하거나 실제 사용자 referer가 붙으면 `/use-cases` 등 현재 canonical surface와의 redirect 정책 검토 후보로 올립니다.
- WordPress/exploit/discovery path는 redirect로 처리하지 말고 monitoring/reporting에서 scanner noise로 분류합니다.
- 307 legacy redirect rows는 현시점에서 정상적인 allowlist/redirect evidence로 보고, crawler성 접근과 실제 사용자 유입을 다음 run에서 계속 구분합니다.
- 완료된 full-day authoritative total이 필요하면 Runtime Logs 만료 전에 별도 archival pipeline으로 raw log evidence를 보존해야 합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
