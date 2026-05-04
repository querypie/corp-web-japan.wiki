# WhitePapers

## Writing guidelines

- Use the latest `origin/main` implementation in the main repository as the source of truth.
- Distinguish three surfaces clearly: the public whitepaper index (`/whitepapers`), the preview/local MDX index (`/t/whitepapers`), and the local canonical detail routes (`/whitepapers/:id/:slug`).
- On current `main`, the public `/whitepapers` index is implemented locally, but its visible cards link to the corresponding `querypie.com/ja` whitepaper URLs, not to the local detail routes.
- On current `main`, the preview `/t/whitepapers` index is implemented locally with `noindex,nofollow`, and its cards use the local MDX-backed detail routes.
- For each visible whitepaper item below, list the local canonical detail route first, then the current public index card link, then the matched `querypie.com/ja` URL. On current `main`, the last two are the same URL for visible records.
- Keep hidden shadow records in a separate section. If a hidden record exists only to redirect one local ID to another local canonical detail route, document that behavior explicitly instead of mixing it into the visible list.
- Preserve markdown link formatting consistently as `[path](url)` or `[title](url)`.

Base URL (corp-web-japan): https://stage.querypie.ai/
Reference site: https://www.querypie.com/ja
Latest main SHA: `9950aeaef4d036ced68d49a286889d91ed807e29`

## Implementation status

- Implemented: yes
- Local whitepaper MDX records on current `main`: 28 total
- Visible whitepaper records: 27
- Hidden shadow redirect records: 1
- Visible gated whitepapers (`gated: true` with the current gating contract): 14
- Public whitepaper index route: `/whitepapers`
- Preview/local whitepaper index route: `/t/whitepapers`
- Local canonical whitepaper detail route: `/whitepapers/:id/:slug`
- Local fallback detail route: `/whitepapers/:id` -> redirects to the canonical slug route, or follows `redirectUrl` when the record is a redirect shadow record
- Detail route metadata currently sets `robots.index = false` and `robots.follow = false` for local whitepaper detail pages
- Preview whitepaper index metadata currently sets `robots.index = false` and `robots.follow = false`
- Public `/whitepapers` index metadata is canonicalized to `/whitepapers` and is exposed from the header, footer, and resource navigation
- `/whitepapers` list cards are built from `src/lib/publications/querypie-ja-whitepaper-links.ts`, so their current hrefs point to `https://www.querypie.com/ja/features/documentation/white-paper/{id}/{slug}`
- `/t/whitepapers` list cards are built from `listWhitepaperPublicationItems()` and therefore point to the local canonical detail routes
- Local detail pages are MDX-backed through `src/content/whitepapers/*.mdx` and rendered by `getWhitepaperPublicationPost()`
- Gated whitepapers use frontmatter `gated: true` plus `<GatingCut />`; local unlock state is tracked with the current gating cookie contract

## Relevant code

- `src/app/whitepapers/page.tsx`
- `src/app/t/whitepapers/page.tsx`
- `src/app/whitepapers/[id]/page.tsx`
- `src/app/whitepapers/[id]/[slug]/page.tsx`
- `src/lib/publications/querypie-ja-whitepaper-links.ts`
- `src/lib/publications/whitepaper-publication-records.ts`
- `src/lib/publications/get-whitepaper-publication-post.ts`
- `src/lib/publications/get-publication-href.ts`
- `src/components/layout/site-header-client.tsx`
- `src/components/layout/site-footer.tsx`
- `src/app/sitemap.ts`

## Current route behavior

- [/whitepapers](https://stage.querypie.ai/whitepapers)
  - Local public index page implemented in `src/app/whitepapers/page.tsx`
  - Metadata title: `ホワイトペーパー | QueryPie AI`
  - Metadata description: `AI Staff に関する資料や導入検討向けホワイトペーパーをまとめたページです。`
  - Body title shown in the shared resource page: `ホワイトペーパー`
  - Visible cards currently link to the corresponding `querypie.com/ja` whitepaper URLs, not to local detail routes
- [/t/whitepapers](https://stage.querypie.ai/t/whitepapers)
  - Local preview/local-MDX index implemented in `src/app/t/whitepapers/page.tsx`
  - Metadata title: `ホワイトペーパー | QueryPie AI`
  - Metadata canonical: `/t/whitepapers`
  - Metadata robots: `noindex,nofollow`
  - Visible cards currently link to the local canonical whitepaper detail routes
- [/whitepapers/:id](https://stage.querypie.ai/whitepapers/24)
  - Implemented as a local redirect/fallback entry route
  - If the record has `redirectUrl`, this route redirects there
  - Otherwise it redirects to `/whitepapers/:id/:slug`
- [/whitepapers/:id/:slug](https://stage.querypie.ai/whitepapers/24/ai-transformation-japan)
  - Local canonical MDX-backed detail route
  - If the incoming slug does not match the record slug, the route redirects to the canonical slug URL
  - If the record has `redirectUrl`, the route redirects there instead of rendering local content
  - Detail metadata currently uses the absolute canonical local route and sets `robots.index = false`, `robots.follow = false`

## Visible whitepaper inventory on current `main`

## SaaSの終焉か、進化か 〜AIエージェント時代にSaaS企業が取るべき戦略〜
- Local canonical detail: [/whitepapers/30/saas-end-or-evolution](https://stage.querypie.ai/whitepapers/30/saas-end-or-evolution)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/30/saas-end-or-evolution](https://www.querypie.com/ja/features/documentation/white-paper/30/saas-end-or-evolution)
- Date label on current record: `2026年3月12日`
- Gated on current local MDX route: yes

## AIエージェント時代のガードレール設計（2026年版）── 後編：実践・導入編
- Local canonical detail: [/whitepapers/29/ai-agent-guardrails-governance-2026-implementation](https://stage.querypie.ai/whitepapers/29/ai-agent-guardrails-governance-2026-implementation)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/29/ai-agent-guardrails-governance-2026-implementation](https://www.querypie.com/ja/features/documentation/white-paper/29/ai-agent-guardrails-governance-2026-implementation)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/29/ai-agent-guardrails-governance-2026-implementation](https://www.querypie.com/ja/features/documentation/white-paper/29/ai-agent-guardrails-governance-2026-implementation)
- Date label on current record: `2026年2月27日`
- Gated on current local MDX route: no

## AIエージェント時代のガードレール設計（2026年版）── 前編：思想・設計編
- Local canonical detail: [/whitepapers/28/ai-agent-guardrails-governance-2026](https://stage.querypie.ai/whitepapers/28/ai-agent-guardrails-governance-2026)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026](https://www.querypie.com/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026](https://www.querypie.com/ja/features/documentation/white-paper/28/ai-agent-guardrails-governance-2026)
- Date label on current record: `2026年2月27日`
- Gated on current local MDX route: no

## コード生成およびAgentic RAGタスクを中心とした特定ドメインのためのLLM比較評価【後編】
- Local canonical detail: [/whitepapers/27/llm-evaluation-agentic-rag-part2](https://stage.querypie.ai/whitepapers/27/llm-evaluation-agentic-rag-part2)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/27/llm-evaluation-agentic-rag-part2](https://www.querypie.com/ja/features/documentation/white-paper/27/llm-evaluation-agentic-rag-part2)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/27/llm-evaluation-agentic-rag-part2](https://www.querypie.com/ja/features/documentation/white-paper/27/llm-evaluation-agentic-rag-part2)
- Date label on current record: `2026年2月13日`
- Gated on current local MDX route: no

## コード生成およびAgentic RAGタスクを中心とした特定ドメインのためのLLM比較評価【前編】
- Local canonical detail: [/whitepapers/26/llm-evaluation-agentic-rag-part1](https://stage.querypie.ai/whitepapers/26/llm-evaluation-agentic-rag-part1)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/26/llm-evaluation-agentic-rag-part1](https://www.querypie.com/ja/features/documentation/white-paper/26/llm-evaluation-agentic-rag-part1)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/26/llm-evaluation-agentic-rag-part1](https://www.querypie.com/ja/features/documentation/white-paper/26/llm-evaluation-agentic-rag-part1)
- Date label on current record: `2026年2月13日`
- Gated on current local MDX route: no

## なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか
- Local canonical detail: [/whitepapers/24/ai-transformation-japan](https://stage.querypie.ai/whitepapers/24/ai-transformation-japan)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/24/ai-transformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-transformation-japan)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/24/ai-transformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-transformation-japan)
- Date label on current record: `2025年11月17日`
- Gated on current local MDX route: yes

## RAG 2.0 セキュリティ – Microsoft・Metaの戦略、QueryPieが繋ぐ
- Local canonical detail: [/whitepapers/23/rag-security-querypie-builds-the-bridge](https://stage.querypie.ai/whitepapers/23/rag-security-querypie-builds-the-bridge)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/23/rag-security-querypie-builds-the-bridge](https://www.querypie.com/ja/features/documentation/white-paper/23/rag-security-querypie-builds-the-bridge)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/23/rag-security-querypie-builds-the-bridge](https://www.querypie.com/ja/features/documentation/white-paper/23/rag-security-querypie-builds-the-bridge)
- Date label on current record: `2025年5月28日`
- Gated on current local MDX route: no

## MCPとAIエージェントが対決：あなたの設計は安全か？
- Local canonical detail: [/whitepapers/22/your-architect-vs-ai-agents](https://stage.querypie.ai/whitepapers/22/your-architect-vs-ai-agents)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/22/your-architect-vs-ai-agents](https://www.querypie.com/ja/features/documentation/white-paper/22/your-architect-vs-ai-agents)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/22/your-architect-vs-ai-agents](https://www.querypie.com/ja/features/documentation/white-paper/22/your-architect-vs-ai-agents)
- Date label on current record: `2025年5月21日`
- Gated on current local MDX route: no

## コードは止まり、エージェントが動く – AgentSecOpsの時代へ
- Local canonical detail: [/whitepapers/21/welcome-to-the-age-of-agentsecops](https://stage.querypie.ai/whitepapers/21/welcome-to-the-age-of-agentsecops)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops](https://www.querypie.com/ja/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops](https://www.querypie.com/ja/features/documentation/white-paper/21/welcome-to-the-age-of-agentsecops)
- Date label on current record: `2025年5月13日`
- Gated on current local MDX route: no

## MCPを超えてMCPSへ：エンタープライズAIのためのセキュアプロトコルの必要性
- Local canonical detail: [/whitepapers/20/beyond-mcp-to-mcps](https://stage.querypie.ai/whitepapers/20/beyond-mcp-to-mcps)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/20/beyond-mcp-to-mcps](https://www.querypie.com/ja/features/documentation/white-paper/20/beyond-mcp-to-mcps)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/20/beyond-mcp-to-mcps](https://www.querypie.com/ja/features/documentation/white-paper/20/beyond-mcp-to-mcps)
- Date label on current record: `2025年4月30日`
- Gated on current local MDX route: no

## Google Agentspaceで業務を効率化 - QueryPie MCP PAMで安全を確保
- Local canonical detail: [/whitepapers/19/google-agentspace-vs-querypie-mcp-pam](https://stage.querypie.ai/whitepapers/19/google-agentspace-vs-querypie-mcp-pam)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/19/google-agentspace-vs-querypie-mcp-pam](https://www.querypie.com/ja/features/documentation/white-paper/19/google-agentspace-vs-querypie-mcp-pam)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/19/google-agentspace-vs-querypie-mcp-pam](https://www.querypie.com/ja/features/documentation/white-paper/19/google-agentspace-vs-querypie-mcp-pam)
- Date label on current record: `2025年4月22日`
- Gated on current local MDX route: no

## MCPセキュリティ評価：文献調査によるMCPセキュリティ脅威の特定と脆弱性分析
- Local canonical detail: [/whitepapers/18/uncovering-mcp-security](https://stage.querypie.ai/whitepapers/18/uncovering-mcp-security)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/18/uncovering-mcp-security](https://www.querypie.com/ja/features/documentation/white-paper/18/uncovering-mcp-security)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/18/uncovering-mcp-security](https://www.querypie.com/ja/features/documentation/white-paper/18/uncovering-mcp-security)
- Date label on current record: `2025年4月23日`
- Gated on current local MDX route: no

## AIは自動運転が可能に - であれば、AIが自らを保護できないのか？自律型アクセス制御のご紹介
- Local canonical detail: [/whitepapers/17/ai-autonomous-access-control](https://stage.querypie.ai/whitepapers/17/ai-autonomous-access-control)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/17/ai-autonomous-access-control](https://www.querypie.com/ja/features/documentation/white-paper/17/ai-autonomous-access-control)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/17/ai-autonomous-access-control](https://www.querypie.com/ja/features/documentation/white-paper/17/ai-autonomous-access-control)
- Date label on current record: `2025年4月14日`
- Gated on current local MDX route: no

## AIアクセス制御の大転換:Guardrailsを越えてMCP-PAMへ！
- Local canonical detail: [/whitepapers/16/next-step-mcp-pam](https://stage.querypie.ai/whitepapers/16/next-step-mcp-pam)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/16/next-step-mcp-pam](https://www.querypie.com/ja/features/documentation/white-paper/16/next-step-mcp-pam)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/16/next-step-mcp-pam](https://www.querypie.com/ja/features/documentation/white-paper/16/next-step-mcp-pam)
- Date label on current record: `2025年4月10日`
- Gated on current local MDX route: no

## MCP(Model Context Protocol)時代のPAM(Privileged Access Management)を再定義する。
- Local canonical detail: [/whitepapers/15/redefining-pam-for-the-mcp-era](https://stage.querypie.ai/whitepapers/15/redefining-pam-for-the-mcp-era)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/15/redefining-pam-for-the-mcp-era](https://www.querypie.com/ja/features/documentation/white-paper/15/redefining-pam-for-the-mcp-era)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/15/redefining-pam-for-the-mcp-era](https://www.querypie.com/ja/features/documentation/white-paper/15/redefining-pam-for-the-mcp-era)
- Date label on current record: `2025年4月8日`
- Gated on current local MDX route: no

## QueryPie gRPC DAST セキュリティ: ZAP カスタムスクリプトの例
- Local canonical detail: [/whitepapers/12/querypie-grpc-dast-security](https://stage.querypie.ai/whitepapers/12/querypie-grpc-dast-security)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/12/querypie-grpc-dast-security](https://www.querypie.com/ja/features/documentation/white-paper/12/querypie-grpc-dast-security)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/12/querypie-grpc-dast-security](https://www.querypie.com/ja/features/documentation/white-paper/12/querypie-grpc-dast-security)
- Date label on current record: `2025年2月6日`
- Gated on current local MDX route: yes

## 大規模監査ログの効率的な保存と管理（OVEN）
- Local canonical detail: [/whitepapers/11/efficient-audit-log-management](https://stage.querypie.ai/whitepapers/11/efficient-audit-log-management)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/11/efficient-audit-log-management](https://www.querypie.com/ja/features/documentation/white-paper/11/efficient-audit-log-management)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/11/efficient-audit-log-management](https://www.querypie.com/ja/features/documentation/white-paper/11/efficient-audit-log-management)
- Date label on current record: `2025年1月23日`
- Gated on current local MDX route: yes

## 開発速度と安定性の向上が証明されたQueryPieのDevSecOpsパイプライン
- Local canonical detail: [/whitepapers/10/querypie-devsecops-pipeline](https://stage.querypie.ai/whitepapers/10/querypie-devsecops-pipeline)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/10/querypie-devsecops-pipeline](https://www.querypie.com/ja/features/documentation/white-paper/10/querypie-devsecops-pipeline)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/10/querypie-devsecops-pipeline](https://www.querypie.com/ja/features/documentation/white-paper/10/querypie-devsecops-pipeline)
- Date label on current record: `2024年11月22日`
- Gated on current local MDX route: yes

## QueryPieが示す新しいペネトレーションテスト基準
- Local canonical detail: [/whitepapers/9/penetration-testing-standard](https://stage.querypie.ai/whitepapers/9/penetration-testing-standard)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/9/penetration-testing-standard](https://www.querypie.com/ja/features/documentation/white-paper/9/penetration-testing-standard)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/9/penetration-testing-standard](https://www.querypie.com/ja/features/documentation/white-paper/9/penetration-testing-standard)
- Date label on current record: `2024年11月22日`
- Gated on current local MDX route: yes

## 安全なログイントークン管理、フロントエンドの必須戦略
- Local canonical detail: [/whitepapers/8/secure-login-token-management](https://stage.querypie.ai/whitepapers/8/secure-login-token-management)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/8/secure-login-token-management](https://www.querypie.com/ja/features/documentation/white-paper/8/secure-login-token-management)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/8/secure-login-token-management](https://www.querypie.com/ja/features/documentation/white-paper/8/secure-login-token-management)
- Date label on current record: `2024年11月22日`
- Gated on current local MDX route: yes

## Policy as Code（PaC）アプローチによるセキュリティ管理の革新
- Local canonical detail: [/whitepapers/7/pac-policy-as-code](https://stage.querypie.ai/whitepapers/7/pac-policy-as-code)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/7/pac-policy-as-code](https://www.querypie.com/ja/features/documentation/white-paper/7/pac-policy-as-code)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/7/pac-policy-as-code](https://www.querypie.com/ja/features/documentation/white-paper/7/pac-policy-as-code)
- Date label on current record: `2024年11月22日`
- Gated on current local MDX route: yes

## Kubernetesクラスターの安全な運用のためのアクセス制御
- Local canonical detail: [/whitepapers/6/kubernetes-access-control](https://stage.querypie.ai/whitepapers/6/kubernetes-access-control)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/6/kubernetes-access-control](https://www.querypie.com/ja/features/documentation/white-paper/6/kubernetes-access-control)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/6/kubernetes-access-control](https://www.querypie.com/ja/features/documentation/white-paper/6/kubernetes-access-control)
- Date label on current record: `2024年11月22日`
- Gated on current local MDX route: yes

## 実行プロセス追跡方式によるコマンド回避の根本的なブロック
- Local canonical detail: [/whitepapers/5/preventing-command-bypass](https://stage.querypie.ai/whitepapers/5/preventing-command-bypass)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/5/preventing-command-bypass](https://www.querypie.com/ja/features/documentation/white-paper/5/preventing-command-bypass)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/5/preventing-command-bypass](https://www.querypie.com/ja/features/documentation/white-paper/5/preventing-command-bypass)
- Date label on current record: `2024年11月22日`
- Gated on current local MDX route: yes

## トランザクションレス、完璧なCDC（Change Data Capture）システム構築法
- Local canonical detail: [/whitepapers/4/transaction-free-change-data-capture-system](https://stage.querypie.ai/whitepapers/4/transaction-free-change-data-capture-system)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/4/transaction-free-change-data-capture-system](https://www.querypie.com/ja/features/documentation/white-paper/4/transaction-free-change-data-capture-system)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/4/transaction-free-change-data-capture-system](https://www.querypie.com/ja/features/documentation/white-paper/4/transaction-free-change-data-capture-system)
- Date label on current record: `2024年11月22日`
- Gated on current local MDX route: yes

## さまざまなベンダーのSQL解析のためのコア技術、QSI（Query Structural Interface）
- Local canonical detail: [/whitepapers/3/parsing-sql-query-structural-interface](https://stage.querypie.ai/whitepapers/3/parsing-sql-query-structural-interface)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/3/parsing-sql-query-structural-interface](https://www.querypie.com/ja/features/documentation/white-paper/3/parsing-sql-query-structural-interface)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/3/parsing-sql-query-structural-interface](https://www.querypie.com/ja/features/documentation/white-paper/3/parsing-sql-query-structural-interface)
- Date label on current record: `2024年11月22日`
- Gated on current local MDX route: yes

## SSHプロキシ構造によるシェルネイティブコマンド制御
- Local canonical detail: [/whitepapers/2/shell-native-command-control-ssh-proxy-architecture](https://stage.querypie.ai/whitepapers/2/shell-native-command-control-ssh-proxy-architecture)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/2/shell-native-command-control-ssh-proxy-architecture](https://www.querypie.com/ja/features/documentation/white-paper/2/shell-native-command-control-ssh-proxy-architecture)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/2/shell-native-command-control-ssh-proxy-architecture](https://www.querypie.com/ja/features/documentation/white-paper/2/shell-native-command-control-ssh-proxy-architecture)
- Date label on current record: `2024年11月22日`
- Gated on current local MDX route: yes

## AI による個人情報の識別と分析改善
- Local canonical detail: [/whitepapers/1/personal-data-identification-analysis-ai](https://stage.querypie.ai/whitepapers/1/personal-data-identification-analysis-ai)
- Current `/whitepapers` card link: [/ja/features/documentation/white-paper/1/personal-data-identification-analysis-ai](https://www.querypie.com/ja/features/documentation/white-paper/1/personal-data-identification-analysis-ai)
- `querypie.com/ja` equivalent: [/ja/features/documentation/white-paper/1/personal-data-identification-analysis-ai](https://www.querypie.com/ja/features/documentation/white-paper/1/personal-data-identification-analysis-ai)
- Date label on current record: `2024年11月22日`
- Gated on current local MDX route: yes

## Hidden shadow redirect records

## なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか (shadow record `25`)
- Hidden from visible lists: `yes`
- Local hidden detail route: [/whitepapers/25/ai-transformation-japan](https://stage.querypie.ai/whitepapers/25/ai-transformation-japan)
- Redirect target on current `main`: [/whitepapers/24/ai-transformation-japan](https://stage.querypie.ai/whitepapers/24/ai-transformation-japan)
- Purpose: preserve a local ID-based entry route while redirecting to the canonical visible Japan whitepaper record
- There is no separate visible public `/whitepapers` card for record `25` on current `main`
- The effective upstream-facing equivalent content is the visible record `24`: [/ja/features/documentation/white-paper/24/ai-transformation-japan](https://www.querypie.com/ja/features/documentation/white-paper/24/ai-transformation-japan)

## Source-of-truth notes

- The authoritative local whitepaper corpus is `src/content/whitepapers/*.mdx`.
- The public `/whitepapers` page is local, but its card hrefs are intentionally upstream `querypie.com/ja` links on current `main`.
- The local MDX-backed whitepaper detail flow already exists separately under `/whitepapers/:id/:slug`.
- Because the local detail routes are currently `noindex,nofollow`, this page should not describe them as the current SEO-indexed public equivalent of the upstream Japan whitepaper pages.
- When this implementation changes in the future, update the route-behavior section first, then the per-item inventory.
