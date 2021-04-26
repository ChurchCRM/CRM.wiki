# Building Code Outside Docker
1. download [GitHub Desktop](https://desktop.github.com/)  
2. Checkout the project via [GitHub Clone](x-github-client://openRepo/https://github.com/ChurchCRM/CRM)
3. You will need [NPM](https://www.npmjs.com/get-npm)
4. Run `npm run deploy`

# Make Changes
* JS changes do not require a rebuild
* PHP changes do not require a rebuild 
* New PHP Class require a rebuild 
* always pull the lastest from `master`


# Test your changes via Docker
1. Download docker
2. run `npm run docker-test-build`
3. run `npm run docker-test-start`
4. run `npm run docker-ci`
