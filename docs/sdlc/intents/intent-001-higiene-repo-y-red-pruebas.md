# `intent-001`: Higiene de Repositorios, Protección `.agyignore` y Red de Pruebas Base

- **ID:** `intent-001-higiene-repo-y-red-pruebas`
- **Versión objetivo:** PISAC `v1.1.0`
- **Estado:** `APPROVED_INTENT` (listo para `spec`)
- **Orden de ejecución:** `1 / 8` (**Dependencias:** ninguna — Base `0`)
- **Entregables `v1.1` cubiertos:** Cierre complementario de **`V11-03`**
- **Hallazgos estáticos cubiertos:** **`A.6`** (100 %), **`B.1`** (arnés base de pruebas), **`B.4`** (parcial: higiene Git y `pom.xml`)
- **Ramas base obligatorias:**
  - Meta-repositorio (`shnve/pisac`): rama `chore/setup-ai-sdlc` (o rama derivada hacia `main`)
  - `ping-api` y `ping-web`: ramificar e integrar **exclusivamente sobre `release/v1.1.0`** (preservando intactos los entregables `V11-01` a `V11-05` ya aplicados en `f40d24e` y `9b96d27`).

---

## 1. Objetivo

Sanear los artefactos residuales del árbol de trabajo y del control de versiones en el meta-repositorio y sus submódulos, blindar `.agyignore` contra la ingesta accidental de logs productivos o material criptográfico por agentes de IA, y dejar operativo un arnés confiable de pruebas rápidas en `ping-api` (incluyendo pruebas de capa web/seguridad `@WebMvcTest` y alineación de flags de JVM) que sirva como red de seguridad para todos los *intents* posteriores de la `v1.1.0`.

---

## 2. Alcance y Requisitos

### 2.1 En alcance
1. **Protección de contexto para agentes IA (`A.6` — Meta-repo):**
   - Actualizar `.agyignore` en la raíz para excluir explícitamente `logs_produccion/` (además de `logs_prod/`), `scripts-locales/`, artefactos cartográficos vectoriales (`*.pmtiles`), volcados de base de datos (`*.dump`, `*.sql.gz`, `*.bak`) y material criptográfico sensible (`*.jks`, `*.p12`, `*.pfx`, `*.key`, `*.pem`, `*.csr`, `*.age`).
   - Limpiar archivos locales huérfanos no versionados en la raíz si interfieren con herramientas Node/IDE (evaluar retiro de `package.json`, `package-lock.json` y `node_modules/` de la raíz del meta-repo, ya que todos los comandos NPM pertenecen a `ping-web/`).
2. **Higiene de artefactos versionados y `pom.xml` (`B.4` parcial / `V11-03`):**
   - En **`ping-web`** (sobre `release/v1.1.0`): retirar del seguimiento de Git (`git rm --cached` / eliminación controlada) el binario compilado `dist.zip` (`13.8 MB`) y scripts puntuales descartables de raíz (`replace_lang.js`), añadiendo `*.zip` a `ping-web/.gitignore`.
   - En **`ping-api`** (sobre `release/v1.1.0`): eliminar la declaración duplicada de `com.querydsl:querydsl-jpa` y `com.querydsl:querydsl-apt` sin clasificador `jakarta` en `pom.xml` (conservando únicamente las dependencias compatibles con Jakarta EE / Spring Boot 3.4), y evaluar el retiro o reubicación de los scripts ad-hoc de raíz (`generate_liquibase.js`, `generate_liquibase.py`, `generate_liquibase_full.js`).
3. **Alineación del compilador/Surefire y arnés base de pruebas en `ping-api` (`B.1`):**
   - Resolver la asimetría de `--enable-preview` en `ping-api/pom.xml`: verificar si el código fuente Java 21 utiliza realmente alguna *preview feature*; si no usa ninguna, retirar `<arg>--enable-preview</arg>` de `maven-compiler-plugin` (preferido para estabilidad LTS); si fuera indispensable, propagarlo también al `<argLine>` de `maven-surefire-plugin` y ejecución.
   - Proveer una configuración/clase base reutilizable de pruebas de *slice* Spring MVC + Security (`@WebMvcTest` con decodificador JWT simulado / `spring-security-test`) que permita probar filtros HTTP (`PingApiKeycloakSecurityConfig`), `@PreAuthorize`, serialización de errores (`PingApiExceptionHandler`) y controladores REST sin depender del inexistente `db/db.changelog-tests.xml`.

### 2.2 Fuera de alcance (diferido a `v1.2.0`)
- Reconstrucción de las 267 migraciones Liquibase heredadas sobre H2 (`db.changelog-tests.xml`) o introducción de Testcontainers (diferido a `v1.2.0`).
- Eliminación de `protractor` o unificación de librerías frontend duplicadas (`moment`/`date-fns`, `pdfmake`/`jspdf`, `quill`/`summernote`).

---

## 3. Submódulos, Rutas Clave y Estrategia de Rama

| Componente | Rama Base / Integración | Archivos / Rutas Clave |
| :--- | :--- | :--- |
| **Meta-repo (`pisac`)** | `chore/setup-ai-sdlc` | `.agyignore`, `.gitignore` |
| **`ping-api`** | **`release/v1.1.0`** *(rama de trabajo ej. `chore/v1.1-higiene-y-arnés-tests` -> PR/merge a `release/v1.1.0`)* | `pom.xml`, `generate_liquibase*`, `src/test/java/fr/shom/ping/**` |
| **`ping-web`** | **`release/v1.1.0`** *(rama de trabajo ej. `chore/v1.1-higiene-git` -> PR/merge a `release/v1.1.0`)* | `.gitignore`, `dist.zip`, `replace_lang.js` |

---

## 4. Restricciones Aplicables de `.agent/rules/`

- **`arquitectura.md` §4.1 y §4.7:** Conservar intacto el paquete raíz `fr.shom.ping`, cabeceras `© Shom` (EUPL v1.2) y nunca mezclar commits entre submódulos (secuencia *de adentro hacia afuera*).
- **`arquitectura.md` §4.4:** No tocar ni reordenar *changesets* existentes en `src/main/resources/db/`.
- **`convenciones.md` §3.5 y §4.1:** Ejecutar compilación y pruebas en Windows exclusivamente con el JDK 21 (`ping-api\jdk-21.0.12+8`) y Maven 3.9.9 (`ping-api\apache-maven-3.9.9`) portables en `-Duser.timezone=UTC`.
- **`convenciones.md` §5.5:** Prohibido ejecutar `git push`, `git reset --hard` o fusionar hacia `main` sin instrucción explícita del usuario.

---

## 5. Criterios de Éxito Verificables

1. `.agyignore` incluye reglas explícitas para `logs_produccion/`, `scripts-locales/`, `*.pmtiles`, `*.dump`, `*.jks`, `*.p12`, `*.key`, `*.pem`, `*.csr` y `*.age`.
2. `git -C ping-web ls-files dist.zip` devuelve vacío y `ping-web/.gitignore` bloquea `*.zip`; `npm run lint` y `npm run build:prod` en `ping-web` terminan con código `0`.
3. `ping-api/pom.xml` no presenta advertencias Maven de dependencias duplicadas (` duplicate declaration of version / dependency `) para `querydsl-*`.
4. `mvn clean test` en `ping-api` (con JDK 21 portable y `-Duser.timezone=UTC`) ejecuta en verde todas las suites existentes (`SwaggerI18nTest`, `CartographyBandExtentsTest`, `SecomAndS100ComplianceTest`, `SecurityHardeningTest`, `TranslationServiceTest`, `WarningApprovalWorkflowTest`, `S124GenerationAndSanitizerTest`) más al menos un test `@WebMvcTest` demostrativo sobre `PingApiKeycloakSecurityConfig`.
5. Los commits de `V11-01`..`V11-05` (`f40d24e` en `ping-api` y `9b96d27` en `ping-web`) permanecen como ancestros directos en `release/v1.1.0`.

---

## 6. Preguntas Abiertas para `spec.md`

1. ¿Se eliminan definitivamente `generate_liquibase.js`, `generate_liquibase.py` y `generate_liquibase_full.js` de `ping-api` y `replace_lang.js` de `ping-web` (quedando respaldados en el historial Git), o alguno debe conservarse archivado en `scripts-locales/`?
2. ¿Se eliminan del disco local los archivos huérfanos no versionados en la raíz del meta-repositorio (`package.json`, `package-lock.json` y `node_modules/` con `ol ^10.9.0`) para evitar confusión con `ping-web/node_modules`?
3. Confirmar retiro definitivo de `--enable-preview` en `ping-api/pom.xml` si `mvn clean test-compile` compila limpio en Java 21 estándar sin preview features.
