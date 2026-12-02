---
date: 2026-12-02
section: AI
importance: High
kind: value
source: "AWS What's New"
url: https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/
status: unread
id: 2026-12-02-aws-context-ga
---
2026-12-02 07:16
Tags: #daily-knowledge #ai

---
# AWS Context is GA a governed business context graph that any MCP agent can query, includin

AWS Context, now generally available, connects to data where it lives (Glue Data Catalog, S3, Redshift, Aurora, SharePoint, Google Drive, Confluence, Salesforce and more) and builds a context graph of business terms, metric calculations and rules. Agents built with AgentCore, AWS Quick, Strands, Claude Code or Kiro reach it through MCP tools, see only what their users may see, and every answer cites its sources; it is GA in Europe (Ireland).

## Details

**Availability and price**
GA in US East (N. Virginia), US West (Oregon) and Europe (Ireland). No additional charge to create and store context graphs for eligible first-party AWS data and analytics services. Ontologies, learning from agent feedback, and connectors to SageMaker AI, streaming services, Databricks and Snowflake are in preview.

**Caveats**
Databricks and Snowflake connections are still preview; charges for non-first-party sources are not stated; overlaps with Microsoft's Fabric IQ for Microsoft-stack clients.

**Client use cases**
- Grounding finance or ops agents in agreed metric definitions so they stop guessing
- One governed context layer shared by several agent stacks (Quick, AgentCore, Claude Code)
- Auditable answers for regulated clients: every answer retraceable to data and documents
- Bringing SharePoint and Confluence knowledge next to warehouse data for agents

**How we could offer it**
- Semantic-layer assessment: inventory metric definitions and business glossary, then load them as curated context
- Pilot: connect 2-3 sources and run evaluation tests before and after context curation
- Governance service owning curation policies and human review of context changes

**Pitch**
Agents fail on business meaning, not data access; AWS Context lets us encode the client's definitions once and have every agent use them with citations.

**What it is**
A managed semantic/context layer for agents. It maps what terms mean, how numbers are calculated and which rules apply, then exposes search, multi-source retrieval and direct data queries through MCP tools. Teams can add data dictionaries, query examples and retrieval instructions; curation policies with human review decide which changes agents may use, and evaluation tests validate context quality. Permission trimming and source citation support audit.

**Concepts:** [[AWS]] · [[RAG]] · [[Agents]]
**From:** [[2026-12-02]]

# My notes


---
# References
[AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/)
