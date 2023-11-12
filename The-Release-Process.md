
Old Process https://github.com/ChurchCRM/CRM/wiki/Release-Procedure

***


1. Ensure the `Master` branch has a [clean build](https://github.com/ChurchCRM/CRM/actions/workflows/build-test-package.yml?query=branch%3Amaster)
2. Download the Artifact from the last clean build 

![image](https://github.com/ChurchCRM/CRM/assets/554959/a11cb718-3885-445b-b080-66eb6b3a28d9)

3. Unzip ChurchCRM.x.y.z-files and ensure you have a .zip file

![image](https://github.com/ChurchCRM/CRM/assets/554959/fdb3954c-774d-4633-8bda-a945ea2f50d2)

4. Start a release https://github.com/ChurchCRM/CRM/releases/new

5. Ensure to select the same commit id for the release as the build downloaded above 

6. Gen the release notes via the auto gen 

![image](https://github.com/ChurchCRM/CRM/assets/554959/3bd961c6-16c6-46f4-9ae9-0ccdd01f4c16)

7. Upload the .zip file 

8. Release 

9. close the old milestone https://github.com/ChurchCRM/CRM/milestones