# 1. Create an account
If you don't have an account please create one via [https://c9.io/signup](https://c9.io/signup). A CC might be required but we will be using the free version so no charges will be put on your CC.

# 2. Link your Github account to Cloud9

Since our repo is storied in github, this is the best way to login to your Cloud9 account.

# 3. Create a workspace

- Workspace name: `churchcrm`
- Hosted WorkSpace:
 - Private  (you get 1 free private workspace)
 - git URL: git@github.com:ChurchCRM/CRM.git
 - template: PHP

# 4. Setup Apache 

using the bash tab on the bottom type the following commands

- backup old Apache config:  `sudo mv /etc/apache2/sites-enabled/001-cloud9.conf  /etc/apache2/sites-enabled/001-cloud9.conf.old`
- copy new config file that update the root to `src` and changes the php log file location
 `sudo cp ./cloud9/001-cloud9.conf /etc/apache2/sites-enabled/001-cloud9.conf`

# 5. Upgrade PHP

- upgrade PHP packages
  - `chmod +x ./cloud9/upgradePhp7.sh` 
  - `./cloud9/upgradePhp7.sh`
  - verify php version to be 7+ `php --version`
  - upload_max_file needs to be increased in /etc/php/7.0/apache2/php.ini if you are testing large image uploads.
# 6. Download and gen project files.

- copy your own config files `cp BuildConfig.json.example BuildConfig.json`
- update the json file with your own API keys from github and POEditor.com
- NPM install `npm install`
- update composer `npm run composer-update`
- gen ORM classes `npm run orm-gen`

# 7. Setup DB / tools

Cloud9 by default shuts down mysql unless un start the project
- click the `run project` button
- run bootstrap script
  - `chmod +x ./cloud9/bootstrap.sh`
  - `./cloud9/bootstrap.sh`

# 8. Setup app
- visit the url in the apache run tab
- ChurchCRM File Integrity Check will be marked as failed. This seems to be expected as we are building new files.
- keep urls as the defaults 
- db connections are 
  - localhost for server 
  - churchcrm for user/password/db

# 9b Setup email SMTP Server 

- `gem install mailcatcher`
- `mailcatcher --http-ip $IP --http-port 8081`

In the setting update the following values in the Settings:
- sSMTPHost: "127.0.0.1:1025"
- bSMTPAuth: "False"
 
# 9b use mailtrap.io 

- signup for an account on `mailtrap.io`

In the setting update the following values in the Settings:
- sSMTPHost: "XXXX"
- bSMTPAuth: "XXX"
