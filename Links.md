# Links

## Writing guidelines

- Start from the Sitemap structure and investigate every link or action that points from each page to another page or destination.
- Inspect every element that accepts cursor-driven interaction, including `button`, `a`, and equivalent interactive controls.
- If the UX expands a folded item, label it as `folded item`.
- If the UX rolls or rotates a carousel-style list, label it by that interaction type.
- If an interactive element points to another page, record either the destination URI for internal links or the full URL for external links.
- Treat shared elements such as the GNB, Header, and Footer as separate sections and place them at the beginning of the Links page.
- Under each page section, list only the link or action elements unique to that page’s own content.
- This document is organized based on the current code implementation.

Base URL: https://stage.querypie.ai/

## Common — Header / GNB
- Logo — internal link — https://stage.querypie.ai/
- サービス — folded menu toggle — expands in place; no destination
- - AIプラットフォーム｜AIP — placeholder link — #
- - アクセス制御プラットフォーム｜ACP — placeholder link — #
- - AI専門家伴走支援｜FDE — placeholder link — #
- ソリューション — folded menu toggle — expands in place; no destination
- - 社内業務効率化｜AI Crew — internal link — https://stage.querypie.ai/solutions/ai-crew
- - 自社サービスAI化｜AI Dashi — internal link — https://stage.querypie.ai/solutions/ai-dashi
- デモ — folded menu toggle — expands in place; no destination
- - ユースケース — placeholder link — #
- - AIP機能 — placeholder link — #
- - ACP機能 — placeholder link — #
- リソース — folded menu toggle — expands in place; no destination
- - 紹介資料 — placeholder link — #
- - 用語集 — placeholder link — #
- - マニュアル — placeholder link — #
- - ホワイトペーパー — internal link — https://stage.querypie.ai/whitepaper
- - ブログ — internal link — https://stage.querypie.ai/blog
- - イベント — internal link — https://stage.querypie.ai/events
- 会社情報 — folded menu toggle — expands in place; no destination
- - 私たちについて — placeholder/internal anchor — #
- - 認証情報 — placeholder link — #
- - ニュース — placeholder link — #
- - お問い合わせ — in-page anchor — #contact
- お問い合わせ — in-page anchor CTA — #contact
- Backdrop close — dismiss action — closes open menu; no destination

## Common — Footer
- ソーシャル: LinkedIn — external link — https://kr.linkedin.com/company/querypie-01
- ソーシャル: YouTube — external link — https://www.youtube.com/@querypie
- ソーシャル: X — external link — https://x.com/querypie
- ソーシャル: Facebook — external link — https://www.facebook.com/querypie
- ソーシャル: Instagram — external link — https://www.instagram.com/querypie.ai/
- サービス > AIプラットフォーム｜AIP — placeholder link — #
- サービス > アクセス制御プラットフォーム｜ACP — placeholder link — #
- サービス > AI専門家伴走支援｜FDE — placeholder link — #
- ソリューション > 社内業務効率化｜AI Crew — internal link — https://stage.querypie.ai/solutions/ai-crew
- ソリューション > 自社サービスAI化｜AI Dashi — internal link — https://stage.querypie.ai/solutions/ai-dashi
- デモ > 活用事例 — placeholder link — #
- デモ > AIP 機能 — placeholder link — #
- デモ > ACP 機能 — placeholder link — #
- リソース > 紹介資料 — placeholder link — #
- リソース > 用語集 — placeholder link — #
- リソース > マニュアル — placeholder link — #
- リソース > ホワイトペーパー — internal link — https://stage.querypie.ai/whitepaper
- リソース > ブログ — internal link — https://stage.querypie.ai/blog
- リソース > イベント — internal link — https://stage.querypie.ai/events
- 会社情報 > 会社概要 — placeholder link — #
- 会社情報 > 認定・認証 — placeholder link — #
- 会社情報 > ニュース — placeholder link — #
- 会社情報 > お問い合わせ — placeholder link — #
- Legal > Cookie設定 — placeholder link — #
- Legal > 利用規約 — placeholder link — #
- Legal > プライバシーポリシー — placeholder link — #
- Legal > EULA — placeholder link — #

## Home — /
- 導入相談・デモ依頼 — floating in-page CTA — #contact
- お問い合わせ — hero CTA — #contact
- 資料をダウンロード — hero CTA — #download
- AI Crew card — clickable card / internal link — https://stage.querypie.ai/solutions/ai-crew
- AI Dashi card — clickable card / internal link — https://stage.querypie.ai/solutions/ai-dashi
- Roadmap tab: AI Crew — tab switch — switches content in place; no destination
- Roadmap tab: AI Dashi — tab switch — switches content in place; no destination
- Roadmap link card: 社内業務効率化の進め方を見る — clickable card / internal link — https://stage.querypie.ai/solutions/ai-crew
- Roadmap link card: 自社サービスAI化の進め方を見る — clickable card / internal link — https://stage.querypie.ai/solutions/ai-dashi
- Security CTA — external link — https://trust.querypie.com/
- Whitepaper card: なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか — external link — https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan
- Whitepaper card fold: 目次を見る — folded item — expands in place; no destination
- Whitepaper card: SaaS End or Evolution — external link — https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution
- Whitepaper card fold: 目次を見る — folded item — expands in place; no destination
- Final CTA: デモを依頼 — in-page anchor — #contact
- Final CTA: 資料をダウンロード — in-page anchor — #download
- Final CTA: 導入について相談する — in-page anchor — #contact

## AI Crew — /solutions/ai-crew
- 導入相談・デモ依頼 — floating in-page CTA — #contact
- 業務に合うAI活用を相談する — hero CTA — #contact
- 活用事例を見る — hero CTA — #roles
- ホワイトペーパーを読む — external link — https://www.querypie.ai/ja/features/documentation/white-paper/24/ai-tranformation-japan
- Use case cards — video modal trigger — opens YouTube modal in place; no destination
- Use case tabs inside selected cards — tab switch — switches use-case variant in place; no destination
- Use case detail: SEO analyst — external link — https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst
- Use case detail: Quotation analyze AI agent — external link — https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent
- Use case detail: Quotation AI agent — external link — https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent
- Use case detail: Dev insight AI agent — external link — https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent
- Use case detail: Data analytics agent — external link — https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent
- すべての活用事例を見る — external link — https://www.querypie.ai/ja/features/demo?category=use-cases
- 業務に合うAI活用を相談する — section CTA — #contact
- 進め方を相談する — process CTA — #contact
- 活用事例を見る — process CTA / external link — https://www.querypie.ai/ja/features/demo?category=use-cases
- 業務に合うAI活用を相談する — contact CTA — #contact
- 活用事例を見る — contact CTA / external link — https://www.querypie.ai/ja/features/demo?category=use-cases
- 自社サービスAI化の進め方を見る — internal link — https://stage.querypie.ai/solutions/ai-dashi

## AI Dashi — /solutions/ai-dashi
- 導入相談・デモ依頼 — floating in-page CTA — #ai-dashi-cta
- Hero CTA: 導入相談・デモ依頼 — in-page anchor — #ai-dashi-cta
- Hero CTA: ホワイトペーパー一覧を見る — internal link — https://stage.querypie.ai/whitepaper
- Whitepaper CTA — external link — https://www.querypie.ai/ja/features/documentation/white-paper/30/saas-end-or-evolution
- Final CTA: 今すぐお問い合わせ — internal link — https://stage.querypie.ai/#contact

## Use cases — /demo/use-cases
- Use case cards — video modal trigger — opens YouTube modal in place; no destination
- Use case tabs inside selected cards — tab switch — switches use-case variant in place; no destination
- Use case detail: SEO analyst — external link — https://www.querypie.ai/ja/features/demo/use-cases/29/seo-analyst
- Use case detail: Quotation analyze AI agent — external link — https://www.querypie.ai/ja/features/demo/use-cases/28/quotation-analyze-ai-agent
- Use case detail: Quotation AI agent — external link — https://www.querypie.ai/ja/features/demo/use-cases/27/quotation-ai-agent
- Use case detail: Dev insight AI agent — external link — https://www.querypie.ai/ja/features/demo/use-cases/16/dev-insight-ai-agent
- Use case detail: Data analytics agent — external link — https://www.querypie.ai/ja/features/demo/use-cases/7/data-analytics-agent
- すべての活用事例を見る — external link — https://www.querypie.ai/ja/features/demo?category=use-cases
- 業務に合うAI活用を相談する — in-page anchor — #contact

## Whitepaper index — /whitepaper
- Category: 全て — placeholder link — #
- Category: 紹介資料 — placeholder link — #
- Category: 用語集 — placeholder link — #
- Category: マニュアル — placeholder link — #
- Category: ホワイトペーパー — internal link — https://stage.querypie.ai/whitepaper
- Category: ブログ — internal link — https://stage.querypie.ai/blog
- Category: イベント — internal link — https://stage.querypie.ai/events
- AIエージェント時代のガードレール設計（2026年版）── 前編：思想・設計編 — internal link — https://stage.querypie.ai/posts/whitepaper/wp-001
- コード生成およびAgentic RAGタスクを中心とした特定ドメインのためのLLM比較評価【前編】 — internal link — https://stage.querypie.ai/posts/whitepaper/wp-003
- なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか — internal link — https://stage.querypie.ai/posts/whitepaper/wp-016
- RAG 2.0 セキュリティ – Microsoft・Metaの戦略、QueryPieが繋ぐ — internal link — https://stage.querypie.ai/posts/whitepaper/wp-005
- MCPとAIエージェントが対決：あなたの設計は安全か？ — internal link — https://stage.querypie.ai/posts/whitepaper/wp-006
- コードは止まり、エージェントが動く – AgentSecOpsの時代へ — internal link — https://stage.querypie.ai/posts/whitepaper/wp-007

## Whitepaper — AIエージェント時代のガードレール設計（2026年版）── 前編：思想・設計編
- Page URL: https://stage.querypie.ai/posts/whitepaper/wp-001
- Share buttons: action-only buttons (Facebook / X / LinkedIn / link-copy), no destination URI in current React implementation
- Body links:
  - Gravitee, State of AI Agent Security 2026 → https://www.gravitee.io/blog/state-of-ai-agent-security-2026-report-when-adoption-outpaces-control
  - 後編（実践・導入編） → https://stage.querypie.ai/features/documentation/white-paper/29/ai-agent-guardrails-governance-2026-implementation
  - 日経クロステック, 2025 → https://xtech.nikkei.com/atcl/nxt/column/18/03314/090800004/
  - Deloitte, State of AI in the Enterprise 2026 → https://www.deloitte.com/us/en/what-we-do/capabilities/applied-artificial-intelligence/content/state-of-ai-in-the-enterprise.html
  - TechCrunch, 2026 → https://techcrunch.com/2026/02/26/anthropic-ceo-stands-firm-as-pentagon-deadline-looms/
  - CAIOガイドブック（案） → https://aisi.go.jp/output/output_information/260205/
  - Forbes, 2025 → https://www.forbes.com/sites/markminevich/2025/12/31/agentic-ai-takes-over-11-shocking-2026-predictions/
  - OpenAIが大手コンサルと組む理由：AIエージェントを"安全に現場へ定着"させる境界線設計（2026年版） → https://note.com/querypie/n/n6dbcfbcb5498
  - AIエージェントの81%がセキュリティ未承認で稼働中──企業が今すぐ整備すべき"ガードレール設計"4つの要素 → https://note.com/querypie/n/n7a48063d6938
  - Gravitee, 2026 → https://www.gravitee.io/blog/state-of-ai-agent-security-2026-report-when-adoption-outpaces-control
  - OpenAI「Codex for macOS」登場：複数AIエージェント時代、CxOが決める導入・統制・ROI → https://note.com/querypie/n/n544bbc1442e9
  - AIエージェント時代のガードレール設計──後編：実践・導入編 → https://stage.querypie.ai/features/documentation/white-paper/29/ai-agent-guardrails-governance-2026-implementation
  - QueryPie AIドキュメント → https://stage.querypie.ai/features/documentation
  - QueryPie AIP活用事例 → https://stage.querypie.ai/features/demo?category=use-cases
  - 🚀 QueryPie AIを今すぐ体験する → https://app.querypie.com/
- Related content links:
  - AIアクセス制御の大転換:Guardrailsを越えてMCP-PAMへ！ → https://stage.querypie.ai/posts/whitepaper/wp-013
  - なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか → https://stage.querypie.ai/posts/whitepaper/wp-016
- Sidebar contact CTA: internal link → https://stage.querypie.ai/#contact

## Whitepaper — コード生成およびAgentic RAGタスクを中心とした特定ドメインのためのLLM比較評価【前編】
- Page URL: https://stage.querypie.ai/posts/whitepaper/wp-003
- Share buttons: action-only buttons (Facebook / X / LinkedIn / link-copy), no destination URI in current React implementation
- Body links:
  - 後編 → https://stage.querypie.ai/features/documentation/white-paper/27/llm-evaluation-agentic-rag-part2
  - 🚀 QueryPie AIを今すぐ体験する → https://app.querypie.com/
- Related content links:
  - AIエージェント時代のガードレール設計（2026年版）── 前編：思想・設計編 → https://stage.querypie.ai/posts/whitepaper/wp-001
  - AIアクセス制御の大転換:Guardrailsを越えてMCP-PAMへ！ → https://stage.querypie.ai/posts/whitepaper/wp-013
  - なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか → https://stage.querypie.ai/posts/whitepaper/wp-016
- Sidebar contact CTA: internal link → https://stage.querypie.ai/#contact

## Whitepaper — なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか
- Page URL: https://stage.querypie.ai/posts/whitepaper/wp-016
- Share buttons: action-only buttons (Facebook / X / LinkedIn / link-copy), no destination URI in current React implementation
- Body links:
  - ホワイトペーパーを入手する 🚀 → https://stage.querypie.ai/posts/whitepaper/wp-016-download
- Gated content form: present
- Gated content form submit: form action in place; no navigation destination
- Gated form terms links:
  - 利用規約 → #
  - プライバシーポリシー → #
  - 利用規約 → #
  - プライバシーポリシー → #
- Related content links:
  - AIエージェント時代のガードレール設計（2026年版）── 前編：思想・設計編 → https://stage.querypie.ai/posts/whitepaper/wp-001
  - AIアクセス制御の大転換:Guardrailsを越えてMCP-PAMへ！ → https://stage.querypie.ai/posts/whitepaper/wp-013
  - QueryPie gRPC DAST セキュリティ: ZAP カスタムスクリプトの例 → https://stage.querypie.ai/posts/whitepaper/wp-014
- Sidebar contact CTA: internal link → https://stage.querypie.ai/#contact

## Whitepaper — RAG 2.0 セキュリティ – Microsoft・Metaの戦略、QueryPieが繋ぐ
- Page URL: https://stage.querypie.ai/posts/whitepaper/wp-005
- Share buttons: action-only buttons (Facebook / X / LinkedIn / link-copy), no destination URI in current React implementation
- Body links:
  - 🚀 安全なMCPとAIエージェント運用を、今すぐAI Hubで先取り体験。 → https://app.querypie.com
  - Microsoft, “Design a Secure Multitenant RAG Inferencing Solution – Azure Architecture Center,” Microsoft Learn, 2025. → https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/secure-multitenant-rag
  - Polymer, “Introducing Polymer’s SecureRAG,” Polymer Blog, 2025. → https://www.polymerhq.io/blog/introducing-polymers-securerag-ai-powered-data-security
  - Weaviate, “Multi-Tenancy Vector Search with millions of tenants,” Weaviate Blog, 2023. → https://weaviate.io/blog/multi-tenancy-vector-search
  - Amazon Web Services, “Multi-tenancy in RAG applications in a single Amazon Bedrock knowledge base,” AWS ML Blog, 2024. → https://aws.amazon.com/blogs/machine-learning/multi-tenancy-in-rag-applications-in-a-single-amazon-bedrock-knowledge-base-with-metadata-filtering
  - R. Theja, “Building Multi-Tenancy RAG System with LlamaIndex,” Medium, 2024. → https://medium.com/llamaindex-blog/building-multi-tenancy-rag-system-with-llamaindex-0d6ab4e0c44b
  - QueryPie, “Redefining PAM for the MCP Era,” White Paper, 2025. → https://www.querypie.com/resources/discover/white-paper/15/redefining-pam-for-the-mcp-era
  - QueryPie, “MCP PAM as the Next Step Beyond Guardrails,” White Paper, 2025. → https://www.querypie.com/resources/discover/white-paper/16/next-step-mcp-pam
  - QueryPie, “Uncovering MCP Security,” White Paper, 2025. → https://www.querypie.com/resources/discover/white-paper/18/uncovering-mcp-security
  - QueryPie, “Google Agentspace Gets Things Done—QueryPie MCP PAM Keeps Them Safe,” White Paper, 2025. → https://www.querypie.com/resources/discover/white-paper/19/google-agentspace-vs-querypie-mcp-pam
  - Meta Engineering, “Privacy-aware infrastructure and purpose limitation at Meta,” Meta Engineering Blog, Aug. 27, 2024. → https://engineering.fb.com/2024/08/27/security/privacy-aware-infrastructure-purpose-limitation-meta/
  - Polymer, “Generative AI Security: Preparing for 2025,” Polymer Blog, 2023. → https://www.polymerhq.io/blog/generative-ai-security-preparing-for-2025
  - Microsoft, “Multitenant RAG Security Model,” Azure Architecture Center, 2024. → https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/secure-multitenant-rag
  - LangChain, “Agent and Workflow Cloning Scenarios,” GitHub Docs, 2024. → https://github.com/langchain-ai/langchain
  - Weaviate, “Document Expiry and Vector TTL Policies,” Weaviate Docs, 2023. → https://weaviate.io/developers/weaviate
  - Microsoft Graph Team, “Data, Privacy, and Security for Microsoft 365 Copilot,” Microsoft Learn, 2023. → https://learn.microsoft.com/en-us/copilot/microsoft-365/microsoft-365-copilot-privacy
  - Amazon Web Services, “Create a Generative AI Gateway to allow secure and compliant consumption of foundation models,” AWS Machine Learning Blog, 2023. → https://aws.amazon.com/blogs/machine-learning/create-a-generative-ai-gateway-to-allow-secure-and-compliant-consumption-of-foundation-models/
  - AWS, “Implementing a PDP,” AWS Prescriptive Guidance, 2023. → https://docs.aws.amazon.com/prescriptive-guidance/latest/saas-multitenant-api-access-authorization/pdp.html
  - Microsoft, “Build Microsoft Graph Connectors for 365 Copilot,” Microsoft Learn, 2023. → https://learn.microsoft.com/en-us/microsoft-365-copilot/extensibility/overview-graph-connector
  - Amazon Web Services, “Metadata-based document filtering in OpenSearch,” AWS Docs, 2024. → https://docs.aws.amazon.com/opensearch-service/latest/developerguide/document-level-security.html
  - ... plus 19 additional body links
- Related content links:
  - AIエージェント時代のガードレール設計（2026年版）── 前編：思想・設計編 → https://stage.querypie.ai/posts/whitepaper/wp-001
  - AIアクセス制御の大転換:Guardrailsを越えてMCP-PAMへ！ → https://stage.querypie.ai/posts/whitepaper/wp-013
  - なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか → https://stage.querypie.ai/posts/whitepaper/wp-016
- Sidebar contact CTA: internal link → https://stage.querypie.ai/#contact

## Whitepaper — MCPとAIエージェントが対決：あなたの設計は安全か？
- Page URL: https://stage.querypie.ai/posts/whitepaper/wp-006
- Share buttons: action-only buttons (Facebook / X / LinkedIn / link-copy), no destination URI in current React implementation
- Body links:
  - https://www.linkedin.com/in/rakeshgohel01/ → https://www.linkedin.com/in/rakeshgohel01/
  - 🚀 安全なMCPとAIエージェント運用を、今すぐAI Hubで先取り体験。 → https://app.querypie.com
  - IBM, “Build Trust in AI,” IBM Trustworthy AI Guide, 2023. → https://www.ibm.com/resources/guides/predict/trustworthy-ai/build-trust/
  - K. Park, “Securing AI-Driven Workflows with Model Context Protocol,” QueryPie White Paper, 2025. → https://www.querypie.com/resources/discover/white-paper/18/uncovering-mcp-security
  - Amazon Web Services, “Cedar Policy Language: Developer Guide,” AWS Documentation, 2024. → https://docs.cedarpolicy.com
  - I. Belcic, “What is AutoGPT?,” IBM Think Blog, Apr. 2024. → https://www.ibm.com/think/topics/autogpt
  - National Institute of Standards and Technology (NIST), “SP 800-207: Zero Trust Architecture,” Final Publication, Aug. 2020. → https://csrc.nist.gov/publications/detail/sp/800-207/final
  - T. Hinrichs and B. Bichakjian, “OPA: Policy-based control for cloud-native infrastructure,” Open Policy Agent Documentation, 2023. → https://www.openpolicyagent.org/docs/latest/
  - H. Chase and L. C. G. Rogers, “LangChain: A framework for developing applications with large language models,” arXiv preprint arXiv:2305.14322, May 2023. → https://arxiv.org/abs/2305.14322
  - Google Cloud, “VPC Service Controls Overview,” Google Cloud Documentation, 2023. → https://cloud.google.com/vpc-service-controls
  - M. Allix et al., “Cybersecurity of Large Language Models: A Survey,” in IEEE Access, vol. 11, pp. 116944–116971, 2023. → https://ieeexplore.ieee.org/document/10293079
  - L. Zeng, “Agent-as-a-Gateway pattern in distributed AI systems,” in Proc. 30th Pattern Languages of Programs Conf. (PLoP), Oct. 2023. → https://hillside.net/plop/2023/papers/
  - SuperbCrew, “Convergence Introduces Proxy 1.0: The AI Assistant That Navigates Websites Like a Human and Gets Work Done,” SuperbCrew, Sep. 2023. → https://www.superbcrew.com/convergence-introduces-proxy-1-0-the-ai-assistant-that-navigates-websites-like-a-human-and-gets-work-done/
  - OWASP Foundation, “OWASP Top 10 for Large Language Model Applications,” OWASP, 2023. → https://owasp.org/www-project-top-10-for-large-language-model-applications/
  - K. Park, “Google Agentspace vs. QueryPie MCP PAM: Why Security Still Matters,” QueryPie White Paper, 2025. → https://www.querypie.com/resources/discover/white-paper/19/google-agentspace-vs-querypie-mcp-pam
  - K. Park, “AI Autonomous Access Control: When Agents Make Decisions,” QueryPie White Paper, 2025. → https://www.querypie.com/resources/discover/white-paper/17/ai-autonomous-access-control
  - K. Park, “Next Step: Real-Time Execution Control with MCP PAM,” QueryPie White Paper, 2025. → https://www.querypie.com/resources/discover/white-paper/16/next-step-mcp-pam
  - K. Park, “Redefining PAM for the MCP Era,” QueryPie White Paper, 2025. → https://www.querypie.com/resources/discover/white-paper/15/redefining-pam-for-the-mcp-era
- Related content links:
  - AIエージェント時代のガードレール設計（2026年版）── 前編：思想・設計編 → https://stage.querypie.ai/posts/whitepaper/wp-001
  - AIアクセス制御の大転換:Guardrailsを越えてMCP-PAMへ！ → https://stage.querypie.ai/posts/whitepaper/wp-013
  - なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか → https://stage.querypie.ai/posts/whitepaper/wp-016
- Sidebar contact CTA: internal link → https://stage.querypie.ai/#contact

## Whitepaper — コードは止まり、エージェントが動く – AgentSecOpsの時代へ
- Page URL: https://stage.querypie.ai/posts/whitepaper/wp-007
- Share buttons: action-only buttons (Facebook / X / LinkedIn / link-copy), no destination URI in current React implementation
- Body links:
  - 🚀 安全なMCPとAIエージェント運用を、今すぐAI Hubで先取り体験。 → https://app.querypie.com
  - I. Belcic, "What is AutoGPT?,", IBM, 2023. → https://www.ibm.com/think/topics/autogpt
  - GitHub Docs, "Webhooks," GitHub Developer Guide, 2023. → https://docs.github.com/en/webhooks
  - Anthropic, "Responsible AI Agents and Oversight," Anthropic Research, 2024. → https://www.anthropic.com/research/building-effective-agents
  - Google Cloud, "Introducing the DevSecOps Toolkit," Google Cloud Blog, 2023. → https://cloud.google.com/blog/products/networking/introducing-the-devsecops-toolkit?hl=en
  - HashiCorp Docs, "Govern: Enforce policy controls before provisioning," Terraform by HashiCorp, 2024. → https://developer.hashicorp.com/terraform/intro/phases/govern
  - Amazon Web Services, "Cedar – An Open Source Language for Access Control," AWS News Blog, May 2023. → https://aws.amazon.com/about-aws/whats-new/2023/05/cedar-open-source-language-access-control/?nc1=h_ls
  - T. Moses, "XACML 3.0 Core Specification," OASIS Standard, 2017. → http://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-os-en.html
  - Open Policy Agent, "Rego Language Guide," OPA Official Documentation, 2023. → https://www.openpolicyagent.org/docs/latest/policy-language/
  - Kyverno Project, "Policy Engine for Kubernetes," Kyverno Documentation, 2023. → https://kyverno.io/docs/
  - OWASP, "Top 10 for LLM Applications," OWASP Foundation, 2023. → https://owasp.org/www-project-top-10-for-large-language-model-applications/
  - GitLab Docs, "CI/CD Security Patterns," GitLab Documentation, 2023. → https://docs.gitlab.com/ee/topics/autodevops/
  - Microsoft, "AI Trust and Risk Framework," Microsoft Responsible AI Practices, 2024. → https://www.microsoft.com/en-us/ai/responsible-ai
  - AWS, "Using IAM Policies to Control Access," AWS Identity and Access Management User Guide, 2023. → https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html
  - QueryPie, "Uncovering MCP Security," QueryPie White Paper, 2025. → https://www.querypie.com/resources/discover/white-paper/18/uncovering-mcp-security
  - QueryPie, "Redefining PAM for the MCP Era," QueryPie White Paper, 2025. → https://www.querypie.com/resources/discover/white-paper/15/redefining-pam-for-the-mcp-era
  - QueryPie, "Next-Step MCP PAM Architecture," QueryPie Resource Center, 2025. → https://www.querypie.com/resources/discover/white-paper/16/next-step-mcp-pam
- Related content links:
  - AIエージェント時代のガードレール設計（2026年版）── 前編：思想・設計編 → https://stage.querypie.ai/posts/whitepaper/wp-001
  - AIアクセス制御の大転換:Guardrailsを越えてMCP-PAMへ！ → https://stage.querypie.ai/posts/whitepaper/wp-013
  - なぜ今、日本企業がAIトランスフォーメーションに取り組むべきなのか → https://stage.querypie.ai/posts/whitepaper/wp-016
- Sidebar contact CTA: internal link → https://stage.querypie.ai/#contact

## Events index — /events
- Category: 全て — placeholder link — #
- Category: 紹介資料 — placeholder link — #
- Category: 用語集 — placeholder link — #
- Category: マニュアル — placeholder link — #
- Category: ホワイトペーパー — internal link — https://stage.querypie.ai/whitepaper
- Category: ブログ — internal link — https://stage.querypie.ai/blog
- Category: イベント — internal link — https://stage.querypie.ai/events
- 【ウェビナー】AIエージェント導入の現場から──失敗しない進め方と組織変革のリアル — internal link — https://stage.querypie.ai/posts/event/ev-001
- 【オンラインセミナー】企業AIのセキュリティ設計入門──ゼロトラストとRAGの組み合わせ — internal link — https://stage.querypie.ai/posts/event/ev-002
- 【東京開催】QueryPie AI Summit 2026──AIガバナンスと競争優位の新地平 — internal link — https://stage.querypie.ai/posts/event/ev-003
- 【ハンズオン】AIP×MCP実践ワークショップ──エージェントを30分で動かす — internal link — https://stage.querypie.ai/posts/event/ev-004
- 【ウェビナー録画】SaaSベンダー向けAI出汁活用戦略──自社プロダクトにAIを組み込む方法 — internal link — https://stage.querypie.ai/posts/event/ev-005
- 【大阪開催】関西AI実践ミートアップ Vol.3──現場エンジニアが語るLLMの本音 — internal link — https://stage.querypie.ai/posts/event/ev-006

## Event — 【ウェビナー】AIエージェント導入の現場から──失敗しない進め方と組織変革のリアル
- Page URL: https://stage.querypie.ai/posts/event/ev-001
- Share buttons: action-only buttons (Facebook / X / LinkedIn / link-copy), no destination URI in current React implementation
- Body links: none detected in parsed article body
- Related content links:
  - 【オンラインセミナー】企業AIのセキュリティ設計入門──ゼロトラストとRAGの組み合わせ → https://stage.querypie.ai/posts/event/ev-002
  - 【東京開催】QueryPie AI Summit 2026──AIガバナンスと競争優位の新地平 → https://stage.querypie.ai/posts/event/ev-003
  - 【ハンズオン】AIP×MCP実践ワークショップ──エージェントを30分で動かす → https://stage.querypie.ai/posts/event/ev-004
- Sidebar contact CTA: internal link → https://stage.querypie.ai/#contact

## Event — 【オンラインセミナー】企業AIのセキュリティ設計入門──ゼロトラストとRAGの組み合わせ
- Page URL: https://stage.querypie.ai/posts/event/ev-002
- Share buttons: action-only buttons (Facebook / X / LinkedIn / link-copy), no destination URI in current React implementation
- Body links: none detected in parsed article body
- Related content links:
  - 【ウェビナー】AIエージェント導入の現場から──失敗しない進め方と組織変革のリアル → https://stage.querypie.ai/posts/event/ev-001
  - 【東京開催】QueryPie AI Summit 2026──AIガバナンスと競争優位の新地平 → https://stage.querypie.ai/posts/event/ev-003
  - 【ハンズオン】AIP×MCP実践ワークショップ──エージェントを30分で動かす → https://stage.querypie.ai/posts/event/ev-004
- Sidebar contact CTA: internal link → https://stage.querypie.ai/#contact

## Event — 【東京開催】QueryPie AI Summit 2026──AIガバナンスと競争優位の新地平
- Page URL: https://stage.querypie.ai/posts/event/ev-003
- Share buttons: action-only buttons (Facebook / X / LinkedIn / link-copy), no destination URI in current React implementation
- Body links: none detected in parsed article body
- Related content links:
  - 【オンラインセミナー】企業AIのセキュリティ設計入門──ゼロトラストとRAGの組み合わせ → https://stage.querypie.ai/posts/event/ev-002
  - 【ハンズオン】AIP×MCP実践ワークショップ──エージェントを30分で動かす → https://stage.querypie.ai/posts/event/ev-004
  - 【ウェビナー】AIエージェント導入の現場から──失敗しない進め方と組織変革のリアル → https://stage.querypie.ai/posts/event/ev-001
- Sidebar contact CTA: internal link → https://stage.querypie.ai/#contact

## Event — 【ハンズオン】AIP×MCP実践ワークショップ──エージェントを30分で動かす
- Page URL: https://stage.querypie.ai/posts/event/ev-004
- Share buttons: action-only buttons (Facebook / X / LinkedIn / link-copy), no destination URI in current React implementation
- Body links: none detected in parsed article body
- Related content links:
  - 【東京開催】QueryPie AI Summit 2026──AIガバナンスと競争優位の新地平 → https://stage.querypie.ai/posts/event/ev-003
  - 【ウェビナー録画】SaaSベンダー向けAI出汁活用戦略──自社プロダクトにAIを組み込む方法 → https://stage.querypie.ai/posts/event/ev-005
  - 【オンラインセミナー】企業AIのセキュリティ設計入門──ゼロトラストとRAGの組み合わせ → https://stage.querypie.ai/posts/event/ev-002
- Sidebar contact CTA: internal link → https://stage.querypie.ai/#contact

## Event — 【ウェビナー録画】SaaSベンダー向けAI出汁活用戦略──自社プロダクトにAIを組み込む方法
- Page URL: https://stage.querypie.ai/posts/event/ev-005
- Share buttons: action-only buttons (Facebook / X / LinkedIn / link-copy), no destination URI in current React implementation
- Body links: none detected in parsed article body
- Related content links:
  - 【ハンズオン】AIP×MCP実践ワークショップ──エージェントを30分で動かす → https://stage.querypie.ai/posts/event/ev-004
  - 【大阪開催】関西AI実践ミートアップ Vol.3──現場エンジニアが語るLLMの本音 → https://stage.querypie.ai/posts/event/ev-006
  - 【東京開催】QueryPie AI Summit 2026──AIガバナンスと競争優位の新地平 → https://stage.querypie.ai/posts/event/ev-003
- Sidebar contact CTA: internal link → https://stage.querypie.ai/#contact

## Event — 【大阪開催】関西AI実践ミートアップ Vol.3──現場エンジニアが語るLLMの本音
- Page URL: https://stage.querypie.ai/posts/event/ev-006
- Share buttons: action-only buttons (Facebook / X / LinkedIn / link-copy), no destination URI in current React implementation
- Body links: none detected in parsed article body
- Related content links:
  - 【ウェビナー録画】SaaSベンダー向けAI出汁活用戦略──自社プロダクトにAIを組み込む方法 → https://stage.querypie.ai/posts/event/ev-005
  - 【ハンズオン】AIP×MCP実践ワークショップ──エージェントを30分で動かす → https://stage.querypie.ai/posts/event/ev-004
  - 【東京開催】QueryPie AI Summit 2026──AIガバナンスと競争優位の新地平 → https://stage.querypie.ai/posts/event/ev-003
- Sidebar contact CTA: internal link → https://stage.querypie.ai/#contact

