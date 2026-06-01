# Vercel Runtime Log - Jun 1

날짜: 2026-06-01
감사 수행 시각: 2026-06-01 09:01 KST
저장소 위키: `querypie/corp-web-japan`
참고 페이지:
- [Vercel Runtime Log - May 31](Vercel-Runtime-Log---May-31)
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `845a2dd` (`Lingo 링크의 QueryPie.ai 정책을 문서화하고 반영 (#588)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-06-01 00:00:00 KST ~ 2026-06-01 09:01:29 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-06-01 00:00:00+09:00`부터 `2026-06-01 09:01:29+09:00`까지
- 실제 데이터 범위: 당일 진행 중인 로그이며 감사 시각(`09:01 KST`)까지의 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- Vercel CLI historical query syntax는 `vercel logs --help`에서 `--project`, `--environment`, `--since`, `--until`, `--status-code`, `--json`, `--no-branch`, `--scope` 지원을 확인했습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 최근 24h existence check는 unique `50`행을 반환했고 모두 `200`이어서 production Runtime Log 접근 자체는 정상으로 확인했습니다.
- 이번 status-specific query는 각 상태별 raw JSON line과 dedupe 후 unique row 수가 동일했고, 1000행 cap 또는 50-row plateau는 관찰되지 않았습니다.

## 요약

1. `2026-06-01` 00:00~09:01 KST 접근 가능한 Vercel production Runtime Logs 기준으로 `5xx` entry가 보이지 않았습니다.
   - direct `500`: `0`
   - direct `502`: `0`
   - direct `503`: `0`
   - direct `504`: `0`
   - `--level error` client-side `5xx` filter: `0`
2. `404`는 확인된 `16`행 중 대부분이 config/secret discovery probe이며, `/posts/event/*` 및 일부 `/events/*` stale path가 소수 보입니다.
3. `307`은 확인된 `23`행으로 legacy documentation/demo 경로, locale-prefixed 경로, ID-only detail URL canonicalization redirect가 섞여 있습니다. `308`은 `0`행입니다.
4. 현재까지 반복적인 application runtime exception이나 server-error signature는 확인되지 않았습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 23 | legacy/canonical redirect 샘플 |
| 308 | 0 | 확인된 308 없음 |
| 404 | 16 | scanner/probe 중심, 일부 stale-path |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | 5xx 없음 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 1 | `/credentials.json` | scanner-noise | config/secret discovery probe |
| 1 | `/api/env` | scanner-noise | config/secret discovery probe |
| 1 | `/account.json` | scanner-noise | config/secret discovery probe |
| 1 | `/key.json` | scanner-noise | config/secret discovery probe |
| 1 | `/secrets.json` | scanner-noise | config/secret discovery probe |
| 1 | `/firebase.json` | scanner-noise | config/secret discovery probe |
| 1 | `/service-account.json` | scanner-noise | config/secret discovery probe |
| 1 | `/actuator/env` | scanner-noise | config/secret discovery probe |
| 1 | `/gcp-credentials.json` | scanner-noise | config/secret discovery probe |
| 1 | `/posts/event/3` | stale-path | legacy `/posts/event/*` 경로 |
| 1 | `/wp-login.php` | scanner-noise | WordPress exploit probe |
| 1 | `/js/config.js` | scanner-noise | config discovery probe |
| 1 | `/.aws/credentials` | scanner-noise | config/secret discovery probe |
| 1 | `/env` | scanner-noise | config/secret discovery probe |
| 1 | `/events/6/kansai-ai-meetup-vol-3` | stale-path | 현재 로컬 콘텐츠에 없는 이벤트 경로 샘플 |
| 1 | `/posts/event/5` | stale-path | legacy `/posts/event/*` 경로 |

### 307 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 2 | `/api/og/ja` | redirect | missing-path allowlist의 external redirect 샘플 |
| 2 | `/features/demo/acp-features/10/use-web-terminal` | redirect | legacy demo 경로 redirect |
| 1 | `/ko/features/documentation/acp-introduction-download` | redirect | locale/legacy 경로 external redirect |
| 1 | `/features/documentation/blog/5/technology-humanity-convergence` | redirect | legacy documentation 경로의 canonical redirect |
| 1 | `/whitepapers/8` | redirect | ID-only detail URL canonical slug redirect |
| 1 | `/glossary/1` | redirect | ID-only detail URL canonical slug redirect |
| 1 | `/events/5/ai-dashi-saas-webinar-recording` | redirect | 운영 중인 redirect 정책 샘플 |
| 1 | `/whitepapers/21` | redirect | ID-only detail URL canonical slug redirect |
| 1 | `/ja/search` | redirect | locale/legacy 경로 external redirect |
| 1 | `/company/contact-us` | redirect | missing-path allowlist의 external redirect 샘플 |
| 1 | `/ko/features/documentation/white-paper/1/personal-data-identification-analysis-ai` | redirect | locale/legacy 경로 external redirect |
| 1 | `/services/acp` | redirect | locale/legacy 경로 external redirect |
| 1 | `/blog/10` | redirect | ID-only detail URL canonical slug redirect |
| 1 | `/features/documentation/blog/10/customer-centric-tpm-life` | redirect | legacy documentation 경로의 canonical redirect |
| 1 | `/ko/features/documentation/white-paper/19/google-agentspace-vs-querypie-mcp-pam` | redirect | locale/legacy 경로 external redirect |
| 1 | `/ko/features/documentation/white-paper/23/rag-security-querypie-builds-the-bridge` | redirect | locale/legacy 경로 external redirect |
| 1 | `/ja/features/demo/webinars/12/querypie-server-management-ja` | redirect | locale/legacy 경로 external redirect |
| 1 | `/features/documentation/blog/23/querypie-payroll-partnership` | redirect | legacy documentation 경로의 canonical redirect |
| 1 | `/ja/features/documentation/blog/10/customer-centric-tpm-life` | redirect | locale/legacy 경로 external redirect |
| 1 | `/ko/features/documentation/white-paper/3/parsing-sql-query-structural-interface` | redirect | locale/legacy 경로 external redirect |

### 308 샘플

이 window에서 확인된 production 308 runtime-log 행이 없습니다.

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

## 운영적 해석

1. `5xx` 이슈는 runtime log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.
2. `404`는 `/credentials.json`, `/api/env`, `/account.json`, `/key.json`, `/secrets.json`, `/firebase.json`, `/service-account.json`, `/actuator/env`, `/gcp-credentials.json`, `/.aws/credentials` 등 config/secret probe가 중심입니다. redirect-review 후보가 아니라 scanner/bot noise로 분류합니다.
3. `/posts/event/3`, `/posts/event/5`, `/events/6/kansai-ai-meetup-vol-3`는 stale content path로 보이지만 이번 window에서는 각 1건 수준입니다. 반복 증가 시 별도 콘텐츠/라우팅 정책 감사 대상으로 분리합니다.
4. `307`은 legacy 경로를 현재 canonical local route 또는 `www.querypie.com` 외부 route로 보내는 기존 redirect 정책의 정상 동작으로 보입니다.
5. Runtime Logs는 edge/static 404 전체를 포착하지 않을 수 있으므로, 이 리포트의 `404` 수치는 사용자-visible 404 전체량이 아니라 runtime-visible evidence입니다.

## 권장 다음 조치

1. 현재 접근 가능한 Runtime Logs 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
2. config/secret/exploit probe path는 redirect-review work에서 제외하고, 모니터링 리포트에서 scanner noise bucket으로만 집계합니다.
3. `/posts/event/*` 및 존재하지 않는 `/events/*` stale-path가 다음 run에서도 반복되면 current HTML/sitemap emission 여부를 별도로 확인합니다.
4. 완료된 일자 전체 데이터를 정확히 보존해야 한다면, Vercel 최근 24h 접근 제약 때문에 별도 archival job이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
