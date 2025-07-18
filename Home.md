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
- **[API Reference](API-Reference)** - Complete API documentation
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

## 🔌 Supported Providers

| Provider | Status | Documentation |
|----------|---------|---------------|
| **Garmin InReach** | ✅ Available | [Setup Guide](Providers-Garmin-InReach) |
| **SPOT Tracker** | ✅ Available | [Setup Guide](Providers-SPOT-Tracker) |
| **Traccar** | ✅ Available | [Setup Guide](Providers-Traccar) |
| **Deepstate** | 🚧 Planned | Coming Soon |
| **LiveUAMap** | 🚧 Planned | Coming Soon |

## Need Help?

- **[Troubleshooting Guide](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions
- **[GitHub Issues](https://github.com/emfoursolutions/trakbridge/issues)** - Report bugs or request features
- **[Discussions](https://github.com/emfoursolutions/trakbridge/discussions)** - Community support

## Quick Reference

### System Requirements
- **Docker**: Docker Engine 20.10+ and Docker Compose 2.0+
- **Python**: Python 3.12+ (for development)
- **Database**: PostgreSQL 13+, MySQL 8+, or SQLite 3.35+

### Default Ports
- **Web Interface**: 5000 (HTTP) / 443 (HTTPS)
- **API**: Same as web interface
- **Database**: 5432 (PostgreSQL) / 3306 (MySQL)

### Key Directories
- **Configuration**: `/app/config/`
- **Logs**: `/app/logs/`
- **Certificates**: `/app/certs/`
- **Data**: `/app/data/`