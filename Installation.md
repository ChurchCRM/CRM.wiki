# Installation

## How to Install

* [Self Hosted vs Shared Hosting](Self-Hosted-vs-Shared-Hosting)
* [Recommended Shared Hosting Providers](Shared-Hosting-Providers)
* [Installing ChurchCRM in cPanel shared hosting](Installing-ChurchCRM-in-cPanel-shared-hosting)
* [Softaculous](http://www.softaculous.com/softaculous/apps/erp/ChurchCRM)
* [Self Hosting on Linux](Self-Hosting-on-Linux)
* [Installing On Azure](Installing-LAMP-and-ChurchCRM-on-Azure)
* [WAMP](WAMP)
* [XAMPP](Installing-xampp-for-ChurchCRM)

## Video

[![How to Install](http://img.youtube.com/vi/SMjZpo3aO5Q/0.jpg)](https://www.youtube.com/watch?v=SMjZpo3aO5Q)

## ChurchCRM Requirements

ChurchCRM requires a PHP-compatible Web server (such as Apache) and a MySQL/MariaDB database server. We highly recommend Linux, but the choice is yours.

**Current System Requirements:**

## PHP

 * **PHP Version 8.1 or greater** (*required for ChurchCRM 5.x+*)
 * Certain PHP modules (sometimes referred to as extensions) must be enabled:
   * php-bcmath
   * php-curl
   * php-gd
   * php-gettext
   * php-intl
   * php-json
   * php-mbstring
   * php-mysql
   * php-opcache
   * php-soap
   * php-sodium
   * php-xml
   * php-zip
 * register_globals turned OFF
 * Phar extension must be enabled

## Database Server

**MariaDB 5.5+ or MySQL 5.5+** (MariaDB recommended)

## Web Server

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
