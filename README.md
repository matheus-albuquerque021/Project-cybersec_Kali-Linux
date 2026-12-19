# Project Cybersec — Kali Linux Lab

US [English veersion](./README.md)

## Challenge description
Implement, document, and share a hands-on project using Kali Linux and the Medusa tool, together with vulnerable environments (Metasploitable2 and DVWA), to simulate brute-force attack scenarios and practice prevention measures.

## Environment
- VMs: Kali Linux (attacker) + Metasploitable2 (target)
- VirtualBox, host-only internal network

## Scenarios tested
- [`/medusa`](./medusa) — FTP brute-force
- [`/dvwa`](./dvwa) — Automated login attempts on a web form (DVWA)
- [`/smb`](./smb) — Password spraying + user enumeration via SMB

## Methodology
Custom wordlists, commands used, access validation, and mitigation recommendations.

## Mitigation recommendations
**FTP (Medusa brute-force):**
- Disable anonymous FTP access and default/weak credentials (e.g. msfadmin, admin, root with simple passwords).
- Enforce strong password policies (minimum length, complexity, no dictionary words).
- Implement account lockout after a limited number of failed login attempts.
- Replace plain FTP with SFTP/FTPS to encrypt credentials in transit.
- Monitor and alert on repeated authentication failures (fail2ban or equivalent).

**DVWA (web form brute-force):**
- Implement rate limiting and CAPTCHA on login forms.
- Use account lockout or exponential backoff after failed attempts.
- Enforce multi-factor authentication (MFA) where possible.
- Avoid exposing verbose error messages that reveal whether a username exists.

**SMB (password spraying / enumeration):**
- Disable SMBv1 and restrict anonymous enumeration (RestrictAnonymous policy).
- Enforce strong, unique passwords and avoid shared/default credentials across accounts.
- Monitor for multiple failed logins across many accounts in a short time (spraying pattern).
- Segment the network and restrict SMB access to only necessary hosts.

**General:**
- Apply the principle of least privilege to all accounts.
- Keep systems and services patched and up to date.
- Log and centrally monitor authentication attempts across all services.

## Author
Matheus Albuquerque
