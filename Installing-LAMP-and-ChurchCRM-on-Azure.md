big thanks to [@merkorios](https://github.com/merkorios) for this doc

1. On Azure
  1. Click Virtual Machines
  2. Click Create Virtual Machines
  3. Select Ubuntu Server
  4. Select Ubuntu Server 17.04 or latest version and click Create
    - Name: LAMPServer
    - VM disk type: SSD
    - User name: lamp
    - Authentication type: Password
    - Password: \*\*\*\*
    - Resource group: Create new: LAMPServer
    - Location: (whatever is best for you)
    - Click OK
    - Select a size that suits you
    - Click OK
    - Availability set: None
    - Use managed disks: Yes
    - Virtual network: leave as default
    - Subnet: leave as default
    - Public IP address: Static
    - Network security group (firewall): leave as default
    - Enable auto-shutdown: Off
    - Boot diagnostics: Enabled
    - Guest OS diagnostics: Disabled
    - Diagnostics storage account: leave as default
    - Click Create
  5. Click Virtual Machines
  6. Click LAMPServer
    - Take note of the Public IP address

1. Download and install an SSH client (I am using PuTTY)
  1. Enter the Public IP address under &quot;Host Name (or IP address)&quot;
  2. Click Open
  3. Click Yes on the prompt (First time only) and a terminal window will open

1. Login
  1. username: lamp
  2. Password: \*\*\*\*



1. Updates
  1. sudo bash
  2. apt-get update
  3. apt-get -y upgrade
  4. apt-get -y dist-upgrade
  5. apt-get -y autoremove

1. Configuring LAMP
  1. apt-get -y install apache2
  2. apt-get -y install mysql-server
  3. MySQLPassword
  4. MySQLRepeat password
  5. apt-get -y install php
  6. apt-get -y install php-curl php-cli php-dev php-gd php-intl php-mcrypt php-json php-mysql php-opcache php-bcmath php-mbstring php-soap php-xml php-zip gettext unzip

1. Allow custom URLs
  1. a2enmod rewrite

1. Create a database
  1. mysql -u root -p
  2. MySQLPassword
  3. CREATE DATABASE churchcrm;
  4. CREATE USER &#39;churchcrm&#39;@&#39;localhost&#39; IDENTIFIED BY &#39;Put\_your\_database\_password\_here&#39;;
  5. GRANT ALL ON churchcrm.\* TO churchcrm@&#39;localhost&#39;;
  6. Exit

1. Edit 000-default.conf file
  1. Hostname
    - Take note of your hostname
  2. nano /etc/apache2/sites-available/000-default.conf
    - Find &quot;#ServerName [www.example.com](http://www.example.com)&quot;
    - Remove the # and change www.example.com to the hostname
    - Find &quot;DocumentRoot /var/www/html&quot; and put a forward slash on the end so it looks like this: DocumentRoot /var/www/html/
  3. CTRL+x ; Y ; Enter



1. Edit hosts file
  1. ifconfig
    - Take note of your local IP address
  2. nano /etc/hosts
    - Under 127.0.0.1 localhost put in your local IP address and hostname so it looks like this (yours might be different):

127.0.0.1 localhost

10.0.0.4 LAMPServer

1.
  1. CTRL+x ; Y ; Enter

1. Edit apache2.conf file
  1. nano /etc/apache2/apache2.conf
    - Find:

&lt;Directory /var/www/&gt;

        Options Indexes FollowSymLinks

        AllowOverride None

        Require all granted

&lt;/Directory&gt;

1.
  1.
    - Change AllowOverride to All
  2. CTRL+x ; Y ; Enter

1. Edit php.ini file
  1. nano /etc/php/7.0/apache2/php.ini
    - Under &quot;[PHP];&quot;
    - Add: register\_globals=0;
    - Find &quot;memory\_limit = 128M&quot; and change it to 32M
    - Find &quot;upload\_max\_filesize = 2M&quot; and change it to 24M
    - Find &quot;post\_max\_size = 8M&quot; and change it to 32M
  2. CTRL+x ; Y ; Enter

1. Remove index.html
  1. rm /var/www/html/index.html

1. Configure ChurchCRM (USE THIS VERSION!!!)
  1. wget [https://github.com/ChurchCRM/CRM/releases/download/2.9.4/ChurchCRM-2.9.4.zip](https://github.com/ChurchCRM/CRM/releases/download/2.9.4/ChurchCRM-2.9.4.zip)
  2. unzip ChurchCRM-2.9.4.zip
  3. rsync -av churchcrm/ /var/www/html/
  4. chown -R www-data:www-data /var/www/html
  5. chmod -R 755 /var/www/html

1. RESTART the virtual machine
2. On Azure
  1. Click Virtual Machines
  2. Click LAMPServer
  3. Click Networking
  4. Click Add inbound port rule
    - In the Service drop down select HTTP
    - Change the Name to HTTP\_in and click OK
  5. Click Add outbound port rule
    - In the Service drop down select HTTP
    - Change the Name to HTTP\_out and click OK
  6. Click Add outbound port rule
    - In the Service drop down select SMTP
    - Change the Name to SMTP25\_out and click OK
  7. Click Add outbound port rule
    - In the Service drop down select Custom
    - Change the Port ranges to 587
    - Change the Name to SMTP587\_out and click OK

1. In your browser
  1. Enter your public IP address in the URL bar
    - You should be greeted with ChurchCRM&#39;s setup page
  2. Click Next
  3. Click Next
  4. Click Next
  5. Database Server Name: localhost
  6. Database Name: churchcrm
  7. user: churchcrm
  8. password: \*\*\*\*
    - Your MySQL password
  9. Click Finish

1. On the login page
  1. Username: Admin
  2. Password: changeme
  3. Click Login
  4. Old Password: changeme
  5. New Password: \*\*\*\*

1. Update to the latest version
  1. Click the gear icon in top right corner and click new release
  2. follow the prompts