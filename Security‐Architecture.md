<!-- obsidian --><h1 data-heading="Security Architecture">Security Architecture</h1>
<blockquote>
<p><strong>Scope:</strong> This document defines the security architecture, controls, and periodic obligations for ChurchCRM deployments. It covers infrastructure-level protections, application-level hardening, regulatory compliance, identity management, cryptographic posture, backup strategy, and observability. Every section includes both <em>what</em> must be done and <em>how</em> it maps to ChurchCRM's PHP/MySQL stack.</p>
</blockquote>
<hr>
<h2 data-heading="Table of Contents">Table of Contents</h2>
<ol>
<li><a href="#1-web-application-firewall-waf" data-href="#1-web-application-firewall-waf" class="internal-link">Web Application Firewall (WAF)</a></li>
<li><a href="#2-vulnerability-assessment-periodic" data-href="#2-vulnerability-assessment-periodic" class="internal-link">Vulnerability Assessment (Periodic)</a></li>
<li><a href="#3-penetration-testing-periodic" data-href="#3-penetration-testing-periodic" class="internal-link">Penetration Testing (Periodic)</a></li>
<li><a href="#4-regulatory-compliance--gdpr--ccpa--pci-dss" data-href="#4-regulatory-compliance--gdpr--ccpa--pci-dss" class="internal-link">Regulatory Compliance — GDPR / CCPA / PCI-DSS</a>
<ul>
<li><a href="#41-protect-personal-information" data-href="#41-protect-personal-information" class="internal-link">Protect Personal Information</a></li>
<li><a href="#42-password-salting--hashing" data-href="#42-password-salting--hashing" class="internal-link">Password Salting &#x26; Hashing</a></li>
<li><a href="#43-data-masking--redaction" data-href="#43-data-masking--redaction" class="internal-link">Data Masking &#x26; Redaction</a></li>
<li><a href="#44-data-retention--erasure" data-href="#44-data-retention--erasure" class="internal-link">Data Retention &#x26; Erasure</a></li>
</ul>
</li>
<li><a href="#5-identity--access-management" data-href="#5-identity--access-management" class="internal-link">Identity &#x26; Access Management</a>
<ul>
<li><a href="#51-principle-of-least-privilege" data-href="#51-principle-of-least-privilege" class="internal-link">Principle of Least Privilege</a></li>
<li><a href="#52-restricting-backend-access" data-href="#52-restricting-backend-access" class="internal-link">Restricting Backend Access</a></li>
</ul>
</li>
<li><a href="#6-post-quantum-cryptography-pqc" data-href="#6-post-quantum-cryptography-pqc" class="internal-link">Post-Quantum Cryptography (PQC)</a></li>
<li><a href="#7-backup--recovery" data-href="#7-backup--recovery" class="internal-link">Backup &#x26; Recovery</a></li>
<li><a href="#8-logging--usage--audit" data-href="#8-logging--usage--audit" class="internal-link">Logging — Usage &#x26; Audit</a></li>
<li><a href="#9-security-documentation" data-href="#9-security-documentation" class="internal-link">Security Documentation</a></li>
<li><a href="#10-roles--responsibilities" data-href="#10-roles--responsibilities" class="internal-link">Roles &#x26; Responsibilities</a></li>
<li><a href="#11-review--maintenance-schedule" data-href="#11-review--maintenance-schedule" class="internal-link">Review &#x26; Maintenance Schedule</a></li>
</ol>
<hr>
<h2 data-heading="1. Web Application Firewall (WAF)">1. Web Application Firewall (WAF)</h2>
<h3 data-heading="Why">Why</h3>
<p>ChurchCRM is a PHP web application that processes HTTP requests carrying personal data, session tokens, and in some deployments, payment tokens. A WAF sits in front of the application and blocks or rate-limits known attack patterns (SQLi, XSS, CSRF, path traversal, command injection, broken-object-level access) before they reach PHP or MySQL.</p>
<h3 data-heading="Recommended Controls">Recommended Controls</h3>

Layer | Option | Notes
-- | -- | --
Reverse-proxy / CDN WAF | Cloudflare WAF (free tier usable; Pro recommended) | Easiest to enable; rules updated automatically
Reverse-proxy / CDN WAF | AWS WAF + ALB or CloudFront | Suitable for AWS-hosted instances
Self-hosted | ModSecurity v3 + OWASP Core Rule Set (CRS) ≥ 3.3 | Runs inside Apache/nginx in front of PHP-FPM
Self-hosted | Caddy + coraza-caddy | Modern alternative for smaller deployments


<hr>
<p><em>Document version: 1.0 — Initial release</em><br>
<em>Maintainer: ChurchCRM Security Lead</em><br>
<em>Next review: 12 months from publication</em></p># Security Architecture

> **Scope:** This document defines the security architecture, controls, and periodic obligations for ChurchCRM deployments. It covers infrastructure-level protections, application-level hardening, regulatory compliance, identity management, cryptographic posture, backup strategy, and observability. Every section includes both *what* must be done and *how* it maps to ChurchCRM's PHP/MySQL stack.

---

## Table of Contents

1. [[Web Application Firewall (WAF)](https://github.com/ChurchCRM/CRM/wiki/_new#1-web-application-firewall-waf)](#1-web-application-firewall-waf)
2. [[Vulnerability Assessment (Periodic)](https://github.com/ChurchCRM/CRM/wiki/_new#2-vulnerability-assessment-periodic)](#2-vulnerability-assessment-periodic)
3. [[Penetration Testing (Periodic)](https://github.com/ChurchCRM/CRM/wiki/_new#3-penetration-testing-periodic)](#3-penetration-testing-periodic)
4. [[Regulatory Compliance — GDPR / CCPA / PCI-DSS](https://github.com/ChurchCRM/CRM/wiki/_new#4-regulatory-compliance--gdpr--ccpa--pci-dss)](#4-regulatory-compliance--gdpr--ccpa--pci-dss)
   - [[Protect Personal Information](https://github.com/ChurchCRM/CRM/wiki/_new#41-protect-personal-information)](#41-protect-personal-information)
   - [[Password Salting & Hashing](https://github.com/ChurchCRM/CRM/wiki/_new#42-password-salting--hashing)](#42-password-salting--hashing)
   - [[Data Masking & Redaction](https://github.com/ChurchCRM/CRM/wiki/_new#43-data-masking--redaction)](#43-data-masking--redaction)
   - [[Data Retention & Erasure](https://github.com/ChurchCRM/CRM/wiki/_new#44-data-retention--erasure)](#44-data-retention--erasure)
5. [[Identity & Access Management](https://github.com/ChurchCRM/CRM/wiki/_new#5-identity--access-management)](#5-identity--access-management)
   - [[Principle of Least Privilege](https://github.com/ChurchCRM/CRM/wiki/_new#51-principle-of-least-privilege)](#51-principle-of-least-privilege)
   - [[Restricting Backend Access](https://github.com/ChurchCRM/CRM/wiki/_new#52-restricting-backend-access)](#52-restricting-backend-access)
6. [[Post-Quantum Cryptography (PQC)](https://github.com/ChurchCRM/CRM/wiki/_new#6-post-quantum-cryptography-pqc)](#6-post-quantum-cryptography-pqc)
7. [[Backup & Recovery](https://github.com/ChurchCRM/CRM/wiki/_new#7-backup--recovery)](#7-backup--recovery)
8. [[Logging — Usage & Audit](https://github.com/ChurchCRM/CRM/wiki/_new#8-logging--usage--audit)](#8-logging--usage--audit)
9. [[Security Documentation](https://github.com/ChurchCRM/CRM/wiki/_new#9-security-documentation)](#9-security-documentation)
10. [[Roles & Responsibilities](https://github.com/ChurchCRM/CRM/wiki/_new#10-roles--responsibilities)](#10-roles--responsibilities)
11. [[Review & Maintenance Schedule](https://github.com/ChurchCRM/CRM/wiki/_new#11-review--maintenance-schedule)](#11-review--maintenance-schedule)

---

## 1. Web Application Firewall (WAF)

### Why

ChurchCRM is a PHP web application that processes HTTP requests carrying personal data, session tokens, and in some deployments, payment tokens. A WAF sits in front of the application and blocks or rate-limits known attack patterns (SQLi, XSS, CSRF, path traversal, command injection, broken-object-level access) before they reach PHP or MySQL.

### Recommended Controls

| Layer | Option | Notes |
|---|---|---|
| **Reverse-proxy / CDN WAF** | Cloudflare WAF (free tier usable; Pro recommended) | Easiest to enable; rules updated automatically |
| **Reverse-proxy / CDN WAF** | AWS WAF + ALB or CloudFront | Suitable for AWS-hosted instances |
| **Self-hosted** | ModSecurity v3 + OWASP Core Rule Set (CRS) ≥ 3.3 | Runs inside Apache/nginx in front of PHP-FPM |
| **Self-hosted** | Caddy + coraza-caddy | Modern alternative for smaller deployments |

### Minimum Rule Sets to Enable

- **OWASP CRS** — SQL injection, XSS, RFI/LFI, protocol enforcement
- **Rate limiting** — `POST /api/`, `POST /login` — max 20 req/min per IP
- **Geo-blocking** (optional) — block regions your congregation does not operate in
- **Bot protection** — challenge or block known scanner UAs

### Application-Level Hardening (complements WAF)

```apache
# .htaccess / Apache VHost
Header always set Content-Security-Policy "default-src 'self'; script-src 'self'; object-src 'none'"
Header always set X-Content-Type-Options "nosniff"
Header always set X-Frame-Options "SAMEORIGIN"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
Header always set Permissions-Policy "geolocation=(), microphone=(), camera=()"
Header always set Strict-Transport-Security "max-age=63072000; includeSubDomains; preload"
```

CSRF tokens must be validated server-side on every state-changing request. ChurchCRM already uses SlimPHP; ensure all POST routes pass through CSRF middleware.

### Checklist

- [ ] WAF enabled in front of production instance
- [ ] OWASP CRS active and updated monthly
- [ ] Rate limiting applied to authentication and API endpoints
- [ ] HTTP security headers deployed and verified with [[securityheaders.com](https://securityheaders.com/)](https://securityheaders.com)
- [ ] HTTPS enforced (TLS 1.2 minimum; TLS 1.3 preferred); HTTP → HTTPS redirect active
- [ ] HSTS preload submitted once stable

---

## 2. Vulnerability Assessment (Periodic)

### Schedule

| Frequency | Trigger | Scope |
|---|---|---|
| **Weekly** | Automated (CI/CD) | Dependency CVE scan (Composer audit, npm audit) |
| **Monthly** | Automated | DAST scan of staging instance (OWASP ZAP or Nuclei) |
| **Quarterly** | Manual or automated | Full OWASP Top 10 scan; review of new code since last scan |
| **On major release** | Before merge to `master` | Complete scan including authenticated crawl |

### Tools

| Tool | Purpose | How to Run |
|---|---|---|
| `composer audit` | PHP dependency CVEs | `composer audit --format=json` — add to CI |
| `npm audit` | JS dependency CVEs | `npm audit --audit-level=moderate` |
| **OWASP ZAP** | DAST — authenticated scan | Run weekly against staging; export HTML/JSON report |
| **Trivy** | Container/image CVE scan | `trivy image churchcrm/crm:latest` |
| **Semgrep** (SAST) | PHP static analysis | `semgrep --config=p/php` — run in CI |
| **Snyk** | Dependency + SAST SaaS | Optional; integrates with GitHub Actions |

### Remediation SLA

| CVSS Score | Category | SLA |
|---|---|---|
| 9.0 – 10.0 | Critical | Patch within **24 hours** |
| 7.0 – 8.9 | High | Patch within **7 days** |
| 4.0 – 6.9 | Medium | Patch within **30 days** |
| 0.1 – 3.9 | Low | Next planned release |

### CI Integration (GitHub Actions skeleton)

```yaml
# .github/workflows/security-scan.yml
name: Security Scan
on:
  push:
    branches: [master, develop]
  schedule:
    - cron: '0 6 * * 1'   # every Monday 06:00 UTC

jobs:
  composer-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: composer audit --format=json --no-interaction

  semgrep:
    runs-on: ubuntu-latest
    container: semgrep/semgrep
    steps:
      - uses: actions/checkout@v4
      - run: semgrep --config=p/php --config=p/owasp-top-ten --error
```

### Checklist

- [ ] `composer audit` runs in CI on every push
- [ ] Weekly automated DAST scan against staging
- [ ] Quarterly manual scan documented and stored in `/docs/security/assessments/`
- [ ] All Critical/High findings tracked as GitHub Issues with `security` label
- [ ] Remediation SLA met and evidenced in issue timeline

---

## 3. Penetration Testing (Periodic)

### Schedule

| Frequency | Type | Scope |
|---|---|---|
| **Annually** | External black-box pentest | Public-facing web app + API |
| **Every 2 years** | Internal / grey-box | Authentication, role escalation, database access, admin panel |
| **After significant architectural change** | Targeted | Affected subsystems |

### Scope & Rules of Engagement

A pentest engagement **must** define in writing:

- Target URL(s) and IP ranges (staging, never production without explicit written approval)
- Out-of-scope items (third-party services, DNS provider)
- Permitted test types: injection, authentication bypass, session management, access control, API fuzzing
- Data handling — testers must not exfiltrate real personal data
- Emergency contacts and escalation path

### Findings Management

All pentest findings are:
1. Received as a formal report (executive summary + technical detail)
2. Triaged against the same CVSS SLA table as vulnerability assessments
3. Filed as private GitHub Security Advisories while under remediation
4. Published as public advisories post-patch (coordinated disclosure)

### Checklist

- [ ] Annual external pentest scheduled and budgeted
- [ ] Rules of Engagement template stored in `/docs/security/pentest/roe-template.md`
- [ ] Most recent report stored (confidentially) and remediation issues tracked
- [ ] Pentest vendor NDA in place before sharing any environment details

---

## 4. Regulatory Compliance — GDPR / CCPA / PCI-DSS

ChurchCRM stores **personal data** (names, addresses, phone numbers, birth dates, family relationships, donation records) which may fall under GDPR (EU residents), CCPA (California residents), and PCI-DSS (if donation payment card data flows through the system).

### 4.1 Protect Personal Information

#### Encryption at Rest

- **Database**: Enable MySQL/MariaDB **Transparent Data Encryption (TDE)** or encrypt at the storage layer (LUKS, AWS EBS encryption, Azure Disk Encryption).
- **Backups**: All backup files encrypted with AES-256 before transmission to remote storage.
- **File uploads** (e.g., profile photos): Store outside the web root; serve via authenticated proxy script, not direct URL.

#### Encryption in Transit

- TLS 1.3 (TLS 1.2 as minimum fallback) on all connections — browser-to-server and server-to-database (if remote).
- Certificate pinning not required for web apps; mTLS recommended for server-to-server API calls if introduced.

#### Data Minimisation

- Collect only fields necessary for church operations.
- Mark optional fields explicitly in the UI and never enforce them server-side.
- Provide a **Subject Access Request (SAR)** export: a single-click export of all data held for a specific person (JSON or CSV).

#### Consent Records

- Log the date, scope, and mechanism of consent for email communications and data processing.
- Store consent records in a dedicated table (`consent_log`) with the person ID, timestamp, consent type, and IP address.

#### Checklist

- [ ] MySQL TDE or storage-layer encryption enabled
- [ ] All file uploads stored outside document root
- [ ] SAR export feature implemented and tested
- [ ] Consent log table in schema and populated by all consent-gathering flows
- [ ] Privacy Policy published and linked from login page

---

### 4.2 Password Salting & Hashing

ChurchCRM **must not** store plaintext or weakly-hashed passwords.

#### Current Best Practice

Use PHP's built-in `password_hash()` / `password_verify()` functions with `PASSWORD_BCRYPT` or `PASSWORD_ARGON2ID` (preferred where `argon2` extension is available):

```php
// Hashing — on registration or password change
$hash = password_hash($plaintextPassword, PASSWORD_ARGON2ID, [
    'memory_cost' => 65536,  // 64 MiB
    'time_cost'   => 4,
    'threads'     => 2,
]);

// Verification — on login
if (!password_verify($plaintextPassword, $storedHash)) {
    // reject
}

// Rehash on login if algorithm/parameters changed
if (password_needs_rehash($storedHash, PASSWORD_ARGON2ID, $options)) {
    $newHash = password_hash($plaintextPassword, PASSWORD_ARGON2ID, $options);
    // persist $newHash
}
```

PHP's `password_hash()` automatically generates a **cryptographically random salt** and embeds it in the hash string — no manual salt handling required.

#### Migration of Legacy Hashes

If the database contains MD5, SHA-1, or unsalted SHA-256 hashes:

1. Add a column `password_algorithm` (VARCHAR 20) to `Person_Per` or the users table.
2. On successful login with a legacy hash, rehash with Argon2id and update the column.
3. After a migration window (e.g., 90 days), force-expire all accounts still on legacy hashes.

#### Checklist

- [ ] All new passwords hashed with `PASSWORD_ARGON2ID`
- [ ] No MD5/SHA1 password hashes remain after migration window
- [ ] `password_needs_rehash()` called on every successful login
- [ ] Password minimum length enforced: ≥ 12 characters
- [ ] Breached-password check integrated (HIBP API — k-anonymity model)

---

### 4.3 Data Masking & Redaction

Sensitive fields must be partially hidden in the UI and fully hidden in logs and exports unless explicitly accessed by an authorised user.

#### UI Masking Rules

| Field | Display Rule |
|---|---|
| Phone number | Show last 4 digits: `(***) ***-1234` |
| Email address | Show local part initial + domain: `j***@example.com` |
| Date of birth | Show year only by default; full date on explicit reveal |
| Donation amount | Visible only to Finance and Admin roles |
| Bank / payment info | **Never** stored in ChurchCRM; redirect to payment processor |
| Social Security / National ID | **Never** store; if required, store encrypted token only |

#### API Masking

REST API responses must honour the requesting user's role. Fields the user's role cannot access must be **omitted** from the JSON response (not nulled — omitted entirely, to prevent enumeration).

#### Log Redaction

Application logs (error logs, access logs) must never contain:
- Full passwords (even in failed login traces)
- Full credit card numbers
- Full social security numbers
- Raw session tokens

Use a log sanitiser middleware that replaces known sensitive parameter names (`password`, `card_number`, `ssn`, `token`) with `[REDACTED]`.

#### Checklist

- [ ] Phone/email masking implemented in all Person/Family views
- [ ] Donation amounts hidden from non-Finance/Admin roles
- [ ] API responses audited to confirm role-based field omission
- [ ] Log sanitiser middleware active
- [ ] No payment card data stored in the database (PCI-DSS SAQ-A compliant)

---

### 4.4 Data Retention & Erasure

Personal data should not be kept longer than operationally necessary. Sensitive data has shorter retention periods than operational records.

#### Retention Schedule

| Data Category | Retention Period | Action at Expiry |
|---|---|---|
| Active member records | Duration of membership + 3 years | Archive then delete |
| Deceased member records | 7 years | Anonymise (retain statistical record) |
| Donation / financial records | 7 years (tax law) | Archive; restrict access |
| Audit / access logs | 1 year rolling | Automated purge |
| Session tokens | 24 hours (or logout) | Purge on expiry |
| Password reset tokens | 1 hour | Purge on use or expiry |
| Consent records | Duration of membership + 3 years | Retain for legal evidence |
| Failed login records | 90 days | Automated purge |
| Soft-deleted records (`deleted_at`) | 30 days | Hard-delete by scheduled job |

#### Right to Erasure (GDPR Art. 17 / CCPA)

Implement a **Delete Person** workflow that:
1. Anonymises identifying fields (name → "Deleted User XXXXX", replaces email, phone, address with nulls)
2. Retains donation financial records (anonymised) for the statutory period
3. Purges all session data for that user
4. Logs the erasure event (who requested it, when, which record — but not the PII itself)
5. Sends a confirmation to the requester

#### Automated Retention Jobs

Add a scheduled task (cron) that runs nightly:
```bash
# Example: purge expired password-reset tokens
DELETE FROM password_reset_tokens WHERE expires_at < NOW();

# Example: purge soft-deleted records older than 30 days
DELETE FROM Person_Per WHERE deleted_at IS NOT NULL AND deleted_at < NOW() - INTERVAL 30 DAY;
```

#### Checklist

- [ ] Retention schedule documented and approved
- [ ] Nightly cron job purges expired tokens and soft-deleted records
- [ ] Right-to-erasure workflow implemented and tested
- [ ] Erasure events logged in audit log
- [ ] Annual data-retention review scheduled

---

## 5. Identity & Access Management

### 5.1 Principle of Least Privilege

Every user, service account, and process receives **only the permissions required** to perform its function — nothing more.

#### Application Roles (ChurchCRM RBAC)

ChurchCRM ships with role-based access. The following role hierarchy must be enforced:

| Role | Typical Permissions | Notes |
|---|---|---|
| **Admin** | Full system access | Maximum 2–3 accounts; MFA mandatory |
| **Finance** | Donations, pledges, financial reports | Cannot view full member records by default |
| **Staff** | Member records, event management | Cannot access financial data |
| **Volunteer** | Self-service profile, event sign-up | No access to other members' PII |
| **Read-only** | Aggregated reports only | No PII fields visible |

Rules:
- Roles are **additive** — never grant a broad role to work around a missing permission; add the specific permission.
- Service accounts (API keys, cron jobs) get a dedicated, narrowly scoped role — never an Admin role.
- Role assignments reviewed **quarterly**; stale accounts de-provisioned within 30 days.

#### Database Accounts (MySQL)

| Account | Privileges | Used By |
|---|---|---|
| `churchcrm_app` | SELECT, INSERT, UPDATE, DELETE on `churchcrm.*` | PHP application |
| `churchcrm_migrate` | CREATE, ALTER, DROP, INDEX on `churchcrm.*` | Migration scripts only |
| `churchcrm_backup` | SELECT, LOCK TABLES, SHOW VIEW on `churchcrm.*` | Backup agent |
| `root` / superuser | Not used by application | Emergency break-glass only |

The application's `config.php` must reference `churchcrm_app` only. The migration account is invoked exclusively during deployment pipelines.

#### API Keys

- API keys are scoped to a resource group (e.g., read-only member list, write donations).
- Keys expire after **90 days** maximum; rotation triggers a 7-day overlap period.
- Keys are stored hashed (SHA-256) in the database; the plaintext is shown once at creation.

#### Checklist

- [ ] Role matrix documented and all users assigned the minimum required role
- [ ] Admin accounts ≤ 3; all require MFA
- [ ] Separate MySQL accounts for app, migration, and backup
- [ ] Application config uses restricted DB account
- [ ] API key expiry and rotation enforced
- [ ] Quarterly access review process in place

---

### 5.2 Restricting Backend Access

#### Admin Panel

- The `/admin/` path and any administrative routes must be accessible **only** from trusted IPs or via VPN.
- Implement IP allowlist at the WAF or web server level:

```nginx
# nginx — restrict admin to office IP and VPN subnet
location /admin/ {
    allow 203.0.113.10;    # Church office static IP
    allow 10.8.0.0/24;     # VPN subnet
    deny all;
    try_files $uri $uri/ /index.php?$query_string;
}
```

- Admin login page adds an additional TOTP/FIDO2 challenge (MFA).
- Failed admin login attempts lock the account for 15 minutes after 5 failures and alert the Admin email.

#### SSH / Server Access

- SSH access: key-based only; password authentication disabled (`PasswordAuthentication no` in `sshd_config`).
- No root login over SSH (`PermitRootLogin no`).
- SSH port changed from 22 to a non-standard port **and** protected by WAF/firewall rule; or use a bastion host / SSH jump server.
- All server SSH sessions logged to a central SIEM (see §8).

#### Database Access

- MySQL listens on `127.0.0.1` only (no external bind) unless a managed service.
- If MySQL is on a separate host, it is accessible only from the application server's private IP; firewall blocks port 3306 externally.
- phpMyAdmin must **never** be exposed on a public URL; if needed, access via SSH tunnel only.

#### Container / Cloud Environments

- If deployed on Docker/Kubernetes: no container runs as root; application container runs as UID ≥ 1000.
- Cloud IAM policies follow least-privilege; no wildcard (`*`) actions on sensitive resources.
- Secrets (DB passwords, API keys) stored in a secrets manager (HashiCorp Vault, AWS Secrets Manager, GitHub Actions Secrets) — never in `.env` files committed to version control.

#### Checklist

- [ ] `/admin/` IP-restricted at WAF or nginx/Apache level
- [ ] MFA enforced for all Admin logins
- [ ] SSH: key-only, no root login, non-standard port
- [ ] MySQL not externally accessible; no phpMyAdmin on public URL
- [ ] Secrets stored in secrets manager; no secrets in `.env` committed to git
- [ ] Container: no root processes; read-only filesystem where possible

---

## 6. Post-Quantum Cryptography (PQC)

### Context

Classical asymmetric cryptography (RSA, ECDSA, ECDH) is vulnerable to Shor's algorithm on a sufficiently powerful quantum computer. NIST published its first PQC standards in 2024 (ML-KEM / CRYSTALS-Kyber, ML-DSA / CRYSTALS-Dilithium, SLH-DSA / SPHINCS+). ChurchCRM deployments should prepare now for a migration path.

### Immediate Actions (Crypto Agility)

1. **Inventory all cryptographic primitives** used in ChurchCRM:
   - TLS certificates (server and any mTLS)
   - JWT signing algorithms
   - File/backup encryption keys
   - SSH host keys

2. **Document the inventory** in `/docs/security/crypto-inventory.md` with algorithm, key size, where configured, and next rotation date.

3. **Adopt hybrid key exchange in TLS** — modern browsers and CDNs (Cloudflare, Google) already support `X25519Kyber768` hybrid. Enable this in nginx/OpenSSL once your distro's OpenSSL ≥ 3.2 + OQS provider is available. Until then:
   - Use **TLS 1.3 with X25519** as a short-term hardening step (classical but best current practice).
   - Avoid RSA ≤ 2048 and ECDSA P-256 for new certificates.

4. **PHP application layer:**
   - All symmetric encryption uses AES-256-GCM (quantum-resistant for symmetric).
   - JWT tokens signed with **Ed25519** (EdDSA) — classical but smaller attack surface; ready for post-quantum signature swap.
   - Monitor [[Open Quantum Safe (OQS) PHP extension](https://github.com/open-quantum-safe)](https://github.com/open-quantum-safe) for production-readiness.

5. **SSH keys:** Migrate from RSA-4096 to **Ed25519**; when OpenSSH ≥ 9.x with ML-KEM is available in mainstream distros, adopt `sntrup761x25519-sha512` KEX.

### Migration Timeline

| Phase | Timeline | Action |
|---|---|---|
| **Inventory** | Now | Document all cryptographic uses |
| **Crypto agility** | Q1 next year | Centralise all crypto calls behind abstraction layer |
| **Hybrid TLS** | When OpenSSL OQS stable | Enable `X25519Kyber768` in TLS |
| **PQC signatures** | When NIST standards widely supported in PHP ecosystem | Migrate JWT / digital signatures to ML-DSA |
| **Full PQC** | ~2030 | Retire all classical-only algorithms |

### Checklist

- [ ] Crypto inventory documented
- [ ] AES-256-GCM used for all symmetric encryption (backup files, sensitive fields)
- [ ] TLS 1.3 with X25519 minimum
- [ ] SSH keys using Ed25519
- [ ] JWT signed with RS256 minimum; plan migration to EdDSA/ML-DSA
- [ ] Annual crypto review against NIST PQC migration guidance

---

## 7. Backup & Recovery

### Backup Strategy (3-2-1 Rule)

- **3** copies of data
- **2** different storage media / services
- **1** copy offsite (geographically separate region)

### Backup Schedule

| Backup Type | Frequency | Retention | Storage |
|---|---|---|---|
| Full DB dump | Daily | 30 days | Encrypted; offsite object storage |
| Incremental DB (binlog) | Every 6 hours | 7 days | Same region; separate bucket |
| Application files / uploads | Weekly | 90 days | Offsite |
| Configuration files | On change | 1 year | Encrypted in version-controlled secrets store |
| Full system snapshot | Weekly | 4 snapshots | Cloud provider snapshot |

### Encryption of Backups

All backup files are encrypted before transmission:

```bash
# Example: encrypted MySQL dump
mysqldump --single-transaction --routines --triggers -u churchcrm_backup -p churchcrm \
  | gzip \
  | gpg --symmetric --cipher-algo AES256 --compress-algo none \
  > /var/backups/churchcrm_$(date +%F_%H%M).sql.gz.gpg
```

GPG passphrase stored in secrets manager; rotated annually.

### Recovery Testing

| Test Type | Frequency | Acceptance Criteria |
|---|---|---|
| Restore to staging | Monthly | Database restores and app starts within 1 hour |
| Full DR exercise | Annually | Full production replica running from backup within RTO |
| Point-in-time restore | Quarterly | Restore to specific timestamp succeeds |

**RTO** (Recovery Time Objective): ≤ 4 hours for production.  
**RPO** (Recovery Point Objective): ≤ 6 hours of data loss maximum.

### Checklist

- [ ] Daily encrypted DB backup automated and verified
- [ ] Backups stored in at least 2 geographic locations
- [ ] Backup decryption key stored separately from backup files
- [ ] Monthly restore test against staging; results logged
- [ ] RTO/RPO formally defined and approved by church leadership
- [ ] Backup alerts configured (alert on failure, not just on success)

---

## 8. Logging — Usage & Audit

### What to Log

#### Authentication Events (always log)

| Event | Fields to Capture |
|---|---|
| Successful login | Timestamp, user ID, IP, user-agent, session ID |
| Failed login attempt | Timestamp, attempted username, IP, user-agent |
| Account lockout | Timestamp, user ID, IP, lockout duration |
| Password change | Timestamp, user ID, IP, changed-by (self or admin) |
| MFA challenge / result | Timestamp, user ID, method, success/fail |
| Logout | Timestamp, user ID, session ID |

#### Data Access Events (log for sensitive data)

| Event | Fields to Capture |
|---|---|
| View / export member record | Timestamp, user ID, person/family ID, action |
| View / export donation records | Timestamp, user ID, donor ID, amount range |
| Bulk export (CSV/PDF) | Timestamp, user ID, record count, filter criteria |
| SAR / erasure request | Timestamp, user ID, subject ID, action taken |
| Admin role change | Timestamp, admin user ID, target user ID, old role, new role |
| Configuration change | Timestamp, user ID, setting name, old value → new value |

#### Application Error Events

- PHP fatal errors, unhandled exceptions
- Database connection failures
- File permission errors
- WAF bypass attempts (if WAF can forward signals)

### Log Format

Use structured JSON logging for machine parseability:

```json
{
  "timestamp": "2025-01-15T14:32:07Z",
  "level": "INFO",
  "event": "auth.login.success",
  "user_id": 42,
  "ip": "203.0.113.55",
  "user_agent": "Mozilla/5.0 ...",
  "session_id": "sha256:abc123...",
  "request_id": "req-789xyz"
}
```

Sensitive values (passwords, tokens) are **never** included. Session IDs are stored as their SHA-256 hash in logs only.

### Log Storage & Retention

| Log Type | Retention | Storage |
|---|---|---|
| Authentication logs | 1 year | Write-once / append-only remote log store |
| Data access audit logs | 3 years | Write-once; separate from application server |
| Application error logs | 90 days | Local + forwarded to log aggregator |
| WAF / nginx access logs | 90 days | Forwarded to SIEM |

**Write-once storage** prevents log tampering: use AWS S3 Object Lock, Azure Immutable Blob Storage, or a dedicated log server where the application account has write-only access.

### Alerting

Configure alerts on:

- ≥ 5 failed logins for a single account within 10 minutes → account lockout + alert
- Any login from a new country (if geo-logging is enabled)
- Any Admin role assignment
- Any bulk export > 500 records
- Backup job failure
- WAF block rate spike (> 2× baseline)

### Log Aggregation & SIEM

For deployments at scale, forward logs to a SIEM:

| Option | Suitable For |
|---|---|
| **Grafana Loki + Promtail** | Self-hosted; low cost |
| **ELK Stack (Elastic, Logstash, Kibana)** | Self-hosted; rich querying |
| **AWS CloudWatch Logs + Insights** | AWS-hosted deployments |
| **Datadog / Splunk** | Enterprise managed |

### Checklist

- [ ] Authentication events logged to append-only store
- [ ] Sensitive data access (member PII, donations) logged with user ID
- [ ] Log sanitiser active — no passwords or tokens in logs
- [ ] Structured JSON log format in use
- [ ] Logs retained per schedule above
- [ ] Alerting configured for critical events (failed logins, bulk exports, admin changes)
- [ ] Log integrity protected (write-once storage or WORM media)
- [ ] Quarterly log review for anomalies

---

## 9. Security Documentation

Security controls are only effective if they are documented, discoverable, and regularly maintained.

### Required Documents

| Document | Location | Owner | Review Frequency |
|---|---|---|---|
| This document (Security Architecture) | GitHub Wiki | Security Lead / Admin | Annually + after incidents |
| Crypto Inventory | `/docs/security/crypto-inventory.md` | Security Lead | Annually |
| Incident Response Plan | `/docs/security/incident-response.md` | Admin | Annually |
| Data Retention Policy | `/docs/security/data-retention-policy.md` | Admin | Annually |
| Pentest Rules of Engagement Template | `/docs/security/pentest/roe-template.md` | Security Lead | Per engagement |
| Privacy Policy (public-facing) | Linked from login page | Admin / Legal | Annually or on regulatory change |
| Vulnerability Disclosure Policy | `SECURITY.md` in repository root | Maintainers | As needed |
| Access Review Log | `/docs/security/access-reviews/YYYY-QQ.md` | Admin | Quarterly |
| Backup & Recovery Runbook | `/docs/security/backup-runbook.md` | DevOps | Annually + after DR test |

### `SECURITY.md` (Vulnerability Disclosure)

A `SECURITY.md` file at the repository root instructs security researchers how to report vulnerabilities responsibly. Minimum content:

```markdown
## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Email: security@[your-church-domain].org  
PGP Key: [link to public key or key ID]

We acknowledge receipt within 48 hours and aim to patch within 30 days.
We follow coordinated disclosure: we request you keep details private
until a patch is released.
```

### Training & Awareness

- All users who access the Admin panel complete annual security awareness training.
- Release notes for each ChurchCRM version include a "Security Changes" section.
- Internal runbooks for common security tasks (password reset, access revocation, responding to a data breach) stored in `/docs/security/runbooks/`.

### Checklist

- [ ] All documents in the table above created and stored
- [ ] `SECURITY.md` committed to repository root
- [ ] Annual review scheduled for this architecture document
- [ ] Incident Response Plan tested (tabletop exercise) annually
- [ ] Security changes section included in release notes

---

## 10. Roles & Responsibilities

| Role | Person / Team | Primary Security Responsibilities |
|---|---|---|
| **Security Lead** | [Assign] | Owns this document; coordinates assessments and pentests; reviews audit logs quarterly |
| **System Administrator** | [Assign] | Manages WAF rules, server hardening, backup jobs, SSH access |
| **Lead Developer** | [Assign] | Implements secure coding standards; reviews security-impacting PRs |
| **Database Administrator** | [Assign] | Manages MySQL accounts, TDE, backup decryption keys |
| **All Administrators** | All users with Admin role | Complete MFA setup; report suspected incidents immediately |

---

## 11. Review & Maintenance Schedule

| Activity | Frequency | Next Due |
|---|---|---|
| WAF rule review | Monthly | — |
| Dependency CVE scan review | Weekly (automated) | — |
| Vulnerability assessment (manual) | Quarterly | — |
| Penetration test | Annually | — |
| Access / privilege review | Quarterly | — |
| Backup restore test | Monthly | — |
| Disaster recovery exercise | Annually | — |
| Crypto inventory review | Annually | — |
| Data retention purge validation | Quarterly | — |
| Security awareness training | Annually | — |
| This document review | Annually | — |
| Regulatory compliance review (GDPR/CCPA/PCI) | Annually or on regulation change | — |

---

*Document version: 1.0 — Initial release*  
*Maintainer: ChurchCRM Security Lead*  
*Next review: 12 months from publication*