# `intent-007`: Pipeline CI Automatizado en GitHub Actions y Generación de SBOM CycloneDX

- **ID:** `intent-007-ci-github-actions-y-sbom`
- **Versión objetivo:** PISAC `v1.1.0`
- **Estado:** `APPROVED_INTENT` (listo para `spec`)
- **Orden de ejecución:** `7 / 8` (**Dependencias:** `intent-001`, `intent-006`)
- **Entregables `v1.1` cubiertos:** **`V11-19`** (Checklist de Seguridad v2 **`0.4a`**, **`0.4b`**, **`0.4c`**)
- **Hallazgos estáticos cubiertos:** Prevención automatizada continua frente a regresiones de secretos, compilación, tests y CVEs (`A.3`, `A.4`, `A.6`, `B.1`)
- **Ramas base obligatorias:**
  - `ping-api` y `ping-web`: ramificar e integrar **exclusivamente sobre `release/v1.1.0`**, configurando los disparadores del workflow tanto para `main` como para `release/**` (y *Pull Requests* hacia ambas).

---

## 1. Objetivo

Dotar a los repositorios institucionales públicos `shnve/ping-api` y `shnve/ping-web` de un pipeline de Integración Continua y DevSecOps ligero, determinista y seguro en **GitHub Actions** (`.github/workflows/ci.yml`) que verifique automáticamente en cada *push* y *Pull Request*:
1. Ausencia total de secretos expuestos (**`gitleaks`**).
2. Compilación limpia, linting y ejecución completa de pruebas automatizadas en **UTC**.
3. Generación y publicación como artefacto de build del inventario de software **SBOM en formato CycloneDX** (`JSON`).

---

## 2. Alcance y Requisitos

### 2.1 En alcance
1. **Workflow CI para `ping-api` (`ping-api/.github/workflows/ci.yml`):**
   - Disparadores: `push` y `pull_request` sobre ramas `main` y `release/**`.
   - Permisos mínimos explícitos del `GITHUB_TOKEN`: `contents: read` (principio de menor privilegio `0.4c`).
   - Acciones fijadas a versiones confiables (preferiblemente con hash SHA completo de commit o tag mayor verificado):
     - **Job 1 — Secret Scanning:** ejecución de `gitleaks` sobre el commit/rango del PR.
     - **Job 2 — Build, Test & SBOM (Ubuntu + Temurin JDK 21 + caché Maven):**
       - Compilación y ejecución de toda la suite JUnit 5 (`mvn -B test`) con `TZ=UTC` / `-Duser.timezone=UTC` y verificación de cobertura JaCoCo.
       - Empaquetado del `.jar` (`mvn -B package -DskipTests`) y generación del **SBOM CycloneDX** mediante `cyclonedx-maven-plugin` (configurado en `pom.xml` o invocado de forma reproducible), subiendo `bom.json` como artefacto de la ejecución (`actions/upload-artifact`).
       - Configuración de acceso a los repositorios Maven externos requeridos por `ping-api` (`repo.osgeo.org` para GeoTools y `rnavlab.gla-rad.org` para `secom-core-jakarta`), con reintentos de descarga Maven ante intermitencias de red.
2. **Workflow CI para `ping-web` (`ping-web/.github/workflows/ci.yml`):**
   - Disparadores: `push` y `pull_request` sobre ramas `main` y `release/**`; `permissions: contents: read`.
   - **Job 1 — Secret Scanning:** ejecución de `gitleaks` contemplando `.gitleaksignore` (o configuración explícita) únicamente si fuera necesario excluir los 2 JWT expirados de prueba del año 2021 heredados en `src/app/auth/auth.service.spec.ts` documentados en `Informe_Revision_Seguridad_PISAC.md` §4.4 (sin silenciar reglas generales).
   - **Job 2 — Lint, Test, Prod Build & SBOM (Ubuntu + Node 20.15.x LTS + caché `npm ci`):**
     - `npm ci` estricto desde `package-lock.json`.
     - `npm run lint` (ESLint TypeScript + plantillas Angular; *nota preventiva `M-02`: definir en `spec-007` el manejo de los 37 errores heredados del SHOM sin romper contratos `@Input`/`@Output` existentes*).
     - `npm run ci:test` (Karma + `ChromeHeadless` sobre las `303+` specs).
     - `npm run build:prod` (verificando además que no se emitan archivos `*.map` en `dist/ping-web/`).
     - Generación de **SBOM CycloneDX** con `@cyclonedx/cyclonedx-npm` (`--omit dev`) y carga como artefacto del workflow.

### 2.2 Fuera de alcance
- Despliegue continuo automático (CD) hacia los servidores internos `192.168.2.182` / `183` (por aislamiento de red del SHN, el despliegue en servidores permanece bajo control humano por `git pull` / etiqueta firmada).

---

## 3. Submódulos, Rutas Clave y Estrategia de Rama

| Componente | Rama Base / Integración | Archivos / Rutas Clave |
| :--- | :--- | :--- |
| **`ping-api`** | **`release/v1.1.0`** *(ej. `ci/v1.1-github-actions-sbom` -> PR/merge a `release/v1.1.0`)* | `.github/workflows/ci.yml`, `pom.xml` (`cyclonedx-maven-plugin`) |
| **`ping-web`** | **`release/v1.1.0`** *(ej. `ci/v1.1-github-actions-sbom` -> PR/merge a `release/v1.1.0`)* | `.github/workflows/ci.yml`, `.gitleaks.toml` / `.gitleaksignore` (solo si aplica al fixture de test heredado) |

---

## 4. Restricciones Aplicables de `.agent/rules/`

- **`convenciones.md` §1.2 y §3.1:** Codificación UTF-8, indentación YAML de 2 espacios, finales de línea `LF` y cero secretos o IPs internas privadas en archivos de workflow públicos.
- **`convenciones.md` §5.4 y §5.5:** Commits independientes en cada submódulo; no ejecutar `git push` sin confirmación explícita del usuario.

---

## 5. Criterios de Éxito Verificables

1. Ambos archivos `.github/workflows/ci.yml` tienen sintaxis YAML válida, declaran `permissions: contents: read`, `concurrency` para cancelar corridas obsoletas de la misma rama y `timeout-minutes` acotado.
2. En entorno local, el comando exacto de generación SBOM de `ping-api` (`mvn org.cyclonedx:cyclonedx-maven-plugin:makeAggregateBom` o fase vinculada) produce un `target/bom.json` CycloneDX válido con las dependencias reales del proyecto.
3. En entorno local, los pasos del pipeline de `ping-web` (`npm run lint`, `npm run build:prod`, verificación de `0` archivos `*.map` en `dist/ping-web` y generación de SBOM JSON) se ejecutan de principio a fin con código de salida `0`.
4. `gitleaks` no bloquea por falso positivo los fixtures unitarios de `auth.service.spec.ts`, pero sí detecta cualquier llave privada o secreto nuevo inyectado en una prueba negativa.

---

## 6. Preguntas Abiertas para `spec.md`

1. ¿Incluimos también un paso informativo/bloqueante de **Trivy** (`aquasecurity/trivy-action` con `--severity CRITICAL` e `--ignore-unfixed`) dentro de los workflows de `ping-api` y `ping-web` para cumplir simultáneamente la verificación automática de `0.4b` en cada PR futuro?
2. En `ping-web/karma-ci.conf.js`, revisar si las banderas de `ChromeHeadless` (`--no-sandbox`, `--headless`, `--disable-gpu`) requieren ajuste menor para correr de forma 100 % estable en runners `ubuntu-latest` de GitHub Actions (p. ej. quitar `--remote-debugging-port=9222` o `debug: true` si causara colisión).
3. **Criterio de `npm run lint` frente a deuda heredada (`M-02` detectado en `04-review-deploy` de `intent-001`):** definir en `spec-007` cómo tratar los 37 errores preexistentes del código original del SHOM (`@angular-eslint/no-output-on-prefix`, `@angular-eslint/no-input-rename` y `@angular-eslint/component-class-suffix` en 21 archivos históricos), p. ej. degradando esas reglas puntuales a `warn` en `.eslintrc.json` para que el pipeline falle con `exit 1` únicamente ante errores nuevos sin alterar contratos de plantillas existentes.

---

## 7. Fallos heredados de Karma detectados en `spec-003` (nota de deuda, 2026-12-09)

Al destrabar la compilación de las specs (`spec-003` §3.12, `M-02`) por primera vez desde `intent-001`, `npm run ci:test` (`karma-ci.conf.js`, ChromeHeadless) ejecuta **970 de 971** casos (1 omitido) con **83 fallos de ejecución**. Por decisión del humano (`spec-003` §10, punto 4) **no se corrigieron** dentro de `intent-003`; se tratan aquí.

- **Verificación de que son heredados:** se repitió la ejecución completa sobre `release/v1.1.0` (`4dfdf82`) con **únicamente** el destrabe de compilación (`src/shom2-dummy.ts` y el mock de `geometries-form.component.spec.ts`). Resultado: 912 casos ejecutados y **84 fallos**, y el conjunto de 83 fallos actual es un subconjunto estricto de esos 84. La única diferencia es `ResetPasswordComponent should reset password` (spec de `spec-002`), que usaba una contraseña que ya no cumple la política y se corrigió en `intent-003`. **Ningún caso de autenticación, SSE o contraseñas falla.**
- **Suites afectadas (fallos por suite):** InfosourceModalComponent (10), MenuComponent (4), SerieFormComponent (4), AreaFormComponent (3), AreasFacade (3), InformationService (3), LangDropdownComponent (3), LangService (3), LayersFacade (3), MapComponent (3), MapFilterBannerComponent (3), SubAreaFormComponent (3), AppComponent (2), AppTitleStrategyService (2), AvurnavNoticeComponent (2), GeometriesFormComponent (2), GeoregulationInputInformationComponent (2), MaritimeEntityFormComponent (2), ProUserFormComponent (2), SharedMapComponent (2), WarningDetailMapComponent (2) y 20 suites con 1 fallo cada una (AreaDropdownComponent, FolderFormatDataNamePipe, FolderModalGraphComponent, GeoregulationPartsMapComponent, GeoregulationVisuComponent, InfosourceMapComponent, InfosourcePartsMapComponent, MaritimeEntityFilterComponent, MaritimeServiceFilterComponent, MaritimeServiceFormComponent, QrCodeService, ServiceUsersAssignComponent, ShomPaginatorComponent, SubscriptionCreationComponent, SubscriptionModalComponent, SurveyModalComponent, TablesPageComponent, TranslateNamePipe, ViewGeometryComponent, WarningModalComponent).
- **Causas visibles en el registro (muestra):**
  - Módulos/declaraciones ausentes en los `TestBed` (`NG0303`/`NG0304`: `p-calendar`, `p-checkbox`, `p-password`, `p-button`, `georegulation-paginated-table`, `folder-followed-paginated-table`, `formGroup`).
  - Mocks de servicios incompletos (`translateService.addLangs is not a function`, `Cannot read properties of undefined (reading 'subscribe')` en `CustomTitleStrategy`).
  - Expectativas desactualizadas (`MenuComponent`: se esperan 26 elementos y hay 25; `TablesPageComponent`: fecha de publicación «hoy»).
- **Sin cambios de comportamiento en la aplicación:** el `build:prod` no se ve afectado por estas specs.
- **Acción propuesta para `intent-007`:** (1) abrir el pipeline CI con `ci:test` en modo informativo y una *baseline* de estos 83 casos; (2) corregir las suites por familias (módulos de `TestBed`, mocks de traducción, mocks de mapa); (3) pasar `ci:test` a obligatorio cuando la baseline sea 0. El registro completo de la ejecución está en el historial del PR de `spec-003`.
- **Observación operativa:** si se ejecuta `ng test` con `--browsers=ChromeHeadless` y el `karma.conf.js` por defecto falla con «Cannot load browser "ChromeHeadless"»; usar siempre `--karma-config=./karma-ci.conf.js` (o `npm run ci:test`).
