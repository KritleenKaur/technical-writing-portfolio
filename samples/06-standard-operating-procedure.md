# SOP: Real-Time Production Telemetry Monitoring and Alert Triage

* **SOP ID:** `OPS-TEL-014`
* **Effective Date:** December 1, 2026
* **Review Cycle:** Quarterly
* **Owner:** Production Operations and Engineering Team
* **Target Audience:** Shift Supervisors, Machine Operators, Floor Technicians

---

## 1. Purpose

This Standard Operating Procedure (SOP) defines the required steps for monitoring real-time equipment telemetry dashboards, acknowledging automated anomaly alerts, and executing safe response actions on the production floor. Following this procedure prevents unplanned equipment downtime and ensures consistent shift handoffs.

---

## 2. Scope and Responsibilities

This procedure applies to all automated CNC machining cells connected to the Plant Telemetry Monitoring System across Day, Evening, and Weekend shifts.

| Role | Responsibility |
| :--- | :--- |
| **Machine Operator** | Monitors workstation status indicators, performs initial visual checks on warning alerts, and logs corrective actions |
| **Shift Supervisor** | Reviews recurring alerts, authorizes planned maintenance pauses, and signs off on shift handoff summaries |
| **Controls / Data Engineer** | Maintains telemetry ingestion pipelines, calibrates anomaly thresholds, and investigates sensor dropouts |

---

## 3. Safety Requirements

> **CRITICAL SAFETY WARNING:** Never bypass safety interlocks, reach into an active machining enclosure, or clear a Critical Fault alarm before verifying that the spindle has come to a complete stop and Lockout/Tagout (LOTO) procedures are followed where required.

* Wear approved safety glasses and hearing protection at all times on the production floor.
* Treat any sudden sensor dropout accompanied by abnormal vibration or noise as an immediate stop condition.

---

## 4. Procedure

### 4.1 Shift Startup Verification (First 10 Minutes of Shift)

1. Open the **Live Floor Telemetry Dashboard** on the cell terminal and verify that your assigned workstation displays a green **`ONLINE`** status badge.
2. Confirm that **Spindle Temperature**, **Vibration Velocity**, and **Coolant Pressure** readings are updating every 5 seconds.
3. Review the **Prior Shift Handoff Log** for any open warnings or scheduled preventive maintenance windows.
4. If a workstation displays **`NO DATA`** for more than 2 minutes, notify the Shift Supervisor immediately and log a sensor connectivity ticket.

---

### 4.2 Responding to Automated Anomaly Alerts

When the anomaly detection pipeline flags an out-of-range reading, the dashboard triggers an audible chime and displays a color-coded banner. Follow the action matrix below based on alert severity:

| Alert Level | Trigger Condition | Required Response Time | Mandatory Action |
| :--- | :--- | :--- | :--- |
| **Tier 1: Advisory (Yellow)** | Metric deviates slightly from baseline (`Z-score 2.5 to 3.0`) for 30+ seconds | Within 10 minutes | Inspect coolant flow, chip evacuation, and tool wear during the next cycle pause. Log observation in the terminal. |
| **Tier 2: Warning (Orange)** | Sustained temperature or vibration spike (`Z-score > 3.0`) | Within 3 minutes | Place machine in **Feed Hold** at the end of the current pass. Inspect spindle load and tooling. Do not resume until metrics return to normal range for 2 consecutive minutes. |
| **Tier 3: Critical Fault (Red)** | Hardware limit breach or rapid thermal runaway | Immediate | Press **Cycle Stop / E-Stop** per machine safety protocol. Notify Shift Supervisor and Maintenance immediately. |

---

### 4.3 Logging Corrective Actions

Every Tier 2 (Warning) or Tier 3 (Critical Fault) alert requires a brief resolution entry before clearing the banner:

1. Select **Acknowledge and Log** on the alert banner.
2. Choose the verified root cause from the dropdown menu (for example: *Worn Insert*, *Low Coolant Level*, *Material Variance*, or *Sensor Drift*).
3. Enter a one-sentence description of the corrective action taken and select **Save Record**.
4. Verify that the automated telemetry report updates the incident status to **`RESOLVED`**.

---

### 4.4 End-of-Shift Handoff

1. Confirm all active alerts from your shift are either resolved or documented as open handoff items.
2. Verify that the automated end-of-shift telemetry summary report has generated cleanly without requiring manual log entry.
3. Briefly review any open Tier 1 or Tier 2 items with the incoming operator.

---

## 5. Escalation Contacts

* **Immediate Floor Safety or Critical Equipment Fault:** Contact Shift Supervisor via radio Channel 1.
* **Telemetry Dashboard or Sensor Connectivity Issues:** Submit an urgent ticket to **Controls and Data Engineering** (`ops-telemetry@example-mfg.com`).

---

## Related Documentation

* [Python SDK Tutorial: Automated Anomaly Detection Pipeline](./03-sdk-code-tutorial.md)
* [Runbook: Resolving Sev-2 ETL Pipeline Latency and Schema Failures](./05-troubleshooting-runbook.md)
