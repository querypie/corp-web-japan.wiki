# CTA Inventory v2

Last updated from latest `origin/main` of `querypie/corp-web-japan`.
Source-of-truth commit: `345399b` (`fix: preserve contact-us redirect query strings (#75)`).
Existing `CTA-Inventory` was left unchanged. This page was created as a new inventory.

## Inventory scope

This page inventories page-specific user-facing CTA buttons and CTA-like primary links on the public Japan site, and distinguishes:
- Current link: the link currently implemented on latest `origin/main`
- Target link: the expected user-facing CTA link after CTA cleanup

Scope rules:
- Shared CTAs are out of scope for this document. Do not inventory header, footer, or globally reused floating CTA entries here.
- Focus only on page-specific CTAs and page-specific CTA-like primary links.

Conventions:
- Internal site routes use `https://stage.querypie.ai` as the representative production base URL.
- When a current link is a local endpoint such as `/contact-us` or `/services/aip`, it is listed as implemented on latest `main` even if that endpoint immediately 307-redirects to `querypie.com/ja`.
- When `Current link` and `Target link` are identical, no CTA link change is currently required for that item.
- `Events` is currently hidden on latest `main` unless `?unblock` is present, but its CTA-like links are listed for completeness.
- `/demo/use-cases` is no longer a local content page on latest `main`; it is now a redirect endpoint.

## Home ([`/`](https://stage.querypie.ai/))

Note:
- Chikako comments requesting Inquiry Type preselection were reviewed. Current live `querypie.com/ja/company/contact-us` does not preselect `Objective__c` from simple query strings, so those requests are noted in comments rather than encoded into the target URL.

| CTA name | Korean translation | Current link | Target link | Comments |
| --- | --- | --- | --- | --- |
| 導入相談・デモ依頼 | 도입 상담 및 데모 요청 | [#contact](https://stage.querypie.ai/#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Floating CTA remains anchor-based on latest `main` |
| お問い合わせ | 문의하기 | [#contact](https://stage.querypie.ai/#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Hero CTA remains anchor-based |
| 資料をダウンロード | 자료 다운로드 | [#download](https://stage.querypie.ai/#download) | [https://www.querypie.com/ja/features/documentation/aip-introduction-download](https://www.querypie.com/ja/features/documentation/aip-introduction-download) | Still anchor-based on latest `main` |
| 社内業務効率化の進め方を見る | 사내 업무 효율화 진행 방식을 보기 | [/solutions/ai-crew](https://stage.querypie.ai/solutions/ai-crew) | [/solutions/ai-crew](https://stage.querypie.ai/solutions/ai-crew) | OK |
| 自社サービスAI化の進め方を見る | 자사 서비스 AI화 진행 방식을 보기 | [/solutions/ai-dashi](https://stage.querypie.ai/solutions/ai-dashi) | [/solutions/ai-dashi](https://stage.querypie.ai/solutions/ai-dashi) | OK |
| 無料でダウンロードする | 무료로 다운로드하기 | [#contact](https://stage.querypie.ai/#contact) | [/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan) | Campaign CTA still points to contact anchor |
| 無料ダウンロード | 무료 다운로드 | [https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan) | [/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan) | Whitepaper card CTA |
| 無料ダウンロード | 무료 다운로드 | [https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution) | [/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution) | Whitepaper card CTA |
| デモを依頼 | 데모 요청하기 | [#contact](https://stage.querypie.ai/#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Final CTA remains anchor-based; Chikako comment requests Inquiry Type “デモを依頼” |
| 導入について相談する | 도입에 대해 상담하기 | [#contact](https://stage.querypie.ai/#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Final CTA remains anchor-based; Chikako comment requests Inquiry Type “AI導入・活用について相談” |

## AI Crew ([`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew))

| CTA name | Korean translation | Current link | Target link | Comments |
| --- | --- | --- | --- | --- |
| 導入相談・デモ依頼 | 도입 상담 및 데모 요청 | [#contact](https://stage.querypie.ai/solutions/ai-crew#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Floating CTA remains anchor-based |
| 業務に合うAI活用を相談する | 업무에 맞는 AI 활용을 상담하기 | [#contact](https://stage.querypie.ai/solutions/ai-crew#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Still anchor-based; Chikako comment requests Inquiry Type preselection |
| 活用事例を見る | 활용 사례 보기 | [#roles](https://stage.querypie.ai/solutions/ai-crew#roles) | [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) | Hero secondary CTA still points to local section anchor |
| ホワイトペーパーを読む | 화이트페이퍼 읽기 | [https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan) | [/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan) | OK |
| 詳しく見る - SEO分析 | 자세히 보기 - SEO 분석 | [https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst](https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst) | [https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst](https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst) | OK |
| 詳しく見る - 見積分析 | 자세히 보기 - 견적 분석 | [https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent) | [https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent) | OK |
| 詳しく見る - 見積書作成 | 자세히 보기 - 견적서 작성 | [https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent) | [https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent) | OK |
| 詳しく見る - 開発インサイト | 자세히 보기 - 개발 인사이트 | [https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent) | [https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent) | OK |
| 詳しく見る - データ分析 | 자세히 보기 - 데이터 분석 | [https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent](https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent) | [https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent](https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent) | OK |
| すべての活用事例を見る | 모든 활용 사례 보기 | [https://www.querypie.ai/ja/features/demo?category=use-cases](https://www.querypie.ai/ja/features/demo?category=use-cases) | [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) | Content points directly to external page |
| 進め方を相談する | 진행 방식을 상담하기 | [#contact](https://stage.querypie.ai/solutions/ai-crew#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Still anchor-based; Chikako comment requests Inquiry Type “AI導入・活用について相談” |
| 自社サービスAI化の進め方を見る | 자사 서비스 AI화 진행 방식을 보기 | [/solutions/ai-dashi](https://stage.querypie.ai/solutions/ai-dashi) | [/solutions/ai-dashi](https://stage.querypie.ai/solutions/ai-dashi) | OK |

## AI Dashi ([`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi))

| CTA name | Korean translation | Current link | Target link | Comments |
| --- | --- | --- | --- | --- |
| 導入相談・デモ依頼 | 도입 상담 및 데모 요청 | [#ai-dashi-cta](https://stage.querypie.ai/solutions/ai-dashi#ai-dashi-cta) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Floating CTA remains anchor-based |
| 無料で導入相談・お見積り | 무료 도입 상담 및 견적 요청 | [#ai-dashi-cta](https://stage.querypie.ai/solutions/ai-dashi#ai-dashi-cta) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Hero primary CTA remains anchor-based |
| 資料をダウンロード | 자료 다운로드 | [/whitepapers](https://stage.querypie.ai/whitepapers) | [/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution) | Hero secondary CTA still goes to local whitepapers index |
| 無料ダウンロード | 무료 다운로드 | [https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution) | [/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution) | Whitepaper card CTA |
| お問い合わせ | 문의하기 | [/#contact](https://stage.querypie.ai/#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | FAQ CTA still points to home contact anchor |
| 無料で導入相談・お見積もりをする | 무료로 도입 상담 및 견적 요청하기 | [/#contact](https://stage.querypie.ai/#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Final CTA still points to home contact anchor |

## Use Cases endpoint ([`/demo/use-cases`](https://stage.querypie.ai/demo/use-cases))

Latest `main` no longer contains a dedicated local `page.tsx` for this route. The route is now a redirect endpoint.

| CTA name | Korean translation | Current link | Target link | Comments |
| --- | --- | --- | --- | --- |
| ユースケース / 活用事例 | 유스케이스 / 활용 사례 | [/demo/use-cases](https://stage.querypie.ai/demo/use-cases) | [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) | 307-redirects to [/ja/features/demo?category=use-cases](https://www.querypie.com/ja/features/demo?category=use-cases) |

## Blog ([`/blog`](https://stage.querypie.ai/blog))

No dedicated CTA buttons on the page body.

CTA-like navigation / links:

| CTA name | Korean translation | Current link | Target link | Notes |
| --- | --- | --- | --- | --- |
| 全て | 전체 | [/resources](https://stage.querypie.ai/resources) | [/ja/features/documentation?category=all](https://www.querypie.com/ja/features/documentation?category=all) | Local redirect endpoint |
| 紹介資料 | 소개 자료 | [/introduction-deck](https://stage.querypie.ai/introduction-deck) | [/features/ja/documentation?category=introduction-deck](https://www.querypie.com/features/ja/documentation?category=introduction-deck) | Local redirect endpoint |
| 用語集 | 용어집 | [/glossary](https://stage.querypie.ai/glossary) | [/ja/features/documentation?category=glossary](https://www.querypie.com/ja/features/documentation?category=glossary) | Local redirect endpoint |
| マニュアル | 매뉴얼 | [/manuals](https://stage.querypie.ai/manuals) | [/ja/features/documentation?category=manual](https://www.querypie.com/ja/features/documentation?category=manual) | Local redirect endpoint |
| ホワイトペーパー | 화이트페이퍼 | [/whitepapers](https://stage.querypie.ai/whitepapers) | [/whitepapers](https://stage.querypie.ai/whitepapers) | Local page |
| ブログ | 블로그 | [/blog](https://stage.querypie.ai/blog) | [/blog](https://stage.querypie.ai/blog) | Local page |
| Blog card items | 블로그 카드 항목 | Each card uses its item URL from `src/content/resources/blog.ts` | Each card should keep its item URL from `src/content/resources/blog.ts` | External item URLs |

## Whitepapers ([`/whitepapers`](https://stage.querypie.ai/whitepapers))

No dedicated CTA buttons on the page body.

CTA-like navigation / links:

| CTA name | Korean translation | Current link | Target link | Notes |
| --- | --- | --- | --- | --- |
| 全て | 전체 | [/resources](https://stage.querypie.ai/resources) | [/ja/features/documentation?category=all](https://www.querypie.com/ja/features/documentation?category=all) | Local redirect endpoint |
| 紹介資料 | 소개 자료 | [/introduction-deck](https://stage.querypie.ai/introduction-deck) | [/features/ja/documentation?category=introduction-deck](https://www.querypie.com/features/ja/documentation?category=introduction-deck) | Local redirect endpoint |
| 用語集 | 용어집 | [/glossary](https://stage.querypie.ai/glossary) | [/ja/features/documentation?category=glossary](https://www.querypie.com/ja/features/documentation?category=glossary) | Local redirect endpoint |
| マニュアル | 매뉴얼 | [/manuals](https://stage.querypie.ai/manuals) | [/ja/features/documentation?category=manual](https://www.querypie.com/ja/features/documentation?category=manual) | Local redirect endpoint |
| ホワイトペーパー | 화이트페이퍼 | [/whitepapers](https://stage.querypie.ai/whitepapers) | [/whitepapers](https://stage.querypie.ai/whitepapers) | Local page |
| ブログ | 블로그 | [/blog](https://stage.querypie.ai/blog) | [/blog](https://stage.querypie.ai/blog) | Local page |
| Whitepaper card items | 화이트페이퍼 카드 항목 | Each card uses its item URL from `src/content/whitepapers.ts` | Each card should keep its item URL from `src/content/whitepapers.ts` | Mixed external URLs |

## Events ([`/events`](https://stage.querypie.ai/events))

Latest `main` currently returns `notFound()` unless the `unblock` query parameter is present.

When exposed, the page has no dedicated CTA buttons on the page body.

CTA-like navigation / links:

| CTA name | Korean translation | Current link | Target link | Notes |
| --- | --- | --- | --- | --- |
| 全て | 전체 | [/resources](https://stage.querypie.ai/resources) | [/ja/features/documentation?category=all](https://www.querypie.com/ja/features/documentation?category=all) | Local redirect endpoint |
| 紹介資料 | 소개 자료 | [/introduction-deck](https://stage.querypie.ai/introduction-deck) | [/features/ja/documentation?category=introduction-deck](https://www.querypie.com/features/ja/documentation?category=introduction-deck) | Local redirect endpoint |
| 用語集 | 용어집 | [/glossary](https://stage.querypie.ai/glossary) | [/ja/features/documentation?category=glossary](https://www.querypie.com/ja/features/documentation?category=glossary) | Local redirect endpoint |
| マニュアル | 매뉴얼 | [/manuals](https://stage.querypie.ai/manuals) | [/ja/features/documentation?category=manual](https://www.querypie.com/ja/features/documentation?category=manual) | Local redirect endpoint |
| ホワイトペーパー | 화이트페이퍼 | [/whitepapers](https://stage.querypie.ai/whitepapers) | [/whitepapers](https://stage.querypie.ai/whitepapers) | Local page |
| ブログ | 블로그 | [/blog](https://stage.querypie.ai/blog) | [/blog](https://stage.querypie.ai/blog) | Local page |
| Event card items | 이벤트 카드 항목 | Each card uses its item URL from `src/content/resources/events.ts` | Each card should keep its item URL from `src/content/resources/events.ts` | Event item URLs |

## Event post detail ([`/posts/[category]/[slug]`](https://stage.querypie.ai/posts/%5Bcategory%5D/%5Bslug%5D))

Currently used for local event posts on latest `main`.

| CTA name | Korean translation | Current link | Target link | Comments |
| --- | --- | --- | --- | --- |
| 今すぐお問い合わせ | 지금 바로 문의하기 | [/#contact](https://stage.querypie.ai/#contact) | [/ja/company/contact-us](https://www.querypie.com/ja/company/contact-us) | Sidebar CTA still points to home contact anchor |
| Related content cards | 관련 콘텐츠 카드 | Each card uses its parsed `relatedItems[].href` value | Each card should keep its parsed `relatedItems[].href` value | Keep parsed related-item links |

## Source files checked

- `src/app/page.tsx`
- `src/app/solutions/ai-crew/page.tsx`
- `src/app/solutions/ai-dashi/page.tsx`
- `src/app/demo/use-cases/route.ts`
- `src/app/blog/page.tsx`
- `src/app/whitepapers/page.tsx`
- `src/app/events/page.tsx`
- `src/app/posts/[category]/[slug]/page.tsx`
- `src/app/about-us/route.ts`
- `src/app/certifications/route.ts`
- `src/app/contact-us/route.ts`
- `src/app/demo/acp/route.ts`
- `src/app/demo/aip/route.ts`
- `src/app/glossary/route.ts`
- `src/app/introduction-deck/route.ts`
- `src/app/manuals/route.ts`
- `src/app/news/route.ts`
- `src/app/resources/route.ts`
- `src/app/cookie-preference/route.ts`
- `src/app/terms-of-service/route.ts`
- `src/app/privacy-policy/route.ts`
- `src/app/eula/route.ts`
- `src/app/services/acp/route.ts`
- `src/app/services/aip/route.ts`
- `src/app/services/fde/route.ts`
- `src/content/top-page.ts`
- `src/content/home.ts`
- `src/content/whitepapers.ts`
- `src/content/resources/blog.ts`
- `src/content/resources/events.ts`
- `src/components/layout/site-header.tsx`
- `src/components/layout/site-footer.tsx`
- `src/components/layout/floating-conversion-cta.tsx`
- `src/components/sections/resource-page.tsx`
- `src/components/sections/resource-post-page.tsx`
- `src/components/sections/ai-dashi-faq.tsx`
