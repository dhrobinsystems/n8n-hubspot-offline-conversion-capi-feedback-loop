```markdown
# Disclaimer & Liability Limitation

**Project:** `n8n-hubspot-offline-conversion-capi-feedback-loop`  
**Author:** DH Robin (`dhRobin Systems`)

## Educational & Architectural Use Only

Use at your own risk. This workflow, configuration template, and supporting documentation are provided for educational and architectural demonstration purposes on an "AS IS" and "AS AVAILABLE" basis without warranties of any kind, express or implied, including warranties of merchantability, fitness for a particular purpose, or non-infringement.

## No Liability

The author and `dhRobin Systems` assume no liability or responsibility for any direct, indirect, incidental, special, consequential, or punitive damages—including lost revenue, corrupted or overwritten CRM records, skewed ad platform bidding or ad spend waste, API rate-limit blocks, or unintended notifications—arising from the use, misuse, or deployment of this workflow.

## CRM & Ad Platform Automation Risks

Automating CRM queries and offline conversion uploads carries operational risks. Incorrect stage filters, stale tokens, mismatched conversion rules or customer IDs, clock/timestamp drift, or premature activation of live mode can send inaccurate conversion signals or fail to send expected events. Always validate in `SANDBOX_MODE=true` against staging or controlled test records before enabling live dispatch.

## User Responsibility

You are solely responsible for verifying API scopes, rate limits, data privacy and consent compliance (such as GDPR, CCPA, and CASL), credential security, and adherence to the terms of service of HubSpot, LinkedIn, Google Ads, Meta, Slack, and n8n.