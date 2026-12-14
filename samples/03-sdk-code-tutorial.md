# Python SDK Tutorial: Automated Anomaly Detection Pipeline

This tutorial demonstrates how to use the TelemetryStream Python SDK to ingest real-time sensor readings, detect statistical anomalies using rolling Z-scores, and trigger webhook alerts.

## What You Will Build

By the end of this tutorial, you will have a Python script that:
1. Connects to a live telemetry stream using the `telemetrystream` SDK.
2. Evaluates incoming equipment metrics against a rolling baseline window.
3. Logs anomaly events to a SQL table and dispatches an automated webhook alert when thresholds are exceeded.

---

## Prerequisites

* **Python 3.10+**
* A valid API key from your TelemetryStream workspace (`TS_API_KEY`)
* Basic familiarity with Python, pandas, and REST webhooks

---

## Step 1: Install the SDK and Dependencies

Install the official `telemetrystream` client library along with `pandas` for rolling window calculations:

```bash
pip install telemetrystream pandas requests
```

Export your API key as an environment variable:

```bash
export TS_API_KEY="ts_live_98a7b6c5d4e3f2a1"
```

---

## Step 2: Initialize the Client and Fetch Telemetry

Create a file named `detect_anomalies.py` and initialize the SDK client to retrieve the last 60 minutes of sensor metrics for a target machine:

```python
import os
import pandas as pd
import requests
from telemetrystream import TelemetryClient

API_KEY = os.environ.get("TS_API_KEY")
WEBHOOK_URL = "https://example.com"

client = TelemetryClient(api_key=API_KEY)

def fetch_recent_metrics(device_id: str, window_minutes: int = 60) -> pd.DataFrame:
    """Retrieves time-series telemetry records for a specific device."""
    records = client.metrics.query(
        device_id=device_id,
        metric_names=["spindle_temp_c", "vibration_mm_s"],
        lookback_minutes=window_minutes
    )
    df = pd.DataFrame(records)
    df["timestamp"] = pd.to_datetime(df["timestamp"])
    return df.sort_values("timestamp").reset_index(drop=True)
```

---

## Step 3: Calculate Rolling Z-Scores

Add a detection function that computes a 15-point rolling mean and standard deviation. Any reading with an absolute Z-score greater than `3.0` is flagged as an anomaly.

```python
def flag_anomalies(df: pd.DataFrame, column: str, threshold: float = 3.0) -> pd.DataFrame:
    """Flags rows where the metric deviates beyond the Z-score threshold."""
    rolling_mean = df[column].rolling(window=15, min_periods=5).mean()
    rolling_std = df[column].rolling(window=15, min_periods=5).std()

    df["z_score"] = (df[column] - rolling_mean) / rolling_std
    anomalies = df[df["z_score"].abs() > threshold].copy()
    return anomalies
```

### Parameter Reference

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `df` | `pd.DataFrame` | Required | Time-sorted telemetry DataFrame |
| `column` | `str` | Required | Target metric column name to evaluate |
| `threshold` | `float` | `3.0` | Number of standard deviations required to trigger an alert |

---

## Step 4: Dispatch Webhook Alerts

Add a notification handler and main execution loop to alert on-call engineers whenever an anomaly is detected:

```python
def send_alert(device_id: str, anomaly_row: pd.Series) -> None:
    """Sends a structured JSON alert payload to the configured webhook."""
    payload = {
        "severity": "WARNING",
        "device_id": device_id,
        "timestamp": anomaly_row["timestamp"].isoformat(),
        "metric": "spindle_temp_c",
        "observed_value": round(float(anomaly_row["spindle_temp_c"]), 2),
        "z_score": round(float(anomaly_row["z_score"]), 2),
        "message": f"Abnormal temperature spike detected on {device_id}."
    }
    response = requests.post(WEBHOOK_URL, json=payload, timeout=5)
    response.raise_for_status()

if __name__ == "__main__":
    target_device = "CNC-MILL-04"
    telemetry_df = fetch_recent_metrics(target_device)
    detected = flag_anomalies(telemetry_df, column="spindle_temp_c")

    if detected.empty:
        print(f"No anomalies detected for {target_device}.")
    else:
        for _, row in detected.iterrows():
            send_alert(target_device, row)
            print(f"Alert sent for timestamp {row['timestamp']} (Z-score: {row['z_score']:.2f})")
```

---

## Step 5: Verify the Output

Run the script from your terminal:

```bash
python detect_anomalies.py
```

### Expected Console Output

```text
Alert sent for timestamp 2026-12-14T14:22:00Z (Z-score: 3.41)
```

---

## Best Practices

* **Avoid alert fatigue:** Deduplicate consecutive anomaly alerts for the same device within a 10-minute cooldown window.
* **Handle missing telemetry:** Validate that `rolling_std` is non-zero before dividing to prevent `NaN` values during idle machine periods.
* **Schedule reliably:** Run this script on a 1-minute cron schedule or deploy it as a serverless function triggered by incoming stream batches.

---

## Related Documentation

* [SOP: Real-Time Production Telemetry Monitoring and Alert Triage](./06-standard-operating-procedure.md)
* [Enterprise Cloud Data Lakehouse Architecture](./04-system-architecture.md)
