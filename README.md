# n8n-hubspot-offline-conversion-capi-feedback-loop

An automated n8n workflow that streams HubSpot lifecycle stage milestones (`SQL`, `OPPORTUNITY`, `CLOSED_WON`) with SHA-256 hashed PII and ad click/tracking identifiers back to LinkedIn Conversions API, Google Ads Offline Click Conversions, and Meta Conversions API (CAPI) so ad delivery algorithms optimize on qualified pipeline and realized revenue rather than top-of-funnel leads.

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion--reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Optimizing paid acquisition solely on form fills or raw leads trains ad platforms to chase low-intent volume instead of pipeline and closed revenue. Streaming verified HubSpot lifecycle milestones back to LinkedIn, Google Ads, and Meta closes the feedback loop—while protecting customer privacy, ad budgets, and CRM stability through strict engineering controls.

| Design Concern | Problem in Naive Pipelines | Solution in This Workflow |
| :--- | :--- | :--- |
| **Reliability** | Transient HTTP `429` rate limits, `5xx` outages, or network blips abort sync runs and drop conversion signals. | Exponential backoff retries (`RETRY_MAX_ATTEMPTS`, `RETRY_BASE_DELAY_MS`), `260ms` pacing between HubSpot search/association/batch calls, and isolated per-channel error capture (`errors` array) without crashing healthy channels. |
| **Idempotency** | Overlapping lookback windows or repeated cron/webhook runs double-count conversions across runs or stages. | Combines deterministic event IDs (`contact_<id>_SQL`, `deal_<id>_OPPORTUNITY`, `deal_<id>_CLOSED_WON`), a 14-day workflow static-data ledger (`$getWorkflowStaticData('global').sent_ledger`) in live mode, and stage separation (`SQL` from SQL-entry contacts; `OPPORTUNITY` and `CLOSED_WON` from deals). |
| **Safety Gates** | Accidental executions or untrusted webhook parameters can push premature conversion signals or spam Slack alerts. | Defaults `SANDBOX_MODE=true`; webhook payloads can only force sandbox ON (`sandbox_mode: true`), never override `SANDBOX_MODE=true` in `$env` to OFF. Fails fast if no ad platform is configured and posts Slack digests only when `SANDBOX_MODE=false` and `SLACK_WEBHOOK_URL` is set. |
| **Observability** | Silent API failures, partial Google Ads rejections, or leaked secrets/URLs blind RevOps teams and expose credentials. | Validates secrets in config without passing them downstream; reads `SLACK_WEBHOOK_URL` directly inside `Post Slack Run Digest`; strips internal fields in `Finalize Run Summary Output`; and reports `qualified_events_count`, `skipped_events_count`, `deduped_events_count`, `total_planned`, `total_sent`, and per-channel `errors`. |
| **Schema & Data Integrity** | Raw emails/phones, inconsistent casing, expired API versions, or mismatched timestamp formats break platform ingestion. | Lowercases and trims PII before SHA-256 hashing (with a pure-JS fallback when `require('crypto')` is unavailable), normalizes phone numbers to digits, pins LinkedIn/Google Ads/Meta API versions in `$env`, formats Google Ads timestamps as `YYYY-MM-DD HH:mm:ss+00:00`, and sends only one click ID field per Google Ads conversion. |
| **Failure Modes** | Records missing click IDs or PII, empty lookback windows, or partially configured ad channels cause confusing errors. | Skips records without hashed PII or click IDs (`skipped_events_count`), routes empty qualified event sets cleanly to `Build No-Events Run Summary` (`NO_QUALIFIED_EVENTS`), and captures partial failures or channel errors without halting remaining platforms. |

## Architecture & Node Breakdown

![Workflow Overview](assets/workflow-overview.png)

### ASCII Flow Diagram

```text
[Every 30m Lifecycle Sync Schedule] --+
                                      +--> [Normalize & Validate Config]
[Manual / On-Demand CAPI Webhook] ----+                 |
                                                        v
                         [Fetch HubSpot Lifecycle & Deal Milestones]
                                                        |
                                                        v
                         [Hash PII & Normalize Milestone Events]
                                                        |
                                            [Has Qualified Milestone Events?]
                                            /                              \
                                       (true)                              (false)
                                        /                                    \
                                       v                                      v
           [Dispatch Hashed Events to LinkedIn, Google & Meta]     [Build No-Events Run Summary]
                                       |                                      |
                                       +---------------> [Build Observability & Slack Digest] <---------------+
                                                                              |
                                                                              v
                                                                 [Should Post Slack Alert?]
                                                                 /                        \
                                                            (true)                        (false)
                                                             /                              \
                                                            v                                |
                                                [Post Slack Run Digest]                      |
                                                             \                               |
                                                              +------> [Finalize Run Summary Output] <-------+
```

### Mermaid Diagram

```mermaid
flowchart TD
    A["Every 30m Lifecycle Sync Schedule"] --> C["Normalize & Validate Config"]
    B["Manual / On-Demand CAPI Webhook"] --> C
    C --> D["Fetch HubSpot Lifecycle & Deal Milestones"]
    D --> E["Hash PII & Normalize Milestone Events"]
    E --> F{"Has Qualified Milestone Events?"}
    F -- "Yes" --> G["Dispatch Hashed Events to LinkedIn, Google & Meta"]
    F -- "No" --> H["Build No-Events Run Summary"]
    G --> I["Build Observability & Slack Digest"]
    H --> I
    I --> J{"Should Post Slack Alert?"}
    J -- "Yes" --> K["Post Slack Run Digest"]
    J -- "No" --> L["Finalize Run Summary Output"]
    K --> L
```

### Stage-by-Stage Breakdown

1. **Triggers (`Every 30m Lifecycle Sync Schedule`, `Manual / On-Demand CAPI Webhook`)**
   - `Every 30m Lifecycle Sync Schedule` (`n8n-nodes-base.scheduleTrigger`, `typeVersion: 1.2`) triggers every 30 minutes (`*/30 * * * *`).
   - `Manual / On-Demand CAPI Webhook` (`n8n-nodes-base.webhook`, `typeVersion: 2`) listens on HTTP `POST` `/webhook/hubspot-offline-capi-sync` using `headerAuth` (`YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`) with `responseMode: "lastNode"`.
2. **Configuration & Guardrail Normalization (`Normalize & Validate Config`)**
   - Checks `$env` access in Code nodes (`N8N_BLOCK_ENV_ACCESS_IN_NODE` must not block `$env`).
   - Enforces `SANDBOX_MODE=true` by default (`parseBool(env.SANDBOX_MODE, true) || parseBool(body.sandbox_mode, false)`).
   - Validates `HUBSPOT_ACCESS_TOKEN`, normalizes `target_milestones` (`SQL`, `OPPORTUNITY`, `CLOSED_WON`), parses `sql_value` (`SQL_CONVERSION_VALUE`), verifies at least one ad platform is configured, normalizes pinned API versions (`LINKEDIN_API_VERSION` default `202605`, `GOOGLE_ADS_API_VERSION` default `v26`, `META_GRAPH_API_VERSION` default `v25.0`), and omits secrets and `SLACK_WEBHOOK_URL` from downstream JSON.
3. **HubSpot Milestone Fetching (`Fetch HubSpot Lifecycle & Deal Milestones`)**
   - Queries contacts that entered SQL inside `[since_iso, now]` via `hs_lifecyclestage_salesqualifiedlead_date GTE sinceMs` (`/crm/v3/objects/contacts/search`) with pagination (`limit: 100`, capped by `max_batch_events`, up to 10 pages, `260ms` delay).
   - Queries deals created in the window (`createdate GTE sinceMs` for `OPPORTUNITY`) and/or won with a close date in the window (`hs_is_closed_won EQ 'true'` and `closedate GTE sinceMs` for `CLOSED_WON`) via `/crm/v3/objects/deals/search`.
   - Batch-reads deal-to-contact associations in groups of 100 (`/crm/v4/associations/deals/contacts/batch/read`) and batch-reads any associated contacts not already loaded (`/crm/v3/objects/contacts/batch/read`).
4. **PII Hashing, Normalization & Gate (`Hash PII & Normalize Milestone Events`, `Has Qualified Milestone Events?`)**
   - Extracts `SQL` events from `sql_contact_ids` using `sql_value` and `hs_lifecyclestage_salesqualifiedlead_date`.
   - Extracts `OPPORTUNITY` (from deal `createdate >= sinceMs`) and `CLOSED_WON` (from won deals with `closedate >= sinceMs`) events from `deals_list`, selecting the first associated contact that has usable hashed PII or click/tracking IDs.
   - Computes lowercase SHA-256 hex hashes for trimmed/lowercased email, phone digits (minimum 7 digits), first name, and last name (using `crypto` when available, with a pure-JS SHA-256 fallback).
   - Skips records lacking any hashed PII or click ID (`MISSING_HASHED_PII_AND_CLICK_IDS`), strips bulky raw HubSpot collections (`contacts_by_id`, `deals_list`, `sql_contact_ids`), caps qualified events at `max_batch_events`, and routes via `Has Qualified Milestone Events?`.
5. **Multi-Platform CAPI Dispatch & No-Events Branch (`Dispatch Hashed Events to LinkedIn, Google & Meta`, `Build No-Events Run Summary`)**
   - Maintains a 14-day static-data deduplication ledger (`$getWorkflowStaticData('global').sent_ledger`) for live runs (`sandbox_mode === false`) keyed by `<channel>:<event_id>` (persists on active workflow runs; manual test runs do not persist workflow static data).
   - **LinkedIn:** Sends `BATCH_CREATE` (`X-RestLi-Method: BATCH_CREATE`, `LinkedIn-Version: <linkedin_version>`) to `https://api.linkedin.com/rest/conversionEvents` for events with a matching milestone rule URN and `SHA256_EMAIL` and/or `LINKEDIN_FIRST_PARTY_ADS_TRACKING_UUID` (`li_fat_id` or `hs_linkedin_click_id`).
   - **Google Ads:** Normalizes numeric conversion action IDs to `customers/<id>/conversionActions/<id>` when needed, formats `conversionDateTime` as `YYYY-MM-DD HH:mm:ss+00:00` without milliseconds, sets a single click identifier field (`gclid`, `wbraid`, or `gbraid`), posts with `partialFailure: true` to `https://googleads.googleapis.com/<google_ads_version>/customers/<customerIdDigits>:uploadClickConversions`, and checks `partialFailureError`.
   - **Meta CAPI:** Sends `system_generated` events to `https://graph.facebook.com/<meta_graph_version>/<pixelId>/events` with SHA-256 `em`, `ph`, `fn`, `ln` arrays and `fbc`/`fbp` click fields.
   - When `sandbox_mode` is `true`, records planned counts and up to 6 sample payloads (`sandbox_planned_samples`) without sending external ad requests or mutating the ledger.
   - When no qualified events exist, `Build No-Events Run Summary` produces `status: "NO_QUALIFIED_EVENTS"`.
6. **Observability, Slack Alert & Output Finalization (`Build Observability & Slack Digest`, `Should Post Slack Alert?`, `Post Slack Run Digest`, `Finalize Run Summary Output`)**
   - Builds `digest_text` and `slack_payload`, routes through `Should Post Slack Alert?`, reads `SLACK_WEBHOOK_URL` directly inside `Post Slack Run Digest` when `should_notify_slack` is `true`, and strips internal fields (`should_notify_slack`, `slack_payload`) in `Finalize Run Summary Output` while setting `slack_notified`.

## Prerequisites & Required Scopes / Credentials

### HubSpot Private App Scopes & Properties

- **Scopes:** `crm.objects.contacts.read`, `crm.objects.deals.read` (plus association read access for deal-to-contact relationships).
- **Contact Properties Read:** `email`, `firstname`, `lastname`, `phone`, `lifecyclestage`, `hs_lifecyclestage_salesqualifiedlead_date`, `hs_linkedin_click_id`, `li_fat_id`, `gclid`, `wbraid`, `gbraid`, `fbc`, `fbp`.
- **Deal Properties Read:** `dealname`, `dealstage`, `hs_is_closed`, `hs_is_closed_won`, `amount`, `closedate`, `createdate`.

### Ad Platform & Webhook Credentials

- **Webhook Header Auth Credential (`YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`):** Configure an n8n `Header Auth` credential on `Manual / On-Demand CAPI Webhook` before exposing the webhook endpoint.
- **HubSpot Private App Token (`HUBSPOT_ACCESS_TOKEN`):** Required environment variable in `$env`.
- **LinkedIn Conversions API:** `LINKEDIN_ACCESS_TOKEN` (enables the channel in config), plus `LINKEDIN_CONVERSION_RULE_SQL`, `LINKEDIN_CONVERSION_RULE_OPPORTUNITY`, and `LINKEDIN_CONVERSION_RULE_CLOSED_WON` (and `LINKEDIN_AD_ACCOUNT_URN` for account reference).
- **Google Ads Offline Conversions:** `GOOGLE_ADS_DEVELOPER_TOKEN`, `GOOGLE_ADS_ACCESS_TOKEN`, `GOOGLE_ADS_CUSTOMER_ID`, and `GOOGLE_ADS_CONVERSION_ACTION_SQL` (enables the channel in config), plus optional `GOOGLE_ADS_LOGIN_CUSTOMER_ID`, `GOOGLE_ADS_CONVERSION_ACTION_OPPORTUNITY`, and `GOOGLE_ADS_CONVERSION_ACTION_CLOSED_WON`.
- **Meta Conversions API (CAPI):** `META_PIXEL_ID` and `META_CAPI_ACCESS_TOKEN` (enables the channel in config), plus optional `META_EVENT_NAME_SQL`, `META_EVENT_NAME_OPPORTUNITY`, and `META_EVENT_NAME_CLOSED_WON`.
- **Slack Incoming Webhook:** `SLACK_WEBHOOK_URL` (read in `Post Slack Run Digest` when `SANDBOX_MODE=false`).

### n8n Version & Runtime Settings

- Self-hosted or cloud **n8n** supporting Code nodes (`typeVersion: 2`), `$env` access (`N8N_BLOCK_ENV_ACCESS_IN_NODE` must not block `$env`), `$getWorkflowStaticData('global')`, and `this.helpers.httpRequest` or `fetch`.
- Outbound HTTPS connectivity from n8n to `api.hubapi.com` and any enabled ad/reporting endpoints (`api.linkedin.com`, `googleads.googleapis.com`, `graph.facebook.com`, `hooks.slack.com`).

### Pre-Run Checklist

- [ ] Confirm `$env` is accessible in Code nodes (`N8N_BLOCK_ENV_ACCESS_IN_NODE` is not blocking `$env`).
- [ ] Attach a valid `Header Auth` credential (`YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL`) to `Manual / On-Demand CAPI Webhook`.
- [ ] Set `HUBSPOT_ACCESS_TOKEN`, at least one ad platform's credentials/variables, and `SANDBOX_MODE=true` in `$env`.
- [ ] Verify HubSpot contacts/deals have populated emails/phones or click IDs (`gclid`, `wbraid`, `gbraid`, `li_fat_id` / `hs_linkedin_click_id`, `fbc`, `fbp`) and valid milestone timestamps.
- [ ] Confirm conversion rules/actions exist in LinkedIn, Google Ads, and Meta before setting `SANDBOX_MODE=false`.

## Quick Start & Staged Go-Live Steps

### Stage 1: Import & Keep Sandbox Mode Active

1. Import `workflow.json` into n8n and keep the workflow inactive (`active: false`).
2. Configure environment variables from `.env.example` with `SANDBOX_MODE=true`.
3. Attach your `Header Auth` credential to `Manual / On-Demand CAPI Webhook`.

### Stage 2: Run a Controlled Sandbox Webhook Smoke Test

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-offline-capi-sync" \
  -H "Content-Type: application/json" \
  -H "YOUR_HEADER_AUTH_HEADER: YOUR_HEADER_AUTH_SECRET" \
  -d '{
    "run_id": "smoke_sandbox_001",
    "sandbox_mode": true,
    "lookback_minutes": 1440,
    "max_batch_events": 10,
    "target_milestones": "SQL,OPPORTUNITY,CLOSED_WON"
  }'
```

Confirm in the response:
- `sandbox_mode` is `true` and `slack_notified` is `false`
- `total_sent` is `0` and `total_planned` shows planned counts per enabled channel
- `sandbox_planned_samples` shows formatted payloads with SHA-256 hashed PII

### Stage 3: Single-Channel Live Verification

1. Set `SANDBOX_MODE=false` in `$env` with a small `MAX_BATCH_EVENTS=5` and `LOOKBACK_MINUTES=60`.
2. Execute a test run and verify `channels.<channel>.sent`, `deduped_events_count`, and `errors`.
3. Confirm event ingestion in your ad platform's conversion diagnostics before enabling all channels.

### Stage 4: Enable Full Multi-Channel & Scheduled Sync

1. Set production thresholds (`LOOKBACK_MINUTES=60`, `MAX_BATCH_EVENTS=100`, `SANDBOX_MODE=false`, and `SLACK_WEBHOOK_URL` if desired).
2. Activate the workflow so `Every 30m Lifecycle Sync Schedule` (`*/30 * * * *`) runs automatically.

## Configuration / Environment Variables & Parameters

| Variable / Payload Key | Type | Default | Behavior & Operational Notes |
| :--- | :--- | :--- | :--- |
| `HUBSPOT_ACCESS_TOKEN` (env only) | string | `""` (required) | HubSpot Private App bearer token read from `$env` in `Fetch HubSpot Lifecycle & Deal Milestones`. |
| `SANDBOX_MODE` / `sandbox_mode` | boolean | `true` | Defaults to `true`. Webhook `sandbox_mode: true` forces sandbox ON; only `SANDBOX_MODE=false` in `$env` allows live dispatch and Slack alerts. |
| `LOOKBACK_MINUTES` / `lookback_minutes` | number | `60` | Lookback window (`5` to `10080` minutes) for SQL entry date, deal creation date, and deal close date. |
| `MAX_BATCH_EVENTS` / `max_batch_events` | number | `100` | Maximum milestone events (`1` to `500`) normalized and dispatched per run. |
| `TARGET_MILESTONES` / `target_milestones` | string | `"SQL,OPPORTUNITY,CLOSED_WON"` | Comma-separated subset of `SQL`, `OPPORTUNITY`, and `CLOSED_WON`. |
| `SQL_CONVERSION_VALUE` (env only) | number | `0` | Conversion value (`0` to `1000000000`) assigned to `SQL` milestone events. |
| `DEFAULT_CURRENCY` (env only) | string | `"USD"` | Uppercase currency code attached to conversion events. |
| `RETRY_MAX_ATTEMPTS` / `retry_max_attempts` | number | `3` | Retry attempts (`1` to `8`) on HTTP `429`, `5xx`, or network (`0`) errors. |
| `RETRY_BASE_DELAY_MS` / `retry_base_delay_ms` | number | `1500` | Base delay (`250` to `15000` ms) for exponential backoff (`base * 2^(attempt-1)`). |
| `LINKEDIN_ACCESS_TOKEN` & `LINKEDIN_AD_ACCOUNT_URN` (env only) | string | `""` (optional) | `LINKEDIN_ACCESS_TOKEN` enables LinkedIn dispatch; `LINKEDIN_CONVERSION_RULE_*` maps each milestone. |
| `LINKEDIN_API_VERSION` (env only) | string | `"202605"` | Pinned 6-digit LinkedIn REST API version (`LinkedIn-Version` header). |
| `GOOGLE_ADS_DEVELOPER_TOKEN`, `GOOGLE_ADS_ACCESS_TOKEN`, `GOOGLE_ADS_CUSTOMER_ID`, `GOOGLE_ADS_CONVERSION_ACTION_SQL` (env only) | string | `""` (optional) | Enables Google Ads offline click conversion uploads (with optional `GOOGLE_ADS_LOGIN_CUSTOMER_ID` and stage action IDs). |
| `GOOGLE_ADS_API_VERSION` (env only) | string | `"v26"` | Pinned Google Ads API version (`v<digits>`). |
| `META_PIXEL_ID` & `META_CAPI_ACCESS_TOKEN` (env only) | string | `""` (optional) | Enables Meta CAPI dispatch (with optional `META_EVENT_NAME_SQL`, `META_EVENT_NAME_OPPORTUNITY`, `META_EVENT_NAME_CLOSED_WON`). |
| `META_GRAPH_API_VERSION` (env only) | string | `"v25.0"` | Pinned Meta Graph API version (`v<major>.<minor>`). |
| `SLACK_WEBHOOK_URL` (env only) | string | `""` (optional) | Slack Incoming Webhook URL read in `Post Slack Run Digest` when `should_notify_slack` is `true`. |
| `run_id` (payload optional) | string | `run_<timestamp>` | Sanitized (`[^\w.-]`, max 64 chars) identifier in telemetry and Slack digests. |

## Data / Payload / Field / Assertion Reference

### Normalized Internal Milestone Event Schema

```json
{
  "event_id": "deal_9000000101_CLOSED_WON",
  "milestone": "CLOSED_WON",
  "source_object": "deal",
  "source_id": "9000000101",
  "event_time_iso": "2026-11-29T03:15:00.000Z",
  "value": 24000,
  "currency": "USD",
  "hashed_pii": {
    "email_sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
    "phone_sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "first_name_sha256": "",
    "last_name_sha256": ""
  },
  "click_ids": {
    "li_fat_id": "",
    "gclid": "zzz_TEST_gclid_001",
    "wbraid": "",
    "gbraid": "",
    "fbc": "fb.1.1732848000000.zzz_TEST_fbc",
    "fbp": "fb.1.1732848000000.zzz_TEST_fbp"
  }
}
```

### Final Run Summary Output Schema

```json
{
  "run_id": "run_2026-11-29T04-00-00-000Z",
  "timestamp": "2026-11-29T04:00:02.410Z",
  "sandbox_mode": true,
  "status": "COMPLETED",
  "qualified_events_count": 3,
  "skipped_events_count": 1,
  "deduped_events_count": 0,
  "total_planned": 6,
  "total_sent": 0,
  "channels": {
    "linkedin": { "enabled": true, "planned": 2, "sent": 0, "errors": [] },
    "google_ads": { "enabled": true, "planned": 1, "sent": 0, "errors": [] },
    "meta_capi": { "enabled": true, "planned": 3, "sent": 0, "errors": [] }
  },
  "sandbox_planned_samples": [],
  "errors": [],
  "digest_text": "*HubSpot Offline CAPI Feedback Loop* (`run_2026-11-29T04-00-00-000Z`) - *COMPLETED*\n• Mode: SANDBOX_MODE (dry-run, no external ad writes)\n• Qualified Events: 3 | Skipped (No PII/Click ID): 1 | Deduped: 0\n• Sent: 0 | Planned (Sandbox): 6 | Errors: 0",
  "slack_notified": false
}
```

## Error Handling, Rate Limits & Edge Cases

- **Retries & Backoff:** `postJson` retries HTTP `429`, HTTP `5xx`, and status `0` up to `RETRY_MAX_ATTEMPTS` using `RETRY_BASE_DELAY_MS * 2^(attempt - 1)` and redacts query strings from HTTP error URLs, with `260ms` pauses between HubSpot search/association/batch pages.
- **Channel Isolation & Partial Failures:** Each ad platform (`linkedin`, `google_ads`, `meta_capi`) runs inside its own `try/catch` block. Google Ads also inspects `resp?.partialFailureError?.message` and records it in `channels.google_ads.errors` rather than marking those conversions sent.
- **Static-Data Deduplication Ledger:** In live mode (`sandbox_mode === false`), `sent_ledger` in `$getWorkflowStaticData('global')` tracks sent `<channel>:<event_id>` keys for 14 days and increments `deduped_events_count` on repeats. Note that static data persists across scheduled/webhook runs on active workflows, whereas manual test runs in the editor do not persist workflow static data.
- **Records Without Match Keys:** Contacts or deals with no hashed email/phone and no click/tracking IDs are skipped (`skipped_events_count`) rather than sending empty payloads.
- **No Events in Window:** When no qualified events exist, `Has Qualified Milestone Events?` routes to `Build No-Events Run Summary` (`status: "NO_QUALIFIED_EVENTS"`).
- **Rollback & Mitigation:** Because `SANDBOX_MODE` defaults to `true`, sandbox runs make zero external ad calls. If an unintended live event is dispatched, set `SANDBOX_MODE=true` or deactivate the workflow immediately, capture `run_id` and `errors` from execution output, and apply conversion adjustments/reversals in the target ad platform.

## Troubleshooting

| Symptom | Likely Cause | Fix / Resolution |
| :--- | :--- | :--- |
| Error mentioning `N8N_BLOCK_ENV_ACCESS_IN_NODE` | Code node access to `$env` is blocked on your n8n instance. | Enable `$env` access in Code nodes on your n8n instance and restart n8n. |
| Configuration error for `HUBSPOT_ACCESS_TOKEN` or no ad platform configured | Missing `HUBSPOT_ACCESS_TOKEN` or all three ad channels lack required env variables. | Set `HUBSPOT_ACCESS_TOKEN` and at least one ad channel's required variables in `$env`. |
| `status` is `"NO_QUALIFIED_EVENTS"` unexpectedly | Lookback window is too short, SQL date/deal dates fall outside the window, or records lack PII/click IDs. | Increase `lookback_minutes` for testing and verify `hs_lifecyclestage_salesqualifiedlead_date`, `createdate`/`closedate`, emails/phones, and click IDs. |
| A channel shows `enabled: false` | Required environment variables for that channel are missing. | Populate the channel's required token, ID, and conversion action/rule variables in `$env`. |
| Channel error in `errors` during live mode | Expired/invalid token, outdated pinned API version, invalid conversion action/rule URN, or timestamp format/window mismatch. | Verify credentials, update `LINKEDIN_API_VERSION` / `GOOGLE_ADS_API_VERSION` / `META_GRAPH_API_VERSION` if needed, and check `channels.<channel>.errors`. |
| `sandbox_mode` remains `true` when webhook sets `"sandbox_mode": false` | `SANDBOX_MODE` is `true` in `$env` (or unset). | Set `SANDBOX_MODE=false` in `$env` when ready for live dispatch. |

## Repository Layout

```text
n8n-hubspot-offline-conversion-capi-feedback-loop/
├── workflow.json          # Importable n8n workflow definition with nodes, sticky notes, and connections
├── README.md              # Architecture, setup, configuration, schemas, troubleshooting, and operational guide
├── DISCLAIMER.md          # Standalone liability limitation and CRM/ad automation risk disclaimer
├── LICENSE                # MIT License (Copyright 2026 dhRobin Systems)
├── CHANGELOG.md           # Version history in Keep a Changelog format starting at v1.0.0
├── .env.example           # Environment variable template with safe placeholders
├── .gitignore             # Git ignore rules for secrets, credentials, test outputs, and OS/IDE files
└── examples/
    └── sample-output.md   # Sanitized example execution output in SANDBOX_MODE=true
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-offline-conversion-capi-feedback-loop`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
