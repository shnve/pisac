# `intent-009`: Módulo Administrativo de Distribución Automática por Correo (PDF / S-124 en Inglés)

- **ID:** `intent-009-distribucion-automatica-correo`
- **Versión objetivo:** PISAC `v1.1.0` *(incorporación prioritaria previa al corte final en `main` y pase a `192.168.2.183`)*
- **Estado:** `APPROVED_INTENT` *(aprobado por el usuario con `D-1` y `D-2` confirmados; implementado en `spec-009`)*
- **Orden de ejecución:** `9 / 9` *(ejecutar sobre `release/v1.1.0` antes de fusionar a `main` y etiquetar `v1.1.0` en `spec-008`)* — **Dependencias cumplidas:** `intent-001` a `intent-007` (y suite `spec-008`)
- **Entregables `v1.1` cubiertos:** Automatización operativa de distribución externa e interinstitucional por correo electrónico con adjuntos oficiales en inglés (`PDF` / `S-124 .ZIP` / `Ambos`), eliminando el proceso manual actual
- **Ramas base verificadas (modo solo lectura):**
  - **`ping-api`:** **`release/v1.1.0`** @ `9bba1da` *(rama de trabajo propuesta tras aprobación: `chore/v1.1-distribucion-correo` -> integración en `release/v1.1.0`)*
  - **`ping-web`:** **`release/v1.1.0`** @ `736789d` *(rama de trabajo propuesta tras aprobación: `chore/v1.1-distribucion-correo` -> integración en `release/v1.1.0`)*
  - **Meta-repositorio (`shnve/pisac`):** `main` *(artefactos `intent-009`, `spec-009`, actualización de `runbook-despliegue-v1.1.0.md` y punteros finales)*

---

## 1. Objetivo y Diagnóstico Técnico Real sobre `release/v1.1.0`

### 1.1 Objetivo
Sustituir el envío manual por correo electrónico hacia coordinadores internacionales (p. ej. NAVAREA IV), agencias hidrográficas y organismos marítimos mediante un módulo administrativo en PISAC (`ping-api` + `ping-web`, exclusivo para `functional-admin`) que gestione destinatarios de distribución automática (nombre de la institución o persona, correo electrónico único, series suscritas, formato `PDF`, `S124` o `BOTH` y estado activo/inactivo) y despache automáticamente en **inglés (`en`)** los adjuntos oficiales correspondientes cuando se apruebe la **publicación** (`PUBLISHED`) o se ejecute la **anulación/cancelación** (`CANCELLED`) de una advertencia náutica o aviso a los navegantes, con aislamiento total de fallos SMTP.

### 1.2 Diagnóstico sobre el código actual (`ping-api` y `ping-web`)
La auditoría en modo solo lectura de ambos repositorios sobre `release/v1.1.0` confirma que el planteamiento funcional es sólido, pero identifica **seis realidades arquitectónicas del código base** que deben contemplarse explícitamente para que la implementación sea correcta y sin regresiones:

1. **Inexistencia actual de generador PDF de avisos en `ping-api`:**
   - Hoy todos los boletines PDF de advertencias y avisos se construyen exclusivamente en el navegador del cliente (`ping-web/src/app/shared/services/export-pdf.service.ts` con `pdfMake` + `OpenLayers`).
   - En `ping-api` ya está disponible `com.itextpdf:itext-core:8.0.2` en `pom.xml` (incluyendo en caché Maven `kernel`, `layout`, `io` y `barcodes` / `BarcodeQRCode`, sin añadir dependencias nuevas), junto con `CartographyService.getBandExtents()` en memoria y `CartographyProperties` (`http://localhost:8082/geoserver`, grupo `pisac_shn:cartografia_ve_pdf`). Por tanto, `ping-api` debe incorporar un servicio **`WarningEnglishPdfService`** que genere en servidor el boletín PDF institucional en inglés (`en`) con membrete oficial, código QR al aviso público, captura WMS por banda cartográfica + superposición Java2D de geometrías JTS (`EPSG:3857`) y *fallback* seguro si GeoServer no estuviera disponible.
2. **Comportamiento real de S-124 en `CANCELLED` (resolución de Pregunta Abierta #2):**
   - En `WarningAdminService` (`executeCancel`, `autoCancel` y `cancelAutomaticallyWarningsInvalidatedByPublishedWarning`), pasar un aviso existente a `status = CANCELLED` fija `cancellationDate` (UTC) y genera archivo NAVTEX de cancelación, **pero no genera un nuevo *Exchange Set* `.ZIP` S-124 de cancelación**.
   - Además, el archivo `124VE00*E.ZIP` generado previamente al publicar contiene el dataset original en vigencia (`PUBLISHED`); reenviar ese `.ZIP` en un correo de cancelación induciría error operativo en sistemas ECDIS/S-124.
   - En cambio, cuando una cancelación se emite mediante una **nueva advertencia publicada** con referencia `CANCELLATION` o `REPLACEMENT`, dicha nueva advertencia entra por `executePublish` (`PUBLISHED`) y **sí** genera su propio `124VE00*E.ZIP` con `<S124:references>` y su PDF en inglés. En toda anulación/cancelación sobre un aviso existente (`CANCELLED`), el sistema debe enviar la notificación de cancelación adjuntando únicamente el **Boletín PDF de Cancelación en inglés (`Status: Cancelled`)**.
3. **Desacoplamiento asíncrono real post-commit (`@Async` no está habilitado y Kafka no debe transportar binarios):**
   - Ninguna clase de `ping-api` declara `@EnableAsync` (los métodos heredados con `@Async` corren hoy de forma síncrona dentro de la transacción de `approve`). Activar `@EnableAsync` globalmente alteraría la semántica transaccional de `WarningAdminService.generateExchangeSet`.
   - Asimismo, `KafkaService.emailKafkaTemplate` transporta JSON `EmailToSend` plano por `pingEmailTopic`; incrustar adjuntos PDF + `.ZIP` en Base64 dentro de Kafka arriesgaría superar `max.request.size` (`1 MB`).
   - La arquitectura correcta en `ping-api` es publicar un evento interno `WarningDistributionEvent` consumido mediante **`@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`** sobre un **`ThreadPoolTaskExecutor` dedicado y acotado** (`pisacDistributionMailExecutor`), garantizando que: (a) `124VE00*E.ZIP` ya fue promovido atómicamente en disco, (b) el `COMMIT` en PostgreSQL ya concluyó, (c) no se retienen conexiones HikariCP frente a `DB_STATEMENT_TIMEOUT_MS=30000`, y (d) ningún fallo de GeoServer o SMTP puede bloquear ni revertir `approve` o `autoCancel`.
4. **Soporte multi-adjunto y reintentos Resilience4j en `SmtpEmailService`:**
   - `SmtpEmailService.sendEmailWithAttachment` (creado en `v1.0.5` para el manual de usuario) solo admite **1** adjunto y no aplica el `Retry` exponencial de Resilience4j (`MAX_SEND_ATTEMPTS = 4`) que sí usa `sendEmail`. Debe incorporarse `sendEmailWithAttachments(...)` soportando 1 o 2 adjuntos (`PDF` + `.ZIP`), reintentos exponenciales ante errores SMTP transitorios, sanitización de logs y envío **individual por destinatario** (sin exponer la lista de correos entre instituciones).
5. **Predicado exacto de elegibilidad S-124 en inglés por `Serie`:**
   - Conforme a `S124DownloadUtil.java` y `SecomService.generatePublishedExchangeSetFile`, una `Serie` produce `124VE00*E.ZIP` si y solo si: `maritimeService.s124DataProducer == true` (con `ihoProducerCode` no vacío), `s124Identifier` no vacío, `type.globalWarningType == WARNING` (excluye Escenario B: *Avisos a los Navegantes*) y `mandatoryLanguages` contiene `"en"`.
6. **Convenciones reales de paquetes e idiomas en PISAC:**
   - En `ping-api`, los controladores administrativos residen directamente en `fr.shom.ping.controller.*AdminController` (no existe subpaquete `controller.admin`), y las migraciones con `eol=lf` automático siguen el patrón `db/schemes/db.schemes-shomar-*.xml`.
   - En `ping-web`, `environment.default.ts` fija `availableLanguages: ['es', 'en']`; la paridad obligatoria es `es.json` y `en.json` (manteniendo claves espejo de respaldo en `fr.json` solo por higiene si algún spec heredado lo referencia, sin activar francés).

---

## 2. Alcance Exacto

### 2.1 En alcance
1. **Esquema Liquibase 100 % aditivo (`ping-api`):**
   - Nuevo archivo `src/main/resources/db/schemes/db.schemes-shomar-distribution-recipients.xml` (`UTF-8`, `LF`) registrado al final de `db.schemes.xml`, creando `distribution_recipient` (`id`, `name`, `email` normalizado único, `delivery_format`, `active`, `created_at_utc`, `updated_at_utc`, `created_by`, `updated_by`) y `distribution_recipient_serie` (`recipient_id`, `serie_id`), compatible con *rollback* rápido `< 5 min`.
2. **API REST administrativa CRUD y reglas de negocio (`ping-api`):**
   - `DistributionRecipientAdminController` bajo `/admin-api/distribution-recipients` (`@Hidden`, `@PreAuthorize("hasAuthority('functional-admin')")`) con listado paginado + filtro por texto/estado/formato, consulta por ID, creación, actualización, cambio rápido de estado activo/inactivo y eliminación.
   - Validación estricta de formato S-124: rechazar con **`HTTP 400`** (`distribution.recipient.s124-Unsupported-series`) cuando `deliveryFormat == S124` y ninguna de las series seleccionadas sea elegible para generar S-124 en inglés; con `BOTH`, enviar `PDF + S-124 .ZIP` en series elegibles y degradar limpiamente a solo `PDF` en series de Escenario B (*Avisos a los Navegantes*).
   - Validación de unicidad de correo (`case-insensitive`, devolviendo `HTTP 409 Conflict` con código simbólico `distribution.recipient.email-already-exists`, inmune a `server.error.include-message=never`).
3. **Generación PDF en inglés en servidor y disparo automático asíncrono (`ping-api`):**
   - `WarningEnglishPdfService` (`itext-core:8.0.2` + `BarcodeQRCode` + `logo_pdf.png` + captura WMS local `cartografia_ve_pdf` con superposición vectorial JTS y *fallback* resiliente) generando siempre el boletín en inglés (`en`) y UTC.
   - Disparo automático post-commit (`AFTER_COMMIT` + pool dedicado) en:
     - Publicación aprobada (`WarningAdminService.executePublish` -> `PUBLISHED`).
     - Cancelación directa aprobada (`WarningAdminService.executeCancel` -> `CANCELLED`), expiración programada (`autoCancel`) y cancelación automática por referencia (`cancelAutomaticallyWarningsInvalidatedByPublishedWarning`).
   - Plantilla de correo institucional **SHOMAR Venezuela** con asunto, cuerpo y pie legal en **inglés (`en`)** para distribución externa internacional.
4. **Módulo administrativo en `ping-web` (`NgModule`):**
   - Nueva vista `/administration/distribution-recipients` protegida con `FunctionalAdminGuard` y enlazada en el bloque exclusivo `if (isFunctionalAdmin)` de `MenuComponent.addAdministrationItems()`.
   - Capas desacopladas `DistributionRecipientAdminApi` -> `DistributionRecipientAdminFacade` -> `DistributionRecipientManagementComponent` con tabla paginada, filtro de búsqueda/estado, interruptor activo/inactivo, confirmación de borrado y diálogo reactivo de alta/edición con badges por serie (`S-124 + PDF` vs `Solo PDF`) y bloqueo preventivo de `S-124` puro si ninguna serie seleccionada produce S-124.
   - Paridad completa en `src/assets/i18n/es.json` y `src/assets/i18n/en.json` (*"en vigencia"*, nunca *"en vigor"*).
5. **Pruebas automatizadas y documentación de despliegue:**
   - Suites JUnit 5 / `@WebMvcTest` en `ping-api` y specs Karma/Jasmine en `ping-web`.
   - Actualización de `docs/sdlc/runbook-despliegue-v1.1.0.md` con la verificación de la tabla `distribution_recipient` y prueba de humo post-pase.

### 2.2 Fuera de alcance (diferido a `v1.1.1`)
- Importación de archivos KML en el editor cartográfico (`intent-010` / `v1.1.1`).
- Re-envío masivo retroactivo de avisos publicados antes de dar de alta un destinatario.
- Cualquier `git commit`, `git merge` a `main`, `git tag` o `git push` sin autorización explícita del usuario.

---

## 3. Decisiones Arquitectónicas Propuestas para Aprobación (`D-1` a `D-6`)

1. **`D-1` · Idioma del asunto, cuerpo y pie del correo de distribución:** redactar asunto, cuerpo informativo y pie legal SOLAS del correo de distribución íntegramente en **inglés (`en`)** (conservando cabecera visual institucional `PISAC · SHOMAR Venezuela` con `cid:pisac-logo`), coherente con que el 100 % de los adjuntos (`PDF` y `S-124 .ZIP`) se emiten en inglés para interoperabilidad marítima internacional.
2. **`D-2` · Regla de adjuntos en `CANCELLED` y cobertura de vías de cancelación:** dado que la anulación de un aviso existente no genera un nuevo dataset `.ZIP` S-124 (y reenviar el `.ZIP` de publicación sería erróneo), en todo paso a `CANCELLED` (aprobación manual de cancelación, `autoCancel` por fecha o cancelación automática por referencia de un nuevo aviso) todos los destinatarios activos suscritos a la serie reciben la notificación de cancelación con el **Boletín PDF de Cancelación en inglés (`Status: Cancelled`)**.
3. **`D-3` · Generación PDF en servidor sin navegador headless:** implementar `WarningEnglishPdfService` en `ping-api` con `itext-core:8.0.2` + `BarcodeQRCode` + consulta interna acotada (`timeout <= 3 s`) a GeoServer WMS (`127.0.0.1:8082`, `pisac_shn:cartografia_ve_pdf`) + Java2D headless para superponer la geometría del aviso, evitando instalar Chromium/Node en producción (`192.168.2.183`).
4. **`D-4` · Despacho asíncrono post-commit aislado:** usar `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` + `ThreadPoolTaskExecutor` dedicado (`pisacDistributionMailExecutor`) + envío SMTP individual por destinatario con reintentos Resilience4j (`MAX_SEND_ATTEMPTS = 4`), sin activar `@EnableAsync` global ni enviar binarios por Kafka.
5. **`D-5` · Ubicación en UI y RBAC:** ruta `/administration/distribution-recipients` en `AdminModule`, protegida por `FunctionalAdminGuard` en frontend y `@PreAuthorize("hasAuthority('functional-admin')")` en `/admin-api/distribution-recipients/**` (excluida de Swagger público).
6. **`D-6` · Integración en ramas:** implementar sobre ramas `chore/v1.1-distribucion-correo` creadas desde `release/v1.1.0` tanto en `ping-api` como en `ping-web`, previas al corte final `v1.1.0`.

---

## 4. Restricciones Inviolables Aplicables (`.agent/rules/`)

- **Licencia EUPL v1.2 y paquete `fr.shom.ping` (`arquitectura.md` §4.1):** conservar cabeceras `© Shom` y paquete raíz `fr.shom.ping`.
- **Regla de 4 ojos (`arquitectura.md` §4.2):** no alterar la separación solicitante/aprobador en `WarningAdminService.approve`.
- **Inmutabilidad de Liquibase (`arquitectura.md` §4.4):** no editar changesets previos; nuevo archivo incremental con finales de línea `LF` y `ddl-auto: validate`.
- **Seguridad defensiva y tiempo UTC (`arquitectura.md` §4.6, `convenciones.md` §2):** marcas temporales en `ZoneOffset.UTC`, prevención de inyección de cabeceras/HTML en correos (`@NoHtml` + `PisacEmailTemplate` + `EmailValidator`), opacidad ante `server.error.include-message=never` mediante códigos simbólicos y logs SMTP sanitizados.
- **Terminología oficial (`convenciones.md` §1.1):** usar exclusivamente *"en vigencia"* (prohibido *"en vigor"*).

---

## 5. Criterios de Éxito Verificables

1. Migración Liquibase `db.schemes-shomar-distribution-recipients.xml` aditiva y compatible con `ddl-auto=validate` y rollback `< 5 min`.
2. `/admin-api/distribution-recipients` rechaza usuarios no `functional-admin` (`401`/`403`), rechaza correos duplicados (`409`) o inválidos (`400`) y rechaza `deliveryFormat = S124` cuando ninguna serie seleccionada produce S-124 en inglés (`400`).
3. Al aprobar una publicación (`PUBLISHED`) o cancelar (`CANCELLED`) un aviso/advertencia, se despachan asíncronamente tras el `COMMIT` los correos individuales en inglés con adjuntos válidos (`PDF` iText 8 en inglés y/o `124VE00*E.ZIP` firmado); un fallo total de SMTP o GeoServer queda registrado en logs sin afectar jamás la transacción principal.
4. `mvn -B -o test -Duser.timezone=UTC` en verde en `ping-api`, y `npx ng lint --max-warnings=38` + Karma headless + `npm run build:prod` (`0` `.map`) en verde en `ping-web`.
