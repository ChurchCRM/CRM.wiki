
[![How to Install](http://img.youtube.com/vi/SMjZpo3aO5Q/0.jpg)](https://www.youtube.com/watch?v=SMjZpo3aO5Q)


* [System locale](System locale)

# Docker

* Download and install [docker] (http://www.docker.com) toolbox
* Docker Pull Command

  ```
  docker pull churchcrm/crm
  ```

*Also see our [Docker Hub](https://hub.docker.com/r/churchcrm/crm/)*


# WAMP
While we only officially support LAMP stack, some users have reported ChurchCRM working on WAMP/XAMPP. These are the steps of installing ChurchCRM on XAMPP.

1. Install XAMPP. You can download it from https://www.apachefriends.org/download.html
2. Download the latest release of churchcrm from https://github.com/ChurchCRM/CRM/releases
![login](https://cloud.githubusercontent.com/assets/6469288/26140577/10db570c-3af1-11e7-88f0-b104115dadae.PNG)

3. Extract the zip file in `...\xampp\htdocs`
![login](https://cloud.githubusercontent.com/assets/6469288/26141361/ecf5e664-3af4-11e7-9e1a-787e9feb9630.PNG)

4. For setting up churchcrm, open browser and type `http://localhost/churchcrm/` and press enter
5. Type database name, database username, and database password and click Setup. Rest of settings you may not need to change. You'll be redirected to `login` page.
![login](https://cloud.githubusercontent.com/assets/6469288/26141602/29e7efa8-3af6-11e7-912c-3c200276b0ae.PNG)


6. Type `admin` in `Email/Username` field and type `changeme` in `Password` field and click `Login`.
![login](https://cloud.githubusercontent.com/assets/6469288/26140466/711ce5c8-3af0-11e7-8f67-a684ba985f94.PNG)



