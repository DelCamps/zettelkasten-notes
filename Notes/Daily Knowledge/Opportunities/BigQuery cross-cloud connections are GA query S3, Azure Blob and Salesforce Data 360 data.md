---
date: 2026-11-29
section: AI
importance: Med
kind: value
source: "BigQuery release notes"
url: https://docs.cloud.google.com/bigquery/docs/release-notes
status: unread
id: 2026-11-29-bigquery-cross-cloud-connections-ga
---
2026-11-29 07:16
Tags: #daily-knowledge #ai

---
# BigQuery cross-cloud connections are GA query S3, Azure Blob and Salesforce Data 360 data

Unlike BigQuery Omni, these connections bring remote data into BigQuery's own regions, so BigQuery AI, the Gemini Enterprise agent platform, materialized views and UDFs work on it with standard slot reservations; optional caching cuts egress on repeat queries.

## Details

**Availability and price**
GA in all BigQuery regions, with documented European mappings such as AWS eu-south-2 to europe-southwest1 (Madrid). Standard slot pricing applies; caching is priced separately.

**Caveats**
Cross-cloud egress costs still apply. Setup needs AWS IAM roles or an Azure App Registration. For Iceberg or multi-engine access Google points to its lakehouse option instead. Not Microsoft stack.

**Client use cases**
- Gemini and BigQuery AI agents over data that stays in S3 or Azure, with no migration project first.
- Salesforce Data 360 CRM data joined with other enterprise data for analytics and agents.
- Multi-cloud groups, for example after an acquisition, wanting one analytics and AI layer before consolidating storage.

**How we could offer it**
- Multi-cloud data and AI architecture assessment: Omni vs cross-cloud connections vs lakehouse, with an egress cost model.
- Pilot connecting S3 or Azure data to a Gemini Enterprise or BigQuery conversational-analytics use case (skills: BigQuery, AWS/Azure IAM, FinOps).

**Pitch**
Google made BigQuery cross-cloud connections GA, so clients can run Gemini and BigQuery AI on data in AWS, Azure and Salesforce without moving it first, a quick-start offer for Google-leaning multi-cloud clients.

**What it is**
Connections for external tables or datasets over Amazon S3 files (and whole databases through AWS Glue federation), Azure Blob Storage files and Salesforce Data 360 linked datasets. They run in standard BigQuery locations rather than Omni locations, unlocking features Omni lacks. Optional caching, off by default, stores retrieved blocks in the connection's region.

**Concepts:** [[Google Cloud]] · [[RAG]]
**From:** [[2026-11-29]]

# My notes


---
# References
[BigQuery release notes](https://docs.cloud.google.com/bigquery/docs/release-notes)
