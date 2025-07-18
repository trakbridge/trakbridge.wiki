# TrakBridge API Reference

TrakBridge provides a comprehensive RESTful API for managing streams, TAK servers, and monitoring system health.

## Base URL

```
https://your-domain.com/api
```

## Authentication

All API endpoints require proper authentication. Include your API key in the request headers:

```
Authorization: Bearer YOUR_API_KEY
```

## System Health API

### GET `/status`

Returns basic system status overview including counts of streams, TAK servers, and workers.

**Response:**
```json
{
  "active_streams": 3,
  "running_workers": 0,
  "tak_servers": 2,
  "total_streams": 4
}
```

### GET `/health`

Basic health check endpoint that returns service status with version information.

**Response:**
```json
{
  "service": "trakbridge",
  "status": "healthy",
  "timestamp": "2025-07-07T06:21:54.662896+00:00",
  "version": "1.0.0"
}
```

### GET `/health/detailed`

Comprehensive health check covering all system components including database, encryption, stream manager, system resources, streams, and TAK servers.

**Response:**
```json
{
  "checks": {
    "database": {
      "checks": {
        "connectivity": {
          "connection_pool": {
            "checked_in": 1,
            "checked_out": 1,
            "overflow": -3,
            "size": 5
          },
          "response_time_ms": 11.31,
          "status": "healthy",
          "stream_count": 4,
          "tak_server_count": 2,
          "timestamp": "2025-07-07T06:22:18.011446+00:00"
        },
        "performance": {
          "details": {
            "average_query_time_ms": 0.34,
            "query_results": {
              "active_streams": {
                "execution_time_ms": 0.35,
                "result": 3
              },
              "basic_connectivity": {
                "execution_time_ms": 0.31,
                "result": 1
              }
            }
          },
          "message": "Query performance good: 0.34ms average",
          "status": "healthy"
        }
      },
      "status": "healthy"
    },
    "encryption": {
      "encryption_working": true,
      "has_master_key": true,
      "key_source": "environment_variable",
      "status": "healthy"
    },
    "system": {
      "cpu_percent": 43.7,
      "memory": {
        "available_gb": 2.65,
        "percent": 83.5,
        "total_gb": 16
      },
      "disk": {
        "free_gb": 226.09,
        "percent": 5.8,
        "total_gb": 926.35
      },
      "status": "healthy"
    }
  },
  "response_time_ms": 134.29,
  "service": "trakbridge",
  "status": "healthy",
  "timestamp": "2025-07-07T06:22:18.134328+00:00",
  "version": "1.0.0"
}
```

### GET `/health/ready`

Kubernetes readiness probe that validates critical components before allowing traffic.

**Response:**
```json
{
  "status": "ready",
  "timestamp": "2025-07-07T06:22:58.366554+00:00"
}
```

### GET `/health/live`

Kubernetes liveness probe that verifies the application is alive and responsive.

**Response:**
```json
{
  "status": "alive",
  "timestamp": "2025-07-07T06:23:16.143148+00:00",
  "uptime_seconds": 428
}
```

### GET `/health/database`

Database-specific health check that runs comprehensive connectivity and integrity tests.

**Response:**
```json
{
  "checks": {
    "connectivity": {
      "connection_pool": {
        "checked_in": 1,
        "checked_out": 1,
        "overflow": -3,
        "size": 5
      },
      "response_time_ms": 12.27,
      "status": "healthy",
      "stream_count": 4,
      "tak_server_count": 2
    },
    "performance": {
      "details": {
        "average_query_time_ms": 0.34,
        "total_time_ms": 1.36
      },
      "message": "Query performance good: 0.34ms average",
      "status": "healthy"
    }
  },
  "status": "healthy",
  "timestamp": "2025-07-07T06:23:41.695574+00:00"
}
```

### GET `/health/plugins`

Health check for all loaded plugins, validating plugin manager and individual plugin status.

**Response:**
```json
{
  "garmin": {
    "details": {
      "configured_streams": 2,
      "device_count": 1,
      "devices": ["Returned Name"],
      "message": "Successfully connected and found 1 device(s)",
      "success": true
    },
    "status": "healthy"
  },
  "spot": {
    "details": {
      "configured_streams": 1,
      "error": "No Devices Found",
      "message": "Successfully connected. No devices returned.",
      "success": false
    },
    "status": "unhealthy"
  },
  "traccar": {
    "details": {
      "configured_streams": 1,
      "device_count": 1,
      "devices": ["Device"],
      "message": "Successfully connected and found 1 device(s)",
      "success": true
    },
    "status": "healthy"
  }
}
```

## Stream Management API

### GET `/streams/stats`

Retrieves statistical information for all streams including performance metrics and operational data.

**Response:**
```json
{
  "by_plugin_type": {
    "garmin": {
      "active": 1,
      "count": 2,
      "running": 1,
      "total_messages": 400
    },
    "spot": {
      "active": 1,
      "count": 1,
      "running": 1,
      "total_messages": 13
    },
    "traccar": {
      "active": 1,
      "count": 1,
      "running": 1,
      "total_messages": 290
    }
  },
  "by_status": {
    "active": 3,
    "error": 0,
    "inactive": 0,
    "running": 3
  },
  "message_totals": {
    "avg_messages_per_stream": 175.75,
    "total_messages": 703
  },
  "recent_activity": {
    "streams_polled_today": 3,
    "streams_with_errors": 0
  },
  "total_streams": 4
}
```

### GET `/streams/status`

Returns detailed status information for all streams including operational state, configuration, and health.

**Response:**
```json
{
  "streams": {
    "active_streams": 3,
    "error_streams": 0,
    "inactive_streams": 1,
    "running_streams": 3,
    "streams": [
      {
        "id": 4,
        "is_active": true,
        "last_error": null,
        "last_poll": "4 hours ago",
        "name": "Traccar",
        "plugin_type": "traccar",
        "running": true,
        "status": "unknown",
        "total_messages_sent": 290
      },
      {
        "id": 5,
        "is_active": true,
        "last_error": null,
        "last_poll": "4 hours ago",
        "name": "Garmin",
        "plugin_type": "garmin",
        "running": true,
        "status": "unknown",
        "total_messages_sent": 346
      }
    ],
    "total_streams": 4
  }
}
```

### GET `/streams/plugins/{plugin_name}/config`

Retrieves configuration metadata for a specific plugin by name.

**Parameters:**
- `plugin_name` (string): The name of the plugin to retrieve configuration for

**Response:**
```json
{
  "category": "satellite",
  "display_name": "Garmin InReach",
  "description": "Connect to Garmin InReach satellite communicators via KML MapShare feeds",
  "icon": "fas fa-satellite-dish",
  "config_fields": [
    {
      "name": "url",
      "label": "Garmin InReach KML Feed URL",
      "type": "url",
      "required": true,
      "sensitive": false,
      "help": "Complete URL to your Garmin InReach KML feed from MapShare",
      "placeholder": "https://share.garmin.com/Feed/Share/..."
    },
    {
      "name": "username",
      "label": "Garmin Username",
      "type": "text",
      "required": true,
      "sensitive": false,
      "help": "Your Garmin Connect account username"
    },
    {
      "name": "password",
      "label": "Garmin Password",
      "type": "password",
      "required": true,
      "sensitive": true,
      "help": "Your Garmin Connect account password"
    }
  ],
  "help_sections": [
    {
      "title": "Setup Instructions",
      "content": [
        "Log in to your Garmin account at connect.garmin.com",
        "Navigate to your InReach device settings",
        "Go to MapShare settings and enable MapShare",
        "Create a shareable link and copy the KML feed URL",
        "Use your Garmin account credentials for authentication"
      ]
    }
  ]
}
```

### GET `/streams/{stream_id}/export-config`

Exports the configuration for a specific stream with sensitive fields masked for security.

**Parameters:**
- `stream_id` (integer): The ID of the stream to export configuration for

**Response:**
```json
{
  "stream_id": 4,
  "name": "Traccar",
  "plugin_type": "traccar",
  "configuration": {
    "cot_stale_time": 300,
    "cot_type": "a-f-G-U-C-I",
    "is_active": true,
    "poll_interval": 120,
    "tak_server_id": 1
  },
  "plugin_config": {
    "type": "traccar",
    "server_url": "https://traccar.server.com",
    "username": "username",
    "password": "••••••••",
    "device_filter": "",
    "timeout": "60"
  },
  "tak_server": {
    "id": 1,
    "name": "Test",
    "host": "tak.taknet.com",
    "port": 8089
  },
  "metadata": {
    "created_at": "2025-06-22T09:23:04.192999",
    "updated_at": "2025-07-07T06:28:20.841720",
    "total_messages_sent": 292
  }
}
```

### GET `/streams/security-status`

Returns security status overview for all streams, including encryption status and security configuration validation.

**Response:**
```json
{
  "total_streams": 3,
  "streams_with_issues": 1,
  "encrypted_fields": 4,
  "default_passwords": 0,
  "weak_passwords": 1,
  "stream_details": [
    {
      "stream_id": 4,
      "stream_name": "Traccar",
      "plugin_type": "traccar",
      "has_issues": false,
      "issues": [],
      "encrypted_fields": 1,
      "default_passwords": 0,
      "weak_passwords": 0
    },
    {
      "stream_id": 5,
      "stream_name": "Garmin",
      "plugin_type": "garmin",
      "has_issues": true,
      "issues": ["Weak password in field 'password'"],
      "encrypted_fields": 1,
      "default_passwords": 0,
      "weak_passwords": 1
    }
  ]
}
```

## HTTP Status Codes

| Code | Description |
|------|-------------|
| 200 | OK - Successful operation |
| 404 | Not Found - Resource not found (e.g., plugin not found) |
| 500 | Internal Server Error - Server error during operation |
| 503 | Service Unavailable - Service unhealthy or not ready (health checks) |

## Features

### Caching
Health checks are cached for 30 seconds to avoid excessive system load and improve response times.

### Thread Safety
All cache operations are thread-safe using locks to ensure data consistency in multi-threaded environments.

### Error Handling
Comprehensive error handling with detailed error messages and appropriate HTTP status codes.

### Monitoring
Built-in monitoring for system resources including CPU usage, memory consumption, and disk space.

### Kubernetes Support
Ready and liveness probes are provided for container orchestration and health monitoring in Kubernetes deployments.

### Security
- Sensitive configuration fields are automatically masked in export operations
- Security status monitoring identifies weak passwords and configuration issues
- Encrypted field storage for sensitive data

## Rate Limiting

API endpoints may be subject to rate limiting to ensure system stability. Current limits:
- Health checks: Cached for 30 seconds
- Stream operations: Standard rate limiting applies

## Support

For additional support or questions about the TrakBridge API, please refer to the official documentation or contact the development team.