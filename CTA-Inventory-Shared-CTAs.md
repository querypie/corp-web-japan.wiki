# CTA Inventory Shared CTAs

Last updated from latest `origin/main` of `querypie/corp-web-japan`.
Source-of-truth commit: `b1f20b7` (`fix: add legal redirect endpoints (#73)`).
This page records the final shared CTA state only.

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
- Internal site routes use `https://querypie.ai` as the representative production base URL.
- When a current link is a local endpoint such as `/contact-us` or `/services/aip`, it is listed as implemented on latest `main` even if that endpoint immediately 307-redirects to `querypie.com/ja`.
- When `Current link` and `Final state` are identical, no further shared CTA update is required for that item.

## Shared CTA inventory

| Shared CTA surface | CTA name | Korean translation | Current link | Final state | Notes |
| --- | --- | --- | --- | --- | --- |
| Header CTA | お問い合わせ | 문의하기 | [/contact-us](https://querypie.ai/contact-us) | [/contact-us](https://querypie.ai/contact-us) | Redirects to `https://www.querypie.com/ja/company/contact-us` |
| Header dropdown / Footer column | AIプラットフォーム｜AIP | AI 플랫폼｜AIP | [/services/aip](https://querypie.ai/services/aip) | [/services/aip](https://querypie.ai/services/aip) | Redirects to `https://www.querypie.com/ja/solutions/aip` |
| Header dropdown / Footer column | アクセス制御プラットフォーム｜ACP | 접근 제어 플랫폼｜ACP | [/services/acp](https://querypie.ai/services/acp) | [/services/acp](https://querypie.ai/services/acp) | Redirects to `https://www.querypie.com/ja/solutions/acp` |
| Header dropdown / Footer column | AI専門家伴走支援｜FDE | AI 전문가 밀착 지원｜FDE | [/services/fde](https://querypie.ai/services/fde) | [/services/fde](https://querypie.ai/services/fde) | Redirects to `https://www.querypie.com/ja/solutions/aip/fde-services` |
| Header dropdown / Footer column | 社内業務効率化｜AI Crew | 사내 업무 효율화｜AI Crew | [/solutions/ai-crew](https://querypie.ai/solutions/ai-crew) | [/solutions/ai-crew](https://querypie.ai/solutions/ai-crew) | Local page |
| Header dropdown / Footer column | 自社サービスAI化｜AI Dashi | 자사 서비스 AI화｜AI Dashi | [/solutions/ai-dashi](https://querypie.ai/solutions/ai-dashi) | [/solutions/ai-dashi](https://querypie.ai/solutions/ai-dashi) | Local page |
| Header dropdown | ユースケース | 유스케이스 | [/demo/use-cases](https://querypie.ai/demo/use-cases) | [/demo/use-cases](https://querypie.ai/demo/use-cases) | Redirects to `https://www.querypie.com/ja/features/demo?category=use-cases` |
| Footer column | 活用事例 | 활용 사례 | [/demo/use-cases](https://querypie.ai/demo/use-cases) | [/demo/use-cases](https://querypie.ai/demo/use-cases) | Redirects to `https://www.querypie.com/ja/features/demo?category=use-cases` |
| Header dropdown | AIP機能 | AIP 기능 | [/demo/aip](https://querypie.ai/demo/aip) | [/demo/aip](https://querypie.ai/demo/aip) | Redirects to `https://www.querypie.com/ja/features/demo?category=aip-features` |
| Footer column | AIP 機能 | AIP 기능 | [/demo/aip](https://querypie.ai/demo/aip) | [/demo/aip](https://querypie.ai/demo/aip) | Redirects to `https://www.querypie.com/ja/features/demo?category=aip-features` |
| Header dropdown | ACP機能 | ACP 기능 | [/demo/acp](https://querypie.ai/demo/acp) | [/demo/acp](https://querypie.ai/demo/acp) | Redirects to `https://www.querypie.com/ja/features/demo?category=acp-features` |
| Footer column | ACP 機能 | ACP 기능 | [/demo/acp](https://querypie.ai/demo/acp) | [/demo/acp](https://querypie.ai/demo/acp) | Redirects to `https://www.querypie.com/ja/features/demo?category=acp-features` |
| Header dropdown / Footer column | 全て | 전체 | [/resources](https://querypie.ai/resources) | [/resources](https://querypie.ai/resources) | Redirects to `https://www.querypie.com/ja/features/documentation?category=all` |
| Header dropdown / Footer column | 紹介資料 | 소개 자료 | [/introduction-deck](https://querypie.ai/introduction-deck) | [/introduction-deck](https://querypie.ai/introduction-deck) | Redirects to `https://www.querypie.com/ja/features/documentation?category=introduction-deck` |
| Header dropdown / Footer column | 用語集 | 용어집 | [/glossary](https://querypie.ai/glossary) | [/glossary](https://querypie.ai/glossary) | Redirects to `https://www.querypie.com/ja/features/documentation?category=glossary` |
| Header dropdown / Footer column | マニュアル | 매뉴얼 | [/manuals](https://querypie.ai/manuals) | [/manuals](https://querypie.ai/manuals) | Redirects to `https://www.querypie.com/ja/features/documentation?category=manual` |
| Header dropdown / Footer column | ホワイトペーパー | 화이트페이퍼 | [/whitepapers](https://querypie.ai/whitepapers) | [/whitepapers](https://querypie.ai/whitepapers) | Local page |
| Header dropdown / Footer column | ブログ | 블로그 | [/blog](https://querypie.ai/blog) | [/blog](https://querypie.ai/blog) | Local page |
| Header dropdown | 私たちについて | 회사 소개 | [/about-us](https://querypie.ai/about-us) | [/about-us](https://querypie.ai/about-us) | Redirects to `https://www.querypie.com/ja/company/about-us` |
| Footer column | 会社概要 | 회사 소개 | [/about-us](https://querypie.ai/about-us) | [/about-us](https://querypie.ai/about-us) | Redirects to `https://www.querypie.com/ja/company/about-us` |
| Header dropdown | 認証情報 | 인증 정보 | [/certifications](https://querypie.ai/certifications) | [/certifications](https://querypie.ai/certifications) | Redirects to `https://www.querypie.com/ja/company/certifications` |
| Footer column | 認定・認証 | 인증 및 자격 | [/certifications](https://querypie.ai/certifications) | [/certifications](https://querypie.ai/certifications) | Redirects to `https://www.querypie.com/ja/company/certifications` |
| Header dropdown / Footer column | ニュース | 뉴스 | [/news](https://querypie.ai/news) | [/news](https://querypie.ai/news) | Redirects to `https://www.querypie.com/ja/company/news` |
| Header dropdown / Footer column | お問い合わせ | 문의하기 | [/contact-us](https://querypie.ai/contact-us) | [/contact-us](https://querypie.ai/contact-us) | Redirects to `https://www.querypie.com/ja/company/contact-us` |
| Footer legal | Cookie設定 | 쿠키 설정 | [/cookie-preference](https://querypie.ai/cookie-preference) | [/cookie-preference](https://querypie.ai/cookie-preference) | Redirects to `https://www.querypie.com/ja/cookie-preference` |
| Footer legal | 利用規約 | 이용약관 | [/terms-of-service](https://querypie.ai/terms-of-service) | [/terms-of-service](https://querypie.ai/terms-of-service) | Redirects to `https://www.querypie.com/ja/terms-of-service` |
| Footer legal | プライバシーポリシー | 개인정보 처리방침 | [/privacy-policy](https://querypie.ai/privacy-policy) | [/privacy-policy](https://querypie.ai/privacy-policy) | Redirects to `https://www.querypie.com/ja/privacy-policy` |
| Footer legal | EULA | EULA | [/eula](https://querypie.ai/eula) | [/eula](https://querypie.ai/eula) | Redirects to `https://www.querypie.com/ja/eula` |

## Floating conversion CTA final state

`FloatingConversionCta` is a shared component with the default label `導入相談・デモ依頼`.

| Page using shared floating CTA | Current link | Final state | Notes |
| --- | --- | --- | --- |
| Home (`/`) | [#contact](https://querypie.ai/#contact) | [#contact](https://querypie.ai/#contact) | Shared component instance is still page-anchor based |
| AI Crew (`/solutions/ai-crew`) | [#contact](https://querypie.ai/solutions/ai-crew#contact) | [#contact](https://querypie.ai/solutions/ai-crew#contact) | Shared component instance is still page-anchor based |
| AI Dashi (`/solutions/ai-dashi`) | [#ai-dashi-cta](https://querypie.ai/solutions/ai-dashi#ai-dashi-cta) | [#ai-dashi-cta](https://querypie.ai/solutions/ai-dashi#ai-dashi-cta) | Shared component instance is still page-anchor based |

## Final summary

Latest `main` has converged most shared header and footer CTA-like links onto local canonical routes or local redirect endpoints under `querypie.ai`.

Final shared CTA pattern by category:
- Local content pages: `/`, `/solutions/ai-crew`, `/solutions/ai-dashi`, `/blog`, `/whitepapers`
- Local redirect endpoints: `/contact-us`, `/services/*`, `/demo/*`, `/resources`, `/introduction-deck`, `/glossary`, `/manuals`, `/about-us`, `/certifications`, `/news`, `/cookie-preference`, `/terms-of-service`, `/privacy-policy`, `/eula`
- Shared floating CTA: still anchor-based per page instance, not yet normalized to `/contact-us`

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
