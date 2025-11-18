# Installation

## Quick Start - Installation Guide

**👉 [Start Here: Official Installation Guide](https://churchcrm.io/install.html)**

Visit the main website installation guide for step-by-step instructions with the following options:
- **Softaculous** (One-click installation if available)
- **cPanel Manual** (File manager, FTP, MySQL setup)
- **Direct Download** (Any LAMP hosting)

The website guide includes system requirements, database setup, and file permissions guidance.

## Advanced Installation Options

For more specialized installation scenarios, see:
* [Self Hosted vs Shared Hosting](Self-Hosted-vs-Shared-Hosting)
* [Recommended Shared Hosting Providers](Shared-Hosting-Providers)
* [Installing ChurchCRM in cPanel shared hosting](Installing-ChurchCRM-in-cPanel-shared-hosting)
* [Self Hosting on Linux](Self-Hosting-on-Linux)
* [Installing On Azure](Installing-LAMP-and-ChurchCRM-on-Azure)
* [WAMP](WAMP)
* [XAMPP](Installing-xampp-for-ChurchCRM)

## Video

[![How to Install](http://img.youtube.com/vi/SMjZpo3aO5Q/0.jpg)](https://www.youtube.com/watch?v=SMjZpo3aO5Q)

## ChurchCRM Requirements

ChurchCRM requires a PHP-compatible Web server (such as Apache) and a MySQL/MariaDB database server. We highly recommend Linux, but the choice is yours.

**For detailed system requirements, see [ChurchCRM System Requirements](ChurchCRM-Application-Platform-Prerequisites)**

### Quick System Requirements Summary

The following is a quick reference. For complete details on each requirement, including PHP extensions, see [ChurchCRM System Requirements](ChurchCRM-Application-Platform-Prerequisites).

- **PHP:** See [ChurchCRM System Requirements](ChurchCRM-Application-Platform-Prerequisites#php-82-or-higher)
- **Web Server:** Apache with mod_rewrite (see [System Requirements](ChurchCRM-Application-Platform-Prerequisites#web-server))
- **Database:** See [ChurchCRM System Requirements](ChurchCRM-Application-Platform-Prerequisites#database-server)
- **Memory:** See [ChurchCRM System Requirements](ChurchCRM-Application-Platform-Prerequisites#memory-and-performance)

### PHP Requirements

**Required for ChurchCRM 5.x+**

See [ChurchCRM System Requirements](ChurchCRM-Application-Platform-Prerequisites#php-82-or-higher) for details on required PHP extensions and configuration.

## Database Server

See [ChurchCRM System Requirements](ChurchCRM-Application-Platform-Prerequisites#database-server) for MariaDB and MySQL requirements.

## Web Server

See [ChurchCRM System Requirements](ChurchCRM-Application-Platform-Prerequisites#web-server) for Apache and web server requirements.

We are tested on Apache 2.4+ with the following settings:

* `mod_rewrite` must be enabled

```apache_conf
<VirtualHost *:8080>
   DocumentRoot /home/ubuntu/workspace/src
   ServerName https://${C9_HOSTNAME}:443

   LogLevel info

   ErrorLog /home/ubuntu/workspace/error.log
   CustomLog ${APACHE_LOG_DIR}/access.log combined

   <Directory /home/ubuntu/workspace>
       Options Indexes FollowSymLinks
       AllowOverride All
       Require all granted
   </Directory>
</VirtualHost>

ServerName https://${C9_HOSTNAME}
```

Also see [System locale](System-locale).

## Docker

See [Docker](Docker)

## FAQ

See [FAQs](FAQs)
