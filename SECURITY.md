# Security Policy

## Reporting a vulnerability

If you discover a security vulnerability in EnvShift Dashboard, please report it privately rather than opening a public issue.

**Contact:** security@envshiftlabs.com

Please include:
- A description of the vulnerability
- Steps to reproduce
- Potential impact
- Any suggested fixes if you have them

We'll acknowledge receipt within a few business days and keep you updated as we investigate.

## Source code review

EnvShift Dashboard is proprietary software. However, we make the source code available to security researchers on request for review purposes. If you'd like to audit the code, contact security@envshiftlabs.com with a brief description of your intent.

## Scope

In scope for security reports:
- XSS vulnerabilities in the extension UI
- Data leakage or unintended network requests
- License validation bypass
- Any behavior that contradicts our privacy policy claims

Out of scope:
- Vulnerabilities in third-party applications launched via protocol handlers
- Issues with services you connect to through the extension
- Chrome browser vulnerabilities

## Privacy claims

Our privacy policy states that the extension makes no outbound requests except periodic license validation directly between your browser and Gumroad. If you find evidence that contradicts this, that is a high-priority report.

Privacy policy: https://envshiftlabs.com/envshift/privacy.html