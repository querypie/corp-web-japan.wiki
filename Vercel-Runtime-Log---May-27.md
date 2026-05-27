# Vercel Runtime Log - May 27

날짜: 2026-05-27
감사 수행 시각: 2026-05-27 21:00 KST
저장소 위키: `querypie/corp-web-japan`
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-05-27 00:00:00 KST ~ 2026-05-27 21:00:38 KST
저장소 `origin/main` 컨텍스트: `bf23acf` — test: add stage sitemap E2E workflow (#581)

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-27T00:00:00+09:00`부터 `2026-05-27T21:00:38+09:00`까지
- 실제 데이터 범위: 당일 진행 중인 로그이며 감사 시각까지의 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`
- existence check: 최근 24시간 production Runtime Log는 `50` raw rows / `50` unique rows로 확인되었고, sampled status mix는 `200`만 확인되었습니다.

## 요약

1. `2026-05-27` 00:00~21:00 KST 접근 가능한 Vercel Runtime Logs 기준으로 production `5xx` entry가 보이지 않았습니다.
   - direct `500`: `0`
   - direct `502`: `0`
   - direct `503`: `0`
   - direct `504`: `0`
   - `--level error` client-side `5xx` filter: `0`
2. `307`은 raw JSON line `1000`개가 출력되었으나 dedupe 후 `50` unique rows로 plateau되었습니다. `/company/news`, `/ko/company/about-us`, legacy documentation/blog/whitepaper route, locale route redirect 등이 포함된 sampled top-set입니다.
3. `404`는 `23` unique rows입니다. `/.well-known/traffic-advice` 같은 scanner/probe noise가 포함되어 있으며, `/ip`, `/posts/event/*`, `/about`, `/t/platforms/*`, malformed 인용부호 URL, stale asset 후보가 소량 보입니다.
4. 현재 window에서는 구체적인 server-error 신호가 없으므로 runtime-visible evidence 기준 production 5xx 불안정성은 확인되지 않았습니다.

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- 본 감사는 당일 21:00 KST에 수행되었으므로, 보고된 수치는 00:00~21:00 구간의 부분 데이터입니다.
- `307` status-specific query는 raw JSON line `1000`개가 출력되었으나 dedupe 후 `50` unique rows로 plateau되었습니다. 이는 exact total이 아니라 sampled top-set입니다.
- Runtime Logs는 edge/static 404 전체를 보장하지 않습니다. 이 보고서는 runtime-visible evidence만 다룹니다.

## 상태 코드별 요약

| 상태 | 확인된 샘플 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 | raw 1000행이 dedupe 후 50 unique rows로 plateau된 sampled top-set; legacy/redirect 경로 샘플 |
| 308 | 0 | 확인된 행 없음 |
| 404 | 23 | scanner/probe noise와 일부 stale/malformed 경로; exact traffic total이 아닌 runtime-visible rows |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | `--level error` query 자체도 0 unique rows였으며, client-side status filter 기준 5xx 없음 |

## 주요 307 / 리다이렉트 패턴

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 4 | `/company/news` | redirect | sampled redirect/canonicalization 경로 |
| 2 | `/ko/company/about-us` | redirect | external locale redirect 샘플 |
| 2 | `/features/documentation/glossary-items` | redirect | legacy documentation redirect 샘플 |
| 2 | `/ko/features/documentation/querypie-install-guide` | redirect | external locale redirect 샘플 |
| 1 | `/services/aip` | redirect | redirect/canonicalization 샘플 |
| 1 | `/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops` | redirect | `/whitepapers/21/...`로 redirect되는 legacy whitepaper 경로 |
| 1 | `/features/documentation/blog/12/internal-data-leaks` | redirect | `/blog/12/...`로 redirect되는 legacy blog 경로 |
| 1 | `/features/documentation/blog/14/data-observability` | redirect | `/blog/14/...`로 redirect되는 legacy blog 경로 |
| 1 | `/ja/features/documentation/blog/8` | redirect | external locale redirect 샘플 |
| 1 | `/features/documentation/white-paper/2/shell-native-command-control-ssh-proxy-architecture` | redirect | `/whitepapers/2/...`로 redirect되는 legacy whitepaper 경로 |
| 1 | `/features/demo/use-cases/18/baggage-operations-ai-agent` | redirect | `/use-cases/18/...`로 redirect되는 legacy use-case 경로 |
| 1 | `/events/1/ai-agent-adoption-webinar` | redirect | event canonicalization 샘플 |
| 1 | `/whitepapers/18` | redirect | slug 없는 whitepaper detail canonicalization 샘플 |
| 1 | `/ja` | redirect | locale redirect 샘플 |

## 주요 404 패턴

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 4 | `/.well-known/traffic-advice` | scanner-noise | scanner/bot probe로 분류, redirect-review 제외 |
| 3 | `/ip` | review-candidate | 반복 여부 모니터링 대상; 현재 row들은 `referer: null` 형태 |
| 1 | `/posts/event/1` | stale-path | legacy `/posts/event/*` 경로; user-agent는 Meta crawler로 확인됨 |
| 1 | `/posts/event/5` | stale-path | legacy `/posts/event/*` 경로; user-agent는 Meta crawler로 확인됨 |
| 1 | `/about` | review-candidate | 소량 직접 접근 또는 stale external link 가능성 |
| 1 | `/%E2%80%9C/features/demo/use-cases/24/aws-solutions-architect-ai-agent%E2%80%9D` | malformed-url | smart quote가 포함된 malformed URL; redirect-review 기본 제외 |
| 1 | `/t/platforms/aip` | stale-path | 구형 `/t/...` route family 후보; 반복 여부 모니터링 |
| 1 | `/t/services/fde` | stale-path | 구형 `/t/...` route family 후보; 반복 여부 모니터링 |
| 1 | `/t/platforms/aip/integrations` | stale-path | 구형 `/t/...` route family 후보; 반복 여부 모니터링 |
| 1 | `/t/platforms/aip/mcp-gateway` | stale-path | 구형 `/t/...` route family 후보; 반복 여부 모니터링 |
| 1 | `/t/platforms/aip/usage-based-llm` | stale-path | 구형 `/t/...` route family 후보; 반복 여부 모니터링 |
| 1 | `/t/platforms/acp` | stale-path | 구형 `/t/...` route family 후보; 반복 여부 모니터링 |
| 1 | `/en` | review-candidate | 소량 locale/direct access 후보 |
| 1 | `/internal.` | malformed/probe | 단일 비정상 접미사 요청; redirect-review 제외 |
| 1 | `/assets/image/whitepapers/24/thumbnail.png` | asset/static | stale asset 또는 static miss 후보 |
| 1 | `/sitemaps.xml` | scanner-noise | sitemap probe; redirect-review 제외 |
| 1 | `/posts/event/3` | stale-path | legacy `/posts/event/*` 경로; 반복 여부 모니터링 |
| 1 | `/sitemap.xml.gz` | scanner-noise | sitemap probe; redirect-review 제외 |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| - | - | - | 확인된 5xx 행 없음 | - |

## 운영적 해석

1. `5xx` 이슈는 runtime log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.
2. `404`는 18:01 KST 기준 `21`건에서 21:00 KST 기준 `23`건으로 소폭 증가했습니다. 추가로 `/posts/event/1`, `/posts/event/5` 같은 legacy event path가 Meta crawler user-agent로 관측되었고, 현재까지 단일 애플리케이션 경로에서 장애성 반복 404로 볼 만큼 강한 패턴은 없습니다.
3. `307`은 기존 redirect 정책의 runtime-visible 샘플로 보입니다. raw 결과가 cap에 도달했고 dedupe 후 50 unique rows로 plateau되었으므로 전체 redirect traffic total로 해석하지 않습니다.
4. scanner/probe noise는 redirect 규칙 후보로 보지 않고 모니터링/분류 단계에서 제외하는 것이 적절합니다.

## 권장 다음 조치

1. 현재 접근 가능한 runtime logs 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
2. `/.well-known/traffic-advice`, sitemap probe 등 scanner/probe path는 redirect-review work에서 제외합니다.
3. `/ip`, `/about`, `/t/platforms/*`, `/posts/event/*`는 다음 cron run에서도 반복되는지 확인하고, 반복·referrer evidence가 누적될 때만 redirect 또는 routing policy 검토 대상으로 올립니다.
4. `/assets/image/whitepapers/24/thumbnail.png`는 stale asset 후보입니다. 반복되거나 first-party referrer가 확인되면 현재 콘텐츠의 image path 발행 여부를 별도로 점검합니다.
5. 2026-05-27 24:00 KST 이후 완료된 당일 전체 데이터가 필요하다면, 이 cron은 접근 가능한 24h window 안에서만 동작하므로 별도의 지속 수집 파이프라인이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
