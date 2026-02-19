# Stream Radio Setup - AzuraCast

A production-ready Docker setup for deploying an online radio station using AzuraCast with Nginx reverse proxy and automatic SSL certificates.

## Table of Contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Architecture](#architecture)
- [Commands Reference](#commands-reference)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [Support](#support)

## Overview

This repository provides a complete Docker infrastructure for running a professional online radio station. Features include:

- Full administrative panel for radio management
- Audio streaming via Icecast/Shoutcast
- Integrated AutoDJ with automatic playlists
- Free SSL certificates with automatic renewal
- Nginx reverse proxy optimized for streaming
- SFTP access for music uploads

## Requirements

| Requirement | Specification |
|-------------|---------------|
| Server | Ubuntu 20.04+ or equivalent, minimum 2GB RAM |
| Docker | Version 20.10 or higher |
| Docker Compose | Version 2.0 or higher |
| Domain | Pointing to your server IP |
| Open Ports | 80, 443, 2022, 8000-8046 |

### Installing Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```

## Installation

### Step 1: Clone the repository

```bash
git clone https://github.com/your-username/stream-radio-setup-azuracast.git
cd stream-radio-setup-azuracast
```

### Step 2: Configure environment variables

```bash
cp .env.example .env
```

Edit the `.env` file:

```env
DOMAIN=radio.yourdomain.com
LETSENCRYPT_EMAIL=your-email@example.com
TIMEZONE=America/New_York
```

### Step 3: Start the services

```bash
docker compose up -d
```

### Step 4: Access the panel

Wait 2-3 minutes for initialization, then access:

```
https://your-domain.com
```

The AzuraCast setup wizard will guide you through the initial configuration.

## Configuration

### DNS Setup

Create a DNS record at your domain provider:

| Type | Name | Value | TTL |
|------|------|-------|-----|
| A | radio | YOUR_SERVER_IP | 300 |

### Firewall Rules

```bash
# Ubuntu/Debian (UFW)
sudo ufw allow 80,443,2022/tcp
sudo ufw allow 8000:8046/tcp

# CentOS/RHEL (Firewalld)
sudo firewall-cmd --permanent --add-port={80,443,2022}/tcp
sudo firewall-cmd --permanent --add-port=8000-8046/tcp
sudo firewall-cmd --reload
```

## Usage

### Creating a Station

1. Access the admin panel at `https://your-domain.com`
2. Navigate to **Stations** → **Add Station**
3. Configure station name, description, and audio format
4. Note the generated streaming credentials

### Live Broadcasting

Configure your broadcasting software (BUTT, OBS Studio, Mixxx) with:

| Field | Value |
|-------|-------|
| Server | your-domain.com |
| Port | 8000 (or as configured) |
| Mount Point | /radio |
| Username | (from panel) |
| Password | (from panel) |

### Uploading Music

**Via Web Panel:**
- Navigate to your station → **Media** → **Music Library**
- Drag and drop your files

**Via SFTP:**
- Host: `your-domain.com`
- Port: `2022`
- Credentials: configured in panel

## Architecture

```
                         INTERNET
                            │
           ┌────────────────┼────────────────┐
           │                │                │
           ▼                ▼                ▼
    ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
    │  Port 80/443│  │ Port 8000+  │  │  Port 2022  │
    │   (Nginx)   │  │  (Streams)  │  │   (SFTP)    │
    └──────┬──────┘  └──────┬──────┘  └──────┬──────┘
           │                │                │
           └────────────────┼────────────────┘
                            ▼
    ┌─────────────────────────────────────────────┐
    │                  AZURACAST                   │
    │  ┌───────────┐ ┌───────────┐ ┌───────────┐  │
    │  │ Web Panel │ │  Icecast  │ │ Liquidsoap│  │
    │  └───────────┘ └───────────┘ └───────────┘  │
    └─────────────────────────────────────────────┘
```

### Containers

| Container | Purpose |
|-----------|---------|
| nginx-proxy | Reverse proxy, SSL termination |
| acme-companion | Automatic SSL certificate management |
| azuracast | Main application (panel, streaming, AutoDJ) |

## Commands Reference

### Container Management

```bash
# View service status
docker compose ps

# View logs
docker compose logs -f

# View specific service logs
docker compose logs -f azuracast

# Restart services
docker compose restart

# Stop services
docker compose down

# Stop and remove volumes (destroys data)
docker compose down -v
```

### Updates

```bash
# Pull new images
docker compose pull

# Recreate containers
docker compose up -d
```

### Backup

```bash
# Create AzuraCast backup
docker exec azuracast /var/azuracast/www/bin/console azuracast:backup

# Access container shell
docker exec -it azuracast bash
```

### SSL Management

```bash
# Check certificate status
docker compose logs acme-companion | grep -i certificate

# Force renewal check
docker exec acme-companion /app/signal_le_service
```

## Troubleshooting

### 502 Bad Gateway

AzuraCast may still be initializing. Wait a few minutes and check:

```bash
docker compose ps
docker compose logs azuracast | tail -50
```

### SSL Not Working

Verify DNS is pointing correctly:

```bash
dig +short your-domain.com
docker compose logs acme-companion
```

### Streams Not Connecting

Ensure ports are open:

```bash
nc -zv your-domain.com 8000
```

### Low Disk Space

```bash
docker system prune -a
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -m 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Open a Pull Request

## Resources

- [AzuraCast Documentation](https://docs.azuracast.com/)
- [AzuraCast GitHub](https://github.com/AzuraCast/AzuraCast)
- [nginx-proxy](https://github.com/nginx-proxy/nginx-proxy)

---

## Support

If you find this project useful, consider supporting its development.

<p align="center">
  <a href="https://www.paypal.com/donate/?hosted_button_id=UAB9LYC87EVBC">
    <img src="https://img.shields.io/badge/Donate-PayPal-0070ba?style=for-the-badge&logo=paypal" alt="Donate via PayPal">
  </a>
</p>

---

MIT License
