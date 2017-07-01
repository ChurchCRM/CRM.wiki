# How to contribute
We love to hear ideas from other ChurchInfo and ChurchCRM users!  It's what makes this platform so great and versatile.  If you have an idea to contribute, please take a few moments to share it with us!

The project welcomes, and depends on, contributions from developers and users in the open source community. Contributions can be made in a number of ways. A few examples are:

- Code patches via pull requests
- Documentation improvements
- Bug reports and patch reviews

## First Steps
1. Read this whole page "top to bottom."
2. Introduce yourself in the developer chat at [https://gitter.im/ChurchCRM/CRM](https://gitter.im/ChurchCRM/CRM)
3. Take a look at the [Open Issues](https://github.com/ChurchCRM/CRM/issues) page.
  We've made it easy for beginners with the [Good First Bug](https://github.com/ChurchCRM/CRM/issues?q=is%3Aopen+is%3Aissue+label%3A%22Good+first+bug%22) Label.  
  These are issues that should be relatively easy to fix.
4. Have fun!

## Getting Started

* Make sure you have a [GitHub account](https://github.com/signup/free)
* Submit a ticket for your issue, assuming one does not already exist.
  * Clearly describe the issue including steps to reproduce when it is a bug.
  * Make sure you fill in the earliest version that you know has the issue.
* Fork the repository on GitHub into your personal account.
* Install [vagrant](http://docs.churchcrm.io/en/develop/Development/Vagrant/) so you can test your changes in a *safe* environment.

## Making Changes

* Create a topic branch from where you want to base your work.
  * Use the following logic to determine your branch's base:
    * For new features, use develop
    * For bug fixes to existing features, use master
  * To quickly create a topic branch based on master; `git checkout -b fixes-issue-#<your issue number>`. Please avoid working directly on the `master` branch, as this makes PRs difficult
* Make commits of logical units.  "Commit Early, Commit Often" is a great motto.
* Check for unnecessary whitespace with `git diff --check` before committing.
* Changes to ChurchCRM will trigger version number changes in accordance with [Semantic Versioning 2.0.0](http://semver.org/)

## Branching Strategy
* "Master" branch is evergreen - only peer reviewed, working code should be merged into master.  
* "Develop" is less strict.  If code is not perfect, but provides adequate functionality, it may be merged into develop.  All known bugs are should have new issues opened so that the issues are tracked.
*  Features should be developed in a separate branch named accordingly

## Testing

  All PRs require appropriate tests of each piece of code that is modified.  PRs lacking proper tests will not be merged.  Please see our [testing documentation](http://docs.churchcrm.io/en/develop/Development/Tests/)  
  
  *We are happy to help you write tests, but tests are required.* 

## Submitting Changes

* Push your changes to a topic branch in your fork of the repository.
* Submit a pull request to the repository in the ChurchCRM organization.
    * Please include a screenshot or screencast if your changes affect the UI/UX ([LICEcap](http://www.cockos.com/licecap/) is a free animated GIF screen cast application)
* The core team looks at Pull Requests on a regular basis.
* After feedback has been given we expect responses within two weeks. After two
  weeks we may close the pull request if it isn't showing any activity.
  
## Documentation

Please familiarize yourself with the [documentation](http://docs.churchcrm.io/en/latest/) for the part(s) of code that you're changing.

* If you're changing anything in the API, please update the API documentation.  
* If you are changing something that affects the user interface, please update the appropriate documentation and help files to ensure continued user friendliness of the application.




## Functional References

### Environment Variables (dto classes)

  Beginning in 2.4.0, we began converting global variables to static classes.  This gives us more flexibility and clarity when referring to these necessary variables.  

  If you find yourself tempted to add to the legacy ```Include/Functions.php``` file, please evaluate whether the function would be better placed in a static class.

  *  SystemURLs
     *  Document Root - The physical path of ChurchCRM on the server. i.e. /var/www/html/ChurchCRM
     *  Root Path - The path of ChurchCRM relative to the current domain.  i.e. http://www.domain.com**/churchCRM**

  *  SystemConfig
     * Read / Write access to all of the system configuration options found in System Settings | General Settings

### Object Model / SQL

  *  We use PropelORM to provide a PHP object model for database entities.  
    *  These classes are automatically generated at build time, and are located at src/ChurchCRM/model/*
  *  As of 2.4.0, there is still a lot of legacy code that relies on direct calls to SQL.  These should all be replaced by ORM calls.


### Legacy Code

  There is a lot of legacy code that obscures the line between logic and page rendering.  Wherever possible, program / business logic shoudl be separate from page rendering.

### JavaScript

* We have a window.CRM object
    *window.CRM.root represents the  $sRootPath path as defined in Include/Config.php