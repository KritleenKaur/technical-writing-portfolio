# Release Notes: Cloud Data Platform v4.2

* **Release Date:** December 14, 2026
* **Version:** `v4.2.0`
* **Target Audience:** Data Engineers, Platform Administrators, Analytics Consumers

---

## Highlights

Version `4.2.0` introduces automated schema evolution for Silver lakehouse pipelines, faster serverless SQL query caching, and self-service token rotation for API integrations.

---

## New Features

### Automated Schema Evolution in Silver Pipelines
* **What's New:** Ingestion jobs can now automatically detect and append new nullable columns from upstream JSON and Parquet payloads without failing scheduled runs.
* **Why It Matters:** Eliminates manual pipeline restarts during non-breaking upstream deployments while still quarantining incompatible data type changes.
* **How to Enable:** Add `merge_schema: true` under the `destination` block in your pipeline YAML configuration.

### Self-Service API Token Rotation
* **What's New:** Workspace administrators can now generate and rotate service account tokens directly from **Settings** > **API Credentials** with configurable expiration windows (30, 60, or 90 days).
* **Related Docs:** See [User Authentication and Token API Reference](./01-rest-api-reference.md).

---

## Performance Improvements

* **Serverless SQL Query Caching:** Repeated BI dashboard queries against Gold tables now leverage incremental result caching, reducing average query latency by **32%**.
* **Idle Cluster Auto-Termination:** Reduced default interactive cluster idle timeout from 15 minutes to **5 minutes**, lowering compute spend during off-peak hours.
* **Webhook Alert Deduplication:** Added a configurable cooldown window (`cooldown_seconds`) to anomaly alerts to prevent duplicate notifications during sustained threshold breaches.

---

## Bug Fixes

* **Fixed (`#4812`):** Resolved an issue where null partition keys in `commerce_orders` caused uneven Spark task skew during peak promotional hours.
* **Fixed (`#4839`):** Corrected timezone offset handling for `UTC-05:00` timestamps in automated end-of-shift summary reports.
* **Fixed (`#4851`):** Fixed a UI bug in the Lineage Explorer where downstream Gold views appeared disconnected after a table rename.

---

## Breaking Changes and Deprecations

> **Action Required Before February 1, 2027:** Legacy `/v1/auth/token` endpoints are deprecated in `v4.2.0` and will be retired on February 1, 2027.

* **Migration Path:** Update all client applications and automated scripts to use the `/v2/auth/token` endpoint, which enforces short-lived JWT access tokens and single-use refresh token rotation.
* **Deprecated CLI Flag:** The `--legacy-csv-parser` flag in `lakehouse-cli` has been removed. Use `--format csv --strict-schema` instead.

---

## Upgrade Notes

* **SaaS Workspaces:** Automatically upgraded to `v4.2.0` during the scheduled maintenance window with zero downtime.
* **CLI Users:** Upgrade your local CLI client to `v4.2.0` by running:
  ```bash
  pip install --upgrade lakehouse-cli==4.2.0
  ```

---

## Related Documentation

* [Enterprise Cloud Data Lakehouse Architecture](./04-system-architecture.md)
* [Runbook: Resolving Sev-2 ETL Pipeline Latency and Schema Failures](./05-troubleshooting-runbook.md)

