# Docistor: install on your own server

Docistor is a private document library with search and cited AI answers. This repository holds
everything needed to run it on your own hardware with Docker. Your documents and database stay on
your server.

**Full instructions: [INSTALL.md](INSTALL.md)**. It covers requirements, getting your license and
sign-in keys, installing, HTTPS, updating, backups and troubleshooting.

## Download

- **Install bundle:** the latest `docistor-<version>-selfhost.zip` from
  [Releases](https://github.com/SFLServicesLLC/docistor-selfhost/releases). It holds the same files as
  this repository.
- **Docistor image:** `ghcr.io/sflservicesllc/docistor`, public, no login needed. `docker compose`
  downloads it for you during the install.

## In short

1. Get your license file (`docistor.lic`) and sign-in keys from SFL Services at
   [sales@docistor.com](mailto:sales@docistor.com) or [docistor.com](https://docistor.com).
2. On a Linux server with Docker Engine and the Compose plugin:
   ```bash
   unzip docistor-<version>-selfhost.zip -d /opt/docistor && cd /opt/docistor
   cp .env.example .env && chmod 600 .env && nano .env
   cp ~/docistor.lic license/docistor.lic && sudo chown -R 1654:1654 license
   docker compose build && docker compose up -d
   curl http://localhost:8080/healthz/ready
   ```
3. Read [INSTALL.md](INSTALL.md) before you start: the settings in `.env` matter.

## What's here

| File | What it is |
|---|---|
| `INSTALL.md` | The install guide |
| `compose.yaml` | Docistor, SQL Server, ClamAV virus scanning and Caddy (HTTPS) |
| `.env.example` | Your settings: copy it to `.env` |
| `Caddyfile` | HTTPS settings |
| `sqlserver/` | Builds SQL Server 2022 with Full-Text Search |
| `license/` | Where your `docistor.lic` goes |

## License

Docistor is commercial software from SFL Services LLC. Running it needs a paid license; these install
files are provided for licensed customers. Questions: [sales@docistor.com](mailto:sales@docistor.com).
