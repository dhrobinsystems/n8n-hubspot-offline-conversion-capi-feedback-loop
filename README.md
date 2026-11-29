# n8n-hubspot-offline-conversion-capi-feedback-loop

An automated n8n workflow that queries HubSpot lifecycle milestones (`SQL`, `OPPORTUNITY`, `CLOSED_WON`), hashes customer PII using SHA-256 (with a pure-JavaScript fallback), attaches ad click and tracking identifiers, and dispatches conversion events to LinkedIn Conversions API, Google Ads Offline Click Conversions, and Meta Conversions API (CAPI).

## Key Features & Guardrails

- **Dual Triggers:** Runs on a 30-minute schedule (`*/30 * * * *`) via `Every 30m Lifecycle Sync Schedule` or on demand via an authenticated `POST` webhook (`Manual / On-Demand CAPI Webhook` at `/webhook/hubspot-offline-capi-sync` using `headerAuth`).
- **Sandbox-First Safety:** `SANDBOX_MODE` defaults to `true`. A webhook payload can force sandbox mode ON (`sandbox_mode: true`), while only `SANDBOX_MODE=false` in `$env` allows live external conversion writes and Slack digest alerts.
- **Stage-Separated Milestone Extraction:**
  - `SQL`: Queries contacts entering the SQL stage (`hs_lifecyclestage_salesqualifiedlead_date` within the lookback window).
  - `OPPORTUNITY`: Queries deals created (`createdate`) within the lookback window.
  - `CLOSED_WON`: Queries deals with `hs_is_closed_won` equal to `true` and `closedate` within the lookback window.
- **Privacy & Identifier Hygiene:** Normalizes and SHA-256 hashes email, phone digits (minimum 7 digits), first name, and last name; collects `li_fat_id` / `hs_linkedin_click_id`, `gclid`, `wbraid`, `gbraid`, `fbc`, and `fbp`; skips records that have neither hashed PII nor click/tracking identifiers.
- **Idempotency & Resilience:** Assigns deterministic event IDs (`contact_<id>_SQL`, `deal_<id>_OPPORTUNITY`, `deal_<id>_CLOSED_WON`), tracks sent `<channel>:<event_id>` pairs for 14 days in workflow static data (`$getWorkflowStaticData('global').sent_ledger`) during live runs, paces HubSpot requests with a `260ms` delay, and retries transient HTTP `429`, `5xx`, or status `0` errors with exponential backoff.

## Workflow Nodes

1. `Every 30m Lifecycle Sync Schedule` (`n8n-nodes-base.scheduleTrigger`, `typeVersion: 1.2`)
2. `Manual / On-Demand CAPI Webhook` (`n8n-nodes-base.webhook`, `typeVersion: 2`)
3. `Normalize & Validate Config` (`n8n-nodes-base.code`, `typeVersion: 2`)
4. `Fetch HubSpot Lifecycle & Deal Milestones` (`n8n-nodes-base.code`, `typeVersion: 2`)
5. `Hash PII & Normalize Milestone Events` (`n8n-nodes-base.code`, `typeVersion: 2`)
6. `Has Qualified Milestone Events?` (`n8n-nodes-base.if`, `typeVersion: 2`)
7. `Dispatch Hashed Events to LinkedIn, Google & Meta` (`n8n-nodes-base.code`, `typeVersion: 2`)
8. `Build No-Events Run Summary` (`n8n-nodes-base.code`, `typeVersion: 2`)
9. `Build Observability & Slack Digest` (`n8n-nodes-base.code`, `typeVersion: 2`)
10. `Should Post Slack Alert?` (`n8n-nodes-base.if`, `typeVersion: 2`)
11. `Post Slack Run Digest` (`n8n-nodes-base.code`, `typeVersion: 2`)
12. `Finalize Run Summary Output` (`n8n-nodes-base.code`, `typeVersion: 2`)

## Setup & Usage

1. Import the workflow JSON into n8n and keep it inactive (`active: false`) while testing.
2. Confirm `$env` access is allowed in Code nodes on your n8n instance (`N8N_BLOCK_ENV_ACCESS_IN_NODE` must not block `$env`).
3. Configure your environment variables from `.env.example`, set `HUBSPOT_ACCESS_TOKEN`, configure at least one ad channel, and keep `SANDBOX_MODE=true`.
4. Attach a valid `Header Auth` credential to `Manual / On-Demand CAPI Webhook` (`YOUR_WEBHOOK_HEADER_AUTH_CREDENTIAL` is a placeholder).
5. Run a sandbox test first, inspect `total_planned`, `sandbox_planned_samples`, and `skipped_events_count`, and only switch `SANDBOX_MODE=false` in `$env` once verified.

## Repository Structure

```text
n8n-hubspot-offline-conversion-capi-feedback-loop/
├── workflow.json
├── README.md
├── DISCLAIMER.md
├── LICENSE
├── CHANGELOG.md
├── .env.example
├── .gitignore
└── examples/
    └── sample-output.md
```

## Author

**DH Robin** — Revenue Infrastructure Architect | HubSpot CRM Architecture | RevOps Automation | Outbound Systems (`dhRobin Systems`)

- Website: https://dhrobinsystems.com
- GitHub: https://github.com/dhrobinsystems
- LinkedIn: https://linkedin.com/in/dhrobin
- Portfolio: https://behance.net/dhrobinsystems
- Email: robin@dhrobinsystems.com

## Disclaimer & License

Use at your own risk. See [DISCLAIMER.md](DISCLAIMER.md) and [LICENSE](LICENSE) (MIT License).
