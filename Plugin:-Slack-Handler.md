# Slack Handler Plugin

The Slack Handler Plugin forwards CoT messages received from TAK servers to Slack channels via incoming webhooks. Messages are formatted using Slack's Block Kit for rich display. The plugin supports configurable message rules with template variables, geographic filtering via geofences, and UID filtering.

## Overview

| Setting | Value |
| --- | --- |
| **Plugin Type** | Output (Handler) |
| **Category** | output |
| **Plugin Name** | slack_handler |

## Configuration

### Webhook Settings

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| Webhook URL | url | Yes | — | Incoming webhook URL from your Slack app |
| Global UID Filter | text | No | — | Regex pattern applied before message rules to pre-filter by UID |

The webhook URL is stored encrypted and masked in the UI on edit to prevent accidental exposure.

<img width="1136" height="878" alt="image" src="https://github.com/user-attachments/assets/5d4fce1d-0e00-45c1-8faa-2919415df26a" />

### Setting Up a Slack Webhook

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and create a new Slack App (or use an existing one)
2. Navigate to **Incoming Webhooks** and toggle it on
3. Click **Add New Webhook to Workspace**
4. Select the channel you want messages posted to
5. Copy the **Webhook URL** and paste it into the TrakBridge plugin configuration

<img width="1138" height="297" alt="image" src="https://github.com/user-attachments/assets/2e993542-d49c-412b-b0fe-ebc50fab18f1" />

## Message Formatting

All Slack messages use **Block Kit** formatting automatically. Messages include both a plaintext fallback (for notifications) and a structured Block Kit payload for rich display in the channel.

Block Kit messages render as markdown-formatted sections within Slack, supporting bold, italic, code blocks, and links.

## Message Rules

Message rules control which CoT messages are forwarded and how they are formatted. Rules are evaluated in order — the **first matching rule wins**.

<img width="1137" height="725" alt="image" src="https://github.com/user-attachments/assets/fbe0f467-3e28-4ba8-b6da-a1d1180d953b" />

<img width="474" height="64" alt="image" src="https://github.com/user-attachments/assets/3de6a054-87a6-4f6d-8d7c-4e92511243ba" />


### Rule Structure

Each rule has the following fields:

| Field | Required | Description |
| --- | --- | --- |
| CoT Type Pattern | Yes | Pattern to match against CoT message types. Supports wildcards (`*`) |
| UID Filter | No | Optional regex to filter by UID for this specific rule |
| Format Template | Yes | Message format using template variables (see below) |
| Enabled | Yes | Toggle to enable/disable a rule without deleting it |

### CoT Type Pattern Examples

| Pattern | Matches |
| --- | --- |
| `b-t-f` | Chat messages (exact match) |
| `a-f-*` | All friendly positions |
| `a-h-*` | All hostile contacts |
| `b-a-*` | All alerts (emergency, geofence, etc.) |
| `b-a-o-can` | Geofence alerts |
| `b-a-o-tbl` | Emergency alerts |

### Format Template Examples

```
Chat:           [CHAT] {callsign}: {remarks}
Emergency:      [EMERGENCY] {callsign} at {mgrs}
Geofence Alert: [ALERT] {callsign} {remarks} at {lat},{lon}
Friendly:       [{group_name}] {callsign} ({group_role}) - Battery: {battery}%
Hostile:        [HOSTILE] {type} at {mgrs}
```

## Template Variables

All template variables are extracted from the received CoT XML message.

### Basic Fields

| Variable | Description |
| --- | --- |
| `{type}` | CoT message type (e.g., `b-t-f`) |
| `{uid}` | Device unique identifier |
| `{time}` | Timestamp (ISO 8601) |
| `{stale}` | Stale time (when the message expires) |

### Location

| Variable | Description |
| --- | --- |
| `{lat}` | Latitude (decimal degrees) |
| `{lon}` | Longitude (decimal degrees) |
| `{hae}` | Height above ellipsoid (metres) |
| `{mgrs}` | MGRS grid reference (auto-converted from lat/lon) |

### Contact / Identity

| Variable | Description |
| --- | --- |
| `{callsign}` | Contact callsign (defaults to "Unknown") |
| `{remarks}` | Message text or remarks field |
| `{xmpp_username}` | XMPP username |

### Group

| Variable | Description |
| --- | --- |
| `{group_name}` | Group or team name |
| `{group_role}` | Role within the group |

### Device

| Variable | Description |
| --- | --- |
| `{device}` | Device model |
| `{platform}` | Platform (e.g., ATAK-CIV) |
| `{os}` | Operating system version |
| `{version}` | Software version |

### Movement / Status

| Variable | Description |
| --- | --- |
| `{speed}` | Movement speed (m/s) |
| `{course}` | Movement heading (degrees) |
| `{battery}` | Battery percentage |

## Geofence Filtering

The geofence is a geographic bounding box that filters messages by location. Only messages with coordinates inside the bounding box are forwarded.

| Field | Description |
| --- | --- |
| Enable Geofence Filtering | Toggle to enable/disable the geofence |
| North / South / East / West | Bounding box coordinates |

An interactive Leaflet map is provided in the UI for drawing the geofence boundary visually.

<img width="1139" height="750" alt="image" src="https://github.com/user-attachments/assets/b9d3a64f-2d20-402c-a625-1694685202a7" />

### Behaviour

- Messages with coordinates outside the bounding box are filtered out
- Messages without coordinates pass the geofence check (fail-open)
- The geofence is applied globally before message rules are evaluated

## UID Filtering

UID filtering uses regex patterns to control which devices can trigger messages.

### Two Levels of Filtering

1. **Global UID Filter** — Applied first as a pre-filter before any message rules
2. **Per-Rule UID Filter** — Each message rule can have its own UID filter

### Example Patterns

| Pattern | Matches |
| --- | --- |
| `^ANDROID-.*` | Android devices only |
| `^.*-Team[1-3]$` | Team 1, 2, or 3 devices |

## Deduplication

The plugin deduplicates messages using a 5-second window based on UID and CoT type. This prevents double-posting when TAK servers rebroadcast messages.

## Troubleshooting

### Webhook Errors

- Verify the webhook URL is correct and the Slack app is still installed
- Slack returns HTTP 200 on success — any other code indicates an error
- If the webhook has been revoked, create a new one in the Slack app settings
- Review application logs for detailed error messages

### Messages Not Appearing

- Verify at least one message rule is configured and enabled
- Check the CoT type pattern matches the messages you expect
- If geofence is enabled, confirm the bounding box covers the expected area
- Check the Slack channel — the bot may be posting to a different channel than expected

### SSL Errors

- The plugin attempts to use `certifi` certificates first
- If SSL errors occur, it retries with unverified SSL as a fallback
- Check application logs for SSL-related warnings

---

*See also: [IRC Handler Plugin](IRC-Handler-Plugin) | [Discord Handler Plugin](Discord-Handler-Plugin) | [Handler Plugin Development](Handler-Plugin-Development)*
