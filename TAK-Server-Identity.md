# TAK Server Identity

TrakBridge can announce itself as a named client on each TAK server, appearing in the TAK roster and optionally on the map. This is configured per TAK server. In the future this will likely enable TAK Clients to send messages to the TrakBridge server and if a handler is configured the message will be passed. For example to an IRC connection. 

## Overview

When identity is enabled, TrakBridge sends a heartbeat CoT message every 30 seconds to the TAK server. This makes TrakBridge visible in ATAK/WinTAK as a team member or a status-only roster entry.

## Configuration

Identity is configured on each TAK server under the **TrakBridge Identity** section.

<img width="1092" height="76" alt="image" src="https://github.com/user-attachments/assets/d856f08d-e7ea-4dc6-b1c2-8cd7e8cb4df7" />

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| Enable Identity | toggle | No | Off | Enable TrakBridge identity announcement on this server |
| Callsign | text | Yes (when enabled) | — | Callsign displayed in the TAK roster |
| Role | select | Yes (when enabled) | — | Team role for the identity |
| Team Colour | select | Yes (when enabled) | Cyan | Team colour for the identity marker |
| MGRS Location | text | No | — | MGRS grid location where TrakBridge appears on the map |

### Available Roles

| Role | Description |
| --- | --- |
| (None - Status Only) | Appears in roster without a role |
| Team Member | Standard team member |
| Team Lead | Team leader |
| HQ | Headquarters |
| Sniper | Sniper |
| Medic | Medical personnel |
| Forward Observer | Forward observer |
| RTO | Radio telephone operator |
| K9 | K9 unit |

### Available Team Colours

Cyan, Teal, Green, Dark Green, Brown, White, Yellow, Orange, Magenta, Red, Maroon, Purple, Dark Blue, Blue

## Display Modes

TrakBridge identity operates in two modes depending on whether an MGRS location is provided.

### With MGRS Location (Map + Roster)

When an MGRS location is set:

- **CoT Type**: `a-f-G-U-C` (friendly, ground, unit, civilian)
- **Appears on**: Map as a team member marker AND in the roster
- **Team colour and role**: Displayed on the map marker
- **Position**: Fixed at the MGRS grid location

The MGRS location can be entered manually or selected using the interactive map in the configuration UI. Clicking the map auto-converts the coordinates to MGRS.

<img width="1088" height="888" alt="image" src="https://github.com/user-attachments/assets/a3283291-6a3a-437d-b26f-58002e4b4f3a" />

### Without MGRS Location (Roster Only)

When no MGRS location is set:

- **CoT Type**: `b-t-c-v` (business, transport, civilian, versatile)
- **Appears in**: Roster only (no map marker)
- **No team colour or role** displayed

## Heartbeat Behaviour

| Property | Value |
| --- | --- |
| Frequency | Every 30 seconds |
| Stale Time | 60 seconds |
| How | `m-g` (machine-generated) |
| Battery | Always reports 100% |
| Platform | TrakBridge |
| Device | TrakBridge |

### UID Persistence

The identity UID is formatted as `trakbridge-{server_name}-{suffix}` where the suffix is a randomly generated 6-digit number. The suffix is persisted to the database after first generation, ensuring a consistent identity across application restarts.

## CoT Structure

### With Location

```xml
<event version="2.0"
       uid="trakbridge-myserver-482913"
       type="a-f-G-U-C"
       time="2026-03-07T12:00:00Z"
       start="2026-03-07T12:00:00Z"
       stale="2026-03-07T12:01:00Z"
       how="m-g">
  <point lat="38.8977" lon="-77.0365" hae="0.0" ce="10.0" le="10.0"/>
  <detail>
    <takv os="34" version="1.2.0" device="TrakBridge" platform="TrakBridge"/>
    <contact callsign="BridgeHQ" endpoint="*:-1:stcp"/>
    <uid Droid="BridgeHQ"/>
    <status battery="100"/>
    <__group name="Cyan" role="HQ"/>
    <track course="0.0" speed="0.0"/>
  </detail>
</event>
```

### Without Location (Roster Only)

```xml
<event version="2.0"
       uid="trakbridge-myserver-482913"
       type="b-t-c-v"
       time="2026-03-07T12:00:00Z"
       start="2026-03-07T12:00:00Z"
       stale="2026-03-07T12:01:00Z"
       how="m-g">
  <detail>
    <takv os="34" version="1.2.0" device="TrakBridge" platform="TrakBridge"/>
    <contact callsign="BridgeHQ"/>
    <uid Droid="BridgeHQ"/>
    <status battery="100"/>
  </detail>
</event>
```

## Requirements

For identity CoT to be sent, the following must be true:

- **Identity Enabled** is toggled on
- **Callsign** is set (non-empty)
- The TAK server connection is active and healthy

If the MGRS conversion fails (invalid MGRS string), TrakBridge falls back to roster-only mode automatically.

## Troubleshooting

### Identity Not Appearing in ATAK

- Verify **Enable Identity** is toggled on for the TAK server
- Confirm a **callsign** is entered
- Check that the TAK server connection is healthy
- Review application logs for identity CoT transmission errors

### Map Marker Not Showing

- Ensure an **MGRS location** is entered
- Verify the MGRS string is valid (the UI validates and shows the location on the map)
- If the MGRS is invalid, TrakBridge falls back to roster-only mode

### Identity Disappears After Restart

- The UID suffix is persisted to the database, so the identity should survive restarts
- If the database is reset, a new UID suffix is generated and the identity appears as a new entry in ATAK

---

*See also: [Configuration](Configuration) | [Troubleshooting](Troubleshooting)*
