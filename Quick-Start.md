# TrakBridge

A comprehensive web application for bridging tracking devices and services to TAK (Team Awareness Kit) servers. Provides real-time data streaming from various GPS sources to TAK servers for situational awareness.

## Features

- **Multi-Source Integration**: Support for Garmin InReach, SPOT Trackers, Traccar, and more
- **Bidirectional TAK Communication**: Receive CoT messages from TAK servers and forward to external systems
- **Output Handler Plugins**: Forward TAK messages to IRC, Discord, and Slack channels
- **OSINT Plugins**: LiveUAMap geolocated news and conflict events on TAK maps
- **TAK Server Management**: Configure multiple TAK server connections with certificate support
- **TrakBridge Identity**: Announce TrakBridge as a named client in the TAK roster
- **Real-Time Streaming**: Continuous data forwarding with health monitoring
- **Web Interface**: Dashboard for stream management and monitoring
- **Plugin Architecture**: Extensible system for adding new data sources and output handlers
- **Security Hardened**: CSRF protection, session hardening, HTTP security headers, XML security
- **Enterprise Ready**: Multi-database support, SSL/TLS, backup & recovery

## Quick Start

### Docker (Recommended)

```bash
# Download setup files
wget https://raw.githubusercontent.com/emfoursolutions/trakbridge/main/docker-compose.yml
wget https://raw.githubusercontent.com/emfoursolutions/trakbridge/main/init/setup.sh

# Setup and run
chmod +x setup.sh
./setup.sh --enable-nginx --nginx-ssl yourdomain.com
docker-compose --profile postgres --profile nginx up -d
```

Access the web interface at `https://yourdomain.com`

### Python Development

```bash
git clone <repository-url>
cd trakbridge
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

## Basic Usage

1. **Configure TAK Server**: Add your TAK server details and certificates
2. **Create Input Stream**: Select a GPS provider or OSINT source and configure credentials
3. **Create Output Stream**: Optionally set up IRC, Discord, or Slack handler plugins to forward TAK messages
4. **Start Streaming**: Monitor real-time data flow to and from your TAK server
