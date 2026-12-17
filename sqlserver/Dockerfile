# SQL Server 2022 for Linux plus Full-Text Search, which Docistor's keyword search uses
# (the stock image has no FTS; without it search falls back to slower LIKE matching).
#
#   Built on the customer's server by compose.yaml (never published: it is Microsoft's image).
#
# The edition comes from MSSQL_PID at run time (.env): Express is free (10 GB per
# database); Standard or Enterprise need the customer's own SQL Server licence.
FROM mcr.microsoft.com/mssql/server:2022-latest
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl gnupg ca-certificates \
 && curl -fsSL https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor -o /etc/apt/trusted.gpg.d/microsoft.gpg \
 && curl -fsSL https://packages.microsoft.com/config/ubuntu/22.04/mssql-server-2022.list -o /etc/apt/sources.list.d/mssql-server-2022.list \
 && apt-get update \
 && apt-get install -y --no-install-recommends mssql-server-fts \
 && apt-get clean && rm -rf /var/lib/apt/lists/* \
 && mkdir -p /backups && chmod 1777 /backups
USER mssql
