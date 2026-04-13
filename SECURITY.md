# Security Policy

## Supported Versions

| Version | Supported |
|---------|-----------|
| 1.x     | Yes       |

## Reporting a Vulnerability

If you discover a security vulnerability in this workflow or related documentation, please **do not open a public GitHub issue**.

Instead, report it via:
- GitHub Security Advisories (preferred): use the "Report a vulnerability" button on this repository
- Email: include `[SECURITY]` in the subject line

Please include:
- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested remediation (if known)

You will receive a response within 48 hours.

## Security Scope

This repository contains:
- An n8n workflow that interacts with Microsoft Graph API
- Configuration files with placeholder group/license IDs (not real credentials)
- Documentation

**The following are in scope for vulnerability reports:**
- Logic flaws in validation or RBAC mapping that could lead to privilege escalation
- Insecure handling of tokens or secrets in workflow nodes
- Bypass of input validation leading to injection
- Incorrect permission scoping recommendations

**Out of scope:**
- Microsoft Entra ID or Graph API vulnerabilities (report to Microsoft MSRC)
- n8n platform vulnerabilities (report to n8n)
