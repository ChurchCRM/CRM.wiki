# Self-hosting on Linux

This is a reference page that provides links to several of the available wiki pages regarding self hosting of ChurchCRM on various flavors of Linux:

## Current Installation Guides

* **[Rocky Linux 8](Self‐Hosted-on-RockyLinux)** - Recommended for new installations
* **[Ubuntu Quick Install](Quick-Start#️-self-hosted-linux-ubunturocky-linux)** - Automated script for Ubuntu/Debian

## Alternative Options

* [Generic Linux install](Install---Self-Hosted-Linux) - Archived, contains outdated information
* [CentOS 7](Installing-on-CentOS-7) - For older systems still using CentOS 7

## External Resources

* [Installing on Ubuntu 18.04+](https://websiteforstudents.com/install-churchcrm-on-ubuntu-18-04-16-04-with-apache2/) - Community guide that should work on other Ubuntu versions and Debian-based distributions with some package names that might differ slightly.

**Note**: The external guide mentions PHP 7.2, but **ChurchCRM now requires PHP 8.1+**. Make sure to install the correct PHP version.

## System Requirements

All Linux installations require:
- **PHP 8.1+** with required extensions
- **MariaDB 5.5+** or MySQL 5.5+  
- **Apache 2.4+** with mod_rewrite enabled

For detailed requirements, see the [Installation](Installation) page.
