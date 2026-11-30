# RELECOV Platform

<!-- BEGIN BU-ISCIII APPLICATION: overview -->
Integrated RELECOV metadata, validation, submission, LIMS, and visualization platform.

RELECOV is the Spanish network for genomic surveillance of SARS-CoV-2,
coordinated by the Reference Laboratory for Respiratory Viruses of the
National Microbiology Center at the Instituto de Salud Carlos III. This web
platform centralizes processed genomic data and associated metadata, validates
laboratory and bioinformatic submissions, supports controlled data access and
public-repository submission workflows, and presents surveillance metrics and
variant visualizations.

The application works with [iSkyLIMS](https://github.com/BU-ISCIII/iSkyLIMS)
for laboratory and sample-tracking workflows and with Nextstrain for genomic
epidemiology visualization. User, administrator, metadata, API, dashboard, and
Nextstrain guides are available in the
[application documentation](docs/markdown_files/index.md). For defects and
support requests, open an issue in the
[RELECOV Platform repository](https://github.com/BU-ISCIII/relecov-platform/issues).

## Infrastructure overview

Apache is the public entry point for the integrated deployment and routes each
configured DNS name to its internal service. The Django applications retain
separate databases and persistent document/static storage. Nextstrain reads
datasets from its own persistent volume. Production databases may be external;
the local test deployment creates the two MySQL services shown below.

```mermaid
flowchart LR
    users[Network users and administrators] --> apache[Apache reverse proxy]

    apache --> platform[RELECOV Platform<br/>Django and Gunicorn]
    apache --> iskylims[iSkyLIMS<br/>Django and Gunicorn]
    apache --> nextstrain[Nextstrain<br/>Auspice]

    platform --> platform_db[(RELECOV database)]
    platform --> platform_assets[(Documents and static files)]
    platform -->|REST integration| iskylims

    iskylims --> iskylims_db[(iSkyLIMS database)]
    iskylims --> iskylims_assets[(Documents and static files)]

    nextstrain --> datasets[(Nextstrain datasets)]

    apache --> apache_logs[(Apache logs)]
```
<!-- END BU-ISCIII APPLICATION: overview -->

- [Get the code (required)](#get-the-code-required)
- [Choose your path](#choose-your-path)
- [Minimum requirements](#minimum-requirements)
- [Docker deployment](#docker-deployment)
  - [Local test stack](#local-test-stack)
  - [Production container](#production-container)
  - [Manage containers after installation](#manage-containers-after-installation)
  - [Upgrade docker deployment](#upgrade-docker-deployment)
- [Bare-metal deployment (Ubuntu/CentOS)](#bare-metal-deployment-ubuntucentos)
- [Common operations (Docker + bare-metal)](#common-operations-docker--bare-metal)
- [Final configuration steps](#final-configuration-steps)
- [Developer notes](#developer-notes)
- [Application documentation](#application-documentation)

## Get the code (required)

```bash
git clone https://github.com/BU-ISCIII/relecov-platform.git relecov-platform
cd relecov-platform
```

For an orchestrated deployment, every external build context in the service
table must exist at the declared path relative to this checkout.

## Choose your path

| Capability | Supported | Owner or command |
|---|---:|---|
| Docker local test | Yes | `container_install.sh --test --engine docker` |
| Podman local test | Yes | `container_install.sh --test --engine podman` |
| Docker production | Yes | `container_install.sh --engine docker` |
| Podman production | Yes | `container_install.sh --engine podman` |
| Bare metal | Profile-specific | See [Bare-metal deployment](#bare-metal-deployment-ubuntucentos) |
| Upgrade | Yes | `--action upgrade` |
| Permission repair | Yes | `--action fix-permissions` |
| Backup and restore | Yes | Operator-owned; follow [LEAME.md](LEAME.md) |

Services:

| Service | Profile | Build context | Internal port |
|---|---|---|---:|
| `relecov-platform` | `django` | `.` | settings: `APP_PORT` |
| `relecov-iskylims` | `django` | `../relecov-iskylims` | settings: `APP_PORT` |

- Django services build with an ephemeral settings secret, render protected host settings, and run controlled migration/bootstrap steps.

Selected add-ons:

- Apache source configuration lives under `conf/apache/`; customize its virtual hosts and routes there. The installer renders final bind sources under `APACHE_CONF_PATH` (or `deployment/apache/` when empty).
- The Nextstrain add-on serves datasets from persistent `nextstrain_data` storage. Production access should normally pass through the configured reverse proxy.
- The Samba add-on provides disposable NGS demo storage only in `--test` mode.

## Minimum requirements

- Git and access to every declared build context.
- Docker Engine with Compose v2, or Podman with a Compose provider.
- Enough disk and memory for image builds and persistent application data.
- A protected production settings file for every application and selected add-on.
- Production DNS, TLS termination, database, storage, email, identity, backup,
  and monitoring services required by the selected profiles.

Copy each application's settings and each `conf/<addon>/*_production_settings.txt`
to protected ignored files, set mode `0600`, and replace every `CHANGE_ME`. The exact
meaning and security classification of settings is in
[`conf/INSTALL_SETTINGS.md`](conf/INSTALL_SETTINGS.md).

Create the ignored deployment settings directory and copy every production
template that this topology consumes:

```bash
install -d -m 0700 deployment/settings
install -m 0600 conf/docker_production_settings.txt deployment/settings/relecov-platform_production_settings.txt
install -m 0600 ../relecov-iskylims/conf/docker_production_settings.txt deployment/settings/relecov-iskylims_production_settings.txt
install -m 0600 conf/apache/apache_production_settings.txt deployment/settings/apache_production_settings.txt
install -m 0600 conf/nextstrain/nextstrain_production_settings.txt deployment/settings/nextstrain_production_settings.txt
install -m 0600 conf/samba/samba_production_settings.txt deployment/settings/samba_production_settings.txt
```

Edit only the copies under `deployment/settings/`, replace every `CHANGE_ME`,
and keep their mode at `0600`. Both installation workflows below point to
these protected copies.

## Docker deployment

Both engines use the same lifecycle and Compose files. Do not invoke Compose
directly for the first install or an upgrade: the installer also renders
configuration, prepares permissions, waits for readiness, and runs bootstrap.

### Local test stack

Docker:

```bash
bash container_install.sh --test --action install --engine docker \
  --git_revision current
```

Podman:

```bash
bash container_install.sh --test --action install --engine podman \
  --git_revision current
```

Test settings and test services are disposable. Verify either deployment with:

```bash
bash scripts/smoke_test.sh --test --engine docker
# or: bash scripts/smoke_test.sh --test --engine podman
```

Django test installation creates the disposable database declared by the test
Compose profile, waits for it, applies committed migrations, optionally loads
fixtures, runs selected data scripts, collects static files, and performs the
generated health checks.

Migration/data scripts are repeatable `django-extensions` runscript names. Use
`--script_before` for preparation before migrations and `--script` (an alias of
`--script_after`) for a transformation after migrations:

```bash
bash container_install.sh --test --action install --engine docker \
  --script_before prepare_test_data \
  --script migrate_optional_values
```

Fresh installs automatically load `conf/first_install_tables.json` when the
application provides it. Use `--skip_tables` for an exceptional fresh install
without that fixture, or `--tables` to load it explicitly during an upgrade.

`--demo_data_map <service,path>`, `--skip_demo_data`, `--skip_test_data`, and
`--skip_test_data_service <service>` are part of the standard interface.
`--demo_data <path>` remains a single-service compatibility option. A project
that supplies fixtures or demo files must set
`application_supports_test_data=true` and implement `load_test_deployment_data`
in its wrapper; otherwise explicit demo data is rejected. Production never
selects or loads demo data by default, and upgrades never reload it.

For an automatic first administrator, set `CREATE_INITIAL_SUPERUSER=true` and
the `DJANGO_SUPERUSER_*` values in the selected test settings before install.
An existing account is never reset. Open the loopback URL using `APP_PORT` from
the rendered test environment, or `APACHE_PORT` when the Apache add-on is used.

The Nextstrain viewer is available at `http://127.0.0.1:${NEXTSTRAIN_HOST_PORT:-8100}` in the test deployment.

The Samba add-on supplies disposable test storage only. Applications may load
fixtures and demo files into it through `load_test_deployment_data`; production
continues to use the externally managed storage configured by the application.

### Production container

Prepare the protected settings files and deploy a reviewed tag or commit.

Docker:

```bash
bash container_install.sh --action install --engine docker \
  --git_revision <reviewed-tag-or-commit> \
  --install_conf_map relecov-platform,deployment/settings/relecov-platform_production_settings.txt --install_conf_map relecov-iskylims,deployment/settings/relecov-iskylims_production_settings.txt --install_conf_map apache,deployment/settings/apache_production_settings.txt --install_conf_map nextstrain,deployment/settings/nextstrain_production_settings.txt --install_conf_map samba,deployment/settings/samba_production_settings.txt
```

Podman:

```bash
bash container_install.sh --action install --engine podman \
  --git_revision <reviewed-tag-or-commit> \
  --iskylims_git_revision <iskylims-tag-or-commit> \
  --install_conf_map relecov-platform,deployment/settings/relecov-platform_production_settings.txt --install_conf_map relecov-iskylims,deployment/settings/relecov-iskylims_production_settings.txt --install_conf_map apache,deployment/settings/apache_production_settings.txt --install_conf_map nextstrain,deployment/settings/nextstrain_production_settings.txt --install_conf_map samba,deployment/settings/samba_production_settings.txt
```

The installer creates `.env.production.file` for later direct Compose
operations. It contains generated runtime values, including secrets copied
from the protected settings sources, so keep it mode `0600`, excluded from Git,
and inside the protected configuration backup. Neither the protected settings
nor this generated environment file is copied into image layers.

#### Persist logs/documents on the host

| Asset | Production location | Backup/rebuild policy |
|---|---|---|
| `relecov-platform` database | External production database | Database backup before migration |
| `relecov-platform` documents | `relecov-platform_documents` named volume | Volume backup |
| `relecov-platform` static | `relecov-platform_static` named volume | Replaceable through collectstatic |
| `relecov-platform` logs | Host bind configured by `HOST_LOG_PATH` in `relecov-platform_production_settings.txt` | Retain/rotate per institutional log policy |
| `relecov-platform` rendered settings | Host bind configured by `DJANGO_SETTINGS_PATH` in `relecov-platform_production_settings.txt` | Protected configuration backup |
| `relecov-iskylims` database | External production database | Database backup before migration |
| `relecov-iskylims` documents | `relecov-iskylims_documents` named volume | Volume backup |
| `relecov-iskylims` static | `relecov-iskylims_static` named volume | Replaceable through collectstatic |
| `relecov-iskylims` logs | Host bind configured by `HOST_LOG_PATH` in `relecov-iskylims_production_settings.txt` | Retain/rotate per institutional log policy |
| `relecov-iskylims` rendered settings | Host bind configured by `DJANGO_SETTINGS_PATH` in `relecov-iskylims_production_settings.txt` | Protected configuration backup |
| Apache logs | `/var/log/local/relecov-platform/apache` host bind | Retain/rotate per institutional log policy |
| Rendered Apache configuration | `APACHE_CONF_PATH` (or `deployment/apache/` when empty) | Rebuildable; preserve reviewed source configuration |
| Nextstrain datasets | `nextstrain_data` named volume | Auspice/Nextstrain datasets served by `nextstrain view` |
| Samba test data | `samba_test_data` named volume | Disposable test/demo files |

The standard fixes application binds below `/srv/containers/bind/relecov-platform`
and logs below `/var/log/local/relecov-platform`. The operator must still record the
backup owner, retention, actual engine volume names, and restore-test evidence
for every non-rebuildable asset. Never treat a container writable layer as
persistent storage.

#### Reverse proxy and application server

The selected profiles and add-ons define the internal application server and
proxy topology. Review public hostnames, TLS ownership, forwarded headers,
request limits, timeouts, health paths, and static/media routing together.

#### Scheduled jobs

The application developer must list every scheduler/worker, whether a failed
job blocks a workflow, and how operators inspect and retry it. Do not add an
untracked host cron job when the application profile owns scheduling.

### Manage containers after installation

Use the engine that performed the installation:

```bash
docker compose --env-file .env.production.file -f docker-compose.prod.yml ps
docker compose --env-file .env.production.file -f docker-compose.prod.yml logs --tail 200
docker compose --env-file .env.production.file -f docker-compose.prod.yml restart
```

```bash
podman compose --env-file .env.production.file -f docker-compose.prod.yml ps
podman compose --env-file .env.production.file -f docker-compose.prod.yml logs --tail 200
podman compose --env-file .env.production.file -f docker-compose.prod.yml restart
```

### Upgrade docker deployment

Django upgrades automatically preserve `SECRET_KEY` from the existing host
settings file at `DJANGO_SETTINGS_PATH`. No manual key configuration is needed.
If that file does not exist, the installer generates a new key. When restoring
or moving the deployment to a different settings path, restore the old settings
file there before installation if the original signing key must be preserved.

After taking a consistent backup and reading the version-specific upgrade
notes:

```bash
bash container_install.sh --action upgrade --engine podman \
  --git_revision <new-reviewed-tag-or-commit> \
  --install_conf_map relecov-platform,deployment/settings/relecov-platform_production_settings.txt --install_conf_map relecov-iskylims,deployment/settings/relecov-iskylims_production_settings.txt --install_conf_map apache,deployment/settings/apache_production_settings.txt --install_conf_map nextstrain,deployment/settings/nextstrain_production_settings.txt --install_conf_map samba,deployment/settings/samba_production_settings.txt
```

Replace `podman` with `docker` for a Docker-managed deployment. Stop on build,
readiness, bootstrap, migration, or smoke-test failure. See [LEAME.md](LEAME.md)
for the ordered production checklist and rollback decision.

## Bare-metal deployment (Ubuntu/CentOS)

### Install

#### Clone the repository

Use [Get the code (required)](#get-the-code-required) and check out the reviewed
revision.

#### Prepare the database

Provision the application database and least-privilege account outside the
installer. Confirm that the host can reach it before bootstrap.

#### Configure install_settings.txt

Start from `conf/docker_production_settings.txt`, but review all paths and
container-oriented defaults for the target host. Keep the resulting file
ignored and mode `0600`.

#### Run install.sh

The Django profile includes `install.sh` for application staging and bootstrap,
but system package, database, web-server, service-manager, TLS, and backup
provisioning remain host-specific. Bare-metal installation is supported only
after the application developer documents and tests those integrations.

```bash
# Stage application files and dependencies.
bash install.sh --stage install --git_revision current \
  --conf deployment/settings/relecov-platform_production_settings.txt

# Bootstrap the prepared runtime (settings, migrations and static files).
bash install.sh --bootstrap install \
  --conf deployment/settings/relecov-platform_production_settings.txt
```

For upgrades, take a backup and replace both `install` actions with `upgrade`.
Do not use container-oriented paths or defaults on a bare-metal host without an
application-specific review.

For a host-managed Apache 2.4 deployment, adapt the reviewed virtual host from
`conf/apache/` to the distribution path. The generated add-on files target the
container image, so do not copy them blindly without checking module names,
paths, runtime user, TLS ownership, and log locations.

Ubuntu/Debian baseline:

```bash
sudo cp <reviewed-apache-vhost.conf> /etc/apache2/sites-available/relecov-platform.conf
sudo a2enmod proxy proxy_http headers
sudo a2ensite relecov-platform.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

CentOS/RHEL baseline:

```bash
sudo cp <reviewed-apache-vhost.conf> /etc/httpd/conf.d/relecov-platform.conf
sudo httpd -t
sudo systemctl reload httpd
```

The reviewed virtual host must define the public `ServerName`, proxy to the
Django `APP_PORT`, serve the correct static/media paths, preserve forwarded
scheme/host headers, and use institutionally managed TLS and logs.

### Upgrade bare-metal deployment

Follow the same staged lifecycle with `upgrade` only after a consistent backup
and review of the version-specific guide.

## Common operations (Docker + bare-metal)

### Database creation, users and grants

Each Django service declares `DATABASE` as `external` or `compose`. A Compose-managed
database is initialized from that service's protected `DB_NAME`, `DB_USER`, and
`DB_PASSWORD` values and persists in its `<service>_db_data` volume. For an
external database, create a dedicated schema and least-privilege account, verify
connectivity from the application container, and keep DBA credentials outside
this repository.

Connect as an authorized database administrator without putting the password
on the command line:

```bash
DB_HOST='CHANGE_ME'
DB_PORT='3306'
DB_ADMIN='CHANGE_ME'
DB_NAME='CHANGE_ME'
DB_USER='CHANGE_ME'
mysql --host="$DB_HOST" --port="$DB_PORT" --user="$DB_ADMIN" --password
```

Create the application database and account. Replace every angle-bracket value;
restrict the account host further than `%` when the network topology permits.

```sql
CREATE DATABASE `<db-name>`
  CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER '<db-user>'@'%' IDENTIFIED BY '<strong-generated-password>';
GRANT ALL PRIVILEGES ON `<db-name>`.* TO '<db-user>'@'%';
FLUSH PRIVILEGES;
```

Verify the same endpoint and least-privilege credentials configured for the
application:

```bash
mysql --host="$DB_HOST" --port="$DB_PORT" --user="$DB_USER" --password \
  --database="$DB_NAME" --execute='SELECT 1;'
```

### Backups

Back up every non-rebuildable row in the persistence table from one consistent
recovery point before installation or upgrade. Record the revision, image IDs,
settings files, and backup identifiers.

```bash
BACKUP_DIR="/srv/containers/backup/relecov-platform/$(date +%Y%m%d_%H%M%S)"
DOCUMENTS_VOLUME='CHANGE_ME'
DB_HOST='CHANGE_ME'
DB_PORT='3306'
DB_NAME='CHANGE_ME'
DB_USER='CHANGE_ME'
mkdir -p "$BACKUP_DIR"
git rev-parse HEAD > "$BACKUP_DIR/git-revision.txt"
cp .env.production.file "$BACKUP_DIR/"
cp deployment/settings/relecov-platform_production_settings.txt "$BACKUP_DIR/"
cp deployment/settings/relecov-iskylims_production_settings.txt "$BACKUP_DIR/"
cp deployment/settings/apache_production_settings.txt "$BACKUP_DIR/"
cp deployment/settings/nextstrain_production_settings.txt "$BACKUP_DIR/"
cp deployment/settings/samba_production_settings.txt "$BACKUP_DIR/"
chmod -R go-rwx "$BACKUP_DIR"

# For each Compose-managed application database:
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec -T <service>-db sh -c 'exec mysqldump --single-transaction --routines --triggers -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"' \
  > "$BACKUP_DIR/<service>-database.sql"

# For each external application database:
mysqldump --single-transaction --routines --triggers \
  --host="$DB_HOST" --port="$DB_PORT" --user="$DB_USER" --password \
  "$DB_NAME" > "$BACKUP_DIR/database.sql"

podman volume ls | grep 'relecov-platform'
podman volume export "$DOCUMENTS_VOLUME" > "$BACKUP_DIR/documents.tar"

tar -C /srv/containers/bind -czf "$BACKUP_DIR/bind-mounts.tar.gz" relecov-platform
sha256sum "$BACKUP_DIR"/* > "$BACKUP_DIR/SHA256SUMS"
```

For Docker, archive a named volume through a temporary container after ensuring
the application is not writing to it:

```bash
docker run --rm \
  --volume "$DOCUMENTS_VOLUME":/data:ro \
  --volume "$BACKUP_DIR":/backup \
  alpine tar -C /data -cf /backup/documents.tar .
```

The full ordered backup checklist, including logs and image metadata, is in
[LEAME.md](LEAME.md).

### Restore / rollback

An image-only rollback is safe only when the previous application version
supports the current schema and persistent-file format. Otherwise stop writes,
restore the database and files from the same recovery point, deploy the recorded
compatible revision, and rerun all smoke tests.

Compatible application-only rollback:

```bash
bash container_install.sh --action upgrade --engine podman \
  --git_revision <previous-reviewed-revision> \
  --install_conf_map relecov-platform,deployment/settings/relecov-platform_production_settings.txt --install_conf_map relecov-iskylims,deployment/settings/relecov-iskylims_production_settings.txt --install_conf_map apache,deployment/settings/apache_production_settings.txt --install_conf_map nextstrain,deployment/settings/nextstrain_production_settings.txt --install_conf_map samba,deployment/settings/samba_production_settings.txt
```

Full restore when schema or persistent-file formats are incompatible:

```bash
BACKUP_DIR='/srv/containers/backup/relecov-platform/CHANGE_ME'
DOCUMENTS_VOLUME='CHANGE_ME'
DB_HOST='CHANGE_ME'
DB_PORT='3306'
DB_NAME='CHANGE_ME'
DB_USER='CHANGE_ME'
podman compose --env-file .env.production.file -f docker-compose.prod.yml down
# Restore external databases directly. For Compose-managed databases, start
# <service>-db, wait for its healthcheck, and import through that service.
mysql --host="$DB_HOST" --port="$DB_PORT" --user="$DB_USER" --password \
  "$DB_NAME" < "$BACKUP_DIR/database.sql"
podman volume import "$DOCUMENTS_VOLUME" "$BACKUP_DIR/documents.tar"
tar -C /srv/containers/bind -xzf "$BACKUP_DIR/bind-mounts.tar.gz"
install -d -m 0700 deployment/settings
install -m 0600 "$BACKUP_DIR/relecov-platform_production_settings.txt" deployment/settings/relecov-platform_production_settings.txt
install -m 0600 "$BACKUP_DIR/relecov-iskylims_production_settings.txt" deployment/settings/relecov-iskylims_production_settings.txt
install -m 0600 "$BACKUP_DIR/apache_production_settings.txt" deployment/settings/apache_production_settings.txt
install -m 0600 "$BACKUP_DIR/nextstrain_production_settings.txt" deployment/settings/nextstrain_production_settings.txt
install -m 0600 "$BACKUP_DIR/samba_production_settings.txt" deployment/settings/samba_production_settings.txt
bash container_install.sh --action fix-permissions --engine podman \
  --install_conf_map relecov-platform,deployment/settings/relecov-platform_production_settings.txt --install_conf_map relecov-iskylims,deployment/settings/relecov-iskylims_production_settings.txt --install_conf_map apache,deployment/settings/apache_production_settings.txt --install_conf_map nextstrain,deployment/settings/nextstrain_production_settings.txt --install_conf_map samba,deployment/settings/samba_production_settings.txt

```

Then deploy the revision recorded in `git-revision.txt`, start the deployment,
and run the smoke test before reopening service. For Docker volume restoration,
reverse the temporary-container archive command by mounting the empty target
volume at `/data` and extracting `/backup/documents.tar` there.

### What to do if something fails

1. Preserve installer output, `compose ps`, image IDs, and service logs.
2. Test the direct application health endpoint and dependencies.
3. Test proxy routing, public DNS, and TLS after direct health succeeds.
4. Run permission repair for reviewed ownership or SELinux drift:

   ```bash
   bash container_install.sh --action fix-permissions --engine podman \
     --install_conf_map relecov-platform,deployment/settings/relecov-platform_production_settings.txt --install_conf_map relecov-iskylims,deployment/settings/relecov-iskylims_production_settings.txt --install_conf_map apache,deployment/settings/apache_production_settings.txt --install_conf_map nextstrain,deployment/settings/nextstrain_production_settings.txt --install_conf_map samba,deployment/settings/samba_production_settings.txt
   ```

5. Do not fake migrations, delete volumes, or rebuild from an unrecorded
   revision as a first response.

### Service-specific operational commands

#### Django service `relecov-platform`

```bash
# Logs and an interactive shell (replace podman with docker when applicable).
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  logs --tail 200 relecov-platform
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-platform bash

# Rebuild static assets without running migrations.
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-platform bash -lc \
  'cd "$INSTALL_PATH" && source virtualenv/bin/activate && python manage.py collectstatic --noinput'

# Inspect Django and migration state before deciding whether to recover.
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-platform bash -lc \
  'cd "$INSTALL_PATH" && source virtualenv/bin/activate && python manage.py check --deploy && python manage.py showmigrations --plan'
```

For bootstrap recovery, fix the cause and rerun `container_install.sh` with the
same revision, protected configuration, and `--action install` or `upgrade`.
This safely recreates the temporary runtime configuration and repeats the
controlled migration/fixture/static lifecycle. Direct `manage.py migrate` is a
diagnostic last resort and must use the same backup and release procedure.

#### Django service `relecov-iskylims`

```bash
# Logs and an interactive shell (replace podman with docker when applicable).
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  logs --tail 200 relecov-iskylims
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-iskylims bash

# Rebuild static assets without running migrations.
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-iskylims bash -lc \
  'cd "$INSTALL_PATH" && source virtualenv/bin/activate && python manage.py collectstatic --noinput'

# Inspect Django and migration state before deciding whether to recover.
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-iskylims bash -lc \
  'cd "$INSTALL_PATH" && source virtualenv/bin/activate && python manage.py check --deploy && python manage.py showmigrations --plan'
```

For bootstrap recovery, fix the cause and rerun `container_install.sh` with the
same revision, protected configuration, and `--action install` or `upgrade`.
This safely recreates the temporary runtime configuration and repeats the
controlled migration/fixture/static lifecycle. Direct `manage.py migrate` is a
diagnostic last resort and must use the same backup and release procedure.

#### Apache service

```bash
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  logs --tail 200 relecov-platform-apache
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-platform-apache httpd -t

APACHE_PORT='CHANGE_ME'
SERVER_STATUS_SERVER_NAME='localhost'
curl --fail --show-error \
  --header "Host: $SERVER_STATUS_SERVER_NAME" \
  "http://127.0.0.1:$APACHE_PORT/server-status?auto"
```

Keep `SERVER_STATUS_ALLOW_FROM` limited to trusted diagnostic hosts. If SELinux
is enabled, inspect the persistent log bind and confirm a container-compatible
label before restarting:

```bash
ls -ldZ /var/log/local/relecov-platform/apache
```

An Apache failure containing `ModSecurity: Failed to open debug log file` often
means the existing `modsec_debug.log` inode has stale ownership or labeling.
Preserve it for diagnosis, run `fix-permissions`, and restart Apache. If it must
be replaced, move it to a timestamped backup instead of deleting evidence:

```bash
sudo mv /var/log/local/relecov-platform/apache/modsec_debug.log \
  /var/log/local/relecov-platform/apache/modsec_debug.log.blocked
bash container_install.sh --action fix-permissions --engine podman \
  --install_conf_map relecov-platform,deployment/settings/relecov-platform_production_settings.txt --install_conf_map relecov-iskylims,deployment/settings/relecov-iskylims_production_settings.txt --install_conf_map apache,deployment/settings/apache_production_settings.txt --install_conf_map nextstrain,deployment/settings/nextstrain_production_settings.txt --install_conf_map samba,deployment/settings/samba_production_settings.txt
podman compose --env-file .env.production.file -f docker-compose.prod.yml restart relecov-platform-apache
```

#### Nextstrain dataset volume

The installer creates and preserves the `nextstrain_data` volume but does not
choose or download datasets. After deployment, copy the reviewed Auspice data
from the host through the running service so it reaches the mounted volume:

```bash
NEXTSTRAIN_SOURCE='/srv/relecov-nextstrain-data'
NEXTSTRAIN_DATA_DIR='/data' # Must match the protected Nextstrain settings.
test -d "$NEXTSTRAIN_SOURCE"
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  cp "$NEXTSTRAIN_SOURCE/." "relecov-platform-nextstrain:$NEXTSTRAIN_DATA_DIR/"
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-platform-nextstrain find "$NEXTSTRAIN_DATA_DIR" -maxdepth 2 -type f
```

Replace `podman` with `docker` when applicable. `compose cp` updates matching
paths but does not remove stale datasets. Back up the volume and remove obsolete
files deliberately before a replacement; never delete the named volume during
a normal application upgrade.

Create a portable backup through the mounted service:

```bash
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec -T relecov-platform-nextstrain tar -C /data -czf - . > nextstrain-data.tar.gz
```

Finally, open the public Nextstrain URL and verify every expected dataset or
narrative before approving the deployment.

## Final configuration steps

<!-- BEGIN BU-ISCIII APPLICATION: final-configuration -->
Sign in to the Relecov Django administration site after deployment. The
installer creates the initial administrator only when
`CREATE_INITIAL_SUPERUSER=true` and the protected `DJANGO_SUPERUSER_*` values
are provided.

The settings below are application records stored in the Relecov database.
They are not `container_install.sh` settings and must not be added to files
under `deployment/settings/`. Open **Administration → Core → Config settings**
(`/admin/core/configsetting/`) and update the existing record or create it when
it is absent.

### Initialize RELECOV Platform

Complete this application-level configuration after the first production
installation and before accepting normal workloads:

1. Open **Configuration → SchemaHandling** and upload the reviewed RELECOV
   schema. The repository copy is [`conf/relecov_schema.json`](conf/relecov_schema.json);
   verify that it is the approved version for the deployment before loading it.
2. Open **Configuration → Annotation** and load the reference annotation from
   [`conf/NC_045512.2.gff`](conf/NC_045512.2.gff). This is the file historically
   installed as `conf/NC_045512.2.gff`; replace it only through the reviewed
   application release process.

Loading a different schema or annotation changes application behaviour and
may affect existing records. Back up the database first when repeating either
operation on an established deployment.

### Configure RELECOV in iSkyLIMS

Sign in to the iSkyLIMS administration and WetLab interfaces, then complete
the following checklist:

1. Create the dedicated `relecovbot` user under `/admin/auth/user/`. Assign
   only the permissions and groups required by the RELECOV integration.
2. In **WetLab → PARAMETERS SETTINGS → Define Sample projects**, create the
   RELECOV sample project if it is absent and assign its manager.
3. In that project, open **Define fields → Load batch**, upload the approved
   `relecov_schema.json`, select `classification` as the property used to fetch
   fields, and load the required classifications. Review at least:
   **Database Identifiers**, **Files info**, **Host information**,
   **Pathogen diagnostic testing**, **Sample collection and processing**, and
   **Sequencing**.
4. Configure these ontology mappings under `/admin/core/ontologymap/`:

   | iSkyLIMS field | Ontology term | RELECOV meaning |
   |---|---|---|
   | `lab_request` | `GENEPIO:0001153` | submitting institution |
   | `species` | `GENEPIO:0001386` | organism |
   | `sample_name` | `GENEPIO:0001123` | sequencing sample ID |
   | `sample_entry_date` | `NCIT:C93644` | received date |
   | `collection_sample_date` | `GENEPIO:0001174` | sample collection date |

5. In **PARAMETERS SETTINGS → Initial Settings → Define new Specie**, add all
   organism values allowed by the deployed schema, including every value that
   will be received through the integration.
6. Ensure that the `wetlab` application assignment is enabled for the RELECOV
   project and its workflow.

Treat the project fields, classifications, ontology mappings, and species as
versioned application configuration. Record the reviewed values used for each
production release.

### Configure iSkyLIMS integration

Configure these records:

| Name | Value |
|---|---|
| `ISKYLIMS_SERVER` | Base URL reachable from the Relecov application container, for example `https://<iskylims-host>` |
| `ISKYLIMS_USER` | Dedicated iSkyLIMS API account |
| `ISKYLIMS_PASSWORD` | Password for that API account |

Do not append an API route to `ISKYLIMS_SERVER`; Relecov adds the configured
iSkyLIMS REST path itself. Use a dedicated least-privilege account and never
retain credentials supplied by example fixtures. The password is included in
database backups, so protect backup access and retention accordingly.

### Configure Nextstrain link

Set `NEXTSTRAIN_URL` to the browser-facing HTTPS URL served by the Nextstrain
Apache virtual host. Include a dataset path only when that is the reviewed URL
users should open, for example `https://<nextstrain-host>/<dataset-path>`.

This database value is only the link presented by Relecov. The Nextstrain
container, Mapbox build values, and dataset volume remain configured through
their deployment settings and operational workflow.

### Verify integrations

1. From the Relecov application container, verify that `ISKYLIMS_SERVER` is
   reachable and resolves to the intended iSkyLIMS endpoint.
2. Open the Relecov home page and confirm its Nextstrain link reaches the
   expected visualization.
3. Exercise a Relecov workflow that reads from iSkyLIMS.
4. Exercise an authorized update operation and confirm the dedicated API
   credentials work.
5. Review application logs for authentication, DNS, TLS, or API errors.
<!-- END BU-ISCIII APPLICATION: final-configuration -->

## Developer notes

<!-- BEGIN BU-ISCIII APPLICATION: developer-notes -->
### Run the developer tests

Use Python 3.11, matching the application container. From the repository root,
create and activate the dedicated Micromamba environment:

```bash
micromamba create -f conf/test-environment.yml
micromamba activate relecov-platform-test
```

The environment installs the pinned application requirements. Their native
extensions require the same compiler and development headers documented for a
bare-metal installation.

Run the application tests with the lightweight test settings:

```bash
DJANGO_SETTINGS_MODULE=tests.settings \
  python -m django test core dashboard --verbosity 2 --buffer
```

These settings use SQLite and do not connect to the production MySQL database,
iSkyLIMS, or other external services. The `--buffer` option suppresses output
from successful tests while retaining it for failures.

Generate terminal and HTML coverage reports using the repository
`.coveragerc`:

```bash
coverage run -m django test core dashboard --settings=tests.settings --buffer
coverage report
coverage html
```

Open `htmlcov/index.html` to inspect the HTML report. Coverage configuration
excludes framework wiring such as migrations, admin and Dash registration,
cron entry points, and the tests themselves; branch coverage remains enabled.
<!-- END BU-ISCIII APPLICATION: developer-notes -->

### Shared container installer library

`container_install.sh` sources the vendored files under
`deployment/lib/container/`. Do not edit those copies. Check or update them
from the standards repository with `scaffold.py check-lib` or `sync-lib`.

### Schema migration workflow

Django migrations MUST be generated, reviewed, tested, and committed with the
release. Installation and upgrade use `container_install.sh`; deployment MUST
NOT run `makemigrations` or silently manufacture schema history.

`--test` selects the test topology but does not guarantee an empty database:
its named database volume survives container recreation. Use `--action install`
only with an empty database and `--action upgrade` only with a recognized,
committed migration history.

See the [Django schema migration workflow](.github/DJANGO_MIGRATIONS.md) for
legacy adoption, development-only migrations, release consolidation, container
commands, production-like testing, and migration squashing.

### Persistent host paths

Keep source checkouts, protected configuration, bind mounts, engine-managed
volumes, logs, and backups separate. For rootless Podman, run the installer as
the same unprivileged account every time and use `fix-permissions` instead of
manually changing engine storage.

### Verification of the installation

```bash
bash scripts/smoke_test.sh --engine podman
```

Application developers must extend the baseline smoke test with authenticated
and domain-specific read workflows without removing the generated checks.

## Application documentation

<!-- BEGIN BU-ISCIII APPLICATION: documentation-links -->
Application developers: replace this paragraph with links to user,
administrator, API, upgrade, and support documentation.
<!-- END BU-ISCIII APPLICATION: documentation-links -->
