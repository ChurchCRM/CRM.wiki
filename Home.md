# Welcome to the ChurchCRM Wiki

## 📖 User & admin manuals → use the Docs site

**Installation, user guides, administration, and troubleshooting have moved to the official documentation site.**

👉 **[docs.churchcrm.io](https://docs.churchcrm.io)** — use this for all **non-developer** manuals (installation, first run, user guide, upgrade, backup, troubleshooting, FAQs).

**This wiki** is kept for **developer-focused** content only: contributing, code style, APIs, database structure, release process, and plugin development.

| You are… | Go to |
|----------|--------|
| **End user** or **administrator** | **[docs.churchcrm.io](https://docs.churchcrm.io)** |
| **Developer** (contributing, code, APIs) | This wiki (sections below) |

**Old wiki link?** → **[Documentation Links: Wiki → Docs](Documentation-Links)** — full table of where each wiki page moved.

---

## What Is ChurchCRM?

ChurchCRM is a free, open-source, web-based church management system that helps churches manage their congregations effectively. It runs on any LAMP stack (Linux, Apache, MySQL, PHP) and is mobile-friendly.

### Our Mission

ChurchCRM exists to serve the Church — every congregation, in every country, in every language. We believe that God's people deserve world-class tools without the burden of licensing fees, vendor lock-in, or data ownership concerns. This software is our ministry: open-source, community-built, freely given.

Our goal is to make ChurchCRM the most discoverable, trusted, and beloved free church management software in the world.

### Key Features
- 👥 **People & Families** — Manage member profiles, families, and classifications
- 📅 **Events & Groups** — Track attendance, manage groups, and organize events
- 💰 **Finances** — Handle pledges, donations, and generate tax statements
- 📧 **Communications** — Send emails and generate reports
- 🌍 **Localization** — Available in multiple languages

**[View all features →](https://docs.churchcrm.io/getting-started/features-overview)** (docs)

---

## 📚 Quick Navigation by User Type

### 👤 End Users
*Day-to-day usage of ChurchCRM — **[docs.churchcrm.io](https://docs.churchcrm.io)***

| Getting Started | Core Features |
|----------------|---------------|
| [User Guide](https://docs.churchcrm.io/user-guide) | [Families](https://docs.churchcrm.io/user-guide/families) & [Persons](https://docs.churchcrm.io/user-guide/persons) |
| [Search](https://docs.churchcrm.io/user-guide/search) | [Groups](https://docs.churchcrm.io/user-guide/groups) & [Events](https://docs.churchcrm.io/user-guide/events) |
| [FAQs](https://docs.churchcrm.io/administration/faqs) | [Finances](https://docs.churchcrm.io/user-guide/finances) |

### 🔧 Administrators
*Server setup and system maintenance — **[docs.churchcrm.io](https://docs.churchcrm.io)***

| Setup | Maintenance | Troubleshooting |
|-------|-------------|-----------------|
| [Installation](https://docs.churchcrm.io/installation) | [Upgrade](https://docs.churchcrm.io/administration/upgrade) | [Troubleshooting](https://docs.churchcrm.io/administration/troubleshooting) |
| [System Requirements](https://docs.churchcrm.io/installation/system-requirements) | [Backup & Restore](https://docs.churchcrm.io/administration/backup-restore) | [500 Error](https://docs.churchcrm.io/administration/500-error) |
| [First Run Setup](https://docs.churchcrm.io/getting-started/first-run) | [Users & Permissions](https://docs.churchcrm.io/administration/users) | [Logging & Diagnostics](https://docs.churchcrm.io/administration/logging-and-diagnostics) |

### 💻 Developers
*Contributing to ChurchCRM — **this wiki***

There are **two ways to contribute as a developer**, and both are equally valuable:

#### Path 1 — Contribute to the core application
Fix bugs, add features, improve performance, or expand test coverage in the main ChurchCRM codebase.

| Getting Started | Development | Standards |
|----------------|-------------|-----------|
| [Development Setup](Development) | [Adding v2 MVC Pages](Adding-a-v2-MVC-Page) | [Code Style Guide](Code-Conventions---Style-Guide) |
| [Docker Environment](Docker) | [Event MVC Architecture](Event-MVC-Architecture) | [Tabler UI Components](Tabler-UI-Components) |
| [Contributing Guide](Contributing) | [Testing Guide](Testing) | [Database Structure](Database-Structure) |
| [AI Agent Workflow](AI-Agent-Workflow) | [Leaflet Maps Integration](Leaflet-Maps-Integration) | [Release Process](The-Release-Process) |

#### Path 2 — Build a community plugin
Add a feature ChurchCRM doesn't have yet — a third-party integration, a specialized workflow, a custom report — without touching the core code. Plugins survive upgrades and can be shared with other churches.

| Plugin Development | Reference |
|-------------------|-----------|
| [Creating Community Plugins](Creating-Community-Plugins) | [AI Agent Workflow → Plugins](AI-Agent-Workflow) |
| [Tabler UI Components](Tabler-UI-Components) | [Leaflet Maps Integration](Leaflet-Maps-Integration) |

> **Not sure which path to take?** If the feature would benefit all ChurchCRM users, contribute it to the core. If it's specific to your church's workflow, or integrates a third-party service that not every church uses, a plugin is the right fit.

---

## 🚀 Getting Started

### New Installation
**👉 [Official Installation Guide](https://churchcrm.io/install.html)** — Recommended starting point

**Full installation & setup docs:** **[docs.churchcrm.io](https://docs.churchcrm.io)**

After installation:
1. **[First Run Setup](https://docs.churchcrm.io/getting-started/first-run)** — Configure your church details
2. **[Features Overview](https://docs.churchcrm.io/getting-started/features-overview)** — Learn what ChurchCRM can do
3. **[User Guide](https://docs.churchcrm.io/user-guide)** — Detailed guides for each feature

### Need Help?
- 💬 **[GitHub Discussions](https://github.com/ChurchCRM/CRM/discussions)** — Ask the community (most active)
- 🐛 **[Report Issues](https://docs.churchcrm.io/administration/reporting-issues)** — Found a bug? Let us know
- ❓ **[FAQs](https://docs.churchcrm.io/administration/faqs)** — Frequently asked questions
- 🔧 **[Troubleshooting](https://docs.churchcrm.io/administration/troubleshooting)** — Common issues and solutions

---

## After You Install

The application is built around **people, families, and groups**. After you successfully install and log in:

### Initial Configuration
1. Enter your **Church Details**: Church name, address, phone, and email (Report Settings)
2. Plan your setup:
   - Which **[groups](https://docs.churchcrm.io/user-guide/groups)** will you use?
   - What **[custom fields](https://docs.churchcrm.io/user-guide/custom-fields)** do you need?
   - Who needs **[access](https://docs.churchcrm.io/administration/users)** to different features?
   - Who manages **[finances](https://docs.churchcrm.io/user-guide/finances)**?

### Getting Comfortable
- Explore the **[Features Overview](https://docs.churchcrm.io/getting-started/features-overview)** to learn what's available
- Read the **[User Guide](https://docs.churchcrm.io/user-guide)** for specific feature guides
- Start with your **[people](https://docs.churchcrm.io/user-guide/persons)** and **[families](https://docs.churchcrm.io/user-guide/families)** data
- Configure **[groups](https://docs.churchcrm.io/user-guide/groups)** for your organization structure

---

## 🌐 Localization
ChurchCRM supports multiple languages. See:
- **[Localization](https://docs.churchcrm.io/administration/localization)** (docs) — How translations work and server configuration
- **[For Translators](Localization-For-Translators)** (wiki) — Contributing translations

---

## Test the System Before Importing Real Data

- Test the system before you import real data: [Importing Demo Data via Admin Pages](Importing-Demo-Data)
 

---

## The ChurchCRM Team

* [See contributors](https://github.com/ChurchCRM/CRM/graphs/contributors)

## Open Source Dependencies

* [PHP Composer Dependencies](https://github.com/ChurchCRM/CRM/blob/master/src/composer.json)
* [JavaScript NPM Dependencies](https://github.com/ChurchCRM/CRM/network/dependencies)
