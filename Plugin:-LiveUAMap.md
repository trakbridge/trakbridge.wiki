# LiveUAMap Plugin

The LiveUAMap Plugin is an OSINT input plugin that fetches geolocated news and conflict events from the LiveUAMap API and displays them as CoT markers on TAK maps (ATAK/WinTAK). Events are colour-coded using the SPOTMAP iconset.

## Overview

| Setting | Value |
| --- | --- |
| **Plugin Type** | Input (OSINT) |
| **Category** | osint |
| **Plugin Name** | liveuamap |
| **CoT Type** | `b-m-p-s-m` (spot map marker, fixed) |

## Configuration

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| API Key | password | Yes | — | Your LiveUAMap API key for authentication |
| Regions | multi-select | Yes | — | Regions to monitor (selected via grouped multi-select UI) |
| Event Count | number | No | 50 | Number of events to fetch per region per poll cycle (1–500) |
| Event Time | text | No | — | Optional datetime for historical queries (`YYYY-MM-DD HH:MM`). Leave empty for latest events |
| Timeout | number | No | 30 | HTTP request timeout in seconds (5–120) |

### Obtaining an API Key

An API key is required to access the LiveUAMap API. Visit [liveuamap.com](https://liveuamap.com) for information on API access.

## Region Selection

Regions are selected using a grouped multi-select component in the stream configuration UI. Over 140 regions are available, organized into three groups.

### International / Conflict Regions

Afghanistan, Algeria, Balkans, Baltics, Bangladesh, Belarus, Brazil, Cameroon, Caribbean, CAR, Caucasus, Central & Eastern Europe, Central Asia, Colombia, DR Congo, Egypt, Ethiopia, France, Germany, Guyana, Honduras, Hong Kong, Hungary, Indonesia, Iran, Iraq, Ireland, Israel-Palestine, Italy, Japan, Kashmir, Kenya, Koreas, Latin America, Lebanon, Libya, Maldives, Mexico, Moldova, Myanmar, Nicaragua, Nigeria, North Europe, Pakistan, Philippines, Poland, Qatar, Russia, Sahel, Saudi Arabia, Somalia, South Africa, Spain, Sri Lanka, Sudan, Syria, Taiwan, Tanzania, Thailand, Tunisia, Turkiye, UK, Uganda, Ukraine, Venezuela, Vietnam, Yemen, Zimbabwe

### US States

All 50 US states plus District of Columbia and Puerto Rico.

### Organizations / Topics

Al Qaeda, Al Shabab, Avia, Canada, Drugs War, Far-left, Far-right, Hezbollah, ISIS, Kurds, Minsk Monitor, US Protests

## CoT Marker Generation

Each LiveUAMap event becomes a CoT marker visible in ATAK and WinTAK.

### Marker Properties

| Property | Value |
| --- | --- |
| CoT Type | `b-m-p-s-m` (spot map marker) |
| UID Format | `liveuamap-{event_id}` |
| Name | Event headline (truncated to 100 characters) |
| Remarks | `[LiveUAMap] {headline} — {location}` |

### Colour Coding

Markers are colour-coded by event type using ARGB values from the SPOTMAP iconset. The colour is extracted from the event's icon URL.

| Colour | Events |
| --- | --- |
| Red / Dark Red | Conflict, attacks, military operations |
| Blue / Dark Blue | Maritime, naval, aviation events |
| Green / Dark Green | Environmental, humanitarian events |
| Yellow | Warnings, caution events |
| Orange | Escalation, tension events |
| Brown | Ground operations |
| Purple / Pink / Magenta | Political, diplomatic events |
| Grey | Unclassified events |
| Black / Dark Black | Default / unknown |

### ATAK Display

Events appear as SPOTMAP markers on the TAK map. Each marker shows:

- **Icon** — Colour-coded SPOTMAP dot
- **Name** — Event headline
- **Remarks** — Full event description with location
- **Position** — Geolocated event coordinates

## API Behaviour

- **Endpoint**: `https://a.liveuamap.com/api`
- **One API call per region** per poll cycle
- **All events aggregated** across selected regions into a single batch
- **HTTP 429** (rate limit) responses are logged as warnings
- **Events missing coordinates** are skipped
- **Duplicate events** across regions are handled by unique `liveuamap-{event_id}` UIDs

## Historical Queries

Set the **Event Time** field to a specific date and time (`YYYY-MM-DD HH:MM`) to fetch historical events instead of the latest. Leave empty to always fetch the most recent events.

## Troubleshooting

### No Events Appearing

- Verify the API key is correct
- Check that at least one region is selected
- Review application logs for API response errors or HTTP 429 rate limits
- Try reducing the event count if timeouts occur

### Events Not Showing on TAK Map

- Confirm the stream is active and connected to a TAK server
- Check that the TAK server connection is healthy
- Verify CoT messages are being sent (check stream statistics)

### Timeout Errors

- Increase the timeout value (default 30 seconds)
- Reduce the number of selected regions or the event count per region
- Check network connectivity to the LiveUAMap API

---

*See also: [Configuration](Configuration) | [Troubleshooting](Troubleshooting)*
