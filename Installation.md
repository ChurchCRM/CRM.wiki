# Installation 

[![How to Install](http://img.youtube.com/vi/SMjZpo3aO5Q/0.jpg)](https://www.youtube.com/watch?v=SMjZpo3aO5Q)

# ChurchCRM Requirements?

ChurchCRM requires a PHP-compatible Web server (such as Apache) 
and can run a MySQL database server.  We highly recommend Linux, but the choice is yours. 
As for PHP and MySQL, we do
have the following requirements:
  
## PHP 
 * PHP Version 7.0 or greater
 * Certain PHP modules (sometimes referred to as extensions) must be enabled:
   * php-curl
   * php-cli 
   * php-dev 
   * php-gd 
   * php-intl 
   * php-mcrypt 
   * php-json 
   * php-mysql 
   * php-opcache 
   * php-bcmath 
   * php-mbstring 
   * php-soap 
   * php-xml 
   * php-zip
     
 * gettext enabled
 * register_globals turned OFF (see below)
 * Phar extension must be enabled.

## MySQL Server
  Version 5.5 or greater

## WebServer
  We are tested on apache2 with the following settings.
    
```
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
# vim: syntax=apache ts=4 sw=4 sts=4 sr noet

```

## Also see  

* [System locale](System-locale)
* [WAMP](WAMP)

## Docker

* Download and install [docker] (http://www.docker.com) toolbox
* Docker Pull Command

  ```
  docker pull churchcrm/crm
  ```

*Also see our [Docker Hub](https://hub.docker.com/r/churchcrm/crm/)*

# FAQ

## What if my host doesn't have register_globals turned OFF?

There is a simple workaround if your server does not have register_globals
turned off. Create a file called ".htaccess" with a simple text editor and 
insert the following line into that new file:
	php_flag register_globals off
Save this file and upload this file into the main ChurchCRM directory.


## How can I enable the Phar extension?

Some web hosts allow you to selectively enable PHP extensions by the use of a [phprc](http://php.net/manual/en/configuration.php) file.
If your web host does not enable Phar by default and allows the use of phprc files,
you can add the following to your phprc file:
```
extension=phar.so
```


## Where do I get a Web server?

The free Apache web server will work on Windows, Linux or about any
flavor of Unix.  A few extra steps may be involved to configure Apache's
PHP module.  Most distributions of Linux are ready for ChurchCRM nearly
"out of the box" or at worst with the easy installation of a couple
relevant Apache and PHP packages.

Where do I get a MySQL database and Apache web server?

MySQL is available from www.mysql.com
Apache is available from www.apache.org
PHP is available from www.php.net

# Debug 

Explore various methods for debugging the ChurchCRM application, including turning on error reporting and enabling app logs.

## Internal Server Error 

As seen in [the following bug report](https://github.com/ChurchCRM/CRM/issues/1059) the fix is to run the following command

`chmod 755 churchcrm/ -R`

## Error reporting in PHP

Update the copy of [Include\Config.php](https://github.com/ChurchCRM/CRM/blob/master/src/Include/Config.php.example) file change line 56 

`error_reporting(E_ERROR);` to `error_reporting(E_ALL);`

also see a listing of all [PHP error reporting]( http://php.net/manual/en/errorfunc.constants.php) that can be use

## Enable Debug Logs

Enable the logs in the System Settings, the default value is INFO but you may want to change that. The logs are created in the `/logs` dir. Please note that logs are not cleaned by the system and it is up the admin to clean files. 






