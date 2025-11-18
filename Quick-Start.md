# Quick Start Guide

Get ChurchCRM up and running quickly!

## 📖 Installation (New Users)

**👉 [Start Here: Official Installation Guide](https://churchcrm.io/install.html)**

Visit the main website installation guide for comprehensive step-by-step instructions including:
- System requirements
- Softaculous (one-click installation)
- cPanel manual installation
- Direct download installation
- File permissions and database setup

## Advanced Installation Options

For specific scenarios beyond the main guide:
- **Shared Hosting**: [cPanel shared hosting](Installing-ChurchCRM-in-cPanel-shared-hosting)
- **Self-Hosted Linux**: [Rocky Linux](Self‐Hosted-on-RockyLinux) or [Generic Linux](Self-Hosting-on-Linux)
- **Cloud**: [Azure](Installing-LAMP-and-ChurchCRM-on-Azure) or [Oracle Cloud](Install-Church-CRM-on-Oracle-Cloud-Free-Tier)
- **Local Development**: [XAMPP](Installing-xampp-for-ChurchCRM), [WAMP](WAMP), or [MAMP Pro](MAMP-Pro)

## For Developers

### 🐳 Docker Development (Recommended)

**Prerequisites:**
- [Git](https://git-scm.com/)
- [Node.js 20+](https://nodejs.org/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

**Setup (5 minutes):**
```bash
# 1. Clone repository
git clone https://github.com/ChurchCRM/CRM.git
cd CRM

# 2. Install dependencies
npm ci
npm run deploy

# 3. Start development environment
docker compose -f "docker/docker-compose.test-php8-apache.yaml" up -d --build

# 4. Access ChurchCRM
open http://localhost/
# Login: admin / changeme
```

**Development Tools:**
- **Application**: http://localhost/
- **Database Admin**: http://localhost:8088/ (adminer)
- **Email Testing**: http://localhost:8025/
- **View Logs**: `npm run docker-dev-logs`

### 🔧 Alternative Development Setup

If you prefer not to use Docker:

1. **Install Requirements**: See [ChurchCRM System Requirements](ChurchCRM-Application-Platform-Prerequisites)
2. **Clone Repository**: `git clone https://github.com/ChurchCRM/CRM.git`
3. **Install Dependencies**: `npm ci && npm run deploy`
4. **Configure Database**: Create database and run setup wizard
5. **Access**: http://localhost/churchcrm/

## After Installation

### Initial Setup
1. **Access ChurchCRM** at your domain/IP
2. **Login** with default credentials: `admin` / `changeme`
3. **Change Password** (you'll be prompted)
4. **Configure Church Info** in System Settings
5. **Set up Email** for notifications (optional)

### Next Steps
- [First Run Configuration Items](First-Run-Configuration-Items)
- [Features Overview](Features)
- [User Documentation](User-Docs)

## Need Help?

### Common Issues
- [FAQs](FAQs) - Frequently asked questions
- [Troubleshooting](Troubleshooting) - Common problems and solutions
- [500 Error](500-Error) - Server error fixes

### Getting Support
- [GitHub Issues](https://github.com/ChurchCRM/CRM/issues) - Bug reports
- [Matrix Chat](https://gitter.im/ChurchCRM/CRM) - Community support
- [Contributing](Contributing) - How to help improve ChurchCRM

## System Requirements Summary

For complete system requirements, see [ChurchCRM System Requirements](ChurchCRM-Application-Platform-Prerequisites).

| Component | Requirement |
|-----------|-------------|
| **PHP** | See [System Requirements](ChurchCRM-Application-Platform-Prerequisites) |
| **Database** | See [System Requirements](ChurchCRM-Application-Platform-Prerequisites) |
| **Web Server** | Apache (recommended) |
| **Memory** | See [System Requirements](ChurchCRM-Application-Platform-Prerequisites) |
| **Storage** | See [System Requirements](ChurchCRM-Application-Platform-Prerequisites) |