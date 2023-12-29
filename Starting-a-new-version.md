1. Create a new branch -> build\5.2.2

2. Rev to the new version 

```
system-dev:CRM dawoudio$ ./scripts/startNewRelease.js 5.2.2
Starting build: 5.2.2
package.json  current version:  5.2.1
package.json  updated to version:  5.2.2
src/composer.json  current version:  5.2.1
src/composer.json  updated to version:  5.2.2
Current DB version:  5.2.1
```

3. Update the demo db to the same version 

4. Copy the release notes from the last version to the [`CHANGELOG.md`](https://github.com/ChurchCRM/CRM/blob/master/CHANGELOG.md)

5. Update locale files
- start docker to ensure we have the DB running
- run `npm run locale-gen`
- upload `churchcrm/CRM/locale/messages.po` to poeditor with new tag 

![image](https://github.com/ChurchCRM/CRM/assets/554959/cf66ed27-d812-46a8-b882-a2bfd5b3c624)

- run `npm run locale-download`



