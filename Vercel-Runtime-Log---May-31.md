# Vercel Runtime Log - May 31

날짜: 2026-05-31
감사 수행 시각: 2026-05-31 03:02 KST
저장소 위키: `querypie/corp-web-japan`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `845a2dd` (`Lingo 링크의 QueryPie.ai 정책을 문서화하고 반영 (#588)`)
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-05-31 00:00 KST ~ 2026-05-31 03:02 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-31T00:00:00+09:00`부터 `2026-05-31T03:02:11+09:00`까지
- 실제 데이터 범위: 현재 KST calendar day의 시작부터 감사 시각까지의 rolling 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- 선행 존재 확인: `vercel logs --project corp-web-japan --environment production --since 24h --json --no-branch --scope querypie --limit 50`에서 production runtime log `50` unique rows가 반환되었습니다. 선행 샘플의 상태 구성은 `0=1`, `200=45`, `307=3`, `404=1`였습니다.

## 요약

- `2026-05-31 00:00:00 KST`부터 `2026-05-31 03:02:11 KST`까지 접근 가능한 production Runtime Log 기준으로 확인된 5xx는 없습니다.
- status-specific query에서 확인된 행은 `307` 25건, `404` 1건이며, `308`, `500`, `502`, `503`, `504`, `--level error` 중 5xx는 모두 `0` rows였습니다.
- `307`은 기존 QueryPie 경로 또는 canonical slug로 보내는 redirect evidence가 대부분이며, 일부는 `LinkupBot`, `Bytespider`, `Amazonbot`, `bingbot` 등 crawler/bot user agent에서 발생했습니다.
- `404`는 `/kocyberark.com` 1건입니다. `referer`가 없고 `bingbot` user agent로 관측되어 현재 evidence만으로는 in-site broken link로 보기 어렵습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 이번 window의 status-specific query는 모두 정상 종료했습니다. Dedupe 결과는 307: raw 25 / unique 25, 308: raw 0 / unique 0, 404: raw 1 / unique 1, 500: raw 0 / unique 0, 502: raw 0 / unique 0, 503: raw 0 / unique 0, 504: raw 0 / unique 0입니다. `--level error`는 raw `0` rows였고 client-side 5xx filter 결과는 `0`건입니다.
- Runtime Logs는 모든 user-visible 404를 포괄하지 않습니다. edge/static layer에서 처리된 404는 Runtime Log에 없을 수 있습니다.

## 상태 코드별 요약

| 상태 | 확인된 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 25 | maintained redirect / legacy content redirect / canonical slug redirect 샘플입니다. |
| 308 | 0 | 이 window에서 trailing-slash/canonical 308 row 없음 |
| 404 | 1 | `/kocyberark.com` 1건; referer 없는 crawler/probe-like request로 보입니다. |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` query에서 client-side status filter 기준 5xx 없음 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 1 | `/kocyberark.com` | crawler/probe-like 404 | 최근 샘플 2026-05-31 02:59:32 KST, referer 없음, userAgent `Mozilla/5.0 AppleWebKit/537.36 (KHTML, like Gecko; compatible; bingbot/2.0; +htt` |

### 307 / 308 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 3 | `/company/certifications` | external maintained redirect | 최근 샘플 2026-05-31 00:31:01 KST, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`, target `https://www.querypie.com/company/certifications` |
| 2 | `/company/about-us` | external maintained redirect | 최근 샘플 2026-05-31 00:36:35 KST, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`, target `https://www.querypie.com/company/about-us` |
| 2 | `/company/news` | external maintained redirect | 최근 샘플 2026-05-31 00:22:54 KST, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |
| 2 | `/features/demo/acp-features/10/use-web-terminal` | external legacy demo redirect | 최근 샘플 2026-05-31 02:31:57 KST, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`, target `https://www.querypie.com/features/demo/acp-features/10/use-web-terminal` |
| 2 | `/features/documentation/blog/22/ai-agent-security-replit-case` | same-origin legacy content redirect | 최근 샘플 2026-05-31 00:39:17 KST, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`, target `https://querypie.ai/blog/22/ai-agent-security-replit-case` |
| 2 | `/solutions/acp` | external maintained redirect | 최근 샘플 2026-05-31 00:33:42 KST, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`, target `https://www.querypie.com/solutions/acp` |
| 2 | `/solutions/aip` | external maintained redirect | 최근 샘플 2026-05-31 00:28:22 KST, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`, target `https://www.querypie.com/solutions/aip` |
| 2 | `/solutions/aip/mcp-gateway` | external maintained redirect | 최근 샘플 2026-05-31 00:25:43 KST, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`, target `https://www.querypie.com/solutions/aip/mcp-gateway` |
| 1 | `/features/demo/acp-features/3/integrating-querypie-with-tableau` | external legacy demo redirect | 최근 샘플 2026-05-31 02:16:06 KST, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`, target `https://www.querypie.com/features/demo/acp-features/3/integrating-querypie-with-tableau` |
| 1 | `/features/demo/use-cases/8/data-analytics-agent-2` | same-origin legacy content redirect | 최근 샘플 2026-05-31 01:36:55 KST, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`, target `https://querypie.ai/use-cases/8/data-analytics-agent-2` |
| 1 | `/features/documentation/white-paper/27/llm-evaluation-agentic-rag-part2` | same-origin legacy content redirect | 최근 샘플 2026-05-31 01:05:47 KST, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`, target `https://querypie.ai/whitepapers/27/llm-evaluation-agentic-rag-part2` |
| 1 | `/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026` | crawler-triggered redirect | 최근 샘플 2026-05-31 00:03:24 KST, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`, target `https://querypie.ai/whitepapers/28/ai-agent-guardrails-governance-2026` |
| 1 | `/ko/features/documentation/white-paper/3/parsing-sql-query-structural-interface` | crawler-triggered redirect | 최근 샘플 2026-05-31 00:08:23 KST, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`, target `https://www.querypie.com/ko/features/documentation/white-paper/3/parsing-sql-query-structural-interface` |
| 1 | `/search` | external maintained redirect | 최근 샘플 2026-05-31 00:20:12 KST, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN`, target `https://www.querypie.com/search` |
| 1 | `/whitepapers/18` | canonical slug redirect | 최근 샘플 2026-05-31 01:10:32 KST, deploymentId `dpl_8AAbRV1ifs2R1A4E7WFvjaAZHtdN` |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx row 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 Runtime Log 기준으로 이 window에 없습니다. direct `500`/`502`/`503`/`504` query와 `--level error` client-side filter 모두 `0`건입니다.
2. `307` 25건은 기존 경로 호환 redirect 또는 slug canonicalization으로 보이며, 현재 evidence만으로 production 장애 징후는 아닙니다.
3. `/kocyberark.com` 404 1건은 `referer: null`과 crawler user agent 조합이어서, 즉시 redirect rule을 추가할 후보로 보지 않습니다.
4. 선행 24h existence check에서 최근 production logs가 정상적으로 반환되었으므로, 5xx `0` count는 인증/조회 실패가 아니라 해당 status-specific window에서의 미검출로 해석합니다.

## 권장 다음 조치

- 현재 접근 가능한 Runtime Log 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
- 다음 cron 실행에서 같은 `May 31` 페이지를 업데이트하여 `00:00 KST`부터 새 감사 시각까지의 rolling daily window를 확장합니다.
- 이후 실행에서 동일 application/content path의 404가 반복되면 current production HTML/sitemap emission 여부를 확인한 뒤 redirect-review 후보로 분리합니다.
- 완료된 full-day authoritative report가 필요하면, Vercel의 최근 24h 접근 제약을 우회할 별도 log archival pipeline이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
