# Starting a new version

1. Create a new branch -> build\5.7.0
2. Rev to the new version

   ```sh
   ./scripts/startNewRelease.js 5.7.0
   Starting build: 5.7.0
   package.json  current version: 5.6.0
   package.json  updated to version: 5.7.0
   src/composer.json  current version: 5.6.0
   src/composer.json  updated to version: 5.7.0
   Current DB version: 5.6.0
   ```

3. Update the demo db to the same version
4. Copy the release notes from the last version to the [`CHANGELOG.md`](https://github.com/ChurchCRM/CRM/blob/master/CHANGELOG.md)
5. Update locale files

- Start docker to ensure we have the DB running
- Run `npm run locale-gen`
- Upload `churchcrm/CRM/locale/messages.po` to [POEditor](https://poeditor.com/)
- Run `npm run locale-download`
