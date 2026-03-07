# Handler Plugin Development

This guide covers building output handler plugins for TrakBridge's bidirectional TAK communication system. Handler plugins receive CoT messages from TAK servers and can forward them to external systems — chat platforms, databases, alerting systems, or any other destination.

For input plugin (GPS tracker) development, see the [Plugin Development](Plugin-Development) guide.

## Quick Start

### Minimal Handler Plugin

```python
from plugins.base_plugin import BaseOutputPlugin, PluginConfigField
from defusedxml import ElementTree as DefusedET
from typing import Any, Dict

class MyHandler(BaseOutputPlugin):
    """Minimal handler plugin example"""

    @property
    def plugin_name(self) -> str:
        return "my_handler"

    @property
    def plugin_metadata(self) -> Dict[str, Any]:
        return {
            "display_name": "My Handler",
            "description": "Handles CoT messages from TAK",
            "icon": "fa-bell",
            "category": "output",
            "config_fields": [
                PluginConfigField(
                    name="endpoint_url",
                    label="Endpoint URL",
                    field_type="url",
                    required=True,
                    help_text="URL to send notifications to"
                )
            ]
        }

    async def handle_cot_message(self, cot_xml: bytes, tak_server_id: int) -> None:
        """Handle received CoT message"""
        try:
            root = DefusedET.fromstring(cot_xml)
            cot_type = root.get('type')
            uid = root.get('uid')

            config = self.get_decrypted_config()
            endpoint_url = config.get('endpoint_url')

            # Process the message
            print(f"Received {cot_type} from {uid}")

        except Exception as e:
            logger.error(f"MyHandler failed: {e}")
```

Save this as `plugins/my_handler.py` and it will be automatically discovered.

## Plugin Architecture

### Base Class: `BaseOutputPlugin`

All handler plugins inherit from `BaseOutputPlugin`, which provides:

- **Configuration Management** — Encryption, decryption, and validation of config fields
- **Metadata System** — Automatic UI generation from field definitions
- **Helper Methods** — Reusable utilities for common tasks
- **Type Safety** — Clear interface contract via abstract methods

### Plugin Lifecycle

```
1. Discovery    — TrakBridge scans the plugins/ directory
2. Registration — PluginManager registers available plugins
3. Configuration — User configures the plugin via the web UI
4. Instantiation — Plugin instance created per stream
5. Message Routing — RX worker calls handle_cot_message() for each received CoT
```

### Required Methods

| Method | Return Type | Description |
| --- | --- | --- |
| `plugin_name` (property) | `str` | Unique plugin identifier (e.g., `"my_handler"`) |
| `plugin_metadata` (property) | `Dict[str, Any]` | Plugin metadata for UI generation |
| `handle_cot_message(cot_xml, tak_server_id)` | `None` | Process a received CoT message |

### Optional Methods

| Method | Description |
| --- | --- |
| `test_connection()` | Test the plugin's external connection (used by the UI test button) |
| `cleanup()` | Clean up resources when the stream is stopped |

## Configuration Fields

Configuration fields define the plugin's settings in the web UI. Each field is a `PluginConfigField` instance.

### PluginConfigField Properties

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | str | — | Field identifier (used as config key) |
| `label` | str | — | Display label in the UI |
| `field_type` | str | — | Field type: `text`, `password`, `url`, `number`, `select`, `email` |
| `required` | bool | False | Whether the field is required |
| `placeholder` | str | "" | Placeholder text |
| `help_text` | str | "" | Help text displayed below the field |
| `default_value` | Any | None | Default value |
| `options` | list | [] | Options for `select` fields: `[{"value": "x", "label": "X"}]` |
| `min_value` | int | None | Minimum value for `number` fields |
| `max_value` | int | None | Maximum value for `number` fields |
| `sensitive` | bool | False | If True, the value is encrypted at rest |

### Example: Select Field

```python
PluginConfigField(
    name="use_ssl",
    label="Use SSL",
    field_type="select",
    required=True,
    default_value="false",
    options=[
        {"value": "false", "label": "Disabled"},
        {"value": "true", "label": "Enabled"}
    ],
    help_text="Enable SSL/TLS encryption"
)
```

### Accessing Configuration

```python
# Get decrypted configuration dictionary
config = self.get_decrypted_config()
server = config.get('server', 'localhost')
port = int(config.get('port', 6667))
```

## Custom UI Components

Plugins can define custom UI components for complex configuration like message rules and geofences.

### PluginCustomComponent

```python
from plugins.base_plugin import PluginCustomComponent

# In plugin_metadata, add to "custom_components" list:
PluginCustomComponent(
    type="message_rules",        # Component type
    field_name="message_rules",  # Form field name
    title="Message Rules",       # Display title
    icon="fa-filter",            # FontAwesome icon
    help_text="Configure which messages to forward",
    config={
        "template_variables": [...],
        "example_templates": [...]
    }
)
```

### Available Component Types

| Type | Description |
| --- | --- |
| `message_rules` | Message rule editor with CoT type patterns, UID filters, and templates |
| `geofence` | Interactive map for geographic bounding box filtering |
| `grouped_multi_select` | Multi-select with grouped options (used by LiveUAMap for regions) |

## CoT Message Parsing

### Safe XML Parsing

Always use `defusedxml` for parsing CoT messages to prevent XXE attacks:

```python
from defusedxml import ElementTree as DefusedET

async def handle_cot_message(self, cot_xml: bytes, tak_server_id: int) -> None:
    root = DefusedET.fromstring(cot_xml)

    # Root attributes
    cot_type = root.get('type')      # e.g., "b-t-f"
    uid = root.get('uid')            # e.g., "ANDROID-abc123"
    time = root.get('time')          # ISO 8601

    # Point element
    point = root.find('point')
    if point is not None:
        lat = point.get('lat')
        lon = point.get('lon')

    # Detail elements
    detail = root.find('detail')
    if detail is not None:
        contact = detail.find('contact')
        callsign = contact.get('callsign') if contact is not None else "Unknown"

        remarks_el = detail.find('remarks')
        remarks = remarks_el.text if remarks_el is not None else ""

        group = detail.find('__group')
        group_name = group.get('name') if group is not None else ""
        group_role = group.get('role') if group is not None else ""
```

### Available CoT Elements

| Element | Attribute | Variable | Description |
| --- | --- | --- | --- |
| `event` | `type` | type | CoT message type |
| `event` | `uid` | uid | Unique identifier |
| `event` | `time` | time | Timestamp |
| `event` | `stale` | stale | Stale time |
| `point` | `lat`, `lon` | lat, lon | Coordinates |
| `point` | `hae` | hae | Height above ellipsoid |
| `contact` | `callsign` | callsign | Contact name |
| `remarks` | (text) | remarks | Message text |
| `__group` | `name`, `role` | group_name, group_role | Team info |
| `status` | `battery` | battery | Battery level |
| `takv` | `device`, `platform`, `os`, `version` | device, platform, os, version | Device info |
| `track` | `speed`, `course` | speed, course | Movement data |

## Filtering Strategies

### CoT Type Pattern Matching

```python
def _matches_cot_pattern(self, cot_type: str, pattern: str) -> bool:
    """Match CoT type against a pattern with wildcard support"""
    if pattern.endswith('*'):
        return cot_type.startswith(pattern[:-1])
    return cot_type == pattern
```

### UID Filtering with Regex

```python
import re

def _matches_uid_filter(self, uid: str, filter_pattern: str) -> bool:
    """Match UID against a regex pattern"""
    try:
        return bool(re.match(filter_pattern, uid))
    except re.error:
        logger.error(f"Invalid regex: {filter_pattern}")
        return False
```

### Geofence Filtering

```python
def _in_geofence(self, lat: float, lon: float, bounds: dict) -> bool:
    """Check if coordinates are within the geofence bounding box"""
    return (bounds['south'] <= lat <= bounds['north'] and
            bounds['west'] <= lon <= bounds['east'])
```

### Deduplication

```python
import time

_dedup_ttl_seconds = 5.0
_seen_messages = {}

def _is_duplicate(self, uid: str, cot_type: str) -> bool:
    """Check if message was seen within the dedup window"""
    key = f"{uid}:{cot_type}"
    now = time.time()

    # Clean expired entries
    self._seen_messages = {
        k: v for k, v in self._seen_messages.items()
        if now - v < self._dedup_ttl_seconds
    }

    if key in self._seen_messages:
        return True

    self._seen_messages[key] = now
    return False
```

## Error Handling

- Catch and log all exceptions in `handle_cot_message()` — unhandled exceptions will be caught by the dispatcher with a 10-second timeout
- Use `logger.error()` for failures and `logger.warning()` for recoverable issues
- Return gracefully from `handle_cot_message()` if the message should be skipped (wrong type, filtered, etc.)

## Testing Your Plugin

### Manual Testing

1. Save your plugin file in the `plugins/` directory
2. Restart TrakBridge
3. Create a new stream and select your plugin
4. Configure the plugin settings
5. Enable RX on the TAK server
6. Send a CoT message from ATAK and verify your plugin processes it

### External Plugins (Docker)

For Docker deployments, place your plugin in the `./plugins` volume mount:

```bash
cp my_handler.py ./plugins/
```

Add the module to `config/plugins.yaml`:

```yaml
allowed_plugin_modules:
  - external_plugins.my_handler
```

## Reference Implementations

The following built-in handler plugins serve as reference implementations:

| Plugin | Complexity | Features Demonstrated |
| --- | --- | --- |
| [Sample Custom Plugin](https://github.com/emfoursolutions/trakbridge) | Simple | Basic message handling, config fields |
| [IRC Handler](IRC-Handler-Plugin) | Medium | TCP connections, keepalive, message splitting |
| [Discord Handler](Discord-Handler-Plugin) | Medium | Webhooks, rich embeds, colour mapping |
| [Slack Handler](Slack-Handler-Plugin) | Medium | Webhooks, Block Kit formatting |

---

*See also: [Plugin Development](Plugin-Development) (input plugins) | [IRC Handler Plugin](IRC-Handler-Plugin) | [Discord Handler Plugin](Discord-Handler-Plugin) | [Slack Handler Plugin](Slack-Handler-Plugin)*
