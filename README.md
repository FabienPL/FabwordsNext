# Fabwords Secure Version

## Description

Fabwords is a personal password manager that only I use, reachable over the internet.
This is the updated and more secure version of the old Fabwords.
Hosted on the shared Fabsterstudio VM, behind FabHost's Caddy.

## Key characteristics

- Secure: the database holds extremely sensitive information, and every part of the project must take that into account.
  - One account only. There is no sign-up endpoint.
  - The database joins its own internal network only, never `web`, and publishes no port.
  - The app does its own authentication on every request. It never relies on Caddy for it, because a neighbouring container on `web` can reach the app without going through Caddy.
- Simple: UI, DB, code, hosting, everything should be as simple as possible. Nothing overcomplicated.
- Lightweight: no unnecessary packages, heavy files or tools.
- Private: the website is for one specific person only. No other users will be created.

## Notes

- Vaultwarden (Bitwarden-compatible) over a homemade app: reviewed code and fast fixes beat hidden code that only I read.
- Encryption happens in the browser. The server stores only encrypted items, notes and custom fields included; it sees only the type, dates and counts.
- Key derivation: Argon2id, with a long random passphrase as master password. Chrome saves the username only, never the master password.
- Two-factor authentication: TOTP (Microsoft or Google Authenticator).
- Dependencies (phone, email…) go in a custom text field and are found by search. No organizations or collections, and no emergency access: they add RSA, which a future quantum computer could break.
- Bitwarden extension on my own computer (no code from the server, phishing check); the web vault elsewhere.
- The exposed-passwords report is safe: only 5 characters of a SHA-1 hash leave the browser.
- Locked down: sign-ups off, admin page disabled (`ADMIN_TOKEN` unset), updated on every release.
- Vault timeout short with "Lock", never "Never". PIN unlock only with the master password required on browser restart.
- Migration: decrypt the old DB locally and import it as Bitwarden JSON. Then revoke the SendGrid key, change the important passwords and delete the old copies.
