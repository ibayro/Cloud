### 📊 Project Cost Breakdown

The following estimates are learning-project budgets, not guaranteed Azure quotes. Actual costs depend on region, configuration, usage, and account eligibility.

#### 1. ☁️ Serverless Recipe Cookbook

**Estimated cost: $0**

| Azure Service | Pricing Considerations |
|---|---|
| Static Web Apps | Free tier available |
| Azure Functions | Consumption plan includes eligible free grants |
| Cosmos DB | Free tier: up to 1,000 RU/s and 25 GB |

**Cost optimization:**
- Enable Cosmos DB Free Tier when creating the account.
- Keep database throughput and storage within free allowances.
- Remove unused resources after testing.

#### 2. 🖼️ AI-Powered Photo Analyzer

**Estimated cost: $0–$1**

| Azure Service | Pricing Considerations |
|---|---|
| Static Web Apps | Free tier available |
| Azure Functions | Consumption-based pricing and free grant |
| Azure AI Vision | Limited free usage; additional transactions may be charged |

**Cost optimization:**
- Limit image uploads during testing.
- Monitor AI Vision transaction usage.
- Avoid unnecessary repeated image analysis.

#### 3. 🎧 AI Audiobook Generator

**Estimated cost: $0–$1**

| Azure Service | Pricing Considerations |
|---|---|
| Azure Functions | Consumption-based pricing |
| Azure AI Speech | Limited free usage; additional characters may be charged |
| Azure Blob Storage | Free allowance may apply depending on account eligibility |

**Cost optimization:**
- Use short text samples.
- Avoid repeatedly generating long audio files.
- Delete temporary audio files when no longer needed.

#### 4. ✈️ Three-Tier Travel Planner

**Estimated cost: $0–$2**

| Azure Service | Pricing Considerations |
|---|---|
| Static Web Apps | Free tier available |
| Azure App Service | Free tier subject to availability and limitations |
| Azure SQL Database | Pricing depends on selected compute and storage configuration |

**Cost optimization:**
- Use the smallest suitable database configuration.
- Monitor database compute and storage usage.
- Remove database resources after completing the project.

#### 5. 🔐 Secure Notes Application

**Estimated cost: $0**

| Azure Service | Pricing Considerations |
|---|---|
| Azure App Service | Free tier subject to limitations |
| Microsoft Entra ID | Basic identity capabilities available at no additional cost |

**Cost optimization:**
- Stay within the selected hosting plan limits.
- Avoid unnecessary premium identity features.
- Monitor resource usage.

---

### 📉 Estimated Total Course Budget

| Project | Estimated Cost |
|---|---:|
| Serverless Recipe Cookbook | $0 |
| AI-Powered Photo Analyzer | $0–$1 |
| AI Audiobook Generator | $0–$1 |
| Three-Tier Travel Planner | $0–$2 |
| Secure Notes Application | $0 |
| **Total** | **$0–$5** |

<sub>Estimates assume eligible free-tier usage, minimal workloads, and no unexpected resource consumption. They exclude taxes and are not guaranteed prices.</sub>

### 🛡️ Cloud Cost Management Best Practices

Follow these practices throughout the course:

- Create a separate Resource Group for each project.
- Set up Azure Cost Management budgets and alerts.
- Monitor resource consumption regularly.
- Select the smallest suitable service tiers.
- Avoid unnecessary provisioned database throughput.
- Delete unused resources after completing each project.
- Review networking, storage, logging, and transaction charges.
- Check the Azure Pricing Calculator before deploying paid services.

### 🔗 Useful Resources

- [Azure Free Account](https://azure.microsoft.com/free/)
- [Azure Pricing Calculator](https://azure.microsoft.com/pricing/calculator/)
- [Azure Cost Management](https://learn.microsoft.com/azure/cost-management-billing/costs/overview-cost-management)
- [Azure Free Services](https://azure.microsoft.com/pricing/free-services/)
- [Azure Cosmos DB Free Tier](https://learn.microsoft.com/azure/cosmos-db/free-tier)

**💡 Remember:** The goal is not just to build cloud applications, but to learn how to design, deploy, and operate them efficiently while maintaining control over cloud costs.
