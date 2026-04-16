# Release v1.1.0 — BSN → Canopy Device Sync

**Release date:** April 15, 2026

## What changed from v1.0.0

- **New Canopy endpoint** — switched from `/nonLeafEvent/` to `/events/v2/`
- **Health status mapping** — BSN `Normal` now maps to `OK` in Canopy; all other values map to `Not Connected`
- **Scheduled** — workflow now runs automatically every 15 minutes instead of manual trigger only
- **Heartbeat removed** — device registration is handled externally; workflow goes straight to attribute publish
- **Cleaner test mode** — Limit node is disabled by default, enable it when needed instead of wiring/unwiring

---

## What is this?

An n8n workflow that bridges **BrightSign Network (BSN)** and **Canopy (Banyan Hills)** — automatically syncing device status, firmware version, health, IP address, and other attributes from BSN into Canopy every 15 minutes.

Built for Mood Media's Lovesac deployment managing 350+ BrightSign HD1025 players.

---

## What's included

| File | Description |
|------|-------------|
| `BSN_DEVICE_STATUS.json` | n8n workflow — import directly into n8n |
| `README.md` | Setup guide, field mapping reference, API endpoints |
| `CHANGELOG.md` | Version history |

---

## Quick start

1. Import `BSN_DEVICE_STATUS.json` into n8n
2. Attach your BSN HTTP Basic Auth credential to the **Get BSN Token** node
3. Set two n8n Variables: `canopy-user` and `canopy-password`
4. Enable the **Limit to 10 (TEST)** node and run once manually to verify
5. Disable the Limit node and activate the workflow for scheduled runs

Full setup instructions in [README.md](README.md).

---

## Workflow overview

```
Schedule Trigger (every 15 min)
  → Get BSN Token (OAuth2)
    → Select Network (LOVESAC)
      → Get All Devices (paginated, up to 2,000)
        → Map + Filter (excludes "Disabled Players" group)
          → [Limit to 10 — disabled, enable for testing]
            → Publish Attributes to Canopy (/events/v2/)
```

---

## Requirements

- n8n 0.225+ (for `$vars` support)
- BrightSign Network API access (client ID + secret)
- Canopy (Banyan Hills) account with `events/v2` endpoint access
