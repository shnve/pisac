# `spec-005`: Especificación Técnica — Gobernanza Criptográfica OHI (`V11-09`): Re-firma Masiva S-124, Bitácora Auditable y Consola Administrativa

- **ID de Spec:** `spec-005-secom-refirma-masiva-y-bitacora-ohi`
- **Intent origen:** [intent-005-secom-refirma-masiva-y-bitacora-ohi.md](../intents/intent-005-secom-refirma-masiva-y-bitacora-ohi.md) (`APPROVED_INTENT`)
- **Plan asociado:** *consolidado en la §8 de este documento (economía de contexto, siguiendo la convención de `spec-003` y `spec-004`).*
- **Versión objetivo:** PISAC `v1.1.0`
- **Estado:** `COMPLETED *(implementado en release/v1.1.0 y auditado en /04-review-deploy)*`
- **Entregables `v1.1` y referencias cubiertas:** **`V11-09`** (`SEC-12` · Ref. Pendientes `3.6`)
- **Impacto Multi-Submódulo:**
  - **`ping-api`** (**`release/v1.1.0`** @ `b3c12fb`): migración Liquibase aditiva `db.schemes-shomar-signature-audit.xml`, entidad/repositorio de bitácora `s100_signature_audit_log`, promoción atómica en disco en `SecomService`, hidratación aislada fuera de transacción larga, controlador `SecomAdminController` (`/admin-api/secom/{certificates-status,resign-published,signature-audit}`), `.gitattributes`, `.env.example` y suites de pruebas unitarias / `@WebMvcTest`.
  - **`ping-web`** (**`release/v1.1.0`** @ `fb3c54b`): nueva vista administrativa dedicada `/administration/s124-secom` protegida con `FunctionalAdminGuard`, integración en `MenuComponent`, arquitectura `Api -> State/Facade -> Component`, paridad i18n `es.json` / `en.json` y pruebas `.spec.ts`.
  - **Meta-repositorio (`pisac`):** aprobación de `intent-005`, este artefacto `spec-005`, actualización de [runbook-despliegue-v1.1.0.md](../runbook-despliegue-v1.1.0.md) en Etapa 3/4 y actualización final de punteros de submódulos (excluyendo `docs-internos`).

---

## 1. Decisiones de Diseño Aprobadas (`D-1` a `D-5`)

| # | Decisión | Estado | Resolución Arquitectónica |
| :-: | :--- | :-: | :--- |
| **D-1** | **Ubicación en `ping-web` para `functional-admin`** | **Aprobada** | Crear la vista dedicada **`/administration/s124-secom`** en `AdminModule`, protegida por `FunctionalAdminGuard` en `admin-routing.ts` y enlazada en el bloque exclusivo `if (isFunctionalAdmin)` de `MenuComponent.addAdministrationItems()` inmediatamente debajo de *Cartografía*. La vista reúne: (1) tarjetas de estado de solo lectura de los certificados S-100 y SECOM activos, (2) acción de **Re-firma masiva S-124** con diálogo modal de confirmación, bloqueo *loading* y resumen de ejecución, y (3) tabla paginada de la bitácora auditable de firmas. |
| **D-2** | **Endpoints administrativos bajo `/admin-api/secom/`** | **Aprobada** | Exponer en `SecomAdminController` tres endpoints protegidos con `@PreAuthorize("hasAuthority('functional-admin')")` y excluidos de Swagger público (`/admin-api/**`): **`GET /admin-api/secom/certificates-status`**, **`POST /admin-api/secom/resign-published`** y **`GET /admin-api/secom/signature-audit`** (paginado mediante DTO explícito `PageResponseDto<S100SignatureAuditEntryDto>`, sin serializar `PageImpl` crudo). |
| **D-3** | **Migración Liquibase y columna temporal UTC** | **Aprobada** | Crear **`src/main/resources/db/schemes/db.schemes-shomar-signature-audit.xml`** (codificación `UTF-8`, finales de línea `LF`), empleando `${timestamp.type}` mapeado a `java.time.Instant` en **UTC** (`ZoneOffset.UTC` / `hibernate.jdbc.time_zone: UTC`), registrarlo únicamente al final de `db.schemes.xml` y añadir `src/main/resources/db/schemes/db.schemes-shn-*.xml text eol=lf` en `ping-api/.gitattributes`. |
| **D-4** | **Exclusión mutua ante re-firma concurrente** | **Aprobada** | Guard en memoria `AtomicBoolean resignInProgress` adquirido con `compareAndSet(false, true)` y liberado **siempre** en bloque `finally`. Si ya hay una ejecución en curso, se lanza `SecomResignConflictException` traducida por `@ExceptionHandler` a HTTP **`409 Conflict`** con cuerpo JSON explícito `{"code":"secom.resign.already-in-progress","message":"secom.resign.already-in-progress"}` (inmune a `server.error.include-message=never`). |
| **D-5** | **Denominación institucional y terminología ES/EN** | **Aprobada** | Emplear en las nuevas cadenas visibles de `es.json` y `en.json` la denominación **`SHOMAR`** / redacción neutra (*"certificado institucional activo"*) y la terminología obligatoria **`"en vigencia"`** (prohibido `"en vigor"`), sin alterar ningún alias técnico (`shn`, `s100_root`, `ping_secom`, `secom_root`) ni ningún campo `Subject` X.509. |

---

## 2. Diagnóstico Técnico Exacto sobre `release/v1.1.0`

1. **Desacoplamiento entre certificado SECOM leído en caliente y firmas pre-generadas en disco:**
   - En [SecomService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/SecomService.java#L283-L291), `buildKeystore()` abre `ping.keystore.path` en cada consulta. Cuando un cliente consume `GET /secom/{serviceInstanceId}/v1/object` ([SecomService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/SecomService.java#L905-L944)), `getDataObjects()` inyecta en vivo `publicCertificate` y `publicRootCertificateThumbprint` del almacén actual, pero lee `.ZIP.base64` y `.SIGN.hex` desde `{ping.generated-s124-folder}`. Al sustituir `/DATA/pisac/secom/secom_keystore.jks`, los avisos ya publicados quedan desincronizados hasta ser re-firmados.
2. **Flujo actual de firma inicial en publicación (`WarningAdminService.approve`):**
   - En [WarningAdminService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/WarningAdminService.java#L1017-L1038) y [L1183-L1227](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/WarningAdminService.java#L1183-L1227), `approve(UUID id, String username)` valida la regla de 4 ojos, asigna `warning.setApprovedBy(approver)` y llama `executePublish(...)` -> `generateExchangeSet(warning)` -> `secomService.generatePublishedExchangeSetFile(folder, warning)`.
   - Aunque `generateExchangeSet` tiene `@Async`, el proyecto no activa `@EnableAsync` y además se invoca por auto-llamada (`this.generateExchangeSet`), ejecutándose síncronamente dentro de la transacción de `approve`. Por ello, en `PUBLISH` el asiento exitoso (`SUCCESS`) emplea `Propagation.REQUIRED` para participar en la misma transacción de `approve` (evitando filas `SUCCESS` huérfanas si un paso posterior revirtiera), mientras que los fallos (`PUBLISH`/`FAILED`) y cada paquete del lote `RESIGN` se persisten en una transacción corta independiente (`Propagation.REQUIRES_NEW`) para retener siempre la evidencia `FAILED` ante *rollback* y no abrir transacciones largas, usando `approver.getEmail()` (o `SecurityContext` / `"SYSTEM"`) como `triggered_by`.
3. **Filtro estricto de elegibilidad S-124 (Escenario B):**
   - Tanto `WarningAdminService.checkWarningS124Capability` ([L1209-L1227](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/WarningAdminService.java#L1209-L1227)) como [S124DownloadUtil.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/utils/S124DownloadUtil.java#L29-L36) establecen que **únicamente** son producibles en S-124 los avisos que cumplen simultáneamente:
     1. `warning.getStatus() == WarningStatus.PUBLISHED`
     2. `warning.getSerie().getMaritimeService().isS124DataProducer() == true`
     3. `StringUtils.isNotBlank(warning.getSerieS124Identifier())`
     4. `S124v2OhiWarningType.isS124Exportable(warning)` *(excluye Avisos a los Navegantes y T&P — Escenario B)*
     5. `StringUtils.isNotBlank(warning.getMaritimeServiceihoProducerCode())`
     6. `warning.getSerie().getMandatoryLanguages()` no vacío (`es` -> sufijo `S`, `en` -> sufijo `E`).
4. **Grafo de asociaciones requeridas por `S124v2Util.generateGmlDatasetFile`:**
   - La inspección de [S124v2Util.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/utils/S124v2Util.java#L161-L488) y [Warning.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/model/Warning.java#L251-L323) confirma que, mientras `generalAreas`, `localities` y `featureParts` son `EAGER`, las colecciones `warning.titles` (`@ElementCollection`), `warning.warningReferences` (`@OneToMany` -> `LAZY`, junto con `ref.getWarnings()` y sus `serie`), `serie.mandatoryLanguages` y `serie.optionalLanguages` requieren inicialización explícita dentro de la lectura corta por aviso antes de cerrar la sesión JPA y pasar al firmado en disco.
5. **Compatibilidad con `server.error.include-message=never` y `<app-ping-paginator>`:**
   - En [application.yml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/resources/application.yml#L16), `server.error.include-message` vale `never`, por lo que las respuestas `409 Conflict` o errores controlados de keystore en `SecomAdminController` deben devolverse mediante `ResponseEntity<AdminErrorResponseDto>` explícito (`{"code": "...", "message": "..."}`) para que `ping-web` reciba la clave simbólica i18n sin depender de `DefaultErrorAttributes`.
   - En [ping-paginator.component.ts](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/shared/components/ping-paginator/ping-paginator.component.ts#L50-L57) y [page.model.ts](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/models/page.model.ts), el paginador institucional lee `content`, `totalElements`, `totalPages`, `number`, `size`, `first`, `last` y `pageable.{pageNumber, pageSize}`. Un DTO Java explícito `PageResponseDto<T>` satisface exactamente ese contrato evitando serializar `PageImpl` crudo de Spring Data 3.4.

---

## 3. Contratos Exactos de API (`/admin-api/secom/**`), RBAC y Frontend

### 3.1 Matriz de Endpoints y Control de Acceso RBAC

Controlador: `fr.shom.ping.controller.SecomAdminController` (`@RestController`, `@RequestMapping("/admin-api/secom")`).
- **Perímetro HTTP:** bajo `/admin-api/**` (exige JWT válido del *realm* `ping-pro` en `PingApiKeycloakSecurityConfig` y queda excluido de `/v3/api-docs/{datos,datos-en}` por `springdoc.paths-to-exclude: /admin-api/**`).
- **Autorización de método (`@PreAuthorize`):** todos los métodos llevan **`@PreAuthorize("hasAuthority('functional-admin')")`**.
  - Sin token (anónimo) -> **`403 Forbidden`**; token expirado o emisor no confiable -> **`401 Unauthorized`** (conforme a `PingApiKeycloakSecurityConfig`).
  - Token válido de `ping-public` o de `ping-pro` con rol `service-user` (incluso si posee `SERVICE_ADMIN` o `SERVICE_APPROVER` en todos los organismos) -> **`403 Forbidden`**.
  - Token válido de `ping-pro` con autoridad `functional-admin` -> permitido (**`200 OK`** / **`409 Conflict`** / **`503 Service Unavailable`** controlado si el keystore externo es ilegible).

| Método y Ruta | Propósito | Respuesta Exitosa | Errores Controlados (`application/json`) |
| :--- | :--- | :--- | :--- |
| `GET /admin-api/secom/certificates-status` | Estado público X.509 de los certificados S-100 y SECOM activos | `200 OK` (`SecomCertificatesStatusDto`) | `401`, `403` *(si el keystore falla al abrirse, devuelve `200 OK` con `keystoreAvailable=false` y `errorCode` simbólico para que la UI muestre alerta clara)* |
| `POST /admin-api/secom/resign-published` | Re-firma masiva atómica de advertencias S-124 `PUBLISHED` en vigencia | `200 OK` (`SecomResignResultDto`) | `401`, `403`, `409 Conflict` (`secom.resign.already-in-progress`), `503 Service Unavailable` (`secom.keystore.unavailable` / `secom.keystore.invalid-credentials` en *pre-flight*) |
| `GET /admin-api/secom/signature-audit` | Consulta paginada de solo lectura de `s100_signature_audit_log` | `200 OK` (`PageResponseDto<S100SignatureAuditEntryDto>`) | `400` (parámetros de filtro/paginación inválidos), `401`, `403` |

### 3.2 Especificación Exacta de DTOs Backend (`fr.shom.ping.model.dto`)

#### A. Seguridad Estricta en `GET /admin-api/secom/certificates-status` (`SecomCertificatesStatusDto`)
> **Invariante de seguridad:** Este DTO **jamás** incluye ni serializa `KEYSTORE_PATH`, rutas del sistema de archivos (`/DATA/...`, `secom/...`), tipo de almacén, contraseñas, material de llaves privadas ni mensajes crudos de `IOException` / `KeyStoreException`.

```java
public enum CertificateValidityStatus {
    VALID,          // Vigente y faltan > 30 días para notAfterUtc
    EXPIRING_SOON,  // Vigente pero faltan <= 30 días para notAfterUtc
    EXPIRED,        // Instant.now() > notAfterUtc
    NOT_YET_VALID,  // Instant.now() < notBeforeUtc
    MISSING         // Alias no encontrado en el almacén
}

public record PublicCertificateSummaryDto(
    String role,                              // "S100_SIGNING" | "S100_CA" | "SECOM_SIGNING" | "SECOM_CA"
    String alias,                             // Alias lógico configurado (ej. "shn", "s100_root", "ping_secom", "secom_root")
    boolean present,
    String subjectDn,                         // RFC 2253 (X500Principal.RFC2253)
    String issuerDn,                          // RFC 2253 (X500Principal.RFC2253)
    String serialNumberHex,                   // Hexadecimal mayúsculas sin prefijo 0x
    Instant notBeforeUtc,                     // ISO-8601 UTC
    Instant notAfterUtc,                      // ISO-8601 UTC
    String signatureAlgorithm,                // cert.getSigAlgName() (ej. "SHA384withECDSA")
    String publicKeyAlgorithm,                // Algoritmo + tamaño/curva pública (ej. "EC (384 bits)")
    String sha256Fingerprint,                 // SHA-256 sobre cert.getEncoded() en 64 hex mayúsculas
    CertificateValidityStatus validityStatus,
    Long daysUntilExpiration                  // ChronoUnit.DAYS.between(nowUtc, notAfterUtc)
) {}

public record SecomCertificatesStatusDto(
    Instant checkedAtUtc,
    boolean keystoreAvailable,
    boolean embeddedTestKeystore,             // true si ping.keystore.path es recurso relativo del classpath (.jar)
    String configuredS100SigningAlgorithm,    // ej. "SHA384withECDSA"
    String configuredSecomSignatureAlgorithm, // ej. "SHA2_384_WITH_ECDSA"
    String errorCode,                         // null si OK; código simbólico (ej. "secom.keystore.unavailable") si falla apertura
    List<PublicCertificateSummaryDto> certificates
) {}
```

#### B. Resultado de Re-firma Masiva (`POST /admin-api/secom/resign-published` -> `SecomResignResultDto`)
```java
public record ResignFailureItemDto(
    UUID warningId,
    String warningFullNumber,
    String language,
    String datasetIdentifier,
    String errorCode,                         // Código simbólico cerrado (ej. "s124.gml.generation-failed")
    String errorSummary                       // Resumen sanitizado (sin rutas, sin SQL, sin secretos, máx. 255 chars)
) {}

public record SecomResignResultDto(
    UUID batchId,                             // Identificador único del lote en s100_signature_audit_log
    Instant startedAtUtc,
    Instant completedAtUtc,
    long durationMs,
    String triggeredBy,                       // preferred_username / email del functional-admin
    boolean embeddedTestKeystore,
    int totalPublishedEvaluated,              // Total de avisos en estado PUBLISHED revisados
    int eligibleWarningsCount,                // Avisos S-124 elegibles procesados
    int skippedNonS124WarningsCount,          // Avisos PUBLISHED omitidos por Escenario B (Avisos a los Navegantes, etc.)
    int packagesResignedSuccess,              // Paquetes (.ZIP por idioma obligatorio) re-firmados con éxito
    int packagesFailedCount,                  // Paquetes con fallo aislado (sus .ZIP previos quedan intactos)
    String s100CertificateSerial,
    String s100CertificateSubject,
    String s100CertificateSha256,
    String secomCertificateSerial,
    String secomCertificateSubject,
    String secomCertificateSha256,
    List<ResignFailureItemDto> failures       // Lista acotada (máx. 50 ítems; el total completo queda en BD bajo batchId)
) {}
```

#### C. Consulta Paginada de Bitácora (`GET /admin-api/secom/signature-audit` -> `PageResponseDto<S100SignatureAuditEntryDto>`)
Parámetros opcionales de consulta (`GET`):
- `page` (`int`, default `0`, `>= 0`)
- `size` (`int`, default `20`, acotado defensivamente a `[1, 100]`)
- `operationType` (`SignatureOperationType` opcional: `PUBLISH` | `RESIGN`)
- `status` (`SignatureAuditStatus` opcional: `SUCCESS` | `FAILED`)
- `batchId` (`UUID` opcional)
- `warningId` (`UUID` opcional)

Orden fijo determinista: `ORDER BY signedAtUtc DESC, id DESC`.

```java
public record PageableSummaryDto(
    int pageNumber,
    int pageSize
) {}

public record PageResponseDto<T>(
    List<T> content,
    int totalPages,
    long totalElements,
    int number,
    int size,
    PageableSummaryDto pageable,
    boolean first,
    boolean last
) {
    public static <T> PageResponseDto<T> from(Page<T> springPage) {
        return new PageResponseDto<>(
            springPage.getContent(),
            springPage.getTotalPages(),
            springPage.getTotalElements(),
            springPage.getNumber(),
            springPage.getSize(),
            new PageableSummaryDto(springPage.getNumber(), springPage.getSize()),
            springPage.isFirst(),
            springPage.isLast()
        );
    }
}

public record S100SignatureAuditEntryDto(
    UUID id,
    UUID batchId,                             // null en PUBLISH individual; UUID compartido en lote RESIGN
    Instant signedAtUtc,
    UUID warningId,
    String warningFullNumber,
    String language,                          // "es" | "en"
    String datasetIdentifier,                 // ej. "124VE00C000526S"
    SignatureOperationType operationType,     // PUBLISH | RESIGN
    SignatureAuditStatus status,              // SUCCESS | FAILED
    String gmlSha384,
    String zipSha256,
    String s100CertSerial,
    String s100CertSubject,
    String s100CertSha256,
    String secomCertSerial,
    String secomCertSubject,
    String secomCertSha256,
    String s100SigningAlgorithm,
    String secomSigningAlgorithm,
    String triggeredBy,
    String errorCode,
    String errorSummary
) {}
```

#### D. Contrato de Errores Administrativos (`AdminErrorResponseDto`)
```java
public record AdminErrorResponseDto(
    Instant timestampUtc,
    int status,
    String code,                              // Clave i18n controlada: ej. "secom.resign.already-in-progress"
    String message                            // Igual a code para filtrado seguro en ping-web
) {}
```
Códigos simbólicos cerrados permitidos hacia el cliente:
- `secom.resign.already-in-progress` (`409 Conflict`)
- `secom.keystore.unavailable` (`503 Service Unavailable`)
- `secom.keystore.invalid-configuration` (`503 Service Unavailable`)
- `secom.audit.invalid-filter` (`400 Bad Request`)

---

### 3.3 Diseño en `ping-web` (`D-1` y `D-5`)

1. **Rutas y Menú (`FunctionalAdminGuard`):**
   - En [environment.default.ts](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/environments/environment.default.ts#L202-L359), dentro de `adminApi`:
     ```ts
     secom: {
       certificatesStatus: 'secom/certificates-status',
       resignPublished: 'secom/resign-published',
       signatureAudit: 'secom/signature-audit'
     }
     ```
     *(consumidas concatenando `${environment.baseAdminApiUrl}${environment.adminApi.secom.*}`).*
   - En [admin-routing.ts](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/admin/admin-routing.ts#L370-L386), agregar ruta hermana de `cartographie`:
     ```ts
     {
       path: 's124-secom',
       component: AdminComponent,
       canActivate: [FunctionalAdminGuard],
       data: {
         breadcrumb: 'menu.admin.s124-secom'
       },
       children: [
         {
           path: '',
           component: SecomGovernanceComponent,
           data: {
             breadcrumb: undefined
           }
         }
       ]
     }
     ```
   - En [menu.component.ts](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/components/header/menu/menu.component.ts#L343-L353), dentro de `if (isFunctionalAdmin)`:
     ```ts
     item('menu.nav.s124-secom', 'pi pi-shield', '/administration/s124-secom')
     ```
2. **Arquitectura por capas (`Component -> Facade / State -> Api`):**
   - `src/app/models/secom-admin.model.ts`: interfaces TypeScript equivalentes a los DTOs de §3.2.
   - `src/app/api/admin/secom-admin.api.ts`: llamadas puras `HttpClient` (`getCertificatesStatus$()`, `resignPublished$()`, `getSignatureAudit$(params)`).
   - `src/app/states/admin/secom-admin.state.ts` y `src/app/facades/admin/secom-admin.facade.ts`: `BehaviorSubject` para estado de certificados, carga de re-firma (`isResigning$`), último `SecomResignResult` y página actual de bitácora `Page<S100SignatureAuditEntry>`.
   - `src/app/admin/pages/secom-governance/secom-governance.component.{ts,html,scss,spec.ts}` (declarado en `AdminModule`):
     - Cabecera `<pisac-page-header variant="light" icon="pi pi-shield" title="secom-governance.title">`.
     - **Aviso preventivo automático:** si `embeddedTestKeystore === true` o algún certificado firmante está `EXPIRING_SOON` / `EXPIRED` / `MISSING`, muestra banner informativo/advertencia traducido.
     - **Panel de Certificados Activos (S-100 y SECOM):** muestra `alias`, `subjectDn`, `issuerDn`, `serialNumberHex`, vigencia UTC (`notBeforeUtc` – `notAfterUtc`), algoritmo y huella `SHA-256`.
     - **Acción de Re-firma Masiva S-124:** botón habilitado solo si `authService.hasRoleFunctionalAdmin()` es `true`, `keystoreAvailable === true` y `!(isResigning$ | async)`. Al pulsar, abre `<p-confirmDialog>` explicando que se regenerarán y volverán a firmar con el certificado institucional activo en el servidor todos los paquetes S-124 (`ES`/`EN`) de las advertencias náuticas publicadas **en vigencia**. Al confirmar, bloquea el botón con *spinner*, procesa la respuesta mostrando notificación traducida por `AlertMessageService` (filtrando únicamente prefijos conocidos `secom.resign.*` / `secom.keystore.*` con *fallback* genérico traducido en errores) y refresca automáticamente la primera página de la bitácora.
     - **Tabla de Bitácora Auditable OHI:** filtros rápidos por tipo (`PUBLISH` / `RESIGN`) y estado (`SUCCESS` / `FAILED`), columnas de fecha/hora UTC, operación, aviso (`warningFullNumber` / `datasetIdentifier`), idioma, serial/huella S-100 y SECOM, hash `SHA-384` GML / `SHA-256` ZIP, actor (`triggeredBy`), estado y paginación con `<app-ping-paginator>`.
3. **Paridad Bilingüe (`es.json` y `en.json` — `D-5`):**
   - Claves simétricas bajo `menu.nav.s124-secom`, `menu.admin.s124-secom` y `secom-governance.*`.
   - Uso exclusivo de **`"en vigencia"`** (cero ocurrencias de `"en vigor"`) y referencia institucional coherente con `SHOMAR` / *"certificado institucional activo"*.

---

## 4. Trazabilidad OHI en Base de Datos, Aislamiento Transaccional y Atomicidad en Disco

### 4.1 Esquema Liquibase (`db.schemes-shomar-signature-audit.xml`)

- **Cobertura completa de operaciones (`PUBLISH` + `RESIGN`):**
  - La tabla `s100_signature_audit_log` registra **tanto** la firma inicial generada al aprobarse y publicarse cada advertencia náutica S-124 (`operation_type = 'PUBLISH'`, `batch_id = NULL`) **como** cada paquete regenerado en una ejecución de re-firma masiva (`operation_type = 'RESIGN'`, `batch_id = <UUID del lote>`), dejando constancia tanto de operaciones exitosas (`SUCCESS`) como de fallos aislados (`FAILED`).
- **Inmutabilidad:** el repositorio `S100SignatureAuditLogRepository` se utiliza en modo *append-only* (`save` + consultas `findAll` de solo lectura; sin endpoints de edición ni borrado, y sin `ON DELETE CASCADE` sobre `warning_id`).
- **Archivo Liquibase nuevo** (`ping-api/src/main/resources/db/schemes/db.schemes-shomar-signature-audit.xml`, `UTF-8`, `LF`, 4 espacios), añadido al final de `db.schemes.xml`:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<databaseChangeLog xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                   logicalFilePath="db.schemes-shomar-signature-audit.xml"
                   xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
                   xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.5.xsd">

    <changeSet id="DB.Schemes.SHOMAR.Secom.S100SignatureAuditLog" author="SHN Venezuela">
        <createTable tableName="s100_signature_audit_log">
            <column name="id" type="${id.type}">
                <constraints primaryKey="true" primaryKeyName="pk_s100_signature_audit_log" nullable="false"/>
            </column>
            <column name="batch_id" type="${id.type}"/>
            <column name="signed_at_utc" type="${timestamp.type}">
                <constraints nullable="false"/>
            </column>
            <column name="warning_id" type="${id.type}">
                <constraints nullable="false"/>
            </column>
            <column name="warning_full_number" type="VARCHAR(128)"/>
            <column name="language" type="VARCHAR(5)">
                <constraints nullable="false"/>
            </column>
            <column name="dataset_identifier" type="${varchar2.255.type}">
                <constraints nullable="false"/>
            </column>
            <column name="operation_type" type="VARCHAR(32)">
                <constraints nullable="false"/>
            </column>
            <column name="status" type="VARCHAR(16)">
                <constraints nullable="false"/>
            </column>
            <column name="gml_sha384" type="VARCHAR(96)"/>
            <column name="zip_sha256" type="VARCHAR(64)"/>
            <column name="s100_cert_serial" type="VARCHAR(128)"/>
            <column name="s100_cert_subject" type="VARCHAR(512)"/>
            <column name="s100_cert_sha256" type="VARCHAR(64)"/>
            <column name="secom_cert_serial" type="VARCHAR(128)"/>
            <column name="secom_cert_subject" type="VARCHAR(512)"/>
            <column name="secom_cert_sha256" type="VARCHAR(64)"/>
            <column name="s100_signing_algorithm" type="VARCHAR(64)">
                <constraints nullable="false"/>
            </column>
            <column name="secom_signing_algorithm" type="VARCHAR(64)">
                <constraints nullable="false"/>
            </column>
            <column name="triggered_by" type="${varchar2.255.type}">
                <constraints nullable="false"/>
            </column>
            <column name="error_code" type="VARCHAR(128)"/>
            <column name="error_summary" type="${varchar2.255.type}"/>
        </createTable>

        <createIndex tableName="s100_signature_audit_log" indexName="idx_s100_sig_audit_signed_at">
            <column name="signed_at_utc"/>
        </createIndex>
        <createIndex tableName="s100_signature_audit_log" indexName="idx_s100_sig_audit_warning_id">
            <column name="warning_id"/>
        </createIndex>
        <createIndex tableName="s100_signature_audit_log" indexName="idx_s100_sig_audit_batch_id">
            <column name="batch_id"/>
        </createIndex>
    </changeSet>
</databaseChangeLog>
```

### 4.2 Sanitización Defensiva de Errores en Bitácora (`AuditErrorSanitizer`)
Cuando una operación individual falla (`status = FAILED`), `error_code` toma un valor de enumeración/constante interna y `error_summary` pasa por `AuditErrorSanitizer.sanitize(Throwable)`:
1. Reemplaza cualquier ruta absoluta o relativa con separadores (`/DATA/...`, `/home/...`, `/tmp/...`, `C:\...`, `file:...`) por `[PATH]`.
2. Elimina cualquier fragmento que coincida con palabras clave de credenciales (`password=...`, `secret=...`, `storepass=...`) y saltos de línea/tabuladores.
3. Trunca de forma limpia a `240` caracteres como máximo, garantizando que ni la base de datos ni la consola administrativa almacenen o muestren rutas internas del servidor, trazas de pila ni secretos.

### 4.3 Arquitectura Fuera de Transacción Larga (`statement_timeout=30000`) y Aislamiento por Aviso

Para convivir sin fricción con `DB_STATEMENT_TIMEOUT_MS=30000` (`spec-002` `V11-14`) y no retener conexiones HikariCP durante el trabajo de CPU/disco, el procesamiento se divide en colaboradores con fronteras transaccionales micro-acotadas:

```mermaid
sequenceDiagram
    autonumber
    participant Admin as SecomAdminController
    participant Svc as SecomService (SIN @Transactional)
    participant Hyd as S124WarningHydratorService (@Transactional readOnly)
    participant FS as Volumen S-124 (.staging -> ATOMIC_MOVE)
    participant Aud as S100SignatureAuditService (REQUIRED en PUBLISH OK / REQUIRES_NEW en RESIGN y FAILED)

    Admin->>Svc: resignAllPublishedWarnings(triggeredBy)
    Svc->>Svc: 1) Adquiere AtomicBoolean (o lanza 409 Conflict)
    Svc->>Svc: 2) Pre-flight Keystore (valida certs/llaves S-100 y SECOM sin tocar disco)
    Svc->>Hyd: 3) findPublishedWarningSnapshotIds() (< 50 ms, cierra tx)
    loop Por cada warningId publicado
        Svc->>Hyd: 4a) loadHydratedS124WarningIfEligible(warningId) (< 20 ms, cierra tx)
        alt No elegible (Escenario B: Aviso a los Navegantes / cancelado concurrentemente)
            Svc->>Svc: Incrementa skippedNonS124WarningsCount
        else Elegible S-124 (Advertencia Náutica S-53)
            loop Por cada idioma obligatorio (es, en)
                Svc->>FS: 4b) Genera GML + CATALOG.XML + CATALOG.SIGN + .ZIP + .base64 + .SIGN.hex en .staging-<uuid>/
                alt Éxito en firma y promoción atómica
                    Svc->>FS: ATOMIC_MOVE (.ZIP, .SIGN.hex, .ZIP.base64) + limpia .staging
                    Svc->>Aud: recordSuccess(RESIGN, batchId, hashes, certs, triggeredBy) (< 10 ms)
                else Fallo aislado en este paquete
                    Svc->>FS: Limpia .staging (conserva .ZIP/.SIGN.hex previos intactos)
                    Svc->>Aud: recordFailure(RESIGN, batchId, errorCode, sanitizedSummary) (< 10 ms)
                end
            end
        end
    end
    Svc->>Svc: 5) finally: libera AtomicBoolean y retorna SecomResignResultDto
```

- **Detalle de `S124WarningHydratorService.loadHydratedS124WarningIfEligible(UUID warningId)`:**
  - Ejecuta en `@Transactional(readOnly = true)`: carga `Warning`, verifica `status == PUBLISHED` y `S124DownloadUtil.isS124Producible(warning)` + `StringUtils.isNotBlank(warning.getMaritimeServiceihoProducerCode())`.
  - Si es elegible, inicializa en memoria dentro de la sesión abierta todas las colecciones perezosas consumidas por `S124v2Util.generateGmlDatasetFile`: `serie.getMandatoryLanguages().size()`, `serie.getOptionalLanguages().size()`, `serie.getMaritimeService().getIhoProducerCode()`, `warning.getTitles().size()`, `warning.getGeneralAreas()` (+ `subArea`), `warning.getLocalities()` (+ `parent`), `warning.getFeatureParts()` (+ `information`, `geometries`, `affectedAreas`, `fixedDateRanges`, `warningHazardTypeDetails`) y `warning.getWarningReferences()` (+ `ref.getWarnings()` y sus `serie`).
  - Al retornar del método, la sesión y la conexión JDBC vuelven de inmediato al pool HikariCP antes de iniciar la generación XML/ZIP y las firmas ECDSA.
- **Propagación transaccional diferenciada en `S100SignatureAuditService`:**
  - `recordPublishSuccess`: `@Transactional(propagation = Propagation.REQUIRED)` para acoplarse atómicamente al commit/rollback de `WarningAdminService.approve` y evitar asientos `SUCCESS` huérfanos.
  - `recordPublishFailure` y `recordResignEntry`: `@Transactional(propagation = Propagation.REQUIRES_NEW)` para garantizar persistencia inmediata en transacciones cortas independientes tanto ante fallos de publicación como en cada paquete del lote `RESIGN`.

### 4.4 Escritura Temporal en el Mismo Volumen y Promoción Atómica (`ATOMIC_MOVE`)

**Invariante criptográfico:** No se modifica ni una sola línea de `DigitalSignatureUtils`, `S100Util` ni `S124v2Util`; las firmas ECDSA P-384 (`SHA384withECDSA` sobre bytes crudos de `.gml` y `CATALOG.XML` en Base64 ASN.1 DER, y `SHA2_384_WITH_ECDSA` sobre bytes crudos de `.ZIP` en Hex) permanecen idénticas a `V11-04`.

Para cada par `(warning, lang)`:
1. **Validación *Path Traversal* (`arquitectura.md` §4.6):** se normaliza `exchangeSetRootDirPath` (`{generated-s124-folder}/{ihoCode}/{year}/{datasetIdentifier}`) y se verifica `exchangeSetRootDirPath.normalize().startsWith(baseS124Root.normalize())`.
2. **Directorio de *staging* en el mismo sistema de archivos:** se crea `Path stagingDir = exchangeSetRootDirPath.resolve(".staging-" + UUID.randomUUID())` con `S100_ROOT/S-124/DATASET_FILES/` en su interior. Al residir dentro de `exchangeSetRootDirPath`, comparte garantizadamente el mismo punto de montaje (*mount point* / *inode table*) que los archivos destino, requisito indispensable del sistema operativo para que `rename` / `ATOMIC_MOVE` sea una operación atómica de puntero de directorio sin copia entre discos.
3. **Generación completa y cálculo de huellas en *staging*:**
   - Genera `S100_ROOT/S-124/DATASET_FILES/{datasetId}.gml` y calcula `gml_sha384` (`MessageDigest.getInstance("SHA-384")`, 96 hex minúsculas).
   - Firma `.gml` con el `KeyStore` cargado para la operación -> genera `S100_ROOT/CATALOG.XML` (con `<XC:issueDate>` en `LocalDate.now(ZoneOffset.UTC)`).
   - Firma `CATALOG.XML` -> genera `S100_ROOT/CATALOG.SIGN`.
   - Empaqueta `S100_ROOT` hacia `stagingDir/{datasetId}.ZIP.tmp` y calcula `zip_sha256` (`MessageDigest.getInstance("SHA-256")`, 64 hex minúsculas).
   - Codifica Base64 hacia `stagingDir/{datasetId}.ZIP.base64.tmp`.
   - Firma `stagingDir/{datasetId}.ZIP.tmp` con llave SECOM -> escribe `stagingDir/{datasetId}.SIGN.hex.tmp`.
4. **Promoción atómica a destino final:**
   - Helper `atomicPromote(Path sourceTmp, Path targetFinal)`: ejecuta `Files.move(sourceTmp, targetFinal, StandardCopyOption.REPLACE_EXISTING, StandardCopyOption.ATOMIC_MOVE)` capturando `AtomicMoveNotSupportedException` con *fallback* a `Files.move(sourceTmp, targetFinal, StandardCopyOption.REPLACE_EXISTING)`.
   - Orden de promoción: `1) {datasetId}.ZIP` -> `2) {datasetId}.SIGN.hex` -> `3) {datasetId}.ZIP.base64`.
5. **Limpieza garantizada:** en bloque `finally`, se elimina recursivamente `stagingDir` (y cualquier subdirectorio heredado `S100_ROOT` si existiera). Si ocurrió una excepción en el paso 3, ninguno de los tres archivos vigentes en `exchangeSetRootDirPath` fue tocado.

---

## 5. Variables de Entorno y Seguridad Defensiva

### 5.1 Actualización de `ping-api/.env.example` y `ping-api/.gitattributes`
- En [ping-api/.env.example](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/.env.example#L19-L25), documentar las variables opcionales de cripto-agilidad que ya existen en [application.yml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/resources/application.yml#L286-L302) (con sus mismos valores por defecto seguros):
  ```dotenv
  # Alias y algoritmos S-100 Parte 15 / SECOM v1 (valores por defecto alineados con OHI ECDSA P-384)
  #KEYSTORE_S100_CA_ALIAS=s100_root
  #KEYSTORE_S100_SIGNING_ALIAS=shn
  #KEYSTORE_S100_SIGNING_ALGORITHM=SHA384withECDSA
  #KEYSTORE_SECOM_CA_ALIAS=secom_root
  #KEYSTORE_SECOM_SIGNING_ALIAS=ping_secom
  #KEYSTORE_SECOM_DIGITAL_SIGNATURE_ALGORITHM=SHA2_384_WITH_ECDSA
  #KEYSTORE_SECOM_COMPRESSION_FLAG=false
  ```
- En [ping-api/.gitattributes](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/.gitattributes#L11-L12), añadir la regla preventiva acordada en **D-3**:
  ```gitattributes
  src/main/resources/db/schemes/db.schemes-shn-*.xml text eol=lf
  ```

### 5.2 Controles de Seguridad Defensiva
1. **Cero fuga de rutas o credenciales en `certificates-status`, `resign-published` y logs:**
   - Nunca se registra `pingProperties.getKeystore().getPassword()` en `log.*`, excepciones ni base de datos.
   - `SecomCertificatesStatusDto` expone exclusivamente datos del certificado público X.509 (`cert.getEncoded()`) e indicador booleano `embeddedTestKeystore`.
2. **Thread-safety (`arquitectura.md` §4.6):**
   - `MessageDigest.getInstance("SHA-384")`, `MessageDigest.getInstance("SHA-256")` y `Signature.getInstance(...)` se instancian localmente por archivo firmado; cero instancias mutables compartidas en campos de `@Service`.
3. **Validación de entradas en `GET /admin-api/secom/signature-audit`:**
   - `page < 0` o `size < 1` o `size > 100` responde `400 Bad Request` (`secom.audit.invalid-filter`), evitando volcados masivos sin paginar en memoria.

---

## 6. Plan de Pruebas y Sección para `runbook-despliegue-v1.1.0.md`

### 6.1 Plan de Pruebas Automatizadas en `ping-api` (JDK 21 portable, `-Duser.timezone=UTC`)

| Capa | Clase de Prueba | Casos Verificados |
| :--- | :--- | :--- |
| **1. Unitaria Criptográfica, Rotación, Aislamiento y Atomicidad** | `fr.shom.ping.service.SecomResignAndAuditTest` *(nueva)* + `SecomAndS100ComplianceTest` *(regresión 100 % verde)* | • **Firma inicial (`PUBLISH`):** al llamar `generatePublishedExchangeSetFile` para un aviso con idiomas `es` y `en`, genera `.ZIP`, `.ZIP.base64` y `.SIGN.hex`, sin directorios `.staging-*` residuales, y persiste 2 filas `PUBLISH` (`batch_id == null`, `status == SUCCESS`, `gml_sha384` de 96 hex, `zip_sha256` de 64 hex, seriales/subjects/huellas SHA-256 de `shn` y `ping_secom` y `triggered_by` esperado).<br>• **Rotación de keystore y re-firma masiva (`RESIGN`):** publica con keystore EC P-384 `A`, cambia `ping.keystore.path` a un segundo keystore EC P-384 `B` (generado programáticamente en `@TempDir` con distinto serial y `Subject`), ejecuta `resignAllPublishedWarnings("admin@shn.gob.ve")` y comprueba que: (1) los `.ZIP`, `CATALOG.XML`, `CATALOG.SIGN` y `.SIGN.hex` ahora verifican criptográficamente contra `B`, (2) `GET /v1/object` entrega certificado `B` + firma válida contra `B`, y (3) se registran filas `RESIGN` con un mismo `batch_id != null`.<br>• **Filtro Escenario B:** avisos `PUBLISHED` de tipo *Aviso a los Navegantes* (`NOTICE`) o sin capacidad S-124 se contabilizan en `skippedNonS124WarningsCount` y no generan archivos ni errores.<br>• **Fallo aislado y preservación atómica:** si el aviso #1 falla al generar GML mientras el aviso #2 es válido, el lote **no** aborta: el `.ZIP` previo del aviso #1 en disco permanece intacto byte a byte, se registra 1 fila `FAILED` con `error_summary` sanitizado (sin rutas del `@TempDir`), y el aviso #2 queda re-firmado con `SUCCESS`.<br>• **Pre-flight fallido:** si `KEYSTORE_PATH` apunta a ruta inexistente o clave inválida, falla antes de tocar los `.ZIP` existentes y libera `AtomicBoolean` en `finally`.<br>• **Seguridad `certificates-status`:** verifica metadatos X.509 (`VALID`, `EXPIRING_SOON`, `EXPIRED`, `embeddedTestKeystore`) y comprueba que ninguna propiedad contiene rutas ni contraseñas.<br>• **Exclusión mutua (`D-4`):** con `CountDownLatch` en 2 hilos concurrentes, una llamada ejecuta y la segunda recibe `SecomResignConflictException` (`secom.resign.already-in-progress`), pudiendo volver a ejecutarse una vez finalizada la primera. |
| **2. Slice HTTP / RBAC / Contratos JSON** | `fr.shom.ping.controller.SecomAdminControllerWebMvcTest` *(nueva, sobre `AbstractPingWebMvcTest` + `PingJwtTestSupport`)* | • **RBAC estricto:** `GET /certificates-status`, `POST /resign-published` y `GET /signature-audit` devuelven `401` sin token o con token expirado/emisor falso (`PingJwtTestSupport.bearerExpiredFunctionalAdmin`, `bearerUntrustedIssuer`), `403` con `bearerPublicUser` y `403` con `bearerServiceUser`, y `200 OK` únicamente con `bearerFunctionalAdmin`.<br>• **Opacidad en JSON:** aserción textual sobre el JSON serializado de `/certificates-status` y `/resign-published` confirmando ausencia de `keystorePath`, `password`, `/DATA/` y `.jks`.<br>• **Contrato `409 Conflict`:** ante `SecomResignConflictException`, responde HTTP `409` `application/json` con `{"code":"secom.resign.already-in-progress","message":"secom.resign.already-in-progress"}` aun con `server.error.include-message=never`.<br>• **Contrato paginado sin `PageImpl`:** `/signature-audit?page=0&size=20` serializa `PageResponseDto` (`content`, `totalElements`, `totalPages`, `number`, `size`, `pageable.pageNumber`, `pageable.pageSize`, `first`, `last`) y rechaza `size=0` o `size=101` con `400`. |
| **3. Contratos de Configuración y Liquibase** | `PerimeterConfigurationContractTest` *(ampliada)* + `SwaggerI18nTest` | • Verifica inclusión de `db.schemes-shomar-signature-audit.xml` al final de `db.schemes.xml`, finales de línea `LF`, regla en `.gitattributes`, variables `KEYSTORE_*` en `.env.example` y exclusión total de `/admin-api/secom/**` en `/v3/api-docs/datos` y `/v3/api-docs/datos-en`. |

### 6.2 Plan de Validación en `ping-web` (Node / Angular 18)

1. **Pruebas unitarias (`secom-governance.component.spec.ts` y `menu.component.spec.ts`):**
   - Con `hasRoleFunctionalAdmin() === false` (`service-user` con `SERVICE_ADMIN` / `SERVICE_APPROVER`), la entrada de menú `/administration/s124-secom` no aparece, `FunctionalAdminGuard` bloquea la ruta y el botón de re-firma no se renderiza en el DOM.
   - Con `hasRoleFunctionalAdmin() === true`, renderiza estado de certificados, abre diálogo de confirmación antes de llamar `facade.resignPublished()`, deshabilita el botón mientras `isResigning$` emite `true`, muestra notificación traducida vía `AlertMessageService` (incluyendo manejo limpio de `409 Conflict` -> mensaje traducido de operación en curso) y renderiza la tabla paginada de bitácora.
2. **Paridad i18n, Linting y Build de Producción:**
   - Verificación estructural de paridad exacta de claves nuevas entre `src/assets/i18n/es.json` y `src/assets/i18n/en.json` y cero apariciones de `"en vigor"`.
   - Ejecución limpia de `npm run lint` (focalizado con `ng lint` sobre los archivos del alcance), `npx ng test --watch=false --karma-config=./karma-ci.conf.js --browsers=ChromeHeadless --include=src/app/admin/pages/secom-governance/secom-governance.component.spec.ts` y `npm run build:prod`.

### 6.3 Sección Exacta a Añadir en `docs/sdlc/runbook-despliegue-v1.1.0.md`

Durante la Etapa 3/4 se actualizarán las secciones **§2.1**, **§4.1**, **§5.1**, **§5.2** y **§6** del runbook con el bloque operativo de **`spec-005` (`V11-09`)**:

1. **§4.1 y §5.2 (Delta Liquibase y Compatibilidad de Rollback `< 5 min`):**
   - Al arrancar `ping-api`, Liquibase aplica `DB.Schemes.SHOMAR.Secom.S100SignatureAuditLog` (`db.schemes-shomar-signature-audit.xml`), creando la tabla nueva `s100_signature_audit_log` y sus 3 índices sin modificar ninguna tabla ni columna previa.
   - **Impacto en Rollback a `v1.0.5`:** al ser una tabla 100 % nueva no referenciada por entidades de `v1.0.5`, si se revierte el `.jar` a `v1.0.5`, Hibernate (`spring.jpa.hibernate.ddl-auto=validate`) ignora tablas adicionales no mapeadas y arranca en `< 5 minutos` sin restaurar base de datos y sin perder los registros de auditoría ya asentados.
2. **§6 `[CONFIRMADO — spec-005]` `intent-005` — Gobernanza OHI, Bitácora y Procedimiento de Rotación / Re-firma Masiva S-124 (`V11-09`):**
   - **A. Verificación post-arranque de la tabla `s100_signature_audit_log`:**
     ```bash
     docker exec -i ping_api_db psql -U ping-api -d ping-api -c \
       "SELECT id, filename, exectype FROM databasechangelog WHERE id = 'DB.Schemes.SHOMAR.Secom.S100SignatureAuditLog';"
     docker exec -i ping_api_db psql -U ping-api -d ping-api -c "\d s100_signature_audit_log"
     ```
   - **B. Procedimiento operativo al instalar o rotar el certificado oficial OHI en `/DATA/pisac/secom/` (sin recompilar):**
     1. Respaldar el almacén previo (`sudo cp -a /DATA/pisac/secom/secom_keystore.jks /DATA/pisac/backups/`) e instalar el nuevo almacén con propietario `pisac:pisac` y permisos `0600` (actualizando `KEYSTORE_PASSWORD` o alias en `ping-api/.env` y reiniciando `ping-api` únicamente si cambiaron variables de `.env`; si el archivo se reemplazó con la misma ruta/clave/alias, `ping-api` lo lee en caliente).
     2. Ingresar al portal como `functional-admin` -> **Administración -> Gobernanza S-124 / SECOM** (`/administration/s124-secom`) y verificar en el panel de certificados que `embeddedTestKeystore` sea `false` y que el nuevo `Subject`, `Serial`, `SHA-256` y vigencia UTC figuren en estado `VALID`.
     3. Ejecutar **Re-firmar advertencias en vigencia**, confirmar el diálogo modal y verificar `packagesFailedCount = 0`.
     4. Comprobar en la tabla de bitácora del portal (o vía SQL) el lote `RESIGN` y validar un paquete en `/secom/<instancia>/v1/object`:
        ```bash
        docker exec -i ping_api_db psql -U ping-api -d ping-api -c \
          "SELECT signed_at_utc, operation_type, status, dataset_identifier, s100_cert_serial, secom_cert_serial, triggered_by FROM s100_signature_audit_log ORDER BY signed_at_utc DESC LIMIT 10;"
        ```

---

## 7. Cumplimiento de Restricciones Inviolables (`.agent/rules/`) y Matriz de Riesgos

| Regla Institucional | Cumplimiento en `spec-005` |
| :--- | :--- |
| **EUPL v1.2 y paquete `fr.shom.ping` (`arquitectura.md` §4.1)** | Intactos; todo el código nuevo reside en `fr.shom.ping.{controller,service,repository,model,utils}` con comentarios `// PISAC:`. |
| **Regla estricta de 4 ojos (`arquitectura.md` §4.2)** | Intacta; `resign-published` opera exclusivamente sobre avisos que ya se encuentran en `WarningStatus.PUBLISHED` y jamás modifica `WarningStatus`. |
| **OHI S-100 / S-124 `2.0.0` / SECOM ECDSA P-384 (`arquitectura.md` §4.3)** | Intactos; cero alteración a las primitivas criptográficas `ECDSA P-384`, alias `shn` / `ping_secom` o campos X.509; cero siglas `DHN`, `urn:mrn:mcp` ni `OCHINA` en metadatos técnicos. |
| **Inmutabilidad Liquibase y `ddl-auto: validate` (`arquitectura.md` §4.4)** | Único archivo incremental `db.schemes-shomar-signature-audit.xml` en `LF` al final de `db.schemes.xml`; cero cambios en changesets previos. |
| **Tiempo UTC, Concurrencia y Opacidad (`arquitectura.md` §4.6)** | Timestamps en `ZoneOffset.UTC`; `MessageDigest`/`Signature` locales por llamada; validación *Path Traversal*; cero exposición de `KEYSTORE_PATH` o `KEYSTORE_PASSWORD`. |
| **Terminología y Bilingüismo ES/EN (`convenciones.md` §1.1 + `D-5`)** | Paridad completa en `es.json` y `en.json`, denominación `SHOMAR` / neutra y uso exclusivo de **`"en vigencia"`**. |

---

## 8. Plan Consolidado de Implementación (Etapa 3 — No ejecutar hasta aprobación de `spec-005`)

1. [x] **Esquema Liquibase, `.gitattributes`, `.env.example` y Modelo de Bitácora (`ping-api`):**
   - Añadir `src/main/resources/db/schemes/db.schemes-shn-*.xml text eol=lf` en `ping-api/.gitattributes` y documentar variables `KEYSTORE_S100_*` / `KEYSTORE_SECOM_*` en `ping-api/.env.example`.
   - Crear `db.schemes-shomar-signature-audit.xml` (`LF`) y registrarlo al final de `db.schemes.xml`.
   - Crear `SignatureOperationType`, `SignatureAuditStatus`, `CertificateValidityStatus`, `S100SignatureAuditLog`, `S100SignatureAuditLogRepository` y `AuditErrorSanitizer`.
2. [x] **Hidratación Aislada, Promoción Atómica y Servicios de Gobernanza (`ping-api`):**
   - Crear `S100SignatureAuditService` (`Propagation.REQUIRED` en `PUBLISH`/`SUCCESS`, `Propagation.REQUIRES_NEW` en `PUBLISH`/`FAILED` y `RESIGN` para escritura *append-only*, y consulta paginada `PageResponseDto`).
   - Crear `S124WarningHydratorService` (`@Transactional(readOnly = true)` corto por aviso para evitar transacciones largas frente a `statement_timeout=30000` y evitar `LazyInitializationException`).
   - Refactorizar `SecomService.generatePublishedExchangeSetFile` para construir en `.staging-<uuid>/` dentro del mismo directorio destino, calcular `gml_sha384` y `zip_sha256`, promover atómicamente `.ZIP` / `.SIGN.hex` / `.ZIP.base64` y asentar auditoría `PUBLISH` / `RESIGN` sin tocar las funciones criptográficas ECDSA P-384.
   - Implementar en `SecomService` `getCertificatesStatus()` (solo metadatos públicos X.509) y `resignAllPublishedWarnings(String triggeredBy)` (con `AtomicBoolean` + `finally`, *pre-flight* de keystore y aislamiento de fallos por aviso).
   - Conectar en `WarningAdminService` el identificador del aprobador al flujo de `PUBLISH`.
3. [x] **Controlador Administrativo y Pruebas Backend (`ping-api`):**
   - Crear DTOs (`SecomCertificatesStatusDto`, `PublicCertificateSummaryDto`, `SecomResignResultDto`, `ResignFailureItemDto`, `S100SignatureAuditEntryDto`, `PageResponseDto`, `PageableSummaryDto`, `AdminErrorResponseDto`), `SecomResignConflictException` y `SecomAdminController` (`@PreAuthorize("hasAuthority('functional-admin')")`).
   - Implementar `SecomResignAndAuditTest`, `SecomAdminControllerWebMvcTest` y ampliar `PerimeterConfigurationContractTest`.
   - Ejecutar `mvn clean test` con JDK 21 y Maven 3.9.9 portables en UTC verificando 100 % en verde.
4. [x] **Consola Administrativa de Gobernanza S-124 / SECOM (`ping-web`):**
   - Registrar `adminApi.secom` en `environment.default.ts`.
   - Crear `secom-admin.model.ts`, `secom-admin.api.ts`, `secom-admin.state.ts`, `secom-admin.facade.ts` y `SecomGovernanceComponent` (`/administration/s124-secom` con `FunctionalAdminGuard` y entrada en `MenuComponent`).
   - Añadir traducciones simétricas en `es.json` y `en.json` (`SHOMAR`, `"en vigencia"`).
   - Implementar `secom-governance.component.spec.ts` (y actualizar `menu.component.spec.ts` si aplica), ejecutando `npm run lint`, pruebas headless y `npm run build:prod`.
5. [x] **Runbook `v1.1.0` y Revisión Final (Etapa 4):**
   - Actualizar `docs/sdlc/runbook-despliegue-v1.1.0.md` con la sección §6.3 confirmada y presentar evidencias antes de cualquier commit.

---

## 9. Criterios de Aceptación Verificables

1. **CA-01 (RBAC y Opacidad Criptográfica en `/certificates-status`):** solo `functional-admin` accede (`200 OK`) a los 3 endpoints de `/admin-api/secom/**` (`403` anónimo, `401` token expirado/no confiable, `403` `ping-public` y `service-user`); el JSON de `/certificates-status` expone `subjectDn`, `issuerDn`, `serialNumberHex`, `notBeforeUtc`, `notAfterUtc`, algoritmos, `sha256Fingerprint`, `validityStatus` y `embeddedTestKeystore`, con **cero** rutas de archivo, contraseñas o llaves privadas.
2. **CA-02 (Trazabilidad OHI en `PUBLISH` y `RESIGN`):** toda publicación inicial S-124 registra filas `PUBLISH` (`batch_id = NULL`) y toda re-firma masiva registra filas `RESIGN` agrupadas por `batch_id`, incluyendo actor, hashes `SHA-384`/`SHA-256`, metadatos de certificados S-100 y SECOM, estado `SUCCESS`/`FAILED` y resumen de error sanitizado.
3. **CA-03 (Aislamiento, `statement_timeout` y Atomicidad en Disco):** la re-firma opera fuera de transacción global larga, omite limpiamente avisos de Escenario B (*Avisos a los Navegantes*), promueve `.ZIP`/`.SIGN.hex`/`.ZIP.base64` desde `.staging-*` en el mismo volumen sin alterar las primitivas ECDSA P-384, preserva intactos los archivos vigentes si falla un aviso o el *pre-flight*, y responde `409 Conflict` (`secom.resign.already-in-progress`) ante invocaciones simultáneas liberando siempre el candado en `finally`.
4. **CA-04 (Contratos Paginados y UX `ping-web`):** `/signature-audit` devuelve `PageResponseDto` (sin `PageImpl` crudo) compatible con `<app-ping-paginator>`; `/administration/s124-secom` funciona extremo a extremo con confirmación modal, estado de carga, notificaciones traducidas ES/EN (`"en vigencia"`) y `npm run lint` + `npm run build:prod` + `mvn clean test` 100 % en verde.
