# Vercel Runtime Log - May 26

날짜: 2026-05-26
감사 수행 시각: 2026-05-26 09:19 KST
저장소 위키: `querypie/corp-web-japan`
Vercel 프로젝트: `corp-web-japan`
환경: `production`
실제 로그 확인 범위: 2026-05-26 00:00:00 KST ~ 2026-05-26 09:19 KST

## 범위

- 확인한 프로젝트: `corp-web-japan`
- 환경: `production`
- 요청한 KST 기준 로그 창: `2026-05-26 00:00:00`부터 당일 감사 시각까지
- 실제 데이터 범위: 당일 진행 중인 로그이며 감사 시각(`09:19 KST`)까지의 부분 데이터입니다.
- 확인 초점: 307/308, 404, 500/502/503/504, `--level error`

## 데이터 무결성 참고

- Vercel Runtime Logs는 현재 환경에서 최근 24시간만 안정적으로 접근 가능합니다.
- 이 리포트는 Runtime Log 기반 운영 스냅샷이며 전체 트래픽 집계가 아닙니다.
- Vercel CLI/API의 limit, dedupe, pagination 제약 때문에 일부 수치는 샘플 또는 capped evidence로 해석해야 합니다.
- `--level error` 결과에는 5xx가 아닌 행이 섞일 수 있으므로 5xx 집계는 status field를 기준으로 별도 필터링했습니다.
- `404` status-specific query에서 raw JSON line은 `1000`개까지 출력되었으나, dedupe 후 `50` unique log ID로 plateau되었습니다. 이는 ceiling이 아닌 sampled top-set입니다.
- Manual live recheck는 로그 수집 후 별도에 실행했으므로, 로그 기반 count에는 포함되지 않습니다.

## 요약

1. `2026-05-26` 접근 가능한 Vercel runtime logs 기준으로 production `5xx` entry가 보이지 않았습니다.
   - direct `500`: `0`
   - direct `502`: `0`
   - direct `503`: `0`
   - direct `504`: `0`
   - `--level error` client-side `5xx` filter: `0`

2. `307`은 legacy 경로 및 canonicalization redirect 패턴이 sampled top-set(`20` unique rows)에 보입니다. `308`은 확인되지 않았습니다.

3. `404`는 전원 scanner/probe noise로 구성된 sampled top-set(`50` unique rows)입니다. 콘텐츠/애플리케이션 관련 반복 404는 없습니다.

4. 구체적인 5xx runtime error 신호가 없으므로, 현재까지 server-error 불안정성은 없는 것으로 판단됩니다.

## 상태 코드별 요약

| 상태 | 확인된 샘플 행 수 | 주요 해석 |
|---|---:|---|
| 307 | 20 | legacy `/features/documentation/*`, `/features/demo/*`, locale-prefixed 경로 redirect 샘플 |
| 308 | 0 | 없음 |
| 404 | 50 | scanner/probe noise 샘플; exact total이 아님 |
| 500 | 0 | 5xx 없음 |
| 502 | 0 | 5xx 없음 |
| 503 | 0 | 5xx 없음 |
| 504 | 0 | 5xx 없음 |
| `--level error` 중 5xx | 0 | 5xx 없음 |

## 주요 404 / 리다이렉트 패턴

### 404 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---|---:|---|---|
| 2 | `/api/keys` | scanner-noise | API/secret probe |
| 2 | `/api/env` | scanner-noise | config/secret probe |
| 2 | `/api/config` | scanner-noise | config probe |
| 2 | `/app/.env` | scanner-noise | secret probe |
| 2 | `/server/.env` | scanner-noise | secret probe |
| 2 | `/s3-config.json` | scanner-noise | config probe |
| 2 | `/aws.json` | scanner-noise | config probe |
| 2 | `/aws-credentials.json` | scanner-noise | credential probe |
| 2 | `/.aws/config` | scanner-noise | credential probe |
| 2 | `/.aws/credentials` | scanner-noise | credential probe |
| 2 | `/.firebaserc` | scanner-noise | config probe |
| 2 | `/firebaseConfig.js` | scanner-noise | config probe |
| 2 | `/firebase-config.js` | scanner-noise | config probe |
| 2 | `/firebase.json` | scanner-noise | config probe |
| 2 | `/gcp-credentials.json` | scanner-noise | credential probe |
| 2 | `/google-credentials.json` | scanner-noise | credential probe |
| 2 | `/credentials.json` | scanner-noise | credential probe |
| 2 | `/serviceAccountKey.json` | scanner-noise | credential probe |
| 2 | `/service-account.json` | scanner-noise | credential probe |
| 2 | `/serviceAccount.json` | scanner-noise | credential probe |
| 2 | `/manifest.json` | scanner-noise | config probe |
| 2 | `/app.yaml` | scanner-noise | config probe |
| 2 | `/app.json` | scanner-noise | config probe |
| 2 | `/local_settings.py` | scanner-noise | config probe |
| 2 | `/settings.py` | scanner-noise | config probe |

### 307 상위 샘플

| 반복 | 경로 | 분류 | 비고 |
|---|---:|---|---|
| 2 | `/whitepapers/25/thumbnail.png` | redirect | empty message; edge/static redirect 가능성 |
| 1 | `/ja/solutions/aip` | redirect | `https://www.querypie.com/ja/solutions/aip` 외부 redirect |
| 1 | `/ja/solutions/acp/integrations` | redirect | `https://www.querypie.com/ja/solutions/acp/integrations` 외부 redirect |
| 1 | `/features/documentation/white-paper/11/efficient-audit-log-management` | redirect | `https://querypie.ai/whitepapers/11/...` same-origin redirect |
| 1 | `/features/documentation/blog/29/ai-attack-tool-firewall-breach-data-protection` | redirect | `https://querypie.ai/blog/29/...` same-origin redirect |
| 1 | `/events/1/ai-agent-adoption-webinar` | redirect | empty message |
| 1 | `/company/contact-us` | redirect | `https://www.querypie.com/company/contact-us` 외부 redirect |
| 1 | `/ja/platform/ai/aip/usage-based-llm` | redirect | `https://www.querypie.com/ja/platform/ai/aip/usage-based-llm` 외부 redirect |
| 1 | `/features/documentation/white-paper/2/shell-native-command-control-ssh-proxy-architecture` | redirect | `https://querypie.ai/whitepapers/2/...` same-origin redirect |
| 1 | `/features/demo/use-cases/13/m365-ai-agent` | redirect | `https://querypie.ai/use-cases/13/...` same-origin redirect |
| 1 | `/events/5/ai-dashi-saas-webinar-recording` | redirect | empty message |
| 1 | `/use-cases/2` | redirect | empty message |
| 1 | `/blog/18` | redirect | empty message |
| 1 | `/ja` | redirect | `https://querypie.ai/` same-origin redirect |
| 1 | `/querypie/license/community/apply` | redirect | empty message |
| 1 | `/whitepapers/15/cyberark.com` | redirect | empty message |
| 1 | `/whitepapers/25/ai-transformation-japan/pdf` | redirect | empty message |
| 1 | `/features/documentation` | redirect | `https://www.querypie.com/features/documentation` 외부 redirect |
| 1 | `/features/demo` | redirect | `https://www.querypie.com/features/demo?category=use-cases` 외부 redirect |

## 5xx / error 로그

이 window에서 확인된 production 5xx runtime-log 행이 없습니다.

## 운영적 해석

1. `5xx` 이슈는 runtime log 기준으로 이 window에 없습니다. direct status-code query와 `--level error` client-side 필터 모두 `0`건입니다.

2. `404`는 전원 scanner/bot noise입니다. 모든 샘플 행이 `referer: null`이며 동일한 generic Chrome 120 user agent를 사용하고 있습니다.
   - `/api/keys`, `/api/env`, `/api/config` 등은 API/secret probe로 분류합니다.
   - `/app/.env`, `/server/.env` 등은 secret probe로 분류합니다.
   - `/aws.json`, `/aws-credentials.json`, `/.aws/config`, `/.aws/credentials`, `/s3-config.json` 등은 AWS credential probe로 분류합니다.
   - `/firebaseConfig.js`, `/firebase-config.js`, `/firebase.json`, `/.firebaserc` 등은 Firebase config probe로 분류합니다.
   - `/gcp-credentials.json`, `/google-credentials.json`, `/credentials.json`, `/serviceAccount*.json` 등은 클라우드 credential probe로 분류합니다.
   - `/manifest.json`, `/app.yaml`, `/app.json`, `/local_settings.py`, `/settings.py` 등은 일반 config probe로 분류합니다.
   - 콘텐츠/애플리케이션 관련 반복 404는 sampled top-set에 없습니다.

3. `307`은 legacy `/features/documentation/*`, `/features/demo/*`, locale-prefixed 경로 redirect가 대부분입니다.
   - 일부는 `querypie.ai` same-origin redirect, 일부는 `www.querypie.com` 외부 redirect입니다.
   - `/whitepapers/25/thumbnail.png`, `/events/1/...`, `/events/5/...`, `/use-cases/2`, `/blog/18`, `/querypie/license/community/apply`, `/whitepapers/15/cyberark.com`, `/whitepapers/25/ai-transformation-japan/pdf` 등은 message가 비어 있어 edge/static layer redirect로 보입니다.
   - 이는 기존에 운영 중인 redirect 정책의 정상 동작으로 보입니다.

4. `308`은 이 window에서 확인되지 않았습니다.

## 권장 다음 조치

1. 현재 접근 가능한 runtime logs 기준으로 이 audit window의 `5xx`는 clean으로 유지합니다.
2. scanner/probe path는 redirect-review work에서 제외합니다.
3. 2026-05-26 24:00 KST 이후 완료된 당일 전체 데이터가 필요하다면, 이 cron은 접근 가능한 24h window 안에서만 동작하므로 별도의 지속 수집 파이프라인이 필요합니다.

---

*Hermes Agent가 생성한 보고서입니다.*
