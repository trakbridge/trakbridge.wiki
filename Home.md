# TrakBridge Wiki

Welcome to the TrakBridge documentation! This wiki provides comprehensive guides for installation, configuration, and operation of TrakBridge.

## 🚀 Getting Started

New to TrakBridge? Start here:

- **[Installation Guide](Installation-Guide)** - Complete setup instructions for Docker and Python
- **[Quick Start](Quick-Start)** - Get up and running in 5 minutes
- **[Configuration Guide](Configuration)** - Configure TAK servers and data streams

## 📚 Documentation

### Core Guides
- **[Installation](Installation)** - Docker and Python deployment options
- **[Configuration](Configuration)** - TAK servers, streams, and plugins
- **[User Guide](User-Guide)** - Using the web interface
- **[API Reference](API-Reference)** - Complete API documentation

### Operations & Maintenance
- **[Monitoring](Monitoring)** - Health checks, logs, and metrics
- **[Backup & Recovery](Backup-Recovery)** - Data protection strategies
- **[Security](Security)** - Security best practices and configuration
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

### Development
- **[Plugin Development](Plugin-Development)** - Creating custom stream providers
- **[Contributing](Contributing)** - How to contribute to the project
- **[Architecture](Architecture)** - Technical architecture overview

## 🔌 Supported Providers

| Provider | Status | Documentation |
|----------|---------|---------------|
| **Garmin InReach** | ✅ Available | [Setup Guide](Providers-Garmin-InReach) |
| **SPOT Tracker** | ✅ Available | [Setup Guide](Providers-SPOT-Tracker) |
| **Traccar** | ✅ Available | [Setup Guide](Providers-Traccar) |
| **Deepstate** | 🚧 Planned | Coming Soon |
| **LiveUAMap** | 🚧 Planned | Coming Soon |

## 🛠️ Quick Links

- **[Health Check Endpoint](API-Reference#health-management)** - Monitor system health
- **[Environment Variables](Configuration#environment-variables)** - All configuration options
- **[Docker Compose Profiles](Installation#deployment-profiles)** - Different deployment configurations
- **[SSL/TLS Setup](Security#ssltls-configuration)** - Certificate management

## 🆘 Need Help?

- **[Troubleshooting Guide](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions
- **[GitHub Issues](https://github.com/emfoursolutions/trakbridge/issues)** - Report bugs or request features
- **[Discussions](https://github.com/emfoursolutions/trakbridge/discussions)** - Community support

## 📋 Quick Reference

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