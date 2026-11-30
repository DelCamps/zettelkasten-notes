---
date: 2026-11-30
section: AI
importance: High
kind: value
source: "AWS What's New"
url: https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-semantic-search/
status: unread
id: 2026-11-30-glue-catalog-agent-context
---
2026-11-30 07:16
Tags: #daily-knowledge #ai

---
# AWS Glue Data Catalog becomes a context layer for agents automatic metadata ingestion, bus

AWS Glue Data Catalog can now ingest metadata from S3, Redshift, RDS, DynamoDB, streaming services, models and vector indexes in one click, let teams add glossaries and agent skills, and expose a semantic search API so AI agents find the right data. It is generally available in 32 commercial AWS Regions; separate launches the same day add Snowflake Horizon and Databricks Unity Catalog sync and built-in column-level lineage.

## Details

**Availability and price**
Semantic search and ingestion: GA in 32 commercial Regions; charged per search, read and write request and for authored metadata storage (no rates given). Lineage and Snowflake/Databricks integrations: available in all Glue Data Catalog Regions; GA status and pricing not stated on those pages.

**Caveats**
AWS-centric; value depends on clients actually writing business context. Third-party sync needs read credentials to Snowflake/Databricks. No accuracy figures published.

**Client use cases**
- Give data or analytics agents (Quick, Bedrock, Claude) a governed map of which table answers which business question
- Business glossary and data-product catalogue across AWS, Snowflake and Databricks estates
- Impact analysis and model-to-training-data tracing for AI governance and audit

**How we could offer it**
- Data-for-AI readiness assessment: catalogue coverage, glossary gaps, lineage
- Pilot: annotate one domain and wire a data agent to the semantic search API, measure answer accuracy
- Ongoing data governance managed service for multi-catalog clients

**Pitch**
AWS just made its data catalog the place agents look up what data means. We can sell a 'make your data agent-ready' package: ingest, annotate, connect Snowflake/Databricks, and prove better agent answers on one domain.

**What it is**
A managed metadata layer in AWS Glue Data Catalog: automatic ingestion of dataset metadata across AWS data services, APIs for business context (glossaries, custom fields, links to agent skills and sample queries), a meaning-based semantic search API, and read-only Iceberg system tables queryable from Athena or DuckDB. Companion launches import Snowflake and Databricks catalogs and track OpenLineage lineage from jobs to models.

**Concepts:** [[AWS]] · [[RAG]] · [[Agents]]
**From:** [[2026-11-30]]

# My notes


---
# References
[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-semantic-search/)
