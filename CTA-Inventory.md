# CTA Inventory

Last updated from latest `origin/main` of `querypie/corp-web-japan`.
Source-of-truth commit: `830da75` (`fix: use #contact in resource post CTA (#80)`).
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

Shared across public pages via header, footer, and floating CTA. Please refer to [[CTA-Inventory-Shared-CTAs]].

## Home ([`/`](https://querypie.ai/))

| Section | CTA name | Korean translation | Current link | Target link | Chikako's comments |
| --- | --- | --- | --- | --- | --- |
| Floating CTA | 導入相談・デモ依頼 | 도입 상담 및 데모 요청 | [#contact](#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Floating CTA Target link is OK. |
| Hero | お問い合わせ | 문의하기 | [#contact](#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Target link is OK. |
| Hero | 資料をダウンロード | 자료 다운로드 | [#contact](#contact) | ~~[/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan)~~ | [https://www.querypie.com/ja/features/documentation/aip-introduction-download](https://www.querypie.com/ja/features/documentation/aip-introduction-download) *Changed Target Link and Form selected Inquiry Type “資料ダウンロード” |
| Solution branch | 社内業務効率化の進め方を見る | 사내 업무 효율화 진행 방식을 보기 | [/solutions/ai-crew](/solutions/ai-crew) | [/solutions/ai-crew](https://querypie.ai/solutions/ai-crew) | OK |
| Solution branch | 自社サービスAI化の進め方を見る | 자사 서비스 AI화 진행 방식을 보기 | [/solutions/ai-dashi](/solutions/ai-dashi) | [/solutions/ai-dashi](https://querypie.ai/solutions/ai-dashi) | OK |
| Whitepaper CTA | 無料でダウンロードする | 무료로 다운로드하기 | [https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan) | [/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan) | Where is this CTA? |
| Whitepaper cards | 無料ダウンロード | 무료 다운로드 | [https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan) | [/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan) | OK |
| Whitepaper cards | 無料ダウンロード | 무료 다운로드 | [https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution) | [/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution) | OK |
| Final CTA | デモを依頼 | 데모 요청하기 | [/contact-us?inquiry=demo-request](/contact-us?inquiry=demo-request) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | *Selected Inquiry Type “デモを依頼” |
| Final CTA | 資料をダウンロード | 자료 다운로드 | [https://www.querypie.com/ja/features/documentation/aip-introduction-download](https://www.querypie.com/ja/features/documentation/aip-introduction-download) | [https://www.querypie.com/ja/features/documentation/aip-introduction-download](https://www.querypie.com/ja/features/documentation/aip-introduction-download) | Final CTA secondary action points directly to the AIP introduction download page. |
| Final CTA | 導入について相談する | 도입에 대해 상담하기 | [/contact-us?inquiry=ai-consulting](/contact-us?inquiry=ai-consulting) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | *Selected Inquiry Type “AI導入・活用について相談” |

Notes:
- The generic top-page download CTAs were previously discussed to converge on whitepaper `24`.
- The second whitepaper card CTA remains the page-specific whitepaper `30` download.

## AI Crew ([`/solutions/ai-crew`](https://querypie.ai/solutions/ai-crew))

| Section | CTA name | Korean translation | Current link | Target link | Chikako's comments |
| --- | --- | --- | --- | --- | --- |
| Floating CTA | 導入相談・デモ依頼 | 도입 상담 및 데모 요청 | [#contact](#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Floating CTA Target link is OK. |
| Hero | 業務に合うAI活用を相談する | 업무에 맞는 AI 활용을 상담하기 | [#contact](#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Target link is OK. However, we would like the Inquiry Type to be already selected. |
| Hero | 活用事例を見る | 활용 사례 보기 | [#use-cases](#use-cases) | [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) | Target link is OK |
| Whitepaper CTA | ホワイトペーパーを読む | 화이트페이퍼 읽기 | [https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan) | [/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan) | OK |
| Use cases | 詳しく見る - SEO分析 | 자세히 보기 - SEO 분석 | [https://www.querypie.com/ja/features/demo/use-cases/29/seo-analyst](https://www.querypie.com/ja/features/demo/use-cases/29/seo-analyst) | [/ja/features/demo/use-cases/29/seo-analyst](https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst) | OK |
| Use cases | 詳しく見る - 見積分析 | 자세히 보기 - 견적 분석 | [https://www.querypie.com/ja/features/demo/use-cases/28/quotation-analyze-ai-agent](https://www.querypie.com/ja/features/demo/use-cases/28/quotation-analyze-ai-agent) | [/ja/features/demo/use-cases/28/quotation-analyze-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent) | OK |
| Use cases | 詳しく見る - 見積書作成 | 자세히 보기 - 견적서 작성 | [https://www.querypie.com/ja/features/demo/use-cases/27/quotation-ai-agent](https://www.querypie.com/ja/features/demo/use-cases/27/quotation-ai-agent) | [/ja/features/demo/use-cases/27/quotation-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent) | OK |
| Use cases | 詳しく見る - 開発インサイト | 자세히 보기 - 개발 인사이트 | [https://www.querypie.com/ja/features/demo/use-cases/16/dev-insight-ai-agent](https://www.querypie.com/ja/features/demo/use-cases/16/dev-insight-ai-agent) | [/ja/features/demo/use-cases/16/dev-insight-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent) | OK |
| Use cases | 詳しく見る - データ分析 | 자세히 보기 - 데이터 분석 | [https://www.querypie.com/ja/features/demo/use-cases/7/data-analytics-agent](https://www.querypie.com/ja/features/demo/use-cases/7/data-analytics-agent) | [/ja/features/demo/use-cases/7/data-analytics-agent](https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent) | OK |
| Use cases | すべての活用事例を見る | 모든 활용 사례 보기 | [/demo/use-cases](/demo/use-cases) | [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) | OK |
| Process | 進め方を相談する | 진행 방식을 상담하기 | [#contact](#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | *Selected Inquiry Type “AI導入・活用について相談” |
| Contact | 活用事例を見る | 활용 사례 보기 | [#use-cases](#use-cases) | [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) | Contact box secondary CTA points to the same-page use-cases section. |
| Contact | 自社サービスAI化の進め方を見る | 자사 서비스 AI화 진행 방식을 보기 | [/solutions/ai-dashi](/solutions/ai-dashi) | [/solutions/ai-dashi](https://querypie.ai/solutions/ai-dashi) | OK |
| Floating guide (dormant) | ユースケースを見る | 유스케이스 보기 | [#use-cases](#use-cases) | [/solutions/ai-crew#use-cases](https://querypie.ai/solutions/ai-crew#use-cases) | Dormant `ai-crew-floating-guide` CTA |
| Floating guide (dormant) | すべてのデモを見る | 모든 데모 보기 | [/demo/use-cases](/demo/use-cases) | [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) | Dormant `ai-crew-floating-guide` CTA |
| Floating guide (dormant) | 進め方を相談する | 진행 방식을 상담하기 | [#contact](#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Dormant `ai-crew-floating-guide` CTA |

Notes:
- `活用事例を見る` and `すべての活用事例を見る` should point to the real demo/use-cases destination rather than an in-page anchor when leaving the page.
- `進め方を相談する` and other consultation CTAs remain anchor-based on the AI Crew page in latest `main`.

## AI Dashi ([`/solutions/ai-dashi`](https://querypie.ai/solutions/ai-dashi))

| Section | CTA name | Korean translation | Current link | Target link | Chikako's comments |
| --- | --- | --- | --- | --- | --- |
| Floating CTA | 導入相談・デモ依頼 | 도입 상담 및 데모 요청 | [#contact](#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Floating CTA Target link is OK. |
| Hero | 無料で導入相談・お見積り | 무료 도입 상담 및 견적 요청 | [#contact](#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Target link is OK. |
| Hero | 資料をダウンロード | 자료 다운로드 | [/whitepapers](/whitepapers) | [/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution) | OK |
| Whitepaper card | 無料ダウンロード | 무료 다운로드 | [https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution) | [/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution) | OK |
| FAQ (dormant) | お問い合わせ | 문의하기 | [#contact](#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Target link is OK. Dormant `ai-dashi-faq` CTA. |
| Final CTA | 無料で導入相談・お見積もりをする | 무료로 도입 상담 및 견적 요청하기 | [/contact-us?inquiry=ai-consulting&product=ai-dashi](/contact-us?inquiry=ai-consulting&product=ai-dashi) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Target link is OK. |

Notes:
- The page-specific download CTA is best aligned to the AI Dashi whitepaper `30`, not the generic `/whitepapers` index.
- The FAQ CTA is currently dormant in code, while the final CTA button routes through `contact-us` with query prefill.

## Use Cases endpoint ([`/demo/use-cases`](https://querypie.ai/demo/use-cases))

Latest `main` no longer contains a dedicated local `page.tsx` for this route. The route is now a redirect endpoint.

| Section | CTA name | Korean translation | Current link | Target link |
| --- | --- | --- | --- | --- |
| Redirect endpoint | ユースケース / 活用事例 | 유스케이스 / 활용 사례 | [/demo/use-cases](/demo/use-cases) | [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) |

## Blog ([`/blog`](https://querypie.ai/blog))

No dedicated CTA buttons on the page body.

CTA-like navigation / links:

| Section | CTA name | Korean translation | Current link | Target link |
| --- | --- | --- | --- | --- |
| Resource nav | 全て | 전체 | [/resources](/resources) | [/ja/features/documentation?category=all](https://www.querypie.com/ja/features/documentation?category=all) |
| Resource nav | 紹介資料 | 소개 자료 | [/introduction-deck](/introduction-deck) | [/features/ja/documentation?category=introduction-deck](https://www.querypie.com/features/ja/documentation?category=introduction-deck) |
| Resource nav | 用語集 | 용어집 | [/glossary](/glossary) | [/ja/features/documentation?category=glossary](https://www.querypie.com/ja/features/documentation?category=glossary) |
| Resource nav | マニュアル | 매뉴얼 | [/manuals](/manuals) | [/ja/features/documentation?category=manual](https://www.querypie.com/ja/features/documentation?category=manual) |
| Resource nav | ホワイトペーパー | 화이트페이퍼 | [/whitepapers](/whitepapers) | [/whitepapers](https://querypie.ai/whitepapers) |
| Resource nav | ブログ | 블로그 | [/blog](/blog) | [/blog](https://querypie.ai/blog) |
| Cards | Blog card items | 블로그 카드 항목 | Each card uses its item URL from `src/content/resources/blog.ts` | Each card should keep its item URL from `src/content/resources/blog.ts` |

## Whitepapers ([`/whitepapers`](https://querypie.ai/whitepapers))

No dedicated CTA buttons on the page body.

CTA-like navigation / links:

| Section | CTA name | Korean translation | Current link | Target link |
| --- | --- | --- | --- | --- |
| Resource nav | 全て | 전체 | [/resources](/resources) | [/ja/features/documentation?category=all](https://www.querypie.com/ja/features/documentation?category=all) |
| Resource nav | 紹介資料 | 소개 자료 | [/introduction-deck](/introduction-deck) | [/features/ja/documentation?category=introduction-deck](https://www.querypie.com/features/ja/documentation?category=introduction-deck) |
| Resource nav | 用語集 | 용어집 | [/glossary](/glossary) | [/ja/features/documentation?category=glossary](https://www.querypie.com/ja/features/documentation?category=glossary) |
| Resource nav | マニュアル | 매뉴얼 | [/manuals](/manuals) | [/ja/features/documentation?category=manual](https://www.querypie.com/ja/features/documentation?category=manual) |
| Resource nav | ホワイトペーパー | 화이트페이퍼 | [/whitepapers](/whitepapers) | [/whitepapers](https://querypie.ai/whitepapers) |
| Resource nav | ブログ | 블로그 | [/blog](/blog) | [/blog](https://querypie.ai/blog) |
| Cards | Whitepaper card items | 화이트페이퍼 카드 항목 | Each card uses its item URL from `src/content/whitepapers.ts` | Each card should keep its item URL from `src/content/whitepapers.ts` |

## Events ([`/events`](https://querypie.ai/events))

Latest `main` currently returns `notFound()` unless the `unblock` query parameter is present.

When exposed, the page has no dedicated CTA buttons on the page body.

CTA-like navigation / links:

| Section | CTA name | Korean translation | Current link | Target link |
| --- | --- | --- | --- | --- |
| Resource nav | 全て | 전체 | [/resources](/resources) | [/ja/features/documentation?category=all](https://www.querypie.com/ja/features/documentation?category=all) |
| Resource nav | 紹介資料 | 소개 자료 | [/introduction-deck](/introduction-deck) | [/features/ja/documentation?category=introduction-deck](https://www.querypie.com/features/ja/documentation?category=introduction-deck) |
| Resource nav | 用語集 | 용어집 | [/glossary](/glossary) | [/ja/features/documentation?category=glossary](https://www.querypie.com/ja/features/documentation?category=glossary) |
| Resource nav | マニュアル | 매뉴얼 | [/manuals](/manuals) | [/ja/features/documentation?category=manual](https://www.querypie.com/ja/features/documentation?category=manual) |
| Resource nav | ホワイトペーパー | 화이트페이퍼 | [/whitepapers](/whitepapers) | [/whitepapers](https://querypie.ai/whitepapers) |
| Resource nav | ブログ | 블로그 | [/blog](/blog) | [/blog](https://querypie.ai/blog) |
| Cards | Event card items | 이벤트 카드 항목 | Each card uses its item URL from `src/content/resources/events.ts` | Each card should keep its item URL from `src/content/resources/events.ts` |

## Event post detail ([`/posts/[category]/[slug]`](https://querypie.ai/posts/%5Bcategory%5D/%5Bslug%5D))

Currently used for local event posts on latest `main`.

| Section | CTA name | Korean translation | Current link | Target link |
| --- | --- | --- | --- | --- |
| Sidebar CTA | 今すぐお問い合わせ | 지금 바로 문의하기 | [#contact](#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) |
| Related content | Related content cards | 관련 콘텐츠 카드 | Each card uses its parsed `relatedItems[].href` value | Each card should keep its parsed `relatedItems[].href` value |

## Source files checked

- `src/app/page.tsx`
- `src/app/solutions/ai-crew/page.tsx`
- `src/app/solutions/ai-dashi/page.tsx`
- `src/app/demo/use-cases/route.ts`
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
- `src/components/sections/ai-crew-floating-guide.tsx`
- `src/components/sections/ai-dashi-faq.tsx`
- `src/components/sections/resource-post-page.tsx`
- `src/app/contact-us/route.ts`
- `src/app/resources/route.ts`
- `src/app/introduction-deck/route.ts`
- `src/app/glossary/route.ts`
- `src/app/manuals/route.ts`
- `src/app/about-us/route.ts`
- `src/app/certifications/route.ts`
- `src/app/news/route.ts`
- `src/app/cookie-preference/route.ts`
- `src/app/terms-of-service/route.ts`
- `src/app/privacy-policy/route.ts`
- `src/app/eula/route.ts`
- `src/app/services/aip/route.ts`
- `src/app/services/acp/route.ts`
- `src/app/services/fde/route.ts`
- `src/app/demo/aip/route.ts`
- `src/app/demo/acp/route.ts`
