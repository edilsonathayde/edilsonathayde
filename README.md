# Edilson Athayde Junior

**Data Platform Architect · 15+ years · Remote from Brazil**

I design and evolve data platforms — not just pipelines. My focus is replacing brittle batch architectures with event-driven, CDC-based systems and building lakehouses that teams can actually own and operate. I make architectural decisions, not sprint tickets.

Recent work: migrated a multi-tenant iGaming platform from 3-hour batch cycles to near-real-time CDC (AWS DMS + Kafka + Debezium + ClickHouse), and delivered a full open-source enterprise lakehouse on-premises for a large public institution running on an 8-node Kubernetes cluster with 76 CPUs — no cloud vendor lock-in by design.

---

## Stack

**Analytical Engines**
![ClickHouse](https://img.shields.io/badge/ClickHouse-FBFF00?style=flat&logo=clickhouse&logoColor=black)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat&logo=snowflake&logoColor=white)
![Trino](https://img.shields.io/badge/Trino-DD00A1?style=flat&logo=trino&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-4285F4?style=flat&logo=googlebigquery&logoColor=white)

**Streaming & CDC**
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![Debezium](https://img.shields.io/badge/Debezium-FF0000?style=flat&logoColor=white)
![AWS DMS](https://img.shields.io/badge/AWS_DMS-FF9900?style=flat&logo=amazonaws&logoColor=white)

**Transformation & Orchestration**
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat&logo=dbt&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Spark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat&logo=apacheairflow&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta_Lake-003366?style=flat&logoColor=white)

**Infrastructure**
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat&logo=argo&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat&logo=amazonaws&logoColor=white)

---

## How I Approach a Data Architecture Problem

The first question is never "what technology should we use?"

Before any tool is on the table, I need to understand the actual constraint. Teams often describe symptoms — "our pipeline is too slow", "our data is always wrong", "we can't scale this" — and the instinct is to reach for a new technology. Usually that's the wrong move.

**The questions I ask first:**
- What decision is being made with this data, and how often?
- What's the cost of data being wrong vs. data being late?
- Who owns this pipeline in 18 months, and what's their skill set?
- What does "done" actually look like — and who defines it?

The answers change everything. A pipeline that feeds a real-time fraud model has completely different requirements than one that feeds a weekly CFO dashboard. Treating them the same way is how you end up with over-engineered systems that nobody can maintain.

**What I'm skeptical of:**

Migrations that solve the wrong problem. I've seen teams spend months migrating from Hadoop to Spark, from Spark to Databricks, from Databricks to something else — and end up with the same data quality issues they had before. The technology wasn't the constraint. The data model was.

Technology choices driven by trend rather than fit. Kafka is excellent for what it does. It's also operationally expensive, requires specific expertise to run well, and is complete overkill for a team processing 10k events per day. The right tool is the one your team can operate confidently at 2am when something breaks.

**How I make a build-vs-buy decision:**

If the problem is generic — ingestion, orchestration, cataloging — I use what exists and focus energy on what's specific to the business. If the problem is specific to the domain and competitive advantage lives there, I build. The mistake is building generic infrastructure and buying domain logic.

**What a good architecture feels like:**

Simple enough that a new engineer can understand it in a day. Boring enough that on-call is quiet. Flexible enough that the next requirement doesn't require a rewrite.

---

## Case Studies

Five real architecture problems — problem, decision, trade-offs, results. No code. No company names.

- [Batch to Real-Time: CDC with Kafka and ClickHouse](https://github.com/edilsonathayde/realtime-cdc-platform)
- [Sovereign Lakehouse on Kubernetes](https://github.com/edilsonathayde/sovereign-lakehouse-k8s)
- [Unified Paid Media Data Platform](https://github.com/edilsonathayde/paid-media-data-platform)
- [Conversational Data Access via LLM + MCP](https://github.com/edilsonathayde/conversational-data-access)
- [IaC Multi-Account Security with Terraform](https://github.com/edilsonathayde/iac-multi-account-security)

---

## Certifications

- ClickHouse Database Professional (2026)
- ClickHouse Database Associate (2026)
- AWS Certified Cloud Practitioner (2024)

---

## Writing

I write about data architecture, lakehouse patterns, CDC, and AI over data on Medium.
[medium.com/@edilsonathaydejunior](https://medium.com/@edilsonathaydejunior) — 40+ bilingual articles (PT/EN)

---

## Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/edilson-athayde-junior)
[![Medium](https://img.shields.io/badge/Medium-000000?style=flat&logo=medium&logoColor=white)](https://medium.com/@edilsonathaydejunior)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:edilson.athayde.junior@gmail.com)
