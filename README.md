# data-quality-standards
Schema validation rules, SLA freshness targets, and incident triage checklists for analytics pipelines.
## Purpose
Ensure core warehouse tables stay accurate, timely, and properly documented for downstream BI dashboards and ML models.
## Tier Definitions
- **Tier 1:** Executive KPIs and billing tables (max 1-hour latency)
- **Tier 2:** Product and marketing funnels (max 6-hour latency)
- **Tier 3:** Ad-hoc exploration and archive tables (daily refresh)
