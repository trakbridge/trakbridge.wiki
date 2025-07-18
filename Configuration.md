# Configuration Guide

This guide covers all configuration aspects of TrakBridge, from basic setup to advanced options.

## Environment Variables

### Application Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `FLASK_ENV` | `production` | Flask environment (development/production) |
| `FLASK_APP` | `app.py` | Flask application entry point |
| `APP_PORT` | `5000` | Port for web interface |
| `SECRET_KEY` | *required* | Flask session security key |
| `TB_MASTER_KEY` | *required* | Encryption key for sensitive data |
| `DEBUG` | `false` | Enable debug mode |
| `LOG_LEVEL` | `INFO` | Logging level (DEBUG/INFO/WARNING/ERROR) |

### Database Configuration

#### PostgreSQL (Recommended)
```env
DB_TYPE=postgresql
DB_HOST=postgres
DB_PORT=5432
DB_NAME=trakbridge
DB_USER=trakbridge
DB_PASSWORD_FILE=/run/secrets/db_password
```

#### MySQL
```env
DB_TYPE=mysql
DB_HOST=mysql
DB_PORT=3306
DB_NAME=trakbridge
DB_USER=trakbridge
DB_PASSWORD_FILE=/run/secrets/db_password
```

#### SQLite (Development)
```env
DB_TYPE=sqlite
DATABASE_URL=sqlite:///trakbridge.db
```

### Performance Settings

| Variable | Default | Description |
|----------|---------|-------------|
| `MAX_WORKER_THREADS` | `4` | Maximum worker threads for stream processing |
| `DEBUG` | `false` | Enables DEBUG mode |
| `DEFAULT_POLL_INTERVAL` | `120` | Default poll interval for streams (seconds) |
| `HTTP_TIMEOUT` | `30` | HTTP Timeout for streams (seconds) |

## TAK Server Configuration

### Adding a TAK Server

1. **Navigate to TAK Servers**
   - Go to the TrakBridge web interface
   - Click on "TAK Servers" in the navigation menu
   - Click "Create Server"

2. **Basic Information**
   - **Name**: Descriptive name for the server
   - **Host**: TAK server hostname or IP address
   - **Port**: TAK server port (typically 8089 for TLS)
   - **Protocol**: Connection protocol (TCP/TLS/UDP)

3. **Security Settings**
   - **Use TLS**: Enable for secure connections
   - **Verify SSL**: Verify server certificates
   - **Client Certificate**: Upload P12/PKCS12 certificate file
   - **Certificate Password**: Password for the certificate file

### Certificate Management

#### P12/PKCS12 Certificates

```bash
# Convert PEM to P12 format
openssl pkcs12 -export -out client.p12 -inkey client.key -in client.crt -certfile ca.crt

# Verify P12 certificate
openssl pkcs12 -info -in client.p12
```

#### Certificate Validation

Before saving, TrakBridge validates certificates:
- **Format verification**: Ensures valid P12 format
- **Password validation**: Confirms password is correct
- **Certificate chain**: Validates certificate chain if CA is provided

### Connection Testing

Use the built-in connection tester:

1. **Test Connection**: Verifies basic network connectivity
2. **Validate Certificate**: Confirms certificate is valid and trusted
3. **Full Test**: Complete connection test with authentication

## Stream Configuration

### Creating a Data Stream

1. **Navigate to Data Streams**
   - Go to "Data Streams" in the navigation menu
   - Click "Create Stream"

2. **Basic Settings**
   - **Stream Name**: Descriptive name for the stream
   - **Stream Provider**: Select the GPS provider (Garmin, SPOT, Traccar)
   - **TAK Server**: Select target TAK server
   - **Active**: Enable/disable the stream

3. **Timing Configuration**
   - **Poll Interval**: Time between data requests (seconds)
   - **COT Stale Time**: How long TAK icons remain visible (seconds)
   - **Retry Interval**: Time between retry attempts (seconds)

4. **Message Configuration**
   - **CoT Type**: Cursor-on-Target message type
   - **CoT How**: How the position was obtained
   - **CoT Stale**: Stale time for CoT messages