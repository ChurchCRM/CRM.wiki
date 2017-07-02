# ChurchCRM Development QuickStart

[![IMAGE ALT TEXT HERE](http://img.youtube.com/vi/vULjGvIb_uA/0.jpg)](https://www.youtube.com/watch?v=vULjGvIb_uA)

# Credits and Thanks

## The ChurchCRM team:

  *  [Contributors](https://github.com/ChurchCRM/CRM/graphs/contributors?from=2014-11-26&to=2017-04-29&type=c)
  
## Other Open Source code used in this project:

This application uses Open Source components. You can find the source code of their open source projects along with license information below. We acknowledge and are grateful to these developers for their contributions to open source.

* [View the list of PHP Open Source we use](https://github.com/ChurchCRM/CRM/blob/master/src/composer.json#L31)
* [View the list of NPM Open Source we use](https://github.com/ChurchCRM/CRM/blob/master/package.json#L20)

## Must-Read Developer Pages"
* [PHP Tips](http://www.martinstoeckli.ch/php/php.html)
* [ORM Cheatsheet](http://ormcheatsheet.com/propel/)


ChurchCRM is a fork of [ChurchInfo](http://www.churchdb.org/), which is a fork from [InfoCentral](https://sourceforge.net/projects/infocentral/).  Refer to the ChurchInfo and InfoCentral project sites for additional credits and history.

# Development Methods

## Vagrant 

Steps

### 1. Prerequisites

Install the following prerequisite applications:

1. [Oracle VirtualBox](https://www.virtualbox.org/)

2. [Vagrant](https://www.vagrantup.com/)
  2. a. [Vagrant *may* require VC++ 2010](http://blog.hazaveh.net/2016/04/vagrant-up-and-vagrant-add-blank-error/)

3. [GitHub Desktop](https://desktop.github.com/)


### 2. Clone the repository  

Use either the GitHub Desktop Application, or the command line to get the ChurchCRM code onto your development machine:

*  GitHub Desktop
   
*  Command Line:

     `git clone https://github.com/ChurchCRM/CRM.git`


### 3. Start Vagrant

Vagrant takes care of building a VM with the proper prerequisutes and other configuration as specified by the ChurchCRM Project maintainers.
Specifically, we use [Scotch box](https://github.com/scotch-io/scotch-box#get-started) to provide a a quick LAMP stack in the Vagrant environment.


`vagrant up`

### 4. Go!

Vagrant creates a mapped directory from the source code (locally on your computer) to the virtualized web server.  
This means that you can edit files directly on your machine, and the changes are live as soon as you reload the page.

Access the Project at [http://192.168.33.10](http://192.168.33.10/)

User: `Admin`
Password: `changeme`

### Database Access

See https://github.com/scotch-io/scotch-box#database-access for connection info

#### CRM DB info

DB: `churchcrm`
DB User: `churchcrm`
DB Password: `churchcrm`

#### Vagrant Database Access 
- You can use a MySQL development platform, or your favorite IDE to access the ChurchCRM databases.
- As part of the vagrant development environment, MySQL is configured to listen on all interfaces, and the churchcrm user is allowed to login from any host.

##### NetBeans 8.1 PHP Database Connector Setup
1. Navigate to the "Services" Node from the "Window" menu
2. Right Click "Databases, " and select "New Connection"
3. Choose the "MySQL" Connector.
4. Enter "192.168.33.10" as the Database Host.
5. Enter churchcrm for Database Name, Useranme, and Password.  Your connection string should be as follows:
> jdbc:mysql://192.168.33.10:3306/churchcrm?zeroDateTimeBehavior=convertToNull
6. Click "Test Connection"
7. You should now be able to browse the database schema and execute queries from the NetBeans IDE.

#### Vagrant Email
- All outbound email from ChurchCRM should be directed at the local instance of [MailCatcher](http://mailcatcher.me/).  
    - MailCatcher prevents messages from actually being delivered over the Internet, but still allows you (as a developer) to see all of the headers and content of the messages
- The SMTP service listens on 127.0.0.1, port 1025 (You must manually configure your development instance of ChurchCRM to send mail to this address.)
- The Vagrant bootstrap.sh script will automatically start MailCatcher on all IP addresses owned by the Vagrant VM.
- You can view (in real time) the messages sent by ChurchCRM by opening [http://192.168.33.10:1080](http://192.168.33.10:1080) on the machine hosting the Vagrant environment

#### Propel Model update
- Make changes to propel/schema.xml
- change dir to the project root or in vagrant /vagrant
- npm run orm-gen


## Directly on box
 * Node may be named incorrectly if installed from apt https://github.com/nodejs/node-v0.x-archive/issues/3911