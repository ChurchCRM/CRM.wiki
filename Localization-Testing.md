# Localization Testing

## Localization Providers

For PHP server-side code, ChurchCRM uses gettext: [GNU gettext Manual](http://www.gnu.org/software/gettext/manual/)

For JavaScript client-side code, ChurchCRM uses i18next: <https://www.i18next.com/>

## Generate Master Localization file

- ssh into vagrant box
- cd `/vagrant`
- Run `npm run locale-gen`
- Review changes in `/vagrant/src/locale/messages.po`
- Commit `messages.po`
- Create a Pull Request for changes
- Upload to [POEditor.com](https://poeditor.com/)
- Tag the terms with the release version

## Update Localization

- Go to [POEditor.com](https://poeditor.com/)
- Update locale values for terms
- Download `*.po` and `*.mo` files to your locale server for testing

## Download Localization

- Go to [POEditor.com](https://poeditor.com/) and generate an API Key
- Add the API Key to `BuildConfig.json`
- In CLI of your dev (local/remote) system run `npm run locale-download`
- Review Changes
- Send a message to the team to download and create a locale-only-build or wait for the next release
