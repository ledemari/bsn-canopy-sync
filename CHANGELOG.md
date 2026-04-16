# Changelog

All notable changes to this project will be documented in this file.

## [1.1.0] - 2026-04-15

### Changed
- Canopy endpoint updated from `/nonLeafEvent/` to `/events/v2/`
- `healthStatus` field now maps BSN `Normal` → `OK` and all other values → `Not Connected`
- Schedule Trigger (every 15 min) replaces Manual Trigger — workflow now runs automatically
- Heartbeat node removed — Canopy device registration handled externally
- Limit node is now disabled by default (rather than deleted) for easier test toggling
- Workflow set to `active: true`

## [1.0.0] - 2026-04-15

### Added
- Initial release
- BSN OAuth2 authentication via client credentials
- BSN network selection (LOVESAC)
- Full device list retrieval with automatic pagination (100 devices/page, up to 2,000 devices)
- Device filtering — excludes devices in `Disabled Players` BSN group
- Device payload mapping from BSN format to Canopy `nonLeafEvent` format
- Heartbeat message to register devices in Canopy before attribute push
- Device attributes publish to Canopy `nonLeafEvent` endpoint
- Canopy authentication via `canopy-auth-req` header using n8n Variables
- Test mode limit node (first 10 devices only)
- 100ms batching interval between Canopy requests to avoid rate limiting
