# Vercel Runtime Log - May 29

날짜: 2026-05-29
감사 수행 시각: 2026-05-29 12:01 KST
저장소 위키: `querypie/corp-web-japan`
참고 페이지:
- [Vercel Runtime Log - May 20](Vercel-Runtime-Log---May-20)
- [Vercel Runtime Log - May 21](Vercel-Runtime-Log---May-21)
- [Vercel Runtime Log - May 22](Vercel-Runtime-Log---May-22)
- [Vercel Runtime Log - May 23](Vercel-Runtime-Log---May-23)
- [Vercel Runtime Log - May 25](Vercel-Runtime-Log---May-25)
- [Vercel Runtime Log - May 26](Vercel-Runtime-Log---May-26)
- [Vercel Runtime Log - May 27](Vercel-Runtime-Log---May-27)
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `63f19a9` (`Migrate Japanese Lingo pages (#587)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-05-29 00:00 KST ~ 2026-05-29 12:01 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-29 00:00:00`부터 `2026-05-29 12:01:16`까지
- 실제 데이터 범위: 당일 진행 중인 rolling daily report이며 감사 시각(`12:01 KST`)까지의 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI historical query syntax 확인: 현재 CLI는 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--level`, `--json`, `--no-branch`, `--scope` 옵션을 지원합니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Broad existence check(`--since 24h --limit 50`)는 production log가 존재함을 확인했으며, 샘플 status mix는 `200` 49건, `307` 1건이었습니다.
- Status-specific query 결과는 log `id` 기준으로 dedupe했습니다. 이번 window에서는 status-specific query의 raw JSON line 수와 unique row 수가 동일했고, 1000 cap이나 50-row plateau는 관찰되지 않았습니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- Runtime Log는 모든 user-visible 404를 포괄하지 않습니다. edge/static layer에서 처리된 404는 runtime log에 없을 수 있습니다.
- 이번 감사에서는 manual live `curl` 재확인을 수행하지 않았으므로, 아래 수치는 log-derived query 결과만 반영합니다.

## 요약

1. `2026-05-29 00:00~12:01 KST` 접근 가능한 Vercel Runtime Log 기준으로 production `5xx` entry가 보이지 않았습니다.
   - direct `500`: `0`
   - direct `502`: `0`
   - direct `503`: `0`
   - direct `504`: `0`
   - `--level error` client-side `5xx` filter: `0`

2. `404`는 dedupe 후 `38`건 확인되었습니다. 확인된 상위 패턴은 `/wp-login.php`, `/.well-known/traffic-advice`, credential/secret JSON 및 `.env` discovery probe로, scanner/bot noise로 분류합니다.

3. `307`은 dedupe 후 `26`건 확인되었습니다. legacy `/features/demo/*`, `/features/documentation/*`, slug 없는 `/whitepapers/:id`, locale-prefixed 경로의 redirect/canonicalization이 중심입니다.

4. `308`은 `0`건으로 이번 window에는 확인되지 않았습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 26 | legacy/canonicalization redirect 샘플 |
| 308 | 0 | 이번 window에서 확인된 행 없음 |
| 404 | 38 | scanner/probe noise 중심 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | 5xx 없음 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 1 | `/wp-login.php` | scanner-noise | WordPress exploit probe |
| 1 | `/.well-known/traffic-advice` | scanner-noise | web standard / Chrome prefetch discovery probe |
| 1 | `/.aws/credentials` | scanner-noise | credential/secret discovery probe |
| 1 | `/google-credentials.json` | scanner-noise | credential/secret discovery probe |
| 1 | `/firebase-service-account.json` | scanner-noise | credential/secret discovery probe |
| 1 | `/secrets.json` | scanner-noise | credential/secret discovery probe |
| 1 | `/keyfile.json` | scanner-noise | credential/secret discovery probe |
| 1 | `/sa-private-key.json` | scanner-noise | credential/secret discovery probe |
| 1 | `/gcp-credentials.json` | scanner-noise | credential/secret discovery probe |
| 1 | `/app/credentials.json` | scanner-noise | credential/secret discovery probe |
| 1 | `/client_secrets.json` | scanner-noise | credential/secret discovery probe |
| 1 | `/sa-key.json` | scanner-noise | credential/secret discovery probe |
| 1 | `/api/client_secret.json` | scanner-noise | credential/secret discovery probe |
| 1 | `/credentials.json` | scanner-noise | credential/secret discovery probe |
| 1 | `/service-account.json` | scanner-noise | probe noise |
| 1 | `/app/.env` | scanner-noise | credential/secret discovery probe |
| 1 | `/google-service-account.json` | scanner-noise | probe noise |
| 1 | `/serviceAccountKey.json` | scanner-noise | probe noise |
| 1 | `/client_secret.json` | scanner-noise | credential/secret discovery probe |
| 1 | `/firebase.json` | scanner-noise | credential/secret discovery probe |

### 307 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 6 | `/features/demo/acp-features/25/review-audit-logs` | redirect | 반복 확인된 legacy demo redirect |
| 1 | `/whitepapers/5` | redirect | slug 없는 whitepaper canonical redirect |
| 1 | `/features/demo` | redirect | legacy/canonicalization redirect sample |
| 1 | `/ko/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops` | redirect | locale-prefixed legacy redirect |
| 1 | `/features/demo/acp-features/9/submit-role-access-workflow` | redirect | legacy/canonicalization redirect sample |
| 1 | `/features/documentation/acp-introduction-download` | redirect | legacy/canonicalization redirect sample |
| 1 | `/company/news` | redirect | legacy/canonicalization redirect sample |
| 1 | `/features/demo/use-cases/22/aws-log-analytics-agent` | redirect | legacy/canonicalization redirect sample |
| 1 | `/blog/25/terrasky-mitoco-buddy` | redirect | legacy/canonicalization redirect sample |
| 1 | `/ja/features/documentation/blog/25/terrasky-mitoco-buddy` | redirect | locale-prefixed legacy redirect |
| 1 | `/ja/features/documentation/white-paper/6/kubernetes-access-control` | redirect | locale-prefixed legacy redirect |
| 1 | `/ja/plans/aip` | redirect | locale-prefixed legacy redirect |

## 대표 Runtime Log 샘플

### 최신 404 샘플

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| 2026-05-29 11:04:11 | 404 | `/wp-login.php` | [runtime-404] {"requestedPath":"/wp-login.php","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0"} | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 10:30:16 | 404 | `/.well-known/traffic-advice` | [runtime-404] {"requestedPath":"/.well-known/traffic-advice","host":"querypie.ai","referer":null,"userAgent":"Chrome Privacy Preserving Prefetch Proxy"} | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 10:26:19 | 404 | `/.aws/credentials` | [runtime-404] {"requestedPath":"/.aws/credentials","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36 Edg/147.0.0.0"} | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 10:26:19 | 404 | `/google-credentials.json` | [runtime-404] {"requestedPath":"/google-credentials.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/146.0.0.0 Safari/537.36"} | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 10:26:19 | 404 | `/firebase-service-account.json` | [runtime-404] {"requestedPath":"/firebase-service-account.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (iPhone; CPU iPhone OS 18_4 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/18.4 Mobile/15E148 Safa | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 10:26:19 | 404 | `/secrets.json` | [runtime-404] {"requestedPath":"/secrets.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36"} | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 10:26:19 | 404 | `/keyfile.json` | [runtime-404] {"requestedPath":"/keyfile.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (X11; Linux x86_64; rv:149.0) Gecko/20100101 Firefox/149.0"} | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 10:26:19 | 404 | `/sa-private-key.json` | [runtime-404] {"requestedPath":"/sa-private-key.json","host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36 Edg/147.0.0.0"} | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |

### 최신 307 샘플

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| 2026-05-29 11:26:49 | 307 | `/whitepapers/5` |  | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 11:00:15 | 307 | `/features/demo` | [runtime-missing-redirect] {"requestedPath":"/features/demo","redirectTarget":"https://www.querypie.com/features/demo","redirectScope":"external","statusCode":307,"host":"querypie.ai","referer":null,"userAgent":"Mozilla/5.0 AppleWebKit/537. | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 10:31:14 | 307 | `/ko/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops` | [runtime-redirect] {"requestedPath":"/ko/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops","redirectTarget":"https://www.querypie.com/ko/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops","redire | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 10:23:24 | 307 | `/features/demo/acp-features/9/submit-role-access-workflow` | [runtime-missing-redirect] {"requestedPath":"/features/demo/acp-features/9/submit-role-access-workflow","redirectTarget":"https://www.querypie.com/features/demo/acp-features/9/submit-role-access-workflow","redirectScope":"external","statusC | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 09:43:33 | 307 | `/features/documentation/acp-introduction-download` | [runtime-redirect] {"requestedPath":"/features/documentation/acp-introduction-download","redirectTarget":"https://querypie.ai/introduction-deck/2/querypie-acp","redirectScope":"same-origin","statusCode":307,"host":"querypie.ai","referer":nu | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 09:27:10 | 307 | `/features/demo/acp-features/25/review-audit-logs` | [runtime-missing-redirect] {"requestedPath":"/features/demo/acp-features/25/review-audit-logs","redirectTarget":"https://www.querypie.com/features/demo/acp-features/25/review-audit-logs","redirectScope":"external","statusCode":307,"host":"q | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 09:23:10 | 307 | `/features/demo/acp-features/25/review-audit-logs` | [runtime-missing-redirect] {"requestedPath":"/features/demo/acp-features/25/review-audit-logs","redirectTarget":"https://www.querypie.com/features/demo/acp-features/25/review-audit-logs","redirectScope":"external","statusCode":307,"host":"q | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |
| 2026-05-29 09:02:38 | 307 | `/company/news` |  | `dpl_BGz6spmLLHUvyrU7xUqv4LaLPGyg` |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

- direct `500`: `0`
- direct `502`: `0`
- direct `503`: `0`
- direct `504`: `0`
- `--level error` 결과 중 status가 5xx로 시작하는 행: `0`

## 운영적 해석

1. `5xx` 이슈는 runtime log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.

2. `404`는 대부분 credential/secret discovery, WordPress, web-standard discovery 계열의 scanner/bot noise입니다. 이 계열은 redirect-review 후보가 아니며, 노이즈 억제가 목적이라면 app redirect보다 Vercel Firewall/WAF 계층에서 deny/challenge를 검토하는 것이 적절합니다.

3. `307`은 기존 redirect 정책에 따른 legacy/canonicalization 동작으로 보입니다. 특히 `/features/demo/acp-features/25/review-audit-logs`가 `6`건으로 가장 많이 확인되었습니다.

4. 이번 window에서는 plateau/cap이 관찰되지 않았지만, Vercel Runtime Log query는 운영 스냅샷이며 source-of-truth traffic metrics가 아닙니다.

## 권장 다음 조치

1. 현재 접근 가능한 runtime logs 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
2. scanner/probe path는 redirect-review work에서 제외합니다.
3. `/features/demo/acp-features/25/review-audit-logs` 같은 반복 redirect path는 다음 cron run에서도 증가하는지 관찰합니다.
4. 2026-05-29 전체 완료 일자 데이터를 보존해야 한다면, 현재 cron처럼 24h 접근 가능 window 안에서 계속 누적 업데이트하거나 별도 archival job이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
