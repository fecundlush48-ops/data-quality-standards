# Pipeline Failure Triage Checklist
- [x] Verify upstream source database connectivity
- [ ] Check Airflow/dbt run logs for schema drift errors
- [ ] Notify downstream BI stakeholders if Tier 1 table is delayed
- [ ] Log root cause summary in '#data-incidents'
