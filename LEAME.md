# Actualizacion de RELECOV Platform con Podman rootless

Esta guia es la lista de ejecucion para instalar, actualizar y recuperar el
despliegue de produccion. Los comandos generados son reutilizables. Antes de la
aprobacion, el responsable debe registrar las entradas de despliegue indicadas
abajo con valores o referencias institucionales verificadas.

## Indice

- [Requisitos](#requisitos)
- [Estructura de directorios en los servidores](#estructura-de-directorios-en-los-servidores)
- [Preparar checkout y backup](#preparar-checkout-y-backup)
- [Actualizar codigo](#actualizar-codigo)
- [Configurar los ajustes de produccion](#configurar-los-ajustes-de-produccion)
- [Preparar directorios persistentes del host](#preparar-directorios-persistentes-del-host)
- [Backup antes de actualizar](#backup-antes-de-actualizar)
- [Ejecutar la actualizacion](#ejecutar-la-actualizacion)
- [Comprobaciones posteriores](#comprobaciones-posteriores)
- [Rollback](#rollback)
- [Reparar permisos](#reparar-permisos)
- [Operaciones utiles](#operaciones-utiles)
- [Notas de permisos](#notas-de-permisos)

## Requisitos

- Podman rootless y un proveedor de Compose funcionales.
- El mismo usuario sin privilegios para el instalador y Podman.

Entradas de despliegue que deben quedar registradas antes de ejecutar:

| Entrada | Evidencia requerida |
|---|---|
| Revision aprobada | Tag o commit inmutable y aprobacion asociada |
| Exposicion publica | URL, DNS, propietario de TLS y reglas de proxy |
| Dependencias | Base de datos, almacenamiento, correo e identidad aplicables |
| Operacion | Responsable del servicio y contacto de escalado |
| Recuperacion | RPO, RTO, retencion y ubicacion de backups |

```bash
podman info
podman compose version || podman-compose --version
```

No ejecutar `container_install.sh` con `sudo`. Podman rootless, el proveedor de
Compose y el instalador deben usar siempre la misma cuenta. Los ejemplos usan
`podman compose`; si el host proporciona `podman-compose`, sustituir ese prefijo
completo. La libreria compartida detecta ambos proveedores automaticamente.

## Estructura de directorios en los servidores

Todos los despliegues usan esta estructura institucional. El despliegue separa
sus fuentes, binds, logs y backups; un servicio externo puede conservar un
namespace distinto, definido por sus rutas protegidas. Podman administra su
propio storage y no debe modificarse manualmente.

```text
/opt/containers_apps/
└── relecov-platform/
    ├── backup/                         # Backups locales opcionales
    ├── relecov-platform/               # Clone Git principal y configuracion protegida
    └── relecov-iskylims/               # Clone Git dependencia `relecov-iskylims` y configuracion protegida

/srv/containers/
├── backup/
│   └── relecov-platform/               # Backup central recomendado
├── bind/
│   └── <namespace-configurado>/
│       └── settings/                   # settings.py renderizado por servicio
├── shared/                             # Datos compartidos entre aplicaciones
└── storage/
    └── <usuario-podman>/               # Storage rootless gestionado por Podman

/var/log/local/
└── <namespace-configurado>/
    ├── apache/
    └── apps/
```

Persistencia declarada por el despliegue:

| Activo | Ubicacion de produccion | Requisito de recuperacion |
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

## Preparar checkout y backup

> **IMPORTANTE: `sudo` SOLO EN ESTE APARTADO**

Crear solo las ubicaciones necesarias para obtener el codigo y guardar backups.
Sustituir `<usuario-podman>` por la cuenta que ejecutara siempre Podman y el
instalador; normalmente es la cuenta de la sesion actual. Los binds y logs se
crean mas adelante, despues de completar los ajustes protegidos.

```bash
sudo mkdir -p /opt/containers_apps/relecov-platform
sudo mkdir -p /srv/containers/backup/relecov-platform
sudo chown -R <usuario-podman>:<usuario-podman> \
  /opt/containers_apps/relecov-platform \
  /srv/containers/backup/relecov-platform
```

> De aquí en adelante, ejecuta todos los comandos como
> `<usuario-podman>` y sin `sudo`.

## Actualizar codigo

Para un checkout nuevo:

```bash
cd /opt/containers_apps/relecov-platform

# Repositorio del servicio relecov-iskylims
git clone https://gitlab.isciii.es/bu-isciii/iSkyLIMS.git relecov-iskylims
cd relecov-iskylims
git checkout <revision-aprobada-relecov-iskylims>
cd ..

# Aplicación principal
git clone https://gitlab.isciii.es/bu-isciii/relecov-platform.git relecov-platform
cd relecov-platform
git checkout <revision-aprobada>
```

> De aquí en adelante, todo se ejecuta desde la carpeta en la que estás
> `relecov-platform`

En cada checkout existente (el principal y cada dependencia), ejecutar estos
pasos desde la raiz de su repositorio. Usa la URL institucional correspondiente:
`REPOSITORY_URL` para el checkout principal y `SERVICES.<nombre>.REPOSITORY_URL`
para cada dependencia. Si `git status --short` muestra cambios, resolverlos
antes de continuar.

```bash
git status --short
git remote set-url origin "<URL-institucional-del-repositorio>"
git fetch origin --tags
```

Si la revision aprobada es una etiqueta o un commit, seleccionar esa revision
exacta; no ejecutar `git pull`:

```bash
git checkout "<revision-aprobada>"
```

Si la revision aprobada es la rama `main`, actualizarla solo mediante avance
rapido, sin crear commits de merge locales:

```bash
git switch main
git pull --ff-only origin main
```

Registrar el commit desplegado con `git rev-parse HEAD`.

## Configurar los ajustes de produccion

Este codigo va a crear un fichero ignorado y con modo `0600` por servicio a partir de su
`conf/docker_production_settings.txt`. Resolver todos los `CHANGE_ME` y revisar
la matriz [`conf/INSTALL_SETTINGS.md`](conf/INSTALL_SETTINGS.md). El instalador
genera `.env.production.file` con valores runtime, incluidos secretos copiados
desde estos ficheros protegidos. Mantenerlo con modo `0600`, fuera de Git y
dentro del backup protegido de configuracion. Ninguno de estos ficheros se
copia en las capas de las imagenes.

```bash
install -d -m 0700 deployment/settings
install -m 0600 conf/docker_production_settings.txt deployment/settings/relecov-platform_production_settings.txt
install -m 0600 ../relecov-iskylims/conf/docker_production_settings.txt deployment/settings/relecov-iskylims_production_settings.txt
install -m 0600 conf/apache/apache_production_settings.txt deployment/settings/apache_production_settings.txt
install -m 0600 conf/nextstrain/nextstrain_production_settings.txt deployment/settings/nextstrain_production_settings.txt
install -m 0600 conf/samba/samba_production_settings.txt deployment/settings/samba_production_settings.txt
```

Valores que requieren decision del responsable de la aplicacion:

- hostnames publicos, TLS y proxy;
- base de datos y credenciales de minimo privilegio;
- rutas persistentes, UID/GID, SELinux y politica de backup;
- correo, identidad, almacenamiento y ajustes propios de la aplicacion;
- administrador inicial y transferencia segura de sus credenciales.

Editar unicamente las copias bajo `deployment/settings/`, completar todas esas
decisiones y resolver cada `CHANGE_ME` antes de continuar. Los comandos de
instalacion y actualizacion usan estas rutas protegidas.

Las actualizaciones Django conservan automaticamente `SECRET_KEY` del fichero
de settings existente en el host, indicado por `DJANGO_SETTINGS_PATH`. No hace
falta configurar la clave manualmente. Si el fichero no existe, el instalador
genera una clave nueva. Al restaurar o mover el despliegue a otra ruta de
settings, restaurar alli el fichero antiguo antes de instalar si se necesita
conservar la clave de firma original.

## Preparar directorios persistentes del host

Solo despues de completar y revisar todos los ajustes, crear los binds
exactamente donde indica cada servicio. Los ficheros se cargan como el usuario
actual dentro de subshells; solo `install -d` usa privilegios. Esto incluye
servicios con un namespace de host distinto al despliegue principal.

```bash
PODMAN_USER='<usuario-podman>'
(
  source deployment/settings/relecov-platform_production_settings.txt
  : "${HOST_LOG_PATH:?HOST_LOG_PATH is required for relecov-platform}"
  : "${DJANGO_SETTINGS_PATH:?DJANGO_SETTINGS_PATH is required for relecov-platform}"
  install -d -o "$PODMAN_USER" -g "$PODMAN_USER" \
    "$HOST_LOG_PATH" "$(dirname "$DJANGO_SETTINGS_PATH")"
)
(
  source deployment/settings/relecov-iskylims_production_settings.txt
  : "${HOST_LOG_PATH:?HOST_LOG_PATH is required for relecov-iskylims}"
  : "${DJANGO_SETTINGS_PATH:?DJANGO_SETTINGS_PATH is required for relecov-iskylims}"
  install -d -o "$PODMAN_USER" -g "$PODMAN_USER" \
    "$HOST_LOG_PATH" "$(dirname "$DJANGO_SETTINGS_PATH")"
)
(
  source deployment/settings/apache_production_settings.txt
  : "${APACHE_LOG_PATH:?APACHE_LOG_PATH is required for apache}"
  install -d -o "$PODMAN_USER" -g "$PODMAN_USER" \
    "$APACHE_LOG_PATH"
)
```

Revisar las rutas resueltas antes de ejecutar. No usar valores procedentes de
una configuracion no revisada y no ejecutar los ficheros completos con `sudo`.
Aplicar despues UID/GID internos, modos y etiquetas SELinux mediante el
instalador. No modificar `/srv/containers/storage/` manualmente.

```bash
bash container_install.sh --action fix-permissions --engine podman \
  --install_conf_map relecov-platform,deployment/settings/relecov-platform_production_settings.txt --install_conf_map relecov-iskylims,deployment/settings/relecov-iskylims_production_settings.txt --install_conf_map apache,deployment/settings/apache_production_settings.txt --install_conf_map nextstrain,deployment/settings/nextstrain_production_settings.txt --install_conf_map samba,deployment/settings/samba_production_settings.txt
```

<!-- BEGIN BU-ISCIII APPLICATION: production-runbook -->
## Migrar datos en la primera instalacion de produccion

Esta seccion solo se aplica cuando la primera instalacion debe conservar las
bases de datos y documentos de un despliegue anterior. Preparar, como minimo,
los siguientes artefactos y comprobar sus sumas antes de comenzar:

```text
input/
|-- relecov_platform.sql
|-- relecov_iskylims.sql
|-- relecov_platform_documents.tar
|-- relecov_iskylims_documents.tar
`-- nextstrain_data.tar
```

Detener las escrituras en el sistema de origen antes de generar los dumps y
archives definitivos. Conservar una copia independiente hasta completar las
comprobaciones posteriores a la instalacion.

### Importar las bases de datos

Los nombres de base de datos, hosts y usuarios deben coincidir exactamente con
los ficheros protegidos de `deployment/settings/`. Crear las bases de datos y
conceder permisos con una cuenta administrativa; introducir las contrasenas de
forma interactiva para no guardarlas en el historial:

```bash
DB_HOST='<host-mysql>'
DB_PORT='3306'
PLATFORM_DB='<base-relecov-platform>'
ISKYLIMS_DB='<base-relecov-iskylims>'
APP_DB_USER='<usuario-django>'

mysql --host="$DB_HOST" --port="$DB_PORT" --user=root --password <<SQL
CREATE DATABASE IF NOT EXISTS \`${PLATFORM_DB}\` CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE IF NOT EXISTS \`${ISKYLIMS_DB}\` CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT ALL PRIVILEGES ON \`${PLATFORM_DB}\`.* TO '${APP_DB_USER}'@'%';
GRANT ALL PRIVILEGES ON \`${ISKYLIMS_DB}\`.* TO '${APP_DB_USER}'@'%';
FLUSH PRIVILEGES;
SQL

mysql --host="$DB_HOST" --port="$DB_PORT" --user="$APP_DB_USER" --password \
  "$PLATFORM_DB" < input/relecov_platform.sql
mysql --host="$DB_HOST" --port="$DB_PORT" --user="$APP_DB_USER" --password \
  "$ISKYLIMS_DB" < input/relecov_iskylims.sql
```

### Restaurar documentos y datos de Nextstrain

Compose antepone normalmente el nombre del proyecto a los volumenes logicos,
pero el prefijo puede variar segun el directorio, `COMPOSE_PROJECT_NAME` y el
proveedor de Compose. Fijar y exportar un nombre estable antes de ejecutar el
instalador, crear explicitamente los tres volumenes y mantener esa variable en
la sesion usada para la instalacion:

```bash
export COMPOSE_PROJECT_NAME='relecov-platform'

podman volume create "${COMPOSE_PROJECT_NAME}_relecov-platform_documents"
podman volume create "${COMPOSE_PROJECT_NAME}_relecov-iskylims_documents"
podman volume create "${COMPOSE_PROJECT_NAME}_nextstrain_data"

podman volume ls --format '{{.Name}}' | grep -E \
  '(^|_)(relecov-platform_documents|relecov-iskylims_documents|nextstrain_data)$'
```

No asumir que esos son los nombres correctos si los volumenes ya existian o se
uso anteriormente otro nombre de proyecto. Identificar y revisar los tres
nombres fisicos antes de importar:

```bash
PLATFORM_DOCUMENTS_VOLUME='<nombre-real_relecov-platform_documents>'
ISKYLIMS_DOCUMENTS_VOLUME='<nombre-real_relecov-iskylims_documents>'
NEXTSTRAIN_VOLUME='<nombre-real_nextstrain_data>'

podman volume inspect "$PLATFORM_DOCUMENTS_VOLUME"
podman volume inspect "$ISKYLIMS_DOCUMENTS_VOLUME"
podman volume inspect "$NEXTSTRAIN_VOLUME"
```

Los volumenes de destino deben estar vacios. Cada `.tar` debe contener
directamente los ficheros que deben quedar en la raiz del volumen, no una
carpeta contenedora adicional llamada `documents` o `nextstrain_data`:

```text
relecov_platform_documents.tar
|-- <fichero_o_directorio_1>
`-- <fichero_o_directorio_2>
```

Comprobar la estructura y efectuar la importacion:

```bash
tar -tf input/relecov_platform_documents.tar | head
tar -tf input/relecov_iskylims_documents.tar | head
tar -tf input/nextstrain_data.tar | head

podman volume import "$PLATFORM_DOCUMENTS_VOLUME" \
  input/relecov_platform_documents.tar
podman volume import "$ISKYLIMS_DOCUMENTS_VOLUME" \
  input/relecov_iskylims_documents.tar
podman volume import "$NEXTSTRAIN_VOLUME" input/nextstrain_data.tar
```

Ejecutar despues la primera instalacion con `container_install.sh` desde la
misma sesion, conservando `COMPOSE_PROJECT_NAME`. El instalador debe reutilizar
estos volumenes, aplicar permisos, ejecutar las migraciones pendientes y
conservar los datos importados. Verificar al terminar que ambas aplicaciones
muestran sus documentos y que Nextstrain publica todos los datasets esperados.
<!-- END BU-ISCIII APPLICATION: production-runbook -->

## Backup antes de actualizar

Crear un directorio identificado y registrar el estado desplegado:

```bash
BACKUP_DIR="/srv/containers/backup/relecov-platform/$(date +%Y%m%d_%H%M%S)"
mkdir -p "$BACKUP_DIR"
git rev-parse HEAD > "$BACKUP_DIR/git-revision.txt"
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  images > "$BACKUP_DIR/images.txt"
cp .env.production.file "$BACKUP_DIR/"
cp deployment/settings/relecov-platform_production_settings.txt "$BACKUP_DIR/"
cp deployment/settings/relecov-iskylims_production_settings.txt "$BACKUP_DIR/"
cp deployment/settings/apache_production_settings.txt "$BACKUP_DIR/"
cp deployment/settings/nextstrain_production_settings.txt "$BACKUP_DIR/"
cp deployment/settings/samba_production_settings.txt "$BACKUP_DIR/"
chmod -R go-rwx "$BACKUP_DIR"
```

Para cada base gestionada por Compose, exportar un dump logico desde su servicio;
para cada base externa, exportarlo desde un punto coherente:

```bash
# Base gestionada por Compose:
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec -T <servicio>-db sh -c 'exec mysqldump --single-transaction --routines --triggers -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"' \
  > "$BACKUP_DIR/<servicio>-database.sql"

# Base externa:
mysqldump --single-transaction --routines --triggers \
  --host=<db-host> --port=<db-port> --user=<db-user> --password \
  <db-name> > "$BACKUP_DIR/database.sql"
```

Localizar y exportar cada volumen no reconstruible declarado en la tabla:

```bash
podman volume ls | grep 'relecov-platform'
podman volume export <volumen-documents> > "$BACKUP_DIR/documents.tar"
podman volume export <volumen-static> > "$BACKUP_DIR/static.tar"

```

Exportar `documents` y `static` por cada servicio Django que los declare;
omitir esos comandos para perfiles sin dichos volumenes. Aunque `static` puede
regenerarse con `collectstatic`, conservarlo permite una restauracion exacta.

Guardar tambien los bind mounts persistentes. Los logs se conservan segun su
politica de retencion; la configuracion protegida debe incluirse siempre.

```bash
tar -C /srv/containers/bind -czf "$BACKUP_DIR/bind-mounts.tar.gz" relecov-platform
tar -C /var/log/local -czf "$BACKUP_DIR/logs.tar.gz" relecov-platform
sha256sum "$BACKUP_DIR"/* > "$BACKUP_DIR/SHA256SUMS"
```

No continuar hasta verificar los ficheros, espacio disponible y procedimiento
de restauracion.

## Ejecutar la actualizacion

Ejecutar el comando de instalación/upgrade:

```bash
bash container_install.sh --action upgrade --engine podman \
  --git_revision <nueva-revision-aprobada> \
  --install_conf_map relecov-platform,deployment/settings/relecov-platform_production_settings.txt --install_conf_map relecov-iskylims,deployment/settings/relecov-iskylims_production_settings.txt --install_conf_map apache,deployment/settings/apache_production_settings.txt --install_conf_map nextstrain,deployment/settings/nextstrain_production_settings.txt --install_conf_map samba,deployment/settings/samba_production_settings.txt 2>&1 | tee "$(date +%Y%m%d_%H%M%S)_prod_install.log"
```

Durante `--action upgrade`, `container_install.sh`:

1. valida opciones, configuraciones protegidas y Compose antes de modificar el
   despliegue;
2. genera `.env.production.file` y las configuraciones runtime protegidas;
3. prepara bind mounts, propietarios, modos y etiquetas SELinux;
4. construye las imagenes desde la revision aprobada;
5. recrea la topologia conservando volumenes y bind mounts persistentes;
6. espera readiness y repara los volumenes desde los contenedores en ejecucion;
7. ejecuta el bootstrap requerido por cada perfil —checks, migraciones,
   scripts/fixtures y `collectstatic` para Django—;
8. ejecuta el smoke test y solo entonces declara completada la actualizacion.

Seguir ademas la guia especifica de la version cuando exista. Detenerse ante
cualquier fallo de build, readiness, bootstrap, migracion o smoke test.

## Comprobaciones posteriores

Con los contenedores levantados despues de una instalacion o actualizacion,
repetir la reparacion para aplicar propietarios y modos dentro de todos los
volumenes montados:

```bash
bash container_install.sh --action fix-permissions --engine podman \
  --install_conf_map relecov-platform,deployment/settings/relecov-platform_production_settings.txt --install_conf_map relecov-iskylims,deployment/settings/relecov-iskylims_production_settings.txt --install_conf_map apache,deployment/settings/apache_production_settings.txt --install_conf_map nextstrain,deployment/settings/nextstrain_production_settings.txt --install_conf_map samba,deployment/settings/samba_production_settings.txt
```

```bash
podman compose --env-file .env.production.file -f docker-compose.prod.yml ps
podman compose --env-file .env.production.file -f docker-compose.prod.yml logs --tail 200
bash scripts/smoke_test.sh --engine podman --env_file .env.production.file
```

Completar las comprobaciones que corresponden a la topologia seleccionada:

- `relecov-platform`: confirmar su endpoint `/health/` y un flujo representativo de lectura.
- `relecov-iskylims`: confirmar su endpoint `/health/` y un flujo representativo de lectura.
- Apache: confirmar la URL publica registrada, DNS/TLS, proxy, cabeceras reenviadas y el endpoint restringido de server-status.
- Nextstrain: confirmar la ruta publica y cada dataset o narrativa esperados tras cargar los datos Auspice revisados.
- Samba: en cada modo habilitado, confirmar acceso autenticado y un flujo representativo de lectura/escritura desde un cliente aprobado.

Verificar tambien correo, tareas programadas y los flujos propios documentados
por la aplicacion. Registrar URL y resultados junto con estado, imagenes y
revision desplegada.

## Rollback

Si el esquema y los formatos persistentes siguen siendo compatibles, desplegar
la revision anterior registrada y repetir las pruebas:

```bash
bash container_install.sh --action upgrade --engine podman \
  --git_revision <revision-anterior> \
  --install_conf_map relecov-platform,deployment/settings/relecov-platform_production_settings.txt --install_conf_map relecov-iskylims,deployment/settings/relecov-iskylims_production_settings.txt --install_conf_map apache,deployment/settings/apache_production_settings.txt --install_conf_map nextstrain,deployment/settings/nextstrain_production_settings.txt --install_conf_map samba,deployment/settings/samba_production_settings.txt
```

Si no son compatibles, detener escrituras y restaurar el punto completo:

```bash
podman compose --env-file .env.production.file -f docker-compose.prod.yml down
# Restaurar directamente las bases externas. Para una base gestionada por
# Compose, arrancar <servicio>-db, esperar su healthcheck e importar desde él.
mysql --host=<db-host> --port=<db-port> --user=<db-user> --password \
  <db-name> < "$BACKUP_DIR/database.sql"
podman volume import <volumen-documents> "$BACKUP_DIR/documents.tar"
podman volume import <volumen-static> "$BACKUP_DIR/static.tar"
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

Restaurar todos los ficheros de ajustes protegidos y desplegar la revision
anotada en `git-revision.txt`. `fix-permissions` regenera
`.env.production.file` antes de cualquier restauracion gestionada por un
add-on. Arrancar y validar antes de reabrir el servicio. Los volumenes deben
existir y estar vacios antes de `podman volume import`; recrearlos con Compose
cuando sea necesario.

## Reparar permisos

Ejecutar esta accion cuando:

- se hayan creado o restaurado bind mounts o volumenes;
- se hayan recreado contenedores manualmente;
- hayan cambiado `APP_UID`, `APP_GID` o el usuario rootless;
- existan errores de escritura en logs, documentos, static o configuracion;
- SELinux rechace un bind mount revisado;
- Apache o la aplicacion fallen por propietarios/modos incorrectos.

Primera fase, incluso con los contenedores detenidos:

```bash
bash container_install.sh --action fix-permissions --engine podman \
  --install_conf_map relecov-platform,deployment/settings/relecov-platform_production_settings.txt --install_conf_map relecov-iskylims,deployment/settings/relecov-iskylims_production_settings.txt --install_conf_map apache,deployment/settings/apache_production_settings.txt --install_conf_map nextstrain,deployment/settings/nextstrain_production_settings.txt --install_conf_map samba,deployment/settings/samba_production_settings.txt
```

Esta accion no construye imagenes, no migra la base de datos y no borra datos.
Con los contenedores detenidos repara los bind mounts accesibles desde el host.
Arrancar y repetirla para reparar tambien los volumenes montados:

```bash
podman compose --env-file .env.production.file -f docker-compose.prod.yml up -d
bash container_install.sh --action fix-permissions --engine podman \
  --install_conf_map relecov-platform,deployment/settings/relecov-platform_production_settings.txt --install_conf_map relecov-iskylims,deployment/settings/relecov-iskylims_production_settings.txt --install_conf_map apache,deployment/settings/apache_production_settings.txt --install_conf_map nextstrain,deployment/settings/nextstrain_production_settings.txt --install_conf_map samba,deployment/settings/samba_production_settings.txt
```

## Operaciones utiles

```bash
podman compose --env-file .env.production.file -f docker-compose.prod.yml ps
podman compose --env-file .env.production.file -f docker-compose.prod.yml logs --tail 200
podman compose --env-file .env.production.file -f docker-compose.prod.yml up -d
podman compose --env-file .env.production.file -f docker-compose.prod.yml restart
podman compose --env-file .env.production.file -f docker-compose.prod.yml down
```

### Servicio Django `relecov-platform`

```bash
# Logs separados del servicio.
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  logs --tail 200 relecov-platform

# Entrar al contenedor.
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-platform bash

# Regenerar static sin ejecutar migraciones.
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-platform bash -lc \
  'cd "$INSTALL_PATH" && source virtualenv/bin/activate && python manage.py collectstatic --noinput'

# Diagnostico previo a una recuperacion de bootstrap.
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-platform bash -lc \
  'cd "$INSTALL_PATH" && source virtualenv/bin/activate && python manage.py check --deploy && python manage.py showmigrations --plan'
```

La recuperacion preferida es corregir la causa y repetir
`container_install.sh --action install|upgrade` con la misma revision y
configuracion protegida. Si el instalador no puede completarse y el responsable
autoriza un bootstrap manual despues del backup:

```bash
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-platform bash -lc \
  'cd "$INSTALL_PATH" && source virtualenv/bin/activate && python manage.py migrate --noinput && python manage.py collectstatic --noinput'
```

Registrar este procedimiento excepcional y ejecutar despues el smoke test.

### Servicio Django `relecov-iskylims`

```bash
# Logs separados del servicio.
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  logs --tail 200 relecov-iskylims

# Entrar al contenedor.
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-iskylims bash

# Regenerar static sin ejecutar migraciones.
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-iskylims bash -lc \
  'cd "$INSTALL_PATH" && source virtualenv/bin/activate && python manage.py collectstatic --noinput'

# Diagnostico previo a una recuperacion de bootstrap.
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-iskylims bash -lc \
  'cd "$INSTALL_PATH" && source virtualenv/bin/activate && python manage.py check --deploy && python manage.py showmigrations --plan'
```

La recuperacion preferida es corregir la causa y repetir
`container_install.sh --action install|upgrade` con la misma revision y
configuracion protegida. Si el instalador no puede completarse y el responsable
autoriza un bootstrap manual despues del backup:

```bash
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-iskylims bash -lc \
  'cd "$INSTALL_PATH" && source virtualenv/bin/activate && python manage.py migrate --noinput && python manage.py collectstatic --noinput'
```

Registrar este procedimiento excepcional y ejecutar despues el smoke test.

### Servicio Apache

```bash
# Logs separados de Apache y validacion de configuracion.
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  logs --tail 200 relecov-platform-apache
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-platform-apache httpd -t

# Estado restringido; usar valores del fichero protegido.
APACHE_PORT='CHANGE_ME'
SERVER_STATUS_SERVER_NAME='localhost'
curl --fail --show-error \
  --header "Host: $SERVER_STATUS_SERVER_NAME" \
  "http://127.0.0.1:$APACHE_PORT/server-status?auto"
```

Para diagnosticos SELinux y ModSecurity, comprobar el bind de logs antes de
reiniciar:

```bash
ls -ldZ /var/log/local/relecov-platform/apache
```

Si aparece `ModSecurity: Failed to open debug log file`, conservar el fichero
para diagnostico, ejecutar `fix-permissions` y reiniciar. Si hay que sustituir
el inode, moverlo primero a un backup en vez de borrarlo.

### Cargar datos de Nextstrain

El instalador crea y conserva el volumen `nextstrain_data`, pero no selecciona
ni descarga datasets. Copiar los datos Auspice revisados mediante el servicio
en ejecucion para escribir en el volumen montado:

```bash
NEXTSTRAIN_SOURCE='/srv/relecov-nextstrain-data'
NEXTSTRAIN_DATA_DIR='/data' # Debe coincidir con la configuracion protegida.
test -d "$NEXTSTRAIN_SOURCE"
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  cp "$NEXTSTRAIN_SOURCE/." "relecov-platform-nextstrain:$NEXTSTRAIN_DATA_DIR/"
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec relecov-platform-nextstrain find "$NEXTSTRAIN_DATA_DIR" -maxdepth 2 -type f
```

Usar `docker` en lugar de `podman` cuando corresponda. La copia no elimina
datasets antiguos: realizar primero un backup y retirar ficheros obsoletos de
forma explicita. No borrar el volumen durante una actualizacion normal.

```bash
podman compose --env-file .env.production.file -f docker-compose.prod.yml \
  exec -T relecov-platform-nextstrain tar -C /data -czf - . > nextstrain-data.tar.gz
```

Verificar finalmente la URL publica y todos los datasets o narrativas esperados.

## Notas de permisos

- Ejecutar siempre Podman y el instalador con el mismo usuario rootless.
- No usar `sudo container_install.sh` ni cambiar propietarios dentro del storage
  de Podman.
- Mantener estables los UID/GID de runtime entre actualizaciones.
- Revisar etiquetas SELinux y propietarios de bind mounts mediante
  `fix-permissions`.
- Preservar evidencias y backups antes de cualquier recuperacion destructiva.
