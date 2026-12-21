# `spec-007`: Especificación Técnica — Pipeline CI en GitHub Actions y Generación de SBOM CycloneDX (`V11-19`)

- **ID de Spec:** `spec-007-ci-github-actions-y-sbom-cyclonedx`
- **Intent origen:** [intent-007-ci-github-actions-y-sbom.md](../intents/intent-007-ci-github-actions-y-sbom.md) (`APPROVED_INTENT`)
- **Plan asociado:** *consolidado en la §8 de este documento (convención de `spec-003`..`spec-006`).*
- **Versión objetivo:** PISAC `v1.1.0` (compuerta previa al despliegue en `192.168.2.183`)
- **Estado:** `COMPLETED` (21-dic-2026) — ejecutado y verificado en verde en GitHub Actions en los tres repositorios (`shnve/ping-api` @ `9bba1da`, `shnve/ping-web` @ `736789d` y `shnve/pisac` @ `31b92b9`), con artefactos SBOM CycloneDX 1.6 publicados y compuerta confirmada en [runbook-despliegue-v1.1.0.md](../runbook-despliegue-v1.1.0.md).
- **Entregables `v1.1` cubiertos:** **`V11-19`** (Checklist de Seguridad v2 **`0.4a`** escaneo de secretos, **`0.4b`** inventario SBOM CycloneDX verificable, **`0.4c`** permisos mínimos `GITHUB_TOKEN` y *pinning* de acciones). Prevención continua frente a regresiones sobre `A.3`, `A.4`, `A.6` y `B.1`.
- **Línea base inspeccionada y commits de cierre (21-dic-2026):**
  - `ping-api` → base `release/v1.1.0` @ `719300b` → cierre verificado en **`release/v1.1.0` @ `9bba1da`** (Run `#3` en verde, `7m 11s`).
  - `ping-web` → base `release/v1.1.0` @ `6cba29b` → cierre verificado en **`release/v1.1.0` @ `736789d`** (Run `#3` en verde, `3m 42s`).
  - Meta-repo `pisac` → base `main` @ `fc791c8` → cierre verificado en **`main` @ `31b92b9`** (Run `#3` en verde, `25s`).
- **Impacto Multi-Submódulo:**
  - **`ping-api`**: `.github/workflows/ci.yml`, `.gitleaksignore`, `pom.xml`, `.gitattributes` y `src/test/java/fr/shom/ping/PerimeterConfigurationContractTest.java`.
  - **`ping-web`**: `.github/workflows/ci.yml`, `.gitleaksignore`, `.gitattributes`, `.gitignore`, `.eslintrc.json` y `karma-ci.conf.js`.
  - **Meta-repo**: `.github/workflows/ci.yml`, este documento (`spec-007`) y confirmación `[CONFIRMADO — spec-007]` en [runbook-despliegue-v1.1.0.md](../runbook-despliegue-v1.1.0.md).

---

## 1. Hallazgos Clave de la Inspección (`H-1` a `H-7`)

| # | Hallazgo | Evidencia | Consecuencia para `spec-007` |
| :-: | :--- | :--- | :--- |
| **H-1** | **Inexistencia previa de CI, Gitleaks y CycloneDX** en los tres repositorios. | Inspección de `.github/`, `.gitleaks*`, `ping-api/pom.xml` y `ping-web/package.json`: `0` workflows, `0` archivos `.gitleaks*` y `0` plugins CycloneDX (solo existía `sonar-project.properties` heredado del SHOM en `ping-api` y `ping-web`). | Se crean desde cero los workflows `.github/workflows/ci.yml` con codificación UTF-8 y finales de línea `LF` forzados por `.gitattributes`. |
| **H-2** | **`gitleaks/gitleaks-action@v2` exige `GITLEAKS_LICENSE` en organizaciones de GitHub** y la licencia gratuita *Starter* cubre **un solo repositorio** por organización. | La organización oficial `github.com/shnve/` aloja tres repositorios con CI (`ping-api`, `ping-web` y `pisac`). Sin `GITLEAKS_LICENSE`, `gitleaks-action` falla con `exit 1` en cuentas de organización. | Usar directamente el **binario oficial CLI de `gitleaks` (licencia MIT)** descargado desde GitHub Releases y **verificado con `sha256sum -c`** antes de ejecutarse (`D-2`), garantizando reproducibilidad y cero dependencia de licencias comerciales. |
| **H-3** | **Auditoría del historial Git completo (`fetch-depth: 0`) frente a secretos y falsos positivos de Gitleaks.** | Escaneo completo sobre `pisac`, `ping-api` (desde `61369ad`) y `ping-web` (desde `47b1d24`): `0` secretos reales en los 3 repositorios. `gitleaks` señaló únicamente falsos positivos históricos: en `ping-api`, la URL JDBC interna sin credenciales en `db/docker-compose.keycloak-prod.yml:61` (`a1d3e89c`, regla `generic-api-key`); en `ping-web`, los **2 JWT RS256 de demostración expirados en jul-2021** del commit inicial del SHOM `47b1d24` (`src/app/auth/auth.service.spec.ts:17-18`, regla `jwt`) y un literal simulado de `localStorage.setItem` en `src/app/auth/auth.service.spec.ts:120` (`6ddf182a`, regla `generic-api-key`). | `pisac` no requiere `.gitleaksignore`. En `ping-api` (1 huella) y `ping-web` (3 huellas) se usan archivos `.gitleaksignore` quirúrgicos por huella exacta (`commit:archivo:regla:línea`), sin desactivar reglas ni ignorar archivos (`D-3`). |
| **H-4** | **Deuda ESLint heredada `M-02` en `ping-web`.** | `npm run lint` falla con **`37` errores y `1` advertencia** concentrados exclusivamente en 3 reglas estilísticas de nombres Angular (`@angular-eslint/no-output-on-prefix`: 26, `@angular-eslint/no-input-rename`: 10, `@angular-eslint/component-class-suffix`: 1 en spec) sobre 21 archivos originales del SHOM. Hay **`0` errores** en plantillas HTML (`plugin:@angular-eslint/template/recommended`). | Renombrar esos `@Input`/`@Output` rompería decenas de plantillas heredadas fuera del alcance de `v1.1.0`. Degradar solo esas 3 reglas a `"warn"` en `.eslintrc.json` y ejecutar `npx ng lint --max-warnings=38` convierte el linter en una compuerta bloqueante real (`exit 0` actual; cualquier error nuevo o 39.ª advertencia falla con `exit 1`, `D-6`). |
| **H-5** | **Deuda heredada de Karma en `ping-web` (`intent-007` §7) vs suites críticas PISAC.** | Las 16 suites críticas de PISAC (`auth/**`, `api.interceptor`, `redirect-after-authentication`, `reset-password`, `secom-governance`, `safe-html.pipe`, `eventsource.service`, `export-pdf.service`, `local-basemap.service`, `nautical-cartography.service`, `input-information`, `prerequisites-step`) suman **`168/168 SUCCESS` (`0` fallos)**, mientras la suite completa arrastra los `83` fallos heredados del SHOM documentados en `spec-003` / `intent-007` §7. | Implementar doble compuerta en CI (`D-7`): (1) paso bloqueante estricto (`0` fallos permitidos) sobre las 168 pruebas críticas PISAC; (2) corrida completa con validación de compilación total, resumen `TOTAL:` obligatorio y techo no regresivo `FAILED <= 83`. |
| **H-6** | **`cyclonedx-maven-plugin:2.9.1` declara `requiresOnline = true` en `makeAggregateBom`.** | Al probar `mvn -o` localmente con el plugin atado por defecto a `package`, Maven advierte/falla si el plugin intenta resolver descriptores en línea (`cyclonedx-core-java:9.0.5`). En `192.168.2.182`/`183` el despliegue productivo ejecuta `mvn clean package -DskipTests`. | Configurar `cyclonedx-maven-plugin:2.9.1` en `<build><plugins>` (versión y parámetros fijos) pero atar su `<execution>` de fase `package` dentro del perfil explícito **`-Psbom`** (`D-4`), para no interferir con compilaciones desconectadas en servidores. |
| **H-7** | **Seguridad y compatibilidad de Node en `@cyclonedx/cyclonedx-npm`.** | Las versiones `< 5.0.0` están afectadas por **`CVE-2026-55849`** (`GHSA-q69g-4hcv-6jg4`, inyección en `--workspace`), mientras la línea `7.x` exige `node >= 20.18.0` (superior al `engines.node: "~20.15.0"` declarado en `ping-web/package.json`). | Fijar **`@cyclonedx/cyclonedx-npm@6.0.1`** (`>= 5.0.0`, libre de `CVE-2026-55849` y compatible con Node `20.15.x`+) con `--spec-version 1.6` para paridad exacta de esquema CycloneDX 1.6 con `ping-api` (`D-5`). |

---

## 2. Decisiones de Diseño (`D-1` a `D-8`)

| # | Decisión | Resolución adoptada |
| :-: | :--- | :--- |
| **D-1** | ***Pinning* inmutable de GitHub Actions y permisos mínimos (`0.4c`)** | Todos los workflows declaran a nivel raíz `permissions: contents: read`, `persist-credentials: false` en cada `checkout`, `concurrency` con `cancel-in-progress: true` y `timeout-minutes` explícito. Todas las acciones `uses:` se fijan por **commit SHA completo de 40 caracteres hex**: `actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683` (`v4.2.2`), `actions/setup-java@c5195efecf7bdfc987ee8bae7a71cb8b11521c00` (`v4.7.0`), `actions/setup-node@49933ea5288caeca8642d1e84afbd3f7d6820020` (`v4.4.0`) y `actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02` (`v4.6.2`). |
| **D-2** | **Motor de escaneo de secretos (`0.4a`)** | Descarga verificada del binario oficial `gitleaks` **`v8.24.2`** (`gitleaks_8.24.2_linux_x64.tar.gz`, SHA-256 oficial `fa0500f6b7e41d28791ebc680f5dd9899cd42b58629218a5f041efa899151a8e`) validado con `sha256sum -c -` y ejecutado con `gitleaks git . --verbose --redact --exit-code 1` sobre `fetch-depth: 0`. |
| **D-3** | **Política de falsos positivos Gitleaks** | Cero reglas deshabilitadas globalmente y cero exclusiones por ruta. Solo se registran huellas exactas (`commit:archivo:regla:línea`) en `.gitleaksignore`: en `ping-api`, `a1d3e89c9b12d156f70b464f15c9cfc969e03a90:db/docker-compose.keycloak-prod.yml:generic-api-key:61` (URL JDBC interna sin credenciales); en `ping-web`, `47b1d24d37fec7111cfb0750cb8563906947482e:src/app/auth/auth.service.spec.ts:jwt:17`, `:18` (2 JWT de demo expirados en 2021) y `6ddf182a4f4ca07d03b51722b742279882fb1e40:src/app/auth/auth.service.spec.ts:generic-api-key:120` (valor simulado en `localStorage.setItem`). Cualquier secreto o token nuevo rompe `secret-scan`. |
| **D-4** | **SBOM CycloneDX en `ping-api` (`0.4b`)** | `org.cyclonedx:cyclonedx-maven-plugin:2.9.1` configurado con `<schemaVersion>1.6</schemaVersion>`, `<outputFormat>json</outputFormat>`, `<outputName>bom</outputName>`, `<includeCompileScope>true</includeCompileScope>`, `<includeRuntimeScope>true</includeRuntimeScope>`, `<includeProvidedScope>false</includeProvidedScope>`, `<includeSystemScope>false</includeSystemScope>` e `<includeTestScope>false</includeTestScope>`. Activado en CI mediante `mvn -B package -Psbom -DskipTests -Duser.timezone=UTC`, generando `target/bom.json` y publicándolo como artefacto `ping-api-sbom-cyclonedx` (`retention-days: 90`). |
| **D-5** | **SBOM CycloneDX en `ping-web` (`0.4b`)** | Ejecución en CI de `npx --yes @cyclonedx/cyclonedx-npm@6.0.1 --omit dev --spec-version 1.6 --output-format JSON --output-file bom.json` tras `npm ci` y `npm run build:prod`. El archivo `bom.json` queda excluido en `ping-web/.gitignore` y se publica como artefacto `ping-web-sbom-cyclonedx` (`retention-days: 90`). |
| **D-6** | **Compuerta ESLint sin ruptura de contratos (`M-02`)** | En `ping-web/.eslintrc.json` se pasan a `"warn"` únicamente `@angular-eslint/no-output-on-prefix`, `@angular-eslint/no-input-rename` y `@angular-eslint/component-class-suffix`. El workflow ejecuta `npx ng lint --max-warnings=38`, bloqueando cualquier error de TypeScript/plantilla HTML y cualquier advertencia adicional por encima de las 38 históricas. |
| **D-7** | **Estabilidad de ChromeHeadless y doble compuerta Karma** | Se añade `--disable-dev-shm-usage` a `ChromeHeadless` en `ping-web/karma-ci.conf.js` para runners Linux (`ubuntu-latest`). El job ejecuta primero las 16 suites críticas PISAC con tolerancia `0` fallos y después la suite completa verificando presencia de `TOTAL:` y `FAILED <= 83`. |
| **D-8** | **Alcance del workflow en el meta-repositorio `shnve/pisac`** | `.github/workflows/ci.yml` en la raíz usa `submodules: false` (para no requerir credenciales del submódulo privado `shnve/pisac-docs` ni duplicar builds de `ping-api`/`ping-web`), ejecutando `gitleaks` sobre el historial del meta-repo y validando URLs oficiales en `.gitmodules`, ausencia de archivos sensibles versionados y presencia de reglas/runbook SDLC. |

---

## 3. Especificación de Workflows y Artefactos SBOM

### 3.1 Resumen por Repositorio

| Repositorio | Workflow | Disparadores | Jobs | Ruta local SBOM | Artefacto en GitHub Actions |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`shnve/ping-api`** | [ping-api/.github/workflows/ci.yml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/.github/workflows/ci.yml) | `push` y `pull_request` en `main`, `release/**` + `workflow_dispatch` | `secret-scan`, `test-and-sbom` | `ping-api/target/bom.json` *(CycloneDX 1.6 JSON)* | `ping-api-sbom-cyclonedx` (`90` días) |
| **`shnve/ping-web`** | [ping-web/.github/workflows/ci.yml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/.github/workflows/ci.yml) | `push` y `pull_request` en `main`, `release/**` + `workflow_dispatch` | `secret-scan`, `test-build-and-sbom` | `ping-web/bom.json` *(CycloneDX 1.6 JSON, `--omit dev`)* | `ping-web-sbom-cyclonedx` (`90` días) |
| **`shnve/pisac`** | [.github/workflows/ci.yml](file:///C:/Users/meben/Documents/SHN/shnve_s124/.github/workflows/ci.yml) | `push` y `pull_request` en `main`, `release/**` + `workflow_dispatch` | `secret-and-governance-check` | N/A *(orquestador sin código de runtime)* | N/A |

### 3.2 Verificaciones de Integridad Incluidas dentro de los Jobs

1. **`ping-api` (`test-and-sbom`):**
   - Zona horaria forzada `TZ=UTC` y `-Duser.timezone=UTC`, con reintentos HTTP Maven (`maven.wagon.http.retryHandler.count=3` y `maven.transport.http.retryHandler.count=3`) para absorber microcortes hacia `repo.osgeo.org` y `rnavlab.gla-rad.org`.
   - Verificación post-empaquetado con `jar tf` sobre `target/ping-api-*.jar`: falla el pipeline si reaparecen en `BOOT-INF/lib/` `querydsl-apt`, `querydsl-codegen` o `bc*-jdk15on` (blindaje continuo de `spec-006` Etapa 3D).
   - Validación estructural del SBOM con `jq -e '.bomFormat == "CycloneDX" and .specVersion == "1.6" and (.components | length >= 50)' target/bom.json`.
   - Contrato estático JUnit adicional `ciWorkflowAndCycloneDxPluginArePinnedAndLeastPrivilege` en [PerimeterConfigurationContractTest.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/test/java/fr/shom/ping/PerimeterConfigurationContractTest.java#L387-L423).

2. **`ping-web` (`test-build-and-sbom`):**
   - Node fijado en **`20.15.1`** (alineado con `engines.node: "~20.15.0"` en `package.json`) e instalación inmutable `npm ci`.
   - Verificación post-build sobre `dist/ping-web/browser`: falla el pipeline si existe cualquier archivo `*.map` (`--source-map=false` obligatorio en producción).
   - Validación estructural del SBOM con `jq -e '.bomFormat == "CycloneDX" and .specVersion == "1.6" and (.components | length >= 30)' bom.json`.

*(Nota sobre pregunta abierta §6.1 de `intent-007` — Trivy en CI)*: para `v1.1.0` la línea base Trivy `rootfs` quedó auditada y documentada en `spec-006` §9.2.3 (`3 CRITICAL / 16 HIGH` residuales diferidos a `v1.2.0` por mantener Spring Boot `3.4.13` bajo `DA-1`); la publicación automática de `bom.json` CycloneDX 1.6 en cada corrida permite auditar continuamente los artefactos con Trivy SBOM (`trivy sbom bom.json`) sin introducir falsos bloqueos por los 3 CVEs diferidos ya documentados, quedando lista la activación bloqueante de `trivy-action` cuando `v1.2.0` migre a Spring Boot `3.5+`.

---

## 4. Criterios de Aceptación (`CA-01` a `CA-08`)

| ID | Criterio de aceptación | Verificación local (21-dic-2026) | Verificación en GitHub Actions (21-dic-2026) |
| :-: | :--- | :--- | :--- |
| **CA-01** | Los tres `.github/workflows/ci.yml` usan `LF`, declaran `permissions: contents: read`, `concurrency`, `timeout-minutes`, fijan todas las acciones por SHA de 40 hex y no contienen IPs internas (`192.168.*`). | **VERIFICADO** (`hasCR=False` en los archivos y `PerimeterConfigurationContractTest` **18/18** en verde). | **VERIFICADO** (Run `#3` en `ping-api` @ `9bba1da`, `ping-web` @ `736789d` y `pisac` @ `31b92b9`). |
| **CA-02** | `gitleaks` (`v8.24.2` verificado por SHA-256) escanea el historial completo (`fetch-depth: 0`) de `ping-api`, `ping-web` y `pisac` con `exit 0`, excluyendo únicamente las huellas históricas puntuales en `.gitleaksignore`. | **VERIFICADO** (huellas exactas en `ping-api/.gitleaksignore` y `ping-web/.gitleaksignore`). | **VERIFICADO** (job `Secret Scan (Gitleaks)` en verde en los 3 repositorios, Run `#3`). |
| **CA-03** | `ping-api` ejecuta toda la suite unitaria en UTC (`mvn -B test -Duser.timezone=UTC`) y verifica cobertura JaCoCo e higiene de `BOOT-INF/lib/`. | **VERIFICADO** (`158` tests con el nuevo contrato estático, `0` fallos, `1` omitido). | **VERIFICADO** (`shnve/ping-api` `release/v1.1.0`, Run `#3`, `9bba1da`, `7m 11s`). |
| **CA-04** | `ping-api` genera `target/bom.json` en formato CycloneDX `1.6` excluyendo `test`/`provided` sin afectar `mvn clean package -DskipTests` desconectado en `182`/`183`. | **VERIFICADO** (perfil `-Psbom` validado por contrato estático). | **VERIFICADO** (artefacto **`ping-api-sbom-cyclonedx`** publicado en Run `#3`). |
| **CA-05** | `npx ng lint --max-warnings=38` en `ping-web` termina con `exit 0` (`0` errores) y falla si se introduce cualquier error nuevo o una 39.ª advertencia. | **VERIFICADO** (`0 errors, 38 warnings`, código de salida `0`). | **VERIFICADO** (`shnve/ping-web` `release/v1.1.0`, Run `#3`, `736789d`). |
| **CA-06** | Las suites unitarias críticas de PISAC en `ping-web` pasan al 100 % en `ChromeHeadless` y la suite completa no supera el techo heredado (`<= 83` fallos). | **VERIFICADO** (`168 of 168 SUCCESS` en suites críticas PISAC). | **VERIFICADO** (`ChromeHeadless` con `--disable-dev-shm-usage` en `ubuntu-latest`, Run `#3`). |
| **CA-07** | `npm run build:prod` en `ping-web` compila limpio y emite **`0` archivos `*.map`** en `dist/ping-web/browser`. | **VERIFICADO** (`MAP_COUNT=0`). | **VERIFICADO** (Run `#3`, `0` archivos `.map`). |
| **CA-08** | `ping-web` genera `bom.json` CycloneDX `1.6` (`--omit dev`) con `@cyclonedx/cyclonedx-npm@6.0.1` y lo sube como artefacto `ping-web-sbom-cyclonedx`. | **VERIFICADO** (configuración validada). | **VERIFICADO** (artefacto **`ping-web-sbom-cyclonedx`** publicado en Run `#3`, `3m 42s`). |

---

## 5. Validación Local Pre-Push en PowerShell (Estación Windows con Red)

Antes de hacer `commit` y `push`, ejecutar en una consola PowerShell con salida a internet para comprobar de extremo a extremo `bom.json` (Maven y NPM) y `gitleaks`:

### 5.1 Generar y validar `target/bom.json` en `ping-api`
```powershell
Set-Location C:\Users\meben\Documents\SHN\shnve_s124\ping-api
$env:JAVA_HOME = "$PWD\jdk-21.0.12+8"
$env:PATH = "$env:JAVA_HOME\bin;$PWD\apache-maven-3.9.9\bin;$env:PATH"

mvn -B package -Psbom -DskipTests '-Duser.timezone=UTC'
$bomApi = Get-Content .\target\bom.json -Raw | ConvertFrom-Json
"ping-api SBOM -> format=$($bomApi.bomFormat) spec=$($bomApi.specVersion) components=$($bomApi.components.Count)"
```

### 5.2 Generar y validar `bom.json` en `ping-web`
```powershell
Set-Location C:\Users\meben\Documents\SHN\shnve_s124\ping-web
npx --yes @cyclonedx/cyclonedx-npm@6.0.1 --omit dev --spec-version 1.6 --output-format JSON --output-file bom.json
$bomWeb = Get-Content .\bom.json -Raw | ConvertFrom-Json
"ping-web SBOM -> format=$($bomWeb.bomFormat) spec=$($bomWeb.specVersion) components=$($bomWeb.components.Count)"
```

### 5.3 Ejecutar `gitleaks` `v8.24.2` localmente sobre los 3 repositorios (sin instalar globalmente)
```powershell
$ver = '8.24.2'
$tmpDir = Join-Path $env:TEMP "gitleaks-$ver"
New-Item -ItemType Directory -Force -Path $tmpDir | Out-Null
$zipPath = Join-Path $tmpDir "gitleaks_${ver}_windows_x64.zip"
if (-not (Test-Path "$tmpDir\gitleaks.exe")) {
  Invoke-WebRequest -Uri "https://github.com/gitleaks/gitleaks/releases/download/v$ver/gitleaks_${ver}_windows_x64.zip" -OutFile $zipPath
  Expand-Archive -Path $zipPath -DestinationPath $tmpDir -Force
}
foreach ($repo in @(
  'C:\Users\meben\Documents\SHN\shnve_s124',
  'C:\Users\meben\Documents\SHN\shnve_s124\ping-api',
  'C:\Users\meben\Documents\SHN\shnve_s124\ping-web'
)) {
  Write-Host "=== Escaneando $repo ==="
  & "$tmpDir\gitleaks.exe" git $repo --verbose --redact --exit-code 1
  if ($LASTEXITCODE -ne 0) { throw "Gitleaks detecto hallazgos en $repo" }
}
```

---

## 6. Evidencia Verificada en GitHub Actions y Cierre (`21-dic-2026`)

| Repositorio | Rama | Ejecución | Commit | Duración | Resultado y Evidencia Registrada |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`shnve/ping-api`** | `release/v1.1.0` | **Run `#3`** | `9bba1da` | `7m 11s` | **En verde (`SUCCESS`).** Jobs `Secret Scan (Gitleaks)` (con [ping-api/.gitleaksignore](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/.gitleaksignore) para el falso positivo `generic-api-key` sobre la URL JDBC interna en `db/docker-compose.keycloak-prod.yml:61`, commit `a1d3e89c`) y `Test (UTC), Package & CycloneDX SBOM` aprobados; artefacto CycloneDX 1.6 **`ping-api-sbom-cyclonedx`** (`target/bom.json`) generado y archivado. |
| **`shnve/ping-web`** | `release/v1.1.0` | **Run `#3`** | `736789d` | `3m 42s` | **En verde (`SUCCESS`).** Jobs `Secret Scan (Gitleaks)` (con [ping-web/.gitleaksignore](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/.gitleaksignore) incluyendo el falso positivo `generic-api-key` de `localStorage.setItem` en `src/app/auth/auth.service.spec.ts:120`, commit `6ddf182a`, más las 2 huellas `jwt` de `47b1d24`) y `Lint, Karma Tests, Prod Build & CycloneDX SBOM` aprobados (`0` archivos `.map`); artefacto CycloneDX 1.6 **`ping-web-sbom-cyclonedx`** (`bom.json`) generado y archivado. |
| **`shnve/pisac`** | `main` | **Run `#3`** | `31b92b9` | `25s` | **En verde (`SUCCESS`).** Job `Secret Scan (Gitleaks) & Submodule Hygiene` aprobado sobre el historial completo del meta-repositorio, URLs `.gitmodules` (`github.com/shnve/*`) y gobernanza SDLC. |

Con los tres pipelines verificados en verde y los artefactos SBOM CycloneDX 1.6 publicados, la compuerta `V11-19` queda **cerrada (`COMPLETED`)** y marcada como `[CONFIRMADO — spec-007]` en [runbook-despliegue-v1.1.0.md](../runbook-despliegue-v1.1.0.md).
