# CTA Inventory

Last updated from latest `origin/main` of `querypie/corp-web-japan`.
Source-of-truth commit: `5a3fc2e` (`fix: add SEO baseline metadata routes (#68)`).
Open PR content was not used as source-of-truth.

## Inventory scope

This page inventories user-facing CTA buttons and CTA-like primary links on the public Japan site, and distinguishes:
- Current link: the link currently implemented on latest `origin/main`
- Target link: the expected link or the link that should be updated to match the agreed CTA rule

Conventions:
- Internal site routes use `https://querypie.ai` as the representative production base URL.
- External contact / demo / documentation targets use their live destination URLs.
- `Events` is currently hidden on latest `main` unless `?unblock` is present, but its CTA-like links are listed for completeness.
- Resource index pages such as `Blog`, `Whitepapers`, and `Events` mostly use clickable cards rather than explicit button labels. Those are noted separately.
- When `Current link` and `Target link` are identical, no CTA link change is currently required for that item.

## Shared CTAs

Shared across public pages via header, footer, and floating CTA.

| CTA name | Korean translation | Current link | Target link |
| --- | --- | --- | --- |
| お問い合わせ | 문의하기 | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) |
| 導入相談・デモ依頼 | 도입 상담 및 데모 요청 | ~~[#contact](#contact)~~ Change to '/contact' | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) |
| AIプラットフォーム｜AIP | AI 플랫폼｜AIP | [/ja/solutions/aip](https://www.querypie.com/ja/solutions/aip) | [/ja/solutions/aip](https://www.querypie.com/ja/solutions/aip) |
| アクセス制御プラットフォーム｜ACP | 접근 제어 플랫폼｜ACP | [/ja/solutions/acp](https://www.querypie.com/ja/solutions/acp) | [/ja/solutions/acp](https://www.querypie.com/ja/solutions/acp) |
| AI専門家伴走支援｜FDE | AI 전문가 밀착 지원｜FDE | [/ja/solutions/aip/fde-services](https://www.querypie.com/ja/solutions/aip/fde-services) | [/ja/solutions/aip/fde-services](https://www.querypie.com/ja/solutions/aip/fde-services) |
| 社内業務効率化｜AI Crew | 사내 업무 효율화｜AI Crew | [/solutions/ai-crew](/solutions/ai-crew) | [/solutions/ai-crew](https://querypie.ai/solutions/ai-crew) |
| 自社サービスAI化｜AI Dashi | 자사 서비스 AI화｜AI Dashi | [/solutions/ai-dashi](/solutions/ai-dashi) | [/solutions/ai-dashi](https://querypie.ai/solutions/ai-dashi) |
| ユースケース | 유스케이스 | [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) | [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) |
| AIP機能 | AIP 기능 | [/ja/features/demo?category=aip-features](https://www.querypie.com/ja/features/demo?category=aip-features) | [/ja/features/demo?category=aip-features](https://www.querypie.com/ja/features/demo?category=aip-features) |
| ACP機能 / ACP 機能 | ACP 기능 | [/ja/features/demo?category=acp-features](https://www.querypie.com/ja/features/demo?category=acp-features) | [/ja/features/demo?category=acp-features](https://www.querypie.com/ja/features/demo?category=acp-features) |
| 紹介資料 | 소개 자료 | [/features/ja/documentation?category=introduction-deck](https://www.querypie.com/features/ja/documentation?category=introduction-deck) | [/features/ja/documentation?category=introduction-deck](https://www.querypie.com/features/ja/documentation?category=introduction-deck) |
| 用語集 | 용어집 | [/ja/features/documentation?category=glossary](https://www.querypie.com/ja/features/documentation?category=glossary) | [/ja/features/documentation?category=glossary](https://www.querypie.com/ja/features/documentation?category=glossary) |
| マニュアル | 매뉴얼 | [/ja/features/documentation?category=manual](https://www.querypie.com/ja/features/documentation?category=manual) | [/ja/features/documentation?category=manual](https://www.querypie.com/ja/features/documentation?category=manual) |
| ホワイトペーパー | 화이트페이퍼 | [/whitepapers](/whitepapers) | [/whitepapers](https://querypie.ai/whitepapers) |
| ブログ | 블로그 | [/blog](/blog) | [/blog](https://querypie.ai/blog) |
| 私たちについて / 会社概要 | 회사 소개 | [/ja/company/about-us](https://www.querypie.com/ja/company/about-us) | [/ja/company/about-us](https://www.querypie.com/ja/company/about-us) |
| 認証情報 / 認定・認証 | 인증 정보 / 인증 및 자격 | [/ja/company/certifications](https://www.querypie.com/ja/company/certifications) | [/ja/company/certifications](https://www.querypie.com/ja/company/certifications) |
| ニュース | 뉴스 | [/ja/company/news](https://www.querypie.com/ja/company/news) | [/ja/company/news](https://www.querypie.com/ja/company/news) |
| Cookie設定 | 쿠키 설정 | [/ja/cookie-preference](https://www.querypie.com/ja/cookie-preference) | [/ja/cookie-preference](https://www.querypie.com/ja/cookie-preference) |
| 利用規約 | 이용약관 | [/ja/terms-of-service](https://www.querypie.com/ja/terms-of-service) | [/ja/terms-of-service](https://www.querypie.com/ja/terms-of-service) |
| プライバシーポリシー | 개인정보 처리방침 | [/ja/privacy-policy](https://www.querypie.com/ja/privacy-policy) | [/ja/privacy-policy](https://www.querypie.com/ja/privacy-policy) |
| EULA | EULA | [/ja/eula](https://www.querypie.com/ja/eula) | [/ja/eula](https://www.querypie.com/ja/eula) |

## Home ([`/`](https://querypie.ai/))

| CTA name | Korean translation | Current link | Target link | Chikako's comments |
| --- | --- | --- | --- | --- |
| 導入相談・デモ依頼 | 도입 상담 및 데모 요청 | ~~[#contact](#contact)~~ /contact-us | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) |  Floating CTA Target link is OK. |
| お問い合わせ | 문의하기 | ~~[#contact](#contact)~~ /contact-us | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Target link is OK. |
| 資料をダウンロード | 자료 다운로드 | [#download](#download) | ~~[/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan)~~ | [https://www.querypie.com/ja/features/documentation/aip-introduction-download](https://www.querypie.com/ja/features/documentation/aip-introduction-download) *Changed Target Link and Form selected Inquiry Type “資料ダウンロード” |
| 社内業務効率化の進め方を見る | 사내 업무 효율화 진행 방식을 보기 | [/solutions/ai-crew](/solutions/ai-crew) | [/solutions/ai-crew](https://querypie.ai/solutions/ai-crew) | OK |
| 自社サービスAI化の進め方を見る | 자사 서비스 AI화 진행 방식을 보기 | [/solutions/ai-dashi](/solutions/ai-dashi) | [/solutions/ai-dashi](https://querypie.ai/solutions/ai-dashi) | OK |
| 無料でダウンロードする | 무료로 다운로드하기 | ~~[#contact](#contact)~~ | [/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan) | Where is this CTA? |
| 無料ダウンロード | 무료 다운로드 | [/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan) | [/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan) | OK |
| 無料ダウンロード | 무료 다운로드 | [/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution) | [/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution) | OK |
| デモを依頼 | 데모 요청하기 | ~~[#contact](#contact)~~ /contact-us | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | *Selected Inquiry Type “デモを依頼” |
| 導入について相談する | 도입에 대해 상담하기 | ~~[#contact](#contact)~~ /contact-us | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | *Selected Inquiry Type “AI導入・活用について相談” |

Notes:
- The generic top-page download CTAs were previously discussed to converge on whitepaper `24`.
- The second whitepaper card CTA remains the page-specific whitepaper `30` download.


## AI Crew ([`/solutions/ai-crew`](https://querypie.ai/solutions/ai-crew))

| CTA name | Korean translation | Current link | Target link | Chikako's comments |
| --- | --- | --- | --- | --- |
| 導入相談・デモ依頼 | 도입 상담 및 데모 요청 | ~~[#contact](#contact)~~ /contact-us | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Floating CTA Target link is OK. |
| 業務に合うAI活用を相談する | 업무에 맞는 AI 활용을 상담하기 | ~~[#contact](#contact)~~ /contact-us | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Target link is OK. However, we would like the Inquiry Type to be already selected. |
| 活用事例を見る | 활용 사례 보기 | [#roles](#roles) ~~or [/ja/features/demo?category=use-cases](https://www.querypie.ai/ja/features/demo?category=use-cases)~~ | [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) | Target link is OK |
| ホワイトペーパーを読む | 화이트페이퍼 읽기 | [/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan) | [/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan)  | OK |
| 詳しく見る - SEO分析 | 자세히 보기 - SEO 분석 | [/ja/features/demo/use-cases/29/seo-analyst](https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst) | [/ja/features/demo/use-cases/29/seo-analyst](https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst) | OK |
| 詳しく見る - 見積分析 | 자세히 보기 - 견적 분석 | [/ja/features/demo/use-cases/28/quotation-analyze-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent) | [/ja/features/demo/use-cases/28/quotation-analyze-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent) | OK |
| 詳しく見る - 見積書作成 | 자세히 보기 - 견적서 작성 | [/ja/features/demo/use-cases/27/quotation-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent) | [/ja/features/demo/use-cases/27/quotation-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent) | OK |
| 詳しく見る - 開発インサイト | 자세히 보기 - 개발 인사이트 | [/ja/features/demo/use-cases/16/dev-insight-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent) | [/ja/features/demo/use-cases/16/dev-insight-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent) | OK |
| 詳しく見る - データ分析 | 자세히 보기 - 데이터 분석 | [/ja/features/demo/use-cases/7/data-analytics-agent](https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent) | [/ja/features/demo/use-cases/7/data-analytics-agent](https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent) | OK |
| すべての活用事例を見る | 모든 활용 사례 보기 | [/ja/features/demo?category=use-cases](https://www.querypie.ai/ja/features/demo?category=use-cases) | [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) | OK |
| 進め方を相談する | 진행 방식을 상담하기 | ~~[#contact](#contact)~~ /contact-us | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | *Selected Inquiry Type “AI導入・活用について相談” |
| ~~ユースケース~~活用事例を見る | 유스케이스 보기 | [#roles](#roles) | [/solutions/ai-crew#roles](https://querypie.ai/solutions/ai-crew#roles) | OK | 
| すべてのデモを見る | 모든 데모 보기 | ~~[/ja/features/demo?category=use-cases](https://www.querypie.ai/ja/features/demo?category=use-cases)~~ /demo/use-cases | [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) | Target link is OK |
| 自社サービスAI化の進め方を見る | 자사 서비스 AI화 진행 방식을 보기 | [/solutions/ai-dashi](/solutions/ai-dashi) | [/solutions/ai-dashi](https://querypie.ai/solutions/ai-dashi) | OK | 

Notes:
- `活用事例を見る` and `すべての活用事例を見る` should point to the real demo/use-cases destination rather than an in-page anchor.
- `進め方を相談する` and other consultation CTAs should resolve to `contact-us`.

## AI Dashi ([`/solutions/ai-dashi`](https://querypie.ai/solutions/ai-dashi))

| CTA name | Korean translation | Current link | Target link | Chikako's comments |
| --- | --- | --- | --- | --- |
| 導入相談・デモ依頼 | 도입 상담 및 데모 요청 | ~~[#ai-dashi-cta](#ai-dashi-cta)~~ /contact-us | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Floating CTA Target link is OK. |
| 無料で導入相談・お見積り | 무료 도입 상담 및 견적 요청 | ~~[#ai-dashi-cta](#ai-dashi-cta)~~ /contact-us | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Target link is OK. |
| 資料をダウンロード | 자료 다운로드 | [/whitepapers](/whitepapers) | [/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution) | OK |
| 無料ダウンロード | 무료 다운로드 | [/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution) | [/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution) | OK |
| お問い合わせ | 문의하기 | ~~[/#contact](/#contact)~~ /contact-us | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Target link is OK. |
| 無料で導入相談・お見積もりをする | 무료로 도입 상담 및 견적 요청하기 | ~~[/#contact](/#contact)~~ /contact-us | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Target link is OK. |

Notes:
- The page-specific download CTA is best aligned to the AI Dashi whitepaper `30`, not the generic `/whitepapers` index.
- The FAQ CTA and final CTA should both resolve to `contact-us`.

## Use Cases ([`/demo/use-cases`](https://querypie.ai/demo/use-cases))

| CTA name | Korean translation | Current link | Target link |
| --- | --- | --- | --- |
| 詳しく見る - SEO分析 | 자세히 보기 - SEO 분석 | [/ja/features/demo/use-cases/29/seo-analyst](https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst) | [/ja/features/demo/use-cases/29/seo-analyst](https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst) |
| 詳しく見る - 見積分析 | 자세히 보기 - 견적 분석 | [/ja/features/demo/use-cases/28/quotation-analyze-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent) | [/ja/features/demo/use-cases/28/quotation-analyze-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent) |
| 詳しく見る - 見積書作成 | 자세히 보기 - 견적서 작성 | [/ja/features/demo/use-cases/27/quotation-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent) | [/ja/features/demo/use-cases/27/quotation-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent) |
| 詳しく見る - 開発インサイト | 자세히 보기 - 개발 인사이트 | [/ja/features/demo/use-cases/16/dev-insight-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent) | [/ja/features/demo/use-cases/16/dev-insight-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent) |
| 詳しく見る - データ分析 | 자세히 보기 - 데이터 분석 | [/ja/features/demo/use-cases/7/data-analytics-agent](https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent) | [/ja/features/demo/use-cases/7/data-analytics-agent](https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent) |
| すべての活用事例を見る | 모든 활용 사례 보기 | [/ja/features/demo?category=use-cases](https://www.querypie.ai/ja/features/demo?category=use-cases) | [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) |
| 業務に合うAI活用を相談する | 업무에 맞는 AI 활용을 상담하기 | ~~[#contact](#contact)~~ *Change to "/conctact-us" *Selected Inquiry Type “AI導入・活用について相談” | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) |

## Blog ([`/blog`](https://querypie.ai/blog))

No dedicated CTA buttons on the page body.

CTA-like navigation / links:

| CTA name | Korean translation | Current link | Target link |
| --- | --- | --- | --- |
| 全て | 전체 | [/ja/features/documentation?category=all](https://www.querypie.com/ja/features/documentation?category=all) | [/ja/features/documentation?category=all](https://www.querypie.com/ja/features/documentation?category=all) |
| 紹介資料 | 소개 자료 | [/features/ja/documentation?category=introduction-deck](https://www.querypie.com/features/ja/documentation?category=introduction-deck) | [/features/ja/documentation?category=introduction-deck](https://www.querypie.com/features/ja/documentation?category=introduction-deck) |
| 用語集 | 용어집 | [/ja/features/documentation?category=glossary](https://www.querypie.com/ja/features/documentation?category=glossary) | [/ja/features/documentation?category=glossary](https://www.querypie.com/ja/features/documentation?category=glossary) |
| マニュアル | 매뉴얼 | [/ja/features/documentation?category=manual](https://www.querypie.com/ja/features/documentation?category=manual) | [/ja/features/documentation?category=manual](https://www.querypie.com/ja/features/documentation?category=manual) |
| ホワイトペーパー | 화이트페이퍼 | [/whitepapers](/whitepapers) | [/whitepapers](https://querypie.ai/whitepapers) |
| ブログ | 블로그 | [/blog](/blog) | [/blog](https://querypie.ai/blog) |
| Blog card items | 블로그 카드 항목 | Each card uses its item URL from `src/content/resources/blog.ts` | Each card should keep its item URL from `src/content/resources/blog.ts` |

## Whitepapers ([`/whitepapers`](https://querypie.ai/whitepapers))

No dedicated CTA buttons on the page body.

CTA-like navigation / links:

| CTA name | Korean translation | Current link | Target link |
| --- | --- | --- | --- |
| 全て | 전체 | [/ja/features/documentation?category=all](https://www.querypie.com/ja/features/documentation?category=all) | [/ja/features/documentation?category=all](https://www.querypie.com/ja/features/documentation?category=all) |
| 紹介資料 | 소개 자료 | [/features/ja/documentation?category=introduction-deck](https://www.querypie.com/features/ja/documentation?category=introduction-deck) | [/features/ja/documentation?category=introduction-deck](https://www.querypie.com/features/ja/documentation?category=introduction-deck) |
| 用語集 | 용어집 | [/ja/features/documentation?category=glossary](https://www.querypie.com/ja/features/documentation?category=glossary) | [/ja/features/documentation?category=glossary](https://www.querypie.com/ja/features/documentation?category=glossary) |
| マニュアル | 매뉴얼 | [/ja/features/documentation?category=manual](https://www.querypie.com/ja/features/documentation?category=manual) | [/ja/features/documentation?category=manual](https://www.querypie.com/ja/features/documentation?category=manual) |
| ホワイトペーパー | 화이트페이퍼 | [/whitepapers](/whitepapers) | [/whitepapers](https://querypie.ai/whitepapers) |
| ブログ | 블로그 | [/blog](/blog) | [/blog](https://querypie.ai/blog) |
| Whitepaper card items | 화이트페이퍼 카드 항목 | Each card uses its item URL from `src/content/whitepapers.ts` | Each card should keep its item URL from `src/content/whitepapers.ts` |

## Events ([`/events`](https://querypie.ai/events))

Latest `main` currently returns `notFound()` unless the `unblock` query parameter is present.

When exposed, the page has no dedicated CTA buttons on the page body.

CTA-like navigation / links:

| CTA name | Korean translation | Current link | Target link |
| --- | --- | --- | --- |
| 全て | 전체 | [/ja/features/documentation?category=all](https://www.querypie.com/ja/features/documentation?category=all) | [/ja/features/documentation?category=all](https://www.querypie.com/ja/features/documentation?category=all) |
| 紹介資料 | 소개 자료 | [/features/ja/documentation?category=introduction-deck](https://www.querypie.com/features/ja/documentation?category=introduction-deck) | [/features/ja/documentation?category=introduction-deck](https://www.querypie.com/features/ja/documentation?category=introduction-deck) |
| 用語集 | 용어집 | [/ja/features/documentation?category=glossary](https://www.querypie.com/ja/features/documentation?category=glossary) | [/ja/features/documentation?category=glossary](https://www.querypie.com/ja/features/documentation?category=glossary) |
| マニュアル | 매뉴얼 | [/ja/features/documentation?category=manual](https://www.querypie.com/ja/features/documentation?category=manual) | [/ja/features/documentation?category=manual](https://www.querypie.com/ja/features/documentation?category=manual) |
| ホワイトペーパー | 화이트페이퍼 | [/whitepapers](/whitepapers) | [/whitepapers](https://querypie.ai/whitepapers) |
| ブログ | 블로그 | [/blog](/blog) | [/blog](https://querypie.ai/blog) |
| Event card items | 이벤트 카드 항목 | Each card uses its item URL from `src/content/resources/events.ts` | Each card should keep its item URL from `src/content/resources/events.ts` |

## Event post detail ([`/posts/[category]/[slug]`](https://querypie.ai/posts/%5Bcategory%5D/%5Bslug%5D))

Currently used for local event posts on latest `main`.

| CTA name | Korean translation | Current link | Target link |
| --- | --- | --- | --- |
| 今すぐお問い合わせ | 지금 바로 문의하기 | ~~[/#contact](/#contact)~~ *Change to "/contact-us" | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) |
| Related content cards | 관련 콘텐츠 카드 | Each card uses its parsed `relatedItems[].href` value | Each card should keep its parsed `relatedItems[].href` value |

## Source files checked

- `src/app/page.tsx`
- `src/app/solutions/ai-crew/page.tsx`
- `src/app/solutions/ai-dashi/page.tsx`
- `src/app/demo/use-cases/page.tsx`
- `src/app/blog/page.tsx`
- `src/app/whitepapers/page.tsx`
- `src/app/events/page.tsx`
- `src/app/posts/[category]/[slug]/page.tsx`
- `src/content/top-page.ts`
- `src/content/home.ts`
- `src/content/whitepapers.ts`
- `src/content/resources/blog.ts`
- `src/content/resources/events.ts`
- `src/components/layout/site-header.tsx`
- `src/components/layout/site-footer.tsx`
- `src/components/layout/floating-conversion-cta.tsx`
- `src/components/sections/top-page-sections.tsx`
- `src/components/sections/home-page-sections.tsx`
- `src/components/sections/use-case-showcase.tsx`
- `src/components/sections/ai-dashi-faq.tsx`
- `src/components/sections/resource-page.tsx`
- `src/components/sections/resource-post-page.tsx`
