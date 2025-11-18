# Install Self Hosted Linux

> **⚠️ ARCHIVED**: This page contains outdated installation information. For current installation instructions, please use:
> - **[Development Guide](Development)** - Development setup for contributors
> - **[Rocky Linux Installation](Self‐Hosted-on-RockyLinux)** - Current Linux guide  
> - **[Installation Hub](Installation)** - All installation options

---

## Modern Installation Options

### Automated Script (Ubuntu/Debian)
```bash
wget https://raw.githubusercontent.com/ChurchCRM/CRM/master/install/install.sh
chmod +x install.sh
sudo ./install.sh your_db_name your_db_user your_db_password
```

### Manual Installation
For manual installation on modern Linux systems, follow the [Rocky Linux guide](Self‐Hosted-on-RockyLinux) which provides detailed, tested instructions for current ChurchCRM versions.

### Requirements
For complete system requirements, see [ChurchCRM System Requirements](ChurchCRM-Application-Platform-Prerequisites).

**Quick Reference:**
- **PHP:** See System Requirements
- **Database:** See System Requirements
- **Web Server:** Apache with mod_rewrite

---

## Historical Content (Outdated)

__Update__ April 3, 2018: A newer installation page is available at [Installing on CentOS 7](Installing-on-CentOS-7).

This page needs a lot of love, and is currently a pastebin of possibly-working server config snippets.

# Manual Installation

Currently, as ChurchCRM is still in development, an install script is not yet available. ChurchCRM can run on a LAMP server (Linux, Apache, Mysql, PHP) or a Shared Hosting account through a manual installation.


## How Do I Install ChurchCRM?

1. [Download the latest release] (https://github.com/ChurchCRM/CRM/releases/latest)

2. The downloaded zip file contains a directory called "churchcrm".
Extract the files and place the contents into a directory in the document root of your Web server or via FTP to a shared hosting account

3. Create a Church CRM blank db and user that have full permissions on the db.

 - For shared hosting accounts you must create a database within your hosting control panel

 - For LAMP servers, log onto your database server under the root account (or other account
allowed to create databases), and create a database for ChurchCRM.

   * For example: ```mysqladmin -u [user] -p create [database-name]```

4. You should be able to access ChurchCRM at "http://[servername]/churchcrm". The setup page will help you configure the app for first-time use.

The database script will have set up an initial user called "**Admin**" with a password of "**changeme**" (passwords are case insensitive). You will be prompted to change this password upon login. Once you have created other user accounts, you may delete or rename this default account. Just make sure that you always have a user with administrative priviledges.


## CentOS 7 config
```


#System Update

```
sudo yum update -y
sudo yum install unzip -Y
```

#http Install

`sudo yum install httpd -y`

`vi /etc/httpd/conf.d/churchcrm.conf`

```
NameVirtualHost *:80
     
<VirtualHost *:80>
    ServerAdmin webmaster@example.com
    ServerName crm.churchcrm.io
    #ServerAlias www.example.com
    DocumentRoot /var/www/html/churchcrm/public_html/
    ErrorLog /var/www/html/churchcrm/logs/error.log
    CustomLog /var/www/html/churchcrm/logs/access.log combined
</VirtualHost>
```

`sudo mkdir -p /var/www/html/churchcrm/{public_html,logs}`

`chkconfig --level 234 httpd on`

#Php Install

```
rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
rpm -Uvh https://dl.fedoraproject.org/pub/remi/enterprise/remi-release-7.rpm
```

Install PHP 8.2 or higher with all [required PHP extensions](ChurchCRM-Application-Platform-Prerequisites#required-php-extensions):

```bash
# Enable remi PHP repository and install PHP 8.2+
sudo yum install php php-cli php-mysql php-gd php-zip php-soap php-sodium php-intl php-mbstring php-bcmath php-curl php-xml -y
```

`vi /etc/php.ini`

```
error_reporting = E_COMPILE_ERROR|E_RECOVERABLE_ERROR|E_ERROR|E_CORE_ERROR
error_log = /var/log/php/error.log
max_input_time = 30
```
```
sudo mkdir /var/log/php
sudo chown apache /var/log/php
````

`vi /etc/httpd/conf/httpd.conf`

find <Directory "/var/www/html">

update AllowOverride to All

`service httpd restart`

#MySQL
```
wget http://repo.mysql.com/mysql-community-release-el7-5.noarch.rpm
sudo rpm -ivh mysql-community-release-el7-5.noarch.rpm
sudo yum update -y
sudo yum install mysql-server -y
chkconfig --level 234 mysqld on
service mysqld start
sudo mysql_secure_installation
```

Create the DB and the user...

#Install CRM

```
cd /var/www/
rm -rf html
wget https://github.com/ChurchCRM/CRM/releases/download/2.4.4/ChurchCRM-2.4.4.zip
unzip ChurchCRM-2.4.4.zip
```



## Apache 2 Config
```
Configuring apache for ChurchCRM install

1. For debian related servers, edit

/etc/apache2/sites-available/000-default.conf and add this after <VirtualHost *:80>

<Directory "/var/www/html">
Options Indexes FollowSymLinks MultiViews
AllowOverride All
Order allow,deny
allow from all
</Directory>

2. For Windows running xampp, edit

<xampp directory>/apache/conf/httpd.conf and add

<Directory "<xamp directory>/htdocs">
Options Indexes FollowSymLinks MultiViews
AllowOverride All
Order allow,deny
allow from all
</Directory>

3. For opensuse linux, edit

/etc/apache2/httpd.conf and add

<Directory "/srv/www/htdocs">
Options Indexes FollowSymLinks MultiViews
AllowOverride All
Order allow,deny
allow from all
</Directory>

```