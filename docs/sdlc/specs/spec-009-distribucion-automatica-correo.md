# `spec-009`: Especificación Técnica — Módulo Administrativo de Distribución Automática por Correo (PDF / S-124 en Inglés)

- **ID de Spec:** `spec-009-distribucion-automatica-correo`
- **Intent origen:** [intent-009-distribucion-automatica-correo.md](../intents/intent-009-distribucion-automatica-correo.md) (`APPROVED_INTENT`)
- **Plan de implementación:** *integrado en la §9 de este documento (siguiendo la convención de `spec-004` y `spec-005`).*
- **Versión objetivo:** PISAC `v1.1.0` *(previo al corte final a `main` y pase a `192.168.2.183`)*
- **Estado:** `IMPLEMENTED` *(implementado en ramas `chore/v1.1-distribucion-correo` de `ping-api` y `ping-web`, con `D-1` y `D-2` confirmados)*
- **Ramas objetivo tras aprobación:**
  - **`ping-api`:** `chore/v1.1-distribucion-correo` creada desde `release/v1.1.0` (`9bba1da`)
  - **`ping-web`:** `chore/v1.1-distribucion-correo` creada desde `release/v1.1.0` (`736789d`)
  - **Meta-repositorio (`shnve/pisac`):** `main` (`docs/sdlc/intents/intent-009-distribucion-automatica-correo.md`, `docs/sdlc/specs/spec-009-distribucion-automatica-correo.md` y actualización de `docs/sdlc/runbook-despliegue-v1.1.0.md`)

---

## 1. Decisiones Arquitectónicas (`D-1` a `D-6`)

| # | Decisión | Estado | Resolución Técnica |
| :-: | :--- | :-: | :--- |
| **D-1** | **Idioma del correo (asunto, cuerpo y pie)** | Confirmada | Redactar asunto, cuerpo HTML/texto y pie legal SOLAS en **inglés (`en`)** mediante variante internacional en `PisacEmailTemplate` (`renderHtml(..., Locale.ENGLISH)` / `renderText(..., Locale.ENGLISH)`), manteniendo el encabezado institucional `PISAC · SHOMAR Venezuela` con `cid:pisac-logo`. |
| **D-2** | **Adjuntos en `PUBLISHED` vs `CANCELLED`** | Confirmada | En **`PUBLISHED`**: adjuntar `PDF` (inglés), `124VE00*E.ZIP` (inglés) o ambos según `deliveryFormat` y elegibilidad S-124 de la serie (`BOTH` degrada a solo `PDF` en series de Escenario B). En **`CANCELLED`** (aprobación de cancelación, `autoCancel` o cancelación automática por referencia): enviar a todos los destinatarios activos de la serie el **Boletín PDF de Cancelación en inglés (`Status: Cancelled`)**, sin reenviar jamás el `.ZIP` antiguo de publicación. |
| **D-3** | **Generación server-side del Boletín PDF en inglés** | Confirmada | Implementar `WarningEnglishPdfService` en `ping-api` usando `com.itextpdf:itext-core:8.0.2` + `BarcodeQRCode` (ya incluidos en `pom.xml`, `0` dependencias nuevas) + `src/main/resources/pdf/logo_pdf.png` + captura interna acotada (`connectTimeout=2s`, `readTimeout=3s`) a GeoServer WMS (`127.0.0.1:8082`, `pisac_shn:cartografia_ve_pdf` usando `CartographyService.getBandExtents()`) con superposición vectorial Java2D (`BufferedImage` headless) de las geometrías JTS (`EPSG:3857`) y *fallback* limpio sin mapa si GeoServer no responde. |
| **D-4** | **Despacho asíncrono post-commit y aislamiento SMTP** | Confirmada | Publicar `WarningDistributionEvent` dentro de `WarningAdminService` y procesarlo con `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` delegando en un `ThreadPoolTaskExecutor` dedicado (`pisacDistributionMailExecutor`, `core=2`, `max=4`, `queue=200`), **sin** habilitar `@EnableAsync` global ni enviar binarios por Kafka. Enviar un correo SMTP individual por destinatario con reintentos exponenciales Resilience4j (`MAX_SEND_ATTEMPTS = 4`). |
| **D-5** | **Frontera RBAC y ubicación en consola administrativa** | Confirmada | Backend en `fr.shom.ping.controller.DistributionRecipientAdminController` bajo `/admin-api/distribution-recipients` (`@Hidden`, `@PreAuthorize("hasAuthority('functional-admin')")`). Frontend en `/administration/distribution-recipients` protegido con `FunctionalAdminGuard` y enlazado en `MenuComponent.addAdministrationItems()` debajo de *Gobernanza S-124 / SECOM*. |
| **D-6** | **Estrategia de migración Liquibase y rollback `< 5 min`** | Confirmada | Archivo `src/main/resources/db/schemes/db.schemes-shomar-distribution-recipients.xml` (`UTF-8`, `LF` garantizado por `.gitattributes`) creando únicamente tablas nuevas (`distribution_recipient` y `distribution_recipient_serie`), 100 % compatible hacia atrás en caso de rollback del `.jar`. |

---

## 2. Evaluación Técnica de la Implementación sobre `ping-api` y `ping-web`

### 2.1 Puntos validados del diseño original
- **Aislamiento de la tabla de usuarios/suscripciones ciudadanas:** crear una entidad dedicada `DistributionRecipient` separada de `WarningSubscription` (`PublicUser` / `ServiceUser`) es **la decisión arquitectónica correcta**, porque los destinatarios institucionales externos (p. ej. coordinadores NAVAREA, agencias hidrográficas extranjeras o buzones operativos) no deben requerir cuenta OIDC en Keycloak (`ping-public` ni `ping-pro`), ni filtros geométricos de usuario, y requieren adjuntos formales (`PDF` / `S-124 .ZIP`) en vez del aviso ligero con enlace de baja ciudadana.
- **Compatibilidad de rollback en producción (`192.168.2.183`):** al ser tablas nuevas sin llaves foráneas entrantes desde `warning` ni `serie` (`ON DELETE CASCADE` únicamente desde `distribution_recipient_serie` hacia `distribution_recipient` y `serie`), un eventual retorno al `.jar` previo ignora las tablas nuevas sin error de validación Hibernate.

### 2.2 Correcciones arquitectónicas críticas incorporadas respecto al borrador inicial
1. **Generación PDF en backend (`WarningEnglishPdfService`):** el borrador asumía disponibilidad del PDF en `ping-api`, pero hoy solo `ping-web` genera PDFs de avisos (`ExportPdfService`). Se especifica su construcción completa en Java 21 con `itext-core:8.0.2` (sin navegador headless en producción).
2. **Prohibición de usar `@Async` sin `@EnableAsync` o Kafka para adjuntos binarios:** en `ping-api` `@EnableAsync` no está activo; usar `@Async` habría ejecutado el renderizado PDF + llamadas SMTP **dentro** de la transacción HTTP de `WarningAdminService.approve`, arriesgando bloqueos de `> 30 s` y fallos en el visto bueno. El patrón `AFTER_COMMIT` + `pisacDistributionMailExecutor` resuelve este riesgo de raíz.
3. **Cobertura completa de cancelaciones:** además de `approve` sobre solicitudes de cancelación (`executeCancel`), en PISAC los avisos también pasan a `CANCELLED` vía `autoCancel` (Quartz job al cumplirse `cancellationDate`) y vía `cancelAutomaticallyWarningsInvalidatedByPublishedWarning` (cuando se publica un aviso nuevo con referencia `CANCELLATION` o `REPLACEMENT`). Los tres caminos publicarán `WarningDistributionEvent(..., CANCELLED)`.
4. **Higiene de paquetes e i18n:** controlador en `fr.shom.ping.controller` (no `controller.admin`) y diccionarios activos `es.json` + `en.json` (con respaldo de claves en `fr.json` solo para evitar claves huérfanas en tests heredados).

---

## 3. Modelo de Datos y Migración Liquibase (`ping-api`)

### 3.1 Archivo Liquibase: `src/main/resources/db/schemes/db.schemes-shomar-distribution-recipients.xml`
Registrado al final de `src/main/resources/db/schemes/db.schemes.xml` (hereda `text eol=lf` de `src/main/resources/db/schemes/db.schemes-shomar-*.xml text eol=lf` en `ping-api/.gitattributes`).

- **Tabla `distribution_recipient`:**
  - `id` (`${id.type}`, PK `pk_distribution_recipient`, `NOT NULL`)
  - `name` (`VARCHAR(200)`, `NOT NULL`) — nombre de la institución, organismo o destinatario.
  - `email` (`${varchar2.255.type}`, `NOT NULL`) — almacenado siempre en minúsculas y sin espacios extremos (`trim().toLowerCase(Locale.ROOT)`), con restricción única `uk_distribution_recipient_email`.
  - `delivery_format` (`VARCHAR(16)`, `NOT NULL`) — valores del enum `DistributionDeliveryFormat`: `PDF`, `S124`, `BOTH`.
  - `active` (`${boolean.type}`, `NOT NULL`, `defaultValueBoolean="true"`).
  - `created_at_utc` (`${timestamp.type}`, `NOT NULL`).
  - `updated_at_utc` (`${timestamp.type}`, `NOT NULL`).
  - `created_by` (`${varchar2.255.type}`, nullable).
  - `updated_by` (`${varchar2.255.type}`, nullable).
  - Índice `idx_distribution_recipient_active` sobre `(active)`.

- **Tabla de unión `distribution_recipient_serie`:**
  - `recipient_id` (`${id.type}`, `NOT NULL`, FK `fk_dist_rec_serie_recipient` -> `distribution_recipient(id)` `ON DELETE CASCADE`).
  - `serie_id` (`${id.type}`, `NOT NULL`, FK `fk_dist_rec_serie_serie` -> `serie(id)` `ON DELETE CASCADE`).
  - PK compuesta `pk_distribution_recipient_serie (recipient_id, serie_id)` e índice `idx_dist_rec_serie_serie_id (serie_id)` para acelerar la búsqueda de destinatarios activos al publicar/cancelar un aviso de una serie.

---

## 4. Contratos Exactos de API REST, Reglas de Negocio y RBAC (`ping-api`)

### 4.1 Predicado canónico de elegibilidad S-124 en inglés por `Serie`
Utilizado de forma idéntica en validación CRUD y en despacho de adjuntos (`SerieS124Eligibility.isEnglishS124Capable(Serie serie)`):
```java
public static boolean isEnglishS124Capable(Serie serie) {
    return serie != null
        && serie.getMaritimeService() != null
        && serie.getMaritimeService().isS124DataProducer()
        && StringUtils.isNotBlank(serie.getMaritimeService().getIhoProducerCode())
        && StringUtils.isNotBlank(serie.getS124Identifier())
        && serie.getType() != null
        && serie.getType().getGlobalWarningType() == GlobalWarningType.WARNING
        && serie.getMandatoryLanguages() != null
        && serie.getMandatoryLanguages().contains(S124DownloadUtil.DOWNLOAD_LANGUAGE); // "en"
}
```
- **Regla de validación en `create` / `update`:**
  - `serieIds` debe contener al menos 1 UUID existente (`400` `distribution.recipient.series-required`, o `404` si un `serieId` no existe).
  - Si `deliveryFormat == DistributionDeliveryFormat.S124` y **ninguna** de las `Serie` seleccionadas cumple `isEnglishS124Capable(serie)` -> lanzar `BadRequestException("distribution.recipient.s124-unsupported-series")` (**`HTTP 400`** con `AdminErrorResponseDto`).
  - Si `email` ya existe en otro registro (`existsByEmailIgnoreCase` / `existsByEmailIgnoreCaseAndIdNot`) -> **`HTTP 409 Conflict`** con código simbólico `distribution.recipient.email-already-exists`.

### 4.2 Endpoints de `DistributionRecipientAdminController` (`/admin-api/distribution-recipients`)
Todos los métodos llevan `@PreAuthorize("hasAuthority('functional-admin')")` y `@Hidden` (excluidos de Swagger público):

| Método y Ruta | Entrada | Salida | Códigos HTTP |
| :--- | :--- | :--- | :--- |
| `GET /admin-api/distribution-recipients` | `?page=0&size=20&search=&active=&deliveryFormat=` | `PageResponseDto<DistributionRecipientDto>` *(reutiliza `PageResponseDto` de `spec-005` compatible con `<app-ping-paginator>`)* | `200`, `400`, `401`, `403` |
| `GET /admin-api/distribution-recipients/eligible-series` | — | `List<DistributionSerieOptionDto>` (`id`, `name`, `internationalName`, `type`, `englishS124Capable`) | `200`, `401`, `403` |
| `GET /admin-api/distribution-recipients/{id}` | `UUID id` | `DistributionRecipientDto` | `200`, `401`, `403`, `404` |
| `POST /admin-api/distribution-recipients` | `@Valid @RequestBody DistributionRecipientUpsertDto` | `201 Created` (`DistributionRecipientDto`) | `201`, `400`, `401`, `403`, `404`, `409` |
| `PUT /admin-api/distribution-recipients/{id}` | `UUID id`, `@Valid @RequestBody DistributionRecipientUpsertDto` | `200 OK` (`DistributionRecipientDto`) | `200`, `400`, `401`, `403`, `404`, `409` |
| `PATCH /admin-api/distribution-recipients/{id}/active` | `UUID id`, `@Valid @RequestBody DistributionRecipientActivePatchDto` (`boolean active`) | `200 OK` (`DistributionRecipientDto`) | `200`, `400`, `401`, `403`, `404` |
| `DELETE /admin-api/distribution-recipients/{id}` | `UUID id` | `204 No Content` | `204`, `401`, `403`, `404` |

> **Nota sobre `GET /eligible-series`:** exponer este endpoint ligero con el booleano calculado `englishS124Capable` evita que el frontend tenga que adivinar o reconstruir reglas internas de `MaritimeService.ihoProducerCode` / `GlobalWarningType`, garantizando sincronía exacta entre UI y backend.

### 4.3 DTOs y Validación Defensiva (`fr.shom.ping.model.dto`)
- `DistributionRecipientUpsertDto`:
  - `@NotBlank @Size(max = 200) @NoHtml String name`
  - `@NotBlank @Size(max = 255) @NoHtml String email` *(validado adicionalmente con `EmailValidator.getInstance().isValid(normalizedEmail)` y rechazo de caracteres CR/LF)*
  - `@NotNull DistributionDeliveryFormat deliveryFormat` (`PDF` | `S124` | `BOTH`)
  - `Boolean active` *(default `true` si es `null`)*
  - `@NotEmpty @Size(max = 50) Set<@NotNull UUID> serieIds`
- `DistributionRecipientDto` (record):
  - `UUID id`, `String name`, `String email`, `DistributionDeliveryFormat deliveryFormat`, `boolean active`, `List<DistributionSerieOptionDto> series`, `Instant createdAtUtc`, `Instant updatedAtUtc`, `String createdBy`, `String updatedBy`.

---

## 5. Arquitectura del Despacho Automático, PDF en Inglés y Correo (`ping-api`)

### 5.1 Flujo Asíncrono Post-Commit (`WarningDistributionService`)
```mermaid
sequenceDiagram
    participant WA as WarningAdminService (@Transactional)
    participant DB as PostgreSQL
    participant EL as WarningDistributionEventListener (AFTER_COMMIT)
    participant EX as pisacDistributionMailExecutor
    participant PDF as WarningEnglishPdfService (iText 8 + WMS)
    participant FS as S124ExchangeSetLocator (124VE00*E.ZIP)
    participant SMTP as SmtpEmailService (Resilience4j Retry)

    WA->>DB: save(warning PUBLISHED / CANCELLED) + generateExchangeSet (si PUBLISHED)
    WA->>EL: ApplicationEventPublisher.publishEvent(WarningDistributionEvent)
    WA->>DB: COMMIT
    DB-->>EL: AFTER_COMMIT trigger
    EL->>EX: submit(dispatchTask)
    Note over WA: HTTP 200 retorna de inmediato al aprobador sin esperar PDF ni SMTP
    EX->>DB: lectura corta (@Transactional readOnly): hidratar Warning + destinatarios activos de serie
    alt Hay destinatarios que requieren PDF (o evento == CANCELLED)
        EX->>PDF: generateEnglishBulletinPdf(hydratedWarning) -> byte[] (1 sola vez para todo el lote)
    end
    alt Evento == PUBLISHED y aviso elegible S-124 en inglés
        EX->>FS: localizar archivo firmado 124VE00*E.ZIP en disco
    end
    loop Por cada destinatario activo (envío aislado 1 a 1)
        EX->>SMTP: sendEmailWithAttachments(recipient, subjectEn, bodyEn, attachments, Locale.ENGLISH)
    end
```

- **Optimización clave:** el boletín PDF en inglés (`byte[]`) y la localización de `124VE00*E.ZIP` se calculan **una sola vez por aviso** y se reutilizan en memoria para todos los destinatarios activos suscritos a esa serie.
- **Tolerancia total a fallos:**
  - Si `pisacDistributionMailExecutor` tuviera su cola llena o fallara cualquier paso, `RejectedExecutionHandler` / `try-catch` registra `log.error` sanitizado sin propagar excepción al hilo llamador.
  - Si falla la entrega SMTP al destinatario `A`, el bucle registra el fallo y continúa con el destinatario `B`.
  - Si por cualquier anomalía en disco faltara `124VE00*E.ZIP` en un aviso `PUBLISHED`:
    - Para un destinatario `BOTH`, registra `log.error` y envía al menos el `PDF` para no interrumpir la difusión de seguridad marítima.
    - Para un destinatario `S124` puro, intenta localizar el `.ZIP` y, si no existe, registra `log.error` sin lanzar excepción no controlada.

### 5.2 Diseño de `WarningEnglishPdfService` (`itext-core:8.0.2`)
1. **Membrete institucional de 3 columnas (idéntico al PDF del portal):**
   - Izquierda: logotipo institucional `classpath:pdf/logo_pdf.png` (copiado desde `ping-web/src/assets/images/logo_pdf.png`).
   - Centro: *República Bolivariana de Venezuela / Ministerio del Poder Popular para la Defensa / Armada Bolivariana / Servicio de Hidrografía, Oceanografía, Meteorología y Cartografiado Náutico* (denominación constitucional oficial del organismo emisor, igual que en `ExportPdfService.buildPdfHeaderHtml`).
   - Derecha: código QR generado nativamente con `com.itextpdf.barcodes.BarcodeQRCode` apuntando a `{ping.portal-url}/avurnav-notice/{warning.id}`.
2. **Título del boletín en inglés (`en`):**
   - En `PUBLISHED`: **`Warning - Notice Detail : <INTERNATIONAL_SERIES_NAME> <NUMBER>/<YY>`** (ej. `COASTAL WARNING VE 15/26`).
   - En `CANCELLED`: **`Warning - Notice Detail (CANCELLED) : <INTERNATIONAL_SERIES_NAME> <NUMBER>/<YY>`** con banda/etiqueta destacada `STATUS: CANCELLED` y fecha/hora UTC de cancelación.
3. **Recuadro cartográfico opcional resiliente (`920 x 600 px`):**
   - Si el aviso posee geometrías JTS (`EPSG:3857`) y `CartographyProperties.geoserverUrl` apunta al GeoServer interno (`localhost` / `127.0.0.1`), selecciona el encuadre `1.25x` y consulta WMS `GetMap` sobre `pisac_shn:cartografia_ve_pdf` (con `connectTimeout = 2000 ms`, `readTimeout = 3000 ms` y validación anti-SSRF/host configurado), dibujando encima con `Graphics2D` headless (`-Djava.awt.headless=true`) los polígonos, líneas o puntos del aviso.
   - Si GeoServer no está activo (p. ej. pruebas unitarias o caída temporal de GeoServer), dibuja un recuadro esquemático limpio de coordenadas o continúa sin bloquear jamás la generación del PDF.
4. **Cuerpo estructurado 100 % en inglés (`en`) y UTC:**
   - **Number:** nombre internacional de la serie (con *fallback* a `nameOfSeries`) + `warningNumber/YY`.
   - **General area:** nombres internacionales (`internationalName`) de `generalAreas` y `localities`.
   - **General category:** traducción en inglés desde `PingApiTranslationsRegistry` (con *fallback* legible sobre el enum).
   - **Cancelled / referenced warnings** (si existen referencias `CANCELLATION` / `REPLACEMENT` / `IN_FORCE`).
   - **Details (Feature Parts):** por cada `FeaturePart`, tipos de peligro en inglés, texto `information` en idioma `"en"` (con *fallback* seguro si es un aviso nacional sin texto `"en"`), coordenadas formateadas en grados y minutos decimales (`DD-MM.mmN/S DDD-MM.mmE/W` en WGS-84 `EPSG:4326`) y rangos de vigencia `FixedDateRange` en UTC.
   - **Status:** `In force` (`PUBLISHED`) o `Cancelled` (`CANCELLED`), **Published (UTC)** y **Cancelled (UTC)** (`dd/MM/yyyy HH:mm 'UTC'`).
   - **Pie de página:** enlace directo al portal, leyenda *PISAC - Aquatic Safety Information Platform (SHOMAR Venezuela)*, marca temporal UTC de generación y numeración `page/total`.
5. **Nombre de archivo adjunto limpio (sanitizado ASCII):**
   - Publicación: `<SERIE_EN>_<NUM>_<YY>.pdf` (ej. `COASTAL_WARNING_VE_15_26.pdf`) y `<DATASET_ID>.ZIP` (ej. `124VE00C001526E.ZIP`).
   - Cancelación: `<SERIE_EN>_<NUM>_<YY>_CANCELLED.pdf`.

### 5.3 Plantilla de Correo en Inglés (`PisacEmailTemplate` + `SmtpEmailService`)
- Sobrecargar `PisacEmailTemplate.renderHtml(String subject, String safeContent, boolean withLogo, Locale locale)` y `renderText(..., Locale locale)` manteniendo intactos los métodos actuales en español por defecto (`Locale` `"es"`), y añadiendo pie institucional SOLAS en inglés cuando `locale == Locale.ENGLISH`:
  - Asunto en publicación: `[PISAC - SHOMAR Venezuela] Published: <INTL_NUMBER> - <HAZARD_CATEGORY_EN>`
  - Asunto en cancelación: `[PISAC - SHOMAR Venezuela] CANCELLED: <INTL_NUMBER>`
  - Cuerpo: saludo a la institución/persona (`recipient.getName()`), resumen estructurado en inglés (serie, número, estado `In force` / `Cancelled`, fecha UTC, área general, extracto en inglés/TELEX, listado de archivos adjuntos y enlace al portal).
- En `SmtpEmailService`, añadir `sendEmailWithAttachments(EmailToSend emailToSend, List<EmailAttachment> attachments, Locale templateLocale)` aplicando validación `EmailValidator`, cabeceras `Auto-Submitted: auto-generated` / `X-Auto-Response-Suppress: All`, `Retry` exponencial Resilience4j (`MAX_SEND_ATTEMPTS = 4`) y sanitización de errores en logs.

---

## 6. Diseño Frontend en `ping-web` (`NgModule`, Angular 18)

Siguiendo estrictamente `Component -> Facade -> Api -> HttpClient` (`convenciones.md` §1.3) y el diseño visual institucional PrimeNG de `SecomGovernanceComponent`:

1. **Configuración de endpoints (`src/environments/environment.default.ts`):**
   - Bajo `adminApi`:
     ```ts
     distributionRecipients: {
       root: 'admin-api/distribution-recipients',
       byId: 'admin-api/distribution-recipients/{{id}}',
       active: 'admin-api/distribution-recipients/{{id}}/active',
       eligibleSeries: 'admin-api/distribution-recipients/eligible-series'
     }
     ```
2. **Modelos, API y Facade:**
   - `src/app/models/distribution-recipient.model.ts` (`DistributionDeliveryFormat = 'PDF' | 'S124' | 'BOTH'`, `DistributionSerieOption`, `DistributionRecipient`, `DistributionRecipientUpsertPayload`, `DistributionRecipientFilter`).
   - `src/app/api/distribution-recipient-admin.api.ts` (cliente `HttpClient` puro).
   - `src/app/facades/distribution-recipient-admin.facade.ts` (`BehaviorSubject` para página actual, series elegibles, `loading$`, `saving$`, mapeo seguro de códigos de error simbólicos `distribution.recipient.*` a claves i18n vía `AlertMessageService`).
3. **Componente y Ruta (`/administration/distribution-recipients`):**
   - `src/app/admin/pages/distribution-recipient/distribution-recipient-management.component.{ts,html,scss,spec.ts}` registrado en `AdminModule` y `AdminRoutingModule` con `canActivate: [FunctionalAdminGuard]`.
   - En `MenuComponent.addAdministrationItems()` (`src/app/components/header/menu/menu.component.ts`), dentro de `if (isFunctionalAdmin)`:
     `item('menu.nav.distribution-recipients', 'pi pi-envelope', '/administration/distribution-recipients')`.
   - **Funcionalidades de la vista:**
     - Barra superior con buscador por nombre/correo, filtro por estado (`Todos` / `Activos` / `Inactivos`), filtro por formato (`Todos` / `PDF` / `S-124` / `Ambos`) y botón **Nuevo destinatario**.
     - Tabla con paginador `<app-ping-paginator>` mostrando: Institución / Destinatario, Correo electrónico, Series suscritas (chips diferenciando `S-124` vs `PDF`), Formato de entrega (`p-tag`), Estado (`p-inputSwitch` para activar/desactivar en un clic) y Acciones (`Editar`, `Eliminar` con `p-confirmDialog`).
     - Diálogo modal reactivo (`ReactiveFormsModule`) para crear/editar:
       - `name` (`required`, `maxLength(200)`),
       - `email` (`required`, `email`, `maxLength(255)`),
       - `serieIds` (`p-multiSelect` mostrando junto a cada serie la etiqueta `S-124 + PDF` o `Solo PDF`),
       - `deliveryFormat` (`p-selectButton` / `p-dropdown`: `PDF`, `S-124 (.zip)`, `Ambos (PDF + S-124)`),
       - **Validación cruzada reactiva S-124:** si el usuario elige `S124` y ninguna serie seleccionada tiene `englishS124Capable === true`, el formulario muestra aviso explicativo traducido y deshabilita el guardado; si elige `BOTH` mezclando series S-124 y series solo-PDF, muestra nota informativa indicando que las series de avisos no exportables a S-124 se entregarán únicamente en PDF.
4. **Internacionalización (`src/assets/i18n/es.json` y `en.json`):**
   - Claves jerárquicas idénticas bajo `menu.nav.distribution-recipients`, `menu.admin.distribution-recipients` y `admin.distribution-recipients.*`, respetando estrictamente *"en vigencia"* (0 apariciones de *"en vigor"*).

---

## 7. Seguridad y Cumplimiento Normativo

1. **Control de acceso estricto (`functional-admin`):** ningún usuario anónimo, usuario público (`ping-public`) ni usuario profesional de organismo (`service-user`, incluidos `SERVICE_ADMIN` y `SERVICE_APPROVER`) puede listar, crear, modificar ni eliminar destinatarios de distribución.
2. **Prevención de *Header Injection*, XSS y enumeración:**
   - `@NoHtml` + `EmailValidator` + rechazo explícito de `\r` y `\n` en `name` y `email`.
   - `StringEscapeUtils.escapeHtml4` sobre todos los campos variables antes de pasarlos por `PisacEmailTemplate.sanitizeContent(...)`.
   - Un correo SMTP individual por destinatario (`To: <unico_destinatario>`): ningún destinatario externo ve las direcciones de otros organismos suscritos.
3. **Protección anti-SSRF y *timeouts* en captura WMS del PDF:** `WarningEnglishPdfService` construye la URL WMS exclusivamente a partir de la propiedad interna del servidor `CartographyProperties.geoserverUrl` (nunca desde parámetros de usuario) con `connectTimeout = 2 s` y `readTimeout = 3 s`.

---

## 8. Plan de Pruebas y Criterios de Aceptación (`CA-*`)

1. **`CA-01` (Migración Liquibase y Contrato de Perímetro):** test de contrato verificando existencia, formato `LF` (`hasCR=False`) e inclusión en `db.schemes.xml` de `db.schemes-shomar-distribution-recipients.xml`.
2. **`CA-02` (RBAC `@WebMvcTest` sobre `DistributionRecipientAdminController`):** rechazo `403` sin token, `401` con JWT expirado/emisor inválido, `403` para `ping-public` y `service-user`, y `200`/`201`/`204` exclusivamente para `functional-admin`.
3. **`CA-03` (Reglas de Negocio CRUD y Elegibilidad S-124):**
   - Rechazo `400` (`distribution.recipient.s124-unsupported-series`) al intentar guardar `deliveryFormat = S124` con solo series de *Aviso a los Navegantes* (Escenario B) o series sin `"en"` obligatorio.
   - Rechazo `409` (`distribution.recipient.email-already-exists`) ante correo duplicado con distinta capitalización (`NAVAREA@nga.mil` vs `navarea@nga.mil`).
   - Aceptación de `BOTH` con mezcla de series S-124 y series solo-PDF.
4. **`CA-04` (Generación Server-Side de Boletín PDF en Inglés — `WarningEnglishPdfServiceTest`):**
   - Verifica que `generateEnglishBulletinPdf` produce un binario `%PDF-1.` válido tanto para un aviso `PUBLISHED` (`In force`) como para uno `CANCELLED` (`Cancelled`), conteniendo el texto institucional, número internacional en inglés, coordenadas WGS-84, descripción en inglés, código QR y tolerancia total cuando GeoServer WMS no está disponible.
5. **`CA-05` (Despacho Automático en `PUBLISHED` y `CANCELLED` + Tolerancia a Fallos SMTP — `WarningDistributionServiceTest`):**
   - En `PUBLISHED` sobre serie S-124: destinatario `PDF` recibe 1 adjunto (`.pdf`), destinatario `S124` recibe 1 adjunto (`124VE00*E.ZIP`), destinatario `BOTH` recibe 2 adjuntos (`.pdf` + `124VE00*E.ZIP`), destinatario inactivo recibe `0` correos.
   - En `PUBLISHED` sobre serie Escenario B (*Aviso a los Navegantes*): destinatario `BOTH` recibe únicamente `.pdf`; destinatario `S124` (si estuvo suscrito junto a otra serie S-124) no recibe adjunto inválido.
   - En `CANCELLED` (vía `approve` de cancelación, `autoCancel` y cancelación por referencia): los destinatarios activos reciben el correo de cancelación en inglés adjuntando `*_CANCELLED.pdf` y **jamás** el `.ZIP` antiguo.
   - Si `SmtpEmailService` lanza excepción en el primer destinatario, el segundo destinatario recibe su correo normalmente y `WarningAdminService.approve` termina con éxito sin *rollback*.
6. **`CA-06` (Frontend `ping-web` — ESLint, Karma y Build Prod):**
   - Specs unitarios en Karma/ChromeHeadless validando listado, creación, bloqueo reactivo de `S124` puro cuando ninguna serie elegida soporta S-124, cambio de estado activo/inactivo y ocultamiento para roles no `functional-admin`.
   - `npx ng lint --max-warnings=38` (`0` errores) y `npm run build:prod` (`0` archivos `.map`).
7. **`CA-07` (Runbook de Despliegue `v1.1.0`):** actualización de `docs/sdlc/runbook-despliegue-v1.1.0.md` incorporando la verificación de `distribution_recipient` en Liquibase y el *smoke test* post-despliegue.

---

## 9. Secuencia de Implementación Propuesta (A ejecutar SOLO tras aprobación)

1. **Preparación de ramas (sin tocar `main`):** crear y cambiar a `chore/v1.1-distribucion-correo` desde `release/v1.1.0` en `ping-api` y `ping-web` *(conservando sin perder los cambios de trabajo previos de `spec-008` o integrándolos ordenadamente según indique el usuario)*.
2. **Backend `ping-api`:**
   - Migración `db.schemes-shomar-distribution-recipients.xml` + registro en `db.schemes.xml`.
   - Entidad `DistributionRecipient`, enum `DistributionDeliveryFormat`, `DistributionRecipientRepository` y `SerieS124Eligibility`.
   - `DistributionRecipientAdminService` + `DistributionRecipientAdminController` + DTOs.
   - `WarningEnglishPdfService` (`itext-core:8.0.2` + `BarcodeQRCode` + `logo_pdf.png` + WMS local opcional resiliente).
   - Extensión `PisacEmailTemplate` (`Locale.ENGLISH`) + `SmtpEmailService.sendEmailWithAttachments` (con `Retry` Resilience4j).
   - `WarningDistributionEvent`, `WarningDistributionConfig` (`pisacDistributionMailExecutor`), `WarningDistributionService` (`@TransactionalEventListener(AFTER_COMMIT)`) y puntos de emisión en `WarningAdminService`.
   - Pruebas unitarias y `@WebMvcTest` (`mvn -B -o test -Duser.timezone=UTC`).
3. **Frontend `ping-web`:**
   - Endpoints en `environment.default.ts`, modelo, `DistributionRecipientAdminApi`, `DistributionRecipientAdminFacade`.
   - `DistributionRecipientManagementComponent` en `AdminModule`, ruta `/administration/distribution-recipients` (`FunctionalAdminGuard`) y enlace en `MenuComponent`.
   - Traducciones `es.json` / `en.json` y pruebas `.spec.ts` (`ng lint`, Karma headless y `npm run build:prod`).
4. **Documentación SDLC:** actualizar `docs/sdlc/runbook-despliegue-v1.1.0.md`.
