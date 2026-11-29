# Changelog

All notable changes to `n8n-hubspot-offline-conversion-capi-feedback-loop` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-29

### Added
- Schedule (`*/30 * * * *`) and `headerAuth` webhook (`/webhook/hubspot-offline-capi-sync`) triggers.
- Config normalization, `$env` validation, fail-fast ad channel checks, pinned API versions, and `SANDBOX_MODE=true` default safety lock.
- HubSpot milestone extraction for `SQL` contacts and `OPPORTUNITY` / `CLOSED_WON` deals with pagination and batch association/contact lookups.
- SHA-256 PII hashing (with pure-JS fallback), click/tracking ID normalization, and event qualification gate.
- Multi-channel dispatch for LinkedIn Conversions API, Google Ads Offline Click Conversions, and Meta Conversions API with retry backoff, per-channel error capture, and a 14-day static-data deduplication ledger in live mode.
- Observability digest builder, conditional Slack webhook alert node, and sanitized final summary output.
- Repository documentation (`README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).