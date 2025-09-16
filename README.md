# phabricator Installation Guide

phabricator is a free and open-source software development platform. Phabricator provides complete software development platform

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 2+ cores
  - RAM: 4GB minimum
  - Storage: 10GB for data
  - Network: HTTP/SSH access
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port 80 (default phabricator port)
  - Various service ports
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install phabricator
sudo dnf install -y phabricator

# Enable and start service
sudo systemctl enable --now phabricator

# Configure firewall
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --reload

# Verify installation
phabricator --version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install phabricator
sudo apt install -y phabricator

# Enable and start service
sudo systemctl enable --now phabricator

# Configure firewall
sudo ufw allow 80

# Verify installation
phabricator --version
```

### Arch Linux

```bash
# Install phabricator
sudo pacman -S phabricator

# Enable and start service
sudo systemctl enable --now phabricator

# Verify installation
phabricator --version
```

### Alpine Linux

```bash
# Install phabricator
apk add --no-cache phabricator

# Enable and start service
rc-update add phabricator default
rc-service phabricator start

# Verify installation
phabricator --version
```

### openSUSE/SLES

```bash
# Install phabricator
sudo zypper install -y phabricator

# Enable and start service
sudo systemctl enable --now phabricator

# Configure firewall
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --reload

# Verify installation
phabricator --version
```

### macOS

```bash
# Using Homebrew
brew install phabricator

# Start service
brew services start phabricator

# Verify installation
phabricator --version
```

### FreeBSD

```bash
# Using pkg
pkg install phabricator

# Enable in rc.conf
echo 'phabricator_enable="YES"' >> /etc/rc.conf

# Start service
service phabricator start

# Verify installation
phabricator --version
```

### Windows

```bash
# Using Chocolatey
choco install phabricator

# Or using Scoop
scoop install phabricator

# Verify installation
phabricator --version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/phabricator

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
phabricator --version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable phabricator

# Start service
sudo systemctl start phabricator

# Stop service
sudo systemctl stop phabricator

# Restart service
sudo systemctl restart phabricator

# Check status
sudo systemctl status phabricator

# View logs
sudo journalctl -u phabricator -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add phabricator default

# Start service
rc-service phabricator start

# Stop service
rc-service phabricator stop

# Restart service
rc-service phabricator restart

# Check status
rc-service phabricator status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'phabricator_enable="YES"' >> /etc/rc.conf

# Start service
service phabricator start

# Stop service
service phabricator stop

# Restart service
service phabricator restart

# Check status
service phabricator status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start phabricator
brew services stop phabricator
brew services restart phabricator

# Check status
brew services list | grep phabricator
```

### Windows Service Manager

```powershell
# Start service
net start phabricator

# Stop service
net stop phabricator

# Using PowerShell
Start-Service phabricator
Stop-Service phabricator
Restart-Service phabricator

# Check status
Get-Service phabricator
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream phabricator_backend {
    server 127.0.0.1:80;
}

server {
    listen 80;
    server_name phabricator.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name phabricator.example.com;

    ssl_certificate /etc/ssl/certs/phabricator.example.com.crt;
    ssl_certificate_key /etc/ssl/private/phabricator.example.com.key;

    location / {
        proxy_pass http://phabricator_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName phabricator.example.com
    Redirect permanent / https://phabricator.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName phabricator.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/phabricator.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/phabricator.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:80/
    ProxyPassReverse / http://127.0.0.1:80/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend phabricator_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/phabricator.pem
    redirect scheme https if !{ ssl_fc }
    default_backend phabricator_backend

backend phabricator_backend
    balance roundrobin
    server phabricator1 127.0.0.1:80 check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R phabricator:phabricator /etc/phabricator
sudo chmod 750 /etc/phabricator

# Configure firewall
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status phabricator

# View logs
sudo journalctl -u phabricator -f

# Monitor resource usage
top -p $(pgrep phabricator)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/phabricator"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/phabricator-backup-$DATE.tar.gz" /etc/phabricator /var/lib/phabricator

echo "Backup completed: $BACKUP_DIR/phabricator-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop phabricator

# Restore from backup
tar -xzf /backup/phabricator/phabricator-backup-*.tar.gz -C /

# Start service
sudo systemctl start phabricator
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u phabricator -n 100
sudo tail -f /var/log/phabricator/phabricator.log

# Check configuration
phabricator --version

# Check permissions
ls -la /etc/phabricator
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep 80

# Test connectivity
telnet localhost 80

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep phabricator)

# Check disk I/O
iotop -p $(pgrep phabricator)

# Check connections
ss -an | grep 80
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  phabricator:
    image: phabricator:latest
    ports:
      - "80:80"
    volumes:
      - ./config:/etc/phabricator
      - ./data:/var/lib/phabricator
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update phabricator

# Debian/Ubuntu
sudo apt update && sudo apt upgrade phabricator

# Arch Linux
sudo pacman -Syu phabricator

# Alpine Linux
apk update && apk upgrade phabricator

# openSUSE
sudo zypper update phabricator

# FreeBSD
pkg update && pkg upgrade phabricator

# Always backup before updates
tar -czf /backup/phabricator-pre-update-$(date +%Y%m%d).tar.gz /etc/phabricator

# Restart after updates
sudo systemctl restart phabricator
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/phabricator

# Clean old logs
find /var/log/phabricator -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/phabricator
```

## Additional Resources

- Official Documentation: https://docs.phabricator.org/
- GitHub Repository: https://github.com/phabricator/phabricator
- Community Forum: https://forum.phabricator.org/
- Best Practices Guide: https://docs.phabricator.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.
