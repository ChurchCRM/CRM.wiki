# Localization Testing

## Localization Providers

For PHP server-side code, ChurchCRM uses gettext: [GNU gettext Manual](http://www.gnu.org/software/gettext/manual/)

For JavaScript client-side code, ChurchCRM uses i18next: <https://www.i18next.com/>

## Generate Master Localization file

### Option 1: Run locally (Recommended)
- cd to your ChurchCRM project directory
- Run `npm run locale:term-extract`
- Review changes in `locale/messages.po`

### Option 2: Run in Docker container
- SSH into Docker container: `npm run docker:dev:login-web`
- cd `/home/ChurchCRM`
- Run `npm run locale:term-extract`
- Review changes in `/home/ChurchCRM/locale/messages.po`

### After generating the file:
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
