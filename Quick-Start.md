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

### 🚀 GitHub Codespaces (Easiest & Recommended!)

**Zero setup required** - Everything installs automatically in your browser!

1. Go to [ChurchCRM Repository](https://github.com/ChurchCRM/CRM)
2. Click **Code** → **Codespaces** → **Create codespace on master**
3. Wait 2-3 minutes for automatic setup
4. **Code is immediately ready** - you can start editing
5. Run: `npm run docker:dev:start` to start the application
6. Access at http://localhost/ (admin/changeme)

**What's automatically installed:**
- PHP 8.2+, Node.js 22, Docker, Git LFS
- All npm and Composer dependencies
- Frontend already built
- VS Code extensions configured

For details, see [Development Guide](Development).

### 💻 VS Code Dev Containers (Local)

If you prefer to develop locally:

1. Install [VS Code](https://code.visualstudio.com/)
2. Install **"Dev Containers"** extension
3. Clone and open: `git clone https://github.com/ChurchCRM/CRM.git && cd CRM`
4. Click **"Reopen in Container"** when prompted
5. Wait for automatic setup (~2 minutes)
6. Run: `npm run docker:dev:start`

Same automated setup as Codespaces!

### 🐳 Manual Docker Setup (Alternative)

If you prefer manual setup instead of Codespaces or Dev Containers:

1. **Install requirements**: Git, PHP 8.2+, Node.js 22+, Docker
2. Clone and setup:
```bash
git clone https://github.com/ChurchCRM/CRM.git
cd CRM
npm ci && npm run build:frontend
docker compose -f "docker/docker-compose.test-php8-apache.yaml" up -d
```
3. Access at http://localhost/ (admin/changeme)

For comprehensive setup details, see [Development Guide](Development).

### 🔧 Alternative Development Setup

If you prefer not to use Docker:

1. **Install Requirements**: See [ChurchCRM System Requirements](ChurchCRM-Application-Platform-Prerequisites)
2. **Clone Repository**: `git clone https://github.com/ChurchCRM/CRM.git`
3. **Install Dependencies**: `npm ci && npm run deploy`
4. **Configure Database**: Create database and run setup wizard
5. **Access**: http://localhost/churchcrm/

## Next Steps

After installation or development setup, see [Development Guide](Development) for comprehensive information about:
- Initial setup and configuration
- Running the application
- Debugging and troubleshooting
- Getting developer support

## System Requirements Summary

For complete system requirements, see [ChurchCRM System Requirements](ChurchCRM-Application-Platform-Prerequisites).

| Component | Requirement |
|-----------|-------------|
| **PHP** | See [System Requirements](ChurchCRM-Application-Platform-Prerequisites) |
| **Database** | See [System Requirements](ChurchCRM-Application-Platform-Prerequisites) |
| **Web Server** | Apache (recommended) |
| **Memory** | See [System Requirements](ChurchCRM-Application-Platform-Prerequisites) |
| **Storage** | See [System Requirements](ChurchCRM-Application-Platform-Prerequisites) |