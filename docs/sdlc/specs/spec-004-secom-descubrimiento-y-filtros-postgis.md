# `spec-004`: Especificación Técnica — Completitud Funcional SECOM v1 (`/v1/ping`, `/v1/object/summary`) y Filtrado Espacial/Temporal PostGIS

- **ID de Spec:** `spec-004-secom-descubrimiento-y-filtros-postgis`
- **Intent origen:** [intent-004-secom-descubrimiento-y-filtros-postgis.md](../intents/intent-004-secom-descubrimiento-y-filtros-postgis.md)
- **Plan asociado:** *consolidado en la §8 de este documento (economía de contexto, siguiendo la convención de `spec-003`).*
- **Versión objetivo:** PISAC `v1.1.0`
- **Estado:** `COMPLETED` *(implementado en `ping-api` `28cbada` sobre `release/v1.1.0` y auditado en `/04-review-deploy`)*
- **Entregables `v1.1` y hallazgos cubiertos:** **`V11-06`** (`SEC-09`), **`V11-07`** (`SEC-10`), **`V11-08`** (`SEC-11`), **`B.2`** (`100 %`)
- **Impacto Multi-Submódulo:**
  - **`ping-api`** (**`release/v1.1.0`**, implementado en `28cbada` sobre `6b5ef6f`, preservando `f40d24e` [firmas ECDSA P-384 y visto bueno 4 ojos], `5336d9a` [`spec-002`] y `221eba2` [`spec-003`]): **todo el cambio funcional y de indexación espacial Liquibase**.
  - **`ping-web`** (**`release/v1.1.0`**, HEAD actual en `fb3c54b`): **sin cambios**.
  - **Meta-repositorio (`pisac` — rama `main` @ `16eed1e`):** este artefacto `spec-004`, actualización del anexo SECOM en `docs/sdlc/runbook-despliegue-v1.1.0.md` en Etapa 3/4 y actualización del puntero de `ping-api` al cierre (excluyendo `docs-internos`).

---

## 1. Decisiones de Diseño Propuestas (Para Visto Bueno Humano)

La inspección directa del código fuente de `ping-api`, del esquema Liquibase (`db.properties.xml` / `db.schemes-*.xml`) y del bytecode de `org.grad.secom:secom-core-jakarta:0.0.50` permite resolver las tres preguntas abiertas de `intent-004` §6 y fijar las decisiones arquitectónicas siguientes:

| # | Decisión | Estado | Resolución Arquitectónica |
| :-: | :--- | :-: | :--- |
| **D-1** | **Geometrías del aviso evaluadas en `ST_Intersects` (`intent-004` §6.1)** | **Aprobada** | Evaluar la intersección espacial exclusivamente contra las geometrías del dataset S-124 del aviso: **`warning_feature_part_geometry.geom` UNIÓN `warning_feature_part_affected_area.geom`** mediante semi-joins `EXISTS (...)` (evitando duplicados o conteos inflados en `totalItems`). **No** se intersecta contra `sub_area.geom` (`warning_general_area`). Cuando `geometry` se omite (`null` o `""`), no se aplica la cláusula `EXISTS`, por lo que sí se incluyen avisos publicados generales sin geometría puntual; jamás se exponen avisos en `DRAFT`, `PENDING_APPROVAL`, `REJECTED`, `MODEL` ni `CANCELLED` (`w.status = 'PUBLISHED'`). |
| **D-2** | **Orden de ejes WKT (`lon lat`), EWKT `SRID=4326` e índices funcionales GiST sobre `ST_Transform(geom, 4326)` (`intent-004` §6.2)** | **Aprobada** | Todas las columnas geométricas existentes en PostgreSQL están tipadas como `Geometry(Geometry, 3857)` (`db.properties.xml` L16) y **no tienen ningún índice espacial GiST**. Para no alterar tipos de columna ni romper OpenLayers/`JacksonConfig`/`ddl-auto=validate`, se mantienen las columnas en `3857` y se crean **índices funcionales GiST inmutables sobre `ST_Transform(geom, 4326)`** en una migración Liquibase puramente aditiva (`db.schemes-shomar-secom-spatial-indexes.xml`). En SQL, el lado izquierdo de `ST_Intersects` se mantiene **exactamente** como `ST_Transform(wfpg.geom, 4326)` / `ST_Transform(wfpaa.geom, 4326)` (sin envolver `geom` en `ST_ShiftLongitude` ni `CASE`), y el cruce del antimeridiano (`±180°`) se parte exclusivamente en el lado de la geometría de consulta en JTS antes de enlazar `:wkt4326`. |
| **D-3** | **Comportamiento determinista ante `unlocode` (`intent-004` §6.3)** | **Aprobada** | El modelo de dominio de PISAC (`Warning`, `Serie`, `SubArea`, `MaritimeEntity`) **no posee columna ni mapeo de códigos portuarios UN/LOCODE**. Si `unlocode` se omite o viene vacío (`""`), no aplica filtro; si tiene formato distinto de `[A-Z]{5}` **o** contiene un código UN/LOCODE no vacío (ej. `VELAG`), se responde **`400 Bad Request`** explícito con `responseText` indicando que el filtrado por `unlocode` no está soportado para advertencias náuticas S-124 y debe emplearse `geometry` (WKT `EPSG:4326`), evitando tanto falsos positivos silenciosos como listas vacías engañosas en ECDIS. |
| **D-4** | **Rutas normativas SECOM v1 y serialización JSON sin campos `null` (`IEC 63173-2` / `SECOMLib`)** | **Aprobada** | En IEC 63173-2:2022 Ed. 1.0 (`GetSummarySecomInterface.GET_SUMMARY_INTERFACE_PATH`), la ruta normativa de descubrimiento es **`GET /secom/{serviceInstanceId}/v1/object/summary`** (no existe `/v1/dataset/summary` en SECOM v1; dataset vs. exchange set se discrimina con `containerType=1`). Dado que las clases de `secom-core-jakarta` carecen de `@JsonInclude(NON_NULL)`, se extienden con DTOs ligeros `@JsonInclude(NON_NULL)` (`PingResponseObjectDto`, `GetSummaryResponseObjectDto`, `SummaryObjectDto`, siguiendo el patrón ya existente en `GetResponseObjectDto`) y un `@ExceptionHandler` local en `SecomController` para que todas las respuestas `200`, `400`, `403` y `404` de `/secom/**` sean JSON SECOM limpio (`{"responseText": "..."}` o `{}`), 100 % deserializable por `SECOMLib` y sin exponer trazas internas. |
| **D-5** | **Ventana temporal UTC y formatos ISO-8601 aceptados en `validFrom` / `validTo`** | **Aprobada** | La vigencia efectiva en UTC de un aviso `PUBLISHED` es `[COALESCE(w.publication_time, w.creation_date), w.cancellation_date]` (`NULL` = vigencia abierta), evaluada por solapamiento inclusivo de intervalos (`publication_time <= validTo` y `cancellation_date IS NULL OR cancellation_date >= validFrom`). No se usa la función heredada `format_date_or_time` de Liquibase (`0.34.0`) porque contiene un desfase francés fijo de `+1 hour`. El parser acepta **ambas** variantes ISO-8601 exigidas por clientes reales: formato básico IEC 63173-2 / `SECOMLib` (`yyyyMMdd'T'HHmmss[Z|±HHmm]`, asumiendo `UTC` si carece de zona) y formato extendido RFC 3339 (`yyyy-MM-dd'T'HH:mm:ss[.SSS][Z|±HH:mm]`), normalizados estrictamente a `Instant` (`ZoneOffset.UTC`), respondiendo `400` si `validFrom > validTo`. |
| **D-6** | **Conservación del contrato de paginación `1`-based de SHOM / IHO Test** | **Aprobada** | Se conserva intacta la convención de paginación de `SecomService` validada en `SecomAndS100ComplianceTest`: `page` por defecto `1` (`1`-based -> offset `0`); `page=0` sin `dataReference` devuelve `200 OK` con lista vacía y `totalItems` real; `page < 0` o `pageSize` fuera de `[1, secomPageSizeMax (40)]` devuelve `400 Bad Request`; `pageSize` omitido devuelve hasta `secomPageSizeMax` (`40`), con `ORDER BY w.publication_time DESC, w.id ASC` determinista. Se corrige el cálculo de `PaginationObject.totalItems` en `/v1/object` y `/v1/object/summary` para reflejar el total **filtrado** por criterios espaciales/temporales en lugar del conteo global sin filtrar de la serie. |

---

## 2. Diagnóstico Técnico Exacto del Código Actual (`ping-api` @ `6b5ef6f`)

1. **`GET /secom/{serviceInstanceId}/v1/ping` devuelve cuerpo vacío sin `Content-Type: application/json` (`V11-06` / `SEC-09`):**
   - En [SecomController.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/controller/SecomController.java#L53-L68), `checkIfServiceInstanceIsAvailable` declara `public void` sin `produces = APPLICATION_JSON`. Los clientes conformes a `org.grad.secom.core.interfaces.PingSecomInterface` (`SECOMLib` / *IHO SECOM Service Test*) esperan `200 OK` con `Content-Type: application/json` y un objeto JSON deserializable como `PingResponseObject` (`{}` o `{"lastPrivateInteractionTime":"yyyyMMddTHHmmssZ"}`).
2. **`/v1/capability` reporta `getSummary: false` y no existe `/v1/object/summary` (`V11-07` / `SEC-10`):**
   - En [SecomService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/SecomService.java#L161-L172), `getImplementedInterfaces()` fija `implementedInterfaces.setGetSummary(false)`, impidiendo que un ECDIS S-100 descubra los `dataReference` (UUID), tamaños `.ZIP` y fechas de modificación antes de descargar paquetes completos en `/v1/object`.
   - En [SwaggerConfig.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/SwaggerConfig.java#L181-L364), `localizeOperation`, `localizeParameter`, `localizeResponse` y `localizeSchemaProperty` aún no contemplan la ruta `/v1/object/summary` ni los parámetros `geometry`, `validFrom`, `validTo` y `unlocode`.
3. **Parámetros `geometry`, `validFrom`, `validTo` y `unlocode` admitidos en URL pero ignorados (`V11-08` / `SEC-11` / `B.2`):**
   - [SecomController.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/controller/SecomController.java#L160-L165) declara explícitamente en comentario: `// unlocode, validFrom, validTo, geometry are not used for now... These parameters are just ignored.`
   - [SecomGetResponseObjectSearchCriteria.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/model/predicate/SecomGetResponseObjectSearchCriteria.java#L23-L46) no declara dichos campos, y [SecomService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/SecomService.java#L565-L567) calcula `totalItems` con `warningRepository.countByStatusAndSerie(PUBLISHED, serie)`, ignorando cualquier filtro.
4. **Esquema PostGIS: columnas en `EPSG:3857` sin índices espaciales GiST ni índices en FK de colecciones:**
   - [Dockerfile](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/Dockerfile#L1) construye `ping_api_db` sobre `postgis/postgis:13-3.1` (con la extensión `postgis` preinstalada por el entrypoint oficial `10_postgis.sh` tanto en desarrollo `docker-compose.yml` como en producción `docker-compose.prod.yml`).
   - En [db.properties.xml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/resources/db/schemes/db.properties.xml#L16-L19), `${geometry.type}` se define como `Geometry(Geometry, 3857)` y `${timestamp.type}` como `TIMESTAMP` (persistido en UTC gracias a `spring.jpa.properties.hibernate.jdbc.time_zone: UTC` en [application.yml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/resources/application.yml#L406) y `-Duser.timezone=UTC`).
   - En [db.schemes-0.1.0.xml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/resources/db/schemes/db.schemes-0.1.0.xml#L171-L206), las tablas `warning_feature_part_geometry` y `warning_feature_part_affected_area` carecen tanto de índice espacial `USING GIST` sobre `geom` como de índice B-tree sobre `feature_part_id`.
5. **Respuestas de error en `/secom/**` bajo Spring Boot 3.4:**
   - Cuando `SecomController` lanza `ResponseStatusException` o falla `@Validated` (`MethodArgumentNotValidException`), [PingApiExceptionHandler.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/PingApiExceptionHandler.java) devuelve `ProblemDetail` (`application/problem+json`) o `{"invalid-arguments": ...}`, en vez del objeto JSON SECOM esperado por `SECOMLib` (`GetResponseObject` / `GetSummaryResponseObject` con `responseText` y `Content-Type: application/json`).
6. **Perímetro de seguridad y Nginx ya compatibles:**
   - [PingApiKeycloakSecurityConfig.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/PingApiKeycloakSecurityConfig.java#L160-L165) permite acceso M2M público sin sesión (`STATELESS`, `.anyRequest().permitAll()`) a `/secom/**`, y [nginx-servicios-datos.conf](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/servidor/nginx-servicios-datos.conf#L16-L22) ya enruta todo el prefijo `location /secom/` hacia `http://127.0.0.1:8080/secom/` sin desafíos interactivos ni redirecciones.

---

## 3. Contrato Funcional SECOM v1 (IEC 63173-2 Ed. 1.0 / OHI S-100)

### 3.1 Matriz de Endpoints M2M Públicos (`/secom/{serviceInstanceId}/v1/...`)

Cada instancia SECOM corresponde a un par `<serie_en_minusculas_con_guion_bajo>_<idioma_obligatorio>` cuya `Serie` posea `s124Identifier` no vacío (ej. `advertencia_local_ve_es`, `advertencia_local_ve_en`, `advertencia_costera_ve_es`, `advertencia_costera_ve_en`, `navarea_ve_en`).

| Endpoint | Método y `Content-Type` | Modelo de Respuesta (`200 OK`) | Códigos de Error (`application/json`) |
| :--- | :--- | :--- | :--- |
| `/secom/{serviceInstanceId}/v1/ping` | `GET` → `application/json` | `PingResponseObjectDto` (`extends PingResponseObject`) | `400` (`serviceInstanceId` con HTML/caracteres inválidos), `404` (instancia inexistente) |
| `/secom/{serviceInstanceId}/v1/capability` | `GET` → `application/json` | `CapabilityResponseObject` (`get: true`, **`getSummary: true`**) | `400` (`@NoHtml`), `404` (instancia inexistente) |
| `/secom/{serviceInstanceId}/v1/object/summary` | `GET` → `application/json` | `GetSummaryResponseObjectDto` (`extends GetSummaryResponseObject`) | `400` (parámetro/WKT/rango UTC inválido), `403` (serie sin `s124Identifier`), `404` (instancia inexistente) |
| `/secom/{serviceInstanceId}/v1/object` | `GET` → `application/json` | `GetResponseObjectDto` (`extends GetResponseObject`) | `400` (parámetro/WKT/rango UTC inválido o serie distinta en `dataReference`), `403` (serie sin `s124Identifier`), `404` (instancia o `dataReference` no publicado/inexistente) |

### 3.2 Esquemas JSON Exactos de Respuesta

#### A. `GET /secom/{serviceInstanceId}/v1/ping` (`200 OK`)
`PingResponseObjectDto` extiende `org.grad.secom.core.models.PingResponseObject` con `@JsonInclude(NON_NULL)`. Dado que PISAC opera como servicio público M2M sin sesiones privadas mTLS por consumidor, `lastPrivateInteractionTime` permanece `null` y se omite limpiamente en JSON (evitando `"lastPrivateInteractionTime": null` frente a validadores JSON Schema estrictos, y siendo deserializable al 100 % como `PingResponseObject` por `SECOMLib`):
```json
{}
```
*(Si en una evolución futura se poblara `lastPrivateInteractionTime`, `DateTimeSerializer` de `secom-core-jakarta` bajo `-Duser.timezone=UTC` lo serializa automáticamente en formato básico UTC IEC 63173-2: `"20261214T141932Z"`).*

#### B. `GET /secom/{serviceInstanceId}/v1/capability` (`200 OK`)
Se actualiza `SecomService.getImplementedInterfaces()` cambiando únicamente `implementedInterfaces.setGetSummary(true)`:
```json
{
  "capability": [
    {
      "containerType": 1,
      "dataProductType": "S124",
      "productSchemaUrl": "https://registry.iho.int/productspec/list.do",
      "serviceVersion": "1.0.0",
      "implementedInterfaces": {
        "upload": false,
        "uploadLink": false,
        "get": true,
        "getByLink": false,
        "getSummary": true,
        "subscription": false,
        "access": false,
        "encryptionKey": false
      }
    }
  ]
}
```

#### C. `GET /secom/{serviceInstanceId}/v1/object/summary` (`200 OK` con resultados y `200 OK` lista vacía)
`GetSummaryResponseObjectDto` (`extends GetSummaryResponseObject`, `@JsonInclude(NON_NULL)`) contiene `summaryObject` (`List<SummaryObject>`, usando `SummaryObjectDto extends SummaryObject` con `@JsonInclude(NON_NULL)`), `pagination` (`PaginationObject`) y `responseText` opcional (omitido cuando no hay incidencias de lectura en disco):

```json
{
  "summaryObject": [
    {
      "dataReference": "98514269-7b05-4623-ad29-b2875ec049a3",
      "dataProtection": false,
      "dataCompression": false,
      "containerType": 1,
      "dataProductType": "S124",
      "info_identifier": "124VE00C000526E",
      "info_name": "COASTAL WARNING VE 5/26",
      "info_status": "present",
      "info_description": " Wreck Buoy Unlit - La Guaira",
      "info_lastModifiedDate": "20261214T101530Z",
      "info_productVersion": "2.0.0",
      "info_size": 4182
    }
  ],
  "pagination": {
    "totalItems": 1,
    "maxItemsPerPage": 40
  }
}
```

**Mapeo campo por campo de `SummaryObjectDto` en `SecomService`:**
- `dataReference`: `warning.getId()` (`UUID`, idéntico al aceptado por `/v1/object?dataReference=...`).
- `dataProtection`: `Boolean.FALSE` (paridad con `SECOM_ExchangeMetadataObject` en `/v1/object`).
- `dataCompression`: `resolveSecomCompressionFlag()` (`false` por defecto).
- `containerType`: `ContainerTypeEnum.S100_ExchangeSet` (serializado como entero `1` por `@JsonValue`).
- `dataProductType`: `SECOM_DataProductType.S124` (`"S124"`).
- `info_identifier`: `S124ExchangeSetLocator.buildDatasetIdentifier(warning, ihoProducerFolderName, langIdentifier(lang))` (ej. `"124VE00C000526E"` en `_en`, `"124VE00C000526S"` en `_es`).
- `info_name`: nombre localizado de la advertencia vía `S124v2Util.formatWarningFullNumberByLanguage(lang, warning)` (ej. `"ADVERTENCIA COSTERA VE 5/26"` en `_es`, `"COASTAL WARNING VE 5/26"` en `_en`).
- `info_description`: título localizado del aviso en `lang` (con *fallback* a `"es"`) si existe y no está en blanco en `warning.getTitles()`; en caso contrario `null` (omitido en JSON).
- `info_productVersion`: `SecomService.PRODUCT_VERSION` (`"2.0.0"`).
- `info_lastModifiedDate`: `LocalDateTime.ofInstant(effectiveInstant.truncatedTo(ChronoUnit.SECONDS), ZoneOffset.UTC)` donde `effectiveInstant = COALESCE(warning.lastUpdate, warning.publicationTime, warning.creationDate)`. Bajo `-Duser.timezone=UTC`, `DateTimeSerializer` de `secom-core-jakarta` emite `"yyyyMMdd'T'HHmmss'Z'"`.
- `info_size` e `info_status`:
  - Ruta del paquete: `Path zipPath = Path.of(getExchangeSetFullpath(warning, lang) + ZIP_EXT)` y `Path signHexPath = Path.of(getExchangeSetFullpath(warning, lang) + SIGN_HEX_EXT)`.
  - Si `Files.isRegularFile(zipPath)` y `Files.isRegularFile(signHexPath)`: `info_status = InfoStatusEnum.PRESENT.getValue()` (`"present"`) e `info_size = Files.size(zipPath)` (tamaño real en bytes del `.ZIP` crudo).
  - Si falta el `.ZIP` o su `.SIGN.hex` en disco: `info_status = InfoStatusEnum.ERROR.getValue()` (`"error"`), `info_size = null` (omitido) y se registra `"ERROR for <fullNumber> with id <uuid>"` en `GetSummaryResponseObjectDto.responseText` (sin lanzar `500`).

**Respuesta sin coincidencias (`200 OK` lista vacía):**
Cuando los filtros `geometry` y/o `validFrom`/`validTo` no coinciden con ningún aviso `PUBLISHED` en vigencia (o cuando `page=0` / `page` supera la última página):
- En `/v1/object/summary`:
  ```json
  {
    "summaryObject": [],
    "pagination": {
      "totalItems": 0,
      "maxItemsPerPage": 40
    }
  }
  ```
- En `/v1/object`:
  ```json
  {
    "dataResponseObject": [],
    "pagination": {
      "totalItems": 0,
      "maxItemsPerPage": 40
    }
  }
  ```

#### D. Esquema JSON de Errores SECOM (`400 Bad Request`, `403 Forbidden`, `404 Not Found`)
> **Nota normativa sobre `SECOM_ResponseCodeEnum`:** La inspección de `org.grad.secom:secom-core-jakarta:0.0.50` confirma que `SECOM_ResponseCodeEnum` (`0..3`) solo forma parte de `UploadResponseObject` y `AcknowledgementResponseObject` (operaciones `POST`). En `GET /v1/object` y `GET /v1/object/summary` (`GetSecomInterface` / `GetSummarySecomInterface`), el contrato de error estándar de IEC 63173-2 utiliza el código de estado HTTP (`400`, `403`, `404`) con `Content-Type: application/json` y el campo **`responseText`** dentro de `GetResponseObject` / `GetSummaryResponseObject` (y `{}` en `/v1/ping` y `/v1/capability`).

- En `SecomController`, se mantiene la traducción de `BadRequestException | NotFoundException | ForbiddenException` a `ResponseStatusException` (`convenciones.md` §2.1) y se añade un `@ExceptionHandler` local al controlador para `ResponseStatusException`, `BindException`, `MethodArgumentNotValidException` y `MethodArgumentTypeMismatchException` que devuelve `ResponseEntity` con `Content-Type: application/json`:
  - Para `/v1/object` y `/v1/object/summary`:
    ```json
    {
      "responseText": "Wrong parameter value: geometry contains malformed or invalid WKT (EPSG:4326)."
    }
    ```
  - Para `/v1/ping` y `/v1/capability`: cuerpo `{}` con el código HTTP correspondiente (`404` / `400`).
- **Opacidad garantizada (`spec-002`):** `responseText` solo expone mensajes funcionales controlados de validación SECOM; jamás incluye trazas Java, fragmentos SQL, rutas internas del sistema de archivos ni detalles de `Exception.getCause()` ante errores inesperados (`500` devuelve únicamente `{"responseText": "Internal Server Error"}`).

### 3.3 Parámetros de Consulta Soportados, Validación y Precedencia

Jerarquía de DTOs de criterios en `fr.shom.ping.model.predicate`:
- **`SecomSummarySearchCriteria` (nuevo — 9 parámetros de IEC 63173-2 §7.3.3 para `/v1/object/summary`):**
  `containerType`, `dataProductType`, `productVersion`, `geometry`, `unlocode`, `validFrom`, `validTo`, `page`, `pageSize`.
- **`SecomGetResponseObjectSearchCriteria extends SecomSummarySearchCriteria` (actualizado — 10 parámetros de IEC 63173-2 §7.3.4 para `/v1/object`):**
  añade `UUID dataReference`.

| Parámetro | Endpoints | Formato / Valores Permitidos | Regla cuando se omite / vacío | Regla ante valor inválido (`400 Bad Request`) |
| :--- | :--- | :--- | :--- | :--- |
| `dataReference` | Solo `/v1/object` | `UUID` RFC 4122 | Recupera todos los avisos `PUBLISHED` que cumplan los demás filtros | UUID malformado (`400`); enviado en `/v1/object/summary` (`400 Invalid parameter: dataReference`); UUID de otra serie (`400`); UUID inexistente o no `PUBLISHED` (`404`) |
| `containerType` | Ambos | `1` (`ContainerTypeEnum.S100_ExchangeSet`) | Por defecto `1` | Cualquier entero `!= 1` o texto no numérico |
| `dataProductType` | Ambos | `S124` (`SECOM_DataProductType.S124`) | Por defecto `S124` | Cualquier otro valor (ej. `S101`, `S-124`, `INVALID`) |
| `productVersion` | Ambos | `"2.0.0"` (`SecomService.PRODUCT_VERSION`) | Por defecto `"2.0.0"` | Cualquier versión distinta de `"2.0.0"` o con HTML (`@NoHtml`) |
| `geometry` | Ambos | WKT ISO 19125 o EWKT `SRID=4326;<WKT>` en **WGS 84 (`EPSG:4326`, orden `lon lat`)** | Sin filtro espacial (`null` o `""`) | Solo espacios, `EMPTY`, `SRID != 4326`, longitud `> 8192`, vértices `> 500`, `3D/4D`, `GeometryCollection`, fuera de `[-180..180, -90..90]`, anillo abierto o auto-intersectante |
| `validFrom` | Ambos | ISO-8601 UTC: básico `yyyyMMdd'T'HHmmss[Z\|±HHmm]` o extendido `yyyy-MM-dd'T'HH:mm:ss[.SSS][Z\|±HH:mm]` | Sin cota inferior temporal (`null` o `""`) | Fecha/hora malformada, fecha calendario inexistente (`2026-02-30`) o `validFrom > validTo` |
| `validTo` | Ambos | Igual que `validFrom` (evaluado en `ZoneOffset.UTC`) | Sin cota superior temporal (`null` o `""`) | Fecha/hora malformada o `validFrom > validTo` |
| `unlocode` | Ambos | Opcional (`[A-Z]{5}` en IEC 63173-2) | Sin filtro (`null` o `""`) | Formato distinto de `[A-Z]{5}` o cualquier código no vacío (**D-3**: no soportado en S-124 PISAC) |
| `page` | Ambos | Entero `>= 0` (`1`-based por defecto `1`; `0` devuelve página vacía) | `1` (primera página -> offset `0`) | `page < 0`, no numérico, o `page != 1` cuando `dataReference != null` |
| `pageSize` | Ambos | Entero en rango cerrado `[1, 40]` (`ping.secom-page-size-max`) | `40` (`1` si `dataReference != null`) | `pageSize < 1`, `pageSize > 40` o no numérico |
| *(Cualquier otro)* | Ambos | No permitido (+ rechazo de parámetros duplicados `?p=a&p=b`) | — | `400 Bad Request` (`Invalid parameter: <name>` / `Duplicate parameter: <name>`) |

**Precedencia y composición lógica de filtros:**
1. Validación de frontera HTTP en `SecomController`: lista blanca de nombres de parámetro por endpoint, ausencia de parámetros repetidos (anti-HPP), tipos/rangos escalares (`containerType`, `dataProductType`, `productVersion`, `unlocode`, `page`, `pageSize`), parseo/validación topológica de `geometry` (`SecomGeometryValidator`) y parseo/orden de `validFrom`–`validTo` (`SecomTemporalFilterParser`). Si cualquiera falla, corta inmediatamente con `400 Bad Request` sin consultar PostgreSQL.
2. Validación de instancia `serviceInstanceId`: `checkInstanceServiceExists` (`404` si no existe) y `getSerieFromServiceInstanceId` (`403` si la `Serie` carece de `s124Identifier`).
3. Si `dataReference != null` (en `/v1/object`): se verifica primero `getWarning(serviceInstanceId, dataReference)` (`404` si no existe o `status != PUBLISHED`, `400` si pertenece a otra `Serie`). Si además se enviaron `geometry`, `validFrom` o `validTo`, se intersectan con **`AND`** sobre ese `dataReference`: si el aviso existe y está publicado pero cae fuera del polígono o ventana temporal solicitada, devuelve **`200 OK` con `dataResponseObject: []` y `totalItems: 0`**.
4. Si `dataReference == null`: todos los filtros activos (`serie_id`, `status = 'PUBLISHED'`, `geometry`, `validFrom`, `validTo`) se combinan mediante **`AND`** en una única consulta PostGIS paginada con orden determinista `ORDER BY w.publication_time DESC, w.id ASC`.

### 3.4 Preservación Intacta de PKI `shn` / `ping_secom` y Firmas ECDSA P-384 (`spec-001` / `spec-002`)
- **Cero modificaciones** a `generatePublishedExchangeSetFile`, `signFileDirectly`, `S100Util`, `DigitalSignatureUtils`, alias `shn` / `s100_root` / `ping_secom` / `secom_root` ni algoritmos `SHA384withECDSA` / `DigitalSignatureAlgorithmEnum.SHA2_384_WITH_ECDSA`.
- `/v1/object` continúa leyendo exactamente los mismos artefactos `.ZIP.base64` y `.SIGN.hex` firmados al aprobar el aviso, y `/v1/object/summary` inspecciona en modo **solo lectura** (`Files.isRegularFile` / `Files.size`) el `.ZIP` y `.SIGN.hex` ya firmados.

---

## 4. Arquitectura PostGIS, Consulta Espacial/Temporal y Migración Liquibase

### 4.1 Modelo Espacial y Estrategia de Transformación Indexada (`3857` → `4326`)

- **Estado actual en BD:** `warning` (`1`) → `warning_feature_part` (`1..N`, FK `warning_id`) → `warning_feature_part_geometry` (`0..N`, FK `feature_part_id`, `geom Geometry(Geometry, 3857)`) y `warning_feature_part_affected_area` (`0..N`, FK `feature_part_id`, `geom Geometry(Geometry, 3857)`).
- **Por qué índice funcional GiST en `4326` sin alterar columnas:**
  1. En PostGIS 3.1 (`postgis/postgis:13-3.1`), `ST_Transform(geometry, integer)` es `IMMUTABLE PARALLEL SAFE`, por lo que PostgreSQL indexa directamente la expresión proyectada `ST_Transform(geom, 4326)` en un índice `GIST`.
  2. La proyección inversa `3857 -> 4326` está definida matemáticamente para cualquier coordenada finita almacenada en `3857`, mientras que la proyección directa `4326 -> 3857` falla en los polos (`±90°`) si un cliente SECOM consulta un BBOX mundial `(-180 -90, 180 90)`.
  3. Mantener el lado izquierdo de `ST_Intersects` **exactamente** como `ST_Transform(wfpg.geom, 4326)` / `ST_Transform(wfpaa.geom, 4326)` (sin envolver `geom` en `ST_ShiftLongitude` ni `CASE`) garantiza coincidencia exacta con la expresión del índice funcional GiST (`Bitmap Index Scan` / `Index Scan`).

### 4.2 Manejo de Cruce del Antimeridiano (`±180°`) Exclusivamente sobre la Geometría de Consulta

En coordenadas geográficas planas `EPSG:4326` (`lon ∈ [-180, 180]`), un polígono o derrota que cruza el antimeridiano del Pacífico (p. ej. de `175°E` a `175°W`, codificado como vértices consecutivos `175 10` → `-175 10` con `180° < |Δlon| < 360°`) se interpretaría en geometría plana ingenua como una banda de `350°` hacia el este que cruzaría el Atlántico y Venezuela (`-67°W`), generando falsos positivos.
- **Partición en JTS sobre la geometría de consulta (`SecomGeometryValidator`):** al recorrer las secuencias de coordenadas (`CoordinateSequence`) de `LineString` / anillos de `Polygon`, si algún segmento consecutivo presenta `Math.abs(lon2 - lon1) > 180.0` **y** no se trata de un borde de cobertura global exacta `[-180, +180]` (`!(Math.abs(lon1) == 180.0 && Math.abs(lon2) == 180.0)`), `SecomGeometryValidator`:
  1. Desplaza longitudes negativas `+360°` (`[0, 360]`), verifica validez topológica JTS (`IsValidOp`) sobre la geometría continua desplazada y rechaza con `400 Bad Request` si es auto-intersectante.
  2. Recorta la geometría desplazada contra los dos semiplanos `[0, 180] × [-90, 90]` y `[180, 360] × [-90, 90]`, desplaza la mitad `> 180°` de vuelta `-360°` a `[-180, 0]` y une ambas piezas en un `MULTIPOLYGON` / `MULTILINESTRING` canónico en `[-180, 180]` (`SRID 4326`).
- **Ventaja en PostGIS:** la columna `geom` de BD **jamás** se envuelve en `ST_ShiftLongitude`, y `:wkt4326` entra directamente como `ST_GeomFromText(:wkt4326, 4326)` en `ST_Intersects(ST_Transform(wfpg.geom, 4326), ST_GeomFromText(:wkt4326, 4326))`, habilitando el uso directo del índice funcional GiST.

### 4.3 Repositorio Espacial/Temporal Paginado en Dos Pasos (`SecomWarningSpatialRepository`)

Para evitar duplicación de filas en `LIMIT/OFFSET` o conteos inflados en `totalItems` y evitar paginación en memoria (`HHH90003004`) sobre las colecciones `EAGER` de `Warning`, se crea `fr.shom.ping.repository.SecomWarningSpatialRepository` usando `NamedParameterJdbcTemplate` (con todos los parámetros enlazados vía `MapSqlParameterSource`) + hidratación ordenada con `WarningRepository.findAllById`:

1. **Paso 1 — Conteo total filtrado y página de `UUID`s (`NamedParameterJdbcTemplate`):**
   - Cláusula `WHERE` base (común a `COUNT(*)` y `SELECT w.id`; cuando `:wkt4326` es `null` no se añade el bloque `EXISTS`, incluyendo avisos publicados generales sin geometría puntual):
     ```sql
     WHERE w.status = 'PUBLISHED'
       AND w.serie_id = :serieId
       -- Solo si :dataReference IS NOT NULL (en /v1/object):
       AND w.id = :dataReference
       -- Solo si :validTo IS NOT NULL (Timestamp UTC):
       AND COALESCE(w.publication_time, w.creation_date) <= :validTo
       -- Solo si :validFrom IS NOT NULL (Timestamp UTC):
       AND (w.cancellation_date IS NULL OR w.cancellation_date >= :validFrom)
       -- Solo si :wkt4326 IS NOT NULL:
       AND (
           EXISTS (
               SELECT 1
               FROM warning_feature_part fp
               INNER JOIN warning_feature_part_geometry wfpg ON wfpg.feature_part_id = fp.id
               WHERE fp.warning_id = w.id
                 AND ST_Intersects(ST_Transform(wfpg.geom, 4326), ST_GeomFromText(:wkt4326, 4326))
           )
           OR EXISTS (
               SELECT 1
               FROM warning_feature_part fp2
               INNER JOIN warning_feature_part_affected_area wfpaa ON wfpaa.feature_part_id = fp2.id
               WHERE fp2.warning_id = w.id
                 AND ST_Intersects(ST_Transform(wfpaa.geom, 4326), ST_GeomFromText(:wkt4326, 4326))
           )
       )
     ```
   - `ST_GeomFromText(text, integer)` es `IMMUTABLE` en PostGIS, por lo que PostgreSQL evalúa `ST_GeomFromText(:wkt4326, 4326)` como constante y utiliza directamente los índices funcionales GiST `idx_wfpg_geom_4326_gist` e `idx_wfpaa_geom_4326_gist`.
   - Si `totalItems == 0` o `secomPageRequest == 0` o `offset >= totalItems`, retorna de inmediato `totalItems` con lista vacía sin ejecutar el `SELECT w.id` ni tocar Hibernate.
   - Si hay elementos en la página solicitada (`offset = (secomPageRequest - 1) * pageSize`, `limit = pageSize`), obtiene `List<UUID> pageIds` con orden determinista `ORDER BY w.publication_time DESC, w.id ASC LIMIT :limit OFFSET :offset`.
2. **Paso 2 — Hidratación de entidades `Warning`:**
   - Carga `warningRepository.findAllById(pageIds)` y reordena en memoria con un `Map<UUID, Warning>` respetando estrictamente el orden de `pageIds`.
   - *(Optimización de camino rápido)*: cuando **no** hay filtros espaciales ni temporales activos (`geometry == null && validFrom == null && validTo == null`), `SecomService` también puede delegar en `SecomWarningSpatialRepository` (o en `warningService.getPublishedWarnings` cuando `SecomWarningSpatialRepository` esté mockeado/ausente en tests unitarios puros), manteniendo 100 % de compatibilidad con tests existentes.

### 4.4 Estrategia de Migración Incremental en Liquibase

- **Inmutabilidad estricta (`arquitectura.md` §4.4):** no se edita ningún *changeset* existente ni se toca `db.data-shomar-rebrand.xml`.
- **Nuevo archivo incremental:** `ping-api/src/main/resources/db/schemes/db.schemes-shomar-secom-spatial-indexes.xml` (codificación `UTF-8`, finales de línea `LF`, indentación `4` espacios), incluido **únicamente al final** de [db.schemes.xml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/resources/db/schemes/db.schemes.xml#L89):
  ```xml
  <?xml version="1.0" encoding="UTF-8" standalone="no"?>
  <databaseChangeLog xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                     logicalFilePath="db.schemes-shomar-secom-spatial-indexes.xml"
                     xmlns="http://www.liquibase.org/xml/ns/dbchangelog"
                     xsi:schemaLocation="http://www.liquibase.org/xml/ns/dbchangelog http://www.liquibase.org/xml/ns/dbchangelog/dbchangelog-3.5.xsd">

      <changeSet id="DB.Schemes.SHOMAR.Secom.SpatialAndTemporalIndexes" author="SHN Venezuela" dbms="postgresql">
          <preConditions onFail="HALT">
              <sqlCheck expectedResult="1">
                  SELECT COUNT(*) FROM pg_extension WHERE extname = 'postgis';
              </sqlCheck>
          </preConditions>
          <sql stripComments="true">
              CREATE INDEX IF NOT EXISTS idx_wfpg_geom_4326_gist
                  ON warning_feature_part_geometry
                  USING GIST (ST_Transform(geom, 4326));

              CREATE INDEX IF NOT EXISTS idx_wfpaa_geom_4326_gist
                  ON warning_feature_part_affected_area
                  USING GIST (ST_Transform(geom, 4326));

              CREATE INDEX IF NOT EXISTS idx_wfpg_feature_part_id
                  ON warning_feature_part_geometry (feature_part_id);

              CREATE INDEX IF NOT EXISTS idx_wfpaa_feature_part_id
                  ON warning_feature_part_affected_area (feature_part_id);

              CREATE INDEX IF NOT EXISTS idx_wfp_warning_id
                  ON warning_feature_part (warning_id);

              CREATE INDEX IF NOT EXISTS idx_warning_published_serie_pubtime
                  ON warning (serie_id, publication_time DESC, id ASC)
                  WHERE status = 'PUBLISHED';

              ANALYZE warning;
              ANALYZE warning_feature_part;
              ANALYZE warning_feature_part_geometry;
              ANALYZE warning_feature_part_affected_area;
          </sql>
          <rollback>
              <sql stripComments="true">
                  DROP INDEX IF EXISTS idx_warning_published_serie_pubtime;
                  DROP INDEX IF EXISTS idx_wfp_warning_id;
                  DROP INDEX IF EXISTS idx_wfpaa_feature_part_id;
                  DROP INDEX IF EXISTS idx_wfpg_feature_part_id;
                  DROP INDEX IF EXISTS idx_wfpaa_geom_4326_gist;
                  DROP INDEX IF EXISTS idx_wfpg_geom_4326_gist;
              </sql>
          </rollback>
      </changeSet>
  </databaseChangeLog>
  ```
- **Por qué `<preConditions>` sobre `pg_extension` en lugar de `CREATE EXTENSION`:** en `ping_api_db` (`postgis/postgis:13-3.1` en dev y prod), `postgis` ya viene instalada de fábrica; usar `<sqlCheck>` verifica su presencia sin exigir privilegios `SUPERUSER` al usuario de aplicación `ping-api` en entornos endurecidos, abortando con mensaje explícito si un entorno nuevo olvidara habilitar `postgis`.

---

## 5. Seguridad, Endurecimiento Anti-DoS y Perímetro (Alineado con `spec-002`)

### 5.1 Validación Defensiva de Entrada WKT (`SecomGeometryValidator`)

Clase utilitaria *stateless* y *thread-safe* `fr.shom.ping.utils.SecomGeometryValidator` (con límites configurables en `PingProperties` / `application.yml` y documentados en `ping-api/.env.example`: `ping.secom-max-wkt-length: ${SECOM_MAX_WKT_LENGTH:8192}` y `ping.secom-max-wkt-vertices: ${SECOM_MAX_WKT_VERTICES:500}`):

1. **Tope duro de tamaño de cadena (`<= 8192` caracteres) antes de tokenizar:**
   - Previene consumo abusivo de memoria/CPU en `StreamTokenizer` de JTS y mantiene la URL `GET` dentro del buffer estándar de línea de petición de Nginx (`large_client_header_buffers 4 8k`).
2. **Validación de prefijo opcional EWKT y lista blanca léxica ASCII:**
   - Si comienza con `SRID=<n>;` (insensible a mayúsculas), exige `<n> == 4326` (rechaza con `400` `SRID=3857;...` o cualquier otro SRID).
   - Sobre el cuerpo WKT limpio, exige coincidencia con `^[A-Za-z0-9.,()+\\-\\s]+$`: bloquea en `O(n)` comillas (`'`, `"`), punto y coma (`;`), barras/comentarios SQL (`/*`, `--` con palabras clave fuera de WKT), etiquetas HTML/XSS y caracteres de control/nulos.
3. **Instanciación por petición (*Thread-Safety* — `arquitectura.md` §4.6):**
   - `GEOMETRY_FACTORY_4326` (`new GeometryFactory(new PrecisionModel(FLOATING), 4326)`) es inmutable, pero **`new WKTReader(GEOMETRY_FACTORY_4326)` y `new WKTWriter(2)` se instancian localmente en cada llamada**, jamás en campos `static` ni de instancia de un `@Service`.
4. **Restricción estricta de dimensión (solo 2D), tipos permitidos y no vacuidad:**
   - Rechaza geometrías `EMPTY` (`geometry.isEmpty()`).
   - Rechaza coordenadas con ordenadas `Z` o `M` (`!Double.isNaN(coord.getZ())` -> `400 Bad Request`).
   - Lista blanca cerrada de tipos JTS permitidos: `Point`, `LineString`, `Polygon`, `MultiPoint`, `MultiLineString`, `MultiPolygon`. Rechaza `GeometryCollection` heterogéneas o anidadas (`400 Bad Request`).
5. **Tope duro de complejidad geométrica (`<= 500` vértices) antes de `IsValidOp`:**
   - Verifica `geometry.getNumPoints() <= maxWktVertices` inmediatamente tras el parseo y **antes** de ejecutar la validación topológica `O(V log V)` de JTS o enviar a PostGIS.
6. **Validación de dominio geográfico WGS 84 (`EPSG:4326`, orden `lon lat`) y validez topológica:**
   - Cada vértice `(x, y)` debe ser finito (`Double.isFinite`) y cumplir `-180.0 <= x <= 180.0` y `-90.0 <= y <= 90.0` (detecta de inmediato coordenadas proyectadas en metros `EPSG:3857` enviadas por error).
   - Verifica `IsValidOp.isValid()` (sobre la geometría directa, o con longitudes negativas `+360°` cuando `crossesAntimeridian == true`), rechazando polígonos auto-intersectantes (*bowtie*), anillos degenerados o huecos fuera de la envolvente exterior con `400 Bad Request`.
7. **Re-serialización canónica y parámetros SQL enlazados (Cero Inyección SQL):**
   - La cadena que viaja a PostgreSQL **nunca** es el parámetro HTTP original del usuario, sino la salida canónica regenerada por `new WKTWriter(2).write(geometry)`, enlazada como parámetro JDBC con nombre `:wkt4326` en `NamedParameterJdbcTemplate`, bajo el `statement_timeout = 30000 ms` configurado en HikariCP por `spec-002` (`V11-14`).

### 5.2 Perímetro de Seguridad (`PingApiKeycloakSecurityConfig` y Nginx)

- **Exposición M2M 100 % pública confirmada (`arquitectura.md` §3.1 y §4.3):**
  - En `PingApiKeycloakSecurityConfig`, `/secom/**` no requiere sesión ni token JWT (`.anyRequest().permitAll()`, política `STATELESS`, CSRF deshabilitado), mientras `/internal/**` permanece en `denyAll()`, `/admin-api/**` restringido a roles profesionales y `/secured-api/**` autenticado.
  - En Nginx (`ping-api/db/servidor/nginx-servicios-datos.conf`), `location /secom/` ya redirige todo el subárbol `/secom/{serviceInstanceId}/v1/{ping,capability,object,object/summary}` a `http://127.0.0.1:8080/secom/` sin CAPTCHAs, sin redirecciones OIDC y respetando el bind exclusivo a `127.0.0.1` (`spec-002` `A.2`/`A.3`).
- **Documentación OpenAPI pública bilingüe (`SwaggerConfig`):**
  - Tanto `/v3/api-docs/datos` (ES) como `/v3/api-docs/datos-en` (EN) documentarán `/secom/{serviceInstanceId}/v1/object/summary` y los nuevos parámetros `geometry`, `validFrom`, `validTo` y `unlocode`, incluyendo como `example` explícito en Venezuela:
    `POLYGON((-67.2 10.5, -66.7 10.5, -66.7 10.8, -67.2 10.8, -67.2 10.5))`
    y nota explícita del orden de ejes **`(longitud latitud)`** en `EPSG:4326` (diferenciándolo del orden `lat lon` del GML S-124) y usando siempre la terminología oficial del SHN **`"en vigencia"`** (nunca `"en vigor"`).

---

## 6. Plan de Pruebas y Anexo para el Runbook de Despliegue `v1.1.0`

### 6.1 Pruebas Automatizadas en `ping-api` (`mvn test` 100 % offline + Integración PostGIS)

> **Compatibilidad con `mvn test` en el repositorio:** Tal como documentan `convenciones.md` §4.1 e `intent-004` §5.4, el perfil `test` con H2 no dispone de `db.changelog-tests.xml` ni de funciones espaciales PostGIS (`ST_Transform`, `ST_WrapX`, índices funcionales GiST), y Testcontainers está diferido a `v1.2.0`. Por ello, la suite por defecto `mvn test` ejecuta **100 % offline** las capas 1, 2 y 3, mientras que la capa 4 ejecuta la consulta SQL real contra la instancia local `ping_api_db` (`postgis/postgis:13-3.1` en `127.0.0.1:5432`) de forma transaccional con *rollback* automático cuando se activa `-Dpisac.it.postgis=true`.

| Capa | Clase de Prueba | Casos Verificados |
| :--- | :--- | :--- |
| **1. Unitaria de validadores** | `fr.shom.ping.utils.SecomFilterValidationTest` *(nueva)* | • `SecomGeometryValidator`: acepta `POINT`, `LINESTRING`, `POLYGON`, `MULTIPOLYGON` y `SRID=4326;POLYGON(...)` en aguas venezolanas y BBOX mundial `(-180 -90..180 90)`; detecta cruce del antimeridiano (`175 10 -> -175 10`); rechaza con `BadRequestException` (`400`) `SRID=3857;...`, WKT corrupto (`POLYGON((INVALID))`), `POLYGON EMPTY`, solo espacios, `POINT Z(-67 10 5)`, `GeometryCollection`, polígono auto-intersectante (*bowtie*), anillo sin cerrar, coordenadas fuera de `[-180..180, -90..90]` (metros `3857`), cadena `> 8192` chars, polígono `> 500` vértices, payloads de inyección SQL y prueba concurrente multi-hilo.<br>• `SecomTemporalFilterParser`: acepta ISO-8601 básico `20261214T101530Z`, `20261214T101530` (UTC), `20261214T061530-0400` y extendido `2026-12-14T10:15:30Z`, `2026-12-14T06:15:30-04:00`; rechaza fechas inválidas (`2026-02-30T00:00:00Z`, texto basura) y rangos invertidos (`validFrom > validTo`). |
| **2. Unitaria de servicio y PKI** | `fr.shom.ping.service.SecomAndS100ComplianceTest` *(ampliada)* | • Conserva intactas las pruebas de firmas ECDSA P-384 (`shn` / `ping_secom`) y validación `SECOMLib`.<br>• Verifica `ping()` (`PingResponseObjectDto` no nulo, `404` si instancia no existe).<br>• Verifica `getCapability()` con `getSummary == true` y `get == true`.<br>• Verifica `getSummary()` con paquete `.ZIP` real generado en `@TempDir`: `dataReference`, `containerType=1`, `dataProductType=S124`, `info_identifier="124VE00C000526E"`, `info_name="COASTAL WARNING VE 5/26"` (y variante `_es`), `info_status="present"`, `info_productVersion="2.0.0"`, `info_size == Files.size(zip)`, `info_lastModifiedDate` en UTC, `totalItems` filtrado desde `SecomWarningSpatialRepository` y degradación limpia `info_status="error"` + `responseText` si falta el `.ZIP`.<br>• Verifica precedencia `dataReference` + filtro espacial/temporal en `/v1/object` (devuelve `200` lista vacía y `totalItems=0` cuando el UUID publicado no intersecta el filtro). |
| **3. Slice HTTP / Seguridad / Contratos** | `fr.shom.ping.controller.SecomControllerWebMvcTest` *(nueva, sobre `AbstractPingWebMvcTest`)* + `SwaggerI18nTest` + `PerimeterConfigurationContractTest` | • Acceso anónimo público M2M (`200 OK`, `application/json`) a `/v1/ping`, `/v1/capability`, `/v1/object/summary` y `/v1/object`; ausencia de propiedades `"null"` en JSON; deserialización directa con `ObjectMapper` hacia `PingResponseObject`, `CapabilityResponseObject`, `GetSummaryResponseObject` y `GetResponseObject` de `secom-core-jakarta`.<br>• Respuestas `400 Bad Request` (`application/json` con `{"responseText": "..."}`, sin trazas internas) ante parámetro desconocido, parámetro duplicado, `containerType=0`, `dataProductType=S101`, `productVersion=1.0.0`, `unlocode=VELAG`, `unlocode=123`, WKT inválido, `validFrom > validTo`, `page=-1`, `pageSize=0`, `pageSize=41` y `dataReference` con `page=2`.<br>• Respuesta `200 OK` lista vacía (`totalItems=0`) sin coincidencias, `404` para instancia desconocida y `403` para serie sin `s124Identifier`.<br>• `SwaggerI18nTest`: localización ES/EN de `/v1/object/summary` y parámetros `geometry` (con ejemplo `POLYGON((-67.2 10.5, ...))`), `validFrom`, `validTo`, `unlocode`, verificando ausencia de `"en vigor"`.<br>• `PerimeterConfigurationContractTest`: presencia de `db.schemes-shomar-secom-spatial-indexes.xml` al final de `db.schemes.xml`, variables `SECOM_MAX_WKT_*` en `.env.example` e inmutabilidad de changesets previos. |
| **4. Integración real PostGIS (opt-in local)** | `fr.shom.ping.repository.SecomPostgisSpatialIntegrationTest` *(nueva, `@EnabledIfSystemProperty(named = "pisac.it.postgis", matches = "true")`)* | Conecta a `ping_api_db` (`127.0.0.1:5432`) en transacción con *rollback* final, inserta Aviso A en **La Guaira** (`wfpg.geom` en `3857`, vigencia `[2026-12-10, 2026-12-20]`) y Aviso B en **Golfo de Venezuela** (`wfpaa.geom` en `3857`, vigencia `[2026-12-12, NULL]`) y comprueba:<br>1. Polígono WKT `4326` sobre La Guaira → solo Aviso A (`totalItems = 1`).<br>2. Polígono WKT `4326` en alta mar (`-68.5 13.5 .. -68.0 14.0`) → lista vacía (`totalItems = 0`).<br>3. Derrota `LINESTRING(-71.50 11.55, -70.80 11.55)` cruzando `affected_area` en Golfo de Venezuela → solo Aviso B (`totalItems = 1`).<br>4. BBOX mundial `(-180 -90..180 90)` → ambos avisos (`totalItems = 2`, sin error polar `3857`).<br>5. Polígono Pacífico cruzando antimeridiano `(175 10..-175 20)` → lista vacía (`totalItems = 0`).<br>6. Filtros `validFrom`/`validTo` dentro y fuera de `[2026-12-10, 2026-12-20]` combinados con `geometry`.<br>7. Existencia en `pg_indexes` de `idx_wfpg_geom_4326_gist` e `idx_wfpaa_geom_4326_gist`. |

### 6.2 Pasos Exactos a Incorporar en `docs/sdlc/runbook-despliegue-v1.1.0.md`

Al implementar `spec-004`, se actualizarán las secciones §1.2, §2.1, §4.1, §5.1, §5.2 y §6 de [runbook-despliegue-v1.1.0.md](file:///C:/Users/meben/Documents/SHN/shnve_s124/docs/sdlc/runbook-despliegue-v1.1.0.md) con los pasos exactos siguientes:

1. **Pre-verificación de extensión PostGIS en producción (§1.2):**
   ```bash
   docker exec -i ping_api_db psql -U ping-api -d ping-api -c \
     "SELECT extname, extversion, PostGIS_Full_Version() FROM pg_extension WHERE extname = 'postgis';"
   ```
   *(Confirma `postgis` `3.1.x` activa en `ping_api_db` antes del reinicio).*

2. **Variables opcionales en `ping-api/.env` (§2.1 — valores por defecto seguros si se omiten):**
   ```dotenv
   # Limites defensivos de consulta espacial WKT en SECOM v1 (spec-004)
   SECOM_MAX_WKT_LENGTH=8192
   SECOM_MAX_WKT_VERTICES=500
   ```

3. **Migración Liquibase aditiva e indexación espacial automática (§4.1 y §5.2 Rollback):**
   - Al iniciar el nuevo `.jar` de `ping-api`, Liquibase ejecuta automáticamente `DB.Schemes.SHOMAR.Secom.SpatialAndTemporalIndexes` (`db.schemes-shomar-secom-spatial-indexes.xml`), indexando en caliente todas las filas existentes de `warning`, `warning_feature_part`, `warning_feature_part_geometry` y `warning_feature_part_affected_area` y ejecutando `ANALYZE` (en volúmenes típicos de miles de advertencias tarda `< 1 s`).
   - Verificación post-arranque en BD:
     ```bash
     docker exec -i ping_api_db psql -U ping-api -d ping-api -c \
       "SELECT id, filename, exectype FROM databasechangelog WHERE id = 'DB.Schemes.SHOMAR.Secom.SpatialAndTemporalIndexes';"
     docker exec -i ping_api_db psql -U ping-api -d ping-api -c \
       "SELECT indexname, tablename FROM pg_indexes WHERE indexname LIKE 'idx_wfp%' OR indexname = 'idx_warning_published_serie_pubtime' ORDER BY indexname;"
     ```
   - **Impacto en Rollback a `v1.0.4` (§5.2):** la migración crea **únicamente índices** (cero cambios de tablas/columnas), por lo que un rollback inmediato del `.jar` a `v1.0.4` arranca y pasa `hibernate.ddl-auto=validate` en `< 5 minutos` sin requerir restauración de BD (opcionalmente pueden borrarse los índices con el bloque `DROP INDEX IF EXISTS ...` documentado en el `<rollback>` del changeset).

4. **Smoke Test `curl` M2M de Descubrimiento y Filtrado SECOM v1 (§5.1):**
   ```bash
   INST="advertencia_costera_ve_es"   # ajustar a una instancia S-124 activa en prod

   # 1) /v1/ping devuelve 200 application/json con objeto JSON valido (no vacio) y 404 en instancia inexistente
   curl -fsSi "https://pisac.shn.gob.ve/secom/${INST}/v1/ping"
   curl -sk -o /dev/null -w "%{http_code}\n" "https://pisac.shn.gob.ve/secom/instancia_inexistente_es/v1/ping"   # -> 404

   # 2) /v1/capability anuncia "getSummary": true
   curl -fsS "https://pisac.shn.gob.ve/secom/${INST}/v1/capability" | grep -o '"getSummary":true'

   # 3) /v1/object/summary lista avisos en vigencia y respeta filtro espacial WKT EPSG:4326 (lon lat) + temporal UTC
   curl -fsSG "https://pisac.shn.gob.ve/secom/${INST}/v1/object/summary" \
     --data-urlencode "containerType=1" \
     --data-urlencode "dataProductType=S124" \
     --data-urlencode "productVersion=2.0.0" \
     --data-urlencode "geometry=POLYGON((-73.5 8.0, -58.0 8.0, -58.0 16.5, -73.5 16.5, -73.5 8.0))" \
     --data-urlencode "validFrom=2026-01-01T00:00:00Z" \
     --data-urlencode "page=1" \
     --data-urlencode "pageSize=10"

   # 4) Poligono remoto fuera de aguas venezolanas -> 200 OK con summaryObject: [] y totalItems: 0
   curl -fsSG "https://pisac.shn.gob.ve/secom/${INST}/v1/object/summary" \
     --data-urlencode "geometry=POLYGON((-30.0 30.0, -29.0 30.0, -29.0 31.0, -30.0 31.0, -30.0 30.0))"

   # 5) WKT malformado -> 400 Bad Request application/json con responseText y sin traza interna
   curl -sk -i -G "https://pisac.shn.gob.ve/secom/${INST}/v1/object/summary" \
     --data-urlencode "geometry=POLYGON((INVALID))"
   ```

---

## 7. Cumplimiento de Restricciones de `.agent/rules/` y Riesgos

| Regla Institucional | Cumplimiento en `spec-004` |
| :--- | :--- |
| **Licencia EUPL v1.2 y paquete `fr.shom.ping` (`arquitectura.md` §4.1)** | Intactos. Todas las clases nuevas viven bajo `fr.shom.ping.{model.dto,model.predicate,repository,utils}` con cabeceras/comentarios `// PISAC:`. |
| **Regla de 4 ojos en Visto Bueno (`arquitectura.md` §4.2)** | Intacta. `SecomService` solo expone avisos que ya alcanzaron `WarningStatus.PUBLISHED` por el flujo aprobado. |
| **Conformidad OHI S-124 `2.0.0` / S-100 Parte 15 / SECOM ECDSA P-384 (`arquitectura.md` §4.3)** | Intacta. Cero cambios en MRNs, certificados, alias `shn` / `ping_secom` o firmas ECDSA P-384; cero siglas prohibidas (`DHN`, `urn:mrn:mcp`, ni `OCHINA` en metadatos técnicos); endpoints `/secom/*` 100 % públicos M2M. |
| **Inmutabilidad Liquibase (`arquitectura.md` §4.4)** | Cero modificaciones en changesets históricos ni en `db.data-shomar-rebrand.xml`; único archivo nuevo `db.schemes-shomar-secom-spatial-indexes.xml` al final de `db.schemes.xml`; `ddl-auto: validate` intacto. |
| **Tiempo UTC, Thread-Safety y Seguridad Defensiva (`arquitectura.md` §4.6)** | Comparaciones y serializaciones estrictamente en `ZoneOffset.UTC`; `WKTReader` y `WKTWriter` instanciados por llamada; parámetros SQL 100 % enlazados; límites de longitud/vértices contra DoS; opacidad de errores `500`. |
| **Terminología SHN y Bilingüismo ES/EN (`convenciones.md` §1.1)** | Traducciones simétricas en `/v3/api-docs/datos` y `/v3/api-docs/datos-en` usando exclusivamente **`"en vigencia"`** (jamás `"en vigor"`). |

### Matriz de Riesgos y Mitigación

| ID | Riesgo | Mitigación en `spec-004` |
| :-- | :--- | :--- |
| **R-1** | Cliente SECOM envía coordenadas WKT invertidas `(lat lon)` en vez de `(lon lat)` | En Swagger ES/EN se documenta explícitamente el orden GIS `(longitud latitud)` con ejemplo real en Venezuela `(-67.2 10.5, ...)`, y `SecomGeometryValidator` rechaza cualquier ordenada `|y| > 90` (que atraparía longitudes venezolanas `-67°` solo si `|lon| > 90`, p. ej. `-95°`, documentándose claramente para operadores). |
| **R-2** | BBOX global `(-180 -90, 180 90)` en pruebas de conformidad IHO falla al proyectar a `EPSG:3857` | Resuelto por diseño (**D-2**): nunca se proyecta la geometría de consulta a `3857`; se usa `ST_Transform(geom, 4326)` indexado con GiST. |
| **R-3** | Polígono que cruza el antimeridiano `±180°` envuelve el globo y coincide falsamente con Venezuela | Resuelto por detección de salto `> 180°` y partición en JTS sobre la geometría de consulta (`SecomGeometryValidator` §4.2, sin envolver `geom` en PostGIS), cubierto en prueba unitaria y PostGIS. |
| **R-4** | `DateTimeSerializer` de `secom-core-jakarta` usa `ZoneId.systemDefault()` | Mitigado porque `pom.xml` (`surefire` y `spring-boot:run`) y `ping-api.service` fijan obligatoriamente `-Duser.timezone=UTC`; además `SecomControllerWebMvcTest` verifica el sufijo `'Z'` en el JSON serializado. |

---

## 8. Checklist de Implementación (Etapas 3 y 4 — No ejecutar hasta aprobación de `spec-004`)

1. [x] **DTOs y criterios SECOM (`ping-api`):**
   - Crear `PingResponseObjectDto`, `GetSummaryResponseObjectDto` y `SummaryObjectDto` (`@JsonInclude(NON_NULL)`).
   - Crear `SecomSummarySearchCriteria` (9 parámetros) y hacer que `SecomGetResponseObjectSearchCriteria` herede de ella añadiendo `dataReference`.
   - Añadir propiedades `secomMaxWktLength` (`8192`) y `secomMaxWktVertices` (`500`) en `PingProperties`, `application.yml` y `ping-api/.env.example`.
2. [x] **Validadores espaciales y temporales (`fr.shom.ping.utils`):**
   - Implementar `SecomGeometryValidator` (WKT/EWKT `4326`, límites DoS, validez JTS, detección de antimeridiano y re-serialización canónica).
   - Implementar `SecomTemporalFilterParser` (ISO-8601 básico `SECOMLib` + extendido RFC 3339 -> `Instant` UTC y validación `validFrom <= validTo`).
3. [x] **Migración Liquibase e indexación PostGIS:**
   - Crear `src/main/resources/db/schemes/db.schemes-shomar-secom-spatial-indexes.xml` (UTF-8, LF) y registrarlo al final de `db.schemes.xml`.
   - Implementar `SecomWarningSpatialRepository` (consulta PostGIS en 2 pasos con `NamedParameterJdbcTemplate` + índices funcionales GiST `4326`).
4. [x] **Servicio, Controlador y OpenAPI Bilingüe:**
   - Actualizar `SecomService`: `ping()`, `getImplementedInterfaces()` (`getSummary = true`), `getSummary()` y filtrado/conteo real `totalItems` en `getResponseObject()`.
   - Actualizar `SecomController`: `GET /{serviceInstanceId}/v1/ping` (`produces = APPLICATION_JSON`), `GET /{serviceInstanceId}/v1/object/summary`, validación compartida de parámetros (incluyendo `unlocode` y anti-HPP) y `@ExceptionHandler` JSON SECOM.
   - Actualizar `SwaggerConfig` (`datos` ES y `datos-en` EN) para `/v1/object/summary` y parámetros `geometry`, `validFrom`, `validTo`, `unlocode`.
5. [x] **Pruebas y Protocolo Local PostGIS:**
   - Implementar `SecomFilterValidationTest`, `SecomControllerWebMvcTest`, `SecomPostgisSpatialIntegrationTest` y ampliar `SecomAndS100ComplianceTest`, `SwaggerI18nTest` y `PerimeterConfigurationContractTest`.
   - Ejecutar `mvn clean test` (offline, 100 % en verde) con el JDK 21 y Maven 3.9.9 portables.
   - Levantar/verificar `ping_api_db` local (`127.0.0.1:5432`), ejecutar `mvn test -Dtest=SecomPostgisSpatialIntegrationTest -Dpisac.it.postgis=true` y el protocolo HTTP real de `intent-004` §5.4 (La Guaira vs. Golfo de Venezuela vs. Alta Mar).
6. [x] **Runbook y Commits Locales (sin `git push`):**
   - Incorporar en `docs/sdlc/runbook-despliegue-v1.1.0.md` los pasos de §6.2 y marcar `intent-004` como `CONFIRMADO` en el runbook.
   - Commit atómico en `ping-api` (`release/v1.1.0`): `feat(secom): descubrimiento v1/object/summary, ping json y filtros espaciales/temporales postgis` y actualización de puntero/SDLC en el meta-repositorio `pisac` (excluyendo `docs-internos`).

---

## 9. Criterios de Aceptación Verificables

1. **CA-01 (`V11-06` — `/v1/ping` conforme a IEC 63173-2):** `GET /secom/{id}/v1/ping` responde `200 OK` con `Content-Type: application/json` y cuerpo `{}` deserializable como `PingResponseObject`, y `404` para una instancia inexistente.
2. **CA-02 (`V11-07` — `/v1/capability` y `/v1/object/summary` + OpenAPI ES/EN):** `/v1/capability` expone `"getSummary": true`; `/v1/object/summary` devuelve `GetSummaryResponseObject` con `SummaryObject[]` completo (`dataReference`, `containerType=1`, `dataProductType="S124"`, `info_identifier`, `info_name` localizado, `info_status="present"`, `info_productVersion="2.0.0"`, `info_size` real en bytes e `info_lastModifiedDate` UTC) y queda documentado en `/v3/api-docs/datos` y `/v3/api-docs/datos-en`.
3. **CA-03 (`V11-08` — Filtrado espacial PostGIS `EPSG:4326` y temporal UTC real):** tanto `/v1/object/summary` como `/v1/object` filtran con exactitud por `ST_Intersects` (sobre `warning_feature_part_geometry` unión `warning_feature_part_affected_area`, soportando BBOX mundial y cruce de antimeridiano) y por solapamiento UTC `validFrom`/`validTo`, devolviendo `PaginationObject.totalItems` igual al conteo filtrado (`0` y lista vacía cuando no hay coincidencias).
4. **CA-04 (Endurecimiento WKT y contrato de error SECOM):** entradas WKT malformadas, vacías, auto-intersectantes, fuera de `EPSG:4326`, con `> 8192` caracteres o `> 500` vértices, rangos `validFrom > validTo`, `unlocode` no vacío o parámetros desconocidos/duplicados devuelven **`400 Bad Request`** en `application/json` con `responseText` controlado y cero trazas internas `500`.
5. **CA-05 (Inmutabilidad Liquibase, PKI ECDSA P-384 y Suites en Verde):** `git -C ping-api diff v1.0.4 -- src/main/resources/db/` muestra únicamente la adición de `db.schemes-shomar-secom-spatial-indexes.xml` y la línea final en `db.schemes.xml`; las firmas ECDSA P-384 (`shn` / `ping_secom`) pasan `SecomAndS100ComplianceTest`; `mvn clean test` offline y `SecomPostgisSpatialIntegrationTest` + protocolo HTTP local contra PostGIS pasan al 100 %.
