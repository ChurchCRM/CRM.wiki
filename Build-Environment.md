# Build Environment

> **Note**: This page contains outdated information about Vagrant-based development. For current development setup, please see the [Development Guide](Development) and [Docker Environment](Docker) pages.

## Modern Development Setup

ChurchCRM now uses a Docker-based development environment. For the latest setup instructions:

1. **[Development Guide](Development)** - Complete development setup
2. **[Docker Environment](Docker)** - Container-based development
3. **[Contributing Guide](Contributing)** - How to contribute to the project

## Build Process

The current build process uses npm scripts:

```bash
# Install dependencies and build assets
npm ci
npm run deploy

# Individual build commands
npm run composer-install  # PHP dependencies
npm run orm-gen           # Generate ORM models
```

## Asset Pipeline

### CSS/SASS
- Source files in `src/skin/churchcrm.scss`
- Compiled to `src/skin/churchcrm.min.css`
- Uses SASS for preprocessing

### JavaScript
- Legacy JS in `src/skin/js/`
- React components in `react/` (compiled with Webpack)
- Third-party libraries copied from node_modules via Grunt

### Localization
- Translation files managed through POEditor
- Build commands: `npm run locale:download`, `npm run locale:term-extract`

For detailed build information, see the [Development Guide](Development).
