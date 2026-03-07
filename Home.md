Welcome to the TrakBridge documentation! This wiki provides comprehensive guides for installation, configuration, and operation of TrakBridge.

## Getting Started

New to TrakBridge? Start here:

- **[Installation Guide](Installation-Guide)** - Complete setup instructions for Docker and Python
- **[Quick Start](Quick-Start)** - Get up and running in 5 minutes
- **[Configuration Guide](Configuration)** - Configure TAK servers and data streams

## Documentation

### Core Guides

- **[Installation](Installation-Guide)** - Docker and Python deployment options
- **[Configuration](Configuration)** - TAK servers, streams, and plugins
- **[TAK Server Identity](TAK-Server-Identity)** - Announce TrakBridge in the TAK roster
- **[API Reference](API-Reference)** - Complete API documentation
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

### Plugin Guides

- **[LiveUAMap Plugin](LiveUAMap-Plugin)** - OSINT geolocated news and conflict events
- **[IRC Handler Plugin](IRC-Handler-Plugin)** - Forward TAK messages to IRC channels
- **[Discord Handler Plugin](Discord-Handler-Plugin)** - Forward TAK messages to Discord
- **[Slack Handler Plugin](Slack-Handler-Plugin)** - Forward TAK messages to Slack

### Developer Guides

- **[Plugin Development](Plugin-Development)** - Build custom input plugins
- **[Handler Plugin Development](Handler-Plugin-Development)** - Build custom output handler plugins
- **[Screenshots](Screenshots)** - Visual reference for the TrakBridge UI

## Supported Plugins

### Input Plugins (GPS Trackers & OSINT)

| Plugin | Type | Status |
| ---------- | --------- | --------- |
| **Garmin InReach** | GPS Tracker | ✅ Available |
| **SPOT Tracker** | GPS Tracker | ✅ Available |
| **Traccar** | GPS Tracker | ✅ Available |
| **Deepstate** | OSINT | ✅ Available |
| **[LiveUAMap](LiveUAMap-Plugin)** | OSINT | ✅ Available |

### Output Handler Plugins (Bidirectional TAK)

| Plugin | Type | Status |
| ---------- | --------- | --------- |
| **[IRC](IRC-Handler-Plugin)** | Output | ✅ Available |
| **[Discord](Discord-Handler-Plugin)** | Output | ✅ Available |
| **[Slack](Slack-Handler-Plugin)** | Output | ✅ Available |
| **Sample Custom Plugin** | Output | ✅ Available |

## Need Help?

- **[Troubleshooting Guide](Troubleshooting)** - Common issues and solutions
- **[GitHub Issues](https://github.com/emfoursolutions/trakbridge/issues)** - Report bugs or request features
- **[Discussions](https://github.com/emfoursolutions/trakbridge/discussions)** - Community support

## Quick Reference

### System Requirements
- **Docker**: Docker Engine 28.0.0+ and Docker Compose 2.0+
- **Python**: Python 3.12+ (for development)
- **Database**: PostgreSQL 15+, MySQL 8+, or SQLite 3.35+

### Default Ports
- **Web Interface**: 5000 (HTTP) / 443 (HTTPS)
- **API**: Same as web interface
- **Database**: 5432 (PostgreSQL) / 3306 (MySQL)

### Key Directories
- **Configuration**: `/app/config/`
- **Logs**: `/app/logs/`
- **Certificates**: `/app/certs/`
- **Data**: `/app/data/`