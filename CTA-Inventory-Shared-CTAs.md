# CTA Inventory Shared CTAs

Last updated from latest `origin/main` of `querypie/corp-web-japan`.
Source-of-truth commit: `510a5c3` (`fix: align ai-dashi CTA anchors and contact routing (#79)`).
This page records the current shared CTA state only.

## Scope

This document inventories shared CTA-like navigation and global CTA entries that are reused across public pages:
- Header CTA and header dropdown links
- Footer navigation links and footer legal links
- Floating conversion CTA behavior

Out of scope:
- Page-specific CTA buttons inside individual pages
- Resource card item links
- Social media links

Conventions:
- Internal site routes use `https://stage.querypie.ai` as the representative base URL for this document.
- When a current link is a local endpoint such as `/contact-us` or `/services/aip`, it is listed as implemented on latest `main` even if that endpoint immediately 307-redirects to `querypie.com/ja`.
- This document records only the currently implemented shared CTA links on latest `main`.
- For `FloatingConversionCta`, the intended behavior is to move the user to the page's lowest CTA / contact box rather than to act as a cross-page navigation link.

## Shared CTA inventory

| Shared CTA surface | CTA name | Korean translation | Current link | Notes |
| --- | --- | --- | --- | --- |
| Header CTA | お問い合わせ | 문의하기 | [/contact-us](https://stage.querypie.ai/contact-us) | Redirects to `https://www.querypie.com/ja/company/contact-us` |
| Header dropdown / Footer column | AIプラットフォーム｜AIP | AI 플랫폼｜AIP | [/services/aip](https://stage.querypie.ai/services/aip) | Redirects to `https://www.querypie.com/ja/solutions/aip` |
| Header dropdown / Footer column | アクセス制御プラットフォーム｜ACP | 접근 제어 플랫폼｜ACP | [/services/acp](https://stage.querypie.ai/services/acp) | Redirects to `https://www.querypie.com/ja/solutions/acp` |
| Header dropdown / Footer column | AI専門家伴走支援｜FDE | AI 전문가 밀착 지원｜FDE | [/services/fde](https://stage.querypie.ai/services/fde) | Redirects to `https://www.querypie.com/ja/solutions/aip/fde-services` |
| Header dropdown / Footer column | 社内業務効率化｜AI Crew | 사내 업무 효율화｜AI Crew | [/solutions/ai-crew](https://stage.querypie.ai/solutions/ai-crew) | Local page |
| Header dropdown / Footer column | 自社サービスAI化｜AI Dashi | 자사 서비스 AI화｜AI Dashi | [/solutions/ai-dashi](https://stage.querypie.ai/solutions/ai-dashi) | Local page |
| Header dropdown | ユースケース | 유스케이스 | [/demo/use-cases](https://stage.querypie.ai/demo/use-cases) | Redirects to `https://www.querypie.com/ja/features/demo?category=use-cases` |
| Footer column | 活用事例 | 활용 사례 | [/demo/use-cases](https://stage.querypie.ai/demo/use-cases) | Redirects to `https://www.querypie.com/ja/features/demo?category=use-cases` |
| Header dropdown | AIP機能 | AIP 기능 | [/demo/aip](https://stage.querypie.ai/demo/aip) | Redirects to `https://www.querypie.com/ja/features/demo?category=aip-features` |
| Footer column | AIP 機能 | AIP 기능 | [/demo/aip](https://stage.querypie.ai/demo/aip) | Redirects to `https://www.querypie.com/ja/features/demo?category=aip-features` |
| Header dropdown | ACP機能 | ACP 기능 | [/demo/acp](https://stage.querypie.ai/demo/acp) | Redirects to `https://www.querypie.com/ja/features/demo?category=acp-features` |
| Footer column | ACP 機能 | ACP 기능 | [/demo/acp](https://stage.querypie.ai/demo/acp) | Redirects to `https://www.querypie.com/ja/features/demo?category=acp-features` |
| Header dropdown / Footer column | 全て | 전체 | [/resources](https://stage.querypie.ai/resources) | Redirects to `https://www.querypie.com/ja/features/documentation?category=all` |
| Header dropdown / Footer column | 紹介資料 | 소개 자료 | [/introduction-deck](https://stage.querypie.ai/introduction-deck) | Redirects to `https://www.querypie.com/ja/features/documentation?category=introduction-deck` |
| Header dropdown / Footer column | 用語集 | 용어집 | [/glossary](https://stage.querypie.ai/glossary) | Redirects to `https://www.querypie.com/ja/features/documentation?category=glossary` |
| Header dropdown / Footer column | マニュアル | 매뉴얼 | [/manuals](https://stage.querypie.ai/manuals) | Redirects to `https://www.querypie.com/ja/features/documentation?category=manual` |
| Header dropdown / Footer column | ホワイトペーパー | 화이트페이퍼 | [/whitepapers](https://stage.querypie.ai/whitepapers) | Local page |
| Header dropdown / Footer column | ブログ | 블로그 | [/blog](https://stage.querypie.ai/blog) | Local page |
| Header dropdown | 私たちについて | 회사 소개 | [/about-us](https://stage.querypie.ai/about-us) | Redirects to `https://www.querypie.com/ja/company/about-us` |
| Footer column | 会社概要 | 회사 소개 | [/about-us](https://stage.querypie.ai/about-us) | Redirects to `https://www.querypie.com/ja/company/about-us` |
| Header dropdown | 認証情報 | 인증 정보 | [/certifications](https://stage.querypie.ai/certifications) | Redirects to `https://www.querypie.com/ja/company/certifications` |
| Footer column | 認定・認証 | 인증 및 자격 | [/certifications](https://stage.querypie.ai/certifications) | Redirects to `https://www.querypie.com/ja/company/certifications` |
| Header dropdown / Footer column | ニュース | 뉴스 | [/news](https://stage.querypie.ai/news) | Redirects to `https://www.querypie.com/ja/company/news` |
| Header dropdown / Footer column | お問い合わせ | 문의하기 | [/contact-us](https://stage.querypie.ai/contact-us) | Redirects to `https://www.querypie.com/ja/company/contact-us` |
| Footer legal | Cookie設定 | 쿠키 설정 | [/cookie-preference](https://stage.querypie.ai/cookie-preference) | Redirects to `https://www.querypie.com/ja/cookie-preference` |
| Footer legal | 利用規約 | 이용약관 | [/terms-of-service](https://stage.querypie.ai/terms-of-service) | Redirects to `https://www.querypie.com/ja/terms-of-service` |
| Footer legal | プライバシーポリシー | 개인정보 처리방침 | [/privacy-policy](https://stage.querypie.ai/privacy-policy) | Redirects to `https://www.querypie.com/ja/privacy-policy` |
| Footer legal | EULA | EULA | [/eula](https://stage.querypie.ai/eula) | Redirects to `https://www.querypie.com/ja/eula` |

## Floating conversion CTA current state

`FloatingConversionCta` is a shared component with the default label `導入相談・デモ依頼`.
Its intended role is to scroll users toward the page's bottom CTA / contact box.

| Page using shared floating CTA | Current link | Notes |
| --- | --- | --- |
| Home (`/`) | [#final-cta](https://stage.querypie.ai/#final-cta) | Scrolls to the bottom final CTA box on the home page |
| AI Crew (`/solutions/ai-crew`) | [#contact](https://stage.querypie.ai/solutions/ai-crew#contact) | Scrolls to the lower contact CTA box on the AI Crew page |
| AI Dashi (`/solutions/ai-dashi`) | [#ai-dashi-cta](https://stage.querypie.ai/solutions/ai-dashi#ai-dashi-cta) | Scrolls to the lower CTA box on the AI Dashi page |

## Summary

Latest `main` has converged most shared header and footer CTA-like links onto local canonical routes or local redirect endpoints under `stage.querypie.ai` for documentation purposes.

Current shared CTA pattern by category:
- Local content pages: `/`, `/solutions/ai-crew`, `/solutions/ai-dashi`, `/blog`, `/whitepapers`
- Local redirect endpoints: `/contact-us`, `/services/*`, `/demo/*`, `/resources`, `/introduction-deck`, `/glossary`, `/manuals`, `/about-us`, `/certifications`, `/news`, `/cookie-preference`, `/terms-of-service`, `/privacy-policy`, `/eula`
- Shared floating CTA: implemented as an in-page scroll affordance toward each page's lower CTA / contact box (`#final-cta`, `#contact`, `#ai-dashi-cta`)

## Source files checked

- `src/components/layout/site-header.tsx`
- `src/components/layout/site-footer.tsx`
- `src/components/layout/floating-conversion-cta.tsx`
- `src/app/page.tsx`
- `src/app/solutions/ai-crew/page.tsx`
- `src/app/solutions/ai-dashi/page.tsx`
- `src/app/services/aip/route.ts`
- `src/app/services/acp/route.ts`
- `src/app/services/fde/route.ts`
- `src/app/demo/use-cases/route.ts`
- `src/app/demo/aip/route.ts`
- `src/app/demo/acp/route.ts`
- `src/app/resources/route.ts`
- `src/app/introduction-deck/route.ts`
- `src/app/glossary/route.ts`
- `src/app/manuals/route.ts`
- `src/app/about-us/route.ts`
- `src/app/certifications/route.ts`
- `src/app/news/route.ts`
- `src/app/contact-us/route.ts`
- `src/app/cookie-preference/route.ts`
- `src/app/terms-of-service/route.ts`
- `src/app/privacy-policy/route.ts`
- `src/app/eula/route.ts`
