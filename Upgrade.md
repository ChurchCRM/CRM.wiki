# Automatic Upgrade

1. Login to the system with a user that an `admin` 
2. Review the Open Tasks Notification On the top right corner of the menu.
3. If there is a new version of the software, the version will be listed.
4. Follow the steps to backup, download, and install the release.
5. Go back to the main page, click the upgrade database button.
6. Login to your upgraded system.  

# Manual Upgrades

1. Download the latest zip file from https://github.com/ChurchCRM/CRM/releases/latest
2. Move the zip file in the same level as the /churchcrm 
3. Unzip the files over the existing files 
4. Update file permissions to 755
5. Go back to the main page, click the upgrade database button.
6. Login to your upgraded system.  

# 3.0.0 and 3.0.1 Automatic Upgrade Fix

I'm afraid we broke the automatic upgrade while cleaning some code smell. The good news it is an easy fix.

1. Ensure you have access to the deployed ChurchCRM code.
2. Edit the following File - `ChurchCRM/Service/SystemService.php`
3. Update Line 382 from `$release = $this->getLatestRelese();` to `$release = $this->getLatestRelease();`	
4. Try the Auto upgrade listed above 
