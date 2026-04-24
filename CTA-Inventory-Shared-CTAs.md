     1|# CTA Inventory Shared CTAs
     2|
     3|Last updated from latest `origin/main` of `querypie/corp-web-japan`.
     4|Source-of-truth commit: `b1f20b7` (`fix: add legal redirect endpoints (#73)`).
     5|This page records the final shared CTA state only.
     6|
     7|## Scope
     8|
     9|This document inventories shared CTA-like navigation and global CTA entries that are reused across public pages:
    10|- Header CTA and header dropdown links
    11|- Footer navigation links and footer legal links
    12|- Floating conversion CTA behavior
    13|
    14|Out of scope:
    15|- Page-specific CTA buttons inside individual pages
    16|- Resource card item links
    17|- Social media links
    18|
    19|Conventions:
    20|- Internal site routes use `https://stage.querypie.ai` as the representative base URL for this document.
    21|- When a current link is a local endpoint such as `/contact-us` or `/services/aip`, it is listed as implemented on latest `main` even if that endpoint immediately 307-redirects to `querypie.com/ja`.
    22|- When `Current link` and `Final state` are identical, no further shared CTA update is required for that item.
    23|
    24|## Shared CTA inventory
    25|
    26|| Shared CTA surface | CTA name | Korean translation | Current link | Final state | Notes |
    27|| --- | --- | --- | --- | --- | --- |
    28|| Header CTA | お問い合わせ | 문의하기 | [/contact-us](https://stage.querypie.ai/contact-us) | [/contact-us](https://stage.querypie.ai/contact-us) | Redirects to `https://www.querypie.com/ja/company/contact-us` |
    29|| Header dropdown / Footer column | AIプラットフォーム｜AIP | AI 플랫폼｜AIP | [/services/aip](https://stage.querypie.ai/services/aip) | [/services/aip](https://stage.querypie.ai/services/aip) | Redirects to `https://www.querypie.com/ja/solutions/aip` |
    30|| Header dropdown / Footer column | アクセス制御プラットフォーム｜ACP | 접근 제어 플랫폼｜ACP | [/services/acp](https://stage.querypie.ai/services/acp) | [/services/acp](https://stage.querypie.ai/services/acp) | Redirects to `https://www.querypie.com/ja/solutions/acp` |
    31|| Header dropdown / Footer column | AI専門家伴走支援｜FDE | AI 전문가 밀착 지원｜FDE | [/services/fde](https://stage.querypie.ai/services/fde) | [/services/fde](https://stage.querypie.ai/services/fde) | Redirects to `https://www.querypie.com/ja/solutions/aip/fde-services` |
    32|| Header dropdown / Footer column | 社内業務効率化｜AI Crew | 사내 업무 효율화｜AI Crew | [/solutions/ai-crew](https://stage.querypie.ai/solutions/ai-crew) | [/solutions/ai-crew](https://stage.querypie.ai/solutions/ai-crew) | Local page |
    33|| Header dropdown / Footer column | 自社サービスAI化｜AI Dashi | 자사 서비스 AI화｜AI Dashi | [/solutions/ai-dashi](https://stage.querypie.ai/solutions/ai-dashi) | [/solutions/ai-dashi](https://stage.querypie.ai/solutions/ai-dashi) | Local page |
    34|| Header dropdown | ユースケース | 유스케이스 | [/demo/use-cases](https://stage.querypie.ai/demo/use-cases) | [/demo/use-cases](https://stage.querypie.ai/demo/use-cases) | Redirects to `https://www.querypie.com/ja/features/demo?category=use-cases` |
    35|| Footer column | 活用事例 | 활용 사례 | [/demo/use-cases](https://stage.querypie.ai/demo/use-cases) | [/demo/use-cases](https://stage.querypie.ai/demo/use-cases) | Redirects to `https://www.querypie.com/ja/features/demo?category=use-cases` |
    36|| Header dropdown | AIP機能 | AIP 기능 | [/demo/aip](https://stage.querypie.ai/demo/aip) | [/demo/aip](https://stage.querypie.ai/demo/aip) | Redirects to `https://www.querypie.com/ja/features/demo?category=aip-features` |
    37|| Footer column | AIP 機能 | AIP 기능 | [/demo/aip](https://stage.querypie.ai/demo/aip) | [/demo/aip](https://stage.querypie.ai/demo/aip) | Redirects to `https://www.querypie.com/ja/features/demo?category=aip-features` |
    38|| Header dropdown | ACP機能 | ACP 기능 | [/demo/acp](https://stage.querypie.ai/demo/acp) | [/demo/acp](https://stage.querypie.ai/demo/acp) | Redirects to `https://www.querypie.com/ja/features/demo?category=acp-features` |
    39|| Footer column | ACP 機能 | ACP 기능 | [/demo/acp](https://stage.querypie.ai/demo/acp) | [/demo/acp](https://stage.querypie.ai/demo/acp) | Redirects to `https://www.querypie.com/ja/features/demo?category=acp-features` |
    40|| Header dropdown / Footer column | 全て | 전체 | [/resources](https://stage.querypie.ai/resources) | [/resources](https://stage.querypie.ai/resources) | Redirects to `https://www.querypie.com/ja/features/documentation?category=all` |
    41|| Header dropdown / Footer column | 紹介資料 | 소개 자료 | [/introduction-deck](https://stage.querypie.ai/introduction-deck) | [/introduction-deck](https://stage.querypie.ai/introduction-deck) | Redirects to `https://www.querypie.com/ja/features/documentation?category=introduction-deck` |
    42|| Header dropdown / Footer column | 用語集 | 용어집 | [/glossary](https://stage.querypie.ai/glossary) | [/glossary](https://stage.querypie.ai/glossary) | Redirects to `https://www.querypie.com/ja/features/documentation?category=glossary` |
    43|| Header dropdown / Footer column | マニュアル | 매뉴얼 | [/manuals](https://stage.querypie.ai/manuals) | [/manuals](https://stage.querypie.ai/manuals) | Redirects to `https://www.querypie.com/ja/features/documentation?category=manual` |
    44|| Header dropdown / Footer column | ホワイトペーパー | 화이트페이퍼 | [/whitepapers](https://stage.querypie.ai/whitepapers) | [/whitepapers](https://stage.querypie.ai/whitepapers) | Local page |
    45|| Header dropdown / Footer column | ブログ | 블로그 | [/blog](https://stage.querypie.ai/blog) | [/blog](https://stage.querypie.ai/blog) | Local page |
    46|| Header dropdown | 私たちについて | 회사 소개 | [/about-us](https://stage.querypie.ai/about-us) | [/about-us](https://stage.querypie.ai/about-us) | Redirects to `https://www.querypie.com/ja/company/about-us` |
    47|| Footer column | 会社概要 | 회사 소개 | [/about-us](https://stage.querypie.ai/about-us) | [/about-us](https://stage.querypie.ai/about-us) | Redirects to `https://www.querypie.com/ja/company/about-us` |
    48|| Header dropdown | 認証情報 | 인증 정보 | [/certifications](https://stage.querypie.ai/certifications) | [/certifications](https://stage.querypie.ai/certifications) | Redirects to `https://www.querypie.com/ja/company/certifications` |
    49|| Footer column | 認定・認証 | 인증 및 자격 | [/certifications](https://stage.querypie.ai/certifications) | [/certifications](https://stage.querypie.ai/certifications) | Redirects to `https://www.querypie.com/ja/company/certifications` |
    50|| Header dropdown / Footer column | ニュース | 뉴스 | [/news](https://stage.querypie.ai/news) | [/news](https://stage.querypie.ai/news) | Redirects to `https://www.querypie.com/ja/company/news` |
    51|| Header dropdown / Footer column | お問い合わせ | 문의하기 | [/contact-us](https://stage.querypie.ai/contact-us) | [/contact-us](https://stage.querypie.ai/contact-us) | Redirects to `https://www.querypie.com/ja/company/contact-us` |
    52|| Footer legal | Cookie設定 | 쿠키 설정 | [/cookie-preference](https://stage.querypie.ai/cookie-preference) | [/cookie-preference](https://stage.querypie.ai/cookie-preference) | Redirects to `https://www.querypie.com/ja/cookie-preference` |
    53|| Footer legal | 利用規約 | 이용약관 | [/terms-of-service](https://stage.querypie.ai/terms-of-service) | [/terms-of-service](https://stage.querypie.ai/terms-of-service) | Redirects to `https://www.querypie.com/ja/terms-of-service` |
    54|| Footer legal | プライバシーポリシー | 개인정보 처리방침 | [/privacy-policy](https://stage.querypie.ai/privacy-policy) | [/privacy-policy](https://stage.querypie.ai/privacy-policy) | Redirects to `https://www.querypie.com/ja/privacy-policy` |
    55|| Footer legal | EULA | EULA | [/eula](https://stage.querypie.ai/eula) | [/eula](https://stage.querypie.ai/eula) | Redirects to `https://www.querypie.com/ja/eula` |
    56|
    57|## Floating conversion CTA final state
    58|
    59|`FloatingConversionCta` is a shared component with the default label `導入相談・デモ依頼`.
    60|
    61|| Page using shared floating CTA | Current link | Final state | Notes |
    62|| --- | --- | --- | --- |
    63|| Home (`/`) | [#contact](https://stage.querypie.ai/#contact) | [#contact](https://stage.querypie.ai/#contact) | Shared component instance is still page-anchor based |
    64|| AI Crew (`/solutions/ai-crew`) | [#contact](https://stage.querypie.ai/solutions/ai-crew#contact) | [#contact](https://stage.querypie.ai/solutions/ai-crew#contact) | Shared component instance is still page-anchor based |
    65|| AI Dashi (`/solutions/ai-dashi`) | [#ai-dashi-cta](https://stage.querypie.ai/solutions/ai-dashi#ai-dashi-cta) | [#ai-dashi-cta](https://stage.querypie.ai/solutions/ai-dashi#ai-dashi-cta) | Shared component instance is still page-anchor based |
    66|
    67|## Final summary
    68|
    69|Latest `main` has converged most shared header and footer CTA-like links onto local canonical routes or local redirect endpoints under `stage.querypie.ai` for documentation purposes.
    70|
    71|Final shared CTA pattern by category:
    72|- Local content pages: `/`, `/solutions/ai-crew`, `/solutions/ai-dashi`, `/blog`, `/whitepapers`
    73|- Local redirect endpoints: `/contact-us`, `/services/*`, `/demo/*`, `/resources`, `/introduction-deck`, `/glossary`, `/manuals`, `/about-us`, `/certifications`, `/news`, `/cookie-preference`, `/terms-of-service`, `/privacy-policy`, `/eula`
    74|- Shared floating CTA: still anchor-based per page instance, not yet normalized to `/contact-us`
    75|
    76|## Source files checked
    77|
    78|- `src/components/layout/site-header.tsx`
    79|- `src/components/layout/site-footer.tsx`
    80|- `src/components/layout/floating-conversion-cta.tsx`
    81|- `src/app/page.tsx`
    82|- `src/app/solutions/ai-crew/page.tsx`
    83|- `src/app/solutions/ai-dashi/page.tsx`
    84|- `src/app/services/aip/route.ts`
    85|- `src/app/services/acp/route.ts`
    86|- `src/app/services/fde/route.ts`
    87|- `src/app/demo/use-cases/route.ts`
    88|- `src/app/demo/aip/route.ts`
    89|- `src/app/demo/acp/route.ts`
    90|- `src/app/resources/route.ts`
    91|- `src/app/introduction-deck/route.ts`
    92|- `src/app/glossary/route.ts`
    93|- `src/app/manuals/route.ts`
    94|- `src/app/about-us/route.ts`
    95|- `src/app/certifications/route.ts`
    96|- `src/app/news/route.ts`
    97|- `src/app/contact-us/route.ts`
    98|- `src/app/cookie-preference/route.ts`
    99|- `src/app/terms-of-service/route.ts`
   100|- `src/app/privacy-policy/route.ts`
   101|- `src/app/eula/route.ts`
   102|