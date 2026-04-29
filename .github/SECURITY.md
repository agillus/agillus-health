# Security Policy

## Overview

Agillus Health handles sensitive health information and personal data. Security is a top priority. We take vulnerability reports seriously and respond promptly to protect our users' privacy and data.

This document outlines our security policy, supported versions, vulnerability reporting procedures, and responsible disclosure practices.

## Supported Versions

We provide security updates for the following versions:

| Version | Supported | Status |
| --- | --- | --- |
| main (development) | ✅ | Active development with weekly security reviews |
| Latest stable release | ✅ | Critical and high-priority patches only |
| Older releases | ❌ | End of life — upgrade to latest stable |

**Security updates policy:**

- **Critical vulnerabilities** (data breach, authentication bypass, HIPAA/privacy violation) → patch released immediately
- **High-priority** (information disclosure, privilege escalation) → patch within 7 days
- **Medium** (limited impact, requires specific conditions) → patch within 14 days
- **Low** (minimal impact, workarounds available) → included in next release

## Vulnerability Reporting

### Do NOT Create Public Issues

❗ **Important:** If you discover a security vulnerability, **do not** open a public GitHub issue. Public disclosure before a fix could compromise user data and privacy.

### How to Report

Please report security vulnerabilities privately using one of these methods:

#### Option 1: GitHub Security Advisory (Recommended)

Use GitHub's private vulnerability reporting form:

1. Go to the repository
2. Click **"Security"** tab
3. Click **"Report a vulnerability"**
4. Fill in the vulnerability details privately
5. Submit — only repository maintainers can see the report

#### Option 2: Email

📧 **Email:** `weslley.capelari@gmail.com`

**Subject line:** `[SECURITY] Vulnerability Report - Agillus Health`

Include all details listed below.

---

### What to Include in Your Report

Please provide:

1. **Title** — brief, descriptive summary
2. **Description** — what is the vulnerability?
3. **Affected Component** — backend (Laravel), frontend (Vue.js), mobile (PWA), database, authentication, data access, etc.
4. **Severity Assessment** — is it critical, high, medium, or low?
5. **Steps to Reproduce** — clear, step-by-step instructions
6. **Proof of Concept (PoC)** — code sample, screenshot, or demo (optional but helpful)
7. **Impact** — what could an attacker do?
   - Data breach (health records, medications, etc.)?
   - Authentication bypass?
   - Unauthorized access between professionals?
   - Privacy violation?
   - Information disclosure?
8. **Your Contact Information** — name, email (so we can follow up)
9. **Preferred Timeline** — when would you like disclosure? (default: coordinated disclosure)

### Examples of Security Issues

#### ✅ Report as vulnerability

- SQL injection or NoSQL injection
- Authentication/authorization bypass
- Unencrypted or weakly encrypted health data
- Exposure of API keys, tokens, or secrets
- CORS misconfiguration allowing unauthorized access
- Cross-site scripting (XSS) in user data display
- Cross-site request forgery (CSRF) in state-changing operations
- Privilege escalation (user → professional → admin)
- Insecure inter-professional data sharing (e.g., nutritionist seeing doctor notes without permission)
- Session fixation or hijacking
- Weak password requirements or storage
- Information leakage in error messages
- Insecure direct object references (IDOR) to user health records

#### ❌ Do not report as vulnerability

- Feature requests or enhancement suggestions
- UI/UX improvements
- Non-security bugs (crashes, typos, slow performance)
- Missing documentation
- Third-party library vulnerabilities (report to the library maintainer)
- Social engineering or phishing attempts
- DDoS attacks

---

## Response Timeline

### Acknowledgment

- We will acknowledge your report within **48 hours**
- You will receive a tracking reference and assigned security contact

### Investigation

- We will investigate the vulnerability privately
- We may request additional information or clarification
- We will assess severity and scope
- Expected: 3–7 days for assessment

### Patch Development

- We develop and test a fix
- Timeline depends on severity (see [Supported Versions](#supported-versions))
- We may request your input on the patch (especially for role-based access issues)

### Disclosure

- We notify you when a patch is released
- We will credit you publicly (unless you prefer anonymity)
- We may publish a security advisory explaining the fix

---

## Responsible Disclosure

We practice **coordinated vulnerability disclosure**:

1. **Report privately** — do not share with others
2. **Give us time** — we aim to patch within the timeline above
3. **No public disclosure** — wait for our patch release
4. **Embargo period** — typically 30 days from patch release before public discussion

**Exception:** If we don't respond within 30 days of your report, you may disclose publicly (with a good-faith attempt to notify us).

### Public Credit

Once a fix is released, we will:

- ✅ Credit your name/username in the security advisory (unless you request anonymity)
- ✅ Link to your GitHub profile or website (if you provide one)
- ✅ Add you to a contributors list (coming soon)

**If you prefer anonymity,** we will still acknowledge the report but not link your identity.

---

## Security Best Practices for Contributors

If you're contributing code to Agillus Health, please follow these practices:

### Data Protection

- **Encrypt sensitive data** in transit (HTTPS/TLS) and at rest
- **Hash passwords** using bcrypt or Argon2 (Laravel's built-in `Hash` facade)
- **Never log** health data, passwords, API keys, or tokens
- **Use environment variables** for secrets (.env file)
- **Validate and sanitize** all user input

### Authentication & Authorization

- **Validate every request** — check user permissions before returning data
- **Enforce role-based access control (RBAC)** — User, Personal Trainer, Nutritionist, Doctor
- **Respect privacy permissions** — check if Professional A can view User B's data
- **Use Laravel's built-in middleware** — `auth`, `verified`, `can`
- **Test access control** — add unit and feature tests for each role

### API & Data Access

- **Use prepared statements** — Laravel's query builder prevents SQL injection
- **Avoid direct object references** — use IDs and permission checks, not user input
- **Limit data exposure** — use Laravel Resources to control JSON output
- **Rate limit endpoints** — prevent brute force attacks on login, file upload, etc.
- **Add CSRF protection** — Laravel's `@csrf` token in forms

### Dependency Security

- **Keep dependencies updated** — run `composer update` and `npm update` regularly
- **Use security audits** — `composer audit`, `npm audit`
- **Pin versions in production** — lock composer.lock and package-lock.json
- **Review new dependencies** — check for known vulnerabilities before adding

### Testing

- **Write security tests** — test access control, input validation, data privacy
- **Run penetration testing** before major releases (recommended)
- **Use static analysis tools** — consider Psalm for PHP

---

## Incident Response

If a vulnerability is discovered in production:

1. **Patch** — we release a fix immediately
2. **Notify** — we alert users and provide upgrade instructions
3. **Monitor** — we check for unauthorized access attempts
4. **Post-mortem** — we review how the vulnerability happened and prevent recurrence
5. **Transparency** — we publish a security advisory explaining the issue and fix

---

## Known Limitations & Out-of-Scope

The following are **not our responsibility**, but we appreciate responsibly disclosed reports:

- **Third-party dependencies** — report vulnerabilities to the library maintainers (npm, Composer, etc.)
- **Hosting infrastructure** — if deployed on your own server, security is your responsibility
- **Client-side bypasses** — e.g., disabling JavaScript validation (server validation is what matters)
- **Brute-force attacks on weak user passwords** — users must choose strong passwords
- **User-level access control** — e.g., if a user shares their login with someone else
- **Social engineering** — phishing, pretexting, etc.

---

## Security Resources

- **OWASP Top 10** — [owasp.org/Top10](https://owasp.org/Top10/)
- **Laravel Security** — [laravel.com/docs/security](https://laravel.com/docs/security)
- **HIPAA Compliance** — [hhs.gov/hipaa](https://www.hhs.gov/hipaa/) (if applicable)
- **GDPR Compliance** — [gdpr.eu](https://gdpr.eu/) (for EU users)

---

## Questions or Concerns?

If you have questions about security, privacy, or this policy:

📧 **Email:** `weslley.capelari@gmail.com`

---

## Changelog

**Last Updated:** 2026-04-29

- Initial release with coordinated disclosure policy
- Support for main + latest stable versions
- Clear criteria for vulnerability vs. bug
- 48-hour acknowledgment SLA
- Responsible disclosure with 30-day embargo

Thank you for helping us keep Agillus Health secure and users' health data private. 🔒
