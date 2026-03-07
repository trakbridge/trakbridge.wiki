# Discord Handler Plugin

The Discord Handler Plugin forwards CoT messages received from TAK servers to Discord channels via incoming webhooks. It supports rich embed formatting with colour-coded messages, configurable message rules with template variables, and geographic filtering via geofences.

## Overview

| Setting | Value |
| --- | --- |
| **Plugin Type** | Output (Handler) |
| **Category** | output |
| **Plugin Name** | discord_handler |

## Configuration

### Webhook Settings

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| Webhook URL | url | Yes | — | Discord webhook URL from channel settings (Integrations > Webhooks) |
| Bot Username | text | No | — | Custom username to display (overrides the webhook default) |
| Bot Avatar URL | url | No | — | Custom avatar image URL (overrides the webhook default) |
| Message Format | select | No | Simple Text | Choose between **Simple Text** or **Rich Embeds** |
| Global UID Filter | text | No | — | Regex pattern applied before message rules to pre-filter by UID |

### Setting Up a Discord Webhook

1. Open your Discord server and navigate to the target channel
2. Click the gear icon to open **Channel Settings**
3. Go to **Integrations** > **Webhooks**
4. Click **New Webhook**
5. Give it a name and copy the **Webhook URL**
6. Paste the URL into the TrakBridge plugin configuration

<img width="1138" height="787" alt="image" src="https://github.com/user-attachments/assets/d7f93e90-c140-449e-858e-51a465720c2c" />

### Bot Username

When set, this overrides the default name configured on the Discord webhook. The bot will post messages using this username instead. This is useful if you want different TrakBridge streams to post under different names in the same channel (e.g., "TrakBridge Alerts" vs "TrakBridge Chat"). If left blank, the webhook's default name is used.

### Bot Avatar URL

When set, this overrides the default avatar configured on the Discord webhook. Provide a direct URL to a publicly accessible image (PNG, JPG, or GIF). The image appears as the bot's profile picture next to each message. If left blank, the webhook's default avatar is used.

<img width="1138" height="700" alt="image" src="https://github.com/user-attachments/assets/cbc1a424-6f83-4605-b512-3022ff3256ec" />

## Message Format Options

### Simple Text

Uses the format template from your message rules directly. The template output is sent as a plain text message to Discord.

### Rich Embeds

When **Rich Embeds** is enabled, messages are sent as colour-coded Discord embeds with structured fields.

#### Embed Colours by CoT Type

| CoT Type | Colour | Description |
| --- | --- | --- |
| `b-a-*` | Red | Emergency / Alert |
| `a-f-*` | Green | Friendly position |
| `a-h-*` | Red | Hostile contact |
| `a-n-*` | Yellow | Neutral contact |
| `a-u-*` | Grey | Unknown contact |
| `b-t-f` | Blurple | Chat message |
| Other | White | Default |

#### Embed Titles by CoT Type

| CoT Type | Title |
| --- | --- |
| `b-a-*` | Emergency Alert |
| `b-t-f` | Chat Message |
| `a-f-*` | Friendly Position |
| `a-h-*` | Hostile Contact |
| Other | TAK Update |

#### Embed Fields

The following fields are included in rich embeds when the value is present:

| Field | Variable | Inline | Format |
| --- | --- | --- | --- |
| Location | `{mgrs}` | Yes | MGRS grid reference |
| Battery | `{battery}` | Yes | Percentage value |
| Group | `{group_name}`, `{group_role}` | Yes | Name and role |
| Message | `{remarks}` | No | Full width |
| Device | `{device}`, `{platform}` | Yes | Device and platform |

## Message Rules

Message rules control which CoT messages are forwarded and how they are formatted. Rules are evaluated in order — the **first matching rule wins**.

<img width="1136" height="728" alt="image" src="https://github.com/user-attachments/assets/42fd692d-c898-4430-9e50-89d557580344" />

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

<img width="1140" height="758" alt="image" src="https://github.com/user-attachments/assets/69302423-8a8b-42ef-9513-e72530cb9f5c" />

### Rich Embeds
<img width="194" height="165" alt="image" src="https://github.com/user-attachments/assets/94bee7b0-a490-4cfa-aaf9-dd670a835220" />

### Simple Text
<img width="362" height="31" alt="image" src="https://github.com/user-attachments/assets/bebe5626-6a6c-4b97-9fae-c535ed26e52e" />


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

- Verify the webhook URL is correct and the webhook has not been deleted in Discord
- Check that the channel still exists
- Discord returns HTTP 204 on success — any other code indicates an error
- Review application logs for detailed error messages

### Messages Not Appearing

- Verify at least one message rule is configured and enabled
- Check the CoT type pattern matches the messages you expect
- If using rich embeds, messages will still appear even if some fields are empty
- If geofence is enabled, confirm the bounding box covers the expected area

### SSL Errors

- The plugin attempts to use `certifi` certificates first
- If SSL errors occur, it retries with unverified SSL as a fallback
- Check application logs for SSL-related warnings

---

*See also: [IRC Handler Plugin](IRC-Handler-Plugin) | [Slack Handler Plugin](Slack-Handler-Plugin) | [Handler Plugin Development](Handler-Plugin-Development)*
