# ⚠️ DEPRECATED: Legacy Release Process

> **This release process is outdated and no longer used.**
> 
> **For the current simplified release process, please see: [The Release Process](The-Release-Process)**

---

## Modern Release Process Summary

The current release process is much simpler:

1. **Verify Clean Build**: Check that the master branch has a clean build on GitHub Actions
2. **Download Artifact**: Download the build artifact from the latest successful master build
3. **Create GitHub Release**: Use the downloaded zip file to create a new release on GitHub
4. **Generate Release Notes**: Use GitHub's automatic release notes generation
5. **Close Milestone**: Update the project milestone

**👉 [View the complete modern process](The-Release-Process)**

---

# Legacy Release Rules (Deprecated)

1. ChurchCRM Major (0.x.x) and Minor (x.0.x) releases will only occur on Monday, Tuesday, or Wednesday nights.

  1. If the release is blocked by a P0 bug, then the release will be delayed until the next release window.

  2. Release Candidates will be made available one week before the targeted release date.

2. ChurchCRM patch builds (x.x.0) may be released at any time, upon validation that the patch:

  a. Fixes the issue for which it is intended

  b. Does not introduce any new issues (or features)

  c. Does not significantly alter the code base

# Bug Definitions

## P0

  * Cause database corruption.
  * Prevents backup or restore the databse
  * Expose sensitive data
  * Prevents User Login
  * App crashes


# Process for creating a ChurchCRM Release

## 1. Clean and update the local working copy

  1. Change to the ChurchCRM working directory, and stop any existing Docker containers

    ```
    npm run docker:dev:stop
    npm run docker:test:stop
    ```

  2. Checkout the branch to be released, and pull any updates

    ```
    git checkout master
    git pull
    ```

  3. Remove all extra files to ensure a clean build

    ```
    git reset --hard
    git clean -xdf
    ```

## 2. Review Locales

  1. Start the Docker development environment to build all prerequisites. When build is complete, log into the container and cd to the project directory

    ```
    npm run docker:dev:start
    npm run docker:dev:login-web
    cd /home/ChurchCRM
    ```
 
  2. Update the Languages files by running:

    ```
    npm run locale:term-extract
    ```
 
    This will create a new `locale/messages.po` file. If you have access rights, upload this file to POEditor.com

  3. Pull updated translation strings from POEditor.com

    First edit BuildConfig.json, and set ```POEditor.token``` to your personal POEditor API access token. Then, run:

    ```
    npm run locale:download
    ```

  4. Check in translation file

    1. Create a new branch from master
    2. Commit changes to messages.po
    3. Push the branch to GitHub
    4. Merge the branch to Master. Note the commit hash for the release tag.

## 3. Test the build!

  This testing should be done to ensure there are no last-minute "showstopper" bugs or a bad build

  1. Test using local Docker development environment (not demo.churchcrm.io which is for stable releases only)
 
  2. Test the zip file in the Docker test environment:
 
    1. After creating the release zip archive, extract it to a test directory

    2. Start the Docker test environment to verify the release

    3. Run the test suite to validate functionality

    ```
    npm run docker:test:start
    npm run test
    npm run docker:test:stop
    ```

    4. Test major functionality in the Docker test environment at http://localhost/

    5. After testing a clean install of the release, test an in-place upgrade of the release.

      1. Place a restore of a previous version of ChurchCRM database backup

      2. Run the Docker containers with the database pre-staged

      3. Access the test environment to verify the in-place upgrade routines work correctly


## 5. Create a GitHub release/tag

  https://github.com/ChurchCRM/CRM/releases

  * Ensure you select the correct branch, and that the current commit hash matches the commit you created in step 4.4
  * Enter version # subject
  * Select tag as commit
  * Point to the change log
  * Create release zip from the tagged release (not from demo.churchcrm.io)
  * Upload zip file
  * Save the release as pre-release

## 6. Update release notes and version number

  After the tag has been created, update the change log and version number

  ```
  npm run changelog-gen
  grunt updateVersions
  ```

  * Commit the changes to a new branch titled ```<new-version-number>-starting``` if your new version has a schema change.
  * Update git release so it points to the latest version in the change log

## 7. Update milestones

  https://github.com/ChurchCRM/CRM/milestones

  * Close version milestone
  * Create next version milestone

## 8. Merge master into develop

  * Create a new branch to merge master into develop
  * Create a PR to get approval for the merge - sometimes regressions can sneak in here, so be careful!
  * It's common for PO and JS files to see very many conflicts. In this case, it may be useful to re-run the download script. Ensure that the current develop version has terms tagged in POEdtor, or else the files will not be downloaded correctly



# Reference Links
*  Non-duplicate issues without an assigned milestoneL https://github.com/ChurchCRM/CRM/issues?q=is%3Aopen+is%3Aissue+no%3Amilestone+-label%3Aduplicate
