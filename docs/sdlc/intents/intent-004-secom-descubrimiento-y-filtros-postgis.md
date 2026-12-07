# `intent-004`: Completitud Funcional SECOM v1: `/v1/ping`, `/v1/object/summary` y Filtrado Espacial/Temporal PostGIS

- **ID:** `intent-004-secom-descubrimiento-y-filtros-postgis`
- **Versión objetivo:** PISAC `v1.1.0`
- **Estado:** `APPROVED_INTENT` (listo para `spec`)
- **Orden de ejecución:** `4 / 8` (**Dependencias:** `intent-001`, `intent-002`)
- **Entregables `v1.1` cubiertos:** **`V11-06`** (`SEC-09`), **`V11-07`** (`SEC-10`), **`V11-08`** (`SEC-11`)
- **Hallazgos estáticos cubiertos:** **`B.2`** (100 % — respuesta `/v1/ping`, ausencia de `/v1/object/summary` y parámetros espaciales/temporales ignorados)
- **Rama base obligatoria:**
  - `ping-api`: ramificar e integrar **exclusivamente sobre `release/v1.1.0`** (preservando `V11-01` a `V11-05` en `f40d24e`, incluyendo las firmas ECDSA P-384 `SEC-01`..`SEC-08`).

---

## 1. Objetivo

Completar la implementación de la interfaz estándar **SECOM v1 (IEC 63173-2:2022 Ed. 1.0)** en `ping-api` para que PISAC supere las pruebas de descubrimiento y consulta selectiva del ***IHO SECOM Service Test*** y de clientes ECDIS S-100: retornar un `PingResponseObject` JSON válido en `/v1/ping`, habilitar el endpoint de descubrimiento ligero `/v1/object/summary` (`getSummary = true` en `/v1/capability`) y ejecutar filtrado espacial real por geometría **WKT (`EPSG:4326`)** con **`ST_Intersects`** sobre PostGIS junto con filtrado temporal **UTC (`validFrom`, `validTo`)** tanto en `/v1/object` como en `/v1/object/summary`.

---

## 2. Alcance y Requisitos

### 2.1 En alcance
1. **Respuesta JSON estándar en `GET /secom/{serviceInstanceId}/v1/ping` (`V11-06` / `SEC-09`):**
   - Modificar `SecomController.checkIfServiceInstanceIsAvailable` para producir `application/json` y retornar una instancia válida de `org.grad.secom.core.models.PingResponseObject` (en lugar de `void` / cuerpo vacío `""`), manteniendo respuesta `404` cuando `serviceInstanceId` no exista.
2. **Endpoint de descubrimiento `GET /secom/{serviceInstanceId}/v1/object/summary` (`V11-07` / `SEC-10`):**
   - Exponer en `SecomController` el endpoint `GET /{serviceInstanceId}/v1/object/summary` (`produces = APPLICATION_JSON`), documentado con `@Operation`, `@ApiResponses` (`200`, `400`, `403`, `404`) y `@ParameterObject` en ambos grupos OpenAPI públicos (`datos` ES y `datos-en` EN).
   - Construir en `SecomService` el `GetSummaryResponseObject` con la lista paginada de `SummaryObject` para los avisos `PUBLISHED` vigentes de la instancia (`serie` + idioma `es`/`en`), poblando `dataReference` (`UUID` del aviso), `dataProductType = SECOM_DataProductType.S124`, `containerType = ContainerTypeEnum.S100_ExchangeSet`, `productVersion = "2.0.0"`, `info_name`, `info_status`, `info_size` (tamaño real del `.ZIP` cuando esté disponible) y `lastModifiedDate` en UTC.
   - Actualizar `SecomService.getImplementedInterfaces()` para reportar **`implementedInterfaces.setGetSummary(Boolean.TRUE)`** en `GET /{serviceInstanceId}/v1/capability`.
3. **Filtrado espacial (`geometry` WKT `EPSG:4326`) y temporal (`validFrom`, `validTo` UTC) real (`V11-08` / `SEC-11`):**
   - Vincular y validar en los criterios de búsqueda SECOM (compartidos por `/v1/object` y `/v1/object/summary`):
     - `geometry`: cadena WKT ISO 19125 en **`EPSG:4326`** (ej. `POLYGON((...))`, `LINESTRING(...)`, `POINT(...)`). Parsear de forma segura con JTS `WKTReader` (con límite razonable de longitud/vértices para prevenir abuso de memoria/CPU), devolviendo HTTP **`400 Bad Request`** limpio ante WKT malformado, geometría vacía o auto-intersectante inválida que impida la consulta.
     - Ejecutar la intersección espacial real en PostgreSQL/PostGIS (`ST_Intersects`) contra las geometrías asociadas a los avisos publicados vigentes (verificando el SRID exacto almacenado en las columnas geométricas de `ping-api` para garantizar coincidencia en `4326` o transformación explícita).
     - `validFrom` y `validTo`: instantes ISO 8601 evaluados estrictamente en **UTC** (`ZoneOffset.UTC`), filtrando avisos cuya ventana de vigencia/publicación solape con el rango solicitado (y respondiendo `400` si `validFrom > validTo` o el formato de fecha es inválido).
     - Definir comportamiento explícito y documentado para `unlocode` (si PISAC no mapea UN/LOCODE en `Serie`/`Warning`, documentar cómo responde conforme a IEC 63173-2 sin silencios ambiguos).

### 2.2 Fuera de alcance
- Suscripciones activas SECOM (`POST/DELETE /v1/subscription`) y migración a SECOM Ed. 2.0 (diferidas a `v1.2.0` / `v2.0.0`).
- Bitácora de firmas y endpoint de re-firma masiva (cubiertos de forma atómica en `intent-005`).

---

## 3. Submódulos, Rutas Clave y Estrategia de Rama

| Componente | Rama Base / Integración | Archivos / Rutas Clave |
| :--- | :--- | :--- |
| **`ping-api`** | **`release/v1.1.0`** *(rama de trabajo ej. `feat/v1.1-secom-summary-postgis` -> PR/merge a `release/v1.1.0`)* | `src/main/java/fr/shom/ping/controller/SecomController.java`, `service/SecomService.java`, `model/predicate/SecomGetResponseObjectSearchCriteria.java` (y criterio summary si se separa), `repository/WarningRepository.java` (o predicado QueryDSL/consulta espacial PostGIS), `SwaggerConfig.java` / traducciones OpenAPI `SwaggerI18nTest.java`, `src/test/java/fr/shom/ping/service/SecomAndS100ComplianceTest.java` |

---

## 4. Restricciones Aplicables de `.agent/rules/`

- **`arquitectura.md` §4.3:** Cumplimiento estricto de OHI S-124 `2.0.0`, S-100 Parte 15 y SECOM v1 (`IEC 63173-2`); prohibido alterar el perfil criptográfico `ECDSA P-384` ya validado en `V11-04` o introducir siglas prohibidas (`DHN`, `OCHINA`, `urn:mrn:mcp`). Endpoints `/secom/*` 100 % públicos M2M.
- **`arquitectura.md` §4.5 y §4.6:** Geometrías SECOM/S-124 en `EPSG:4326`; todas las comparaciones y serializaciones temporales en **UTC** (`ZoneOffset.UTC`); cero objetos mutables compartidos no *thread-safe* (instanciar `WKTReader` por petición, nunca `static`).
- **`convenciones.md` §2.1:** En `SecomController`, traducir `BadRequestException | NotFoundException | ForbiddenException` a `ResponseStatusException` con los códigos HTTP exactos de IEC 63173-2 (`400`, `403`, `404`).

---

## 5. Criterios de Éxito Verificables

1. **`GET /v1/ping` (`V11-06`):** devuelve HTTP `200` con `Content-Type: application/json` y cuerpo JSON deserializable como `PingResponseObject` (no vacío); devuelve `404` para una instancia inexistente.
2. **`GET /v1/capability` y `/v1/object/summary` (`V11-07`):** `/v1/capability` devuelve `"getSummary": true`; `/v1/object/summary` devuelve paginación consistente (`totalItems`, `SummaryObject[]`) coincidente con los avisos `PUBLISHED` vigentes de esa serie/idioma, y aparece documentado en `/v3/api-docs/datos` y `/v3/api-docs/datos-en`.
3. **Pruebas automatizadas unitarias y `@WebMvcTest` (`V11-06..08`):** cubren validación de WKT válido/inválido (`400`), orden de coordenadas `EPSG:4326`, rangos `validFrom`/`validTo` válidos e invertidos (`400`), paginación y contratos JSON en `SecomAndS100ComplianceTest` + `SwaggerI18nTest`.
4. **Protocolo obligatorio de verificación real contra PostGIS local (`ST_Intersects` en `127.0.0.1:5432`):**
   - Dado que Testcontainers se difiere a `v1.2.0`, la entrega del intent **debe incluir y ejecutar** una prueba/protocolo reproducible contra la instancia PostgreSQL + PostGIS local de desarrollo (`ping_api_db`) con al menos 2 avisos publicados en ubicaciones distintas de aguas venezolanas (ej. La Guaira vs. Golfo de Venezuela), comprobando con peticiones reales HTTP a `/v1/object/summary` y `/v1/object`:
     1. Polígono WKT `EPSG:4326` que intersecta solo el aviso A -> retorna únicamente el aviso A (`totalItems = 1`).
     2. Polígono WKT `EPSG:4326` en alta mar fuera de ambos avisos -> retorna lista vacía (`totalItems = 0`).
     3. Ruta `LINESTRING` (derrota de buque) que cruza la geometría del aviso B -> retorna el aviso B.
     4. Filtro `validFrom` / `validTo` dentro y fuera de la ventana UTC del aviso -> filtra con exactitud.
     5. WKT corrupto (`POLYGON((INVALID))`) -> responde HTTP `400` sin traza interna `500`.

---

## 6. Preguntas Abiertas para `spec.md`

1. **Geometrías del aviso evaluadas en `ST_Intersects`:** en el modelo de datos de `ping-api`, un `Warning` puede tener geometrías en sus `Feature` / `FeaturePart` y/o un polígono de área general afectada (`affectedArea` / `SubArea`). ¿La intersección espacial de SECOM debe evaluarse contra la unión de las geometrías propias de las partes del aviso (`Feature` / geometría S-124), incluyendo también `affectedArea` cuando exista?
2. **Orden de ejes en WKT SECOM (`lon lat` vs `lat lon`):** en `IEC 63173-2` / WKT estándar GIS con JTS (`CRS:84` / PostGIS `geometry` SRID `4326`), las coordenadas WKT se expresan como `(longitud latitud)` (ej. `-66.95 10.62`), a diferencia del GML S-124 `urn:ogc:def:crs:EPSG::4326` que usa `lat lon`. Confirmar y documentar en Swagger un `example` explícito en Venezuela (`POLYGON((-67.2 10.5, -66.7 10.5, -66.7 10.8, -67.2 10.8, -67.2 10.5))`) para evitar ambigüedad de ejes en el *IHO SECOM Service Test*.
3. **Parámetro `unlocode`:** ¿se mantiene ignorado cuando viene vacío y devuelve `400 Bad Request` explícito si un cliente envía un `unlocode` no soportado, o existe columna equivalente en `MaritimeEntity`/`SubArea`?
