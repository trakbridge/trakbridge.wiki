# IRC Handler Plugin

The IRC Handler Plugin forwards CoT messages received from TAK servers to IRC channels. It supports SSL/TLS connections, configurable message rules with template formatting, geographic filtering via geofences, and per-rule UID filtering.

## Overview

| Setting | Value |
| --- | --- |
| **Plugin Type** | Output (Handler) |
| **Category** | output |
| **Plugin Name** | irc_handler |

## Configuration

### Connection Settings

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| Server | text | Yes | — | IRC server hostname (e.g., `irc.libera.chat`) |
| Port | number | Yes | 6667 | IRC server port. Use `6667` for plain text, `6697` for SSL |
| Use SSL | select | Yes | false | Enable SSL/TLS encryption for the connection |
| Verify SSL | select | Yes | true | Verify the server's SSL certificate. Set to `false` for self-signed certificates |
| Nickname | text | Yes | TrakBridge | Bot nickname displayed in the IRC channel |
| Channel | text | Yes | #tak-alerts | IRC channel to join (include the `#` prefix) |
| Password | password | No | — | IRC server password, if the server requires one |
| Global UID Filter | text | No | — | Regex pattern applied before message rules to pre-filter by UID |

### Connection Behaviour

- The plugin connects using async TCP via `asyncio.open_connection()`
- IRC handshake waits up to 10 seconds for a welcome message (001/376/422)
- Background task handles PING/PONG keepalive automatically
- 5-minute read timeout triggers a keepalive PING if no messages are received
- Messages longer than 400 characters are split into multiple IRC messages

### IRC Protocol Sequence

```
1. PASS <password>    (only if password is configured)
2. NICK <nickname>
3. USER <nickname> 0 * :TrakBridge Bot
4. Wait for server welcome
5. JOIN <channel>
```

## Message Rules

Message rules control which CoT messages are forwarded and how they are formatted. Rules are evaluated in order — the **first matching rule wins**.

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
| `b-a-o-opn` | Ring of Fire alerts |
| `a-n-*` | All neutral contacts |
| `a-u-*` | All unknown contacts |

### Format Template Examples

```
Chat:           [CHAT] {callsign}: {remarks}
Emergency:      [EMERGENCY] {callsign} at {mgrs}
Geofence Alert: [ALERT] {callsign} {remarks} at {lat},{lon}
Friendly:       [{group_name}] {callsign} ({group_role}) - Battery: {battery}%
Hostile:        [HOSTILE] {type} at {mgrs}
Ring of Fire:   [ROF] {callsign}: {remarks}
Full Info:      [{group_name}] {callsign} ({group_role}) - Device: {device}, Battery: {battery}%, Speed: {speed}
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
| `{group_role}` | Role within the group (e.g., Team Member, Team Leader) |

### Device

| Variable | Description |
| --- | --- |
| `{device}` | Device model (e.g., SAMSUNG SM-G990E) |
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

### Configuration

| Field | Description |
| --- | --- |
| Enable Geofence Filtering | Toggle to enable/disable the geofence |
| North | Northern latitude boundary |
| South | Southern latitude boundary |
| East | Eastern longitude boundary |
| West | Western longitude boundary |

An interactive Leaflet map is provided in the UI for drawing the geofence boundary visually.

### Behaviour

- Messages with coordinates outside the bounding box are filtered out
- Messages without coordinates pass the geofence check (fail-open)
- The geofence is applied globally before message rules are evaluated

## UID Filtering

UID filtering uses regex patterns to control which devices can trigger messages.

### Two Levels of Filtering

1. **Global UID Filter** — Applied first as a pre-filter before any message rules are evaluated
2. **Per-Rule UID Filter** — Each message rule can have its own UID filter

### Example Patterns

| Pattern | Matches |
| --- | --- |
| `^ANDROID-.*` | Android devices only |
| `^.*-Team[1-3]$` | Team 1, 2, or 3 devices |
| `^[A-Z]+$` | Uppercase-only callsigns |

## Deduplication

The plugin deduplicates messages using a 5-second window based on the combination of UID and CoT type. This prevents double-posting when TAK servers rebroadcast messages with updated timestamps.

## Troubleshooting

### Connection Issues

- Verify the IRC server hostname and port are correct
- If using SSL, try setting **Verify SSL** to `false` for self-signed certificates
- Check that the channel name includes the `#` prefix
- Review application logs for IRC handshake errors

### Messages Not Appearing

- Verify at least one message rule is configured and enabled
- Check the CoT type pattern matches the messages you expect
- If using a UID filter, verify the regex pattern is correct
- If geofence is enabled, confirm the bounding box covers the expected area

---

*See also: [Discord Handler Plugin](Discord-Handler-Plugin) | [Slack Handler Plugin](Slack-Handler-Plugin) | [Handler Plugin Development](Handler-Plugin-Development)*
