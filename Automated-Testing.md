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

*  SauceLabs

SauceLabs generously provides us with hosting of a Slenium Grid.  Think: a server farm running a bunch of web browsers, clicking on things automagically.

*  Selenium

Selenium is an open source project that allows QA developers to interact with browsers in a scripted, automated manner.

# Links

*  https://saucelabs.com/blog/adding-sauce-to-behat
*  https://github.com/jaffamonkey/behat-3-kickstart
*  https://docs.travis-ci.com/user/sauce-connect/
*  https://www.linkedin.com/pulse/github-travis-ci-saucelabs-connecting-dots-natarajan-cms-cste-
*  http://mink.behat.org/en/latest/guides/session.html
*  https://gist.github.com/mnapoli/5848556