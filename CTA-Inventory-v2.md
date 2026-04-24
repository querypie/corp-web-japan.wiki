# CTA Inventory v2

Last updated from latest `origin/main` of `querypie/corp-web-japan`.
Source-of-truth commit: `b1f20b7` (`fix: add legal redirect endpoints (#73)`).
Existing `CTA-Inventory` was left unchanged. This page was created as a new inventory.

## Inventory scope

This page inventories user-facing CTA buttons and CTA-like primary links on the public Japan site, and distinguishes:
- Current link: the link currently implemented on latest `origin/main`
- Target link: the expected user-facing CTA link after CTA cleanup

Conventions:
- Internal site routes use `https://querypie.ai` as the representative production base URL.
- When a current link is a local endpoint such as `/contact-us` or `/services/aip`, it is listed as implemented on latest `main` even if that endpoint immediately 307-redirects to `querypie.com/ja`.
- When `Current link` and `Target link` are identical, no CTA link change is currently required for that item.
- `Events` is currently hidden on latest `main` unless `?unblock` is present, but its CTA-like links are listed for completeness.
- `/demo/use-cases` is no longer a local content page on latest `main`; it is now a redirect endpoint.

## Shared CTAs

Shared across public pages via header, footer, and floating CTA.

| CTA name | Korean translation | Current link | Target link | Notes |
| --- | --- | --- | --- | --- |
| お問い合わせ | 문의하기 | [/contact-us](https://querypie.ai/contact-us) | [/contact-us](https://querypie.ai/contact-us) | Redirects to `https://www.querypie.com/ja/company/contact-us` |
| 導入相談・デモ依頼 | 도입 상담 및 데모 요청 | `#contact` or `#ai-dashi-cta` depending on page | [/contact-us](https://querypie.ai/contact-us) | Shared floating CTA is still anchor-based on local pages |
| AIプラットフォーム｜AIP | AI 플랫폼｜AIP | [/services/aip](https://querypie.ai/services/aip) | [/services/aip](https://querypie.ai/services/aip) | Redirects to `https://www.querypie.com/ja/solutions/aip` |
| アクセス制御プラットフォーム｜ACP | 접근 제어 플랫폼｜ACP | [/services/acp](https://querypie.ai/services/acp) | [/services/acp](https://querypie.ai/services/acp) | Redirects to `https://www.querypie.com/ja/solutions/acp` |
| AI専門家伴走支援｜FDE | AI 전문가 밀착 지원｜FDE | [/services/fde](https://querypie.ai/services/fde) | [/services/fde](https://querypie.ai/services/fde) | Redirects to `https://www.querypie.com/ja/solutions/aip/fde-services` |
| 社内業務効率化｜AI Crew | 사내 업무 효율화｜AI Crew | [/solutions/ai-crew](https://querypie.ai/solutions/ai-crew) | [/solutions/ai-crew](https://querypie.ai/solutions/ai-crew) | Local page |
| 自社サービスAI化｜AI Dashi | 자사 서비스 AI화｜AI Dashi | [/solutions/ai-dashi](https://querypie.ai/solutions/ai-dashi) | [/solutions/ai-dashi](https://querypie.ai/solutions/ai-dashi) | Local page |
| ユースケース / 活用事例 | 유스케이스 / 활용 사례 | [/demo/use-cases](https://querypie.ai/demo/use-cases) | [/demo/use-cases](https://querypie.ai/demo/use-cases) | Redirects to `https://www.querypie.com/ja/features/demo?category=use-cases` |
| AIP機能 / AIP 機能 | AIP 기능 | [/demo/aip](https://querypie.ai/demo/aip) | [/demo/aip](https://querypie.ai/demo/aip) | Redirects to `https://www.querypie.com/ja/features/demo?category=aip-features` |
| ACP機能 / ACP 機能 | ACP 기능 | [/demo/acp](https://querypie.ai/demo/acp) | [/demo/acp](https://querypie.ai/demo/acp) | Redirects to `https://www.querypie.com/ja/features/demo?category=acp-features` |
| 全て | 전체 | [/resources](https://querypie.ai/resources) | [/resources](https://querypie.ai/resources) | Redirects to `https://www.querypie.com/ja/features/documentation?category=all` |
| 紹介資料 | 소개 자료 | [/introduction-deck](https://querypie.ai/introduction-deck) | [/introduction-deck](https://querypie.ai/introduction-deck) | Redirects to `https://www.querypie.com/ja/features/documentation?category=introduction-deck` |
| 用語集 | 용어집 | [/glossary](https://querypie.ai/glossary) | [/glossary](https://querypie.ai/glossary) | Redirects to `https://www.querypie.com/ja/features/documentation?category=glossary` |
| マニュアル | 매뉴얼 | [/manuals](https://querypie.ai/manuals) | [/manuals](https://querypie.ai/manuals) | Redirects to `https://www.querypie.com/ja/features/documentation?category=manual` |
| ホワイトペーパー | 화이트페이퍼 | [/whitepapers](https://querypie.ai/whitepapers) | [/whitepapers](https://querypie.ai/whitepapers) | Local page |
| ブログ | 블로그 | [/blog](https://querypie.ai/blog) | [/blog](https://querypie.ai/blog) | Local page |
| 私たちについて / 会社概要 | 회사 소개 | [/about-us](https://querypie.ai/about-us) | [/about-us](https://querypie.ai/about-us) | Redirects to `https://www.querypie.com/ja/company/about-us` |
| 認証情報 / 認定・認証 | 인증 정보 / 인증 및 자격 | [/certifications](https://querypie.ai/certifications) | [/certifications](https://querypie.ai/certifications) | Redirects to `https://www.querypie.com/ja/company/certifications` |
| ニュース | 뉴스 | [/news](https://querypie.ai/news) | [/news](https://querypie.ai/news) | Redirects to `https://www.querypie.com/ja/company/news` |
| Cookie設定 | 쿠키 설정 | [/cookie-preference](https://querypie.ai/cookie-preference) | [/cookie-preference](https://querypie.ai/cookie-preference) | Redirects to `https://www.querypie.com/ja/cookie-preference` |
| 利用規約 | 이용약관 | [/terms-of-service](https://querypie.ai/terms-of-service) | [/terms-of-service](https://querypie.ai/terms-of-service) | Redirects to `https://www.querypie.com/ja/terms-of-service` |
| プライバシーポリシー | 개인정보 처리방침 | [/privacy-policy](https://querypie.ai/privacy-policy) | [/privacy-policy](https://querypie.ai/privacy-policy) | Redirects to `https://www.querypie.com/ja/privacy-policy` |
| EULA | EULA | [/eula](https://querypie.ai/eula) | [/eula](https://querypie.ai/eula) | Redirects to `https://www.querypie.com/ja/eula` |

## Home ([`/`](https://querypie.ai/))

| CTA name | Korean translation | Current link | Target link | Comments |
| --- | --- | --- | --- | --- |
| 導入相談・デモ依頼 | 도입 상담 및 데모 요청 | [#contact](https://querypie.ai/#contact) | [/contact-us](https://querypie.ai/contact-us) | Floating CTA remains anchor-based on latest `main` |
| お問い合わせ | 문의하기 | [#contact](https://querypie.ai/#contact) | [/contact-us](https://querypie.ai/contact-us) | Hero CTA remains anchor-based |
| 資料をダウンロード | 자료 다운로드 | [#download](https://querypie.ai/#download) | [https://www.querypie.com/ja/features/documentation/aip-introduction-download](https://www.querypie.com/ja/features/documentation/aip-introduction-download) | Still anchor-based on latest `main` |
| 社内業務効率化の進め方を見る | 사내 업무 효율화 진행 방식을 보기 | [/solutions/ai-crew](https://querypie.ai/solutions/ai-crew) | [/solutions/ai-crew](https://querypie.ai/solutions/ai-crew) | OK |
| 自社サービスAI化の進め方を見る | 자사 서비스 AI화 진행 방식을 보기 | [/solutions/ai-dashi](https://querypie.ai/solutions/ai-dashi) | [/solutions/ai-dashi](https://querypie.ai/solutions/ai-dashi) | OK |
| 無料でダウンロードする | 무료로 다운로드하기 | [#contact](https://querypie.ai/#contact) | [https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-tranformation-japan) | Campaign CTA still points to contact anchor |
| 無料ダウンロード | 무료 다운로드 | [https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan) | [https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan) | Whitepaper card CTA |
| 無料ダウンロード | 무료 다운로드 | [https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution) | [https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution) | Whitepaper card CTA |
| デモを依頼 | 데모 요청하기 | [#contact](https://querypie.ai/#contact) | [/contact-us](https://querypie.ai/contact-us) | Final CTA remains anchor-based |
| 導入について相談する | 도입에 대해 상담하기 | [#contact](https://querypie.ai/#contact) | [/contact-us](https://querypie.ai/contact-us) | Final CTA remains anchor-based |

## AI Crew ([`/solutions/ai-crew`](https://querypie.ai/solutions/ai-crew))

| CTA name | Korean translation | Current link | Target link | Comments |
| --- | --- | --- | --- | --- |
| 導入相談・デモ依頼 | 도입 상담 및 데모 요청 | [#contact](https://querypie.ai/solutions/ai-crew#contact) | [/contact-us](https://querypie.ai/contact-us) | Floating CTA remains anchor-based |
| 業務に合うAI活用を相談する | 업무에 맞는 AI 활용을 상담하기 | [#contact](https://querypie.ai/solutions/ai-crew#contact) | [/contact-us](https://querypie.ai/contact-us) | Still anchor-based |
| 活用事例を見る | 활용 사례 보기 | [#roles](https://querypie.ai/solutions/ai-crew#roles) | [/demo/use-cases](https://querypie.ai/demo/use-cases) | Hero secondary CTA still points to local section anchor |
| ホワイトペーパーを読む | 화이트페이퍼 읽기 | [https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan) | [https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan](https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan) | OK |
| 詳しく見る - SEO分析 | 자세히 보기 - SEO 분석 | [https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst](https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst) | [https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst](https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst) | OK |
| 詳しく見る - 見積分析 | 자세히 보기 - 견적 분석 | [https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent) | [https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent) | OK |
| 詳しく見る - 見積書作成 | 자세히 보기 - 견적서 작성 | [https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent) | [https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent) | OK |
| 詳しく見る - 開発インサイト | 자세히 보기 - 개발 인사이트 | [https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent) | [https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent](https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent) | OK |
| 詳しく見る - データ分析 | 자세히 보기 - 데이터 분석 | [https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent](https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent) | [https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent](https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent) | OK |
| すべての活用事例を見る | 모든 활용 사례 보기 | [https://www.querypie.ai/ja/features/demo?category=use-cases](https://www.querypie.ai/ja/features/demo?category=use-cases) | [https://www.querypie.ai/ja/features/demo?category=use-cases](https://www.querypie.ai/ja/features/demo?category=use-cases) | Content points directly to external page |
| 進め方を相談する | 진행 방식을 상담하기 | [#contact](https://querypie.ai/solutions/ai-crew#contact) | [/contact-us](https://querypie.ai/contact-us) | Still anchor-based |
| 自社サービスAI化の進め方を見る | 자사 서비스 AI화 진행 방식을 보기 | [/solutions/ai-dashi](https://querypie.ai/solutions/ai-dashi) | [/solutions/ai-dashi](https://querypie.ai/solutions/ai-dashi) | OK |

## AI Dashi ([`/solutions/ai-dashi`](https://querypie.ai/solutions/ai-dashi))

| CTA name | Korean translation | Current link | Target link | Comments |
| --- | --- | --- | --- | --- |
| 導入相談・デモ依頼 | 도입 상담 및 데모 요청 | [#ai-dashi-cta](https://querypie.ai/solutions/ai-dashi#ai-dashi-cta) | [/contact-us](https://querypie.ai/contact-us) | Floating CTA remains anchor-based |
| 無料で導入相談・お見積り | 무료 도입 상담 및 견적 요청 | [#ai-dashi-cta](https://querypie.ai/solutions/ai-dashi#ai-dashi-cta) | [/contact-us](https://querypie.ai/contact-us) | Hero primary CTA remains anchor-based |
| 資料をダウンロード | 자료 다운로드 | [/whitepapers](https://querypie.ai/whitepapers) | [https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution) | Hero secondary CTA still goes to local whitepapers index |
| 無料ダウンロード | 무료 다운로드 | [https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution) | [https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution) | Whitepaper card CTA |
| お問い合わせ | 문의하기 | [/#contact](https://querypie.ai/#contact) | [/contact-us](https://querypie.ai/contact-us) | FAQ CTA still points to home contact anchor |
| 無料で導入相談・お見積もりをする | 무료로 도입 상담 및 견적 요청하기 | [/#contact](https://querypie.ai/#contact) | [/contact-us](https://querypie.ai/contact-us) | Final CTA still points to home contact anchor |

## Use Cases endpoint ([`/demo/use-cases`](https://querypie.ai/demo/use-cases))

Latest `main` no longer contains a dedicated local `page.tsx` for this route. The route is now a redirect endpoint.

| CTA name | Korean translation | Current link | Target link | Comments |
| --- | --- | --- | --- | --- |
| ユースケース / 活用事例 | 유스케이스 / 활용 사례 | [/demo/use-cases](https://querypie.ai/demo/use-cases) | [/demo/use-cases](https://querypie.ai/demo/use-cases) | 307-redirects to `https://www.querypie.com/ja/features/demo?category=use-cases` |

## Blog ([`/blog`](https://querypie.ai/blog))

No dedicated CTA buttons on the page body.

CTA-like navigation / links:

| CTA name | Korean translation | Current link | Target link | Notes |
| --- | --- | --- | --- | --- |
| 全て | 전체 | [/resources](https://querypie.ai/resources) | [/resources](https://querypie.ai/resources) | Local redirect endpoint |
| 紹介資料 | 소개 자료 | [/introduction-deck](https://querypie.ai/introduction-deck) | [/introduction-deck](https://querypie.ai/introduction-deck) | Local redirect endpoint |
| 用語集 | 용어집 | [/glossary](https://querypie.ai/glossary) | [/glossary](https://querypie.ai/glossary) | Local redirect endpoint |
| マニュアル | 매뉴얼 | [/manuals](https://querypie.ai/manuals) | [/manuals](https://querypie.ai/manuals) | Local redirect endpoint |
| ホワイトペーパー | 화이트페이퍼 | [/whitepapers](https://querypie.ai/whitepapers) | [/whitepapers](https://querypie.ai/whitepapers) | Local page |
| ブログ | 블로그 | [/blog](https://querypie.ai/blog) | [/blog](https://querypie.ai/blog) | Local page |
| Blog card items | 블로그 카드 항목 | Each card uses its item URL from `src/content/resources/blog.ts` | Each card should keep its item URL from `src/content/resources/blog.ts` | External item URLs |

## Whitepapers ([`/whitepapers`](https://querypie.ai/whitepapers))

No dedicated CTA buttons on the page body.

CTA-like navigation / links:

| CTA name | Korean translation | Current link | Target link | Notes |
| --- | --- | --- | --- | --- |
| 全て | 전체 | [/resources](https://querypie.ai/resources) | [/resources](https://querypie.ai/resources) | Local redirect endpoint |
| 紹介資料 | 소개 자료 | [/introduction-deck](https://querypie.ai/introduction-deck) | [/introduction-deck](https://querypie.ai/introduction-deck) | Local redirect endpoint |
| 用語集 | 용어집 | [/glossary](https://querypie.ai/glossary) | [/glossary](https://querypie.ai/glossary) | Local redirect endpoint |
| マニュアル | 매뉴얼 | [/manuals](https://querypie.ai/manuals) | [/manuals](https://querypie.ai/manuals) | Local redirect endpoint |
| ホワイトペーパー | 화이트페이퍼 | [/whitepapers](https://querypie.ai/whitepapers) | [/whitepapers](https://querypie.ai/whitepapers) | Local page |
| ブログ | 블로그 | [/blog](https://querypie.ai/blog) | [/blog](https://querypie.ai/blog) | Local page |
| Whitepaper card items | 화이트페이퍼 카드 항목 | Each card uses its item URL from `src/content/whitepapers.ts` | Each card should keep its item URL from `src/content/whitepapers.ts` | Mixed external URLs |

## Events ([`/events`](https://querypie.ai/events))

Latest `main` currently returns `notFound()` unless the `unblock` query parameter is present.

When exposed, the page has no dedicated CTA buttons on the page body.

CTA-like navigation / links:

| CTA name | Korean translation | Current link | Target link | Notes |
| --- | --- | --- | --- | --- |
| 全て | 전체 | [/resources](https://querypie.ai/resources) | [/resources](https://querypie.ai/resources) | Local redirect endpoint |
| 紹介資料 | 소개 자료 | [/introduction-deck](https://querypie.ai/introduction-deck) | [/introduction-deck](https://querypie.ai/introduction-deck) | Local redirect endpoint |
| 用語集 | 용어집 | [/glossary](https://querypie.ai/glossary) | [/glossary](https://querypie.ai/glossary) | Local redirect endpoint |
| マニュアル | 매뉴얼 | [/manuals](https://querypie.ai/manuals) | [/manuals](https://querypie.ai/manuals) | Local redirect endpoint |
| ホワイトペーパー | 화이트페이퍼 | [/whitepapers](https://querypie.ai/whitepapers) | [/whitepapers](https://querypie.ai/whitepapers) | Local page |
| ブログ | 블로그 | [/blog](https://querypie.ai/blog) | [/blog](https://querypie.ai/blog) | Local page |
| Event card items | 이벤트 카드 항목 | Each card uses its item URL from `src/content/resources/events.ts` | Each card should keep its item URL from `src/content/resources/events.ts` | Event item URLs |

## Event post detail ([`/posts/[category]/[slug]`](https://querypie.ai/posts/%5Bcategory%5D/%5Bslug%5D))

Currently used for local event posts on latest `main`.

| CTA name | Korean translation | Current link | Target link | Comments |
| --- | --- | --- | --- | --- |
| 今すぐお問い合わせ | 지금 바로 문의하기 | [/#contact](https://querypie.ai/#contact) | [/contact-us](https://querypie.ai/contact-us) | Sidebar CTA still points to home contact anchor |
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
