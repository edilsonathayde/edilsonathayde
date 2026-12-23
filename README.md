# Edilson Athayde Junior

**AI Platform Architect · Founder, DataFlow Partner · ClickHouse Community Champion**

I build the data foundation that AI agents can trust.

Most companies put an LLM on top of data that was never designed for it. Answers come back fast and wrong. My work follows the order that fixes this: own the data, make it canonical and real time, govern it, then let agents act on it.

---

## In production

- **Snowflake to ClickHouse at Suprema Gaming**, published by ClickHouse as a [customer story](https://clickhouse.com/blog/suprema-gaming-agent-ready-platform): 62% lower warehouse cost, 4 hours to real time, reads 27x faster.
- **Event-driven CDC** with Debezium and Kafka at ~100M events a day, dbt deployed by CI with no external orchestrator.
- **Agent layers on the warehouse** (MCP, LibreChat, Langfuse), so business teams ask and act on numbers instead of waiting for dashboards.
- **Direct ingestion from Instagram, TikTok and YouTube** for a US startup, replacing a third-party aggregator: ~30 s median from consent to queryable data.
- **Open-source lakehouse for a state audit court** on self-managed, highly available Kubernetes, 100% GitOps.

Most of this code is private because it belongs to clients. What I can share is how the decisions were made.

---

## Case studies

Problem, decision, trade-offs, results.

| Case | What it shows |
|---|---|
| [Batch to real time](https://github.com/edilsonathayde/realtime-cdc-platform) | CDC with Kafka and ClickHouse, from 4 hours to real time |
| [Conversational data access](https://github.com/edilsonathayde/conversational-data-access) | Agents over governed data with MCP, access control and tracing |
| [Sovereign lakehouse](https://github.com/edilsonathayde/sovereign-lakehouse-k8s) | Open-source data platform on-premises, inside public sector rules |

---

## How I approach an architecture problem

The first question is never "what technology should we use?". I ask these first:

- What decision is made with this data, and how often?
- What does wrong data cost, compared to late data?
- Who owns this pipeline in 18 months, and what is their skill set?
- What will an agent be allowed to do with it, and who approves that?

A good architecture is simple enough for a new engineer to understand in a day, and boring enough that on-call is quiet.

---

## Core stack

AWS · ClickHouse · Kafka and CDC · dbt · Terraform · Snowflake · Kubernetes · SQL · Python · LLM agents · MCP

**Certified:** ClickHouse Database Professional and Associate (2026), AWS Cloud Practitioner (2024)

---

## Writing

28 articles on [Medium](https://medium.com/@edilsonathaydejunior), each in English and Portuguese. Start here:

- [How to use AI to plan your career to 2032](https://medium.com/@edilsonathaydejunior/how-to-use-ai-to-plan-your-career-to-2032-1bf1aca98e0d) (2026)
- [Open-Source Data Lakehouse](https://github.com/edilsonathayde/open-lakehouse), the map of my 27-part series (2024)

---

[LinkedIn](https://linkedin.com/in/edilson-athayde-junior) · [Medium](https://medium.com/@edilsonathaydejunior) · [Email](mailto:edilson.athayde.junior@gmail.com)
