---
description: Ejecuta la Etapa 5 (Auditoría cruzada de seguridad, arquitectura OHI/SHN y cumplimiento multi-repo) antes de fusionar
---

# Workflow: Revisión Cruzada y Puerta de Deploy (PISAC)

Actúa como auditor técnico y de seguridad independiente. Audita el estado completo de los cambios (incluyendo cambios sin commitear si existen) tanto en el meta-repositorio `pisac` como en cada submódulo afectado (`ping-api`, `ping-web`, `docs-internos`) contra su rama base (`release/v1.1.0` en submódulos o `main` según indique el spec), el `spec-XXX.md`, el `plan-XXX.md`, `.agent/rules/arquitectura.md` y `.agent/rules/convenciones.md`.

## Economía de Contexto en Auditoría (Obligatorio)
- **Mapeo antes de leer:** Empieza siempre con `git status --short` y `git diff --stat` (por submódulo afectado) para acotar el alcance real antes de inspeccionar código.
- **Diffs dirigidos:** Revisa el diff archivo por archivo (`git diff -U3 -- <archivo>`) y lee rangos puntuales solo si falta contexto; **no** leas completos archivos extensos (`es.json`, `en.json`, `application.yml`, `pom.xml`, `package-lock.json`) ni submódulos sin cambios.
- **Validaciones rápidas, no re-ejecución pesada:** Prioriza verificaciones estáticas ligeras (`git ls-files --stage` para permisos `100755`, comprobación LF, `bash -n`, `grep` de secretos/patrones). Evita re-ejecutar `mvn clean test` o `npm run build:prod` completos si el reporte de Etapa 4 ya aporta evidencia fresca del mismo hash de commit, salvo que detectes una inconsistencia.
- **Reporte compacto:** No pegues fragmentos largos de código ni repitas el texto del `spec`; limita la salida al resumen por eje, la lista de hallazgos accionables (`submódulo/archivo:línea`) y el dictamen.

Revisa estrictamente los siguientes 5 ejes:

1. **Cumplimiento del Spec y Alcance:**
   - Verificar que todos los requisitos y criterios de éxito del `spec-XXX.md` estén cubiertos sin introducir refactors fuera de alcance.
   - Confirmar que los comandos de validación declarados (JDK 21 / Maven 3.9.9 locales en `ping-api`, Karma headless / ESLint en `ping-web`, o pruebas contra PostGIS si aplica) tengan evidencia verificable y pasen sin errores.

2. **Restricciones Inviolables de Arquitectura (`.agent/rules/arquitectura.md`):**
   - **Paquete base:** Preservación de `fr.shom.ping` en `ping-api`.
   - **Regla de 4 ojos:** Ningún cambio debilita el flujo de visto bueno / aprobación ni los roles (`functional-admin`, aprobadores, operadores).
   - **Higiene normativa OHI:** Conformidad con S-100 / S-124 v2.0.0, SECOM v1 y firmas ECDSA P-384 (sin regresiones en namespaces, GML o manejo de fechas en UTC).
   - **Inmutabilidad Liquibase:** Ningún changeset histórico ya aplicado fue modificado; toda alteración de esquema usa un changeset nuevo.
   - **Mapa base y neutralidad:** Sin alteraciones a la neutralidad geopolítica ni a capas cartográficas fuera de lo especificado.

3. **Seguridad, Secretos y Perímetro:**
   - **Cero filtración de secretos/artefactos:** Confirmar que el diff y los archivos nuevos no incluyen `.env`, `*.jks`, `*.p12`, `*.key`, `*.csr`, `*.pem`, `*.age`, `*.pmtiles`, `logs_produccion/` ni binarios/zips residuales (`dist.zip`).
   - **Backend (`ping-api`):** Verificar prevención de XXE y Path Traversal, aislamiento de red (`127.0.0.1`), `server.error.include-message=never`, fronteras HTTP (`/api`, `/secured-api`, `/admin-api`, `/nw/v2`, `/secom/*/v1`, `/internal`) y que los mocks de seguridad en tests no debiliten la configuración de producción.
   - **Frontend (`ping-web`):** Verificar sanitización XSS (`DOMPurify` / `SafeHtmlPipe`), ausencia de tokens OIDC en `localStorage` cuando aplique, y manejo de errores vía `AlertMessageService`.

4. **Infraestructura, Docker y Scripts (si aplica al spec):**
   - Sin atributo obsoleto `version:` ni tags `:latest` en archivos Docker Compose de producción.
   - Todos los scripts `.sh` con finales de línea **LF** y permiso ejecutable (`100755`) en el índice de Git.
   - Contraseñas pasadas por variables de entorno (`env:` / `-storepass:env`), nunca expuestas en `argv`.

5. **Higiene Multi-Repo y Convenciones (`.agent/rules/convenciones.md`):**
   - Verificar consistencia de submódulos (cambios commiteados de adentro hacia afuera: `ping-web` / `ping-api` ? puntero actualizado en `pisac` raíz, sin submódulos en estado *dirty* o *detached HEAD* accidental).
   - Verificar política bilingüe `es`/`en`, terminología oficial SHN y marcadores `// PISAC:` donde corresponda.

**Formato de salida obligatorio:**
- Incluye un breve resumen de verificación por eje (1 al 5) y la rama/commits auditados en cada repo.
- Lista únicamente **hallazgos accionables** ordenados por severidad (`Crítico`, `Alto`, `Medio`, `Bajo`) con ruta exacta de archivo y línea (`submódulo/ruta/archivo:línea`).
- Si no hay hallazgos críticos ni altos, declara explícitamente **APROBADO PARA MERGE**.
- **No modifiques archivos ni ejecutes `git push`.**