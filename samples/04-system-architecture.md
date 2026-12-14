# Enterprise Cloud Data Lakehouse Architecture

* **Document Status:** Approved
* **Version:** 3.1
* **Target Audience:** Solutions Architects, Data Engineers, Platform Security Engineers

---

## 1. Overview

This document describes the target-state architecture for the Enterprise Cloud Data Lakehouse. The platform unifies batch and streaming ingestion across transactional commerce databases, telemetry streams, and third-party SaaS connectors into a single governed analytics layer.

### Architectural Goals

* **Decouple storage and compute** to reduce monthly cloud infrastructure costs while scaling independently during peak traffic.
* **Enforce multi-hop data quality** using a Medallion architecture (Bronze, Silver, Gold) with automated schema validation.
* **Accelerate self-service analytics** by eliminating cross-team pipeline bottlenecks and providing curated, domain-oriented datasets.

---

## 2. High-Level Architecture Diagram

```mermaid
flowchart LR
    subgraph Sources["Data Sources"]
        S1["Transactional DBs (SQL)"]
        S2["Live Telemetry Streams"]
        S3["SaaS and ERP APIs"]
    end

    subgraph Ingestion["Ingestion Layer"]
        I1["Event Hub / Streaming Broker"]
        I2["Orchestrated Batch Pipelines"]
    end

    subgraph Storage["Medallion Lakehouse Storage"]
        B[("Bronze Layer\nRaw Immutable Data")]
        S[("Silver Layer\nCleansed and Validated")]
        G[("Gold Layer\nBusiness Aggregates")]
    end

    subgraph Consumption["Analytics and AI Consumption"]
        C1["BI Dashboards (Tableau / Power BI)"]
        C2["AI and Anomaly Detection Models"]
        C3["SQL Warehouse Queries"]
    end

    S1 --> I2
    S2 --> I1
    S3 --> I2
    I1 --> B
    I2 --> B
    B -->|"Schema Enforcement\nand Deduplication"| S
    S -->|"Dimensional Modeling\nand KPI Aggregation"| G
    G --> C1
    G --> C2
    G --> C3
```

---

## 3. Core Architectural Layers

### 3.1 Ingestion Layer
* **Streaming Ingestion:** High-frequency telemetry and commerce events enter through a partitioned streaming message broker with 7-day retention for replayability.
* **Batch Ingestion:** Incremental Change Data Capture (CDC) pipelines extract updates from relational databases and REST APIs on scheduled 15-minute or hourly intervals.

### 3.2 Medallion Storage Layer
All datasets reside in open columnar Delta/Parquet format inside cloud object storage, organized into three logical zones:

| Zone | Purpose | Data Transformations | Retention Policy |
| :--- | :--- | :--- | :--- |
| **Bronze** | Raw landing zone preserving exact source payloads for auditability | Append-only ingestion with ingestion timestamp and source metadata | 365 days |
| **Silver** | Enterprise-validated, conformed, and deduplicated records | Null handling, data type casting, schema enforcement, PII masking | 3 years |
| **Gold** | Domain-specific star schemas and pre-aggregated business metrics | Joins across domains, KPI calculations, slowly changing dimensions (SCD Type 2) | 7 years |

### 3.3 Compute and Processing Engine
* Distributed Spark clusters process transformations between Bronze, Silver, and Gold layers using auto-scaling worker nodes.
* Serverless SQL endpoints serve low-latency ad-hoc queries and BI dashboards directly against Gold tables without duplicating data.

---

## 4. Data Governance, Security, and Reliability

* **Role-Based Access Control (RBAC):** Access is granted at the catalog, schema, and table levels via enterprise identity groups rather than individual user accounts.
* **Data Lineage and Auditing:** Automated column-level lineage tracks every transformation from source ingestion to Gold reporting tables.
* **Automated Quality Gates:** Pipelines execute row-count reconciliation, null-threshold checks, and schema drift alerts prior to promoting data from Silver to Gold.
* **Cost Governance:** Ephemeral job clusters terminate automatically after 5 minutes of idle time, and storage lifecycle policies archive cold Bronze partitions after 90 days.

---

## 5. Key Design Trade-Offs

| Decision | Chosen Approach | Alternative Considered | Rationale |
| :--- | :--- | :--- | :--- |
| **Storage Format** | Open Delta/Parquet tables on object storage | Proprietary monolithic data warehouse | Avoids vendor lock-in, lowers storage costs, and supports both SQL BI and Python ML workloads |
| **Pipeline Cadence** | Micro-batch (5–15 min) for operational tables | Pure sub-second streaming for all tables | Reduces compute overhead by over 40% while meeting business SLA requirements |

---

## Related Documentation

* [Runbook: Resolving Sev-2 ETL Pipeline Latency and Schema Failures](./05-troubleshooting-runbook.md)
* [Release Notes: Cloud Data Platform v4.2](./09-release-notes.md)
