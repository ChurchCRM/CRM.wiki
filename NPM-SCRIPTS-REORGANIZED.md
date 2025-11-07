# NPM Scripts Reference

All npm scripts are organized alphabetically in `package.json` for easy discovery and maintenance.

## Build Scripts

| Script | Command | Purpose |
|--------|---------|---------|
| `build` | `npm run build` | Main build - compiles PHP and frontend |
| `build:frontend` | `npm run build:frontend` | Build all frontend assets |
| `build:js` | `npm run build:js` | Build all JavaScript (legacy and modern) |
| `build:js:legacy` | `npm run build:js:legacy` | Build legacy JavaScript with Grunt |
| `build:js:react` | `npm run build:js:react` | Build modern JavaScript with Webpack |
| `build:php` | `npm run build:php` | Install PHP dependencies with Composer |

## Development Scripts

| Script | Command | Purpose |
|--------|---------|---------|
| `clean` | `npm run clean` | Remove node_modules and build artifacts |
| `composer:install` | `npm run composer:install` | Install Composer dependencies (no dev) |
| `composer:update` | `npm run composer:update` | Update Composer dependencies |
| `format:web` | `npm run format:web` | Format code with Prettier |
| `sass:build` | `npm run sass:build` | Compile SCSS to CSS |
| `sass:watch` | `npm run sass:watch` | Watch SCSS files for changes |

## Docker Scripts

### Development Environment
| Script | Command | Purpose |
|--------|---------|---------|
| `docker:dev:start` | `npm run docker:dev:start` | Start development Docker stack |
| `docker:dev:stop` | `npm run docker:dev:stop` | Stop development Docker stack |
| `docker:dev:logs` | `npm run docker:dev:logs` | View development logs |
| `docker:dev:login:web` | `npm run docker:dev:login:web` | Login to web container |
| `docker:dev:login:db` | `npm run docker:dev:login:db` | Login to database container |

### Test Environment
| Script | Command | Purpose |
|--------|---------|---------|
| `docker:test:start` | `npm run docker:test:start` | Start test Docker stack |
| `docker:test:stop` | `npm run docker:test:stop` | Stop test Docker stack |
| `docker:test:down` | `npm run docker:test:down` | Tear down test environment |
| `docker:test:restart` | `npm run docker:test:restart` | Restart test environment |
| `docker:test:logs` | `npm run docker:test:logs` | View test logs |
| `docker:test:login:web` | `npm run docker:test:login:web` | Login to test web container |
| `docker:test:login:db` | `npm run docker:test:login:db` | Login to test database container |

### CI Environment
| Script | Command | Purpose |
|--------|---------|---------|
| `docker:ci:start` | `npm run docker:ci:start` | Start CI Docker stack (GitHub Actions) |
| `docker:ci:down` | `npm run docker:ci:down` | Tear down CI environment |

## Localization Scripts

| Script | Command | Purpose |
|--------|---------|---------|
| `locale:audit` | `npm run locale:audit` | Audit translation completeness |
| `locale:build` | `npm run locale:build` | Extract translatable strings |
| `locale:clean` | `npm run locale:clean` | Remove translation files |
| `locale:download` | `npm run locale:download` | Download translations from POEditor |

## Testing & Deployment Scripts

| Script | Command | Purpose |
|--------|---------|---------|
| `test` | `npm run test` | Run end-to-end tests with Cypress |
| `test:ui` | `npm run test:ui` | Open Cypress UI for interactive testing |
| `audit` | `npm run audit` | Fix production dependencies vulnerabilities |
| `deploy` | `npm run deploy` | Build and generate code signatures |
| `deploy:clean` | `npm run deploy:clean` | Clean install and deploy |
| `deploy:signatures` | `npm run deploy:signatures` | Generate file signatures with Grunt |
| `package` | `npm run package` | Create distribution package |

## Lifecycle Scripts

| Script | Command | Purpose |
|--------|---------|---------|
| `postinstall` | (automatic) | Runs after `npm install` to generate locale files |

## Common Workflows

### First Time Setup
```bash
npm clean
npm run build
```

### Development
```bash
npm run docker:dev:start
npm run sass:watch
npm run build:js:legacy --watch
```

### Testing
```bash
npm run docker:test:start
npm run test
```

### Deployment
```bash
npm run deploy
npm run package
```

### Code Quality
```bash
npm run format:web
npm run audit
```

## Tips

- All scripts are alphabetically ordered for easy discovery
- Use `npm run` to see all available scripts
- Docker scripts automatically copy Config.php
- Locale scripts integrate with POEditor
- Use `npm run test:ui` for interactive test development
