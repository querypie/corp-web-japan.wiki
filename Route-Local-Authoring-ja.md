# Route-Local Authoring (JA)

## 目的

この文書は、`corp-web-japan` における `route-local authoring` の意味を latest `origin/main` の実装基準で再整理し、日本サイト移行範囲のうち、まだ残っている **非MDX public page authoring / rollout** 作業だけを別途追跡するための基準文書です。

中心となる問いは次の1つです。

- `corp-web-japan` で、まだ public local page として仕上げる必要がある非MDXページは何か？

この文書はサイト全体の migration dashboard ではありません。すでに別の publication / MDX 体系で管理されているコンテンツ系統は意図的に除外します。

## 基準 snapshot

- 対象 repository: `querypie/corp-web-japan`
- latest `origin/main`: `558a679ab8e22be5e07d6ee8d75e3b975e1a4235`
- commit time: `2026-05-18 01:07:44 +0900`
- commit title: `fix: route legacy content redirects to local pages (#573)`
- 確認基準 URL: [https://stage.querypie.ai/](https://stage.querypie.ai/)
- 参照サイト: [https://www.querypie.com/ja](https://www.querypie.com/ja)

今回の判定は、古い wiki 記述や過去 PR の状態ではなく、latest `origin/main` tree を基準にしています。

## この文書でいう route-local authoring

この repository での `route-local authoring` は次を意味します。

- `src/app/**/page.tsx` が、ユーザーに見える実際の copy と page composition を直接所有する。
- 主要な section order が route file の中で直接見える。
- reviewer が route file を最初に開いたとき、ページの主要メッセージと流れを理解できる。
- `src/components/sections/**` は UI 構造、style、interaction、再利用可能な presentation primitive を担当する。
- ページの意味を隠す巨大な content registry、data blob、wrapper/orchestrator layer は必要に応じて減らす。

目的は、すべてを route file に入れることではありません。目的は、ページの意味を route file から読めるようにし、実装詳細は section component に残すことです。

## 現在の repository reference docs

latest main には、この pattern を説明する developer-facing docs と example docs があります。

- `docs/route-local-refactoring-for-developers.md`
- `docs/route-local-refactoring-for-developers.ko.md`
- `docs/route-local-refactoring-examples.md`
- `docs/route-local-refactoring-examples.ko.md`
- `docs/static-page-route-local-authoring.md`
- `docs/code-location-conventions.md`
- `.agents/skills/static-page-route-local-authoring/SKILL.md`

関連する page-family / adjacent guidance もあります。

- `docs/company-page-layout-contract.md`
- `docs/legal-mdx-refactoring-rules.md`
- `docs/route-aligned-mdx-authoring-for-developers.md`
- `docs/route-aligned-mdx-authoring-for-developers.ko.md`
- `docs/browser-render-parity-comparison.md`
- `.agents/skills/browser-render-parity-comparison/SKILL.md`

MDX collection inventory docs もあります。

- `docs/mdx-collection-inventory.md`
- `docs/mdx-collection-inventory.ko.md`

これらの MDX inventory docs は隣接参考資料としては有用ですが、該当 publication/content family はこの文書の非MDX route-local backlog scope の外です。

latest main で現在の基準 route として参照できる代表ファイルは次のとおりです。

- `src/app/page.tsx`
- `src/app/about-us/page.tsx`
- `src/app/certifications/page.tsx`
- `src/app/contact-us/page.tsx`
- `src/app/cookie-preference/page.tsx`
- `src/app/eula/page.tsx`
- `src/app/privacy-policy/page.tsx`
- `src/app/terms-of-service/page.tsx`
- `src/app/platforms/aip/page.tsx`
- `src/app/platforms/acp/page.tsx`
- `src/app/platforms/acp/database-access-controller/page.tsx`
- `src/app/plans/aip/page.tsx`
- `src/app/plans/acp/page.tsx`
- `src/app/services/fde/page.tsx`

## 明示的な除外範囲

この文書は、非MDX static/service/policy/company page authoring tracker です。したがって、次の content family はこの backlog に入れません。

- Blog
- Whitepapers
- News
- Events / webinars
- Use cases
- AIP demo
- ACP demo
- Introduction deck
- Glossary
- Manuals
- Resources hub と resource publication detail pages

これらの family は、`src/content/**` と publication/resource loader を使用する別の MDX/publication migration track で扱います。

また、次のものも通常の route-local authoring 対象ではありません。

- `src/app/api/**`
- `src/app/internal/**`
- `src/app/[...missing]/page.tsx`
- helper redirect route そのもの
- launch-gated internal verification pages

## latest main 基準の現在実装 summary

### すでに public local page として定着した非MDXページ

latest main では、次の routes はすでに public local page です。

- [`/`](https://stage.querypie.ai/)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)
- [`/about-us`](https://stage.querypie.ai/about-us)
- [`/certifications`](https://stage.querypie.ai/certifications)
- [`/contact-us`](https://stage.querypie.ai/contact-us)
- [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)
- [`/eula`](https://stage.querypie.ai/eula)
- [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)
- [`/privacy-policy/:slug`](https://stage.querypie.ai/privacy-policy/2026-01-15)
- [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
- [`/platforms/aip`](https://stage.querypie.ai/platforms/aip)
- [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations)
- [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm)
- [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway)
- [`/platforms/acp`](https://stage.querypie.ai/platforms/acp)
- [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations)
- [`/platforms/acp/database-access-controller`](https://stage.querypie.ai/platforms/acp/database-access-controller)
- [`/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/platforms/acp/kubernetes-access-controller)
- [`/platforms/acp/system-access-controller`](https://stage.querypie.ai/platforms/acp/system-access-controller)
- [`/platforms/acp/web-access-controller`](https://stage.querypie.ai/platforms/acp/web-access-controller)
- [`/plans`](https://stage.querypie.ai/plans)
- [`/plans/aip`](https://stage.querypie.ai/plans/aip)
- [`/plans/acp`](https://stage.querypie.ai/plans/acp)
- [`/services/fde`](https://stage.querypie.ai/services/fde)

重要な latest-main 基準点は次のとおりです。

- `/cookie-preference` は `/t/cookie-preference` preview-only page ではなく、public `page.tsx` route です。
- `/eula` と `/terms-of-service` は public route であり、route-adjacent `content.mdx` を使用します。
- `/privacy-policy` と `/privacy-policy/:slug` も public route であり、`src/content/privacy-policy/*.mdx` version records を使用します。
- `/privacy-policy` と `/terms-of-service` は public local page ですが、`src/app/sitemap.ts` はこれらを意図的な noindex page としてコメントし、sitemap から除外しています。
- `/contact-us` は単なる redirect ではなく、`/contact-us/submit` を含む実際の local page + submit flow を持っています。
- `src/app/sitemap.ts` には `/cookie-preference`, `/eula`, `/plans`, `/plans/aip`, `/plans/acp`, `/platforms/aip`, `/platforms/aip/integrations`, `/platforms/acp`, `/platforms/acp/integrations`, ACP child pages, `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway`, `/services/fde` などが含まれています。

### public replacement decision が残っている非MDXページ

latest main では、主要な public replacement blocker はありません。

- `/services/aip` は local `/platforms/aip` に 307 redirect します。
- `/platform/ai/aihub` は local `/platforms/aip` に 307 redirect します。
- `/platform/ai/aip` は local `/platforms/aip` に 307 redirect します。
- `/services/acp` は local `/platforms/acp` に 307 redirect します。
- `/company` は local `/about-us` に 307 redirect します。
- `/company/news` と `/ja/company/news` は local `/news` に 307 redirect します。

### まだ standalone 非MDX local page がない項目

次は migration blocker ではなく、route-policy または scope-decision 項目です。

- `key-values` — latest main に standalone local page はありませんが、`/platforms/aip` の value-card section は live `/ja/key-values` と同じ content を含んでいます。別途 `/key-values` alias/redirect を置くかどうかは long-tail compatibility として判断すれば十分です。
- `/pricing/calculator` — 現在は `notFound()` helper page であり、public pricing implementation ではありません。

## 非MDX public page inventory

| Page family | latest main の local 状態 | 現在状態 | 次の段階 |
| --- | --- | --- | --- |
| Home | [`/`](https://stage.querypie.ai/) | migrated | route-local reference として維持 |
| AI Crew solution | [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew) | migrated | 特定 section が意味ある構造をまだ隠す場合のみ cleanup |
| AI Dashi solution | [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi) | migrated | section primitive boundary が必要な場合のみ cleanup |
| About Us | [`/about-us`](https://stage.querypie.ai/about-us), `/company` → `/about-us` | migrated | company-page reference として維持 |
| Certifications | [`/certifications`](https://stage.querypie.ai/certifications) | migrated | company-page layout contract を維持 |
| Contact Us | [`/contact-us`](https://stage.querypie.ai/contact-us), `/contact-us/submit` | migrated | local form + submit-flow contract を維持 |
| Cookie preference | [`/cookie-preference`](https://stage.querypie.ai/cookie-preference) | migrated | consent/settings interaction contract を維持 |
| EULA | [`/eula`](https://stage.querypie.ai/eula) with `src/app/eula/content.mdx` | migrated | legal document route-local MDX contract を維持 |
| Privacy Policy | [`/privacy-policy`](https://stage.querypie.ai/privacy-policy), [`/privacy-policy/:slug`](https://stage.querypie.ai/privacy-policy/2026-01-15), `src/content/privacy-policy/*.mdx` | migrated | public noindex legal-page policy を維持 |
| Terms of Service | [`/terms-of-service`](https://stage.querypie.ai/terms-of-service) with `src/app/terms-of-service/content.mdx` | migrated | public noindex legal-page policy を維持 |
| AIP platform main | public [`/platforms/aip`](https://stage.querypie.ai/platforms/aip), legacy redirects `/services/aip`, `/platform/ai/aihub`, `/platform/ai/aip` → `/platforms/aip` | migrated | public local route と sitemap entry を維持 |
| AIP integrations | public [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations) | migrated | public local route と sitemap entry を維持 |
| AIP usage-based LLM | public [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm), legacy redirect [`/platform/ai/aip/usage-based-llm`](https://stage.querypie.ai/platform/ai/aip/usage-based-llm) | migrated | public local route と sitemap entry を維持 |
| AIP MCP gateway | public [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway), legacy redirect [`/platform/ai/aip/mcp-gateway`](https://stage.querypie.ai/platform/ai/aip/mcp-gateway) | migrated | public local route と sitemap entry を維持 |
| ACP platform main | public [`/platforms/acp`](https://stage.querypie.ai/platforms/acp), local redirect [`/services/acp`](https://stage.querypie.ai/services/acp) | migrated | public local route と sitemap entry を維持 |
| ACP integrations | public [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations) | migrated | public local route と sitemap entry を維持 |
| ACP DAC | public [`/platforms/acp/database-access-controller`](https://stage.querypie.ai/platforms/acp/database-access-controller), legacy redirect [`/platform/security/database-access-controller`](https://stage.querypie.ai/platform/security/database-access-controller) | migrated | public local route と sitemap entry を維持 |
| ACP KAC | public [`/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/platforms/acp/kubernetes-access-controller), legacy redirect [`/platform/security/kubernetes-access-controller`](https://stage.querypie.ai/platform/security/kubernetes-access-controller) | migrated | public local route と sitemap entry を維持 |
| ACP SAC | public [`/platforms/acp/system-access-controller`](https://stage.querypie.ai/platforms/acp/system-access-controller), legacy redirect [`/platform/security/system-access-controller`](https://stage.querypie.ai/platform/security/system-access-controller) | migrated | public local route と sitemap entry を維持 |
| ACP WAC | public [`/platforms/acp/web-access-controller`](https://stage.querypie.ai/platforms/acp/web-access-controller), legacy redirect [`/platform/security/web-access-controller`](https://stage.querypie.ai/platform/security/web-access-controller) | migrated | public local route と sitemap entry を維持 |
| Plans / pricing | public [`/plans`](https://stage.querypie.ai/plans), [`/plans/aip`](https://stage.querypie.ai/plans/aip), [`/plans/acp`](https://stage.querypie.ai/plans/acp); `/pricing` は `/plans` に redirect, `/pricing/calculator` は `notFound()` helper page | migrated | public local route と sitemap entry を維持 |
| FDE service | public [`/services/fde`](https://stage.querypie.ai/services/fde), legacy redirect [`/platform/ai/aip/fde-services`](https://stage.querypie.ai/platform/ai/aip/fde-services) | migrated | public local route と sitemap entry を維持 |
| Key values | standalone local page なし; `/platforms/aip` value section で covered | optional route-policy decision | exact legacy endpoint を保存するかどうかだけ判断 |

## Route-local authoring 評価結果

評価基準:

- `High`: route が主要 copy、CTA intent、section order、page composition を直接示し、section module は UI primitive / layout / interaction に集中する。
- `Medium`: route が基本 copy を所有しているが、大きな data blob、generated catalog、圧縮された helper contract によって reviewer がページの意味を読み取りにくい。
- `Scope decision`: public local page または local counterpart scope の決定がまだ必要であり、authoring score だけでは次の作業を決めにくい。
- `N/A`: この文書の非MDX route-local page 評価対象ではない、または local page がまだない。

| Page family | route-local authoring 評価 | 根拠 |
| --- | --- | --- |
| Home | High | `src/app/page.tsx` が hero, solution choices, roadmap, platform requirements, security, whitepaper, final CTA flow を直接構成する。 |
| AI Crew solution | High | `src/app/solutions/ai-crew/page.tsx` が主要 section copy と order を route で直接示し、section files は UI primitive と interaction を担当する。 |
| AI Dashi solution | High | `src/app/solutions/ai-dashi/page.tsx` が release flow, risk, support, enterprise-ready などの主要 narrative を route-local JSX で保持する。 |
| About Us | High | company page primitive は UI のみを担当し、timeline / leadership / location copy は route の JSX composition として読める。 |
| Certifications | High | certification page copy と card data が route にあり、shared company/certification section module は rendering shell を担当する。 |
| Contact Us | High | `src/app/contact-us/page.tsx` が page intro と form composition を所有し、form implementation は section module に分離されている。 |
| Cookie preference | High | route が legal-style intro と preference list composition を所有し、toggle state は client section module に隔離されている。 |
| EULA | High | route-adjacent `content.mdx` が document body を所有し、`page.tsx` は metadata と legal document shell を薄く接続する。 |
| Privacy Policy | High | versioned MDX records が document body を所有し、route は latest alias, version canonical, metadata, document shell を担当する。 |
| Terms of Service | High | route-adjacent `content.mdx` frontmatter/body が document content を所有し、route は legal shell 接続に集中する。 |
| AIP platform main | High | `/platforms/aip` route が platform narrative と CTA composition を直接示し、AIP section module は layout primitive を担当する。 |
| AIP integrations | High | route が hero, category catalog, product catalog, filtering entrypoint を所有し、shared integration section module は filter/grid UI を担当する。 |
| AIP usage-based LLM | High | route が page copy と feature composition を直接所有し、section module は rendering primitive と media layout を担当する。 |
| AIP MCP gateway | High | route が MCP gateway copy, media, feature composition を所有し、section module は UI primitive を担当する。 |
| ACP platform main | High | route が ACP narrative と feature browser composition を所有し、interactive browser state は dedicated client section module に隔離されている。 |
| ACP integrations | High | route が integration catalog と section composition を直接所有し、catalog data も通常の TypeScript object literals として整理されている。 |
| FDE service | High | route が FDE service copy と section composition を直接所有し、section module は page-specific layout primitive に集中する。 |
| ACP DAC | High | `/platforms/acp/database-access-controller` public route は route-authored JSX と ACP static primitives を使用する。 |
| ACP KAC | High | `/platforms/acp/kubernetes-access-controller` public route は route-authored JSX と ACP static primitives を使用する。 |
| ACP SAC | High | `/platforms/acp/system-access-controller` public route は route-authored JSX と ACP static primitives を使用する。 |
| ACP WAC | High | `/platforms/acp/web-access-controller` public route は route-authored JSX と ACP static primitives を使用する。 |
| Plans / pricing | High | `/plans/aip` と `/plans/acp` は pricing cards と comparison composition を route-local JSX で保持し、`/plans` は default AIP view と legacy query redirect を担当する。 |
| Key values | N/A / Scope decision | standalone local page はなく、現在は `/platforms/aip` value section で covered 状態。exact endpoint を保存するかどうかだけが決定事項。 |

## 現在の優先順位

latest main 基準では、残っている public replacement blocker はありません。したがって優先順位は次のように縮小されます。

1. `key-values` exact legacy URL を保存するかどうかを決定
   - content 自体は `/platforms/aip` value section で covered です。
   - 別途 `/key-values` alias/redirect を置くかどうかは long-tail compatibility 観点でのみ判断すれば十分です。
2. その他の long-tail compatibility redirect は、実際の 404 や誤った target が確認された場合のみ整理する

## 現在の route-local reference

次の public local page は、現在の repo における良い reference です。

- [`/`](https://stage.querypie.ai/)
- [`/about-us`](https://stage.querypie.ai/about-us)
- [`/cookie-preference`](https://stage.querypie.ai/cookie-preference)
- [`/eula`](https://stage.querypie.ai/eula)
- [`/privacy-policy`](https://stage.querypie.ai/privacy-policy)
- [`/terms-of-service`](https://stage.querypie.ai/terms-of-service)
- [`/platforms/aip`](https://stage.querypie.ai/platforms/aip)
- [`/platforms/aip/integrations`](https://stage.querypie.ai/platforms/aip/integrations)
- [`/platforms/aip/usage-based-llm`](https://stage.querypie.ai/platforms/aip/usage-based-llm)
- [`/platforms/aip/mcp-gateway`](https://stage.querypie.ai/platforms/aip/mcp-gateway)
- [`/platforms/acp`](https://stage.querypie.ai/platforms/acp)
- [`/platforms/acp/integrations`](https://stage.querypie.ai/platforms/acp/integrations)
- [`/platforms/acp/database-access-controller`](https://stage.querypie.ai/platforms/acp/database-access-controller)
- [`/platforms/acp/kubernetes-access-controller`](https://stage.querypie.ai/platforms/acp/kubernetes-access-controller)
- [`/platforms/acp/system-access-controller`](https://stage.querypie.ai/platforms/acp/system-access-controller)
- [`/platforms/acp/web-access-controller`](https://stage.querypie.ai/platforms/acp/web-access-controller)
- [`/plans`](https://stage.querypie.ai/plans)
- [`/plans/aip`](https://stage.querypie.ai/plans/aip)
- [`/plans/acp`](https://stage.querypie.ai/plans/acp)
- [`/services/fde`](https://stage.querypie.ai/services/fde)
- [`/solutions/ai-crew`](https://stage.querypie.ai/solutions/ai-crew)
- [`/solutions/ai-dashi`](https://stage.querypie.ai/solutions/ai-dashi)

これらの routes は、route が authored copy と composition を所有し、section file は styling、layout primitive、media、interaction を担当する方向性を示しています。

ただし、legal / company / platform / pricing family を同じ primitive family に統合しません。route-local authoring 原則は共有しますが、各 page family の UI、interaction、document-body contract は別々に扱います。

## 古い wiki 記述で修正すべき latest-main 基準点

- `/cookie-preference`, `/eula`, `/privacy-policy`, `/terms-of-service` を preview-only または upstream redirect-only と説明してはいけません。latest main では public local page です。
- `/privacy-policy` と `/terms-of-service` が sitemap にないことを migration gap と説明してはいけません。latest main はこの2つの legal page を intentional noindex として文書化し、sitemap から除外しています。
- `/about-us`, `/certifications` を preview-only と説明してはいけません。public local page です。
- `/company` と `/company/news` を upstream-only と説明してはいけません。それぞれ local `/about-us`, `/news` に redirect します。
- AIP/ACP landing page を `/t/platforms/aip`, `/t/platforms/acp` preview-only と説明してはいけません。latest main は `/platforms/aip`, `/platforms/acp` public local pages を使用します。
- `/services/aip`, `/platform/ai/aihub`, `/platform/ai/aip` を upstream redirect blocker と説明してはいけません。latest main ではすべて local `/platforms/aip` に redirect します。
- AIP integrations と ACP integrations を preview-only または route-decision 状態と説明してはいけません。latest main は `/platforms/aip/integrations`, `/platforms/acp/integrations` public local pages を使用します。
- FDE を `/t/services/fde` preview-only または upstream redirect-only と説明してはいけません。latest main は `/services/fde` public local page を使用します。
- ACP child pages を preview-only, not yet migrated, upstream redirect-only と説明してはいけません。latest main には `/platforms/acp/*` public local pages があり、public `/platform/security/*` routes は該当 canonical routes に redirect します。
- plans/pricing を preview-only または scope decision と説明してはいけません。latest main には `/plans`, `/plans/aip`, `/plans/acp` public local pages があり、`/pricing` は `/plans` に redirect します。
- AIP usage-based LLM と MCP gateway をまだ `/t/platforms/aip/*` preview-only page と説明してはいけません。latest main では `/platforms/aip/usage-based-llm`, `/platforms/aip/mcp-gateway` が indexable public local page であり、legacy `/platform/ai/aip/*` paths は該当 public local route に redirect します。
- document-style publication family を route-local authoring backlog として扱ってはいけません。その scope は MDX/publication track です。
- MDX collection inventory docs がこの文書の scope を変えるものとして扱ってはいけません。それらの docs は、この文書が除外している publication/content track を説明します。
- 削除済みの legacy `/posts/**` route を、残っている public migration candidate のように扱ってはいけません。
- legal, company, platform/service, pricing page を1つの generic primitive family に統合してはいけません。route-local authoring 原則は共有しますが、それぞれの UI と interaction contract は異なります。

## 結論

`Route-Local Authoring` は、現在では狭義の非MDX page authoring および public rollout tracker として読むべきです。

latest main では、主要 reference page、company page、legal/policy pages、contact flow、AIP/ACP/FDE platform-service public pages、AIP/ACP integrations/child public pages、plans/pricing public pages、developer guidance が、意図した model により近づいています。古い文書で残作業として分類していた legal/cookie pages、AIP landing/integrations、ACP landing/integrations/child pages、FDE、plans/pricing、`/services/aip`、`/platform/ai/aihub` は、public local page または local redirect route として整理済みです。

残っている作業は主に、`key-values` exact legacy URL を別個の local alias/redirect として保存するかどうかの optional route-policy decision です。

## Related pages

- [Route-Local-Authoring](Route-Local-Authoring)
- [Route-Local-Authoring-ko](Route-Local-Authoring-ko)
- [Route-Local-Authoring-ja](Route-Local-Authoring-ja)
- [Website-Migration-Plan](Website-Migration-Plan)
- [Website-Migration-Plan-ko](Website-Migration-Plan-ko)
- [Website-Migration-Plan-ja](Website-Migration-Plan-ja)
