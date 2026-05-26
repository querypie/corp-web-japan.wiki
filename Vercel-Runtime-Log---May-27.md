# Vercel Runtime Log - May 27

날짜: 2026-05-27
감사 수행 시각: 2026-05-27 03:00 KST
저장소 위키: `querypie/corp-web-japan`
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-05-27 00:00:00 KST ~ 2026-05-27 03:00 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-27 00:00:00`부터 당일 감사 시각까지
- 실제 데이터 범위: 당일 진행 중인 로그이며 감사 시각(`03:00 KST`)까지의 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 본 감사는 당일 03:00 KST에 수행되었으므로, 보고된 수치는 00:00~03:00 구간의 부분 데이터입니다.

## 요약

1. `2026-05-27` 00:00~03:00 KST 접근 가능한 Vercel runtime logs 기준으로 production `5xx` entry가 보이지 않았습니다.
   - direct `500`: `0`
   - direct `502`: `0`
   - direct `503`: `0`
   - direct `504`: `0`
   - `--level error` client-side `5xx` filter: `0`

2. `307`은 legacy 경로 및 canonicalization redirect 패턴이 `9` unique rows로 확인되었습니다. `308`은 없습니다.

3. `404`는 현재일 00:00~03:00 창의 direct status-code query에서 `0`건입니다. 지난 12시간 교차 확인에서는 `23` unique rows의 scanner/probe noise가 확인되었으나, 이는 대부분 5월 26일 후반 시간대의 샘플입니다.

4. 구체적인 5xx runtime error 신호가 없으므로, 현재까지 server-error 불안정성은 없는 것으로 판단됩니다.

## 상태 코드별 요약

| 상태 | 확인된 샘플 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 9 | legacy `/features/documentation/*`, `/features/demo/*`, 콘텐츠 경로 redirect 샘플 |
| 308 | 0 | 없음 |
| 404 | 0 | 현재일 00:00~03:00 창에서 없음 (12h 교차 확인: scanner noise 23건) |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | 5xx 없음 |

## 주요 404 / 리다이렉트 패턴

### 307 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 1 | `/whitepapers/17/mcp-security-threats` | redirect | empty message |
| 1 | `/blog/9/penetration-testing-standard` | redirect | empty message |
| 1 | `/blog/8/secure-login-token-management` | redirect | empty message |
| 1 | `/features/documentation/white-paper/17/mcp-security-threats` | redirect | `https://querypie.ai/whitepapers/17/mcp-security-threats` same-origin redirect |
| 1 | `/features/documentation/blog/9` | redirect | `https://www.querypie.com/features/documentation/blog/9` 외부 redirect |
| 1 | `/features/documentation/blog/9/penetration-testing-standard` | redirect | `https://querypie.ai/blog/9/penetration-testing-standard` same-origin redirect |
| 1 | `/features/documentation/blog/8/secure-login-token-management` | redirect | `https://querypie.ai/blog/8/secure-login-token-management` same-origin redirect |
| 1 | `/features/documentation/blog/8` | redirect | `https://www.querypie.com/features/documentation/blog/8` 외부 redirect |
| 1 | `/features/demo/acp-features/14/register-servers` | redirect | `https://www.querypie.com/features/demo/acp-features/14/register-servers` 외부 redirect |

### 404 (12h 교차 확인 샘플)

현재일 00:00~03:00 창에서는 direct `404` 행이 없었습니다. 12h 교차 확인에서 관찰된 scanner/probe noise 목록은 다음과 같습니다.

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 3 | `/wp-json/wp/v2/posts` | scanner-noise | WordPress exploit probe |
| 2 | `/xmlrpc.php` | scanner-noise | WordPress exploit probe |
| 2 | `/.well-known/traffic-advice` | scanner-noise | web standard discovery probe |
| 2 | `/feed` | scanner-noise | feed probe |
| 1 | `/posts/event/1` | scanner-noise | legacy path probe |
| 1 | `/posts/event/5` | scanner-noise | legacy path probe |
| 1 | `/_next/data` | scanner-noise | framework path probe |
| 1 | `/api/v1/posts` | scanner-noise | API probe |
| 1 | `/api/articles` | scanner-noise | API probe |
| 1 | `/api/posts` | scanner-noise | API probe |
| 1 | `/wp-json/wp/v2/pages` | scanner-noise | WordPress exploit probe |
| 1 | `/feed.xml` | scanner-noise | feed probe |
| 1 | `/index.xml` | scanner-noise | feed probe |
| 1 | `/atom.xml` | scanner-noise | feed probe |
| 1 | `/rss` | scanner-noise | feed probe |
| 1 | `/sitemap_index.xml` | scanner-noise | sitemap probe |
| 1 | `/sitemap.xml.gz` | scanner-noise | sitemap probe |
| 1 | `/posts/event/6` | scanner-noise | legacy path probe |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

## 운영적 해석

1. `5xx` 이슈는 runtime log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.

2. `404`는 현재일 00:00~03:00 구간에서 direct 확인되지 않았습니다. 12h 교차 확인에서 관찰된 항목은 전원 scanner/bot noise이며 콘텐츠/애플리케이션 관련 반복 404는 없습니다.

3. `307`은 legacy `/features/documentation/*`, `/features/demo/*` 경로의 redirect가 대부분이며, 일부는 `querypie.ai` same-origin redirect이고 일부는 `www.querypie.com` 외부 redirect입니다. 이는 기존에 운영 중인 redirect 정책의 정상 동작으로 보입니다.

4. `308`은 이 window에서 확인되지 않았습니다.

## 권장 다음 조치

1. 현재 접근 가능한 runtime logs 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
2. scanner/probe path는 redirect-review work에서 제외합니다.
3. 2026-05-27 24:00 KST 이후 완료된 당일 전체 데이터가 필요하다면, 이 cron은 접근 가능한 24h window 안에서만 동작하므로 별도의 지속 수집 파이프라인이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
