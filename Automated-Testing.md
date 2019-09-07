# Why Automated Testing?

Nobody likes when software is broken, but it's a really unpleasant feeling to know ___you___ broke the software for others.   As a first line of defense against broken software, ChurchCRM uses automated, browser based testing.  We've developed a set of scripts that emulates a real user by clicking and typing in strategic locations within the application to ensure that all of the features work as intended.

We've automated testing of some of the critical functionality.  This way, components are tested ___every time___ any code is changed.

# Details

There are many different automated testing strategies (unit testing, integration testing, etc).  As ChurchCRM matures, so will our testing strategies; however, we're currently only using browser automation testing.   This form of testing gives us the largest amount of code coverage for the smallest amount of testing code.

## Toolset

*  Behat

Behat is a PHP framework for driving the various browser automation test drivers

*  MinkExtension

MinkExtension provides additional capabilities to Behat

*  Gherkin

Gherkin is the language used to write the browser automation tests.  It is considered an External Domain Specific Language because it allows a QA developer to write a test for ChurchCRM without any PHP knowledge.  The tests read as "plain English"
  Syntax Examples: https://gist.github.com/mnapoli/5848556

*  SauceLabs

SauceLabs generously provides us with hosting of a Slenium Grid.  Think: a server farm running a bunch of web browsers, clicking on things automagically.

*  Selenium

Selenium is an open source project that allows QA developers to interact with browsers in a scripted, automated manner.

https://github.com/minkphp/MinkSelenium2Driver
http://docs.behat.org/en/v2.5/guides/7.config.html
https://michaelheap.com/behat-selenium2-webdriver-with-minkextension/
http://mink.behat.org/en/latest/drivers/selenium2.html

# Tests

## Page Tests
ChurchCRM uses [Behat](http://behat.org/en/latest/quick_start.html) for page load testing [Behavior Driven Development](https://en.wikipedia.org/wiki/Behavior-driven_development).

### Running Behat Page Tests

1.  While SSH'd into the vagrant development box, run the following commands:
```
cd /vagrant
npm test
```
2. You should see the result of all individual tests.


### Writing Behat Page Tests

Behat page tests use the [gherkin syntax](http://docs.behat.org/en/v2.5/guides/1.gherkin.html).  
Behat uses tests written with this syntax to execute requests and validate responses against the defined pages.


All tests should follow this outline:
```
Feature: Calendar
  In order to see calendar events
  As a User
  I am able to visit the calendar

  Scenario: Open the calendar
    Given I am authenticated as "admin" using "changeme"
    And  I am on "/calendar.php"
    Then I should see "Church Calendar"
```

### Useful reference tests

* Supplying input values, Navigating Pages: [FamilyAdd.Feature](https://github.com/ChurchCRM/CRM/blob/master/tests/behat/features/Families/FamilyAdd.feature)
* Defining new gherkin verbs: ```iAmAuthenticatedAs```: [FeatureContext.php](https://github.com/ChurchCRM/CRM/blob/master/tests/behat/features/bootstrap/FeatureContext.php#L27)


## Unit Tests
Unit testing is not yet fully implemented.
    
# View Test Results

## Accessing the TravisCI job

1.  On the bottom of the PR for which you want to view test results, click "Details" next to the appropriate test:

    [[images/Automated Testing/Results.png]]
 
    Access to the TravisCI tests for a specific commit is also possible by clicking the "Test Status Indicator" to the right of the commit:

    [[images/Automated Testing/AccessTravisJobFromCommit.png]]


## Viewing Job Details

1.  Click on "Details"
2.  Click one of the builds
    [[images/Automated Testing/Builds.png]]

3.  Review the logs.  The bottom of the log will contain Selenium test results:
    [[images/Automated Testing/SeleniumTests.png]]

## Restarting a job

1.  From the TravisCI job page, click the "Restart Job" button for either all jobs, or a specific job:

    [[images/Automated Testing/TravisCIRestartJob.png]]



# Links

*  https://saucelabs.com/blog/adding-sauce-to-behat
*  https://github.com/jaffamonkey/behat-3-kickstart
*  https://docs.travis-ci.com/user/sauce-connect/
*  https://www.linkedin.com/pulse/github-travis-ci-saucelabs-connecting-dots-natarajan-cms-cste-
*  http://mink.behat.org/en/latest/guides/session.html
*  https://gist.github.com/mnapoli/5848556
*  http://www.tentacode.net/10-tips-with-behat-and-mink
*  http://elnur.pro/use-the-domain-language-in-bdd-features/