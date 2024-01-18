1. Verify that the `master` branch has a clean build - https://github.com/ChurchCRM/CRM/actions/workflows/build-test-package.yml?query=branch%3Amaster

2. Download the artifact from the latest successful clean build.

![image](https://github.com/ChurchCRM/CRM/assets/554959/a11cb718-3885-445b-b080-66eb6b3a28d9)

3. Unzip `ChurchCRM.x.y.z-files` and confirm the presence of a `.zip` file.

![image](https://github.com/ChurchCRM/CRM/assets/554959/fdb3954c-774d-4633-8bda-a945ea2f50d2)

4. Start a new release on GitHub by visiting https://github.com/ChurchCRM/CRM/releases/new

5. Ensure to select the same commit ID for the release as the one from the downloaded build above.

6. Automatically generate release notes using the provided `Generate release notes` functionality. 

![image](https://github.com/ChurchCRM/CRM/assets/554959/3bd961c6-16c6-46f4-9ae9-0ccdd01f4c16)

7. Upload the `.zip` file to the release.

8. Complete the release process on GitHub. 

9. Close the previous milestone by visiting https://github.com/ChurchCRM/CRM/milestones.

***

Looking for the old, deprecated release process? see https://github.com/ChurchCRM/CRM/wiki/Release-Procedure
