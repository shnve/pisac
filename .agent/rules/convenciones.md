---
trigger: always_on
description: Convenciones reales de nomenclatura, manejo de errores, secretos, comandos de compilación/pruebas y flujo Git con submódulos para PISAC.
---

# Convenciones de Desarrollo y Operación — PISAC

Estas reglas reflejan las convenciones reales vigentes en el código de **PISAC** (`shnve/pisac`, `ping-api` y `ping-web`). Todo agente o desarrollador debe seguirlas estrictamente para mantener consistencia técnica, seguridad y trazabilidad.

---

## 1. Nomenclatura, Estilo de Código e Idioma

### 1.1 Política Lingüística y Terminológica
- **Identificadores de código:** escribir clases, métodos, variables, propiedades DTO y tablas nuevas en **inglés** para mantener coherencia con el código base heredado de PING.
- **Claves históricas heredadas:** **NO renombrar** llaves de base de datos, rutas públicas o códigos técnicos heredados en francés que forman parte de contratos activos (ej. secciones estáticas `accueil`, `cgu`, `legende`, ruta `/avurnav-notice/`, columna/propiedad `shomOrganizationInfo`).
- **Comentarios de adaptación institucional:** documentar decisiones específicas de Venezuela en español con el prefijo explícito `// PISAC: <explicación concisa>`.
- **Interfaz de usuario y productos (ES / EN):**
  - Los únicos idiomas activos del portal y de los servicios S-124 son **Español (`es`, por defecto)** e **Inglés (`en`)**.
  - Toda cadena visible en `ping-web` debe existir con la misma clave jerárquica tanto en `src/assets/i18n/es.json` como en `src/assets/i18n/en.json`.
  - **Terminología oficial obligatoria del SHN en español:** usar siempre **`"en vigencia"`** (prohibido usar `"en vigor"`), *"Advertencia Náutica"*, *"Aviso a los Navegantes"* y *"Servicio de Hidrografía, Oceanografía, Meteorología y Cartografiado Náutico (SHN Venezuela)"*.

### 1.2 Backend (`ping-api` — Java 21 / Spring Boot)
- **Formato (`.editorconfig` + `lombok.config`):**
  - Codificación `UTF-8`, final de línea `LF` (especialmente obligatorio en `*.sh` y `db/servidor/*.conf`), salto de línea final y sin espacios al final de línea.
  - Indentación: **4 espacios** en `*.java` y `*.xml`; **2 espacios** en `*.yml` / `*.yaml`. Longitud máxima en Java: **160 caracteres**.
  - Imports explícitos clase por clase (**prohibido** usar *wildcard imports* `import pkg.*;`); imports `static` separados al final.
  - Inyección de dependencias por constructor mediante `@RequiredArgsConstructor` de Lombok sobre campos `private final` (evitar `@Autowired` en campos). `lombok.config` propaga automáticamente `@Qualifier` y añade `@Generated`.
- **Convención de nombres por paquete (`fr.shom.ping.*`):**
  - **Controladores (`controller/`):** sufijo según frontera de seguridad:
    - `*Controller` -> endpoints públicos (`/api/**`, `/nw/**`, `/secom/**`).
    - `*SecuredController` -> endpoints para cualquier usuario autenticado (`/secured-api/**`).
    - `*AdminController` -> endpoints operativos/administrativos (`/admin-api/**`).
    - `*InternalController` -> endpoints internos no expuestos en borde (`/internal/**`).
  - **Servicios (`service/`):** `*Service` / `*AdminService` / `*InternalService`.
  - **Persistencia (`repository/`, `model/`):** `*Repository` (Spring Data JPA + QueryDSL), entidades JPA en `PascalCase`, DTOs con sufijo `*Dto` en `model/dto/`, mappers `*Mapper` en `model/mapper/`, predicados/criterios en `model/predicate/`.
  - **Validación (`validation/`):** anotación `@Valid<Concepto>` o `@NoHtml` acompañada de `<Nombre>Validator`.
  - **Configuración (`properties/`):** clases `@ConfigurationProperties` con sufijo `*Properties`.
- **Migraciones Liquibase (`src/main/resources/db/`):**
  - Cambios de esquema del SHN: `db/schemes/db.schemes-shn-<funcionalidad>.xml`.
  - Cambios de datos/catálogos del SHN: `db/data/db.data-shn-<funcionalidad>.xml`.
  - Registrar cada archivo nuevo al final de `src/main/resources/db/schemes/db.schemes.xml`, respetando los atributos `context` (`local,qlf,prod` cuando aplique) e IDs de `changeSet` únicos e inmutables.

### 1.3 Frontend (`ping-web` — Angular 18 / TypeScript)
- **Formato y Linting (`.editorconfig` + `.eslintrc.json`):**
  - Codificación `UTF-8`, indentación de **2 espacios**, comillas simples (`'`) en TypeScript.
  - Selectores de componentes en `kebab-case` tipo elemento (prefijo `app-*`); selectores de directivas en `camelCase` tipo atributo.
  - Plantillas HTML validadas con `plugin:@angular-eslint/template/recommended`.
- **Alias de rutas (`tsconfig.json`):** utilizar los alias configurados (`@app/*`, `@shared/*`, `@sig/*`, `@admin-warning/*`, `@env/*`) en vez de rutas relativas profundas (`../../../`).
- **Separación de responsabilidades y sufijos:**
  - `*.api.ts` (`src/app/api/`): llamadas `HttpClient` tipadas hacia `environment.api`, `environment.securedApi` o `environment.adminApi`.
  - `*.state.ts` (`src/app/states/`): almacenamiento reactivo en memoria (`BehaviorSubject` / `ReplaySubject`).
  - `*.facade.ts` (`src/app/facades/`): coordinación entre `Api` y `State` consumida por los componentes.
  - `*.component.ts|html|scss|spec.ts`: lógica de presentación y formularios reactivos.
- **Suscripciones RxJS:** cerrar suscripciones en componentes con `take(1)`, `takeUntil` o `@wishtack/rx-scavenger` para prevenir fugas de memoria.

---

## 2. Manejo de Errores

### 2.1 Backend (`ping-api`)
- **Excepciones HTTP de dominio (`fr.shom.ping.exception`):**
  - `BadRequestException` (`@ResponseStatus(BAD_REQUEST)` -> `400`): violación de reglas de negocio o parámetros inválidos.
  - `ForbiddenException` (`@ResponseStatus(FORBIDDEN)` -> `403`): falta de permisos sobre un organismo, intento de escalamiento de rol o violación de regla de 2 usuarios en visto bueno.
  - `NotFoundException` (`@ResponseStatus(NOT_FOUND)` -> `404`): recurso o versión no existente.
  - `BindingException` (`400`): errores manuales sobre `BindingResult`; `ExtendedErrorAttributes` los serializa automáticamente bajo la propiedad JSON `"invalid-arguments": { "<campo>": "<clave-validacion>" }`.
  - `S124Exception` (`400` en `application/xml`): exclusiva para errores de la API `/nw/**`, capturada por `PingApiExceptionHandler`.
  - `ServiceException` (*checked exception*): fallos controlados de integraciones (ClamAV, Keycloak, I/O) con códigos simbólicos (ej. `"clamav.detection.failure"`).
- **Manejador global (`PingApiExceptionHandler`):**
  - Convierte `MethodArgumentNotValidException` en `400` con el mapa `"invalid-arguments"`.
  - Convierte `DateTimeParseException` en `400` con `"message": "validation.date-time.invalid-format"`.
  - Convierte `RequestNotPermitted` (Resilience4j) en `429 Too Many Requests`.
- **Contrato SECOM (`SecomController`):** capturar `BadRequestException | NotFoundException | ForbiddenException` y traducirlas a `ResponseStatusException` con el código HTTP exacto de la especificación IEC 63173-2 (`400`, `403`, `404`).
- **Opacidad en producción:** `server.error.include-message=never` suprime el campo `message` en respuestas de error genéricas (`500`, etc.). **Nunca** escribir lógica de negocio que dependa del texto de un error `500`, **nunca** registrar secretos/contraseñas en logs y mantener respuestas neutras anti-enumeración en endpoints públicos (`/api/users`).

### 2.2 Frontend (`ping-web`)
- **Notificaciones de usuario:** mostrar alertas a través de `AlertMessageService` (extiende `MessageService` de PrimeNG) empleando claves i18n traducidas con `TranslateService` — **prohibido** renderizar mensajes crudos de excepción del backend como HTML sin escapar.
- **Errores tipados de negocio:** cuando una vista administrativa requiera mostrar una causa específica (ej. alta de usuarios profesionales), filtrar únicamente prefijos de claves conocidas (`enum.user-creation-error-message.*`) y usar un mensaje genérico traducido como *fallback*.
- **Sanitización preventiva de URLs:** `ApiSanitizerInterceptor` cancela en cliente (`EMPTY`) cualquier petición HTTP cuya URL contenga `../`, múltiples `?` o caracteres codificados sospechosos.

---

## 3. Gestión de Secretos y Configuración

1. **Archivos prohibidos en Git:** jamás versionar `.env`, `db/.env`, almacenes productivos `*.jks` / `*.p12`, llaves privadas (`*.key`, `*.pem`, `*.age`), solicitudes `*.csr` reales con datos sensibles no aprobados, volcados SQL ni bitácoras (`*.log`, `logs_produccion/`).
2. **Variables de entorno en Backend:**
   - Toda credencial (PostgreSQL, Keycloak client secrets, GeoServer, SMTP, `KEYSTORE_PASSWORD`) debe leerse en `application.yml` mediante variables de entorno con valor por defecto inocuo `${VARIABLE:CHANGE_ME}`.
   - Al añadir una variable nueva, documentarla inmediatamente en `ping-api/.env.example` (y `ping-api/db/.env.example` si afecta a Docker Compose) usando `CHANGE_ME`.
3. **Almacén criptográfico S-100 / SECOM (`keystore`):**
   - `ping-api/src/main/resources/secom/secom_keystore.jks` contiene **únicamente** certificados ECDSA P-384 autofirmados de prueba para desarrollo y tests unitarios.
   - En servidores, `KEYSTORE_PATH` apunta a una ruta absoluta fuera del repositorio (`/DATA/pisac/secom/secom_keystore.jks`, permisos `0600`).
4. **Configuración de Frontend:**
   - Todo el contenido de `ping-web/src/environments/environment*.ts` queda expuesto en el bundle JS del navegador: **prohibido** almacenar secretos allí.
   - En `environment.prod.ts`, mantener las URLs derivadas de `window.location.origin` y compilar siempre producción con `--source-map=false`.
5. **Higiene de contexto para Agentes IA:** respetar `.agyignore`; no leer ni volcar en el contexto archivos binarios pesados (`*.tif`, `*.tiff`, `*.cog`, `*.pmtiles`, `*.shp`, `*.zip`, `*.jks`) ni logs crudos de producción salvo instrucción puntual de diagnóstico.

---

## 4. Comandos Exactos de Compilación, Linting y Pruebas

### 4.1 Backend (`ping-api`) — Entorno Local Windows (PowerShell 5.1)
> **Importante:** En esta estación Windows el `java` global del sistema es JDK 17, pero `ping-api` exige **Java 21** y no existe `mvn` global en `PATH`. Usar siempre el JDK 21 y Maven 3.9.9 portables ubicados en `ping-api\`:

```powershell
# 1. Preparar variables de sesión en PowerShell (desde ping-api)
Set-Location C:\Users\meben\Documents\SHN\shnve_s124\ping-api
$env:JAVA_HOME = "$PWD\jdk-21.0.12+8"
$env:PATH = "$env:JAVA_HOME\bin;$PWD\apache-maven-3.9.9\bin;$env:PATH"

# 2. Compilar código fuente y procesadores de anotaciones (Lombok + QueryDSL)
mvn test-compile

# 3. Ejecutar toda la suite de pruebas unitarias (corre en UTC y genera reporte JaCoCo)
mvn test

# 4. Ejecutar una clase de prueba específica
mvn test -Dtest=SecomAndS100ComplianceTest

# 5. Empaquetar el artefacto ejecutable (.jar) sin correr tests
mvn clean package -DskipTests
```
- *(Nota en servidores Linux Ubuntu)*: `java` 21 y `mvn` están instalados en el sistema; basta ejecutar `mvn test` o `mvn clean package -DskipTests` en `/home/pisac/.../ping-api`.
- *(Restricción actual de tests en `ping-api`)*: Escribir las pruebas nuevas como **tests unitarios rápidos con JUnit 5 + Mockito + AssertJ** (siguiendo `SecurityHardeningTest` o `SecomAndS100ComplianceTest`). No activar `@SpringBootTest` con el perfil `test` mientras no se restituya `db/db.changelog-tests.xml` (omitido en el código abierto original del SHOM).

### 4.2 Frontend (`ping-web`) — Node `>=20.15` / npm `10.x`
> **Importante:** Ejecutar todos los comandos `npm` / `ng` **dentro de `ping-web/`**, nunca en la raíz del meta-repositorio.

```powershell
Set-Location C:\Users\meben\Documents\SHN\shnve_s124\ping-web

# 1. Levantar servidor de desarrollo local (http://localhost:4200 -> servicios en localhost)
npm run start:local

# 2. Ejecutar análisis estático ESLint (TypeScript + plantillas HTML Angular)
npm run lint

# 3. Compilar bundle de producción endurecido (sin source maps, en dist/ping-web/browser/)
npm run build:prod

# 4. Ejecutar suite completa de pruebas unitarias en modo headless (CI / agentes)
npm run ci:test

# 5. Ejecutar un único archivo .spec.ts en modo headless sin watch
npx ng test --watch=false --browsers=ChromeHeadless --include=src/app/ruta/al/archivo.spec.ts
```

### 4.3 Infraestructura Docker de Desarrollo (`ping-api/db`)
```powershell
Set-Location C:\Users\meben\Documents\SHN\shnve_s124\ping-api\db
docker compose up -d
```

---

## 5. Reglas de Git y Flujo con Submódulos

1. **Identidad institucional en commits:** `SHN Venezuela <shnti@shn.gob.ve>`.
2. **Remotos oficiales:**
   - `origin` apunta siempre a la organización **`github.com/shnve/`** (`pisac`, `ping-api`, `ping-web`, `pisac-docs`).
   - `upstream` en `ping-api` y `ping-web` apunta a **`github.com/shom-fr/`** (solo lectura para referencia/sincronización controlada).
3. **Formato de commits (Conventional Commits en español):**
   - Estructura: `<tipo>(<alcance>): <descripción concisa en minúscula, sin punto final>`
   - Tipos admitidos: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `perf`.
   - Alcances frecuentes: `s124`, `secom`, `seguridad`, `visto-bueno`, `cartografia`, `mapa`, `pdf`, `i18n`, `auth`, `keycloak`, `db`, `respaldos`, `swagger`, `ui`, `submodules`.
   - Ejemplos válidos:
     - `feat(secom,seguridad): firmas ECDSA P-384 OHI S-100/SECOM y regla 2 usuarios en visto bueno`
     - `fix(mapa): centrar Carta Banda 2 y ajustar zoom minimo a marco completo`
     - `chore(submodules): actualizar ping-api y ping-web (flujo de aprobacion)`
4. **Secuencia obligatoria de trabajo con submódulos (De adentro hacia afuera):**
   - **Paso 1:** Entrar al submódulo (`ping-api`, `ping-web` o `docs-internos`) y verificar que se está en una rama con nombre (`git branch --show-current`), **nunca** en *detached HEAD*.
   - **Paso 2:** Ejecutar validaciones (`mvn test` / `npm run lint` / `npm run build:prod`), revisar `git status` y `git diff`, y crear el commit atómico dentro del submódulo.
   - **Paso 3:** Solo cuando los submódulos tengan sus commits limpios (y pushed a `origin` antes de compartir el meta-repo), volver a la raíz (`shnve_s124`), registrar los nuevos punteros (`git add ping-api ping-web`) y commitear en el meta-repositorio.
5. **Controles de supervisión humana (AI-Native SDLC):**
   - **PROHIBIDO** ejecutar `git push`, `git merge` hacia `main`, `git reset --hard`, `git checkout -- .` o `git push --force` sin instrucción o confirmación explícita del usuario.
   - En PowerShell 5.1 (Windows), no encadenar comandos Git con `&&` ni `||`; usar comandos separados o `; if ($LASTEXITCODE -eq 0) { ... }`.

## Infraestructura, Docker y Scripts
- **Docker Compose:** No usar el atributo obsoleto `version:`; fijar tags inmutables (evitar `:latest` en archivos de producción) y aislar puertos internos (`127.0.0.1` o red interna Docker).
- **Scripts `.sh`:** Guardar siempre con finales de línea **LF** y permiso ejecutable en Git (`100755` vía `git update-index --chmod=+x`).
- **Secretos en CLI:** Pasar contraseñas a `openssl`, `keytool` o scripts mediante variables de entorno (`env:` / `-storepass:env`), nunca como argumentos en claro en la línea de comandos.
