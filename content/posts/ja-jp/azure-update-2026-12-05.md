Title: Azure Update (2026/11/18 - 2026/12/03)
Date: 2026-12-05
Slug: azure-update-2026-12-05
Lang: ja-jp
Category: notebook
Tags: ai-machine-learning, analytics, application-gateway, azure, azure-ai-content-safety, azure-blob-storage, azure-database-for-mysql, azure-database-for-postgresql, azure-databricks, azure-files, azure-firewall, azure-front-door, azure-functions, azure-kubernetes-service-aks, azure-monitor, azure-site-recovery, azure-sql-database, azure-updates, compute, containers, databases, devops, hybrid-multicloud, internet-of-things, management-and-governance, microsoft-foundry, migration, networking, security, storage, virtual-machines, virtual-network, web-application-firewall
Summary: 2026年11月18日〜12月3日の Azure Update まとめ。GA 17件、パブリックプレビュー 27件、リタイア 3件、その他 3件の計50件。

2026年11月18日〜12月3日の Azure Update のまとめです。

| 分類 | 件数 |
| --- | --- |
| GA (一般提供) | 17 |
| パブリックプレビュー | 27 |
| リタイア | 3 |
| その他 | 3 |
| **合計** | **50** |

## GA (一般提供)

- **Generally Available: Configure server information exposure in Azure Application Gateway**[^1]
    - Azure Application Gateway now lets you disable gateway-identifying information in the Server HTTP response header and default error pages. This capability gives customers greater control over the...

- **Generally Available: Azure Database for MySQL Flexible Server in India South Central**[^2]
    - Azure Database for MySQL Flexible Server is now generally available in the new India South Central Azure region. Customers in India get a new in-country region to place managed MySQL workloads closer...

- **Generally Available: Support for Up to Four Geo-Replicas with Hyperscale**[^3]
    - Azure SQL Database Hyperscale now supports up to four geo-replicas to provide more flexibility for disaster recovery, regional scale-out, and migration scenarios. Learn more .

- **Generally Available: Major Version Upgrade Validation for 8.0 to 8.4 – Azure Database for MySQL**[^4]
    - Adds validation to major version upgrades from MySQL 8.0 to 8.4 so problems are caught before the upgrade starts, not during it. The checks look for things 8.4 no longer supports, such as removed or...

- **Generally Available: Azure Site Recovery support for zonal disaster recovery for Ultra disks**[^5]
    - Azure Site Recovery now supports Zone-to-Zone Disaster Recovery (Zonal DR) for Azure Ultra disks. Customers can protect performance-intensive virtual machines across Availability Zones against zonal...

- **Generally Available: Use Azure Storage permissions in Azure AI Search and Foundry IQ**[^6]
    - Azure AI Search and Foundry IQ in Microsoft Foundry can use supported Azure Storage permissions to control access to search results. Once configured, search applications and AI agents return content...

- **Public Preview: Style and instruction control for HD V3 voices in Azure Speech in Foundry Tools**[^7]
    - Azure Speech in Foundry Tools provides HD V3 voices with style and instruction control in public preview. Use supported controls to shape voice delivery for voice agents, narration, and other speech...

- **Generally Available: Agent insights in Microsoft Foundry**[^8]
    - In Microsoft Foundry, insights analyze agent traces to surface recurring patterns and group related issues. Review an insight and its supporting traces to investigate common failures and decide what...

- **Generally Available: Files knowledge source for Foundry IQ**[^9]
    - Upload files directly to a managed knowledge source in Foundry IQ. Foundry IQ processes and indexes the files for retrieval through a knowledge base, so you don't need to provision a storage account...

- **Generally Available: Model router now supports the Responses API protocol in Microsoft Foundry**[^10]
    - Model router in Microsoft Foundry now supports the Responses API protocol in general availability on both resource and project endpoints. Set model to your model router deployment name to add...

- **Generally Available: Deploy hosted agents from your own container registry in Foundry Toolkit for VS Code**[^11]
    - Foundry Toolkit for Visual Studio Code now deploys hosted agents from prebuilt images in customer-managed container registries, including registries other than Azure Container Registry. Choose the...

- **Generally Available: Wildcard domain support in Azure Firewall network rules**[^12]
    - Wildcard domain support in Azure Firewall network rules is now generally available. This capability enables customers to use wildcard patterns, such as *.contoso.com, when defining FQDN-based network...

- **Generally Available: WAF Insights for Azure Application Gateway**[^13]
    - WAF Insights for Azure Application Gateway Web Application Firewall (WAF) is now generally available. WAF Insights is a built-in experience in the WAF policy that brings WAF logs and metrics together...

- **Generally Available: WAF Insights for Azure Front Door**[^14]
    - WAF Insights is now generally available for Azure Front Door Web Application Firewall (WAF). WAF Insights is a built-in experience in the WAF policy that brings WAF logs and metrics together in...

- **Generally Available: Governance policy guidance in Foundry Canvas and VS Code**[^15]
    - Microsoft Foundry governance guidance is now available in Foundry Canvas and the Foundry Toolkit for Visual Studio Code. As developers build agents, both experiences surface relevant policies for...

- **Generally Available: Azure Cobalt 200 Arm-based Dpsv7, Dplsv7, Epsv7, Mpsv4, and Lpsv5-series Virtual Machines**[^16]
    - The general purpose Dpsv7 and Dplsv7, memory-optimized Epsv7, high-memory Mpsv4, and dense storage Lpsv5 VMs are now generally available. These virtual machines deliver significant enhancements over...

- **Generally Available: Soft delete in Azure Compute Gallery**[^17]
    - Soft delete in Azure Compute Gallery is now generally available, so you can recover image versions that were deleted by accident. You can set a retention period of 7 to 365 days. During retention,...

## パブリックプレビュー

- **Public Preview: Managed At-Scale OpenTelemetry Data Collection using Azure Monitor pipeline**[^18]
    - Managed collection of OpenTelemetry (OTel) data at scale is now available in public preview in Azure Monitor pipeline. OpenTelemetry gives teams a common standard for instrumentation, but collecting...

- **Public Preview: Shared capacity in Azure Virtual Network routing appliance**[^19]
    - Shared capacity for Azure Virtual Network routing appliance is now available in public preview, enabling customers to share provisioned network bandwidth across multiple routing appliances within the...

- **Public Preview: PITR Immutability**[^20]
    - PITR Immutability enhances data protection in Azure Database for PostgreSQL by preventing point-in-time recovery backups from being deleted or modified during the configured retention period, helping...

- **Public Preview: IPv6 support for Azure Storage**[^21]
    - Azure Storage now supports IPv6 in public preview in all public Azure regions. You can publish dedicated IPv6 endpoints for your storage accounts, so IPv6-capable applications and devices can connect...

- **Public Preview: ECMP Nexthop**[^22]
    - Equal-Cost Multi-Path (ECMP) routing for Azure Virtual Network is now available in public preview, enabling customers to distribute traffic across multiple network appliances using a single...

- **Public Preview: Optimize agents from insights in Foundry Agent Service**[^23]
    - Optimization from insights is in public preview in Foundry Agent Service. In the Foundry portal, start from an eligible insight in a prompt-agent trace to generate and evaluate candidate changes to...

- **Public Preview: Govern MCP tools with your own gateway in Microsoft Foundry Agent Service**[^24]
    - In public preview, Microsoft Foundry Agent Service lets you route MCP tool traffic through existing AI Gateway or Azure API Management endpoints that your organization manages. Configure the MCP...

- **Public Preview: Azure Developer CLI extension for Azure Document Intelligence and Content Understanding in Foundry Tools**[^25]
    - Within Microsoft Foundry, use azd ai cu commands to analyze documents with Azure Document Intelligence and Content Understanding in Foundry Tools. The extension for Azure Developer CLI ( azd ) can...

- **Public Preview: Cost controls for model and agent spending in Microsoft Foundry**[^26]
    - Within Microsoft Foundry, cost controls set a spending or token budget for a Foundry resource or project. When usage reaches a threshold that you set, a cost control sends an alert through Azure...

- **Public Preview: Central governance of hosted-agent outbound domains in Foundry Agent Service**[^27]
    - Administrators can use Azure Policy to govern outbound destinations for hosted agents in Foundry Agent Service. Agent authors configure and attach a compliant egress policy before creating an agent...

- **Public Preview: Enterprise Knowledge Graph in Foundry IQ**[^28]
    - Foundry IQ adds Enterprise Knowledge Graph as a knowledge source for questions that depend on relationships across your content. During indexing, it extracts entities and relationships from...

- **Public Preview: Updated Guardrails experience in Microsoft Foundry**[^29]
    - In Microsoft Foundry, Guardrails helps developers configure runtime safety controls for agents, including classifiers, deterministic rules, and LLM-based judges. When an administrator policy requires...

- **Public Preview: IQ Retriever Zero in Foundry IQ**[^30]
    - Foundry IQ can use an iterative retrieval model to break complex questions into focused searches. The model reviews search results and searches again when needed, within a configured budget, then...

- **Public Preview: Human annotation for agent evaluations in Microsoft Foundry**[^31]
    - Human annotation for agent evaluations is in public preview in Microsoft Foundry, as announced in the Microsoft IQ launch blog . Reviewers can add ratings, tags, comments, and expected outputs to...

- **Public Preview: Call model router without a deployment in Microsoft Foundry**[^32]
    - Microsoft Foundry now lets you use model router without deploying it first. In a region that supports model router, set model to auto in a Responses or Chat Completions request to your Foundry...

- **Public Preview: Use the Messages API with model router in Microsoft Foundry**[^33]
    - Model router in Microsoft Foundry supports the Messages API in public preview. Messages-based applications and coding tools can use automatic model selection while keeping the Anthropic request and...

- **Public Preview: Use your model deployments with model router in Microsoft Foundry**[^34]
    - Model router in Microsoft Foundry can use your existing model deployments to serve routed requests, in public preview. This helps you use capacity you already have while model router selects a model...

- **Public Preview: Use model router with AI Gateway**[^35]
    - Automatic model selection in AI Gateway uses model router from Microsoft Foundry to rank the models behind a model alias for each request. The gateway combines that ranking with the alias's...

- **Public Preview: Azure Database for PostgreSQL enhanced Burstable tier (Basv2)**[^36]
    - Enhanced Burstable tier (Basv2) builds on the existing burstable model with improved performance predictability and more efficient burst utilization, delivering a better cost-performance balance. Now...

- **Public Preview: Microsoft Copilot harness support in Foundry Toolkit for VS Code**[^37]
    - Agent Builder in Microsoft Foundry Toolkit for Visual Studio Code supports prompt agents that use the Microsoft Copilot harness in public preview. Developers can configure tools and skills, edit...

- **Public Preview: Programmed Training in Microsoft Foundry**[^38]
    - Programmed Training, an API for building your own post-training loop over open-weight models, is available in public preview in Microsoft Foundry. Access is available by request through the preview...

- **Public Preview: Multi-turn evaluation in Microsoft Foundry**[^39]
    - Multi-turn evaluation is now in public preview in Microsoft Foundry. You can assess complete agent conversations against your quality standards, not only individual responses. A response can look...

- **Public Preview: Azure Firewall for Containers**[^40]
    - Azure Firewall for Containers extends Azure Firewall protection to containerized workloads, providing a centralized approach to securing network traffic for container environments. Customers can use...

- **Public Preview: PostgreSQL 19 on Azure Database for PostgreSQL**[^41]
    - You can now try PostgreSQL 19 in public preview on Azure Database for PostgreSQL – Flexible Server in the East Asia region. With this preview, you can provision new PostgreSQL 19 servers through the...

- **Public Preview: Zone resilience for Azure VMs**[^42]
    - Zone resilience for Azure VMs, now in public preview, lets you recover an eligible zonal VM in another availability zone in the same region, retaining the existing VM resource and configuration. ZRS...

- **Public Preview: Database Agent for Azure Database for PostgreSQL**[^43]
    - Database Agent helps you detect, understand, and respond to database health and performance issues more quickly in Azure Database for PostgreSQL. It proactively monitors database health to identify...

- **Public Preview: AI bot ruleset for Azure Front Door Premium WAF**[^44]
    - Announcing the public preview of the AI bot ruleset for Azure Web Application Firewall (WAF) on Azure Front Door Premium. AI crawlers and agents visit your site for different reasons, and you may...

## リタイア

- **Retirement: Support for Java 8, 11 and 17 in Azure Functions ends on September 1, 2027**[^45]
    - Support for Java 8, 11 and 17 on Azure Functions is ending on September 1, 2027. Your apps that are hosted on Azure Functions will continue to run, but security updates will no longer be available,...

- **Retirement: Azure AI Content Safety selected features will be retired on April 30, 2027**[^46]
    - The following Azure AI Content Safety preview capabilities will retire on April 30, 2027: Analyze Multimodal Custom categories (rapid), including text and image Connected containers for Text, Image,...

- **Retirement: Support for Azure Functions OpenAI Extension ends on April 20, 2027**[^47]
    - Support for Azure Functions OpenAI extension will end on April 20, 2027. Please migrate to OpenAI, Microsoft Foundry, or Azure AI Search SDKs directly, depending on your scenario, by that date. Until...

## その他

- **Announcing: Azure File Sync in Australia Central, Australia Central 2, Austria East, Chile Central, Denmark East and Mexico Central**[^48]
    - Azure File Sync enables seamless tiering of data from on-premises Windows Servers to Azure Files for hybrid use cases and simplified migration. It also enables you to leverage the performance,...

- **Announcing: Multiparty private offers in Microsoft Marketplace expands to Malaysia and Saudi Arabia**[^49]
    - Multiparty private offers give Microsoft partners a way to procure third-party cloud and AI solutions for customers through Marketplace. Software companies can expand into new markets by working with...

- **Announcing: The new Azure Databricks on Azure Government is now in Beta**[^50]
    - A new Azure Databricks environment is now available in Beta on Microsoft Azure Government. It brings the modern data and AI platform from global Azure to U.S. public sector agencies and their...

[^1]: Generally Available: Configure server information exposure in Azure Application Gateway, https://azure.microsoft.com/ja-jp/updates/v2/582734
[^2]: Generally Available: Azure Database for MySQL Flexible Server in India South Central, https://azure.microsoft.com/ja-jp/updates/v2/582081
[^3]: Generally Available: Support for Up to Four Geo-Replicas with Hyperscale, https://azure.microsoft.com/ja-jp/updates/v2/582195
[^4]: Generally Available: Major Version Upgrade Validation for 8.0 to 8.4 – Azure Database for MySQL, https://azure.microsoft.com/ja-jp/updates/v2/582067
[^5]: Generally Available: Azure Site Recovery support for zonal disaster recovery for Ultra disks, https://azure.microsoft.com/ja-jp/updates/v2/582171
[^6]: Generally Available: Use Azure Storage permissions in Azure AI Search and Foundry IQ, https://azure.microsoft.com/ja-jp/updates/v2/581303
[^7]: Public Preview: Style and instruction control for HD V3 voices in Azure Speech in Foundry Tools, https://azure.microsoft.com/ja-jp/updates/v2/581353
[^8]: Generally Available: Agent insights in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581363
[^9]: Generally Available: Files knowledge source for Foundry IQ, https://azure.microsoft.com/ja-jp/updates/v2/581368
[^10]: Generally Available: Model router now supports the Responses API protocol in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581393
[^11]: Generally Available: Deploy hosted agents from your own container registry in Foundry Toolkit for VS Code, https://azure.microsoft.com/ja-jp/updates/v2/581478
[^12]: Generally Available: Wildcard domain support in Azure Firewall network rules, https://azure.microsoft.com/ja-jp/updates/v2/582030
[^13]: Generally Available: WAF Insights for Azure Application Gateway, https://azure.microsoft.com/ja-jp/updates/v2/579280
[^14]: Generally Available: WAF Insights for Azure Front Door, https://azure.microsoft.com/ja-jp/updates/v2/579285
[^15]: Generally Available: Governance policy guidance in Foundry Canvas and VS Code, https://azure.microsoft.com/ja-jp/updates/v2/581463
[^16]: Generally Available: Azure Cobalt 200 Arm-based Dpsv7, Dplsv7, Epsv7, Mpsv4, and Lpsv5-series Virtual Machines, https://azure.microsoft.com/ja-jp/updates/v2/564451
[^17]: Generally Available: Soft delete in Azure Compute Gallery, https://azure.microsoft.com/ja-jp/updates/v2/581907
[^18]: Public Preview: Managed At-Scale OpenTelemetry Data Collection using Azure Monitor pipeline, https://azure.microsoft.com/ja-jp/updates/v2/582683
[^19]: Public Preview: Shared capacity in Azure Virtual Network routing appliance, https://azure.microsoft.com/ja-jp/updates/v2/582395
[^20]: Public Preview: PITR Immutability, https://azure.microsoft.com/ja-jp/updates/v2/582185
[^21]: Public Preview: IPv6 support for Azure Storage, https://azure.microsoft.com/ja-jp/updates/v2/582247
[^22]: Public Preview: ECMP Nexthop, https://azure.microsoft.com/ja-jp/updates/v2/582326
[^23]: Public Preview: Optimize agents from insights in Foundry Agent Service, https://azure.microsoft.com/ja-jp/updates/v2/581483
[^24]: Public Preview: Govern MCP tools with your own gateway in Microsoft Foundry Agent Service, https://azure.microsoft.com/ja-jp/updates/v2/581498
[^25]: Public Preview: Azure Developer CLI extension for Azure Document Intelligence and Content Understanding in Foundry Tools, https://azure.microsoft.com/ja-jp/updates/v2/581318
[^26]: Public Preview: Cost controls for model and agent spending in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581323
[^27]: Public Preview: Central governance of hosted-agent outbound domains in Foundry Agent Service, https://azure.microsoft.com/ja-jp/updates/v2/581328
[^28]: Public Preview: Enterprise Knowledge Graph in Foundry IQ, https://azure.microsoft.com/ja-jp/updates/v2/581333
[^29]: Public Preview: Updated Guardrails experience in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581338
[^30]: Public Preview: IQ Retriever Zero in Foundry IQ, https://azure.microsoft.com/ja-jp/updates/v2/581343
[^31]: Public Preview: Human annotation for agent evaluations in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581358
[^32]: Public Preview: Call model router without a deployment in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581378
[^33]: Public Preview: Use the Messages API with model router in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581383
[^34]: Public Preview: Use your model deployments with model router in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581388
[^35]: Public Preview: Use model router with AI Gateway, https://azure.microsoft.com/ja-jp/updates/v2/581398
[^36]: Public Preview: Azure Database for PostgreSQL enhanced Burstable tier (Basv2), https://azure.microsoft.com/ja-jp/updates/v2/574535
[^37]: Public Preview: Microsoft Copilot harness support in Foundry Toolkit for VS Code, https://azure.microsoft.com/ja-jp/updates/v2/581468
[^38]: Public Preview: Programmed Training in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581713
[^39]: Public Preview: Multi-turn evaluation in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581746
[^40]: Public Preview: Azure Firewall for Containers, https://azure.microsoft.com/ja-jp/updates/v2/581963
[^41]: Public Preview: PostgreSQL 19 on Azure Database for PostgreSQL, https://azure.microsoft.com/ja-jp/updates/v2/574587
[^42]: Public Preview: Zone resilience for Azure VMs, https://azure.microsoft.com/ja-jp/updates/v2/581254
[^43]: Public Preview: Database Agent for Azure Database for PostgreSQL, https://azure.microsoft.com/ja-jp/updates/v2/579579
[^44]: Public Preview: AI bot ruleset for Azure Front Door Premium WAF, https://azure.microsoft.com/ja-jp/updates/v2/581604
[^45]: Retirement: Support for Java 8, 11 and 17 in Azure Functions ends on September 1, 2027, https://azure.microsoft.com/ja-jp/updates/v2/568586
[^46]: Retirement: Azure AI Content Safety selected features will be retired on April 30, 2027, https://azure.microsoft.com/ja-jp/updates/v2/577474
[^47]: Retirement: Support for Azure Functions OpenAI Extension ends on April 20, 2027, https://azure.microsoft.com/ja-jp/updates/v2/579952
[^48]: Announcing: Azure File Sync in Australia Central, Australia Central 2, Austria East, Chile Central, Denmark East and Mexico Central, https://azure.microsoft.com/ja-jp/updates/v2/582307
[^49]: Announcing: Multiparty private offers in Microsoft Marketplace expands to Malaysia and Saudi Arabia, https://azure.microsoft.com/ja-jp/updates/v2/580700
[^50]: Announcing: The new Azure Databricks on Azure Government is now in Beta, https://azure.microsoft.com/ja-jp/updates/v2/581645
