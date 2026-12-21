# Spec-008 — Certificación Externa S-100/SECOM, Documentación Operativa y Corte de Lanzamiento `v1.1.0` (`V11-10`, `V11-20`, `V11-21`, `V11-22` / `B.4`)

- **ID:** `spec-008`
- **Intent de origen:** [`intent-008-certificacion-documentacion-y-corte-v1.1.0.md`](../intents/intent-008-certificacion-documentacion-y-corte-v1.1.0.md)
- **Fecha:** 2026-12-21
- **Estado:** `READY_FOR_RELEASE_CUT` *(suite de certificación, documentación, `CHANGELOG.md` y barrido normativo verificados; corte Git y `push` listos para ejecución supervisada)*
- **Entregables del Plan `v1.1.0`:** `V11-10`, `V11-20`, `V11-21`, `V11-22` (`B.4`)
- **Repositorios afectados:** `shnve/pisac` (meta-repo), `shnve/ping-api` (`release/v1.1.0`), `shnve/ping-web` (`release/v1.1.0`), `shnve/pisac-docs` (`docs-internos`)

---

## 1. Hallazgos de Inspección Previa (`H-*`)

1. **`H-1` — Numeración de artefacto ejecutable en `ping-api`:**
   - Tanto `ping-api/db/servidor/ping-api.service` como `docs/sdlc/runbook-despliegue-v1.1.0.md` y `docs-internos/Manual_Instalacion_Produccion_PISAC.md` invocan e instalan explícitamente `target/ping-api-0.36.2.jar`.
   - Cambiar `<version>0.36.2</version>` en `ping-api/pom.xml` rompería los comandos `install` / `ExecStart` y el procedimiento de vuelta atrás (`< 5 min`).
2. **`H-2` — *Cache-buster* de internacionalización en `ping-web`:**
   - `ping-web/src/environments/environment.default.ts` importa `packageInfo` desde `../../package.json` (`version: packageInfo.version`), heredado por `environment.prod.ts`.
   - `AppModule` (`src/app/app.module.ts:198-199`) y `TranslateInPipe` (`src/app/shared/pipes/translateIn.pipe.ts:27`) cargan `/assets/i18n/{es,en}.json?v=${environment.version}` en modo producción.
   - Actualizar `"version": "1.1.0"` en `ping-web/package.json` (y la entrada raíz `""` en `ping-web/package-lock.json`) actualiza automáticamente el *cache-buster* productivo a `?v=1.1.0` sin modificar ninguna dependencia NPM.
3. **`H-3` — Formato en cable de SECOM v1 (`secom-core-jakarta:0.0.50`) y S-100 Parte 15:**
   - En `GET /secom/{serviceInstanceId}/v1/object`, el campo JSON `.dataResponseObject[0].data` viaja como **Base64 simple** de los bytes binarios del `.ZIP` (cabecera `PK\x03\x04` / `504b0304`), `"digitalSignatureReference"` serializa el identificador normativo `"ecdsa-384-sha2"`, `"compressionFlag"` es `false` y `"publicCertificate"` expone el certificado X.509 hoja completo en Base64 DER.
   - El paquete `.ZIP` empaqueta exactamente `S100_ROOT/CATALOG.XML` (`<XC:version>2.0.0</XC:version>`, `<XC:issueDate>` en UTC), `S100_ROOT/CATALOG.SIGN` (`StandaloneDigitalSignature` `SHA384withECDSA`) y `S100_ROOT/S-124/DATASET_FILES/124VE00*.gml` (`EPSG:4326`).
4. **`H-4` — Brechas documentales en `docs-internos` corregidas:**
   - `Manual_Instalacion_Produccion_PISAC.md` aún conservaba dos referencias residuales a `sudo usermod -aG docker pisac` y una a `docker pull ghcr.io/osgeo/gdal:ubuntu-full-latest`; se sustituyeron por aislamiento estricto fuera del grupo `docker`, `gdal-bin` nativo, drop-in `/etc/systemd/system/ping-api.service.d/10-endurecimiento.conf`, separación de rol PostgreSQL `pisac_dba` + `DB_STATEMENT_TIMEOUT_MS=30000`, prerrequisito `DA-9` (`keycloak-password-blacklist.txt` `:ro`), activación de certificados oficiales OHI en `/DATA/pisac/secom/` con re-firma masiva S-124 y vuelta atrás `< 5 min`.
   - `Respaldos_PISAC.md` se actualizó con `keycloak.dump.age` en caliente sobre PostgreSQL 16 dedicado, uso de `POSTGRES_DBA_USER=pisac_dba`, trazabilidad `git -c safe.directory='*'` en `MANIFIESTO.txt` y procedimiento de migración a **`age >= 1.3.0` post-cuántico híbrido (`age-keygen -pq` / `mlkem768x25519`, `age1pq1...`)** prohibiendo mezclar destinatarios clásicos `age1...` y exigiendo conservar en bóveda la llave privada previa durante toda la ventana de retención.
   - `Guia_Gestion_OHI_MCP_MRN_PISAC.md` y `Transmision_S124_SECOM_y_MCP_PISAC.md` se reescribieron conforme a la arquitectura oficial vigente del **IHO SECOM Support Service** (esquema directo `urn:mrn:iho:`, `VE00` / `00570`, `0 €` vía **IHO P-5**, cobertura S-128 en **INToGIS**, registro GeoJSON `SECOM_Service_Instance_Registration_SHN_VE.xlsx` y cronograma OHI 2026–2027 en 4 fases), eliminando por completo referencias activas a esquemas o algoritmos obsoletos.
5. **`H-5` — Custodia intacta del CSR institucional:**
   - `VE00_00570_dataserver.csr` permanece en custodia institucional fuera de Git, sin regeneración ni modificación alguna.

---

## 2. Decisiones Fijadas (`D-*`)

| ID | Decisión | Justificación |
| :---: | :--- | :--- |
| **D-1** | Mantener `<version>0.36.2</version>` en `ping-api/pom.xml`. | Preserva invariable `ping-api-0.36.2.jar` en `systemd`, `Manual_Instalacion_Produccion_PISAC.md` y `runbook-despliegue-v1.1.0.md`. El corte institucional se identifica mediante etiqueta Git anotada `v1.1.0` y `CHANGELOG.md`. |
| **D-2** | Fijar `"version": "1.1.0"` en `ping-web/package.json` y entrada raíz de `package-lock.json`. | Renueva el *cache-buster* productivo `/assets/i18n/{es,en}.json?v=1.1.0` sin alterar el árbol de dependencias auditado en `spec-006`/`spec-007`. |
| **D-3** | Atribución **EUPL v1.2 Art. 5** en tres archivos `CHANGELOG.md` (`pisac`, `ping-api`, `ping-web`). | Documenta con fecha exacta las modificaciones realizadas por **SHOMAR Venezuela** desde `v1.0.2` hasta `v1.1.0`, preservando los derechos de autor originales de **PING (`© Shom, 2020–2025`)**. |
| **D-4** | Suite `S100SecomCertificationTest` sin nuevas dependencias externas. | Usa `MockMvc` sobre la cadena real de seguridad OAuth2 + `SecomController` + `SecomAdminController` + `SecomService` + `S124v2Util` + `S100Util` + `SECOMLib 0.0.50` + JCA estándar (`SHA384withECDSA` / `SHA2_384_WITH_ECDSA`). |
| **D-5** | Higiene terminológica y normativa estricta. | `0` apariciones de la expresión descartada de vigencia en textos de producto/UI/guías actualizadas (usando exclusivamente *"en vigencia"*), `0` siglas obsoletas, `0` URNs de consorcios externos activos y `0` menciones a `OCHINA` en metadatos técnicos S-100/SECOM (donde el productor exclusivo es **SHN Venezuela**, `VE00` / `00570`). |

---

## 3. Guía Paso a Paso de Extracción y Validación Visual en BLUEMAP (`192.168.2.182` — `V11-10`)

### 3.1 Prerrequisito en `192.168.2.182`
Contar con al menos **una advertencia náutica S-124 en estado `PUBLISHED`** (creada por un operador y aprobada por un segundo usuario con rol `SERVICE_APPROVER`) en alguna de las series S-124 (`ADVERTENCIA COSTERA VE` o `ADVERTENCIA LOCAL VE`).

### 3.2 Extracción y verificación criptográfica automática desde `192.168.2.182`

#### Opción A — Ejecución con el script oficial `extraer_s124_bluemap.sh` (en `192.168.2.182` o estación Linux/WSL)
```bash
# 1. En 192.168.2.182 (o vía SSH), ejecutar el verificador/extractor sobre Nginx (Host: pisac.shn.gob.ve)
BASE_URL="https://192.168.2.182" HOST_HEADER="pisac.shn.gob.ve" \
  bash /home/pisac/pisac_dev/ping-api/db/servidor/extraer_s124_bluemap.sh

# El script valida automáticamente:
#  - GET /v1/ping -> {}
#  - GET /v1/capability -> getSummary=true, dataProductType=S124
#  - GET /v1/object/summary -> dataReference + info_identifier
#  - GET /v1/object -> compressionFlag=false, firma SECOM ECDSA P-384 (Verified OK con openssl)
#  - Extracción del .ZIP -> S100_ROOT/CATALOG.XML (<XC:version>2.0.0</XC:version>), CATALOG.SIGN y 124VE00*.gml
#  - Verificación criptográfica S-100 Parte 15 de CATALOG.SIGN y 124VE00*.gml (Verified OK con openssl)
#  - Genera el paquete listo en: /tmp/bluemap_certificacion_v1.1.0/124VE00*.ZIP
```

Para copiar el `.ZIP` y el certificado público S-100 a la estación Windows donde corre **BLUEMAP**:
```powershell
mkdir C:\Temp\bluemap_v110 -Force | Out-Null
scp "root1@192.168.2.182:/tmp/bluemap_certificacion_v1.1.0/124VE00*.ZIP" "root1@192.168.2.182:/tmp/bluemap_certificacion_v1.1.0/*_s100_cert.pem" C:\Temp\bluemap_v110\
Get-ChildItem C:\Temp\bluemap_v110
```

#### Opción B — Extracción directa desde Windows PowerShell 5.1 contra `192.168.2.182` (sin SSH)
```powershell
$OutDir = "C:\Temp\bluemap_v110"
New-Item -ItemType Directory -Force -Path $OutDir | Out-Null
[System.Net.ServicePointManager]::ServerCertificateValidationCallback = { $true }
$Headers = @{ Host = "pisac.shn.gob.ve"; Accept = "application/json" }
$Instance = "advertencia_costera_ve_es"

# 1. Consultar /v1/object/summary
$Summary = Invoke-RestMethod -Uri "https://192.168.2.182/secom/$Instance/v1/object/summary" -Headers $Headers -Method Get
$Ref = $Summary.summaryObject[0].dataReference
$DatasetId = $Summary.summaryObject[0].info_identifier

# 2. Descargar /v1/object?dataReference=<UUID> y guardar el .ZIP crudo para BLUEMAP
$Obj = Invoke-RestMethod -Uri "https://192.168.2.182/secom/$Instance/v1/object?dataReference=$Ref" -Headers $Headers -Method Get
$ZipBytes = [System.Convert]::FromBase64String($Obj.dataResponseObject[0].data)
$ZipPath = Join-Path $OutDir "$DatasetId.ZIP"
[System.IO.File]::WriteAllBytes($ZipPath, $ZipBytes)
Write-Host "Paquete S-124 extraído ($($ZipBytes.Length) bytes): $ZipPath"
```

### 3.3 Lista de Comprobación Visual en BLUEMAP
1. Abrir **BLUEMAP** en la estación de validación.
2. *(Si BLUEMAP tiene habilitada la validación de ancla de confianza S-100)*: importar el certificado raíz de pruebas de `182` (`s100_root`) en el almacén de *Scheme Administrator / Root Certificates* de BLUEMAP.
3. Cargar el paquete `C:\Temp\bluemap_v110\124VE00*.ZIP` (*Open Exchange Set* / arrastrar archivo `.ZIP`).
4. Confirmar los **4 puntos de aceptación visual**:
   - **Catálogo S-100:** `CATALOG.XML` leído sin errores de esquema, reconociendo `S-124` versión **`2.0.0`** e `<XC:issueDate>` en UTC.
   - **Firma S-100 Parte 15:** estado de firma digital válido sobre `CATALOG.SIGN` y `124VE00*.gml` (`SHA384withECDSA`).
   - **Geometría cartográfica (`EPSG:4326`):** el punto, línea o polígono de la advertencia se dibuja exactamente sobre las aguas jurisdiccionales de Venezuela (sin inversión de ejes latitud/longitud).
   - **Atributos S-124:** identificador de serie, número/año, fechas UTC y texto informativo (`information`) legibles y coherentes en español (`...S.ZIP`) e inglés (`...E.ZIP`).

---

## 4. Secuencia Exacta Supervisada para Fusión a `main`, Etiquetas `v1.1.0` y `git push` (De Adentro Hacia Afuera)

> [!IMPORTANT]
> **Control de supervisión humana (AI-Native SDLC):** los siguientes comandos **NO** han sido ejecutados automáticamente. Deben correrse de adentro hacia afuera una vez revisados los diffs finales.

### Paso 1 — Submódulo privado `docs-internos` (`main`)
```powershell
Set-Location C:\Users\meben\Documents\SHN\shnve_s124\docs-internos
git branch --show-current   # Debe mostrar: main
git status -sb              # Confirmar que no se incluyen archivos .csr, .key ni .env en Git
git add Manual_Instalacion_Produccion_PISAC.md Respaldos_PISAC.md Guia_Gestion_OHI_MCP_MRN_PISAC.md Transmision_S124_SECOM_y_MCP_PISAC.md Plan_Accion_Version_1.1_PISAC.md
git -c user.name="SHN Venezuela" -c user.email="shnti@shn.gob.ve" commit -m "docs(operacion,ohi): actualizar manuales v1.1.0, respaldos age -pq y arquitectura IHO SECOM (spec-008)"
git push origin main
```

### Paso 2 — Submódulo backend `ping-api` (`release/v1.1.0` ➔ `main` + tag `v1.1.0`)
```powershell
Set-Location C:\Users\meben\Documents\SHN\shnve_s124\ping-api
git branch --show-current   # Debe mostrar: release/v1.1.0
git update-index --add --chmod=+x db/servidor/extraer_s124_bluemap.sh
git add CHANGELOG.md db/servidor/extraer_s124_bluemap.sh src/test/java/fr/shom/ping/controller/S100SecomCertificationTest.java
git -c user.name="SHN Venezuela" -c user.email="shnti@shn.gob.ve" commit -m "test(secom,release): certificacion cruzada S-100/SECOM y CHANGELOG EUPL v1.2 v1.1.0 (spec-008)"
git push origin release/v1.1.0
# -> Verificar que GitHub Actions (.github/workflows/ci.yml) termine en VERDE sobre release/v1.1.0 antes de fusionar:
git checkout main
git pull --ff-only origin main
git -c user.name="SHN Venezuela" -c user.email="shnti@shn.gob.ve" merge --no-ff release/v1.1.0 -m "chore(release): fusionar release/v1.1.0 en main (PISAC v1.1.0)"
git -c user.name="SHN Venezuela" -c user.email="shnti@shn.gob.ve" tag -a v1.1.0 -m "PISAC ping-api v1.1.0 - Conformidad OHI S-100/SECOM v1, endurecimiento seguridad y CI/SBOM (EUPL v1.2)"
git push origin main
git push origin v1.1.0
```

### Paso 3 — Submódulo frontend `ping-web` (`release/v1.1.0` ➔ `main` + tag `v1.1.0`)
```powershell
Set-Location C:\Users\meben\Documents\SHN\shnve_s124\ping-web
git branch --show-current   # Debe mostrar: release/v1.1.0
git add package.json package-lock.json CHANGELOG.md
git -c user.name="SHN Venezuela" -c user.email="shnti@shn.gob.ve" commit -m "chore(release): actualizar version a 1.1.0 y agregar CHANGELOG EUPL v1.2 (spec-008)"
git push origin release/v1.1.0
# -> Verificar que GitHub Actions (.github/workflows/ci.yml) termine en VERDE sobre release/v1.1.0 antes de fusionar:
git checkout main
git pull --ff-only origin main
git -c user.name="SHN Venezuela" -c user.email="shnti@shn.gob.ve" merge --no-ff release/v1.1.0 -m "chore(release): fusionar release/v1.1.0 en main (PISAC v1.1.0)"
git -c user.name="SHN Venezuela" -c user.email="shnti@shn.gob.ve" tag -a v1.1.0 -m "PISAC ping-web v1.1.0 - OIDC en memoria, consola S-124/SECOM, parches CVE y CI/SBOM (EUPL v1.2)"
git push origin main
git push origin v1.1.0
```

### Paso 4 — Meta-repositorio `shnve/pisac` (`main` + punteros de submódulos + tag `v1.1.0`)
```powershell
Set-Location C:\Users\meben\Documents\SHN\shnve_s124
git branch --show-current   # Debe mostrar: main
git add ping-api ping-web docs-internos CHANGELOG.md README.md docs/sdlc/specs/spec-008-certificacion-documentacion-y-corte-v1.1.0.md
git -c user.name="SHN Venezuela" -c user.email="shnti@shn.gob.ve" commit -m "chore(release): corte institucional PISAC v1.1.0, spec-008 y punteros de submodulos"
git -c user.name="SHN Venezuela" -c user.email="shnti@shn.gob.ve" tag -a v1.1.0 -m "PISAC v1.1.0 - Plataforma de Informacion de Seguridad Acuatica (SHOMAR Venezuela, EUPL v1.2)"
git push origin main
git push origin v1.1.0
```

---

## 5. Criterios de Aceptación (`CA-*`)

- **CA-01 (`V11-10` — Contratos M2M SECOM v1):** `S100SecomCertificationTest` valida de extremo a extremo sobre `MockMvc` + `SECOMLib` las rutas `/v1/ping` (`{}`), `/v1/capability` (`getSummary: true`), `/v1/object/summary` y `/v1/object` con y sin filtros espaciales WKT (`EPSG:4326`) y temporales UTC (`validFrom`/`validTo`).
- **CA-02 (`V11-10` — Criptografía SECOM + S-100 Parte 15):** verificación criptográfica completa de `publicCertificate` X.509 ECDSA P-384 (`secp384r1`), cadena PKIX, huella `SHA-1` de raíz, firma Hex `SHA2_384_WITH_ECDSA` sobre bytes crudos del `.ZIP`, `compressionFlag = false`, estructura `S100_ROOT/{CATALOG.XML,CATALOG.SIGN,S-124/DATASET_FILES/124VE00*.gml}`, `StandaloneDigitalSignature` `SHA384withECDSA`, firma DER del `.gml`, `<XC:version>2.0.0</XC:version>` e `<XC:issueDate>` en UTC.
- **CA-03 (`V11-10` — Rotación OHI y Re-firma Masiva):** prueba automatizada de rotación en caliente de keystore, `POST /admin-api/secom/resign-published`, persistencia/consulta en `s100_signature_audit_log` y script `ping-api/db/servidor/extraer_s124_bluemap.sh` (`LF`) listo para extraer el `.ZIP` de `192.168.2.182` hacia **BLUEMAP**.
- **CA-04 (`V11-20` — Documentación Operativa y Respaldos Post-Cuánticos):** `Manual_Instalacion_Produccion_PISAC.md` y `Respaldos_PISAC.md` actualizados con GDAL nativo (`pisac` fuera de `docker`), `10-endurecimiento.conf`, rol `pisac_dba` + `statement_timeout`, `age >= 1.3.0` `-pq` (`mlkem768x25519` sin mezcla clásica y preservando llave previa), instalación de certificado oficial OHI + re-firma masiva y vuelta atrás `< 5 min`.
- **CA-05 (`V11-21` — Alineación con *IHO SECOM Support Service*):** `Guia_Gestion_OHI_MCP_MRN_PISAC.md`, `Transmision_S124_SECOM_y_MCP_PISAC.md` y `Plan_Accion_Version_1.1_PISAC.md` (§5) actualizados bajo el esquema directo `urn:mrn:iho:` (`VE00` / `00570`) y cronograma OHI 2026–2027, sin tocar `VE00_00570_dataserver.csr`.
- **CA-06 (`V11-22` / `B.4` — EUPL v1.2 Art. 5 y Versionado):** `CHANGELOG.md` creado en `pisac`, `ping-api` y `ping-web` con atribución `© Shom` y cambios fechados de **SHOMAR Venezuela** (`v1.0.2` ➔ `v1.1.0`); `ping-api/pom.xml` mantenido en `0.36.2` y `ping-web/package.json` + `package-lock.json` actualizados a `1.1.0`.
- **CA-07 (Barrido Normativo y Suites en Verde):** `0` infracciones terminológicas/de siglas en el barrido recursivo, suite completa `mvn -B -o test -Duser.timezone=UTC` en verde en `ping-api`, y `npx ng lint --max-warnings=38` + Karma headless + `npm run build:prod` (`0` archivos `.map`) en verde en `ping-web`.
