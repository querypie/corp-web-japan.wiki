# Vercel Runtime Log - May 22

날짜: 2026-05-22
감사 수행 시각: 2026-05-22 02:16 KST
저장소 위키: `querypie/corp-web-japan`
Vercel 프로젝트: `corp-web-japan`
환경: `production`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `78e44b5` (`fix: offset publication detail sidebar (#579)`)

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-22 00:00:00`부터 `2026-05-22 23:59:59`까지
- 실제 데이터 범위: `2026-05-21 02:16` KST ~ `2026-05-22 02:16` KST (최근 24시간만 접근 가능, 당일 부분 데이터)
- 확인 초점: `307`/`308`, `404`, `500`/`502`/`503`/`504`, `--level error`

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 `5xx`가 아닌 행이 섞일 수 있으므로 `5xx` 집계는 status field를 기준으로 별도 필터링했습니다.
- `307` status-specific query에서 raw JSON line은 `1000`개까지 출력되었으나, dedupe 후 `50` unique log ID로 plateau되었습니다. 이는 ceiling이 아닌 sampled top-set입니다.
- Manual live recheck는 로그 수집 후 별도에 실행했으므로, 로그 기반 count에는 포함되지 않습니다.

## 요약

1. `5xx`는 이 window에 전혀 없습니다. `direct 500`/`502`/`503`/`504` 및 `--level error` client-side `5xx` 필터 모두 `0`건입니다.

2. `307`은 legacy 경로 및 canonicalization redirect 패턴이 sampled top-set(`50` unique rows)에 보입니다. raw line은 `1000`으로 capped 상태이므로 exact volume이 아닙니다.

3. `404`는 당일 창 기준 `37` unique row(중복 제거 후 `21` distinct path)로 낮습니다. 대다수는 scanner/bot noise입니다.

4. `308`은 `/demo/use-cases`에서 `2`건 확인되었습니다.

## 상태 코드별 요약

| 상태 | 확인된 샘플 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 unique (raw >= 1000) | legacy `/features/demo/*`, `/features/documentation/*`, locale-prefixed 경로 redirect 샘플; capped |
| 308 | 2 | `/demo/use-cases` trailing-slash redirect |
| 404 | 37 | scanner/probe + stale 에셋 + stale 콘텐츠 샘플; exact total이 아님 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | error-level 로그 자체가 없음 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 7 | `/ip` | scanner-noise | 일반적 probe |
| 4 | `/.well-known/traffic-advice` | scanner-noise | Chrome Privacy Preserving Prefetch Proxy |
| 3 | `/customer/address_file/upload` | scanner-noise | exploit probe 추정 |
| 2 | `/querypie/license/community/apply` | stale-link | 과거 QueryPie community 라이선스 경로 |
| 2 | `/wp-login.php` | scanner-noise | WordPress exploit probe |
| 1 | `/FileZilla.xml` | scanner-noise | config probe |
| 1 | `/posts/event/4` | stale-link | 과거 이벤트 경로; 이전 503에서 404로 변화 |
| 1 | `/actuator/env` | scanner-noise | exploit probe |
| 1 | `/api/env` | scanner-noise | config probe |
| 1 | `/appsettings.json` | scanner-noise | config probe |
| 1 | `/secrets.json` | scanner-noise | secret probe |
| 1 | `/api/config` | scanner-noise | config probe |
| 1 | `/xmlrpc.php` | scanner-noise | WordPress exploit probe |
| 1 | `/api/og` | scanner-noise | Googlebot probe |
| 1 | `/tmp/http4kexample` | scanner-noise | exploit probe 추정 |
| 1 | `/render_html` | scanner-noise | probe 추정 |
| 1 | `/debug` | scanner-noise | probe 추정 |
| 1 | `/greet` | scanner-noise | probe 추정 |
| 1 | `/touch_file` | scanner-noise | probe 추정 |
| 1 | `/wp-admin` | scanner-noise | WordPress exploit probe |
| 1 | `/s/_/ytembeds/_/ss/...` | scanner-noise | YouTube embed SSR noise (2가지 URL) |
| 1 | `/assets/images/07-blog/event-thumb-2.png` | stale-asset | `Googlebot-Image/1.0`, referer=null |
| 1 | `/resources/discover/white-paper/2-shell-native-command-control` | stale-link | referer=null, iPhone Safari |

### 307 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 3 | `/api/og/ja` | redirect | missing-redirect, Googlebot |
| 3 | `/features/demo` | redirect | legacy demo 경로 |
| 3 | `/features/documentation` | redirect | legacy 문서 경로 |
| 2 | `/whitepapers/15/cyberark.com` | redirect | 이상한 경로 패턴 |
| 2 | `/ja` | redirect | locale-prefixed, 외부 redirect |
| 2 | `/features/documentation/aip-introduction-download` | redirect | legacy 문서 경로 |
| 2 | `/ja/solutions/acp` | redirect | locale-prefixed, 외부 redirect |
| 1 | `/company/news` | redirect | legacy 경로 |
| 1 | `/features/demo/webinars/10/querypie-databases-nosql-ledger-ja` | redirect | legacy demo 경로 |
| 1 | `/ja/features/demo/use-cases/18/baggage-operations-ai-agent` | redirect | locale-prefixed legacy |

### 308 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 2 | `/demo/use-cases` | redirect | trailing-slash canonicalization |

## 5xx / error 로그

이 window 내 `--level error` 로그가 전혀 없었고, `direct 500`/`502`/`503`/`504` 모두 `0`건입니다.

## 운영적 해석

1. `5xx`는 runtime serverless error 기준으로 이 window에 완전히 없습니다. `--level error` 쿼리 결과 자체가 `0`건이며, direct status query도 `0`건입니다.

2. `404`는 당일 창 기준 `37` unique row(`21` distinct path)로 낮습니다.
   - `/ip`, `/.well-known/traffic-advice`, `/wp-login.php`, `/wp-admin`, `/xmlrpc.php`, `/customer/address_file/upload`, `/actuator/env`, `/api/env`, `/appsettings.json`, `/secrets.json`, `/api/config`, `/api/og`, `/tmp/http4kexample`, `/render_html`, `/debug`, `/greet`, `/touch_file`, `/FileZilla.xml`, YouTube embed SSR path 등은 scanner noise로 분류합니다.
   - `/querypie/license/community/apply`는 과거 QueryPie community 라이선스 경로로 보이며, `2`건 반복입니다.
   - `/posts/event/4`는 이전 날 503으로 기록되었으나 이번에는 404로 나타났습니다. 이는 static layer 캐시 만료 후 runtime 404로 전환되었을 가능성이 있습니다.
   - `/assets/images/07-blog/event-thumb-2.png`는 `Googlebot-Image`가 직접 요청한 낡은 에셋으로 보입니다. 현재 콘텐츠나 사이트맵에서 여전히 참조하는지 별도 확인할 가치가 있습니다.
   - `/resources/discover/white-paper/2-shell-native-command-control`는 과거 콘텐츠 경로로 보이며, referer=null로 외부 직접 접근 가능성이 있습니다.

3. `307`은 기존 redirect 정책이 처리 중인 legacy 경로와 locale-prefixed 경로가 대부분입니다. raw line이 `1000`으로 capped되었고 unique row는 `50`개로 plateau되었으므로, 이 수치는 exact volume이 아닌 sampled top-set으로 해석해야 합니다.

4. `308`은 `/demo/use-cases` trailing-slash canonicalization `2`건이며 정상 동작입니다.

## 권장 다음 조치

1. runtime serverless error는 없으므로 현재 수준의 서버 안정성은 clean으로 유지합니다.
2. scanner/probe path는 redirect-review work에서 계속 제외합니다.
3. `/assets/images/07-blog/event-thumb-2.png`가 현재 콘텐츠나 사이트맵에서 더 이상 참조되지 않는다면 별도 정리를 고려할 수 있습니다.
4. `/posts/event/4`의 404 전환 추이가 지속되면 legacy 이벤트 경로 처리 정책을 점검합니다.
5. 2026-05-22 24:00 KST 이후 완료된 당일 전체 데이터가 필요하다면, 이 cron은 접근 가능한 24h window 안에서만 동작하므로 별도의 지속 수집 파이프라인이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
