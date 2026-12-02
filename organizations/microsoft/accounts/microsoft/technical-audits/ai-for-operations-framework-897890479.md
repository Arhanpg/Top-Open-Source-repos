# microsoft/AI-for-Operations-Framework

- Company: Microsoft
- GitHub account: [microsoft](https://github.com/microsoft)
- Repository: https://github.com/microsoft/AI-for-Operations-Framework
- Default branch inspected: main
- Repository ID: 897890479
- License: MIT
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package configuration and selected relevant implementation files inspected; no build, tests, device/runtime integration, cloud operation or deployment executed.
- Confidence: high for README/source-described features; medium for environment/dependency interpretation.

## Project purpose

The Microsoft Azure AI for Operations Framework is a collection of sample Azure solutions that integrate Azure OpenAI into operational workflows. It combines Azure Resource Manager landing-zone templates, Logic Apps, a Python Azure Function, a Copilot Studio/Power Automate agent example and a Windows Forms SQL-refactoring utility.

## Why this project is used

Azure and operations teams use the examples as starting points for AI-assisted reporting and operational tasks such as cost review, SQL best-practice assessment, update management, anomaly summaries, resource documentation and T-SQL refactoring. The landing-zone templates provide a deployment starting point for the sample solution resources.

## Core features

- **Azure OpenAI landing-zone templates:** The OpenAI-CoreIntegrationLZ ARM templates deploy/configure Azure OpenAI, a Function App and supporting resources/Logic Apps for the sample operational flows.
- **SQL Best Practices Assessment reporting:** The Arc-SQL BPA Logic App reads Azure Arc SQL assessment results, filters and categorizes severity with KQL, sends selected results to Azure OpenAI for commentary and prepares HTML/CSV email reports.
- **Monthly cost reporting:** The CostMonthlyCheck Logic App uses recurrence and Azure resource/billing data to prepare an AI-assisted monthly cost report and send it to recipients by email or Teams.
- **Update Manager reporting:** The UpdateManagement workflows retrieve Azure Update Manager state and pending security-update information, pass context to Azure OpenAI and create notification/report content.
- **Anomaly detection summaries:** The AnomaliesDetection Logic App queries Log Analytics using KQL series-anomaly functions, sends selected anomaly details to Azure OpenAI and formats a report for email.
- **SmartDocs resource documentation:** FunctionAppSmartDocs is a Python Azure Function that enumerates subscriptions and tagged Azure resources/resource groups using managed identity, flattens resource metadata and uses an Azure OpenAI endpoint to generate Word-document reporting.
- **Copilot Studio agent topics:** CopilotAgent documentation describes a Copilot Studio agent with separate Update Manager and FinOps topics backed by Power Automate flow integrations.
- **AI-assisted T-SQL refactoring:** SQLAIRefactor is a Windows Forms utility that sends T-SQL and optional SQL Server schema metadata to Azure OpenAI, then displays suggested refactored SQL and contextual guidance in a WebView2 HTML view.

## Technology stack

- Languages: Python, C#, KQL, PowerShell, ARM/Logic Apps JSON, HTML, Markdown
- Frameworks/libraries: Azure Functions Python programming model; Azure Identity / Managed Identity; Azure Resource Manager; Azure Logic Apps; Microsoft Copilot Studio; Power Automate; Windows Forms; Azure OpenAI; Microsoft WebView2
- Dependencies: azure-functions, azure-identity, azure-mgmt-resource, azure-mgmt-subscription, requests, python-docx, Azure.AI.OpenAI 2.1.0, OpenAI .NET SDK 2.1.0, Microsoft.Web.WebView2 1.0.3296.44, System.Data.SqlClient
- Build/package tools: pip requirements.txt for SmartDocs Function; Visual Studio/MSBuild solution and NuGet packages for SQLAIRefactor; ARM template deployment; Logic Apps workflow definitions
- Runtimes: Python Azure Functions runtime for SmartDocs; Windows .NET Framework 4.7.2 according to SQLAIRefactor.csproj; README prerequisites say .NET Framework 4.8+, so the checked-in project target and README prerequisite differ
- Databases/storage: SQL Server is accessed by the SQLAIRefactor utility and Azure Arc SQL assessment workflow; the repository does not define one shared application database
- Infrastructure: Azure OpenAI resources/deployments; Azure Functions and Storage Account; Azure Logic Apps; Azure Monitor / Log Analytics; Azure Arc-enabled SQL assessment; Azure Update Manager; Managed Identity; Copilot Studio, Power Automate and Microsoft Teams
- Platforms: Azure cloud deployment; Windows desktop for SQLAIRefactor; PowerShell invocation for Azure Function examples

## Setup and usage

- Use `OpenAI-CoreIntegrationLZ` as a sample ARM deployment template and replace the documented subscription, resource group, region, resource names and storage account settings. The README says a dedicated subscription placed in an appropriate management group is required for the landing-zone setup.
- Configure each Logic App's recurrence, managed identity, required Azure resource permissions, Azure OpenAI endpoint/model deployment and notification destination. The SQL BPA sample requires the SQL Best Practices Assessment to have been enabled and performed first.
- For SmartDocs, install the Python requirements, deploy the Function App, configure `QUESTION_ENDPOINT` and a managed identity with read access to the required subscriptions/resources, and invoke the HTTP endpoint with a tag key/value. The README warns that Consumption-plan executions are limited to 10 minutes.
- For SQLAIRefactor, use the Windows Forms solution, configure an Azure OpenAI deployment and optional SQL Server connection, paste T-SQL and review the generated refactor/recommendations. The `.csproj` targets .NET Framework 4.7.2 while the README lists 4.8+ as a prerequisite; resolve this mismatch before deployment.
- For CopilotAgent, the README requires Copilot Studio Developer, Power Automate Premium and Microsoft Teams licensing, then configure the Update Manager and FinOps topics and associated flows.
- README, SmartDocs function and requirements, SQLAIRefactor Form1.cs and .csproj, the landing-zone and Logic App documentation/configurations, and CopilotAgent setup documentation were inspected; no Azure deployment, Logic App execution, model call, SQL connection or Windows build was run.

## Limitations and caveats

- This repository is a bundle of separate sample artifacts, not one integrated application with a single runtime or automated end-to-end installer.
- The Logic Apps and ARM templates contain placeholders and require tenant-specific subscription/resource-group IDs, regions, endpoints, model deployments, identities, permissions, recurrence settings and notification configuration.
- SmartDocs Consumption-plan execution has a documented 10-minute limit; larger workloads require a suitable Premium/Dedicated plan or design changes.
- The SQLAIRefactor README's .NET Framework 4.8+ prerequisite conflicts with the checked-in project target of 4.7.2. Build/runtime compatibility was not tested.
- The SQL BPA sample references the historical GPT-4-1106-preview deployment in its configuration documentation; model availability and current deployment compatibility must be checked before use.
- Managed identities must be granted appropriately scoped read permissions; API keys and credentials should be stored securely rather than embedded in source or workflow definitions.
- No Azure resources were deployed, Logic Apps were not run, no model calls or SQL assessment queries were executed, and no Windows application build was performed.

## Evidence and provenance

- Upstream README: https://github.com/microsoft/AI-for-Operations-Framework/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `d497278ac7c0af15f6c7fef6dc11704ee0be547f`
- Primary build/package documentation: FunctionAppSmartDocs/requirements.txt, SQLAIRefactor/SQLAIRefactor/SQLAIRefactor.csproj, OpenAI-CoreIntegrationLZ/ARM JSON templates, Logic App workflow JSON files
- Selected implementation/documentation files inspected: FunctionAppSmartDocs/function_app.py, FunctionAppSmartDocs/requirements.txt, SQLAIRefactor/SQLAIRefactor/Form1.cs, SQLAIRefactor/SQLAIRefactor/SQLAIRefactor.csproj, Arc-SQL BPA/README.md, CostMonthlyCheck/README.md, UpdateManagement/README.md, AnomaliesDetection/README.md, OpenAI-CoreIntegrationLZ/README.md, CopilotAgent/README.md
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual documentation/manifest/selected-source review, not an exhaustive source-code, build, test, runtime, security, deployment or performance audit.
