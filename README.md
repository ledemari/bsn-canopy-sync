# BSN → Canopy Device Sync

An n8n workflow that pulls device status from BrightSign Network (BSN) and publishes it to Canopy (Banyan Hills) as device attribute statistics, running automatically every 15 minutes.

## Overview

This workflow runs on a 15-minute schedule and performs the following steps:

1. Authenticates with BSN Cloud via OAuth2 client credentials
2. Selects the target BSN network (Lovesac)
3. Fetches all devices with full pagination support (handles 350+ devices across multiple pages)
4. Filters out devices in the `Disabled Players` group
5. Maps each device to the Canopy `events/v2` payload format
6. Publishes full device attributes to Canopy one device at a time

## Prerequisites

- n8n (self-hosted or cloud) version 0.225+
- BrightSign Network (BSN) account with API access
- Canopy (Banyan Hills) account with `events/v2` API access
- BSN API client credentials (client ID + secret)

## Installation

1. Import `BSN_DEVICE_STATUS.json` into your n8n instance via **Workflows → Import from file**
2. Configure BSN credentials (see below)
3. Set n8n Variables for Canopy auth (see below)
4. Enable the workflow — it will run automatically every 15 minutes

## Credentials

### BSN Authentication

The workflow uses OAuth2 client credentials to authenticate with BSN.

1. In n8n go to **Credentials → New**
2. Select **HTTP Basic Auth**
3. Set:
   - **Username**: your BSN client ID
   - **Password**: your BSN client secret
4. Name it and attach it to the **Get BSN Token** node

### Canopy Authentication

Canopy uses a static `canopy-auth-req` header. Configure via n8n Variables:

Go to **Settings → Variables** and create:

| Key | Description |
|-----|-------------|
| `canopy-user` | Canopy service account username |
| `canopy-password` | Canopy service account password |

The header is built as: `banyan:{canopy-user}:{canopy-password}`

> **Note:** If Variables are not available in your n8n version (requires 0.225+), add a **Set** node at the start of the workflow and define the values there. Reference them as `$('Set Credentials').item.json['canopy-user']`.

## Workflow Nodes

| Node | Type | Description |
|------|------|-------------|
| Schedule Trigger | Trigger | Fires every 15 minutes |
| Get BSN Token | HTTP Request | Fetches OAuth2 access token from BSN |
| Select Network | HTTP Request | Sets the active BSN network to LOVESAC |
| Get Device Statuses | HTTP Request | Fetches all devices with auto-pagination |
| Code in JavaScript | Code | Filters disabled devices and maps payload |
| Limit to 10 (TEST) | Limit | Disabled by default — enable for testing |
| Publish to Canopy | HTTP Request | Sends device attributes to Canopy `events/v2` |

## Testing

A **Limit to 10 (TEST)** node is included in the workflow but **disabled by default**. To test with only 10 devices:

1. Open the **Limit to 10 (TEST)** node
2. Toggle it from disabled to enabled
3. Run the workflow manually
4. Review results, then disable it again before leaving it on schedule

## Filtering

Devices assigned to a BSN group named **`Disabled Players`** are automatically excluded. This is checked against both `settings.group.name` and `status.group.name` since BSN can differ between the two.

To change the excluded group name, update the constant at the top of the **Code in JavaScript** node:

```javascript
const DISABLED_GROUP = 'Disabled Players';
```

## Canopy Payload Format

### Device Attributes (sent to `POST /events/v2/`)

```json
{
  "deviceId": "M2E330001083",
  "message": {
    "messageType": "statistic",
    "statisticType": "device.attributes",
    "data": {
      "name": "Store 1345_s/o 1705949",
      "serialNumber": "M2E330001083",
      "deviceType": "Player",
      "updateSource": "BSN.CLOUD",
      "systemInfo.osName": "BrightSignOS",
      "systemInfo.osVendor": "Brightsign",
      "systemInfo.timeZoneName": "PST",
      "bsnmodel": "HD1025",
      "bsnfw": "9.0.78",
      "healthStatus": "OK",
      "bsnlastSeen": "2026-04-15T02:16:03.000Z",
      "ipAddress": "192.168.100.172",
      "systemInfo.macAddress": "90:AC:3F:29:D3:07"
    }
  }
}
```

## Field Mapping Reference

| Canopy Field | BSN Source | Notes |
|---|---|---|
| `deviceId` | `serial` | Used as the Canopy device identifier |
| `name` | `settings.name` | Store name and sales order |
| `serialNumber` | `serial` | |
| `deviceType` | hardcoded | Always `Player` |
| `updateSource` | hardcoded | Always `BSN.CLOUD` |
| `systemInfo.osName` | hardcoded | Always `BrightSignOS` |
| `systemInfo.osVendor` | hardcoded | Always `Brightsign` |
| `systemInfo.timeZoneName` | `settings.timezone` | Falls back to `status.timezone` |
| `bsnmodel` | `model` | e.g. `HD1025` |
| `bsnlastSeen` | `status.lastModifiedDate` | ISO 8601 timestamp |
| `bsnfw` | `status.firmware.version` | e.g. `9.0.78` |
| `healthStatus` | `status.health` | `Normal` → `OK`, anything else → `Not Connected` |
| `ipAddress` | `status.network.interfaces[0].ip` | CIDR notation stripped (e.g. `/24` removed) |
| `systemInfo.macAddress` | `status.network.interfaces[0].mac` | |

## Pagination

The **Get Device Statuses** node handles pagination automatically using BSN's `nextMarker` cursor:

- Fetches 100 devices per page
- Stops automatically when `isTruncated === false`
- Maximum 20 pages (2,000 devices) as a safety ceiling
- All pages are merged before the Code node processes them

## API Endpoints Used

| Service | Endpoint | Method | Purpose |
|---------|----------|--------|---------|
| BSN | `auth.bsn.cloud/realms/bsncloud/protocol/openid-connect/token` | POST | Get OAuth2 token |
| BSN | `api.bsn.cloud/2022/06/REST/self/session/network` | PUT | Select network |
| BSN | `api.bsn.cloud/2022/06/REST/devices` | GET | Fetch all devices |
| Canopy | `leaf.gocanopy.io/events/v2/` | POST | Publish device attributes |

## License

MIT
