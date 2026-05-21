# Vercel Runtime Log - May 21

날짜: 2026-05-21
감사 수행 시각: 2026-05-21 15:01 KST
저장소 위키: `querypie/corp-web-japan`
Vercel 프로젝트: `corp-web-japan`
환경: `production`
이번 감사에 사용한 제품 저장소 `origin/main` 스냅샷: `78e44b5` (`fix: offset publication detail sidebar (#579)`)

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-21 00:00:00`부터 `2026-05-21 23:59:59`까지
- 실제 데이터 범위: `2026-05-21 00:00:00` KST ~ `2026-05-21 15:01` KST (감사 시각까지의 부분 데이터)
- 확인 초점: `307`/`308`, `404`, `500`/`502`/`503`/`504`, `--level error`

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 `5xx`가 아닌 행이 섞일 수 있으므로 `5xx` 집계는 status field를 기준으로 별도 필터링했습니다.
- `307` status-specific query에서 raw JSON line은 `1000`개까지 출력되었으나, dedupe 후 `50` unique log ID로 plateau되었습니다. 이는 ceiling이 아닌 sampled top-set입니다.
- Manual live recheck는 로그 수집 후 별도에 실행했으므로, 로그 기반 count에는 포함되지 않습니다.

## 요약

1. `5xx`는 `503` `1`건만 확인되었습니다. 해당 행은 `source: static`이고 메시지가 비어 있어 runtime serverless error가 아닌 static layer 응답으로 보입니다. direct `500`/`502`/`504` 및 `--level error` client-side `5xx` 필터 모두 `0`건입니다.

2. `307`은 legacy 경로 및 canonicalization redirect 패턴이 sampled top-set(`50` unique rows)에 보입니다.

3. `404`는 당일 창 기준 `19` unique row(중복 제거 후 `15` distinct path)로 상대적으로 낮습니다. 대부분은 scanner/bot noise이며, `Googlebot-Image`가 요청한 낡은 에셋 `1`건이 포함되어 있습니다.

4. `308`은 `/demo/use-cases`에서 `1`건 확인되었습니다.

## 상태 코드별 요약

| 상태 | 확인된 샘플 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 50 | legacy `/features/demo/*`, `/features/documentation/*`, locale-prefixed 경로 redirect 샘플 |
| 308 | 1 | `/demo/use-cases` trailing-slash redirect |
| 404 | 19 | scanner/probe + stale 에셋 샘플; exact total이 아님 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 1 | `source: static`, `/posts/event/4` — static layer 503 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | 5xx 없음 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 3 | `/ip` | scanner-noise | 일반적 probe |
| 2 | `/wp-login.php` | scanner-noise | WordPress exploit probe |
| 2 | `/customer/address_file/upload` | scanner-noise | exploit probe 추정 |
| 1 | `/api/og` | scanner-noise | Googlebot probe |
| 1 | `/tmp/http4kexample` | scanner-noise | Googlebot probe |
| 1 | `/render_html` | scanner-noise | Googlebot probe |
| 1 | `/debug` | scanner-noise | Googlebot probe |
| 1 | `/greet` | scanner-noise | Googlebot probe |
| 1 | `/touch_file` | scanner-noise | Googlebot probe |
| 1 | `/assets/images/07-blog/event-thumb-2.png` | stale-asset | `Googlebot-Image/1.0`, referer=null |
| 1 | `/.well-known/traffic-advice` | scanner-noise | Chrome Privacy Preserving Prefetch Proxy |
| 1 | `/wp-admin` | scanner-noise | WordPress exploit probe |
| 1 | `/resources/discover/white-paper/2-shell-native-command-control` | stale-link | referer=null, iPhone Safari |
| 1 | `/s/_/ytembeds/_/ss/...` | scanner-noise | YouTube embed SSR noise (2가지 URL) |

### 307 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 8 | `/features/demo/acp-features/21/apply-data-access-policies` | redirect | legacy demo path |
| 4 | `/company/news` | redirect | legacy 경로 |
| 3 | `/ja/cookie-preference` | redirect | locale-prefixed |
| 3 | `/ja/company/contact-us` | redirect | locale-prefixed |
| 2 | `/api/og/ja` | redirect | missing-redirect, Googlebot |
| 2 | `/features/documentation/aip-introduction-download` | redirect | legacy 경로 |
| 2 | `/company/about-us` | redirect | legacy 경로 |
| 2 | `/ja/platform/ai/aip/fde-services` | redirect | locale-prefixed |
| 2 | `/ja/platform/ai/aip/usage-based-llm` | redirect | locale-prefixed |
| 2 | `/ja/company/news` | redirect | locale-prefixed |

### 308 샘플

| 반복 | 경로 | 분류 | 비고 |
|---:|---|---|---|
| 1 | `/demo/use-cases` | redirect | trailing-slash canonicalization |

## 5xx / error 로그

| 시각(KST) | 상태 | 경로 | 메시지 요약 | deploymentId |
|---|---:|---|---|---|
| 2026-05-21 01:48 | 503 | `/posts/event/4` | (empty) | `dpl_6ZZ82VecsGoNFoRyeMPSeFvhQFaT` |

- `source: static`이므로 runtime serverless error가 아닌 static layer 응답으로 해석합니다.

## 운영적 해석

1. `5xx`는 runtime serverless error 기준으로 이 window에 없습니다. `503` `1`건은 `source: static`이며 메시지가 비어 있어 static layer 문제로 보입니다. `--level error` client-side 필터도 `0`건입니다.

2. `404`는 당일 창 기준 `19` unique row(15 distinct path)로 낮습니다.
   - `/ip`, `/wp-login.php`, `/wp-admin`, `/.well-known/traffic-advice`, `/customer/address_file/upload`, `/api/og`, `/tmp/http4kexample`, `/render_html`, `/debug`, `/greet`, `/touch_file`, YouTube embed SS path 등은 scanner noise로 분류합니다.
   - `/assets/images/07-blog/event-thumb-2.png`는 `Googlebot-Image`가 직접 요청한 낡은 에셋으로 보입니다. 현재 콘텐츠나 사이트맵에서 여전히 참조하는지 별도 확인할 가치가 있습니다.
   - `/resources/discover/white-paper/2-shell-native-command-control`는 과거 콘텐츠 경로로 보이며, referer=null로 외부 직접 접근 가능성이 있습니다.

3. `307`은 기존 redirect 정책이 처리 중인 legacy 경로와 locale-prefixed 경로가 대부분입니다. same-origin redirect와 외부 redirect가 혼재되어 있습니다.

4. `308`은 `/demo/use-cases` trailing-slash canonicalization `1`건이며 정상 동작입니다.

## 권장 다음 조치

1. runtime serverless error는 없으므로 현재 수준의 서버 안정성은 clean으로 유지합니다.
2. `source: static`인 `503`이 반복되거나 증가하면 static asset/caching layer를 점검합니다.
3. scanner/probe path는 redirect-review work에서 계속 제외합니다.
4. `/assets/images/07-blog/event-thumb-2.png`가 현재 콘텐츠나 사이트맵에서 더 이상 참조되지 않는다면 별도 정리를 고려할 수 있습니다.
5. 2026-05-21 24:00 KST 이후 완료된 당일 전체 데이터가 필요하다면, 이 cron은 접근 가능한 24h window 안에서만 동작하므로 별도의 지속 수집 파이프라인이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
