# How to contribute

## Two Ways to Contribute Code

Before diving into the workflow, pick the right path for what you want to build:

### Contribute to the core application
Fix bugs, add features, and improve ChurchCRM for every church that uses it. Changes go through a pull request review and become part of the official release.

**Best for:** Bug fixes, improvements to existing features, performance work, test coverage, UI enhancements.

**Start here:** [Development Setup](Development) → find a [`good first issue`](https://github.com/ChurchCRM/CRM/labels/good%20first%20issue) → open a PR.

### Build a community plugin
Add a feature ChurchCRM doesn't include out of the box — a third-party API integration, a custom workflow, a specialized report — without modifying core files. Plugins survive upgrades and can be published in the community registry for other churches.

**Best for:** Service integrations (MailChimp, SMS, OpenLP, etc.), church-specific workflows, optional features that not every installation needs.

**Start here:** [Creating Community Plugins](Creating-Community-Plugins) → use the [AI Agent Workflow](AI-Agent-Workflow) to scaffold fast.

> **Upgrade-safe rule:** Any direct modification to ChurchCRM source files (`src/`, `public/`, etc.) is overwritten when you upgrade. If you want your change to survive releases, it must live in a plugin.

---

We love to hear ideas from other ChurchInfo and ChurchCRM users! It's what makes this platform so great and versatile. If you have an idea to contribute, please take a few moments to share it with us!

The project welcomes, and depends on, contributions from developers and users in the open source community. Contributions can be made in a number of ways:

- 💻 Code patches via pull requests
- 📚 Documentation improvements
- 🐛 Bug reports and patch reviews
- 🌍 [Translations](Localization-For-Translators)

---

## 🚀 Quick Start for New Contributors

| Step | Action | Link |
|------|--------|------|
| 1 | Set up development environment | [Development Guide](Development) |
| 2 | Find an issue to work on | [`good first issue`](https://github.com/ChurchCRM/CRM/labels/good%20first%20issue) |
| 3 | Understand the code standards | [Coding Standards](#coding-standards) |
| 4 | Submit your PR | [PR Guidelines](#3-submitting-changes) |

---

## 🐛 Reporting Bugs

**For comprehensive guidance on bug reporting and collecting diagnostics, see:**
**[Bug Reporting & Diagnostics Guide](Bug-Reporting-and-Diagnostics)**

Quick summary:
1. **Use in-app reporting** if possible (Go to **Support** → **Report an Issue**)
2. **Collect logs** from **Admin** → **System Logs** (easier than file access)
3. **Include environment info** (version, PHP, browser, hosting type)
4. **Follow the bug report template** when creating GitHub issues

## First Steps

1. Read this whole page "top to bottom."
2. Make sure you have a [GitHub account](https://github.com/signup/free)
3. Introduce yourself in the developer chat at [https://discord.gg/tuWyFzj3Nj](https://discord.gg/tuWyFzj3Nj)
4. Take a look at the [Open Issues](https://github.com/ChurchCRM/CRM/issues) page.
   * We've made it easy for beginners with the [`good first issue`](https://github.com/ChurchCRM/CRM/labels/good%20first%20issue) Label - these are issues that should be relatively easy to fix.
5. Have fun!

## Documentation

Please familiarize yourself with the wiki for the part(s) of code that you're changing.

If you are changing something that affects the user interface, please update the appropriate documentation and help files to ensure continued user friendliness of the application.

## Development Workflow - Getting Things Done

When contributing to ChurchCRM, please follow these steps in order:

1. Document the Issue
2. Make Changes
3. Submit Changes for review
4. Wait for approval / comments / merge

### 1. Document the Issue

Before working on any code, first check to see if the issue you're addressing has already been reported. If a similar issue has already been reported, please review the comments, and add any notes you may wish to contribute.

All pull requests *must* pertain to an open issue, and the issue number must be included in the pull request. **Pull requests that are not linked to an issue will be rejected.**

If the issue you want to address has not already been reported, first create a new issue. Include as much detail as you can. Clearly describe the issue including steps to reproduce when it is a bug. If possible, use the built-in bug reporter to collect various parameters from your installation.

Issues should be *very* specific so that code changes remain small and scoped to a particular issue. Large changes, while sometimes necessary, are generally discouraged.

#### Issue Workflow

Newly reported issues will not be part of a milestone.

The team will try to review [issues without a milestone](https://github.com/ChurchCRM/CRM/issues?q=is%3Aopen+is%3Aissue+no%3Amilestone) within 7 days of being reported.. After the team reviews the issue, we will assign it to either "Backlog" or "On-Deck"

* [Backlog](https://github.com/ChurchCRM/CRM/issues?q=is%3Aopen+is%3Aissue+milestone%3ABacklog) means that the issue or feature request is valid, but is not priority.
* [On-Deck](https://github.com/ChurchCRM/CRM/issues?q=is%3Aopen+is%3Aissue+milestone%3AOn-Deck) means that the issue is under consideration for the upcoming milestones.

When an issue has been resolved, it will be moved to the milestone release which contains the fix.

### 2. Making Changes

Create a topic branch from where you want to base your work. This makes it easier to see exactly what you're changing, and allows us to ask questions if necessary.

To quickly create a topic branch based on master; `git checkout -b <bug>/<issue number>-<description>`. Please note the naming scheme. Please avoid working directly on the `master` branch, as this makes PRs difficult

Make commits of logical units -  Whenever you get a specific piece of code working is a good time to commit. Include comments about what changes you made in the commit.

> Commit Early, Commit Often is a great motto.

Check for unnecessary whitespace with `git diff --check` before committing.

Changes to ChurchCRM will trigger version number changes in accordance with [Semantic Versioning 2.0.0](http://semver.org/)

#### Testing

All PRs require appropriate tests of each piece of code that is modified. PRs lacking proper tests will not be merged. Please see our [Testing Guide](Testing) for details.

*We are happy to help you write tests, but tests are required.*

**What gets tested automatically (GitHub Actions):**

When you submit a PR, these checks run automatically:

| Check | What It Does | Required? |
|-------|-------------|-----------|
| Build, Test & Package | Builds app, runs all Cypress tests | ✅ Must pass |
| TypeScript & Lint | Type checking and code style | ✅ Must pass |
| Security Analysis | Scans for security vulnerabilities | ⚠️ Review findings |

**Run tests locally before pushing:**
```bash
npm run test                           # Full Cypress test suite
npx tsc --noEmit                       # TypeScript check
npx eslint "react/**/*.{js,jsx,ts,tsx}" # Lint check
```

---

## Coding Standards

ChurchCRM follows specific coding patterns to maintain consistency:

| Rule | Details |
|------|---------|
| **Database Access** | Use Propel ORM only - no raw SQL or `RunQuery()` |
| **CSS Framework** | Bootstrap 5 with Tabler components - see [Tabler-UI-Components](Tabler-UI-Components) |
| **Internationalization** | Wrap UI text with `gettext()` (PHP) or `i18next.t()` (JS) |
| **Notifications** | Use `window.CRM.notify()` - no `alert()` calls |
| **Asset Paths** | Use `SystemURLs::getRootPath()` for CSS/JS/image paths |
| **API Errors** | Use `SlimUtils::renderErrorJSON()` for API error responses |

> **📘 Full Standards:** See `.github/copilot-instructions.md` for the complete coding guidelines, including security patterns, Propel ORM usage, and testing requirements.

### 3. Submitting changes

When you're confident that the changes you've made are ready to be incorporated into the project, you should open a [Pull Request](https://help.github.com/articles/about-pull-requests/). Be sure that your Pull Request targets the ChurchCRM/CRM project. Pull requests made to other repositories will not be seen by ChurchCRM project maintainers.

If your changes affect the UI/UX, Please include a screenshot or screencast ([LICEcap](http://www.cockos.com/licecap/) is a free animated GIF screen cast application)

The core team looks at Pull Requests on a regular basis. We are 100% volunteer, so your patience is appreciated.

After feedback has been given we expect responses within two weeks. After two  weeks we may close the pull request if it isn't showing any activity.

Pull requests are the _only way_ that code changes may be incorporated into the project. Any code changes submitted via snippets, zip archives, or other means will be rejected.

#### Personal Branches

All unreleased code within organizational repositories should not be used in production. All branches in the ChurchCRM organization are subject to modification by organization members.

If you require a personal branch that is not to be modified by ChurchCRM maintainers, please [Create a Fork](https://help.github.com/articles/fork-a-repo/) of the project in your own GitHub account. You can still create pull requests to the core project from your fork.

#### Personal Forks

If you have already cloned the ChurchCRM/CRM repository and now wish to contribute to development efforts, you may need to take additional steps:

1. Obtain a list of ["Git remotes"](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes) from your current repository:

```sh
git remote -v
```

You will likely see the official remote listed:

```text
origin  https://github.com/ChurchCRM/CRM.git (fetch)
origin  https://github.com/ChurchCRM/CRM.git (push)
```

2. Remove the reference to the official ChurchCRM origin:

```sh
git remote remove origin
git remote -v origin
```

Note that there is no longer an HTTPS URL associated with `origin`.

3. Update your copy of the repository to point at your personal fork:

```sh
git remote add origin https://github.com/<YOUR GIT USERNAME>/CRM.git
git remote -v
```

```text
origin  https://github.com/<YOUR GIT USERNAME>/CRM.git (fetch)
origin  https://github.com/<YOUR GIT USERNAME>/CRM.git (push)
```

4. Push your local copy of the repository to your personal fork

```sh
git push --set-upstream origin master
```

```text
Counting objects: 2941, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (1932/1932), done.
Writing objects: 100% (2941/2941), 4.72 MiB | 4.04 MiB/s, done.
Total 2941 (delta 1951), reused 1485 (delta 746)
remote: Resolving deltas: 100% (1951/1951), completed with 259 local objects.
To https://github.com/crossan007/CRM.git
   7c3f2af86..2c2373dea  master -> master
Branch 'master' set up to track remote branch 'master' from 'origin'.
```

**We cannot guarantee compatibility with future release from personal forks.**

In other words, if you modify a file that is also modified in a future release, your changes will be lost.

### 4. Merging Changes

`Master` branch is evergreen - only peer reviewed, working code should be merged into master with approval from one or more ChurchCRM Project Maintainers. After code is merged to master, a release should occur within 7 days.

See Pull Request Reviews: <https://dev.to/vaidehijoshi/crafting-better-code-reviews>