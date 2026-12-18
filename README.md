# Fabwords

## Description

My personal password manager, replacing the old homemade Fabwords: a locked-down [Vaultwarden](https://github.com/dani-garcia/vaultwarden) (Bitwarden-compatible) for one user, at https://fabwords.fabsterstudio.dev.

`docker-compose.yml` is the whole project. It runs on the shared VM behind FabHost's Caddy (`sites/fabwords.caddy`); FabHost's README has the setup, deploy, update and backup commands. Failed logins are banned by FabHost's fail2ban.

## Key characteristics

- Secure: the database holds extremely sensitive information, and every part of the project must take that into account.
  - One account only. There is no sign-up endpoint.
  - The database joins its own internal network only, never `web`, and publishes no port.
  - The app does its own authentication on every request. It never relies on Caddy for it, because a neighbouring container on `web` can reach the app without going through Caddy.
- Simple: UI, DB, code, hosting, everything should be as simple as possible. Nothing overcomplicated.
- Lightweight: no unnecessary packages, heavy files or tools.
- Private: the website is for one specific person only. No other users will be created.

## Notes

- Vaultwarden over a homemade app: reviewed code and fast fixes beat hidden code that only I read.
- Encryption happens in the browser. The server stores only encrypted items, notes and custom fields included; it sees only the type, dates and counts.
- Argon2id key derivation, a long random passphrase as master password, TOTP 2FA. Chrome saves the username only.
- Dependencies (phone, email…) go in the description field, as it allows search. No organizations, collections or emergency access: they add RSA, which a future quantum computer could break.
- Locked down: sign-ups, invitations, Sends and hints off, admin page disabled (`ADMIN_TOKEN` unset), updated on every release.
- UI tweaks live in `user.vaultwarden.scss.hbs`, appended to Vaultwarden's own CSS. Its selectors target Bitwarden's markup, so check the vault list after each update.
- The exposed-passwords report is safe: only 5 characters of a SHA-1 hash leave the browser.

`docs/build-proposal.md` is the analysis that led here; its homemade design was not built.
