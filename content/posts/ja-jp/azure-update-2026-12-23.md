Title: Azure Update (2026/11/21 - 2026/12/21)
Date: 2026-12-23
Slug: azure-update-2026-12-23
Lang: ja-jp
Category: notebook
Tags: ai-machine-learning, analytics, app-service, application-gateway, azure, azure-ai-content-safety, azure-blob-storage, azure-database-for-mysql, azure-database-for-postgresql, azure-databricks, azure-files, azure-firewall, azure-front-door, azure-functions, azure-horizondb, azure-monitor, azure-private-link, azure-site-recovery, azure-sql-database, azure-updates, compute, containers, databases, devops, hybrid-multicloud, internet-of-things, management-and-governance, microsoft-foundry, migration, mobile, networking, security, storage, virtual-network, web, web-application-firewall
Summary: 2026年11月21日〜12月21日の Azure Update まとめ。GA 25件、パブリックプレビュー 22件、リタイア 2件、その他 1件の計50件。

2026年11月21日〜12月21日の Azure Update のまとめです。

| 分類 | 件数 |
| --- | --- |
| GA (一般提供) | 25 |
| パブリックプレビュー | 22 |
| リタイア | 2 |
| その他 | 1 |
| **合計** | **50** |

## GA (一般提供)

- **Generally Available: Vector data type support in mssql-python**[^1]
    - mssql-python 1.20.0 adds native support for the SQL Server vector data type, including float32 and float16 vectors, bulk copy, and Arrow. Python applications can read and write embeddings natively...

- **Generally Available: Vector data type support in tedious for Node.js**[^2]
    - The tedious driver for Node.js now supports the SQL Server vector data type. Applications can send vector parameters and read vector columns natively, giving Node.js and TypeScript libraries the...

- **Generally Available: Azure Databricks Private network gateway**[^3]
    - Private network gateway for Azure Databricks is now generally available. It connects Azure Databricks serverless compute to resources in a customer's virtual network (VNet), and to networks connected...

- **Generally Available: Service Tags for Inbound Access Rules in network security perimeter**[^4]
    - Announcing the GA of 'Service Tags as inbound rules' support for third-party (3P) customers in Azure network security perimeter. Service Tags support for Third-Party (3P) resources in Azure network...

- **Generally Available: SqlClient | AI Skill for SDS to MDS migration and MDS to latest MDS**[^5]
    - A new agent skill for GitHub Copilot, Claude Code, Codex, and Cursor migrates .NET applications from System.Data.SqlClient to Microsoft.Data.SqlClient, or upgrades older Microsoft.Data.SqlClient...

- **Generally Available: Measure Synchronization Lag for Azure SQL Database Geo Replicas in the Azure Portal**[^6]
    - Use the *replication_lag_seconds* metric in Azure Monitor to determine the length of time a secondary lags behind the primary database. Learn more .

- **Generally Available: Azure Database for PostgreSQL storage autogrow for Premium SSD v2**[^7]
    - Azure Database for PostgreSQL now offers storage autogrow for Premium SSD v2, helping you accommodate growing data volumes without manually resizing storage or interrupting your workload. Unlike...

- **Generally Available: Microsoft Azure now available from new cloud region in Taiwan**[^8]
    - Microsoft announces the opening of its cloud region in Taiwan to accelerate digital transformation and AI innovation. The Taiwan North region provides Taiwanese customers with local, secure cloud...

- **Generally Available: Post-quantum TLS key exchange for Azure App Service and Azure Functions**[^9]
    - Azure App Service and Azure Functions are rolling out post-quantum TLS protection in public Azure. Compatible TLS 1.3 clients automatically negotiate the hybrid X25519MLKEM768 key exchange, combining...

- **Generally Available: Terraform support for Azure HorizonDB**[^10]
    - Azure HorizonDB adds native support in the Azure Provider for Terraform, enabling you to provision and manage HorizonDB resources using declarative infrastructure-as-code workflows. With this...

- **Generally Available: Configure server information exposure in Azure Application Gateway**[^11]
    - Azure Application Gateway now lets you disable gateway-identifying information in the Server HTTP response header and default error pages. This capability gives customers greater control over the...

- **Generally Available: Azure Database for MySQL Flexible Server in India South Central**[^12]
    - Azure Database for MySQL Flexible Server is now generally available in the new India South Central Azure region. Customers in India get a new in-country region to place managed MySQL workloads closer...

- **Generally Available: Support for Up to Four Geo-Replicas with Hyperscale**[^13]
    - Azure SQL Database Hyperscale now supports up to four geo-replicas to provide more flexibility for disaster recovery, regional scale-out, and migration scenarios. Learn more .

- **Generally Available: Major Version Upgrade Validation for 8.0 to 8.4 – Azure Database for MySQL**[^14]
    - Adds validation to major version upgrades from MySQL 8.0 to 8.4 so problems are caught before the upgrade starts, not during it. The checks look for things 8.4 no longer supports, such as removed or...

- **Generally Available: Azure Site Recovery support for zonal disaster recovery for Ultra disks**[^15]
    - Azure Site Recovery now supports Zone-to-Zone Disaster Recovery (Zonal DR) for Azure Ultra disks. Customers can protect performance-intensive virtual machines across Availability Zones against zonal...

- **Generally Available: Use Azure Storage permissions in Azure AI Search and Foundry IQ**[^16]
    - Azure AI Search and Foundry IQ in Microsoft Foundry can use supported Azure Storage permissions to control access to search results. Once configured, search applications and AI agents return content...

- **Public Preview: Style and instruction control for HD V3 voices in Azure Speech in Foundry Tools**[^17]
    - Azure Speech in Foundry Tools provides HD V3 voices with style and instruction control in public preview. Use supported controls to shape voice delivery for voice agents, narration, and other speech...

- **Generally Available: Agent insights in Microsoft Foundry**[^18]
    - In Microsoft Foundry, insights analyze agent traces to surface recurring patterns and group related issues. Review an insight and its supporting traces to investigate common failures and decide what...

- **Generally Available: Files knowledge source for Foundry IQ**[^19]
    - Upload files directly to a managed knowledge source in Foundry IQ. Foundry IQ processes and indexes the files for retrieval through a knowledge base, so you don't need to provision a storage account...

- **Generally Available: Model router now supports the Responses API protocol in Microsoft Foundry**[^20]
    - Model router in Microsoft Foundry now supports the Responses API protocol in general availability on both resource and project endpoints. Set model to your model router deployment name to add...

- **Generally Available: Deploy hosted agents from your own container registry in Foundry Toolkit for VS Code**[^21]
    - Foundry Toolkit for Visual Studio Code now deploys hosted agents from prebuilt images in customer-managed container registries, including registries other than Azure Container Registry. Choose the...

- **Generally Available: Wildcard domain support in Azure Firewall network rules**[^22]
    - Wildcard domain support in Azure Firewall network rules is now generally available. This capability enables customers to use wildcard patterns, such as *.contoso.com, when defining FQDN-based network...

- **Generally Available: WAF Insights for Azure Application Gateway**[^23]
    - WAF Insights for Azure Application Gateway Web Application Firewall (WAF) is now generally available. WAF Insights is a built-in experience in the WAF policy that brings WAF logs and metrics together...

- **Generally Available: WAF Insights for Azure Front Door**[^24]
    - WAF Insights is now generally available for Azure Front Door Web Application Firewall (WAF). WAF Insights is a built-in experience in the WAF policy that brings WAF logs and metrics together in...

- **Generally Available: Governance policy guidance in Foundry Canvas and VS Code**[^25]
    - Microsoft Foundry governance guidance is now available in Foundry Canvas and the Foundry Toolkit for Visual Studio Code. As developers build agents, both experiences surface relevant policies for...

## パブリックプレビュー

- **Public Preview: Change Data Capture (CDC) for Azure Database for PostgreSQL elastic clusters**[^26]
    - CDC is now available in public preview for elastic clusters in Azure Database for PostgreSQL. You can capture and stream inserts, updates, and deletes from distributed PostgreSQL tables, enabling...

- **Public Preview: PostgreSQL 19 support for the AI extension stack on Azure Database for PostgreSQL**[^27]
    - We’re excited to announce PostgreSQL 19 support for the AI extension stack on Azure Database for PostgreSQL Flexible Server: azure_ai, pg_diskann, Apache AGE, and pgvector. Together, these extensions...

- **Public Preview: Submit Databricks support cases directly from Azure Databricks workspaces**[^28]
    - Customers who meet the prerequisites can now open a support case with Databricks directly from their Azure Databricks workspace, using the Get support form. The feature is in Public Preview and is...

- **Public Preview: Managed At-Scale OpenTelemetry Data Collection using Azure Monitor pipeline**[^29]
    - Managed collection of OpenTelemetry (OTel) data at scale is now available in public preview in Azure Monitor pipeline. OpenTelemetry gives teams a common standard for instrumentation, but collecting...

- **Public Preview: Shared capacity in Azure Virtual Network routing appliance**[^30]
    - Shared capacity for Azure Virtual Network routing appliance is now available in public preview, enabling customers to share provisioned network bandwidth across multiple routing appliances within the...

- **Public Preview: PITR Immutability**[^31]
    - PITR Immutability enhances data protection in Azure Database for PostgreSQL by preventing point-in-time recovery backups from being deleted or modified during the configured retention period, helping...

- **Public Preview: IPv6 support for Azure Storage**[^32]
    - Azure Storage now supports IPv6 in public preview in all public Azure regions. You can publish dedicated IPv6 endpoints for your storage accounts, so IPv6-capable applications and devices can connect...

- **Public Preview: ECMP Nexthop**[^33]
    - Equal-Cost Multi-Path (ECMP) routing for Azure Virtual Network is now available in public preview, enabling customers to distribute traffic across multiple network appliances using a single...

- **Public Preview: Optimize agents from insights in Foundry Agent Service**[^34]
    - Optimization from insights is in public preview in Foundry Agent Service. In the Foundry portal, start from an eligible insight in a prompt-agent trace to generate and evaluate candidate changes to...

- **Public Preview: Govern MCP tools with your own gateway in Microsoft Foundry Agent Service**[^35]
    - In public preview, Microsoft Foundry Agent Service lets you route MCP tool traffic through existing AI Gateway or Azure API Management endpoints that your organization manages. Configure the MCP...

- **Public Preview: Azure Developer CLI extension for Azure Document Intelligence and Content Understanding in Foundry Tools**[^36]
    - Within Microsoft Foundry, use azd ai cu commands to analyze documents with Azure Document Intelligence and Content Understanding in Foundry Tools. The extension for Azure Developer CLI ( azd ) can...

- **Public Preview: Cost controls for model and agent spending in Microsoft Foundry**[^37]
    - Within Microsoft Foundry, cost controls set a spending or token budget for a Foundry resource or project. When usage reaches a threshold that you set, a cost control sends an alert through Azure...

- **Public Preview: Central governance of hosted-agent outbound domains in Foundry Agent Service**[^38]
    - Administrators can use Azure Policy to govern outbound destinations for hosted agents in Foundry Agent Service. Agent authors configure and attach a compliant egress policy before creating an agent...

- **Public Preview: Enterprise Knowledge Graph in Foundry IQ**[^39]
    - Foundry IQ adds Enterprise Knowledge Graph as a knowledge source for questions that depend on relationships across your content. During indexing, it extracts entities and relationships from...

- **Public Preview: Updated Guardrails experience in Microsoft Foundry**[^40]
    - In Microsoft Foundry, Guardrails helps developers configure runtime safety controls for agents, including classifiers, deterministic rules, and LLM-based judges. When an administrator policy requires...

- **Public Preview: IQ Retriever Zero in Foundry IQ**[^41]
    - Foundry IQ can use an iterative retrieval model to break complex questions into focused searches. The model reviews search results and searches again when needed, within a configured budget, then...

- **Public Preview: Human annotation for agent evaluations in Microsoft Foundry**[^42]
    - Human annotation for agent evaluations is in public preview in Microsoft Foundry, as announced in the Microsoft IQ launch blog . Reviewers can add ratings, tags, comments, and expected outputs to...

- **Public Preview: Call model router without a deployment in Microsoft Foundry**[^43]
    - Microsoft Foundry now lets you use model router without deploying it first. In a region that supports model router, set model to auto in a Responses or Chat Completions request to your Foundry...

- **Public Preview: Use the Messages API with model router in Microsoft Foundry**[^44]
    - Model router in Microsoft Foundry supports the Messages API in public preview. Messages-based applications and coding tools can use automatic model selection while keeping the Anthropic request and...

- **Public Preview: Use your model deployments with model router in Microsoft Foundry**[^45]
    - Model router in Microsoft Foundry can use your existing model deployments to serve routed requests, in public preview. This helps you use capacity you already have while model router selects a model...

- **Public Preview: Use model router with AI Gateway**[^46]
    - Automatic model selection in AI Gateway uses model router from Microsoft Foundry to rank the models behind a model alias for each request. The gateway combines that ranking with the alias's...

- **Public Preview: Azure Database for PostgreSQL enhanced Burstable tier (Basv2)**[^47]
    - Enhanced Burstable tier (Basv2) builds on the existing burstable model with improved performance predictability and more efficient burst utilization, delivering a better cost-performance balance. Now...

## リタイア

- **Retirement: Support for Java 8, 11 and 17 in Azure Functions ends on September 1, 2027**[^48]
    - Support for Java 8, 11 and 17 on Azure Functions is ending on September 1, 2027. Your apps that are hosted on Azure Functions will continue to run, but security updates will no longer be available,...

- **Retirement: Azure AI Content Safety selected features will be retired on April 30, 2027**[^49]
    - The following Azure AI Content Safety preview capabilities will retire on April 30, 2027: Analyze Multimodal Custom categories (rapid), including text and image Connected containers for Text, Image,...

## その他

- **Announcing: Azure File Sync in Australia Central, Australia Central 2, Austria East, Chile Central, Denmark East and Mexico Central**[^50]
    - Azure File Sync enables seamless tiering of data from on-premises Windows Servers to Azure Files for hybrid use cases and simplified migration. It also enables you to leverage the performance,...

[^1]: Generally Available: Vector data type support in mssql-python, https://azure.microsoft.com/ja-jp/updates/v2/583697
[^2]: Generally Available: Vector data type support in tedious for Node.js, https://azure.microsoft.com/ja-jp/updates/v2/583702
[^3]: Generally Available: Azure Databricks Private network gateway, https://azure.microsoft.com/ja-jp/updates/v2/583590
[^4]: Generally Available: Service Tags for Inbound Access Rules in network security perimeter, https://azure.microsoft.com/ja-jp/updates/v2/583641
[^5]: Generally Available: SqlClient | AI Skill for SDS to MDS migration and MDS to latest MDS, https://azure.microsoft.com/ja-jp/updates/v2/583435
[^6]: Generally Available: Measure Synchronization Lag for Azure SQL Database Geo Replicas in the Azure Portal, https://azure.microsoft.com/ja-jp/updates/v2/583252
[^7]: Generally Available: Azure Database for PostgreSQL storage autogrow for Premium SSD v2, https://azure.microsoft.com/ja-jp/updates/v2/580100
[^8]: Generally Available: Microsoft Azure now available from new cloud region in Taiwan, https://azure.microsoft.com/ja-jp/updates/v2/582662
[^9]: Generally Available: Post-quantum TLS key exchange for Azure App Service and Azure Functions, https://azure.microsoft.com/ja-jp/updates/v2/582748
[^10]: Generally Available: Terraform support for Azure HorizonDB, https://azure.microsoft.com/ja-jp/updates/v2/578291
[^11]: Generally Available: Configure server information exposure in Azure Application Gateway, https://azure.microsoft.com/ja-jp/updates/v2/582734
[^12]: Generally Available: Azure Database for MySQL Flexible Server in India South Central, https://azure.microsoft.com/ja-jp/updates/v2/582081
[^13]: Generally Available: Support for Up to Four Geo-Replicas with Hyperscale, https://azure.microsoft.com/ja-jp/updates/v2/582195
[^14]: Generally Available: Major Version Upgrade Validation for 8.0 to 8.4 – Azure Database for MySQL, https://azure.microsoft.com/ja-jp/updates/v2/582067
[^15]: Generally Available: Azure Site Recovery support for zonal disaster recovery for Ultra disks, https://azure.microsoft.com/ja-jp/updates/v2/582171
[^16]: Generally Available: Use Azure Storage permissions in Azure AI Search and Foundry IQ, https://azure.microsoft.com/ja-jp/updates/v2/581303
[^17]: Public Preview: Style and instruction control for HD V3 voices in Azure Speech in Foundry Tools, https://azure.microsoft.com/ja-jp/updates/v2/581353
[^18]: Generally Available: Agent insights in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581363
[^19]: Generally Available: Files knowledge source for Foundry IQ, https://azure.microsoft.com/ja-jp/updates/v2/581368
[^20]: Generally Available: Model router now supports the Responses API protocol in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581393
[^21]: Generally Available: Deploy hosted agents from your own container registry in Foundry Toolkit for VS Code, https://azure.microsoft.com/ja-jp/updates/v2/581478
[^22]: Generally Available: Wildcard domain support in Azure Firewall network rules, https://azure.microsoft.com/ja-jp/updates/v2/582030
[^23]: Generally Available: WAF Insights for Azure Application Gateway, https://azure.microsoft.com/ja-jp/updates/v2/579280
[^24]: Generally Available: WAF Insights for Azure Front Door, https://azure.microsoft.com/ja-jp/updates/v2/579285
[^25]: Generally Available: Governance policy guidance in Foundry Canvas and VS Code, https://azure.microsoft.com/ja-jp/updates/v2/581463
[^26]: Public Preview: Change Data Capture (CDC) for Azure Database for PostgreSQL elastic clusters, https://azure.microsoft.com/ja-jp/updates/v2/571509
[^27]: Public Preview: PostgreSQL 19 support for the AI extension stack on Azure Database for PostgreSQL, https://azure.microsoft.com/ja-jp/updates/v2/582477
[^28]: Public Preview: Submit Databricks support cases directly from Azure Databricks workspaces, https://azure.microsoft.com/ja-jp/updates/v2/582502
[^29]: Public Preview: Managed At-Scale OpenTelemetry Data Collection using Azure Monitor pipeline, https://azure.microsoft.com/ja-jp/updates/v2/582683
[^30]: Public Preview: Shared capacity in Azure Virtual Network routing appliance, https://azure.microsoft.com/ja-jp/updates/v2/582395
[^31]: Public Preview: PITR Immutability, https://azure.microsoft.com/ja-jp/updates/v2/582185
[^32]: Public Preview: IPv6 support for Azure Storage, https://azure.microsoft.com/ja-jp/updates/v2/582247
[^33]: Public Preview: ECMP Nexthop, https://azure.microsoft.com/ja-jp/updates/v2/582326
[^34]: Public Preview: Optimize agents from insights in Foundry Agent Service, https://azure.microsoft.com/ja-jp/updates/v2/581483
[^35]: Public Preview: Govern MCP tools with your own gateway in Microsoft Foundry Agent Service, https://azure.microsoft.com/ja-jp/updates/v2/581498
[^36]: Public Preview: Azure Developer CLI extension for Azure Document Intelligence and Content Understanding in Foundry Tools, https://azure.microsoft.com/ja-jp/updates/v2/581318
[^37]: Public Preview: Cost controls for model and agent spending in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581323
[^38]: Public Preview: Central governance of hosted-agent outbound domains in Foundry Agent Service, https://azure.microsoft.com/ja-jp/updates/v2/581328
[^39]: Public Preview: Enterprise Knowledge Graph in Foundry IQ, https://azure.microsoft.com/ja-jp/updates/v2/581333
[^40]: Public Preview: Updated Guardrails experience in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581338
[^41]: Public Preview: IQ Retriever Zero in Foundry IQ, https://azure.microsoft.com/ja-jp/updates/v2/581343
[^42]: Public Preview: Human annotation for agent evaluations in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581358
[^43]: Public Preview: Call model router without a deployment in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581378
[^44]: Public Preview: Use the Messages API with model router in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581383
[^45]: Public Preview: Use your model deployments with model router in Microsoft Foundry, https://azure.microsoft.com/ja-jp/updates/v2/581388
[^46]: Public Preview: Use model router with AI Gateway, https://azure.microsoft.com/ja-jp/updates/v2/581398
[^47]: Public Preview: Azure Database for PostgreSQL enhanced Burstable tier (Basv2), https://azure.microsoft.com/ja-jp/updates/v2/574535
[^48]: Retirement: Support for Java 8, 11 and 17 in Azure Functions ends on September 1, 2027, https://azure.microsoft.com/ja-jp/updates/v2/568586
[^49]: Retirement: Azure AI Content Safety selected features will be retired on April 30, 2027, https://azure.microsoft.com/ja-jp/updates/v2/577474
[^50]: Announcing: Azure File Sync in Australia Central, Australia Central 2, Austria East, Chile Central, Denmark East and Mexico Central, https://azure.microsoft.com/ja-jp/updates/v2/582307
