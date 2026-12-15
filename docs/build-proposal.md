# Fabwords Next — build proposal

Date: 2026-12-14. Based on a read of the old Fabwords code (`../Fabwords`).

## 1. Summary

- **Encrypt everything in the browser.** The server and the database only ever hold one encrypted blob. A stolen database, backup or server process gives up nothing without your master password.
- **Stack:** .NET 10 minimal API + SQLite file + one vanilla TypeScript page built with Vite. One container, no database container, almost no dependencies.
- **Migration:** a one-off local tool decrypts the old database. The new app's import screen re-encrypts the data in the browser. After that, retire everything old: Azure, FTP, SendGrid key, old `.db` copies.
- **Before building:** Vaultwarden is the alternative to weigh. See §7.

## 2. What the old app does, and what has to go

```
browser ──login + "hashcode"──▶ Azure App Service (.NET Core 2.2, Razor Pages)
                                  │  hashcode kept in server session
                                  │  decrypts on the server, renders plaintext HTML
                                  ▼
                               SQLite: Passwords(Id, Name, User, Password*, DependsOnIds,
                                                 CryptedComment, LastUpdated)      * only this is encrypted
DataSync (pre-build step) ──FTP──▶ copies the live .db to the dev machine
```

| Problem | Where | Consequence |
|---|---|---|
| SendGrid API key hard-coded | `Fabwords.Web/Pages/Login.cshtml.cs` | **Revoke it now**, whatever else happens. |
| Login password hard-coded, one character | same file | The login screen protects nothing; only the hashcode does. |
| Hashcode (master key) logged and emailed on a failed login | same file, and `pass=` in `FabwordBusiness.Encrypt/Decrypt` | Your master key, or a near typo of it, sits in `mylog.txt` (2 matching lines) and possibly in your inbox. |
| PBKDF2-SHA1, 1,000 iterations, **fixed public salt**, IV derived from the key | `FabwordBusiness.cs` | One IV for every entry, no integrity check, and brute-forcing it is cheap. The salt comes from a widely copied code snippet. |
| Only `Password` is encrypted | model | `Name`, `User`, `DependsOnIds` and `CryptedComment` (plaintext despite its name) are readable in every copy of the database. |
| The server decrypts | `Details.cshtml.cs` | Anyone with the server sees everything. |
| `UseDeveloperExceptionPage` in production | `Startup.cs` | Stack traces leak to visitors. |
| No rate limit or lockout; an email on every login page GET | `Login.cshtml.cs` | Unlimited guessing; anyone can flood your mailbox. |
| .NET Core 2.2 | csproj | End of life since December 2019. |

What to keep: the features. A searchable list of name and user, a detail view with copy buttons, comments, linked accounts (`DependsOnIds`), Ctrl+S to save.

## 3. Target architecture

```
 browser (only place plaintext exists)
   master password ──PBKDF2-SHA256 600k──▶ masterKey ──HKDF──┬─▶ encKey  (AES-256-GCM, never leaves the browser)
                                                           └─▶ authKey (sent at login, like a password)
        │ HTTPS
        ▼
 FabHost Caddy ── web ──▶ fabwords (expose 8080, mem_limit)
                              │
                              ▼
                        /data/fabwords.db  (SQLite, named volume, mounted by this container only)
                        holds: auth hash, TOTP secret, encrypted vault blob + history
```

**There is no database container at all.** The database is a file inside the app's own volume, so the question of keeping it off `web` doesn't arise.

### Crypto (WebCrypto only, no library)

| Step | Choice |
|---|---|
| Key derivation | PBKDF2-HMAC-SHA256, 600,000 iterations (the OWASP figure), random 16-byte salt stored on the server |
| Key split | HKDF-SHA256 → `encKey` and `authKey`; the server never sees `encKey` |
| Vault | The whole vault as one JSON document, AES-256-GCM, a **fresh random 12-byte IV per save** |
| Server-side auth | It stores a hash of `authKey` (ASP.NET `PasswordHasher`), never `authKey` itself |
| Second factor | TOTP (an authenticator app), plus printed recovery codes |

One blob rather than one row per entry: a few hundred entries is around 100 KB. It hides even the site names and the entry count, search runs on decrypted data in memory, and changing the master password is just re-encrypt and save.

Argon2id would be stronger than PBKDF2 against a stolen blob, but it needs a WASM library on the security-critical path. PBKDF2 with a long passphrase (5–6 random words) is the lighter choice.

**Lose the master password and the data is gone.** That's by design. Keep it written down somewhere physically safe, plus an encrypted export offline.

### Backend — .NET 10 (LTS)

| Endpoint | Purpose |
|---|---|
| `GET /api/prelogin` | Returns the salt and iteration count |
| `POST /api/login` | `authKey` + TOTP → session cookie |
| `GET /api/vault` | `{ version, iv, ciphertext }` |
| `PUT /api/vault` | `If-Match: version`; 409 if another device saved first |
| `POST /api/logout` | |
| `GET /health` | Liveness, no database access |

- SQLite through `Microsoft.Data.Sqlite`, no EF: two tables, `account` (one row) and `vault`. Keep the last ~30 vault versions to undo a bad save or corruption.
- Cookie: `HttpOnly`, `Secure`, `SameSite=Strict`, host-only, 15-minute idle timeout. CSRF is covered by `SameSite=Strict` plus a required custom header on every unsafe request.
- The built-in rate limiter on login, and a lockout with backoff after repeated failures.
- An alert email on a **successful** login (Resend over HTTPS, key in an environment variable), never containing what was typed.
- Response headers: a strict CSP (`default-src 'self'`, no inline script, no third-party anything), `frame-ancestors 'none'`, `Referrer-Policy: no-referrer`. Caddy already handles HSTS and TLS.
- Logging: `ILogger` to the console, never request bodies. The server holds nothing secret worth logging anyway.

### Front end — vanilla TypeScript + Vite, no framework

Every npm package can read the decrypted vault, so the dependency count is the attack surface. Use no runtime dependencies: plain TypeScript, the WebCrypto API and the Clipboard API.

Screens: unlock, list with search, detail/edit, password generator (`crypto.getRandomValues`), import, settings (change master password, export).

Behaviour:
- Auto-lock after 5 minutes idle, which drops the keys from memory.
- Clear the clipboard 30 seconds after a copy (best effort).
- Never write anything to `localStorage`.

### Hosting (FabHost contract, same as Bastion)

- One service, `expose: 8080`, joins `web`, `mem_limit`, logging `max-size: 10m` / `max-file: 3`, built `linux/amd64` on the dev machine.
- A `sites/fabwords.caddy` block in FabHost.
- Backups: a nightly copy of `fabwords.db` to the Storage Box. It's encrypted, so off-site is safe. Test a restore once.

## 4. The limit of a web app

The browser runs whatever JavaScript the server sends. Root on the VM or a hacked Caddy can serve a page that captures the master password on your next unlock. Nothing in this design prevents that. It only protects data at rest and the server process. It's the price of "on the internet, from any browser". §7 is the way around it.

## 5. Migration

```
old .db ──▶ tools/Migrate (local console, .NET 10) ──▶ export.json ──▶ new app's Import screen ──▶ encrypted PUT
              prompts for the old hashcode                  (plaintext,       (encrypts in the
              fails loudly on any bad row                    short-lived)      browser)
```

1. **Freeze the source.** Is the Azure app still live? If so, pull its database one last time and stop the app, so nothing changes after export. The newest local copy is `fabword_database_2025_01_01.db`; the one in `Fabwords.Web/Database` is empty.
2. **Decrypt with the old scheme exactly:** `Rfc2898DeriveBytes.Pbkdf2(hashcode, <old fixed salt>, 1000, SHA1, 48)`, key = bytes 0–31, IV = bytes 32–47, AES-CBC, plaintext decoded as **UTF-16LE** (`Encoding.Unicode`). The old constructor is obsolete in .NET 10; this static call returns the same bytes.
3. **Report, don't swallow.** The old code turned failures into a magic string. The tool must list every row that throws, any that decrypts to text that isn't valid UTF-16, and any that literally contain `ERROR WHILE ENCRYPTING`.
4. **Map fields:** `Name`, `User`, password, `CryptedComment` → `notes`, `DependsOnIds` → links rewritten to the new ids, `LastUpdated` read as Paris local time → UTC.
5. **Import and verify** in the new app: the entry count matches, and spot-check a few entries with accents. Then delete `export.json`. Run all of this on a BitLocker-encrypted disk, because an SSD can't reliably erase a file.

## 6. After migration

- [ ] Choose a **new** master password. The old hashcode has been in logs and maybe emails.
- [ ] Change the passwords that matter most (email, bank, anything with recovery powers). Their weakly encrypted copies lived on Azure, FTP and this disk for years.
- [ ] Revoke the SendGrid key, and delete the Azure App Service and its FTP credentials.
- [ ] Delete the old `.db` files, `mylog.txt`, `ftpPassword.txt` and the Fabwords alert emails in your inbox.

## 7. The alternative to weigh: Vaultwarden

A self-hosted server compatible with Bitwarden (Rust, ~30 MB RAM, SQLite), with sign-up disabled.

Gains over the homemade build:
- Audited clients: browser extension and mobile apps, with autofill.
- The extension and the apps ship their own code, which closes the §4 hole.
- Phishing resistance, because autofill matches the domain.

Costs:
- It's not yours to build.
- One more image to keep updated.
- Migration ends in a Bitwarden CSV import instead of §5's import screen.

All three gains need the extension. In Vaultwarden's own web page, §4 and phishing are exactly what they are for your app.

**My pick:** Vaultwarden if you'll use the extension on your own computer. Otherwise build your own, and §3 is the design I'd ship.

## 8. Open questions

- Is the Azure app still running, and does it hold changes made after 2025-01-01?
- Decided: desktop browser only, no phone, and no autofill on other sites. Open: the extension on your own computer for its protection against planted code and phishing, or a plain web page everywhere?
- TOTP or a passkey for the second factor? A passkey is stronger but adds WebAuthn code; TOTP is about 40 lines.
