While we only officially support LAMP stack, some users have reported ChurchCRM working on WAMP/XAMPP. These are the steps of installing ChurchCRM on XAMPP.

1. Install XAMPP. You can download it from https://www.apachefriends.org/download.html 
---[**{Click here for xampp Install Steps**}](https://github.com/ChurchCRM/CRM/wiki/Installing-xampp-for-ChurchCRM)
2. Download the latest release of ChurchCRM from https://github.com/ChurchCRM/CRM/releases
![login](https://cloud.githubusercontent.com/assets/6469288/26140577/10db570c-3af1-11e7-88f0-b104115dadae.PNG)

3. Extract the zip file in `...\xampp\htdocs`
![login](https://cloud.githubusercontent.com/assets/6469288/26141361/ecf5e664-3af4-11e7-9e1a-787e9feb9630.PNG)

4. Create database for ChurchCRM in phpmyadmin:- open browser and type `http://localhost/phpmyadmin/` then press enter
5. Login with your database credentials created when setting up xampp typically user="root" password="" (no password) 
---{Click here- [{xampp Install Steps}](https://github.com/ChurchCRM/CRM/wiki/Installing-xampp-for-ChurchCRM) for help on changing MySql password}
6. On the left column in phpmyadmin click on "new"
7. Enter desired database name click "enter" (accept all other defaults)
8. To set up ChurchCRM, open a new browser window/tab and type `http://localhost/churchcrm/` and press enter
9. Fill in the database name, database username, and database password and click Setup.
10. You may not need to change remaining settings.  You'll be redirected to `login` page.

![login](https://cloud.githubusercontent.com/assets/6469288/26141602/29e7efa8-3af6-11e7-912c-3c200276b0ae.PNG)

11. Type `admin` in `Email/Username` field and type `changeme` in `Password` field and click `Login`.
![login](https://cloud.githubusercontent.com/assets/6469288/26140466/711ce5c8-3af0-11e7-8f67-a684ba985f94.PNG)