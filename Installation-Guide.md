# Installation Guide

This guide covers all installation methods for TrakBridge, from quick Docker deployments to development setups.

## Prerequisites

### Docker Deployment (Recommended)
- Docker Engine 20.10 or higher
- Docker Compose 2.0 or higher
- 2GB RAM minimum (4GB recommended)
- 10GB free disk space

### Python Development
- Python 3.12 or higher
- pip package installer
- Virtual environment support
- Git for cloning the repository

## Docker Installation

### Quick Start (Production)

```bash
# Download required files
wget https://raw.githubusercontent.com/emfoursolutions/trakbridge/main/docker-compose.yml
wget https://raw.githubusercontent.com/emfoursolutions/trakbridge/main/init/setup.sh

# Make setup script executable
chmod +x setup.sh

# Run setup with SSL support
./setup.sh --enable-nginx --nginx-ssl yourdomain.com

# Deploy with PostgreSQL and Nginx
docker-compose --profile postgres --profile nginx up -d
```

### Step-by-Step Installation

#### 1. Download Files

```bash
# Create project directory
mkdir trakbridge && cd trakbridge

# Download docker-compose.yml
wget https://raw.githubusercontent.com/emfoursolutions/trakbridge/main/docker-compose.yml

# Download setup script
wget https://raw.githubusercontent.com/emfoursolutions/trakbridge/main/init/setup.sh
chmod +x setup.sh
```

#### 2. Generate Secrets

The setup script generates required secrets and certificates:

```bash
# Basic setup (no SSL)
./setup.sh

# With Nginx reverse proxy
./setup.sh --enable-nginx

# With SSL certificate for domain
./setup.sh --enable-nginx --nginx-ssl yourdomain.com
```

This creates:
- `secrets/db_password` - Database password
- `secrets/secret_key` - Flask session key
- `secrets/tb_master_key` - Encryption key for sensitive data
- `docker/nginx/ssl/` - SSL certificates (if enabled)

#### 3. Configure Environment

Edit the `x-environment` section in `docker-compose.yml`:

```yaml
x-environment: &default-environment
  # Application Settings
  APP_VERSION: "latest"
  FLASK_ENV: "production"
  APP_PORT: "5000"
  
  # Database Configuration - Choose ONE
  # PostgreSQL (Recommended)
  DB_TYPE: "postgresql"
  DB_HOST: "postgres"
  DB_PORT: "5432"
  DB_NAME: "trakbridge"
  DB_USER: "trakbridge"
  
  # MySQL Alternative
  # DB_TYPE: "mysql"
  # DB_HOST: "mysql"
  # DB_PORT: "3306"
  # DB_NAME: "trakbridge"
  # DB_USER: "trakbridge"
  
  # SQLite (Development Only)
  # DB_TYPE: "sqlite"
```

#### 4. Choose Deployment Profile

### Deployment Profiles

#### PostgreSQL + Nginx (Recommended)
Production-ready with PostgreSQL database and SSL termination:

```bash
docker-compose --profile postgres --profile nginx up -d
```

**Services:** TrakBridge app, PostgreSQL, Nginx reverse proxy

#### MySQL + Nginx
Alternative database with SSL termination:

```bash
docker-compose --profile mysql --profile nginx up -d
```

**Services:** TrakBridge app, MySQL, Nginx reverse proxy

#### SQLite + Nginx
Lightweight option with SSL termination:

```bash
docker-compose --profile nginx up -d
```

**Services:** TrakBridge app, Nginx reverse proxy

#### App Only
Minimal deployment (external database required):

```bash
docker-compose up -d
```

**Services:** TrakBridge app only

### SSL Certificate Configuration

#### Self-Signed Certificates (Development)

```bash
# Generate self-signed certificate
./setup.sh --enable-nginx --nginx-ssl localhost

# Or for specific domain
./setup.sh --enable-nginx --nginx-ssl dev.example.com
```

#### Let's Encrypt (Production)

```bash
# Install certbot
sudo apt-get update
sudo apt-get install certbot

# Stop nginx temporarily
docker-compose stop nginx

# Generate certificate
sudo certbot certonly --standalone -d yourdomain.com

# Copy certificates
sudo cp /etc/letsencrypt/live/yourdomain.com/fullchain.pem docker/nginx/ssl/trakbridge.crt
sudo cp /etc/letsencrypt/live/yourdomain.com/privkey.pem docker/nginx/ssl/trakbridge.key

# Fix permissions
sudo chown $USER:$USER docker/nginx/ssl/trakbridge.*

# Restart nginx
docker-compose --profile nginx up -d
```

#### Custom Certificates

```bash
# Copy your certificates
cp your-certificate.crt docker/nginx/ssl/trakbridge.crt
cp your-private-key.key docker/nginx/ssl/trakbridge.key

# Set proper permissions
chmod 644 docker/nginx/ssl/trakbridge.crt
chmod 600 docker/nginx/ssl/trakbridge.key
```

## Python Development Installation

### 1. Clone Repository

```bash
git clone https://github.com/emfoursolutions/trakbridge.git
cd trakbridge
```

### 2. Create Virtual Environment

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Linux/macOS:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
# Install Python dependencies
pip install -r requirements.txt

# Install development dependencies (optional)
pip install -r requirements-dev.txt
```

### 4. Environment Configuration

Create a `.env` file in the project root:

```env
# Flask Configuration
FLASK_ENV=development
FLASK_APP=app.py
SECRET_KEY=your-secret-key-here-generate-a-random-string
TB_MASTER_KEY=your-master-key-here-generate-a-random-string

# Database Configuration
# SQLite for development
DATABASE_URL=sqlite:///trakbridge.db

# PostgreSQL for production
# DATABASE_URL=postgresql://user:password@localhost:5432/trakbridge

# MySQL for production
# DATABASE_URL=mysql://user:password@localhost:3306/trakbridge

# Logging
LOG_LEVEL=INFO
DEBUG=true

# Application Settings
APP_PORT=8080
MAX_WORKER_THREADS=10
```

### 5. Initialize Database

```bash
# Initialize database migrations
flask db init

# Create initial migration
flask db migrate -m "Initial migration"

# Apply migrations
flask db upgrade
```

### 6. Run Application

```bash
# Start development server
python app.py

# Or use Flask CLI
flask run --host=0.0.0.0 --port=8080
```

The application will be available at `http://localhost:8080`

## Verification

### Health Check

```bash
# Basic health check
curl -f http://localhost:5000/api/health

# Detailed health check
curl -f http://localhost:5000/api/health/detailed
```

### Container Status

```bash
# Check running containers
docker-compose ps

# View logs
docker-compose logs -f trakbridge

# View all service logs
docker-compose logs -f
```

## Post-Installation

### 1. Access Web Interface

Navigate to:
- **HTTP**: `http://yourdomain.com:5000`
- **HTTPS**: `https://yourdomain.com`

### 2. Initial Setup

1. **Create Admin User** (if required)
2. **Configure TAK Server** - Add your first TAK server
3. **Test Connection** - Verify TAK server connectivity
4. **Create Stream** - Set up your first data stream

### 3. Configure Firewall

```bash
# Allow HTTP/HTTPS traffic
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Allow custom port (if not using nginx)
sudo ufw allow 5000/tcp
```

## Next Steps

- **[[Configuration Guide](https://claude.ai/chat/Configuration)](Configuration)** - Configure TAK servers and streams
- **[[Security Guide](https://claude.ai/chat/Security)](Security)** - Secure your installation
- **[[Monitoring Guide](https://claude.ai/chat/Monitoring)](Monitoring)** - Set up monitoring and alerting
- **[[Backup Guide](https://claude.ai/chat/Backup-Recovery)](Backup-Recovery)** - Configure backup strategies

## Troubleshooting

If you encounter issues during installation, see the **[[Troubleshooting Guide](https://claude.ai/chat/Troubleshooting)](Troubleshooting)** for common solutions.