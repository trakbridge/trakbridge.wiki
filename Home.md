<html><head></head><body><h1>TrakBridge Wiki</h1>
<p>Welcome to the TrakBridge documentation! This wiki provides comprehensive guides for installation, configuration, and operation of TrakBridge.</p>
<h2>🚀 Getting Started</h2>
<p>New to TrakBridge? Start here:</p>
<ul>
<li><strong><a href="https://claude.ai/chat/Installation">Installation Guide</a></strong> - Complete setup instructions for Docker and Python</li>
<li><strong><a href="https://claude.ai/chat/Quick-Start">Quick Start</a></strong> - Get up and running in 5 minutes</li>
<li><strong><a href="https://claude.ai/chat/Configuration">Configuration Guide</a></strong> - Configure TAK servers and data streams</li>
</ul>
<h2>📚 Documentation</h2>
<h3>Core Guides</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/Installation">Installation</a></strong> - Docker and Python deployment options</li>
<li><strong><a href="https://claude.ai/chat/Configuration">Configuration</a></strong> - TAK servers, streams, and plugins</li>
<li><strong><a href="https://claude.ai/chat/User-Guide">User Guide</a></strong> - Using the web interface</li>
<li><strong><a href="https://claude.ai/chat/API-Reference">API Reference</a></strong> - Complete API documentation</li>
</ul>
<h3>Operations &amp; Maintenance</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/Monitoring">Monitoring</a></strong> - Health checks, logs, and metrics</li>
<li><strong><a href="https://claude.ai/chat/Backup-Recovery">Backup &amp; Recovery</a></strong> - Data protection strategies</li>
<li><strong><a href="https://claude.ai/chat/Security">Security</a></strong> - Security best practices and configuration</li>
<li><strong><a href="https://claude.ai/chat/Troubleshooting">Troubleshooting</a></strong> - Common issues and solutions</li>
</ul>
<h3>Development</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/Plugin-Development">Plugin Development</a></strong> - Creating custom stream providers</li>
<li><strong><a href="https://claude.ai/chat/Contributing">Contributing</a></strong> - How to contribute to the project</li>
<li><strong><a href="https://claude.ai/chat/Architecture">Architecture</a></strong> - Technical architecture overview</li>
</ul>
<h2>🔌 Supported Providers</h2>

Provider | Status | Documentation
-- | -- | --
Garmin InReach | ✅ Available | Setup Guide
SPOT Tracker | ✅ Available | Setup Guide
Traccar | ✅ Available | Setup Guide
Deepstate | 🚧 Planned | Coming Soon
LiveUAMap | 🚧 Planned | Coming Soon


<h2>🛠️ Quick Links</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/API-Reference#health-management">Health Check Endpoint</a></strong> - Monitor system health</li>
<li><strong><a href="https://claude.ai/chat/Configuration#environment-variables">Environment Variables</a></strong> - All configuration options</li>
<li><strong><a href="https://claude.ai/chat/Installation#deployment-profiles">Docker Compose Profiles</a></strong> - Different deployment configurations</li>
<li><strong><a href="https://claude.ai/chat/Security#ssltls-configuration">SSL/TLS Setup</a></strong> - Certificate management</li>
</ul>
<h2>🆘 Need Help?</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/Troubleshooting">Troubleshooting Guide</a></strong> - Common issues and solutions</li>
<li><strong><a href="https://claude.ai/chat/FAQ">FAQ</a></strong> - Frequently asked questions</li>
<li><strong><a href="https://github.com/emfoursolutions/trakbridge/issues">GitHub Issues</a></strong> - Report bugs or request features</li>
<li><strong><a href="https://github.com/emfoursolutions/trakbridge/discussions">Discussions</a></strong> - Community support</li>
</ul>
<h2>📋 Quick Reference</h2>
<h3>System Requirements</h3>
<ul>
<li><strong>Docker</strong>: Docker Engine 20.10+ and Docker Compose 2.0+</li>
<li><strong>Python</strong>: Python 3.12+ (for development)</li>
<li><strong>Database</strong>: PostgreSQL 13+, MySQL 8+, or SQLite 3.35+</li>
</ul>
<h3>Default Ports</h3>
<ul>
<li><strong>Web Interface</strong>: 5000 (HTTP) / 443 (HTTPS)</li>
<li><strong>API</strong>: Same as web interface</li>
<li><strong>Database</strong>: 5432 (PostgreSQL) / 3306 (MySQL)</li>
</ul>
<h3>Key Directories</h3>
<ul>
<li><strong>Configuration</strong>: <code>/app/config/</code></li>
<li><strong>Logs</strong>: <code>/app/logs/</code></li>
<li><strong>Certificates</strong>: <code>/app/certs/</code></li>
<li><strong>Data</strong>: <code>/app/data/</code></li>
</ul></body></html># TrakBridge Wiki

Welcome to the TrakBridge documentation! This wiki provides comprehensive guides for installation, configuration, and operation of TrakBridge.

## 🚀 Getting Started

New to TrakBridge? Start here:

- **[[Installation Guide](https://claude.ai/chat/Installation)](Installation)** - Complete setup instructions for Docker and Python
- **[[Quick Start](https://claude.ai/chat/Quick-Start)](Quick-Start)** - Get up and running in 5 minutes
- **[[Configuration Guide](https://claude.ai/chat/Configuration)](Configuration)** - Configure TAK servers and data streams

## 📚 Documentation

### Core Guides
- **[[Installation](https://claude.ai/chat/Installation)](Installation)** - Docker and Python deployment options
- **[[Configuration](https://claude.ai/chat/Configuration)](Configuration)** - TAK servers, streams, and plugins
- **[[User Guide](https://claude.ai/chat/User-Guide)](User-Guide)** - Using the web interface
- **[[API Reference](https://claude.ai/chat/API-Reference)](API-Reference)** - Complete API documentation

### Operations & Maintenance
- **[[Monitoring](https://claude.ai/chat/Monitoring)](Monitoring)** - Health checks, logs, and metrics
- **[[Backup & Recovery](https://claude.ai/chat/Backup-Recovery)](Backup-Recovery)** - Data protection strategies
- **[[Security](https://claude.ai/chat/Security)](Security)** - Security best practices and configuration
- **[[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting)** - Common issues and solutions

### Development
- **[[Plugin Development](https://claude.ai/chat/Plugin-Development)](Plugin-Development)** - Creating custom stream providers
- **[[Contributing](https://claude.ai/chat/Contributing)](Contributing)** - How to contribute to the project
- **[[Architecture](https://claude.ai/chat/Architecture)](Architecture)** - Technical architecture overview

## 🔌 Supported Providers

| Provider | Status | Documentation |
|----------|---------|---------------|
| **Garmin InReach** | ✅ Available | [[Setup Guide](https://claude.ai/chat/Providers-Garmin-InReach)](Providers-Garmin-InReach) |
| **SPOT Tracker** | ✅ Available | [[Setup Guide](https://claude.ai/chat/Providers-SPOT-Tracker)](Providers-SPOT-Tracker) |
| **Traccar** | ✅ Available | [[Setup Guide](https://claude.ai/chat/Providers-Traccar)](Providers-Traccar) |
| **Deepstate** | 🚧 Planned | Coming Soon |
| **LiveUAMap** | 🚧 Planned | Coming Soon |

## 🛠️ Quick Links

- **[[Health Check Endpoint](https://claude.ai/chat/API-Reference#health-management)](API-Reference#health-management)** - Monitor system health
- **[[Environment Variables](https://claude.ai/chat/Configuration#environment-variables)](Configuration#environment-variables)** - All configuration options
- **[[Docker Compose Profiles](https://claude.ai/chat/Installation#deployment-profiles)](Installation#deployment-profiles)** - Different deployment configurations
- **[[SSL/TLS Setup](https://claude.ai/chat/Security#ssltls-configuration)](Security#ssltls-configuration)** - Certificate management

## 🆘 Need Help?

- **[[Troubleshooting Guide](https://claude.ai/chat/Troubleshooting)](Troubleshooting)** - Common issues and solutions
- **[[FAQ](https://claude.ai/chat/FAQ)](FAQ)** - Frequently asked questions
- **[[GitHub Issues](https://github.com/emfoursolutions/trakbridge/issues)](https://github.com/emfoursolutions/trakbridge/issues)** - Report bugs or request features
- **[[Discussions](https://github.com/emfoursolutions/trakbridge/discussions)](https://github.com/emfoursolutions/trakbridge/discussions)** - Community support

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