# Sample Output (`SANDBOX_MODE=true`)

Sanitized output from `Finalize Run Summary Output` during a sandbox test run:

```json
{
  "run_id": "run_2026-11-29T04-38-00-000Z",
  "timestamp": "2026-11-29T04:38:01.920Z",
  "sandbox_mode": true,
  "status": "COMPLETED",
  "qualified_events_count": 2,
  "skipped_events_count": 1,
  "deduped_events_count": 0,
  "total_planned": 4,
  "total_sent": 0,
  "channels": {
    "linkedin": {
      "enabled": true,
      "planned": 1,
      "sent": 0,
      "errors": []
    },
    "google_ads": {
      "enabled": true,
      "planned": 1,
      "sent": 0,
      "errors": []
    },
    "meta_capi": {
      "enabled": true,
      "planned": 2,
      "sent": 0,
      "errors": []
    }
  },
  "sandbox_planned_samples": [
    {
      "channel": "google_ads",
      "count": 1,
      "sample": {
        "conversionAction": "customers/1234567890/conversionActions/1111111111",
        "gclid": "TEST_gclid_sample_01",
        "conversionDateTime": "2026-11-29 04:15:00+00:00",
        "conversionValue": 15000,
        "currencyCode": "USD",
        "orderId": "deal_5001_CLOSED_WON"
      }
    }
  ],
  "errors": [],
  "digest_text": "*HubSpot Offline CAPI Feedback Loop* (`run_2026-11-29T04-38-00-000Z`) - *COMPLETED*\n• Mode: SANDBOX_MODE (dry-run, no external ad writes)\n• Qualified Events: 2 | Skipped (No PII/Click ID): 1 | Deduped: 0\n• Sent: 0 | Planned (Sandbox): 4 | Errors: 0",
  "slack_notified": false
}