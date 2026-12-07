# `intent-005`: Re-firma Masiva de Avisos S-124 Publicados, Bitácora Auditable OHI y Acción Administrativa en Portal

- **ID:** `intent-005-secom-refirma-masiva-y-bitacora-ohi`
- **Versión objetivo:** PISAC `v1.1.0`
- **Estado:** `APPROVED_INTENT` (listo para `spec`)
- **Orden de ejecución:** `5 / 8` (**Dependencias:** `intent-004`)
- **Entregables `v1.1` cubiertos:** **`V11-09`** (`SEC-12`)
- **Hallazgos estáticos cubiertos:** Gobernanza criptográfica, trazabilidad de auditoría OHI y capacidad de rotación de llaves sin recrear avisos
- **Ramas base obligatorias:**
  - `ping-api` y `ping-web`: ramificar e integrar **exclusivamente sobre `release/v1.1.0`** (preservando `V11-01` a `V11-05` ya aplicados en `f40d24e` y `9b96d27`, y construyendo sobre los cambios de `SecomController`/`SecomService` de `intent-004`).

---

## 1. Objetivo

Implementar los controles de **gobernanza criptográfica y cripto-agilidad** exigidos por la normativa de la OHI (*Becoming a Data Producer Guide* §8 sobre revocación/rotación de certificados y derechos de auditoría del *IHO Security Scheme*):
1. Registrar una **bitácora auditable persistente en base de datos** por cada operación de firma digital S-100 Parte 15 / SECOM generada en `ping-api`.
2. Exponer el endpoint administrativo **`POST /admin-api/secom/resign-published`** y su correspondiente **acción operativa en la consola de `ping-web`** (exclusiva para `functional-admin`), permitiendo regenerar y re-firmar en lote todos los paquetes S-124 de avisos vigentes (`PUBLISHED`) al instalar el certificado oficial OHI, rotar llaves o responder a una revocación.

---

## 2. Alcance y Requisitos

### 2.1 En alcance — Backend (`ping-api`)
1. **Migración Liquibase incremental (`s100_signature_audit_log`):**
   - Crear nuevo archivo `src/main/resources/db/schemes/db.schemes-shn-signature-audit.xml` e incluirlo al final de `db/schemes/db.schemes.xml`.
   - Definir la tabla `s100_signature_audit_log` con columnas auditables: `id` (`UUID` PK), `signed_at_utc` (`TIMESTAMP WITH TIME ZONE` / UTC obligatorio), `warning_id` (`UUID` referencia al aviso), `language` (`VARCHAR(5)`: `es`/`en`), `dataset_identifier` (`VARCHAR(255)`), `operation_type` (`VARCHAR(32)`: `PUBLISH` | `RESIGN`), `gml_sha384` (`VARCHAR(96)`), `zip_sha256` (`VARCHAR(64)`), `s100_cert_serial` (`VARCHAR(128)`), `s100_cert_subject` (`VARCHAR(512)`), `secom_cert_serial` (`VARCHAR(128)`), `signing_algorithm` (`VARCHAR(64)`), `triggered_by` (`VARCHAR(255)` usuario autenticado o sistema), `status` (`SUCCESS` | `FAILURE`) y `error_code` opcional (sin rutas internas sensibles).
   - Añadir índices sobre `warning_id` y `signed_at_utc DESC`.
2. **Registro automático en flujo de publicación y re-firma:**
   - Integrar en `SecomService` el asiento automático en `s100_signature_audit_log` cada vez que se firme un *Exchange Set* S-124 al publicar un aviso (`operation_type = PUBLISH`) y al re-firmarlo (`operation_type = RESIGN`).
3. **Endpoint administrativo de re-firma masiva (`POST /admin-api/secom/resign-published`):**
   - Proteger estrictamente con `@PreAuthorize("hasAuthority('functional-admin')")` bajo `/admin-api/**` (excluido de Swagger público).
   - Recorrer todos los avisos actualmente en estado `PUBLISHED` (en ambos idiomas activos `es` y `en`), recargar el almacén configurado en `KEYSTORE_PATH` (permitiendo aplicar un certificado recién instalado en `/DATA/pisac/secom/` sin recompilar), regenerar de forma atómica los archivos firmados en disco (escribiendo en temporal/reemplazo seguro para no dejar `.ZIP` o `.SIGN.hex` truncados ante lectores SECOM concurrentes) y asentar cada operación en `s100_signature_audit_log` con el `preferred_username`/email del `functional-admin` invocante.
   - Retornar un DTO estructurado `SecomResignResultDto` (ej. `totalWarnings`, `packagesResigned`, `failedCount`, `s100CertificateSubject`, `s100CertificateSerial`, `executedAtUtc`, y lista acotada de identificadores de aviso fallidos si existiera alguno).
   - Proteger contra ejecuciones simultáneas duplicadas (ej. bloqueo en memoria `AtomicBoolean` o `ShedLock` devolviendo `409 Conflict` / `400 BadRequestException` con clave i18n si ya hay una re-firma masiva en curso).

### 2.2 En alcance — Frontend (`ping-web`)
4. **Acción administrativa de Re-firma Masiva S-124 para `functional-admin` (Requisito obligatorio):**
   - Seguir estrictamente la arquitectura por capas de `ping-web` (`Api` -> `Facade` -> `Component`):
     - Cliente HTTP tipado hacia `${environment.baseAdminApiUrl}secom/resign-published` (registrando la ruta en `environment.default.ts` bajo `adminApi`).
     - **Control de visibilidad estricto:** el botón/acción debe renderizarse y habilitarse **únicamente** cuando `authService.hasRoleFunctionalAdmin()` sea `true` (oculto para `service-user`, incluso si es `SERVICE_ADMIN` o `SERVICE_APPROVER`).
     - **Diálogo de confirmación previo:** antes de disparar el `POST`, mostrar diálogo modal institucional explicando que se regenerarán y volverán a firmar todos los paquetes S-124 (`ES` / `EN`) de las advertencias náuticas publicadas en vigencia con el certificado activo del servidor.
     - **Estado de carga (*loading*):** deshabilitar el botón y mostrar indicador visual de progreso mientras la petición está en vuelo para impedir doble clic.
     - **Reporte de resultado vía `AlertMessageService`:** mostrar notificación traducida (`es.json` y `en.json`) indicando éxito con el conteo de avisos/paquetes re-firmados y serial del certificado, o alerta de advertencia/error traducida si hubo paquetes fallidos o si ya existía una ejecución en curso (nunca renderizar mensajes crudos de error `500`).

### 2.3 Fuera de alcance
- Modificación de estados del ciclo de vida del aviso (`WarningStatus` y regla de 4 ojos no cambian: la re-firma solo regenera artefactos criptográficos de avisos que **ya están** en estado `PUBLISHED`).

---

## 3. Submódulos, Rutas Clave y Estrategia de Rama

| Componente | Rama Base / Integración | Archivos / Rutas Clave |
| :--- | :--- | :--- |
| **`ping-api`** | **`release/v1.1.0`** *(ej. `feat/v1.1-secom-refirma-y-bitacora` -> PR/merge a `release/v1.1.0`)* | `src/main/resources/db/schemes/db.schemes-shn-signature-audit.xml`, `db.schemes.xml`, `model/S100SignatureAuditLog.java`, `model/dto/SecomResignResultDto.java`, `repository/S100SignatureAuditLogRepository.java`, `controller/SecomAdminController.java` (`*AdminController`), `service/SecomService.java`, `src/test/java/fr/shom/ping/service/SecomAndS100ComplianceTest.java` |
| **`ping-web`** | **`release/v1.1.0`** *(ej. `feat/v1.1-admin-refirma-s124` -> PR/merge a `release/v1.1.0`)* | `src/environments/environment.default.ts`, `src/app/api/`, `src/app/facades/`, `src/app/admin/` (vista administrativa de `functional-admin`), `src/assets/i18n/es.json`, `src/assets/i18n/en.json`, `*.spec.ts` |

---

## 4. Restricciones Aplicables de `.agent/rules/`

- **`arquitectura.md` §4.2, §4.3 y §4.4:** No puentea la regla de 4 ojos (solo opera sobre avisos ya `PUBLISHED`); mantiene firmas `ECDSA P-384` (`SHA384withECDSA` / `SHA2_384_WITH_ECDSA`); migración Liquibase 100 % aditiva e inmutable al final de `db.schemes.xml` con `hibernate.ddl-auto: validate`.
- **`arquitectura.md` §4.6 y `convenciones.md` §1.2:** Controlador administrativo con sufijo `*AdminController` bajo `/admin-api/**`; marcas de tiempo en `ZoneOffset.UTC`; prohibido registrar contraseñas de `keystore` en BD o logs.
- **`convenciones.md` §1.1, §1.3 y §2.2:** Paridad completa de claves en `es.json` y `en.json` empleando terminología oficial (*"en vigencia"*); notificaciones por `AlertMessageService`.

---

## 5. Criterios de Éxito Verificables

1. **Seguridad de acceso (`@WebMvcTest` + UI):** `POST /admin-api/secom/resign-published` devuelve `403 Forbidden` para usuarios anónimos, `ping-public` y `service-user` (incluyendo `SERVICE_ADMIN` y `SERVICE_APPROVER`), y `200 OK` únicamente para `functional-admin`. En `ping-web`, un test `.spec.ts` verifica que el botón no existe en el DOM para roles distintos de `functional-admin`.
2. **Integridad criptográfica y atómica:** al ejecutar la re-firma tras rotar a un segundo keystore EC P-384 en pruebas unitarias, los paquetes `.ZIP`, `CATALOG.XML`, `CATALOG.SIGN` y `.SIGN.hex` de los avisos `PUBLISHED` pasan la verificación criptográfica contra el nuevo certificado y generan registros `operation_type = RESIGN` en la bitácora con hashes `SHA-384`/`SHA-256`, serial y `signed_at_utc` en UTC.
3. **UX completa en `ping-web`:** el clic en el botón abre diálogo de confirmación; al confirmar, muestra estado de carga, invoca el endpoint y presenta resumen traducido ES/EN mediante `AlertMessageService`; `npm run lint`, `npm run build:prod` y tests unitarios pasan sin errores.
4. **Migración Liquibase válida:** aplica sin errores sobre PostgreSQL local (`ping_api_db`) con `ddl-auto: validate`.

---

## 6. Preguntas Abiertas para `spec.md`

1. **Ubicación exacta del botón en la consola de `functional-admin` en `ping-web`:** ¿lo ubicamos en la barra superior de la consola administrativa de **Series** o **Avisos / Configuración del sistema** (o en una tarjeta/sección dedicada de *Administración → Servicios S-124 / Certificados* visible en el menú lateral de `functional-admin`)?
2. **Consulta de bitácora:** ¿basta en `v1.1.0` con persistir `s100_signature_audit_log` en PostgreSQL + retornar el resumen del último lote en `SecomResignResultDto` (consultable por auditoría SQL / respaldos), o añadimos también un `GET /admin-api/secom/signature-audit` paginado de solo lectura para `functional-admin`?
