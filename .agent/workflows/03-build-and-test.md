---
description: Ejecuta las Etapas 3 y 4 (Implementación y Pruebas) de un spec/plan de PISAC de adentro hacia afuera
---

# Workflow: Build & Test (PISAC Multi-Repo)

Implementa estrictamente el `spec-XXX.md` y el `plan-XXX.md` indicados por el usuario, cumpliendo en todo momento `.agent/rules/arquitectura.md` y `.agent/rules/convenciones.md`.

## Economía de Contexto (Obligatorio)
- Usa búsquedas dirigidas (`grep`) y lee únicamente rangos de líneas relevantes; evita leer completos archivos extensos (`es.json`, `en.json`, `application.yml`, `pom.xml`).
- Ejecuta comandos de build/test en modo compacto (`mvn -q test`, `npm run build:prod -- --progress=false`) y revisa trazas completas solo ante fallo.
- Si el plan abarca más de un submódulo, ejecuta únicamente el submódulo solicitado en esta sesión y detente tras el commit local.

## 1. Preparación y Validación de Ramas
- Verifica con `git branch --show-current` y `git status` el estado de cada submódulo afectado (`ping-web`, `ping-api`, `docs-internos`) y de la raíz (`pisac`).
- Confirma que los submódulos de código estén sobre la rama base indicada en el spec (por defecto `release/v1.1.0`) y **no** en `detached HEAD`.
- No modifiques archivos fuera del alcance del `spec-XXX.md` ni toques changesets históricos de Liquibase.

## 2. Implementación Ordenada (De Adentro Hacia Afuera)
Sigue el orden del `plan-XXX.md` (normalmente `ping-web` ? `ping-api` ? `pisac` raíz):
- **Backend (`ping-api`):** Preserva el paquete `fr.shom.ping`, la regla de 4 ojos, UTC y el manejo de errores definido en `convenciones.md`.
- **Frontend (`ping-web`):** Aplica política bilingüe `es`/`en`, sanitización XSS y manejo de errores vía `AlertMessageService`.
- **Infraestructura / Scripts:** Guarda los `.sh` con finales de línea **LF** y permiso ejecutable en Git (`100755`), sin contraseñas en `argv` ni tags `:latest` en producción.

## 3. Verificación y Pruebas Obligatorias (Etapa 4)
Ejecuta las validaciones correspondientes a cada submódulo modificado usando el entorno local definido en `.agent/rules/convenciones.md`:
- **En `ping-api` (si aplica):** Compilación y pruebas con el **JDK 21** y **Maven 3.9.9** locales (`mvn clean test`).
- **En `ping-web` (si aplica):** Compilación de producción (`npm run build:prod`) y pruebas/lint según lo especificado en el `spec-XXX.md`.
- **En scripts `.sh` (si aplica):** Validación sintáctica (`bash -n <script>.sh`) y verificación de finales de línea LF y permisos `100755`.
- Si falla alguna prueba o compilación, diagnostica y corrige el fallo hasta dejar todo en verde antes de concluir.

## 4. Commits Locales y Evidencia (Sin Push)
- Realiza commits atómicos en Conventional Commits (en español) **de adentro hacia afuera**: primero en los submódulos modificados (`ping-web` / `ping-api`), y luego deja listos o actualizados los punteros en la raíz `pisac` (sin incluir `docs-internos` si está `dirty` y fuera de alcance).
- **No ejecutes `git push`** en ningún repositorio.
- Entrega un reporte final con:
  1. Lista de archivos modificados/creados por submódulo y hashes de commit.
  2. Salida resumida (evidencia real) de los comandos de compilación, pruebas y validaciones ejecutadas.
  3. Confirmación de que el árbol queda listo para la auditoría cruzada (`/04-review-deploy`).