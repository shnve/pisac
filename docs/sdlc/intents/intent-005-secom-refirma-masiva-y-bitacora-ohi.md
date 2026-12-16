# `intent-005`: Gobernanza Criptográfica OHI (`V11-09`): Re-firma Masiva S-124, Bitácora Auditable de Firmas y Acción Administrativa

- **ID:** `intent-005-secom-refirma-masiva-y-bitacora-ohi`
- **Versión objetivo:** PISAC `v1.1.0`
- **Estado:** `APPROVED_INTENT` *(decisiones `D-1` a `D-5` validadas y cerradas; listo para `spec-005`)*
- **Orden de ejecución:** `5 / 8` (**Dependencias cumplidas:** `intent-001`, `intent-002`, `intent-003`, `intent-004`)
- **Entregables `v1.1` cubiertos:** **`V11-09`** (`SEC-12` · Ref. Pendientes `3.6`)
- **Sustento normativo OHI / IEC:**
  - *IHO Becoming a Data Producer — Introduction Guide, Ed. 1.0.0* (`S100 SS PT_2026_05`, §8 *Certificate Revocation* y Anexo B): obligación expresa de volver a firmar todos los conjuntos de datos vigentes ante revocación o rotación de certificado.
  - *Webinar Oficial OHI SSPT (02-dic-2026, diapositivas 17 y 20)*: derechos de auditoría de la OHI y obligación del *Data Producer* de retener evidencia verificable de las operaciones de firmado.
  - *OHI S-100 Parte 15 / Parte 17 (Ed. 5.2.0)* e *IEC 63173-2:2022 (SECOM v1)*.
- **Ramas base verificadas (modo solo lectura):**
  - **`ping-api`:** **`release/v1.1.0`** @ `b3c12fb` *(incluye `V11-01`..`V11-05` en `f40d24e`, endurecimiento `spec-002` en `5336d9a`, descubrimiento/filtros PostGIS `spec-004` en `28cbada` y migraciones `db.schemes-shomar-*` con LF forzado en `.gitattributes`)*.
  - **`ping-web`:** **`release/v1.1.0`** @ `6b5ef6f` *(incluye `V11-01`..`V11-02` en `9b96d27`, tokens OIDC en memoria RAM `spec-003` en `6ddf182`..`0ca2b08` e identidad visual institucional actualizada en `ec26677`..`6b5ef6f`)*.

---

## 1. Objetivo y Problema Actual Diagnosticado

### 1.1 Objetivo
Dotar a PISAC de los controles de **gobernanza criptográfica, trazabilidad auditable y cripto-agilidad operativa** requeridos por el Esquema de Seguridad S-100 de la OHI:
1. Persistir en PostgreSQL una **bitácora auditable de firmas (`s100_signature_audit_log`)** por cada *Exchange Set* S-124 firmado (tanto al publicarse un aviso como al re-firmarse), registrando marcas UTC, identificadores de dataset/aviso, hashes criptográficos, metadatos de los certificados firmantes S-100 y SECOM, algoritmo, actor y resultado.
2. Proveer un mecanismo administrativo seguro **`POST /admin-api/secom/resign-published`** —y su correspondiente interfaz operativa en `ping-web` exclusiva para `functional-admin`— que regenere y vuelva a firmar de forma atómica todos los paquetes S-124 de advertencias náuticas publicadas en vigencia (`PUBLISHED` y elegibles para S-124) usando el almacén activo en `KEYSTORE_PATH` sin reiniciar ni recompilar la aplicación y sin recrear avisos manualmente.

### 1.2 Problema actual diagnosticado sobre `release/v1.1.0`
La inspección en solo lectura de `ping-api` (`b3c12fb`) y `ping-web` (`6b5ef6f`) evidencia cinco brechas concretas que `V11-09` debe cerrar:

1. **Cero evidencia persistente de firmado en base de datos:**
   - `SecomService.generatePublishedExchangeSetFile` (`SecomService.java:439-547`) se invoca únicamente al aprobar la publicación de un aviso (`WarningAdminService.java:1183, 1203`), escribiendo archivos en `{ping.generated-s124-folder}` sin dejar ningún asiento en PostgreSQL que permita demostrar ante una auditoría de la OHI qué certificado (serial/subject), algoritmo, hash `SHA-384` / `SHA-256`, fecha UTC y actor intervinieron en cada emisión.
2. **Ruptura inmediata de verificación SECOM al rotar o instalar certificados en `KEYSTORE_PATH`:**
   - `SecomService.buildKeystore()` (`SecomService.java:283-291`) abre dinámicamente `ping.keystore.path` en cada lectura. En consecuencia, `GET /secom/{serviceInstanceId}/v1/object` (`getDataObjects`, `L914-918`) construye el sobre JSON leyendo **en caliente** `publicCertificate` y `publicRootCertificateThumbprint` del nuevo almacén, pero adjuntando el `.ZIP.base64` y la firma `.SIGN.hex` **pre-generados en disco con la llave anterior**.
   - Por tanto, en el instante en que se instale el certificado oficial de la OHI en `/DATA/pisac/secom/secom_keystore.jks` (Fase 2/3 OHI, mar–abr 2027) o se rote/revoque una llave, **todas las advertencias náuticas publicadas previamente fallarán la validación criptográfica SECOM** (y conservarán dentro del `.ZIP` el certificado S-100 antiguo en `CATALOG.XML` y `CATALOG.SIGN`) hasta que sus artefactos en disco sean regenerados y re-firmados.
3. **Convivencia en `warning` de productos S-124 y productos nacionales no exportables (Escenario B):**
   - No todo registro con `status = PUBLISHED` en la tabla `warning` produce S-124. Según `WarningAdminService.checkWarningS124Capability` (`L1209-1227`) y `S124DownloadUtil.isS124Producible` (`L29-36`), los *Avisos a los Navegantes* y avisos *T&P* nunca se exportan a S-124 (solo las *Advertencias Náuticas* S-53 cuyo `MaritimeService.s124DataProducer = true`, con `serie.s124Identifier` e `ihoProducerCode` definidos, y únicamente para los `mandatoryLanguages` configurados en cada `Serie`). Una re-firma que barriera indiscriminadamente `WarningStatus.PUBLISHED` fallaría o generaría paquetes indebidos.
4. **Sobrescritura *in-place* no atómica frente a lectores M2M concurrentes:**
   - Actualmente `generatePublishedExchangeSetFile` construye `S100_ROOT/` dentro del directorio definitivo del paquete y sobrescribe `.ZIP`, `.ZIP.base64` y `.SIGN.hex` en pasos secuenciales (`L516-545`). Si un cliente ECDIS / *IHO SET* invoca `/secom/*/v1/object`, `/v1/object/summary` o `/api/warnings/{id}/s124` durante una re-firma en lote, puede leer un `.ZIP` truncado o un `.ZIP.base64` nuevo emparejado con un `.SIGN.hex` antiguo.
5. **Interacción con `DB_STATEMENT_TIMEOUT_MS=30000` (`spec-002` / `V11-14`):**
   - Con `statement_timeout=30000` activo en HikariCP (`application.yml:365`), ejecutar operaciones criptográficas EC P-384 y compresión ZIP de decenas/cientos de paquetes dentro de una única transacción de base de datos retendría conexiones del pool y correría riesgo de aborto al superar 30 s.

---

## 2. Alcance Exacto de `V11-09`

### 2.1 Qué entra en alcance
1. **Tabla y migración Liquibase aditiva de auditoría (`s100_signature_audit_log`):**
   - Registro inmutable (*append-only* desde la aplicación) de cada operación de firma por paquete/idioma (`es` -> `S`, `en` -> `E`), tanto en `PUBLISH` como en `RESIGN`, incluyendo éxitos (`SUCCESS`) y fallos por paquete (`FAILURE` con código simbólico opaco, sin rutas internas ni secretos).
2. **Asiento automático de auditoría en publicación normal y en re-firma:**
   - Integración en el flujo de empaquetado/firma S-100 + SECOM (`SecomService`) para calcular hashes reales de los artefactos firmados (`SHA-384` del `.gml` y `SHA-256` del `.ZIP`), extraer metadatos X.509 (`serialNumber` hexadecimal y `Subject` RFC 2253 de `s100` y `secom`) y persistir la fila de auditoría sin mantener transacciones largas durante el I/O en disco.
3. **Generación y reemplazo atómico en disco de artefactos S-124:**
   - Construcción del paquete (`S100_ROOT`, `.ZIP`, `.ZIP.base64`, `.SIGN.hex`) en directorio/archivos temporales de trabajo dentro del mismo volumen de `{ping.generated-s124-folder}` y promoción atómica (`ATOMIC_MOVE` con *fallback* controlado a `REPLACE_EXISTING`) para eliminar lecturas parciales y preservar intacto el paquete previo si fallara la regeneración de un aviso.
4. **Endpoint administrativo `POST /admin-api/secom/resign-published` (`ping-api`):**
   - Restringido exclusivamente a `@PreAuthorize("hasAuthority('functional-admin')")`.
   - Validación *pre-flight* del almacén activo en `KEYSTORE_PATH` (legibilidad, contraseña y presencia de llaves/certificados `s100` y `secom`) **antes** de tocar cualquier archivo vigente en disco.
   - Selección exclusiva de avisos `PUBLISHED` que cumplan el predicado oficial de capacidad S-124 (`S124DownloadUtil.isS124Producible` + `ihoProducerCode` válido), iterando sus `mandatoryLanguages`.
   - Control de exclusión mutua contra ejecuciones simultáneas (devolviendo error tipado controlado si ya existe una re-firma en curso).
   - Respuesta estructurada `SecomResignResultDto` con conteos auditables, metadatos de los certificados empleados, instante UTC y detalle acotado de fallos si ocurriera alguno.
5. **Documentación de variables `KEYSTORE_*` en `ping-api/.env.example`:**
   - Completar en `.env.example` las variables de cripto-agilidad que ya existen en `application.yml` (`L289-302`) pero aún no figuraban documentadas en la plantilla.
6. **Acción administrativa en `ping-web` para `functional-admin` (UI operativa):**
   - Integración siguiendo `Component -> Facade -> Api -> HttpClient` en la consola administrativa de `ping-web`, visible y ejecutable únicamente cuando `authService.hasRoleFunctionalAdmin()` es `true`, con diálogo modal de confirmación previo, bloqueo/indicador de progreso mientras se ejecuta y notificación traducida (`es.json` / `en.json`) vía `AlertMessageService`.

### 2.2 Qué queda fuera de alcance
- **Carga o modificación de archivos `.jks` / `.p12` o contraseñas desde la web/API:** por seguridad defensiva, la custodia y reemplazo físico de `/DATA/pisac/secom/secom_keystore.jks` (`0600`) y de `KEYSTORE_PASSWORD` permanece exclusivamente en el plano de administración de sistemas/bóveda TI (Carril Operativo `3.7` / `4.6`). El portal solo dispara la re-firma con el almacén ya instalado en el servidor.
- **Alteración del ciclo de vida de avisos o del flujo de visto bueno:** `resign-published` **no** cambia estados (`WarningStatus`), **no** publica borradores (`DRAFT` / `PENDING_APPROVAL`), **no** altera números de aviso ni fechas de publicación, y **no** toca avisos `CANCELLED`.
- **Algoritmos PQC dentro del sobre S-100 / SECOM:** conforme a `Especificacion_Cambios_SECOM_S100_vs_Normativa_OHI_PISAC.md` §1, el formato externo mantiene estrictamente `ECDSA secp384r1` (`SHA384withECDSA` / `SHA2_384_WITH_ECDSA`) exigido hoy por `IHO SA Root`.
- **Validación externa con BLUEMAP / `SECOMLib` en `192.168.2.182` y actualización de manuales operativos:** cubiertos en `intent-008` (`V11-10`, `V11-20`, `V11-21`).

---

## 3. Impacto Esperado por Repositorio y Capa

### 3.1 Backend (`ping-api` — rama `release/v1.1.0` @ `b3c12fb`)
- **Controlador administrativo nuevo:** `src/main/java/fr/shom/ping/controller/SecomAdminController.java` (sufijo obligatorio `*AdminController`, ruta base `/admin-api/secom`, `@PreAuthorize("hasAuthority('functional-admin')")`).
- **Servicios:**
  - `SecomService.java` (o colaborador dedicado `S100SignatureAuditService` inyectado por constructor `@RequiredArgsConstructor` para mantener cohesión y transacciones cortas independientes):
    - Escritura atómica de paquetes S-124 y cálculo de hashes `SHA-384` (`.gml`) y `SHA-256` (`.ZIP`).
    - Extracción determinista de serial (`X509Certificate.getSerialNumber().toString(16).toUpperCase()`) y `Subject` (`X500Principal.RFC2253`) tanto del certificado S-100 (`alias-shom`) como del certificado SECOM (`alias-secom`).
    - Orquestación de `resignAllPublishedWarnings(String triggeredBy)`: consulta de lectura de avisos `PUBLISHED` elegibles (hidratando asociaciones requeridas por `S124v2Util.generateGmlDatasetFile` fuera del bucle de disco para evitar `LazyInitializationException` y sin retener la transacción JDBC durante el firmado), bloqueo anti-concurrencia y asiento individual por paquete en la bitácora.
  - `WarningAdminService.java`: propagar de forma explícita y confiable el identificador del actor autenticado (o `approvedBy` / `SecurityContext`) al generar el *Exchange Set* en la aprobación de publicación (`operation_type = PUBLISH`).
- **Modelo y persistencia:**
  - `model/S100SignatureAuditLog.java` (entidad JPA) y `model/enums/` para `SignatureOperationType` (`PUBLISH`, `RESIGN`) y `SignatureAuditStatus` (`SUCCESS`, `FAILURE`).
  - `repository/S100SignatureAuditLogRepository.java` (Spring Data JPA).
  - `model/dto/SecomResignResultDto.java` (y DTO de lectura de bitácora si se aprueba en §7).
- **Pruebas unitarias y de capa web (`mvn test` en UTC):**
  - Tests `@WebMvcTest` sobre `SecomAdminController` verificando `401`/`403` para anónimo, `ping-public` y `service-user` (`SERVICE_ADMIN`, `SERVICE_APPROVER`, `SERVICE_OPERATOR`), `200 OK` para `functional-admin` y respuesta controlada ante ejecución concurrente.
  - Ampliación de `SecomAndS100ComplianceTest` (o `SecomResignAndAuditTest`) verificando: rotación en caliente entre dos keystores EC P-384 temporales en disco, validez criptográfica de los nuevos `.ZIP` / `CATALOG.XML` / `CATALOG.SIGN` / `.SIGN.hex` contra el segundo certificado, exclusión de avisos Escenario B (Avisos a los Navegantes), atomicidad ante fallo simulado (conservación del `.ZIP` previo) y exactitud de los campos persistidos en `s100_signature_audit_log`.

### 3.2 Esquema de Base de Datos y Liquibase (`ping-api/src/main/resources/db/`)
- **Archivo nuevo incremental:** `src/main/resources/db/schemes/db.schemes-shomar-signature-audit.xml` *(ver Decisión D-3 en §7 sobre el prefijo `db.schemes-shomar-*` vs `db.schemes-shn-*` para heredar automáticamente la regla `eol=lf` recién añadida en `.gitattributes` `b3c12fb`)*.
- **Registro:** un único `<include>` añadido al final de `src/main/resources/db/schemes/db.schemes.xml`, sin tocar ningún changeset existente.
- **Tabla `s100_signature_audit_log` (100 % aditiva, compatible con rollback rápido `< 5 min` del Plan `v1.1.0` §4 Fase 5):**
  - Columnas previstas: `id` (`${id.type}` UUID PK), `signed_at_utc` (`${timestamp.type}` en UTC, consistente con `db.properties.xml` y `hibernate.jdbc.time_zone: UTC`), `warning_id` (`${id.type}` UUID, **sin `ON DELETE CASCADE`** para preservar inmutabilidad histórica incluso si un registro cambiara en el futuro), `warning_full_number` (`VARCHAR(64)` opcional para lectura humana directa en auditorías), `language` (`VARCHAR(5)`), `dataset_identifier` (`VARCHAR(255)`), `operation_type` (`VARCHAR(32)`: `PUBLISH` | `RESIGN`), `gml_sha384` (`VARCHAR(96)`), `zip_sha256` (`VARCHAR(64)`), `s100_cert_serial` (`VARCHAR(128)`), `s100_cert_subject` (`VARCHAR(512)`), `secom_cert_serial` (`VARCHAR(128)`), `secom_cert_subject` (`VARCHAR(512)`), `s100_signing_algorithm` (`VARCHAR(64)`), `secom_signing_algorithm` (`VARCHAR(64)`), `triggered_by` (`VARCHAR(255)`), `status` (`VARCHAR(16)`: `SUCCESS` | `FAILURE`) y `error_code` (`VARCHAR(128)` nullable, estrictamente simbólico).
  - Índices B-tree: `idx_s100_sig_audit_warning_id` (`warning_id`) e `idx_s100_sig_audit_signed_at` (`signed_at_utc`).

### 3.3 Variables de Entorno (`.env` y `application.yml`)
- No se requieren credenciales nuevas obligatorias para arrancar, manteniendo compatibilidad hacia atrás con despliegues existentes.
- En `ping-api/.env.example` (actualmente líneas `19-25`, que solo listan `KEYSTORE_PASSWORD`, `KEYSTORE_PATH` y `KEYSTORE_TYPE`), se documentarán explícitamente las variables de cripto-agilidad ya soportadas por `application.yml` (`L294-301`):
  - `KEYSTORE_S100_CA_ALIAS`, `KEYSTORE_S100_SIGNING_ALIAS`, `KEYSTORE_S100_SIGNING_ALGORITHM`
  - `KEYSTORE_SECOM_CA_ALIAS`, `KEYSTORE_SECOM_SIGNING_ALIAS`, `KEYSTORE_SECOM_DIGITAL_SIGNATURE_ALGORITHM`, `KEYSTORE_SECOM_COMPRESSION_FLAG`
  - *(Y cualquier parámetro operativo nuevo que se acuerde en `spec-005`, siempre con valores por defecto seguros y sin secretos reales).*

### 3.4 Seguridad, OHI S-100 y SECOM
- **Exclusión de documentación pública:** al residir bajo `/admin-api/secom/**`, los endpoints nuevos quedan automáticamente cubiertos por `springdoc.paths-to-exclude: /admin-api/**` (`application.yml:21`) y protegidos por OAuth2 Resource Server en `PingApiKeycloakSecurityConfig`.
- **Separación estricta de roles:** ningún `service-user` (ni siquiera `SERVICE_ADMIN` ni `SERVICE_APPROVER`) podrá invocar la re-firma global del almacén criptográfico institucional; solo la autoridad global `functional-admin`.
- **Opacidad y protección de secretos:** ante errores de lectura del `keystore` (ruta inexistente, contraseña incorrecta, alias faltante), el backend registrará el detalle técnico solo en log interno del servidor (sin imprimir jamás `KEYSTORE_PASSWORD`), asentará/retornará únicamente un código simbólico seguro (ej. `secom.resign.keystore-unavailable`) y mantendrá `server.error.include-message=never`.
- **Continuidad sin corte para clientes M2M (`/secom/**` y `/nw/**`):** el reemplazo atómico garantiza que durante la ejecución de `resign-published` ningún buque ni validador *IHO SET* reciba respuestas corruptas o desafíos/errores HTTP transitorios.

### 3.5 Frontend (`ping-web` — rama `release/v1.1.0` @ `6b5ef6f`)
- **Configuración de rutas API:** añadir entradas tipadas bajo `adminApi.secom` en `src/environments/environment.default.ts` consumidas con `environment.baseAdminApiUrl`.
- **Capas desacopladas (`convenciones.md` §1.3):**
  - `src/app/api/secom-admin.api.ts` (`HttpClient` tipado).
  - `src/app/facades/secom-admin.facade.ts` (y estado reactivo `isResigning$` / último resultado / bitácora si aplica).
  - Componente administrativo en `src/app/admin/` protegido por `FunctionalAdminGuard` y/o `*ngIf="authService.hasRoleFunctionalAdmin()"` *(ver Decisión D-1 en §7)*.
- **Experiencia de usuario e i18n (`es.json` y `en.json`):**
  - Paridad total de claves ES/EN empleando la terminología oficial obligatoria (*"en vigencia"*, *"Advertencias Náuticas"*).
  - Diálogo de confirmación (`p-confirmDialog` / modal institucional) advirtiendo el alcance de la operación antes de enviar el `POST`.
  - Botón deshabilitado + *spinner* durante la ejecución y notificación de resultado mediante `AlertMessageService` filtrando únicamente claves i18n conocidas.

---

## 4. Restricciones Inviolables Aplicables (`.agent/rules/`)

1. **Licencia EUPL v1.2 y paquete `fr.shom.ping` (`arquitectura.md` §4.1):** mantener intacto el paquete raíz `fr.shom.ping` y los avisos de autoría existentes.
2. **Regla estricta de 4 ojos (`arquitectura.md` §4.2):** prohibido que la herramienta de re-firma altere estados de `Warning`, publique avisos pendientes o debilite `WarningAdminService.approve`.
3. **Conformidad OHI S-100 / S-124 `2.0.0` / SECOM e higiene de siglas (`arquitectura.md` §4.3):**
   - Cero invención o modificación de MRNs (`urn:mrn:iho:...`), `Subject` X.509, `.csr` o códigos OHI.
   - Prohibido introducir `DHN`, `urn:mrn:mcp` o incluir `OCHINA` dentro de metadatos técnicos S-100/S-124/SECOM.
   - Conservar S-124 exclusivamente en `2.0.0` y firmas en `ECDSA P-384` (`SHA384withECDSA` / `SHA2_384_WITH_ECDSA`).
4. **Inmutabilidad de Liquibase y `ddl-auto: validate` (`arquitectura.md` §4.4, `convenciones.md` §1.2):** prohibido editar changesets previos; nuevo archivo incremental con finales de línea **LF** al final de `db.schemes.xml`.
5. **Tiempo UTC, concurrencia y prevención Path Traversal (`arquitectura.md` §4.6):**
   - Todas las marcas temporales (`signed_at_utc`, `executedAtUtc`, `<XC:issueDate>`) calculadas en `ZoneOffset.UTC`.
   - Prohibido almacenar estado mutable no *thread-safe* en singletons `@Service`; normalizar y verificar `target.startsWith(baseDir)` en rutas de trabajo de `{generated-s124-folder}`.
6. **Flujo de submódulos y supervisión humana (`arquitectura.md` §4.7, `convenciones.md` §5):** secuencia estricta *de adentro hacia afuera* sobre ramas derivadas de `release/v1.1.0`; prohibido `git commit` en esta Etapa 1 y prohibido `git push` o `merge` a `main` sin instrucción explícita.

---

## 5. Criterios de Éxito Verificables

1. **Control de acceso estricto (`@WebMvcTest` + Karma/Jasmine `.spec.ts`):**
   - `POST /admin-api/secom/resign-published` responde `401`/`403` para usuarios no autenticados, usuarios de `ping-public` y usuarios `service-user` (incluidos `SERVICE_ADMIN` y `SERVICE_APPROVER`), y `200 OK` únicamente para `functional-admin`.
   - En `ping-web`, las pruebas unitarias verifican que la entrada/botón no se renderiza y la ruta (si es dedicada) rechaza navegación cuando `hasRoleFunctionalAdmin()` es `false`.
2. **Rotación criptográfica real e integridad atómica (`mvn test` con JDK 21 portable en UTC):**
   - Al publicar un aviso S-124 con un keystore EC P-384 `A`, rotar `ping.keystore.path` a un segundo keystore EC P-384 `B` y ejecutar la re-firma masiva:
     - Los archivos `.ZIP`, `CATALOG.XML`, `CATALOG.SIGN` y `.SIGN.hex` de los idiomas obligatorios (`es`/`en`) se actualizan atómicamente y validan criptográficamente contra los certificados de `B` (y `GET /v1/object` entrega un par certificado + firma 100 % consistente).
     - Los avisos `PUBLISHED` de Escenario B (*Avisos a los Navegantes*) y avisos en otros estados (`DRAFT`, `PENDING_APPROVAL`, `CANCELLED`) son ignorados sin error.
     - Si el keystore `B` es ilegible o falla un aviso puntual, ningún paquete `.ZIP` válido previo en disco queda truncado ni borrado.
3. **Trazabilidad completa en `s100_signature_audit_log`:**
   - Se persisten filas `PUBLISH` y `RESIGN` con `signed_at_utc` en UTC, `gml_sha384` (96 hex), `zip_sha256` (64 hex), seriales y `Subject` X.509 de S-100 y SECOM, `triggered_by` y `status`.
   - La migración Liquibase aplica limpio sobre PostgreSQL (`ping_api_db`) con `spring.jpa.hibernate.ddl-auto=validate`.
4. **Calidad integral Frontend y Backend:**
   - `mvn test` en `ping-api` al 100 % en verde; `npm run lint`, `npm run build:prod` (`--source-map=false`) y `npx ng test --watch=false --browsers=ChromeHeadless` sobre los nuevos `.spec.ts` en `ping-web` sin errores.

---

## 6. Riesgos Técnicos y Mitigaciones Previstas

| Riesgo | Impacto | Mitigación Arquitectónica para `spec-005` |
| :--- | :---: | :--- |
| **Desfase temporal entre `.ZIP.base64` y `.SIGN.hex` durante lecturas SECOM en vivo** | Alto | Generar archivos nuevos con sufijo temporal en el mismo directorio/volumen y promoverlos con movimiento atómico; si falla cualquier paso antes del cierre, limpiar temporales y conservar los archivos vigentes. |
| **Agotamiento de HikariCP o disparo de `statement_timeout=30000` en lotes grandes** | Medio | No envolver el bucle de escritura/firma en disco dentro de un `@Transactional` global: cargar IDs/entidades hidratadas en lectura corta, firmar en disco fuera de transacción y guardar cada fila de `s100_signature_audit_log` en transacción corta independiente. |
| **Doble clic o invocación concurrente por dos administradores `functional-admin`** | Medio | Bloqueo de exclusión mutua (`AtomicBoolean` en instancia única o `ShedLock` si se requiere coordinación en clúster) que rechace de inmediato una segunda ejecución concurrente sin corromper archivos. |
| **Diferencia de finales de línea CRLF/LF en Windows sobre XML de Liquibase** | Medio | Alinear el nombre del archivo Liquibase con la regla `text eol=lf` de `ping-api/.gitattributes` (`b3c12fb`) para evitar roturas de checksum MD5 entre Windows y Linux Ubuntu. |

---

## 7. Decisiones Arquitectónicas Validadas (`D-1` a `D-5` — Aprobadas para `spec-005`)

1. **D-1 · Ubicación en `ping-web` (`APROBADA`):**
   - Vista dedicada **`/administration/s124-secom`** en el bloque exclusivo de `functional-admin` del menú **Administración** (`MenuComponent.addAdministrationItems()`, junto a *Cartografía*, protegida con `FunctionalAdminGuard` y `*ngIf="authService.hasRoleFunctionalAdmin()"`), mostrando estado de solo lectura de los certificados activos, acción de **Re-firma masiva S-124** con confirmación modal y tabla paginada de auditoría de firmas.
2. **D-2 · Endpoints en `/admin-api/secom/` (`APROBADA`):**
   - Además de **`POST /admin-api/secom/resign-published`**, exponer **`GET /admin-api/secom/certificates-status`** (únicamente metadatos públicos X.509: `subject`, `issuer`, `serial`, vigencia `notBefore`/`notAfter`, algoritmo, huella `SHA-256`, estado de vencimiento e indicador de almacén de prueba embebido — jamás `KEYSTORE_PATH`, contraseñas ni claves privadas) y **`GET /admin-api/secom/signature-audit`** paginado mediante DTO estable para `functional-admin`.
3. **D-3 · Migración Liquibase y columna temporal UTC (`APROBADA`):**
   - Usar **`src/main/resources/db/schemes/db.schemes-shomar-signature-audit.xml`** con `${timestamp.type}` mapeado a `java.time.Instant` en **UTC** (`ZoneOffset.UTC` / `hibernate.jdbc.time_zone: UTC`), registrado al final de `db.schemes.xml`, y agregar preventivamente `src/main/resources/db/schemes/db.schemes-shn-*.xml text eol=lf` en `ping-api/.gitattributes`.
4. **D-4 · Exclusión mutua ante re-firma concurrente (`APROBADA`):**
   - Bloqueo atómico en memoria (`AtomicBoolean` liberado siempre en bloque `finally`) que responda HTTP **`409 Conflict`** con cuerpo JSON controlado y clave simbólica **`secom.resign.already-in-progress`** si ya existe una ejecución en curso.
5. **D-5 · Denominación institucional y terminología en `es.json` / `en.json` (`APROBADA`):**
   - Emplear denominación **`SHOMAR`** / redacción neutra (*"certificado institucional activo"*) en las nuevas cadenas visibles del portal, respetando estrictamente la terminología **`"en vigencia"`** (nunca `"en vigor"`), sin tocar alias técnicos (`shn`, `ping_secom`, `s100_root`, `secom_root`) ni campos `Subject` X.509.
