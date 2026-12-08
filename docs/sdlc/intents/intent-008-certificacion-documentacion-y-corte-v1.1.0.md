# `intent-008`: Certificación Externa S-100/SECOM, Documentación Operativa y Corte de Lanzamiento `v1.1.0`

- **ID:** `intent-008-certificacion-documentacion-y-corte-v1.1.0`
- **Versión objetivo:** PISAC `v1.1.0`
- **Estado:** `APPROVED_INTENT` (listo para `spec`)
- **Orden de ejecución:** `8 / 8` (**Dependencias:** `intent-002`, `intent-003`, `intent-004`, `intent-005`, `intent-006`, `intent-007`)
- **Entregables `v1.1` cubiertos:** **`V11-10`**, **`V11-20`**, **`V11-21`**, **`V11-22`**
- **Hallazgos estáticos cubiertos:** **`B.4`** (cierre final de alineación de versiones y punteros de submódulos entre `ping-api`, `ping-web`, `docs-internos` y el meta-repositorio `pisac`)
- **Ramas base obligatorias:**
  - `ping-api` y `ping-web`: consolidación final sobre **`release/v1.1.0`** (dejando lista la candidatura `v1.1.0` para fusión a `main` y etiquetado sincronizado bajo autorización humana explícita).
  - `docs-internos` y Meta-repo (`pisac`): actualización documental y sincronización de punteros tras confirmar commits limpios en los submódulos.

---

## 1. Objetivo

Ejecutar el cierre formal de ingeniería, interoperabilidad y cumplimiento legal (**EUPL v1.2**) de **PISAC `v1.1.0`**: validar de extremo a extremo un *Exchange Set* `.ZIP` S-124 v2.0.0 y el sobre JSON SECOM v1 generados por `release/v1.1.0` (listos para **BLUEMAP** y **`SECOMLib`**), actualizar la documentación maestra de producción, respaldos post-cuánticos y gobernanza OHI en `docs-internos`, redactar las notas de versión (`CHANGELOG.md`) y dejar preparados los artefactos y punteros para el corte `v1.1.0`.

---

## 2. Alcance y Requisitos

### 2.1 En alcance
1. **Certificación cruzada de interoperabilidad S-100 Parte 15 y SECOM v1 (`V11-10`):**
   - Proveer/ejecutar un verificador automatizado reproducible (test/script de certificación en Java o PowerShell sobre `SECOMLib` / JCA estándar) y guía paso a paso para **BLUEMAP** que compruebe sobre un aviso publicado en `release/v1.1.0`:
     - Validez de `GET /v1/ping` (`PingResponseObject`), `/v1/capability` (`getSummary: true`), `/v1/object/summary` y `/v1/object` (con y sin filtros `geometry` WKT y `validFrom`/`validTo`).
     - Verificación criptográfica completa del sobre SECOM (`publicCertificate` X.509 completo, firma Hex `SHA2_384_WITH_ECDSA` sobre los bytes crudos del `.ZIP`, `compressionFlag = false`).
     - Extracción del `.ZIP` (`S100_ROOT/CATALOG.XML`, `S100_ROOT/CATALOG.SIGN` y `S100_ROOT/S-124/DATASET_FILES/124VE00...gml`) y validación criptográfica de `CATALOG.SIGN` (`StandaloneDigitalSignature` `SHA384withECDSA`) y de la firma Base64 DER del `.gml`, además de `<XC:version>2.0.0</XC:version>` e `<XC:issueDate>` en UTC.
     - Ejecución exitosa de re-firma masiva (`POST /admin-api/secom/resign-published`) y verificación del registro en `s100_signature_audit_log`.
2. **Actualización de documentación operativa de producción y respaldos (`V11-20` — `docs-internos`):**
   - Actualizar `Manual_Instalacion_Produccion_PISAC.md` y `Respaldos_PISAC.md` incorporando los controles definitivos de `v1.1.0`:
     - Ejecución de GDAL nativo con usuario `pisac` fuera del grupo `docker` + `ping-api-endurecimiento.conf`.
     - Separación de roles PostgreSQL (`pisac_dba` para respaldos/migraciones) y `statement_timeout`.
     - Procedimiento de actualización de respaldos a `age >= 1.3.0` en modo híbrido post-cuántico (`age-keygen -pq` / `mlkem768x25519`) conservando custodia de la llave previa.
     - Procedimiento operativo de instalación del certificado oficial OHI en `/DATA/pisac/secom/` y ejecución de la herramienta de **Re-firma Masiva S-124** desde la consola de `functional-admin` o API, más checklist de pase y *rollback* `< 5 min` a `v1.1.0`.
3. **Alineación documental OHI / SECOM / MRN (`V11-21` — `docs-internos`):**
   - Actualizar `Guia_Gestion_OHI_MCP_MRN_PISAC.md` y `Transmision_S124_SECOM_y_MCP_PISAC.md` para reflejar la arquitectura vigente del *IHO SECOM Support Service*, el esquema directo `urn:mrn:iho:` (cero referencias activas a `urn:mrn:mcp` o siglas obsoletas) y el calendario OHI 2026–2027.
4. **Cumplimiento EUPL v1.2, `CHANGELOG.md` y preparación del corte `v1.1.0` (`V11-22` / `B.4`):**
   - Redactar/actualizar `CHANGELOG.md` en `ping-api`, `ping-web` y el meta-repositorio `pisac` documentando de forma clara todas las modificaciones introducidas por el **SHN Venezuela** sobre los componentes originales de **PING (© Shom)** desde `v1.0.2` hasta `v1.1.0`, en cumplimiento expreso del **Artículo 5 de la licencia EUPL v1.2**.
   - Alinear metadatos de versión de entrega en `ping-api` y `ping-web` según la convención institucional acordada en el `spec`, verificar que `git status` quede 100 % limpio en los 3 submódulos sobre `release/v1.1.0` y preparar la secuencia exacta de comandos para que el responsable humano autorice la fusión a `main`, creación de tags anotados `v1.1.0`, actualización de punteros en `shnve/pisac` y `git push`.

### 2.2 Fuera de alcance
- Ejecución no autorizada de `git merge` a `main`, `git tag` final o `git push` hacia `github.com/shnve/*` (requiere compuerta humana explícita conforme a `.agent/rules/convenciones.md` §5.5).
- Regeneración del archivo real `VE00_00570_dataserver.csr` (bloqueado por regla de supervisión humana hasta confirmación funcional del Portal OHI — Tarea `2.1`/`2.2`).

---

## 3. Submódulos, Rutas Clave y Estrategia de Rama

| Componente | Rama Base / Integración | Archivos / Rutas Clave |
| :--- | :--- | :--- |
| **`docs-internos`** | Rama activa del submódulo privado | `Manual_Instalacion_Produccion_PISAC.md`, `Respaldos_PISAC.md`, `Guia_Gestion_OHI_MCP_MRN_PISAC.md`, `Transmision_S124_SECOM_y_MCP_PISAC.md`, `Plan_Accion_Version_1.1_PISAC.md` (cierre de checklist §5) |
| **`ping-api`** | **`release/v1.1.0`** | `CHANGELOG.md`, `pom.xml` (versión si se acuerda actualizar), test/utilitario de certificación `SECOMLib` |
| **`ping-web`** | **`release/v1.1.0`** | `CHANGELOG.md`, `package.json` (versión si se acuerda actualizar) |
| **Meta-repo (`pisac`)** | Rama de integración -> `main` *(tras commits en submódulos)* | `CHANGELOG.md`, `README.md` (si requiere nota de versión `v1.1.0`), punteros `ping-api`, `ping-web`, `docs-internos` |

---

## 4. Restricciones Aplicables de `.agent/rules/`

- **`arquitectura.md` §4.1 y §4.3:** Respeto absoluto a **EUPL v1.2** y autoría `© Shom`; cero invención de datos institucionales/criptográficos OHI; higiene total de siglas (`0` apariciones de `DHN` o `urn:mrn:mcp` activo; `OCHINA` excluida de todo metadato técnico S-100/SECOM).
- **`convenciones.md` §1.1:** Terminología estricta SHN Venezuela (*"en vigencia"*, nunca *"en vigor"*).
- **`convenciones.md` §5.4 y §5.5:** Orden obligatorio de commits *de adentro hacia afuera* (submódulos primero, meta-repo al final) y prohibición absoluta de `git merge main` o `git push` sin confirmación explícita del usuario.

---

## 5. Criterios de Éxito Verificables

1. **Verificación criptográfica y funcional completa (`V11-10`):** el verificador automatizado con `SECOMLib` / JCA valida sin errores el sobre SECOM y las firmas internas `CATALOG.SIGN` + `.gml` de un paquete `.ZIP` S-124 generado por `release/v1.1.0`, dejando acta lista para validación visual en **BLUEMAP** sobre `192.168.2.182`.
2. **Barrido normativo e institucional en verde:** búsqueda recursiva en `ping-api`, `ping-web` y guías actualizadas confirma `0` apariciones de `"en vigor"` en textos de producto/UI, `0` apariciones de `DHN`, y `0` apariciones de `OCHINA` en código/metadatos S-100 y SECOM.
3. **Suites completas en verde:** `mvn clean test` y `mvn clean package -DskipTests` en `ping-api`, junto con `npm run lint`, `npm run ci:test` y `npm run build:prod` en `ping-web`, terminan con código `0`.
4. **Cumplimiento EUPL v1.2 y documentación al día:** `CHANGELOG.md` presente en `ping-api`, `ping-web` y raíz con atribución a `© Shom` y detalle de cambios `v1.1.0` del SHN Venezuela; manuales de `docs-internos` actualizados y sin referencias rotas.

---

## 6. Preguntas Abiertas para `spec.md`

1. **Esquema de numeración en `pom.xml` y `package.json`:** actualmente `ping-api/pom.xml` mantiene la versión heredada `0.36.2` y `ping-web/package.json` tiene `0.36.3-20261017`, mientras las etiquetas Git institucionales usan `v1.0.0`, `v1.0.1`, `v1.0.2`. ¿En `v1.1.0` unificamos también `<version>1.1.0</version>` en `pom.xml` (recordando actualizar el nombre del `.jar` en `ping-api.service` y `actualizar_pisac.sh`) y `"version": "1.1.0"` en `ping-web/package.json` (que alimenta el *cache-buster* de traducciones `?v=1.1.0`), o mantenemos el nombre del `.jar` y solo etiquetamos en Git?
2. Confirmar ventana de despliegue en el servidor de desarrollo `192.168.2.182` para adjuntar al acta de `V11-10` la captura/resultado de apertura del `.ZIP` en **BLUEMAP** antes de solicitar aprobación para etiquetar `v1.1.0` en `main`.
