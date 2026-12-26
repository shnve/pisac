# Runbook Vivo de Pase a Producción — PISAC `v1.1.0`

- **Sistema:** PISAC (*Plataforma de Información de Seguridad Acuática* — SHOMAR Venezuela)
- **Línea base en producción actual:** `ping-api v1.0.5` / `ping-web v1.0.4` (incluye el rebranding institucional `SHN -> SHOMAR` con `DB.Data.SHOMAR.Institutional_Rebrand` en `v1.0.4` y el onboarding de manual institucional `db.schemes-shomar-user-manual-onboarding.xml` en `ping-api v1.0.5`)
- **Rama candidata:** `release/v1.1.0` en `ping-api` y `ping-web`
- **Estado del documento:** `VIVO` — Consolidado con los pasos confirmados de **`v1.0.4` / `v1.0.5` (`SHOMAR`)**, **`spec-001`**, **`spec-002`**, **`spec-003`**, **`spec-004`**, **`spec-005` (`ping-api + ping-web`)**, **`spec-006` (`Etapas 3A..3D`, verificado en `192.168.2.182` para pase a `192.168.2.183`)**, **`spec-007` (`V11-19`, CI y SBOM CycloneDX en GitHub Actions)**, **`spec-008` (`V11-10`, `V11-20..22`, certificación S-100/SECOM, extractor BLUEMAP y `CHANGELOG.md` EUPL v1.2)** y **`spec-009` (`Distribución Automática por Correo PDF / S-124 en Inglés`)**.
- **Tiempo estimado de reversión (*rollback*):** `< 5 minutos` (hasta `spec-009` solo se añaden *changesets* 100 % aditivos —`db.schemes-shomar-secom-spatial-indexes.xml`, `s100_signature_audit_log` en `db.schemes-shomar-signature-audit.xml` y `distribution_recipient` / `distribution_recipient_serie` en `db.schemes-shomar-distribution-recipients.xml`—, compatibles sin cambios de columnas previas con `ping-api v1.0.5` / `ping-web v1.0.4`).

---

## 1. Pre-requisitos y Respaldos (BD, `.env`, Keystore S-100)

Ejecutar **antes** de detener servicios o actualizar código en el servidor productivo:

1. **Verificación de estado previo y etiquetas activas (`ping-api v1.0.5` / `ping-web v1.0.4`):**
   ```bash
   git -C /home/pisac/pisac_prod/ping-api describe --tags --always
   git -C /home/pisac/pisac_prod/ping-web describe --tags --always
   sudo systemctl status ping-api nginx --no-pager
   docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
   ```
2. **Respaldo de bases de datos PostgreSQL (`ping_api_db` y `ping_keycloak_db`):**
   - Generar volcado lógico con `pg_dump -Fc` (formato *custom* comprimido) tanto de la base geoespacial `ping-api` como de la base dedicada de Keycloak (`ping_keycloak_db`), verificando tamaño no nulo (`> 0` bytes) y cifrado con `age` según la política operativa de respaldos.
   - Registrar el último `id` ejecutado en `databasechangelog` para confirmar que `DB.Data.SHOMAR.Institutional_Rebrand` (`db.data-shomar-rebrand.xml`, `v1.0.4`) y `db.schemes-shomar-user-manual-onboarding.xml` (`v1.0.5`) ya figuran como `EXECUTED`:
     ```bash
     docker exec -i ping_api_db psql -U ping-api -d ping-api -c \
       "SELECT id, author, filename, orderexecuted, md5sum FROM databasechangelog ORDER BY orderexecuted DESC LIMIT 5;"
     ```
3. **Respaldo de archivos `.env`, configuraciones Nginx/systemd y artefactos previos (`.jar` y bundle web):**
   ```bash
   STAMP="$(date -u +%Y%m%dT%H%M%SZ)"
   sudo install -d -m 0700 "/DATA/pisac/backups/pre-v1.1.0-${STAMP}"
   sudo cp -a /home/pisac/pisac_prod/ping-api/.env "/DATA/pisac/backups/pre-v1.1.0-${STAMP}/ping-api.env"
   sudo cp -a /home/pisac/pisac_prod/ping-api/db/.env "/DATA/pisac/backups/pre-v1.1.0-${STAMP}/db.env"
   sudo cp -a /home/pisac/pisac_prod/ping-api/target/ping-api-*.jar "/DATA/pisac/backups/pre-v1.1.0-${STAMP}/"
   sudo cp -a /var/www/pisac/browser "/DATA/pisac/backups/pre-v1.1.0-${STAMP}/browser-v1.0.4"
   sudo cp -a /etc/nginx/sites-available/pisac /etc/nginx/snippets "/DATA/pisac/backups/pre-v1.1.0-${STAMP}/"
   sudo cp -a /etc/systemd/system/ping-api.service* "/DATA/pisac/backups/pre-v1.1.0-${STAMP}/"
   ```
4. **Custodia y verificación del almacén criptográfico S-100 / SECOM (`keystore`):**
   - Confirmar que `/DATA/pisac/secom/secom_keystore.jks` existe fuera del repositorio, mantiene propietario `pisac:pisac` y permisos `0600`, y respaldarlo en el directorio cifrado de pre-pase:
     ```bash
     ls -l /DATA/pisac/secom/secom_keystore.jks
     sudo cp -a /DATA/pisac/secom/secom_keystore.jks "/DATA/pisac/backups/pre-v1.1.0-${STAMP}/"
     ```
5. **Pre-requisitos del host (`spec-002` `A.3` + `spec-009` Java2D headless):**
   - Usuario dedicado `pisac` **sin `sudo`** y **fuera del grupo `docker`** (`id pisac`), con **GDAL nativo** instalado en el host (`gdalinfo --version`, `>= 3.8`) si se mantiene activo el drop-in `ping-api-endurecimiento.conf` (`PrivateTmp=yes`).
   - Paquetes de fuentes TrueType del sistema disponibles (`fontconfig` y `fonts-dejavu-core`: verificar con `fc-list | head -n 5`) para el renderizado Java2D headless (`-Djava.awt.headless=true`) del recuadro cartográfico en boletines PDF (`WarningEnglishPdfService`).
   - Directorio `/DATA/pisac/dumps` creado con permisos para `pisac:pisac` (`HeapDumpPath` en `ping-api.service`).
6. **Respaldo previo del volumen Docker `db_geoserver_data` (`spec-006` `DA-5`, `192.168.2.183`):**
   - Además del respaldo de `/var/www/pisac/browser` y `/etc/nginx/snippets/pisac-seguridad.conf` ejecutado en el punto 3, respaldar el volumen `db_geoserver_data` antes de recrear `geoserver_local` (GeoServer no garantiza *downgrade* del `data_dir`):
     ```bash
     docker run --rm -v db_geoserver_data:/data:ro -v "/DATA/pisac/backups/pre-v1.1.0-${STAMP}:/backup" \
       alpine tar -czf /backup/db_geoserver_data.tar.gz -C /data .
     ls -lh "/DATA/pisac/backups/pre-v1.1.0-${STAMP}/db_geoserver_data.tar.gz" \
            "/DATA/pisac/backups/pre-v1.1.0-${STAMP}/snippets/pisac-seguridad.conf"
     ```
7. **Prerrequisito `DA-9` de lista negra antes de `docker compose up -d` (`spec-006`, `192.168.2.183`):**
   - Confirmar que `db/keycloak-password-blacklist.txt` exista como **archivo regular** (`LF`, no vacío) en `183` **ANTES** de levantar contenedores, para evitar que Docker cree un directorio vacío en el *bind mount* `:ro`:
     ```bash
     test -f /home/pisac/pisac_prod/ping-api/db/keycloak-password-blacklist.txt && \
       wc -l /home/pisac/pisac_prod/ping-api/db/keycloak-password-blacklist.txt
     ```
   - Confirmar también en `/home/pisac/pisac_prod/ping-api/.env` que `SMTP_HOST=mail.shn.gob.ve` (nunca `localhost:1025`, ya que `mailpit` se retira del Compose productivo), `PING_PORTAL_URL=https://pisac.shn.gob.ve` (utilizada en enlaces y código QR de los boletines PDF en inglés) y `GEOSERVER_URL=http://localhost:8082/geoserver` (o `http://127.0.0.1:8082/geoserver`).

---

## 2. Variables de Entorno (`.env`) y Nginx

### 2.1 Variables nuevas y actualizadas en `ping-api/.env` (`v1.0.4`/`v1.0.5` + `spec-002` + `spec-009`)

Verificar o añadir en `/home/pisac/pisac_prod/ping-api/.env` (conservando permisos `0600` y finales de línea `LF`, sin exponer secretos en línea de comandos):

```dotenv
# URL pública del portal y GeoServer interno verificados para QR, enlaces y captura WMS de boletines PDF (spec-009)
PING_PORTAL_URL=https://pisac.shn.gob.ve
GEOSERVER_URL=http://localhost:8082/geoserver

# Remitente institucional alineado con v1.0.4 (SHOMAR; dominios @shn.gob.ve intactos)
SMTP_FROM_DISPLAY_NAME=PISAC - SHOMAR Venezuela

# Perímetro, timeouts SQL, Anti-SSRF y nivel de trazas seguros por defecto (spec-002)
SERVER_ADDRESS=127.0.0.1
PING_INTERNAL_API_ENABLED=false
DB_CONNECTION_TIMEOUT_MS=10000
DB_STATEMENT_TIMEOUT_MS=30000
GEOREGULATIONS_LINK_CONNECT_TIMEOUT_MS=5000
GEOREGULATIONS_LINK_READ_TIMEOUT_MS=5000
GEOREGULATIONS_LINK_MAX_REDIRECTS=3
PING_API_JPA_SHOW_SQL=false
PING_LOG_LEVEL_SHOMPING=info
PING_LOG_LEVEL_SECURITY=warn
PING_LOG_LEVEL_KEYCLOAK=warn
PING_LOG_LEVEL_JDBC=warn
PING_LOG_LEVEL_HIBERNATE=warn

# Imagen GDAL fijada por digest (spec-006 3C; solo fallback si no hay GDAL nativo en el host)
GDAL_DOCKER_IMAGE=ghcr.io/osgeo/gdal:ubuntu-full-3.8.4@sha256:4826cdfe7c9b3412c40f40a752d3d83e6a1712c3ea49c75639ed1b7dbab5c64a
```

> **Nota sobre `PING_SERVICES_URL` (`spec-003` D-8):** el cambio `PING_SERVICES_URL=http://localhost:8180/auth` en `.env.example` aplica a **estaciones de desarrollo local** para paridad con el proxy `/auth` de Angular. En producción verificar que `PING_SERVICES_URL` / `PING_SERVICES_EXT_URL` conserve la ruta `/auth` ya operativa del servidor (`https://pisac.shn.gob.ve/auth` o `http://127.0.0.1:8180/auth` según el perfil activo).

### 2.2 Nginx: cierre de `/internal/`, buffers OIDC y cabeceras del iframe Silent SSO (`spec-002` + `spec-003`)

1. **Sincronizar snippet de seguridad [db/servidor/nginx-seguridad.conf](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/servidor/nginx-seguridad.conf):**
   ```bash
   sudo cp /home/pisac/pisac_prod/ping-api/db/servidor/nginx-seguridad.conf /etc/nginx/snippets/pisac-seguridad.conf
   ```
2. **Confirmar defensas activas en `/etc/nginx/snippets/pisac-seguridad.conf` y `/etc/nginx/sites-available/pisac`:**
   - **Bloqueo en borde de rutas internas y diagnóstico (`spec-002` `A.2`):**
     - `location ^~ /internal/ { return 404; }` (complementado en backend por `server.address=127.0.0.1`, `@ConditionalOnProperty` deshabilitado por defecto y `.requestMatchers("/internal/**").denyAll()`).
     - `location ^~ /actuator/ { return 404; }`.
   - **Compatibilidad exacta de cabeceras con `/assets/auth/silent-check-sso.html` (`spec-003` §3.5 — sin relajar CSP):**
     - Tanto el portal (`https://pisac.shn.gob.ve`), Keycloak (`https://pisac.shn.gob.ve/auth/...`) como el archivo estático `/assets/auth/silent-check-sso.html` se sirven bajo **el mismo origen HTTPS**.
     - Mantener intactas las cabeceras de `pisac-seguridad.conf`:
       - `X-Frame-Options "SAMEORIGIN" always;`
       - `Content-Security-Policy "... child-src 'self' blob:; frame-ancestors 'self'; ..."` (el iframe oculto usa `sandbox="allow-same-origin"` sin `allow-scripts`, por lo que no ejecuta JS embebido y cumple estrictamente `SAMEORIGIN` y `frame-ancestors 'self'`).
     - **Importante en Nginx:** verificar que ningún `location` que sirva `/assets/` defina un `add_header` propio (p. ej. `Cache-Control`) sin re-incluir las cabeceras de seguridad, o que no altere `X-Frame-Options: DENY`, ya que Nginx descarta los `add_header` heredados del bloque `server` cuando un `location` declara `add_header`.
   - **Cabeceras de proxy hacia Keycloak (`/auth/`):**
     - Confirmar `proxy_set_header X-Forwarded-Proto $scheme;` (`https`) hacia `127.0.0.1:8180` para que Keycloak (`KC_PROXY_HEADERS=xforwarded`) emita las cookies `KEYCLOAK_IDENTITY` y `KEYCLOAK_SESSION` de primera parte con atributo `Secure`.
   - **Validar y recargar Nginx:**
     ```bash
     sudo nginx -t && sudo systemctl reload nginx
     ```
3. **Parcheo de binario Nginx (`USN-9159-1`), `proxy_hide_header` y verificación sin duplicados en `192.168.2.183` (`spec-006` Etapa 3D):**
   - Confirmar que el `pisac-seguridad.conf` copiado incluya `proxy_hide_header X-Content-Type-Options;`, `proxy_hide_header X-Frame-Options;` y `proxy_hide_header Referrer-Policy;` a nivel `server` antes de los `location` internos, y que **ningún `location` con `proxy_pass` defina `add_header` propio** (en el sitio solo `location ^~ /map/` define `add_header` para estáticos desde `/srv/mapa/`, sin `proxy_pass`).
   - Verificar versión del paquete del sistema: `dpkg-query -W nginx` debe ser **`>= 1.24.0-2ubuntu7.20`** (`USN-9159-1`). Si se actualiza el paquete `nginx`, ejecutar **`sudo systemctl restart nginx`** (no solo `reload`) para reemplazar el proceso maestro; si solo se recarga configuración (`reload`), esperar **2–3 s** para drenar *workers* antiguos antes de probar con `curl`.
   - Recordar activar `Strict-Transport-Security` (HSTS) **solo** en el bloque `listen 443 ssl` con el certificado TLS definitivo operativo.
   - Validar cabeceras usando `Host: pisac.shn.gob.ve` (no `127.0.0.1` directo si `default_server` responde `503`), confirmando que `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN` y `Referrer-Policy: strict-origin-when-cross-origin` salgan **UNA sola vez**:
     ```bash
     sleep 3
     for PATH_CHECK in \
       "/api/cartography/band-extents" \
       "/admin-api/public-users" \
       "/geoserver/web/" \
       "/auth/realms/ping-pro/.well-known/openid-configuration"; do
       echo "=== ${PATH_CHECK} ==="
       curl -skI --resolve pisac.shn.gob.ve:443:127.0.0.1 "https://pisac.shn.gob.ve${PATH_CHECK}" \
         | grep -iE "^(HTTP/|x-content-type-options:|x-frame-options:|referrer-policy:|cache-control:)"
     done
     ```

---

## 3. Keycloak (Lista Negra `shomar*`, `keycloak-seguridad-sesion.sh`, Paridad `/auth` y Tema `pisac`)

1. **Actualizar el tema institucional `pisac` (`v1.0.4` + `spec-002` `V11-15`):**
   - Asegurar que el contenedor de Keycloak productivo monte la versión actualizada de `ping-api/db/keycloak-themes/pisac` (incluye logos `SHOMAR - OCHINA`, plantillas de correo y el cuadro bilingüe ES/EN `pisac-password-rules` con la lista blanca de 17 caracteres especiales `! @ # $ % ^ & * ( ) - _ = + . , ?`).
   - Confirmar que Keycloak corre bajo ruta relativa `/auth` (`KC_HTTP_RELATIVE_PATH=/auth` en `docker-compose.keycloak-prod.yml`) y escuchando únicamente en `127.0.0.1:8180`.
2. **Verificar *Valid Redirect URIs* y cabeceras del cliente `ping-web` para Silent SSO (`spec-003` §3.5 y §8.1):**
   - En ambos *realms* (`ping-pro` y `ping-public`), verificar que `redirectUris` del cliente `ping-web` cubra `https://pisac.shn.gob.ve/assets/auth/silent-check-sso.html` (cubierto si ya existe `https://pisac.shn.gob.ve/*`; en caso contrario, añadir la URI explícita).
   - Confirmar que *Realm Settings -> Security Defenses -> Headers* conserve los valores por defecto (`X-Frame-Options: SAMEORIGIN`, `Content-Security-Policy: frame-src 'self'; frame-ancestors 'self'; object-src 'none';`).
3. **Instalar `pisac-blacklist.txt` (con variantes `shn*` y `shomar*`) y ejecutar `keycloak-seguridad-sesion.sh` (`spec-002` + `v1.0.4`):**
   - Verificar que `ping-api/db/keycloak-password-blacklist.txt` esté en `LF` e incluya `shn@123456`, `shn12345678!`, `shomar@123456` y `shomar12345678!`.
   - Ejecutar de forma idempotente el script pasando la credencial por variable de entorno (sin dejarla en `history` si se carga desde variable protegida o `read -rs`). **En `192.168.2.183` ejecutar SIN sufijo `(DEV)` en `KC_SMTP_DISPLAY_NAME`** (usar el nombre productivo por defecto `PISAC - SHOMAR Venezuela`):
     ```bash
     # Confirmar montaje de solo lectura (RW=false) tras levantar el contenedor (spec-006 DA-9)
     docker inspect -f '{{range .Mounts}}{{if eq .Destination "/opt/keycloak/data/password-blacklists/pisac-blacklist.txt"}}RW={{.RW}}{{end}}{{end}}' ping_keycloak

     cd /home/pisac/pisac_prod/ping-api/db
     read -rsp "KC_ADMIN_PASSWORD: " KC_ADMIN_PASSWORD && echo
     export KC_ADMIN_PASSWORD
     KC_SERVER_URL="http://localhost:8080/auth" \
       ./keycloak-seguridad-sesion.sh ping_keycloak
     unset KC_ADMIN_PASSWORD
     ```
   - **Qué aplica este script en `ping-pro` y `ping-public`:**
     - Con el montaje `:ro` activo (`spec-006` `D-7`), detecta el volumen en `docker inspect` y **omite `docker cp`** (`>> Lista negra montada en solo lectura; se omite docker cp`), conservando `docker cp` solo como respaldo si el montaje no existiera.
     - Fija `passwordPolicy`: `length(10) and upperCase(1) and lowerCase(1) and digits(1) and specialChars(1) and regexPattern(^[A-Za-z0-9!@#$%^&*\x28\x29_=+.,?-]{10,128}$) and notUsername(undefined) and notEmail(undefined) and passwordHistory(5) and passwordBlacklist(pisac-blacklist.txt)`.
     - Activa rotación de refresh tokens (`revokeRefreshToken=true`, `refreshTokenMaxReuse=0`), timeouts de inactividad (`600 s` `ping-pro` / `1800 s` `ping-public`), protección anti-fuerza bruta y `pkce.code.challenge.method=S256` en `ping-web`.
     - Mapea los roles estrictamente necesarios (`functional-admin`, `service-user` y `realm-management` del service account de `ping-admin`) y desactiva `fullScopeAllowed=false` en `ping-web` y `ping-admin`.
     - Alinea `smtpServer.fromDisplayName` y `smtpServer.replyToDisplayName` a `PISAC - SHOMAR Venezuela` (si SMTP ya está configurado en el realm).

---

## 4. Despliegue de Contenedores Docker, `ping-api` y `ping-web`

### 4.0 Contenedores de Soporte fijados por `@sha256` y ClamAV (`spec-006` Etapa 3C, `192.168.2.183`)

1. **Actualizar servicios productivos con `--remove-orphans` (retira `ping-mailpit` si existiera) y `clamav`:**
   ```bash
   cd /home/pisac/pisac_prod/ping-api
   git checkout release/v1.1.0   # o tag v1.1.0 en el corte final
   test -f db/keycloak-password-blacklist.txt

   # Pre-descarga y recreación controlada en producción (incluye keycloak_db PostgreSQL 16 dedicado)
   docker compose -f db/docker-compose.prod.yml -f db/docker-compose.keycloak-prod.yml pull
   docker compose -f db/docker-compose.prod.yml -f db/docker-compose.keycloak-prod.yml up -d --remove-orphans
   docker compose -f clamav/docker-compose.yml pull
   docker compose -f clamav/docker-compose.yml up -d
   docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}"
   ```
2. **Verificar JDK `21.0.13.1` LTS (Java4Shell `CA-C5`) e inactividad de `opentelemetry-javaagent.jar` en GeoServer:**
   ```bash
   docker exec ping_keycloak java -version 2>&1 | head -n 2
   docker exec geoserver_local java -version 2>&1 | head -n 2
   # Confirmar ausencia de -javaagent para opentelemetry-javaagent.jar en la JVM de GeoServer
   docker exec geoserver_local sh -c 'tr "\0" " " < /proc/1/cmdline; echo' | grep -v "javaagent"
   ```

### 4.1 Backend `ping-api` (Liquibase, Etapa 3D y migración aditiva sobre la línea base `v1.0.5`)

1. **Delta Liquibase verificado entre `v1.0.5` (en producción) y `release/v1.1.0` (`spec-001..009`):**
   - En producción (`v1.0.5`) ya se encuentran aplicados tanto `DB.Data.SHOMAR.Institutional_Rebrand` (`db.data-shomar-rebrand.xml`, `v1.0.4`) como `db.schemes-shomar-user-manual-onboarding.xml` (`v1.0.5`), sin edición de ningún *changeset* histórico (paridad MD5 intacta en `databasechangelog`, con `LF` garantizado por `.gitattributes`).
   - `git -C ping-api diff v1.0.5 release/v1.1.0 -- src/main/resources/db/` añade **únicamente** cuatro migraciones 100 % aditivas:
     1. `db.schemes-shomar-secom-spatial-indexes.xml` (`DB.Schemes.SHOMAR.Secom.SpatialAndTemporalIndexes`, introducida en `spec-004`): índices funcionales GiST `ST_Transform(geom, 4326)` y B-tree.
     2. `db.schemes-shomar-signature-audit.xml` (`DB.Schemes.SHOMAR.Secom.S100SignatureAuditLog`, introducida en `spec-005`): tabla independiente *append-only* `s100_signature_audit_log` y sus 3 índices B-tree.
     3. `db.schemes-shomar-distribution-recipients.xml` (`DB.Schemes.SHOMAR.Distribution.Recipients`, introducida en `spec-009`): tablas independientes `distribution_recipient` y `distribution_recipient_serie` (con `ON DELETE CASCADE` e índices B-tree), sin modificar tablas ni tipos de columna existentes (`spring.jpa.hibernate.ddl-auto=validate` valida limpio).
     4. `db.schemes-shn-bulletins-index.xml` (`DB.Schemes.SHN.Bulletins.PartialPubTimeIndex`, módulo público de Boletines Mensuales y Anuales): índice parcial `idx_warning_bulletin_pubtime` sobre `warning (publication_time DESC, serie_id, status) WHERE status IN ('PUBLISHED', 'CANCELLED') AND publication_time IS NOT NULL` (100 % compatible con rollback `< 5 min` a `v1.0.5`).
   - *(Ver en §6 `intent-004`, `intent-005` e `intent-009` los comandos `psql` de comprobación post-arranque).*
2. **Compilación y actualización de unidad `systemd` (`spec-002` `A.3`):**
   ```bash
   cd /home/pisac/pisac_prod/ping-api
   git checkout release/v1.1.0   # o tag v1.1.0 en el corte final
   mvn clean package -DskipTests

   # Actualizar plantilla systemd (User=pisac, -Djava.awt.headless=true, -Duser.timezone=UTC, -Dserver.address=127.0.0.1, niveles WARN/INFO).
   # Conservar -XX:-UseBASE64Intrinsics en ping-api.service (o en su drop-in) como defensa en profundidad.
   grep -F -- "-XX:-UseBASE64Intrinsics" db/servidor/ping-api.service /etc/systemd/system/ping-api.service* || true
   sudo cp db/servidor/ping-api.service /etc/systemd/system/ping-api.service
   sudo systemctl daemon-reload
   sudo systemctl restart ping-api

   # Esperar con polling a /actuator/health (el arranque completo supera ~12 s) — CA-A2
   for i in $(seq 1 30); do
     if curl -fsS http://127.0.0.1:8080/actuator/health | grep -q '"status":"UP"'; then
       echo "ping-api UP (${i}s)"; break
     fi
     sleep 2
   done

   # Validar Cache-Control público en band-extents y rate limiter CA-A5 (5 x HTTP 400 de 604 B + 6.ª = HTTP 429 de 0 B)
   curl -fsSI http://127.0.0.1:8080/api/cartography/band-extents | grep -i "^cache-control:"
   for i in 1 2 3 4 5 6; do
     curl -s -o /dev/null -w "intento ${i}: HTTP %{http_code} (%{size_download} B)\n" \
       -X POST http://127.0.0.1:8080/api/users -H "Content-Type: application/json" -d '{}'
   done

   # Verificar aplicación del 4.º changeset aditivo de Boletines e índice parcial en PostgreSQL
   docker exec -i ping_api_db psql -U ping-api -d ping-api -c \
     "SELECT id, author, exectype, dateexecuted FROM databasechangelog WHERE id = 'DB.Schemes.SHN.Bulletins.PartialPubTimeIndex';"
   docker exec -i ping_api_db psql -U ping-api -d ping-api -c \
     "SELECT indexname FROM pg_indexes WHERE tablename = 'warning' AND indexname = 'idx_warning_bulletin_pubtime';"
   ```

### 4.2 Frontend `ping-web` (Tokens OIDC en memoria y Silent SSO — `spec-003`)

1. **Compilación endurecida sin *source maps*:**
   ```bash
   cd /home/pisac/pisac_prod/ping-web
   git checkout release/v1.1.0   # o tag v1.1.0 en el corte final
   npm ci
   npm run build:prod -- --progress=false
   # Confirmar ausencia total de source maps y presencia del HTML de Silent SSO
   test -z "$(find dist/ping-web/browser -name '*.map')"
   test -f dist/ping-web/browser/assets/auth/silent-check-sso.html
   ```
2. **Publicación atómica en `/var/www/pisac/browser/`:**
   ```bash
   sudo rsync -a --delete /home/pisac/pisac_prod/ping-web/dist/ping-web/browser/ /var/www/pisac/browser/
   sudo chown -R www-data:www-data /var/www/pisac/browser
   ```
   - **Efecto esperado en usuarios activos (`spec-003` R-4):** los navegadores que tenían sesión abierta con `v1.0.4` limpiarán automáticamente las claves heredadas de `localStorage` (`AuthTokenStore` migración `B.3`); bastará un único clic en «Iniciar sesión» y la cookie SSO de Keycloak reautenticará sin pedir contraseña nuevamente.

---

## 5. Checklist de Verificación Post-Despliegue (*Smoke Test*) y Plan de Rollback

### 5.1 Checklist de Verificación (*Smoke Test*)

- [ ] **Salud y bind local de `ping-api` (`spec-002` `CA-01` / `CA-02`):**
  - `ss -tlnp | grep 8080` muestra escucha **exclusivamente en `127.0.0.1:8080`**.
  - `curl -fsS http://127.0.0.1:8080/actuator/health` devuelve `{"status":"UP"}`.
  - `curl -sk -o /dev/null -w "%{http_code}\n" https://pisac.shn.gob.ve/actuator/health` devuelve **`404`**.
  - `curl -sk -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8080/internal/warnings` devuelve **`403`** y por HTTPS externo **`404`**.
- [ ] **Iframe Silent SSO y paridad `/auth` (`spec-003` `CA-01` / `CA-02`):**
  - `curl -fsSI https://pisac.shn.gob.ve/assets/auth/silent-check-sso.html` devuelve **`200 OK`** con `X-Frame-Options: SAMEORIGIN` y `frame-ancestors 'self'`.
  - Visitante anónimo abre `https://pisac.shn.gob.ve/`: **0** peticiones a `/auth/...` y ningún iframe creado (`QA-01`).
  - Inicio de sesión en `ping-pro` y `ping-public`: en *DevTools -> Application*, ni `localStorage` ni `sessionStorage` contienen `access_token`, `refresh_token`, `id_token`, `authenticated_user` ni cadenas `U2FsdGVkX1...` (`CA-01` / `QA-10`). Solo aparecen metadatos no sensibles (`pisac_has_session`, `pisac_session_realm`, `pisac_auth_epoch`).
  - Recarga `F5` en `/admin/...` (`QA-02`), apertura de segunda pestaña (`QA-03`/`QA-04`) y cierre de sesión propagado entre pestañas en `< 1 s` (`QA-05`).
  - Canal SSE (`/secured-api/events`) operativo tras login y tras `F5` sin conexiones duplicadas (`QA-08`).
- [ ] **Política de contraseñas, lista negra y formulario de registro (`spec-002` `CA-06` + `SHOMAR`):**
  - En `/account/creation`, el texto de ayuda muestra en ES/EN **"Mínimo 10 caracteres"** / **"At least 10 characters"** y la lista de 17 símbolos permitidos.
  - Una contraseña con `/` es rechazada en cliente y en `POST /api/users` (`400`).
  - Una contraseña de lista negra (`shomar@123456` o `pisac@123456`) es rechazada por Keycloak mostrando **un único mensaje de error** debajo del campo Contraseña (sin duplicarse sobre el botón Enviar).
  - Una contraseña válida de 10 caracteres (ej. formato equivalente a `Test1177$$` con correo distinto) registra la cuenta sin error.
- [ ] **Servicios públicos M2M S-124 v2.0.0 y SECOM (`QA-11`):**
  - `curl -fsSI https://pisac.shn.gob.ve/nw/v2/warnings` y `curl -fsSI https://pisac.shn.gob.ve/secom/<serviceInstanceId>/v1/capability` responden `200` sin redirecciones interactivas ni bloqueos.
- [ ] **Gobernanza Criptográfica OHI S-124 / SECOM y Bitácora (`spec-005` `V11-09`):**
  - La tabla `s100_signature_audit_log` existe en `ping_api_db` y registra `DB.Schemes.SHOMAR.Secom.S100SignatureAuditLog` como `EXECUTED` en `databasechangelog`.
  - `GET /admin-api/secom/certificates-status` responde **`403`** sin token o con usuario `service-user`, y **`200 OK`** con JWT de `functional-admin` sin exponer rutas de disco ni secretos.
  - En el portal como `functional-admin`, la vista `/administration/s124-secom` carga el estado X.509 de los certificados activos, el panel de re-firma masiva de advertencias en vigencia y la tabla paginada de bitácora (oculta para `service-user`).
- [ ] **Distribución Automática por Correo en Inglés — PDF / S-124 (`spec-009`):**
  - Las tablas `distribution_recipient` y `distribution_recipient_serie` existen en `ping_api_db` y registran `DB.Schemes.SHOMAR.Distribution.Recipients` como `EXECUTED` en `databasechangelog`.
  - `GET /admin-api/distribution-recipients` y `GET /admin-api/distribution-recipients/eligible-series` responden **`403`** sin token o con usuario `service-user`, y **`200 OK`** con JWT de `functional-admin`.
  - En el portal como `functional-admin`, la vista `/administration/distribution-recipients` carga el catálogo de series con sus indicadores `S-124 + PDF` / `Solo PDF`, bloquea `S124` puro si solo se seleccionan series no elegibles (*Aviso a los Navegantes*) y permite administrar destinatarios activos/inactivos.
  - Al aprobar la publicación (`PUBLISHED`) o cancelación (`CANCELLED`) de un aviso sobre una serie con destinatario activo de prueba, `ping-api` despacha post-commit el correo individual en inglés (`[PISAC - SHOMAR Venezuela] Published: ...` / `CANCELLED: ...`, pie legal SOLAS en inglés y logo `cid:pisac-logo`) adjuntando el Boletín PDF en inglés y/o `124VE00*E.ZIP` en `PUBLISHED`, y exclusivamente `*_CANCELLED.pdf` (sin `.ZIP` antiguo) en `CANCELLED`.
- [ ] **Boletines Mensuales y Anuales Públicos (`/bulletins` y `/api/bulletins/*`):**
  - El changeset `DB.Schemes.SHN.Bulletins.PartialPubTimeIndex` figura como `EXECUTED` en `databasechangelog` y existe el índice parcial `idx_warning_bulletin_pubtime` sobre `warning`.
  - `curl -fsS -o /dev/null -w "%{http_code}\n" https://pisac.shn.gob.ve/bulletins` y `curl -fsS https://pisac.shn.gob.ve/api/bulletins/periods` responden **`200 OK`**, y `curl -sk -o /dev/null -w "%{http_code}\n" "https://pisac.shn.gob.ve/api/bulletins/items?year=2026&status=DRAFT"` responde **`400`** (bloqueo estricto de estados internos).
- [ ] **Identidad institucional `SHOMAR` (`v1.0.4`):**
  - Encabezado, pie de página, Swagger (`/swagger-ui/`), tema de login Keycloak y remitente de correos muestran `SHOMAR`, manteniendo los dominios `@shn.gob.ve` y metadatos técnicos S-100/S-124 intactos.
- [ ] **GeoServer `3.0.2` con *workspace* real (`pisac_shn`) y puerto interno de `192.168.2.183` (`spec-006` Etapa 3C):**
  - Consultar `WMS GetMap` sobre `pisac_shn:cartografia_ve` y `pisac_shn:cartografia_ve_pdf` (contra el puerto loopback configurado en `183`, ej. `127.0.0.1:8082`, y vía `/geoserver/pisac_shn/wms`) verificando `HTTP 200` y **`Content-Type: image/png`** real (no `application/vnd.ogc.se_xml`):
    ```bash
    GEOSERVER_PORT="${GEOSERVER_PORT:-8082}"
    for LAYER in "pisac_shn:cartografia_ve" "pisac_shn:cartografia_ve_pdf"; do
      curl -fsSI "http://127.0.0.1:${GEOSERVER_PORT}/geoserver/pisac_shn/wms?SERVICE=WMS&VERSION=1.1.1&REQUEST=GetMap&LAYERS=${LAYER}&STYLES=&SRS=EPSG:4326&BBOX=-73.5,8.0,-58.0,16.5&WIDTH=256&HEIGHT=256&FORMAT=image/png" \
        | grep -iE "^(HTTP/|content-type:)"
    done
    ```
- [ ] **Aceptación funcional `M-1..M-4` y *smoke test* de dependencias parcheadas (`spec-006` Etapas 3B / 3D):**
  - **`M-1` (Boletín PDF y saneamiento HTML):** descarga de boletín oficial (`pdfMake` + captura atómica WMS por banda) y renderizado limpio de avisos/páginas estáticas con enlaces `target="_blank"` (`OWASP 20260101.1`, `jsoup 1.23.2`, `DOMPurify 3.5.2`).
  - **`M-2` (PDF tabular):** exportación PDF de la tabla de advertencias con `> 1` página (`jsPDF 4.2.1` + `jspdf-autotable 5.0.9`) mostrando pie centrado `n/total`.
  - **`M-3` (Visor cartográfico):** `LocalBasemapService` con `maplibre-gl 5.24.1`, cambio de idioma ES/EN en caliente, sin fronteras ni topónimos políticos y *pan* continuo.
  - **`M-4` (Sesión OIDC PKCE + lista negra `:ro`):** login/refresh/logout con tokens en memoria, `RW=false` en `pisac-blacklist.txt` y rechazo opcional de clave en lista negra (`shomar@123456`).
  - ***Smoke test* de adjuntos, SSE/Kafka y QueryDSL:** carga aceptada de adjunto legítimo (`pdf`/`docx`) y rechazo de extensión suplantada (Tika `3.2.3` + Bouncy Castle `jdk18on 1.86` + ClamAV), recepción de eventos/heartbeat SSE vía Kafka (`lz4-java 1.8.1` / `snappy-java 1.1.10.9`) y consultas filtradas/ordenadas con QueryDSL (`querydsl-jpa 5.1.0` sin `querydsl-apt`/`codegen` en `BOOT-INF/lib`).
- [ ] **Verificación Trivy `CA-A6` en `192.168.2.183` *(opcional, si se ejecuta escaneo local)*:**
  - Extraer `BOOT-INF/lib` del `.jar` en un directorio temporal y usar **`trivy rootfs`** (no `trivy fs`, que no inspecciona JARs anidados dentro del fat-JAR):
    ```bash
    TMP_LIB="$(mktemp -d)"
    unzip -q /home/pisac/pisac_prod/ping-api/target/ping-api-0.36.2.jar 'BOOT-INF/lib/*' -d "$TMP_LIB"
    trivy rootfs --scanners vuln --severity CRITICAL,HIGH "$TMP_LIB"
    rm -rf "$TMP_LIB"
    ```
  - Comparar contra la línea base certificada en `182`: **`3 CRITICAL / 16 HIGH`** en `ping-api` (`CVE-2026-22732` mitigado + residuales diferidos a `v1.2.0` en `spec-006` §9.2.3.D), **`0 CRITICAL / 34 HIGH`** en `ping-web` y **`0 CRITICAL / 4 HIGH`** en Keycloak `26.8.2` (más el riesgo residual documentado de `opentelemetry-javaagent.jar` inactivo sin `-javaagent` en GeoServer `3.0.2`).

### 5.2 Plan de Rollback (`< 5 minutos`)

Aplicable de inmediato si falla cualquier punto crítico del *smoke test* (respecto a la línea base productiva `v1.0.5`, hasta `spec-009` solo se añaden índices en `db.schemes-shomar-secom-spatial-indexes.xml` y las tablas nuevas no referenciadas por entidades heredadas `s100_signature_audit_log` en `db.schemes-shomar-signature-audit.xml` y `distribution_recipient` / `distribution_recipient_serie` en `db.schemes-shomar-distribution-recipients.xml`, sin alterar tablas ni columnas previas; Hibernate `ddl-auto=validate` ignora tablas adicionales no mapeadas, por lo que el `.jar` de `v1.0.5` arranca sin restaurar BD ni perder registros):

1. **Revertir Frontend (`ping-web`) a `v1.0.4`:**
   ```bash
   sudo rsync -a --delete "/DATA/pisac/backups/pre-v1.1.0-${STAMP}/browser-v1.0.4/" /var/www/pisac/browser/
   ```
   *(Los usuarios recuperan sesión automáticamente con la cookie SSO activa de Keycloak).*
2. **Revertir Backend (`ping-api`) a `v1.0.5`:**
   ```bash
   sudo cp -a "/DATA/pisac/backups/pre-v1.1.0-${STAMP}/ping-api.env" /home/pisac/pisac_prod/ping-api/.env
   sudo cp -a "/DATA/pisac/backups/pre-v1.1.0-${STAMP}/ping-api-"*.jar /home/pisac/pisac_prod/ping-api/target/
   sudo systemctl restart ping-api
   ```
3. **Revertir `fullScopeAllowed` o política en Keycloak (solo si el incidente fuera de scopes JWT o política de claves):**
   ```bash
   for REALM in ping-pro ping-public; do
     CID=$(docker exec ping_keycloak /opt/keycloak/bin/kcadm.sh get clients -r "$REALM" -q clientId=ping-web --fields id --format csv --noquotes | tr -d '\r')
     AID=$(docker exec ping_keycloak /opt/keycloak/bin/kcadm.sh get clients -r "$REALM" -q clientId=ping-admin --fields id --format csv --noquotes | tr -d '\r')
     docker exec ping_keycloak /opt/keycloak/bin/kcadm.sh update "clients/$CID" -r "$REALM" -s fullScopeAllowed=true
     docker exec ping_keycloak /opt/keycloak/bin/kcadm.sh update "clients/$AID" -r "$REALM" -s fullScopeAllowed=true
   done
   ```
4. **Revertir snippet Nginx y/o contenedor GeoServer (`db_geoserver_data`) si aplica (`spec-006`):**
   ```bash
   # Nginx: restaurar snippet previo y recargar
   sudo cp -a "/DATA/pisac/backups/pre-v1.1.0-${STAMP}/snippets/pisac-seguridad.conf" /etc/nginx/snippets/pisac-seguridad.conf
   sudo nginx -t && sudo systemctl reload nginx

   # GeoServer (solo si se requiere volver a la imagen previa; NO ejecutar docker image prune antes de cerrar el smoke test):
   docker stop geoserver_local
   docker run --rm -v db_geoserver_data:/data -v "/DATA/pisac/backups/pre-v1.1.0-${STAMP}:/backup:ro" \
     alpine sh -c 'rm -rf /data/* && tar -xzf /backup/db_geoserver_data.tar.gz -C /data'
   ```

---

## 6. Sección Reservada — Anexos Confirmados y Pendientes (`intent-004` a `intent-009`)

> Esta sección consolida los anexos de `spec-004`..`spec-009` verificados sobre `release/v1.1.0`. **No ejecutar en producción un ítem hasta que pase a estado `CONFIRMADO`.**

- **`[CONFIRMADO — spec-004]` `intent-004` — SECOM v1 Descubrimiento y Filtros PostGIS (`V11-06..08`):**
  1. **Variables opcionales en `ping-api/.env`** (tienen valores por defecto seguros `8192` / `500` si se omiten):
     ```dotenv
     SECOM_MAX_WKT_LENGTH=8192
     SECOM_MAX_WKT_VERTICES=500
     ```
  2. **Verificación de extensión PostGIS e índices funcionales GiST tras reiniciar `ping-api` (`db.schemes-shomar-secom-spatial-indexes.xml`):**
     ```bash
     docker exec -i ping_api_db psql -U ping-api -d ping-api -c \
       "SELECT extname, extversion FROM pg_extension WHERE extname = 'postgis';"
     docker exec -i ping_api_db psql -U ping-api -d ping-api -c \
       "SELECT id, filename, exectype FROM databasechangelog WHERE id = 'DB.Schemes.SHOMAR.Secom.SpatialAndTemporalIndexes';"
     docker exec -i ping_api_db psql -U ping-api -d ping-api -c \
       "SELECT indexname, tablename, indexdef FROM pg_indexes WHERE indexname IN ('idx_wfpg_geom_4326_gist','idx_wfpaa_geom_4326_gist','idx_wfpg_feature_part_id','idx_wfpaa_feature_part_id','idx_wfp_warning_id','idx_warning_published_serie_pubtime') ORDER BY indexname;"
     ```
     *(Nota de Rollback a `v1.0.4`: el changeset solo crea índices sin alterar tablas ni columnas, por lo que el `.jar` de `v1.0.4` valida limpio `hibernate.ddl-auto=validate` sin requerir restaurar BD).*
  3. **Comandos `curl` de *smoke test* M2M para `/v1/ping`, `/v1/capability` y `/v1/object/summary`:**
     ```bash
     INST="advertencia_costera_ve_es"   # instancia S-124 activa (<serie>_<idioma>)

     # 1) /v1/ping -> 200 application/json con cuerpo JSON {} (PingResponseObject) y 404 en instancia inexistente
     curl -fsSi "https://pisac.shn.gob.ve/secom/${INST}/v1/ping"
     curl -sk -o /dev/null -w "%{http_code}\n" "https://pisac.shn.gob.ve/secom/instancia_inexistente_es/v1/ping"   # -> 404

     # 2) /v1/capability -> 200 application/json anunciando "getSummary":true
     curl -fsS "https://pisac.shn.gob.ve/secom/${INST}/v1/capability" | grep -o '"getSummary":true'

     # 3) /v1/object/summary sin filtros y con filtro espacial WKT EPSG:4326 (lon lat) + temporal UTC
     curl -fsSG "https://pisac.shn.gob.ve/secom/${INST}/v1/object/summary" \
       --data-urlencode "containerType=1" \
       --data-urlencode "dataProductType=S124" \
       --data-urlencode "productVersion=2.0.0" \
       --data-urlencode "page=1" \
       --data-urlencode "pageSize=10"

     curl -fsSG "https://pisac.shn.gob.ve/secom/${INST}/v1/object/summary" \
       --data-urlencode "geometry=POLYGON((-73.5 8.0, -58.0 8.0, -58.0 16.5, -73.5 16.5, -73.5 8.0))" \
       --data-urlencode "validFrom=2026-01-01T00:00:00Z" \
       --data-urlencode "validTo=2030-12-31T23:59:59Z"

     # 4) Poligono fuera de zona venezolana -> 200 OK con summaryObject:[] y totalItems:0
     curl -fsSG "https://pisac.shn.gob.ve/secom/${INST}/v1/object/summary" \
       --data-urlencode "geometry=POLYGON((-30.0 30.0, -29.0 30.0, -29.0 31.0, -30.0 31.0, -30.0 30.0))"

     # 5) Controles negativos -> 400 Bad Request application/json con responseText (unlocode no soportado y WKT invalido)
     curl -sk -i -G "https://pisac.shn.gob.ve/secom/${INST}/v1/object/summary" --data-urlencode "unlocode=VELAG"
     curl -sk -i -G "https://pisac.shn.gob.ve/secom/${INST}/v1/object/summary" --data-urlencode "geometry=POLYGON((INVALID))"
     ```
- **`[CONFIRMADO — spec-005]` `intent-005` — Gobernanza OHI, Re-firma Masiva S-124 y Bitácora Auditable (`V11-09`):**
  1. **Variables opcionales de cripto-agilidad en `ping-api/.env`** (documentadas en `.env.example`; conservan por defecto los alias y algoritmos OHI ECDSA P-384 si se omiten):
     ```dotenv
     #KEYSTORE_PATH=/DATA/pisac/secom/secom_keystore.jks
     #KEYSTORE_TYPE=JKS
     #KEYSTORE_S100_CA_ALIAS=s100_root
     #KEYSTORE_S100_SIGNING_ALIAS=shn
     #KEYSTORE_S100_SIGNING_ALGORITHM=SHA384withECDSA
     #KEYSTORE_SECOM_CA_ALIAS=secom_root
     #KEYSTORE_SECOM_SIGNING_ALIAS=ping_secom
     #KEYSTORE_SECOM_DIGITAL_SIGNATURE_ALGORITHM=SHA2_384_WITH_ECDSA
     #KEYSTORE_SECOM_COMPRESSION_FLAG=false
     ```
  2. **Verificación post-arranque de la migración Liquibase `s100_signature_audit_log` (`db.schemes-shomar-signature-audit.xml`):**
     ```bash
     docker exec -i ping_api_db psql -U ping-api -d ping-api -c \
       "SELECT id, filename, exectype FROM databasechangelog WHERE id = 'DB.Schemes.SHOMAR.Secom.S100SignatureAuditLog';"
     docker exec -i ping_api_db psql -U ping-api -d ping-api -c "\d s100_signature_audit_log"
     ```
     *(Compatibilidad de Rollback: `s100_signature_audit_log` es una tabla 100 % nueva sin claves foráneas entrantes desde entidades existentes; un rollback del `.jar` a `v1.0.4`/`v1.0.5` valida limpio con `hibernate.ddl-auto=validate` en `< 5 min` conservando intacta la bitácora).*
  3. **Procedimiento operativo de instalación/rotación de certificado OHI y re-firma masiva de advertencias en vigencia:**
     1. Respaldar el almacén previo e instalar el nuevo almacén en `/DATA/pisac/secom/secom_keystore.jks` con propietario `pisac:pisac` y permisos `0600` (si cambió `KEYSTORE_PASSWORD` o algún alias en `ping-api/.env`, reiniciar `ping-api`; si se mantuvo la misma ruta, clave y alias, `ping-api` carga el nuevo archivo en caliente).
     2. Verificar estado público X.509 de los certificados activos (desde la vista `/administration/s124-secom` como `functional-admin` una vez desplegado `ping-web`, o vía API local autenticada con token JWT de `functional-admin`):
        - `GET /admin-api/secom/certificates-status` -> confirmar `keystoreAvailable: true`, `embeddedTestKeystore: false` (en producción `183`; en `182` puede ser `true` si se valida con el almacén de prueba) y `validityStatus: "VALID"` en los 4 alias (`shn`, `s100_root`, `ping_secom`, `secom_root`), sin exposición de rutas ni secretos.
     3. Ejecutar la re-firma masiva atómica de todas las advertencias náuticas S-124 publicadas en vigencia:
        - `POST /admin-api/secom/resign-published` -> confirmar HTTP `200 OK`, `packagesFailedCount: 0` y anotar `batchId`. *(Si hubiera otra ejecución simultánea en vuelo, responde `409 Conflict` con `code: "secom.resign.already-in-progress"`).*
     4. Verificar trazabilidad OHI en la bitácora (`GET /admin-api/secom/signature-audit?page=0&size=20` o consulta SQL directa) y descarga SECOM M2M:
        ```bash
        docker exec -i ping_api_db psql -U ping-api -d ping-api -c \
          "SELECT signed_at_utc, batch_id, operation_type, status, dataset_identifier, s100_cert_serial, secom_cert_serial, triggered_by FROM s100_signature_audit_log ORDER BY signed_at_utc DESC LIMIT 10;"
        curl -fsSG "https://pisac.shn.gob.ve/secom/${INST}/v1/object" --data-urlencode "page=1" --data-urlencode "pageSize=1" | head -c 400
        ```
- **`[CONFIRMADO — spec-006]` `intent-006` — Parches CVE Maven/NPM y Pinning Docker (`V11-16..18`, Etapas `3A..3D`):**
  - **Pasos operativos integrados en este runbook:** respaldo `db_geoserver_data` y prerrequisito `DA-9` `keycloak-password-blacklist.txt` (§1.6–1.7), `proxy_hide_header` y `USN-9159-1` en Nginx (§2.2.3), ejecución productiva de `keycloak-seguridad-sesion.sh` con montaje `:ro` `RW=false` (§3.3), actualización Docker con `--remove-orphans` + `clamav` + verificación OpenJDK `21.0.13.1` (§4.0), despliegue `ping-api` 3D con *polling* `/actuator/health` y validación `CA-A5`/`Cache-Control` (§4.1), despliegue `ping-web` 3B con `chown www-data:www-data` (§4.2) y verificaciones WMS `pisac_shn`, `M-1..M-4` y Trivy `rootfs` `CA-A6` (§5.1–5.2).
  - **Inventario de imágenes productivas inmovilizadas por `@sha256` (`127.0.0.1`, sin `:latest` y sin `mailpit` en `docker-compose.prod.yml`):**
    - `quay.io/keycloak/keycloak:26.8.2@sha256:8671e6d0c04be1cbad611282a4f01180c548af08a2b028686b00245e90c24406`
    - `kartoza/geoserver:3.0.2@sha256:cf408abf5acff0deee0f3e583d25482b2f1d3165db759d3621ff0132df7b93ae`
    - `ghcr.io/osgeo/gdal:ubuntu-full-3.8.4@sha256:4826cdfe7c9b3412c40f40a752d3d83e6a1712c3ea49c75639ed1b7dbab5c64a`
    - `postgres:16.16-alpine@sha256:e7642ac3e515e24afb33f63eb6a21f3326e4c0ae6110129f5ef206ee48502c93` (`docker-compose.keycloak-prod.yml`)
    - `postgis/postgis:13-3.1@sha256:ec995cadee05ab51dcee4771c7781336fa49456c24b742ab9eb811f9bab195d6` (`db/Dockerfile`)
    - `confluentinc/cp-kafka:7.3.2@sha256:724faab73e5a5d18a83f1f015a52dde0dfac32851dec62c5f0006d6125d45b99`
    - `confluentinc/cp-zookeeper:7.3.2@sha256:5971e800825ce61670124ff8c23f99ce42d95f6592bad4e9a9a77063f7a58af2`
    - `libretranslate/libretranslate:v1.9.6@sha256:1de2d7056bb8ad607a412f4563d9abe324ff632b43b5be9428bcc8e213aebb32`
    - `clamav/clamav:stable_base@sha256:ee425afd8686954aa1cb6588d92d38ede7b26323e8a1c16b4a9fa1d05032463a` (`clamav/docker-compose.yml`)
- **`[CONFIRMADO — spec-007]` `intent-007` — CI GitHub Actions y SBOM CycloneDX (`V11-19`):**
  - Compuerta previa al despliegue en `192.168.2.183` **verificada en verde en GitHub Actions (21-dic-2026)** sobre `.github/workflows/ci.yml` (`gitleaks` `v8.24.2` con `fetch-depth: 0`, suites de prueba en UTC, validación `0` archivos `.map` y generación de SBOM CycloneDX `1.6` JSON):
    - `shnve/ping-api` (`release/v1.1.0`, Run `#3`, commit `9bba1da`, `7m 11s`) -> en verde + artefacto **`ping-api-sbom-cyclonedx`** (`target/bom.json`).
    - `shnve/ping-web` (`release/v1.1.0`, Run `#3`, commit `736789d`, `3m 42s`) -> en verde + artefacto **`ping-web-sbom-cyclonedx`** (`bom.json`).
    - `shnve/pisac` (`main`, Run `#3`, commit `31b92b9`, `25s`) -> en verde (`Secret Scan & Submodule Hygiene`).
  - Antes de ejecutar el corte final (`intent-008`), conservar archivados ambos artefactos `bom.json` del release candidato.
- **`[CONFIRMADO — spec-008]` `intent-008` — Certificación Externa S-100/SECOM, Documentación y Corte `v1.1.0` (`V11-10`, `V11-20..22`):**
  - Suite automatizada `S100SecomCertificationTest` verificada sobre `MockMvc` + `SECOMLib` (contratos `/v1/ping`, `/v1/capability`, `/v1/object/summary`, `/v1/object`, cadenas X.509 ECDSA P-384 `secp384r1`, firmas `SHA2_384_WITH_ECDSA` y `SHA384withECDSA`, `<XC:version>2.0.0</XC:version>` e `<XC:issueDate>` en UTC).
  - Validación visual externa en **BLUEMAP** mediante el extractor ejecutable `ping-api/db/servidor/extraer_s124_bluemap.sh` (`100755`, verifica firmas SECOM y S-100 Parte 15 con `openssl` y entrega `124VE00*.ZIP` listo para abrir en BLUEMAP).
  - Sincronización completada con `docs-internos` (`Manual_Instalacion_Produccion_PISAC.md`, `Respaldos_PISAC.md` con `age >= 1.3.0 -pq`, guías del *IHO SECOM Support Service* bajo `urn:mrn:iho:`) y `CHANGELOG.md` de atribución **EUPL v1.2 Art. 5** en los tres repositorios, quedando lista la secuencia supervisada de `git merge` a `main` + etiquetas anotadas **`v1.1.0`** tras cerrar CI/SBOM con `spec-009`.
- **`[CONFIRMADO — spec-009]` `intent-009` — Módulo Administrativo de Distribución Automática por Correo (`PDF` / `S-124` en Inglés):**
  1. **Verificación post-arranque de la migración Liquibase `distribution_recipient` (`db.schemes-shomar-distribution-recipients.xml`):**
     ```bash
     docker exec -i ping_api_db psql -U ping-api -d ping-api -c \
       "SELECT id, filename, exectype FROM databasechangelog WHERE id = 'DB.Schemes.SHOMAR.Distribution.Recipients';"
     docker exec -i ping_api_db psql -U ping-api -d ping-api -c "\d distribution_recipient"
     docker exec -i ping_api_db psql -U ping-api -d ping-api -c "\d distribution_recipient_serie"
     ```
     *(Compatibilidad de Rollback: `distribution_recipient` y `distribution_recipient_serie` son tablas 100 % aditivas sin llaves foráneas entrantes desde `warning` ni `serie`; un rollback del `.jar` a `v1.0.5` valida limpio con `hibernate.ddl-auto=validate` en `< 5 min`).*
  2. **Verificación de frontera RBAC y operación SMTP / GeoServer WMS local:**
     ```bash
     # Sin token -> 403 Forbidden en ambos endpoints administrativos
     curl -sk -o /dev/null -w "%{http_code}\n" "https://pisac.shn.gob.ve/admin-api/distribution-recipients"
     curl -sk -o /dev/null -w "%{http_code}\n" "https://pisac.shn.gob.ve/admin-api/distribution-recipients/eligible-series"
     ```
     - No requiere variables `.env` nuevas: reutiliza la configuración SMTP institucional existente (`SMTP_HOST=mail.shn.gob.ve`, `SMTP_FROM_DISPLAY_NAME=PISAC - SHOMAR Venezuela`), `ping.cartography` (`http://localhost:8082/geoserver`, grupo `pisac_shn:cartografia_ve_pdf` con *fallback* esquemático automático si GeoServer no respondiera) y el almacén de paquetes S-124 firmados en inglés (`124VE00*E.ZIP`).
