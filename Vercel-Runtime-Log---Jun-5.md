# Vercel Runtime Log - Jun 5

날짜: 2026-06-05
감사 수행 시각: 2026-06-05 09:01 KST
저장소 위키: `querypie/corp-web-japan`
참고 페이지:
- [Vercel Runtime Log - May 20](Vercel-Runtime-Log---May-20)
- [Vercel Runtime Log - Jun 1](Vercel-Runtime-Log---Jun-1)
제품 저장소 `origin/main` 스냅샷: `845a2dd8e5f7a8f427f4213306e506e7f9fd22ce` (`Lingo 링크의 QueryPie.ai 정책을 문서화하고 반영 (#588)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-05 00:00 KST ~ 2026-06-05 09:01 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-05T00:00:00+09:00`부터 `2026-06-05T09:01:55+09:00`까지
- 실제 데이터 범위: 현재 KST 날짜의 당일 진행 중인 Runtime Log이며 감사 시각까지의 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI 확인: `vercel logs --help`에서 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--level`, `--json`, `--no-branch`, `--scope` 지원을 확인했습니다.
- 사전 existence probe: `--since 24h --limit 50` production sample에서 고유 50행이 조회되었고 status mix는 `200` 47건, `307` 2건, `404` 1건이었습니다.

## 요약

- 이 window에서 production `5xx` Runtime Log는 확인되지 않았습니다. direct `500`/`502`/`503`/`504` 쿼리와 `--level error` client-side 5xx 필터가 모두 `0`건입니다.
- 확인된 404는 `9`행입니다. 주요 항목은 WordPress/secret/security discovery probe(`wp-config.php.bak`, `/.aws/credentials`, `/security.txt`, `/.well-known/security.txt`)와 stale/direct-access 경로(`/about`, `/posts/event/4`, `/ads.txt`, 인용부호가 포함된 malformed use-case URL)입니다.
- 확인된 307은 `23`행입니다. 대부분 legacy/canonical redirect 정책에 의해 처리되는 구형 문서·데모·locale-prefixed 경로이며, 현재 5xx와 연결된 신호는 없습니다.
- 308은 확인되지 않았습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 확인된 행 기준 evidence로 해석해야 합니다.
- 이번 실행의 status-specific query는 raw JSON line 수와 dedupe 후 unique 수가 같았습니다. 관측된 plateau 또는 1000-line cap은 없었습니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다. 이번 window에서는 `--level error` 결과 자체도 0행입니다.
- Runtime Logs는 모든 user-visible 404를 포괄하지 않을 수 있습니다. edge/static layer에서 처리된 404는 Runtime Log에 나타나지 않을 수 있습니다.
- 이번 실행에서는 수동 live `curl` 재검증을 수행하지 않았으므로, 아래 count는 log-derived evidence만 반영합니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 23 | legacy/canonical redirect 샘플; 각 경로 1건씩 확인 |
| 308 | 0 | 확인된 308 없음 |
| 404 | 9 | scanner/probe 성격과 stale/direct-access 성격이 혼재 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` 결과 자체도 0행이며 confirmed 5xx 없음 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 2 | `/wp-config.php.bak` | scanner-noise / exploit-probe | WordPress config backup probe |
| 1 | `/%E2%80%9C/features/demo/use-cases/24/aws-solutions-architect-ai-agent%E2%80%9D` | malformed/stale | URL에 스마트 따옴표가 포함된 직접/crawler 접근; `AhrefsBot`, referer 없음 |
| 1 | `/security.txt` | scanner-noise / security-discovery | security.txt discovery 요청; `DNSCrawler`, referer 없음 |
| 1 | `/.well-known/security.txt` | scanner-noise / security-discovery | well-known security.txt discovery 요청; `DNSCrawler`, referer 없음 |
| 1 | `/about` | stale/direct-access | 현재 사이트의 회사 소개 canonical path는 `/about-us`; referer 없음 |
| 1 | `/posts/event/4` | stale-path | legacy `/posts/event/*` 경로; `meta-externalagent` crawler 직접 접근 |
| 1 | `/.aws/credentials` | scanner-noise / secret-probe | credential discovery probe |
| 1 | `/ads.txt` | crawler/static probe | ads.txt discovery 요청 |

### 307 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 1 | `/ja/company/certifications` | redirect | `https://www.querypie.com/ja/company/certifications` 외부 redirect; Googlebot |
| 1 | `/features/documentation/white-paper/15/redefining-pam-for-the-mcp-era` | redirect | `https://querypie.ai/whitepapers/15/redefining-pam-for-the-mcp-era` |
| 1 | `/features/documentation/white-paper/29/ai-agent-guardrails-governance-2026-implementation` | redirect | `https://querypie.ai/whitepapers/29/ai-agent-guardrails-governance-2026-implementation` |
| 1 | `/ja/features/demo/acp-features/16/connect-database-querypie-agent` | redirect | `https://www.querypie.com/ja/features/demo/acp-features/16/connect-database-querypie-agent` 외부 redirect |
| 1 | `/company/news` | redirect | serverless redirect row; target은 log message에 없음 |
| 1 | `/features/documentation/white-paper/16/next-step-mcp-pam` | redirect | `https://querypie.ai/whitepapers/16/next-step-mcp-pam` |
| 1 | `/ja/features/documentation/blog/10/customer-centric-tpm-life` | redirect | `https://querypie.ai/blog/10/customer-centric-tpm-life` |
| 1 | `/ja` | redirect | `https://querypie.ai/` |
| 1 | `/ja/features/documentation/white-paper/17/ai-autonomous-access-control` | redirect | `https://querypie.ai/whitepapers/17/ai-autonomous-access-control` |
| 1 | `/events/5/ai-dashi-saas-webinar-recording` | redirect | canonical event slug redirect row |
| 1 | `/ja/features/demo/webinars/25/air-company-querypie-ai-usecase-webinar` | redirect | upstream `www.querypie.com` redirect |
| 1 | `/features/documentation/blog/13/what-businesses-can-learn-from-sentiment-analysis` | redirect | `https://querypie.ai/blog/13/what-businesses-can-learn-from-sentiment-analysis` |
| 1 | `/ja/features/documentation/blog/2/querypie-cracking-global-markets` | redirect | `https://querypie.ai/blog/2/querypie-cracking-global-markets` |
| 1 | `/features/demo/use-cases/28/quotation-analyze-ai-agent` | redirect | `https://querypie.ai/use-cases/28/quotation-analyze-ai-agent` |
| 1 | `/features/demo/acp-features/4/connect-kubernetes-agent` | redirect | legacy ACP demo path redirect |
| 1 | `/platform/ai/aip/usage-based-llm` | redirect | legacy platform path redirect |
| 1 | `/features/demo/webinars/3/device-security-mdm-kandji` | redirect | legacy webinar path redirect |
| 1 | `/ko/features/documentation/white-paper/7/pac-policy-as-code` | redirect | locale-prefixed legacy whitepaper redirect |
| 1 | `/features/documentation` | redirect | legacy documentation index redirect |
| 1 | `/features/demo/acp-features/20/apply-data-masking-policies` | redirect | legacy ACP demo redirect |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | confirmed 5xx 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 Runtime Log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 clean입니다.
2. `404`는 소량이며, 운영상 즉시 redirect-review 대상으로 보기 어려운 probe/stale/direct-access 성격이 강합니다.
3. `/posts/event/4`는 legacy `/posts/...` 계열의 stale 외부/crawler 접근으로 보이며, 현재 canonical event route 정책과 충돌하는 runtime error는 아닙니다.
4. `/%E2%80%9C/features/demo/use-cases/24/aws-solutions-architect-ai-agent%E2%80%9D`는 스마트 따옴표가 붙은 malformed URL입니다. 1건의 crawler 접근이며 현재 in-site 링크 문제로 단정할 근거는 없습니다.
5. `307`은 기존 legacy route redirect 정책의 정상 동작으로 보입니다. 같은 deploymentId(`dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`)에서 처리되었지만 5xx나 exception signature는 동반되지 않았습니다.

## 권장 다음 조치

- 현재 접근 가능한 Runtime Log 기준으로 `2026-06-05 00:00~09:01 KST` window의 5xx 상태는 clean으로 유지합니다.
- scanner/probe path(`wp-config.php.bak`, `/.aws/credentials`, `/security.txt`, `/.well-known/security.txt`, `/ads.txt`)는 redirect-review 후보에서 제외하고 monitoring/reporting 단계에서 noise bucket으로 분류합니다.
- `/about`, `/posts/event/4`, malformed use-case URL은 반복량이 증가할 때만 별도 stale-link 조사를 권장합니다. 이번 window에서는 각 1건 수준으로 즉시 라우팅 변경을 권장하지 않습니다.
- 당일 전체 리포트는 이후 3시간 주기 실행에서 같은 Jun 5 페이지를 계속 갱신해야 합니다. 완료된 하루 전체의 authoritative total이 필요하면 Runtime Log 만료 전에 별도 archival pipeline이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
