# Runbook: Resolving Sev-2 ETL Pipeline Latency and Schema Failures

* **Alert Name:** `ETL_PIPELINE_SLA_BREACH` / `SILVER_SCHEMA_VALIDATION_FAILED`
* **Severity:** Sev-2 (High — Production data delayed beyond 30-minute SLA)
* **Target Audience:** On-Call Data Engineers, SREs, Production Support

---

## 1. Symptoms and Business Impact

When this alert triggers, downstream Gold reporting tables and executive BI dashboards stop receiving fresh data.

* **Primary Symptom:** The hourly `commerce_orders_silver` orchestration job fails with `AnalysisException: Schema mismatch detected` or exceeds its 30-minute execution threshold.
* **User Impact:** Operational dashboards display stale metrics, though live customer-facing checkout transactions are unaffected.

---

## 2. Triage and Initial Diagnostics (First 5 Minutes)

### Step 2.1: Acknowledge the Alert and Check Pipeline Logs
1. Acknowledge the incident in your incident management console within 5 minutes to halt automated escalation.
2. Open the orchestration run logs for `commerce_orders_silver` and inspect the `stderr` stack trace for the failing task.

### Step 2.2: Verify Upstream Ingestion Freshness
Run the following SQL query against the Bronze landing table to confirm whether raw data is still arriving from the upstream streaming broker:

```sql
SELECT
  MAX(ingestion_timestamp) AS latest_record_utc,
  COUNT(*) AS records_last_hour
FROM bronze.commerce_orders_raw
WHERE ingestion_timestamp >= CURRENT_TIMESTAMP - INTERVAL '1' HOUR;
```

* **If `records_last_hour` is `0`:** The issue is upstream in the ingestion broker. Escalate immediately to the **Streaming Platform Team** (see Section 5).
* **If `records_last_hour` is greater than `0`:** Upstream ingestion is healthy. Proceed to Section 3 based on the error type in the logs.

---

## 3. Root Cause Resolution

### Scenario A: Upstream Schema Drift (`Schema mismatch detected`)

**Cause:** An upstream service deployed a new column or altered a column data type (for example, changing `discount_amount` from `INT` to `DECIMAL`) without notifying downstream consumers.

1. Inspect the quarantined records in the dead-letter path to identify the offending column:
   ```sql
   SELECT
     error_reason,
     raw_payload,
     COUNT(*) AS failed_rows
   FROM bronze.commerce_orders_quarantine
   WHERE quarantine_date = CURRENT_DATE
   GROUP BY error_reason, raw_payload
   LIMIT 10;
   ```
2. If the change is an additive, nullable column, enable schema evolution on the target Silver table:
   ```sql
   ALTER TABLE silver.commerce_orders
   SET TBLPROPERTIES ('delta.autoOptimize.optimizeWrite' = 'true');
   ```
3. Re-trigger the failed job with `--merge-schema true` enabled:
   ```bash
   lakehouse-cli jobs run-now --job-id 4082 --param merge_schema=true
   ```
4. Log a follow-up ticket with the upstream API team to enforce pre-deployment schema contract checks.

---

### Scenario B: Data Skew and Job Latency (`SLA Breach > 30 Minutes`)

**Cause:** A sudden surge in promotional order volume or null partition keys caused uneven task distribution across Spark executors.

1. Open the Spark UI **Stages** tab for the active run and compare **Median Task Duration** against **Max Task Duration**.
2. If Max Task Duration is more than 10x the median, check for null or default join keys in the current batch:
   ```sql
   SELECT
     customer_region_id,
     COUNT(*) AS row_count
   FROM bronze.commerce_orders_raw
   WHERE batch_id = '\${FAILED_BATCH_ID}'
   GROUP BY customer_region_id
   ORDER BY row_count DESC
   LIMIT 5;
   ```
3. Enable Adaptive Query Execution (AQE) skew join optimization and re-run the batch:
   ```bash
   lakehouse-cli jobs run-now --job-id 4082 --conf spark.sql.adaptive.skewJoin.enabled=true
   ```

---

## 4. Verification and Recovery Checklist

Before closing the Sev-2 incident ticket, confirm all four checks pass:

- [ ] The `commerce_orders_silver` job completes with status `SUCCEEDED`.
- [ ] Downstream `gold.daily_sales_summary` refresh completes without errors.
- [ ] Row counts between Bronze and Silver match within the expected 99.9% threshold:
  ```sql
  SELECT
    (SELECT COUNT(*) FROM bronze.commerce_orders_raw WHERE batch_date = CURRENT_DATE) AS bronze_count,
    (SELECT COUNT(*) FROM silver.commerce_orders WHERE order_date = CURRENT_DATE) AS silver_count;
  ```
- [ ] Post a resolution summary in the `#incident-response` channel and close the incident alert.

---

## 5. Escalation Matrix

| Escalation Path | Trigger Condition | Contact Channel |
| :--- | :--- | :--- |
| **Streaming Platform Team** | Zero rows arriving in Bronze table for > 15 minutes | `#oncall-streaming` |
| **Upstream Checkout Service** | Incompatible breaking data type changes in core ID fields | `#oncall-commerce-api` |
| **Data Engineering Lead** | Pipeline remains blocked for > 60 minutes | Page via Incident Console |

---

## Related Documentation

* [Enterprise Cloud Data Lakehouse Architecture](./04-system-architecture.md)
* [Release Notes: Cloud Data Platform v4.2](./09-release-notes.md)
