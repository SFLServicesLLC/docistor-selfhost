# Installing Docistor on your own server

**Contents:** [You need](#you-need) · [What you pay for](#what-you-pay-for) ·
[Step 1: Get your license and keys](#step-1-get-your-license-and-keys) · [Step 2: Install](#step-2-install) ·
[Step 3: Check it and sign in](#step-3-check-it-and-sign-in) · [Using your own SQL Server](#using-your-own-sql-server) ·
[HTTPS and reverse proxies](#https-and-reverse-proxies) · [Settings reference](#settings-reference) ·
[Renewing](#renewing) · [Updating Docistor](#updating-docistor) · [Backups](#backups) ·
[Troubleshooting](#troubleshooting) · [Support](#support)

Docistor is a private document library with search and cited AI answers. This bundle runs it on your
own hardware with Docker. Your documents and database stay on your server.

## You need

- **A Linux server** (x86-64) with Docker Engine and the Compose plugin.
  - Recommended: 4 cores, 8 GB RAM and 50 GB disk, plus room for your documents. For more than about 10,000
    documents, plan for 12 GB RAM or more: search data is kept in memory, very roughly 1 GB for 20,000 average documents.
  - Windows Server with Docker (Linux containers) also works.
- **Your Docistor license file** (`docistor.lic`) from SFL Services (step 1).
- **Internet access during install** to pull the Docistor image from `ghcr.io/sflservicesllc/docistor` (no login needed) and to build the SQL Server image.
- **A way to sign in.** Either:
  - **SlingBuiltAuth:** SFL manages your users in its console. SFL sends you a client id and secret
    for your server.
  - **Your own provider:** Entra ID (Azure AD), Okta, Keycloak, Google Workspace or any OpenID
    Connect provider. You register an app there with the redirect URI
    `https://<your-docistor-host>/signin-oidc`.
- **A DNS name** for the server (for HTTPS). Internal names work too.
- **A database:** the bundle includes SQL Server 2022 (Express is free, up to 10 GB). Or use your own
  SQL Server (below).
- **Optional:** an xAI API key for AI answers (xAI's Grok is the only AI provider Docistor works with).
  Without one Docistor is search-only, and nothing but sign-in and virus-signature updates leaves your network.
- **Virus scanning** is included: the `clamav` service (ClamAV) scans every upload before Docistor
  reads it or lets anyone download it. It needs about 2 GB of the RAM above and reaches
  `database.clamav.net` for signature updates. On first start it takes a few minutes to download
  signatures; uploads made meanwhile show **Quarantined** and continue on their own once it's ready.

## What you pay for

- **Docistor:** a yearly license from SFL Services. Search and answers on your server aren't metered or
  billed by SFL, and Docistor doesn't report your usage to SFL.
- **AI answers (optional):** your own xAI account. xAI bills you directly for what you use.
- **SQL Server:** Express is free. Standard or Enterprise needs your own Microsoft licence.

## Step 1: Get your license and keys

| What | From | Goes in |
|---|---|---|
| License file, `docistor.lic` | SFL Services | `license/docistor.lic` |
| Sign-in client id and secret | SFL Services, or your own provider (below) | `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` in `.env` |
| AI key (optional) | xAI: [console.x.ai](https://console.x.ai) | `GROK_API_KEY` in `.env` |
| Database password | You make it up | `MSSQL_SA_PASSWORD` in `.env` |

**The license.** Ask SFL Services at [sales@docistor.com](mailto:sales@docistor.com) or through [docistor.com](https://docistor.com). Send:
- your company name, as it should appear on the license;
- the name people will use to reach Docistor, e.g. `docistor.example.com`;
- which sign-in you want: SlingBuiltAuth, or your own provider.

SFL sends back `docistor.lic`. It isn't secret in the way a password is, but it's yours: don't pass it on.

**Sign-in with SlingBuiltAuth.** SFL also sends a client id and secret for your server. Keep
`IDENTITY_MODE=SlingBuiltAuth` and the other sign-in settings as they are.

**Sign-in with your own provider.** Register a web application there with:
- redirect URI `https://<DOCISTOR_HOST>/signin-oidc`;
- sign-out redirect URI `https://<DOCISTOR_HOST>/signout-callback-oidc`.

Set `IDENTITY_MODE=Oidc`, `OIDC_AUTHORITY` to the provider's issuer address, and the client id and
secret it gives you. For **Microsoft Entra ID**:
1. **App registrations → New registration:** platform Web, with the redirect URI above.
2. **Certificates & secrets → New client secret:** copy the *Value*. It expires; note the date.
3. **App roles:** create `Docistor.Admin`, `Docistor.Editor` and `Docistor.Reader` for users and groups.
4. **Enterprise applications → your app → Users and groups:** give people one of those roles. Give
   yourself `Docistor.Admin`.
5. In `.env`:
   ```
   IDENTITY_MODE=Oidc
   OIDC_AUTHORITY=https://login.microsoftonline.com/<your-directory-id>/v2.0
   OIDC_CLIENT_ID=<application (client) id>
   OIDC_CLIENT_SECRET=<the secret's value>
   IDENTITY_ROLE_CLAIM=roles
   IDENTITY_ADMIN_VALUES=Docistor.Admin
   IDENTITY_EDITOR_VALUES=Docistor.Editor
   IDENTITY_READER_VALUES=Docistor.Reader
   ```

**The AI key.** It must be an xAI key; keys from other AI providers don't work. Sign in at
[console.x.ai](https://console.x.ai), add a payment method or credits, and create an API key. With a key
set, each question and the passages found for it are sent to xAI to write the answer. Leave `GROK_API_KEY` blank for search only. `GROK_MODEL` chooses the
xAI model; leave it as it is unless SFL tells you otherwise.

## Step 2: Install

```bash
sudo mkdir -p /opt/docistor && sudo chown "$USER" /opt/docistor
unzip docistor-<version>-selfhost.zip -d /opt/docistor && cd /opt/docistor
ls -a                                   # compose.yaml, .env.example, Caddyfile, INSTALL.md, sqlserver/, license/
cp .env.example .env && chmod 600 .env
nano .env                                # see the table below
cp ~/docistor.lic license/docistor.lic
sudo chown -R 1654:1654 license          # Docistor runs as user 1654 and keeps its license clock here
docker compose build                     # SQL Server 2022 + Full-Text Search, built here (a few minutes, once)
docker compose up -d                     # pulls Docistor; starts it, SQL Server, ClamAV and Caddy (HTTPS)
```

The zip unpacks its files straight into `/opt/docistor`. If `ls -a` shows a `selfhost` folder instead,
`cd` into it: every later command runs in the folder that holds `compose.yaml`.

**Settings to fill in** (the rest can stay as they are; `.env` explains each one):

| Setting | Value |
|---|---|
| `DOCISTOR_VERSION` | The version in the zip's name, so an update only happens when you choose |
| `DOCISTOR_HOST` | The name people use, without `https://` |
| `MSSQL_SA_PASSWORD` | A new password: 8 or more characters with upper, lower, digit and symbol. Don't use `;`, `$` or quotes |
| `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` | From step 1 |
| `GROK_API_KEY` | From step 1, or blank |
| `DOCISTOR_HTTP_PORT` | `127.0.0.1:8080`, unless your own proxy runs on another machine |
| `CADDY_TLS` | Blank for a public name. `internal` for a name only your network knows |
| `BACKUP_PATH` | A folder on another disk or a NAS (see Backups) |

Leave `DATABASE_CONNECTION` blank unless you use your own SQL Server.

If you already run a reverse proxy, remove `tls` from `COMPOSE_PROFILES` in `.env` and point the proxy
at port 8080. It must pass WebSockets and send `X-Forwarded-Proto`. Otherwise only ports 80 and 443
need to be reachable. See [HTTPS and reverse proxies](#https-and-reverse-proxies).

## Step 3: Check it and sign in

```bash
curl http://localhost:8080/healthz/ready
```

The first start takes a minute or so. It's working when the answer says `"status":"ready"`, or
`"status":"degraded"`, which means Docistor itself is working but the virus scanner or the license check
needs attention. `"status":"unready"` (HTTP 503) means it isn't ready yet. If a check is `false`, look at
`docker compose logs docistor`:

| Check | Usually means |
|---|---|
| `license` | `license/docistor.lic` is missing or expired, or the server's clock is wrong |
| `database` | The database is still starting, or the password or connection is wrong |
| `scanner` | ClamAV is still downloading signatures. Wait a few minutes |

Then open `https://<DOCISTOR_HOST>` and sign in.
- **SlingBuiltAuth:** your organization's administrator gives people the Docistor role Admin, Editor or
  Reader in the SlingBuilt console. Sign out and back in after a role changes.
- **Own provider:** people get roles from the claim values you set in `IDENTITY_*`.
- **"No access to Docistor"** means the sign-in worked but the account has no role yet.

Open **License** in the menu to see who it's licensed to and when it ends, then upload a document and
search for a word in it.

**Limits.** A new install allows 10 GB of documents, 5,000 documents, files up to `MAX_UPLOAD_MB` (50 MB unless you
change it), and 30 questions a minute per person. An Admin can change these, and how long question history and the
activity log are kept, under **Limits and retention**. The largest file there can't go above `MAX_UPLOAD_MB` (below).

**Large imports.** Uploading and reading are separate steps. **Documents** shows how many files are still being read and
how many can be searched; questions leave out the rest until then. Reading carries on after you close the page, at very
roughly 10 average documents a minute on 4 cores, so thousands of files can take hours.

### Using your own SQL Server

Instead of the bundled one, Docistor can use a SQL Server you already run: SQL Server 2016 or later on
Windows or Linux, Azure SQL Database, or Amazon RDS for SQL Server.
1. Create an empty database (e.g. `Docistor`) and a login that is `db_owner` in it. Docistor creates its
   tables on first start and updates them itself on every upgrade.
2. Install **Full-Text Search** on that server if you can (Azure SQL has it built in). Without it,
   keyword search falls back to simple word matching, which is slower and ranks less well. It must be
   installed before Docistor's first start; if added later, ask SFL for the script that creates the index.
3. In `.env`:
   - remove `sqlserver` from `COMPOSE_PROFILES` (e.g. `COMPOSE_PROFILES=tls`);
   - set `DATABASE_CONNECTION` to the full connection string, e.g.
     `Server=sql01.example.com;Database=Docistor;User Id=docistor;Password=...;Encrypt=True`;
   - back the database up **one** of two ways:
     - **SQL Agent jobs** (or a maintenance plan) on that server, as you do your other databases, and
       set `BACKUP_DATABASE=0`; or
     - **Docistor**: `BACKUP_DATABASE=1`, with `BACKUP_PATH` on a share that server can also write to
       and `BACKUP_SQL_FOLDER` set to that share as the server sees it (e.g. `\\nas\docistor`).
       The login needs `db_backupoperator` too.

     **Backups** in Docistor shows when the database was last backed up, whichever way, and warns
     if nothing has backed it up for two days.
4. `docker compose up -d`. Skip `docker compose build` (it only builds the bundled SQL Server).

To restore this database, see [Restoring](#restoring).

The Docistor container must reach the server on its port (1433 by default).

## HTTPS and reverse proxies

**Bundled HTTPS (Caddy, the default).** With `tls` in `COMPOSE_PROFILES`, Caddy listens on ports 80 and
443 and passes requests to Docistor.
- **Public name:** point the DNS name at the server, make sure ports 80 and 443 reach it from the
  internet, and leave `CADDY_TLS` blank. Caddy gets and renews a public certificate on its own.
- **Internal name:** set `CADDY_TLS=internal`. Caddy signs a certificate with its own certificate
  authority, so browsers show a warning until that authority's root certificate is trusted on each
  client. Copy the root certificate out of the Caddy container:
  ```bash
  docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./docistor-caddy-root.crt
  ```
  Install it as a trusted root on the clients that use Docistor. It's valid for about 10 years.
- **Your own certificate:**
  1. Put the certificate (PEM, with any intermediate certificates after it) and its key in a `certs`
     folder next to `compose.yaml`.
  2. Create `compose.override.yaml` next to it:
     ```yaml
     services:
       caddy:
         volumes:
           - ./certs:/certs:ro
     ```
  3. In `Caddyfile`, replace the line `{$CADDY_TLS_LINE}` with
     `tls /certs/<certificate>.pem /certs/<key>.pem`.
  4. Run `docker compose up -d --force-recreate caddy`. Run it again whenever you renew the certificate.

**Your own reverse proxy.** Remove `tls` from `COMPOSE_PROFILES` and forward to
`http://<server>:<DOCISTOR_HTTP_PORT>` (8080 by default). The proxy must:
- serve HTTPS to users, because sign-in redirects use `https://`;
- send `X-Forwarded-Proto: https` (and, if it changes the host name, `X-Forwarded-Host`);
- pass WebSockets, which the pages use for live updates;
- allow request bodies at least as large as `MAX_UPLOAD_MB`.

**Close port 8080.** `compose.yaml` publishes Docistor's port 8080 on the server even when Caddy is in
front, and anyone who can reach it can connect over plain HTTP. Set `DOCISTOR_HTTP_PORT=127.0.0.1:8080`
in `.env` so only the server itself can use it. Caddy still reaches Docistor inside Docker, and so does a
proxy on the same server. If your proxy is on another machine, leave it as `8080` and let only that
machine through the firewall. Docker can bypass `ufw` rules, so check from another computer.

## Settings reference

All settings live in `.env`, next to `compose.yaml`. After changing `.env`, apply it with
`docker compose up -d`.

| Setting | Default | Meaning |
|---|---|---|
| `COMPOSE_PROFILES` | `sqlserver,tls` | Which optional services run. `sqlserver`: the bundled SQL Server; remove it to use your own (`DATABASE_CONNECTION`). `tls`: Caddy for HTTPS; remove it behind your own proxy |
| `DOCISTOR_IMAGE` | `ghcr.io/sflservicesllc/docistor` | The Docistor image. Public; no login needed |
| `DOCISTOR_VERSION` | `latest` | Image tag. Pin a version (e.g. the one in the zip's name) in production |
| `DOCISTOR_HOST` | `docistor.example.com` | The name people use, without `https://`. Used by Caddy |
| `CADDY_TLS` | blank | Blank: public certificate. `internal`: Caddy's own certificate authority |
| `DOCISTOR_HTTP_PORT` | `8080` | Host port for Docistor's plain HTTP port. `127.0.0.1:8080`: this server only |
| `MSSQL_SA_PASSWORD` | blank | Password for the bundled SQL Server. 8 or more characters with upper case, lower case, digit and symbol. Don't use `;`, `$` or quotes. Required with the bundled SQL Server |
| `MSSQL_PID` | `Express` | Edition of the bundled SQL Server. Standard or Enterprise needs your own SQL Server licence |
| `DATABASE_CONNECTION` | blank | Full connection string for your own SQL Server. Blank: use the bundled one |
| `IDENTITY_MODE` | `SlingBuiltAuth` | `SlingBuiltAuth` (SFL manages your users) or `Oidc` (your own provider) |
| `OIDC_AUTHORITY` | `https://auth.slingbuilt.com` | Issuer address of the sign-in provider. Required |
| `OIDC_CLIENT_ID` | blank | Sign-in client id. Required |
| `OIDC_CLIENT_SECRET` | blank | Sign-in client secret. Required |
| `OIDC_CONSOLE_URL` | `https://app.slingbuilt.com` | Address of the SlingBuilt console. Leave it as it is with SlingBuiltAuth |
| `IDENTITY_ROLE_CLAIM` | `roles` | `Oidc` only: the claim that holds groups or app roles |
| `IDENTITY_ADMIN_VALUES` | `Admin` | `Oidc` only: claim values that mean Admin (comma-separated) |
| `IDENTITY_EDITOR_VALUES` | `Editor` | `Oidc` only: claim values that mean Editor |
| `IDENTITY_READER_VALUES` | `Reader` | `Oidc` only: claim values that mean Reader |
| `GROK_API_KEY` | blank | API key for AI answers. Blank: search only |
| `GROK_MODEL` | set in `.env.example` | AI model used for answers |
| `MAX_UPLOAD_MB` | `50` | The most **Largest file** on **Limits and retention** can be set to, in MB, up to 500. Also sets the virus scanner's size limit. Until an Admin saves **Largest file**, it follows this. To allow bigger files, raise this and run `docker compose up -d` |
| `SCANNING_MODE` | `ClamAv` | `ClamAv`: scan every upload. `Off`: no scanning (not recommended) |
| `BACKUP_ENABLED` | `1` | Nightly backups on (`1`) or off (`0`) |
| `BACKUP_PATH` | `backups` | Where backups go: a Docker volume named `backups`, or a folder on the server such as `/mnt/nas/docistor` |
| `BACKUP_DATABASE` | `1` | Also back up the database. Keep `1` with the bundled SQL Server |
| `BACKUP_SQL_FOLDER` | `/backups` | The backup folder as SQL Server sees it |
| `BACKUP_HOUR` | `2` | Hour the nightly backup starts, 0–23, in the Docistor container's local time |
| `BACKUP_KEEP_DAYS` | `30` | Days to keep backups |

Backup settings changed on the **Backups** page in Docistor are saved in the database and take
precedence over `.env`. After saving them there, change them there.

## Renewing

Your license runs for a year:
- **30 days before it ends:** Admins see a reminder.
- **After it ends:** everyone sees a red banner for 14 days.
- **After that:** Docistor locks until a renewed license is installed. Nothing is deleted.

To install a renewal, an Admin opens **License** in the menu and uploads the new file. You can also
copy it over `license/docistor.lic`; it's picked up within a minute, with no restart.

Keep the server's clock correct (NTP). Docistor locks if the clock goes back past a date it has
already seen.

## Updating Docistor

1. SFL Services emails you when a new version is out, with what changed and a new install zip if the
   bundle changed. If there's a new zip, compare the new `compose.yaml`, `.env.example` and `Caddyfile` with yours and copy any
   new settings into `.env`. Keep your `.env` and `license/` folder.
2. Make sure last night's backup succeeded (**Backups** in Docistor), or run one now there.
3. Set `DOCISTOR_VERSION` in `.env` to the new version, then:
   ```bash
   cd /opt/docistor
   docker compose pull docistor clamav caddy
   docker compose build --pull          # bundled SQL Server only: picks up SQL Server security fixes
   docker compose up -d
   ```
4. Check it:
   ```bash
   curl http://localhost:8080/healthz/ready
   docker compose logs --tail 50 docistor
   ```
   The database schema updates itself on start. Then sign in, open a document and search.

Docistor doesn't support going back to an older version after the database has been updated. To undo
an update, reinstall the old version and restore the backup taken before the update (see
[Restoring](#restoring)).

To update the base images between Docistor releases, run `docker compose pull` and
`docker compose build --pull`, then `docker compose up -d`.

## Backups

Docistor backs itself up every night (at `BACKUP_HOUR`, 2 a.m. by default, in the Docistor container's
local time, which is UTC unless a time zone is set) into `BACKUP_PATH`:
- `docistor-files-<date>.tar.gz`: every uploaded file, the encryption keys, the license and your logo. Docistor
  reads each archive back and checks every file against its fingerprint before calling it done.
- `docistor-db-<date>.bak`: the database (`BACKUP_DATABASE=1`), checked by SQL Server. Keep this on
  with the bundled SQL Server: it's Express, which has no SQL Agent to schedule backups. With your own
  SQL Server, use this or SQL Agent jobs there (see "Using your own SQL Server").
- Kept for `BACKUP_KEEP_DAYS` days, then deleted.

`BACKUP_PATH` is a Docker volume (`docistor_backups`) by default. **Point it at another disk or a NAS
share** mounted on the server (e.g. `BACKUP_PATH=/mnt/nas/docistor`) so a failed disk doesn't take the
backups with it. An Admin can change the settings, see each night's result, run one now, and add a
copy to Amazon S3 or S3-compatible storage (Backblaze B2, Wasabi, Cloudflare R2, Synology C2, MinIO)
under **Backups** in Docistor.

Also keep a copy of `.env` (it isn't in the backups: it holds your passwords).

### Restoring

Restore onto a fresh install of the **same Docistor version** as the backup, in `/opt/docistor` with your
saved `.env`. Use your `BACKUP_PATH` in place of `docistor_backups` if you changed it, and the dates of
your newest backup. If the backups are only in S3-compatible storage, download them into `BACKUP_PATH`
first.

The file archive is named `docistor-files-<date>.tar.gz`, where `<date>` is the UTC date and time, e.g.
`docistor-files-20261216-070000.tar.gz`. List what you have:
```bash
docker run --rm -v docistor_backups:/backups docker.io/library/alpine ls -l /backups
```

1. Start the fresh install once so the volumes and database exist, then stop Docistor:
   ```bash
   docker compose up -d
   docker compose stop docistor
   ```
2. Restore the files, keys, license and logo:
   ```bash
   docker run --rm -v docistor_files:/data/files -v docistor_keys:/data/keys -v docistor_branding:/data/branding \
     -v "$PWD/license":/data/license -v docistor_backups:/backups docker.io/library/alpine sh -c 'cd /tmp \
     && tar -xzf /backups/docistor-files-<date>.tar.gz && for d in files keys license branding; do \
     if [ -d $d ]; then cp -a $d/. /data/$d/; fi; done && chown -R 1654:1654 /data'
   ```
3. Restore the database.
   - **Bundled SQL Server** (the container already knows its password):
     ```bash
     docker compose exec sqlserver bash -c '/opt/mssql-tools18/bin/sqlcmd -C -b -S localhost -U sa \
      -P "$MSSQL_SA_PASSWORD" -Q "RESTORE DATABASE Docistor FROM DISK = N'"'/backups/docistor-db-<date>.bak'"' WITH REPLACE"'
     ```
   - **Your own SQL Server:** restore `docistor-db-<date>.bak` with your usual tools (for example SQL
     Server Management Studio), with `REPLACE`, over the database named in `DATABASE_CONNECTION`
     (`Database=...`). It can have any name; `Docistor` is only the example. If SQL Agent backs up that
     database, restore its newest full backup instead, from the same night as the file archive.
4. Start Docistor and check it:
   ```bash
   docker compose up -d
   curl http://localhost:8080/healthz/ready
   ```

Restore the file archive and the database from the same night. Documents uploaded after the archive
was made still appear in lists and search, but their download fails until they are uploaded again.

If the encryption keys (`keys/`) aren't restored, people are signed out and the saved secret for the
S3-compatible backup copy has to be entered again on the **Backups** page.

Test a restore on another machine at least once.

## Troubleshooting

Start with the container status and logs:
```bash
docker compose ps
docker compose logs --tail 100 docistor
curl -s http://localhost:8080/healthz/ready
```

| Symptom | What to check |
|---|---|
| `docker compose up` stops with `Set OIDC_AUTHORITY in .env` (or `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`) | The value is blank in `.env`. Fill it in from step 1 |
| `docker compose up` stops with `Set DOCISTOR_HOST in .env for the tls profile` | Set `DOCISTOR_HOST`, or remove `tls` from `COMPOSE_PROFILES` if you use your own proxy |
| `No database: set DATABASE_CONNECTION ... or MSSQL_SA_PASSWORD` in the Docistor log | Neither is set in `.env` |
| The SQL Server container keeps restarting or never gets healthy | The password doesn't meet SQL Server's rules, or the server has too little memory. See `docker compose logs sqlserver` |
| `database` check is `false` | Wait for the first start to finish. With your own SQL Server, check the connection string, the login, and that the server is reachable on port 1433 from the Docistor container |
| `scanner` check is `false` | ClamAV is still downloading signatures (a few minutes on first start), or can't reach `database.clamav.net`. Uploads wait in **Quarantined** until it's back. See `docker compose logs clamav` |
| `license` check is `false`, or pages show "Docistor is locked" | `license/docistor.lic` is missing, invalid or expired, or the server clock is wrong or was set back. See [Renewing](#renewing) |
| Docistor can't save its license clock (warning in the log) | Run `sudo chown -R 1654:1654 license` in the install folder |
| The browser shows a certificate warning | With `CADDY_TLS=internal`, install Caddy's root certificate on the client. With a public name, check DNS and that ports 80 and 443 are reachable. See `docker compose logs caddy` |
| Sign-in fails or loops back to the sign-in page | The redirect URI at the provider must be exactly `https://<DOCISTOR_HOST>/signin-oidc`. Behind your own proxy, check it sends `X-Forwarded-Proto: https`. Check that the client secret hasn't expired |
| "No access to Docistor" after signing in | Sign-in worked, but the account has no Docistor role yet. Give it Admin, Editor or Reader, then sign out and back in |
| "This Docistor server belongs to another company" | The sign-in worked, but with a company other than the one on the license. Click **Choose a different company**. If that doesn't ask, the account has this server turned on for one company only, and it's not the licensed one: ask SFL to check it |
| No AI answers | `GROK_API_KEY` is blank or not valid. Search still works |
| The nightly backup failed | **Backups** in Docistor lists the reason. Check that `BACKUP_PATH` exists and is writable, and has free space |

## Support

Quote your license id (shown under **License**) to SFL Services at
[sales@docistor.com](mailto:sales@docistor.com) or through [docistor.com](https://docistor.com).
