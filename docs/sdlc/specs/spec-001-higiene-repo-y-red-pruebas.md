# `spec-001`: Especificación Técnica — Higiene de Repositorios, Protección `.agyignore` y Red de Pruebas Base

- **ID de Spec:** `spec-001-higiene-repo-y-red-pruebas`
- **Intent origen:** [intent-001-higiene-repo-y-red-pruebas.md](../intents/intent-001-higiene-repo-y-red-pruebas.md)
- **Plan asociado:** [plan-001-higiene-repo-y-red-pruebas.md](../plans/plan-001-higiene-repo-y-red-pruebas.md)
- **Versión objetivo:** PISAC `v1.1.0`
- **Estado:** `DRAFT_FOR_REVIEW` *(Puerta humana previa a implementación)*
- **Hallazgos y entregables cubiertos:** `V11-03` *(cierre complementario)*, `A.6`, `B.1` *(arnés base MVC/Security)*, `B.4` *(parcial: higiene Git/POM)*
- **Ramas base de integración:**
  - `ping-api`: **`release/v1.1.0`** *(preservando `f40d24e` — `V11-01`..`V11-05`)*
  - `ping-web`: **`release/v1.1.0`** *(preservando `9b96d27` — `V11-01`..`V11-02`)*
  - Meta-repositorio (`pisac`): **`chore/setup-ai-sdlc`**

---

## 1. Decisiones de Diseño Cerradas (Input Humano)

Las tres preguntas abiertas de `intent-001` quedaron resueltas y aprobadas así:

| # | Decisión | Resolución Aprobada y Verificación Previa |
| :-: | :--- | :--- |
| **D-1** | **Scripts ad-hoc en raíz de submódulos** | Eliminar definitivamente del árbol Git `generate_liquibase.js`, `generate_liquibase.py` y `generate_liquibase_full.js` en `ping-api`, y `replace_lang.js` en `ping-web` (respaldados en el historial Git). *Verificado con `git grep`: `0` referencias en `ping-api`, `ping-web` y `docs-internos`.* |
| **D-2** | **Artefactos Node huérfanos en raíz del meta-repo** | Eliminar del disco local `package.json`, `package-lock.json` y `node_modules/` de la raíz (`shnve_s124/`). *Verificado en `scripts-locales/` y `docs-internos/`: `0` referencias a `shnve_s124/package.json` ni a `ol 10.9.0`.* |
| **D-3** | **Bandera `--enable-preview` en `ping-api/pom.xml`** | Retirar definitivamente `<compilerArgs><arg>--enable-preview</arg></compilerArgs>` de `maven-compiler-plugin`, validando con `mvn clean test-compile` bajo JDK 21.0.12 LTS que todo el código compila en Java 21 estándar sin *preview features*. *Verificado estáticamente: `0` usos de String Templates (`STR.`) u otras características preview.* |

---

## 2. Diagnóstico Técnico Exacto del Código Actual

La inspección directa de `ping-api`, `ping-web` y la raíz del meta-repositorio identificó los detalles técnicos concretos que esta especificación resuelve:

1. **Brechas en `.agyignore` (Raíz — `A.6`):**
   - Actualmente [.agyignore](file:///C:/Users/meben/Documents/SHN/shnve_s124/.agyignore#L100) ignora `logs_prod/`, pero la carpeta local real de diagnósticos se llama `logs_produccion/`.
   - Tampoco excluye `scripts-locales/`, archivos de teselas vectoriales (`*.pmtiles`), volcados de BD (`*.dump`, `*.sql.gz`, `*.bak`) ni almacenes/llaves criptográficas (`*.jks`, `*.p12`, `*.pfx`, `*.key`, `*.pem`, `*.csr`, `*.age`).
2. **Binarios y scripts sueltos versionados en `ping-web` (`B.4`):**
   - `dist.zip` (`13,842,616` bytes) y `replace_lang.js` (`2,860` bytes) figuran en el índice Git de `ping-web` (`git ls-files`), y [ping-web/.gitignore](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/.gitignore) ignora `/dist` pero no `*.zip`.
3. **Dependencias QueryDSL duplicadas y scripts sueltos en `ping-api` (`B.4`):**
   - En [ping-api/pom.xml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/pom.xml#L124-L135) se declaran `com.querydsl:querydsl-jpa` y `querydsl-apt` con `${querydsl.version}` y `<classifier>jakarta</classifier>`, pero en [ping-api/pom.xml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/pom.xml#L208-L215) vuelven a declararse **sin `<classifier>jakarta</classifier>`**, arrastrando al classpath la variante `javax.persistence` junto con la variante `jakarta.persistence`.
   - En la raíz de `ping-api` siguen versionados `generate_liquibase.js`, `generate_liquibase.py` y `generate_liquibase_full.js`.
4. **Dos bloqueos arquitectónicos para `@WebMvcTest` offline en `ping-api` (`B.1`):**
   - **Bloqueo 1 — Llamada HTTP síncrona a Keycloak al arrancar `SecurityFilterChain`:** en [PingApiKeycloakSecurityConfig.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/PingApiKeycloakSecurityConfig.java#L88-L92) y `L140`, `resourceServerFilterChain` invoca directamente `this.jwtDecoder(issuer)`, el cual ejecuta `NimbusJwtDecoder.withIssuerLocation(issuer)` (`L241`). Ese método realiza una petición HTTP inmediata a `${issuer}/.well-known/openid-configuration` durante la creación del bean. Sin Keycloak levantado en `:8180`, cualquier `@WebMvcTest` que importe `PingApiKeycloakSecurityConfig` aborta el arranque del contexto Spring.
   - **Bloqueo 2 — `@EnableSchedulerLock` en la clase raíz `@SpringBootApplication` y casteo a `Jwt` en `PingApiPermissionEvaluator`:**
     - [PingApiApplication.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/PingApiApplication.java#L16) declara `@EnableSchedulerLock(...)`, pero `LockProvider` vive en [SchedulerConfig.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/SchedulerConfig.java#L50), que `@WebMvcTest` excluye por ser `@Configuration` no-web.
     - [PingApiPermissionEvaluator.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/PingApiPermissionEvaluator.java#L38) hace `final Jwt principal = (Jwt) authentication.getPrincipal();`. Por ello, `@WithMockUser` provocaría `ClassCastException` en endpoints con `hasPermission(...)`; el arnés debe construir tokens `Jwt` reales (`JwtAuthenticationToken` / `JwtDecoder` offline) con los claims exactos de Keycloak (`iss`, `preferred_username`, `resource_access.ping-api.roles`).

---

## 3. Especificación Detallada de Cambios por Componente

### 3.1 Meta-Repositorio (`shnve/pisac` — rama `chore/setup-ai-sdlc`)

#### R1.1 Endurecimiento de `.agyignore`
Añadir al final de [.agyignore](file:///C:/Users/meben/Documents/SHN/shnve_s124/.agyignore) un bloque dedicado a PISAC / Seguridad Criptográfica y Operativa que garantice la exclusión de:
```gitignore
# ==========================================
# SEGURIDAD, CRIPTOGRAFÍA Y DIAGNÓSTICOS PISAC
# ==========================================
logs_produccion/
scripts-locales/
*.pmtiles
*.dump
*.sql.gz
*.bak
*.jks
*.p12
*.pfx
*.key
*.pem
*.csr
*.age
.env
.env.*
!.env.example
```

#### R1.2 Limpieza de artefactos Node huérfanos en la raíz local
- Eliminar del sistema de archivos local (no estaban versionados en Git, pues figuraban en [.gitignore](file:///C:/Users/meben/Documents/SHN/shnve_s124/.gitignore#L1-L8)):
  - `C:\Users\meben\Documents\SHN\shnve_s124\package.json`
  - `C:\Users\meben\Documents\SHN\shnve_s124\package-lock.json`
  - `C:\Users\meben\Documents\SHN\shnve_s124\node_modules\`
- Conservar en `.gitignore` de la raíz las entradas preventivas `node_modules/`, `package.json` y `package-lock.json` para impedir que una ejecución accidental futura de `npm install` en la raíz ensucie el meta-repositorio.

---

### 3.2 Submódulo Frontend (`ping-web` — sobre `release/v1.1.0`)

#### R2.1 Retiro de artefactos indebidos en Git e higiene de `.gitignore`
1. Eliminar del repositorio Git (`git rm`):
   - `ping-web/dist.zip` (`13.8 MB`)
   - `ping-web/replace_lang.js`
2. Añadir en [ping-web/.gitignore](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/.gitignore) bajo `# compiled output` / `# misc`:
   - `*.zip`
   - `*.tar.gz`
   - `*.log`

---

### 3.3 Submódulo Backend (`ping-api` — sobre `release/v1.1.0`)

#### R3.1 Limpieza de `pom.xml` y retiro de scripts ad-hoc
1. En [ping-api/pom.xml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/pom.xml):
   - Eliminar el bloque duplicado de líneas `207–215` (`com.querydsl:querydsl-jpa` y `com.querydsl:querydsl-apt` sin `<classifier>jakarta</classifier>`), manteniendo únicamente las declaraciones `jakarta` de líneas `123–135` y el `annotationProcessorPaths` de `maven-compiler-plugin` (`L512–517`).
   - Retirar `<compilerArgs><arg>--enable-preview</arg></compilerArgs>` (`L503–505`) de `maven-compiler-plugin`, compilando en Java 21 LTS estándar (`<release>21</release>`).
2. Eliminar del repositorio Git (`git rm`):
   - `ping-api/generate_liquibase.js`
   - `ping-api/generate_liquibase.py`
   - `ping-api/generate_liquibase_full.js`

#### R3.2 Desacoplamiento mínimo DI para `JwtDecoder` en `PingApiKeycloakSecurityConfig` (Cero cambio funcional en runtime)
Para permitir pruebas `@WebMvcTest` offline sin llamadas de red a Keycloak y **sin alterar en absoluto el comportamiento en producción**:
1. En [PingApiKeycloakSecurityConfig.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/PingApiKeycloakSecurityConfig.java):
   - Declarar una interfaz funcional pública/package-private `IssuerJwtDecoderFactory` (o `Function<String, JwtDecoder>`):
     ```java
     @FunctionalInterface
     public interface IssuerJwtDecoderFactory {
         JwtDecoder create(String issuer);
     }
     ```
   - Exponer el bean por defecto con `@Bean @ConditionalOnMissingBean`:
     ```java
     @Bean
     @ConditionalOnMissingBean
     public IssuerJwtDecoderFactory issuerJwtDecoderFactory() {
         return this::jwtDecoder;
     }
     ```
   - En `resourceServerFilterChain(HttpSecurity http, IssuerJwtDecoderFactory jwtDecoderFactory)` (o pasando `jwtDecoderFactory` a `addManager`), construir un mapa local de `AuthenticationManager` por `issuer` usando `jwtDecoderFactory.create(issuer)` en lugar de invocar rígidamente `this.jwtDecoder(issuer)` sobre un `HashMap` mutable de instancia. *(Nota adicional de higiene: usar un `Map<String, AuthenticationManager>` local dentro de `resourceServerFilterChain` evita además estado mutable innecesario en el bean `@Configuration`).*
   - En producción, como no existe otro `IssuerJwtDecoderFactory`, Spring inyecta `this::jwtDecoder`, ejecutando exactamente el mismo código `NimbusJwtDecoder.withIssuerLocation(issuer)` con `ProxyProperties` y `JwtValidators.createDefaultWithIssuer(issuer)`.

#### R3.3 Arnés Base Reutilizable `@WebMvcTest` (`AbstractPingWebMvcTest` + `PingJwtTestSupport`)
Crear en `ping-api/src/test/java/fr/shom/ping/controller/` un soporte limpio y reutilizable para este y los próximos intents (`intent-002`, `intent-004`, `intent-005`):
1. **`AbstractPingWebMvcTest` (o configuración `@Import` reutilizable `PingWebMvcTestSecurityConfig`):**
   - Importa la cadena de seguridad y serialización real de la aplicación:
     - `PingApiKeycloakSecurityConfig.class`
     - `PingApiMethodSecurityConfig.class`
     - `ProxyProperties.class`
     - `PingApiExceptionHandler.class`
     - `ExtendedErrorAttributes.class`
     - `JacksonConfig.class`
   - Declara `@MockitoBean` (`org.springframework.test.context.bean.override.mockito.MockitoBean` de Spring Boot 3.4) para:
     - `LockProvider` (satisface `@EnableSchedulerLock` de `PingApiApplication` sin Base de Datos).
     - `ServiceUserRepository` (satisface `PingApiMethodSecurityConfig` / `PingApiPermissionEvaluator`, permitiendo simular `hasPermission(...)` con `when(serviceUserRepository.hasPermission(...))`).
   - Registra en `@TestConfiguration` un `IssuerJwtDecoderFactory` offline en memoria (sin red) que decodifica tokens de prueba firmados/registrados por `PingJwtTestSupport` para los dos *issuers* configurados (`ping-pro` y `ping-public`), validando además que tokens de un *issuer* desconocido o expirados sean rechazados igual que en producción.
2. **`PingJwtTestSupport` (utilitario de construcción de `Jwt` / cabeceras `Bearer`):**
   - Métodos fluidos para generar tanto `RequestPostProcessor` como cabeceras reales `Authorization: Bearer <token>` decodificables por el `IssuerJwtDecoderFactory` de test para los 4 perfiles clave de PISAC:
     - Usuario anónimo (sin cabecera `Authorization`).
     - Usuario marítimo externo (`ping-public`, `preferred_username`, sin roles en `resource_access.ping-api`).
     - Usuario de organismo (`ping-pro`, `preferred_username`, `resource_access.ping-api.roles = ["service-user"]`).
     - Administrador funcional SHN (`ping-pro`, `preferred_username`, `resource_access.ping-api.roles = ["functional-admin"]`).
3. **Suite de verificación del arnés (`SecuritySliceContractTest.java`):**
   - Prueba `@WebMvcTest` rápida (`< 3 s`, 100 % offline) sobre controladores reales representativos de las fronteras HTTP de `arquitectura.md` §3.1 (`CartographyController` en `/api/**`, `CartographyAdminController` en `/admin-api/**` con `@PreAuthorize("hasAuthority('functional-admin')")`, y `S124Controller` en `/nw/v2/**` con respuesta XML / `404` en `/nw/v1/**`), verificando:
     - `/api/cartography/band-extents` accesible sin token (`200 OK`) y cabecera `Referrer-Policy: same-origin`.
     - `/nw/v2/Get_in-force_NW_MessageIdentifiers` accesible sin token (`200 OK`, `application/xml`) y `/nw/v1/Get_in-force_NW_MessageIdentifiers` rechazado con `404 Not Found`.
     - `/admin-api/cartography/layers-status` rechazado con `403` para anónimo, `403` para token `ping-public`, `403` para token `ping-pro` con rol `service-user` (validando `@PreAuthorize("hasAuthority('functional-admin')")` + `realmRolesAuthoritiesConverter`), y permitido con `200 OK` únicamente para token `ping-pro` con rol `functional-admin`.

---

## 4. Cumplimiento de Restricciones de `.agent/rules/`

| Regla | Verificación de Cumplimiento en `spec-001` |
| :--- | :--- |
| **Licencia EUPL v1.2 y paquete `fr.shom.ping`** | Intactos. Nuevas clases de prueba viven bajo `fr.shom.ping.controller`. |
| **Inmutabilidad Liquibase (`arquitectura.md` §4.4)** | No se toca ningún archivo en `src/main/resources/db/`. |
| **Seguridad defensiva y UTC (`arquitectura.md` §4.6)** | `maven-surefire-plugin` conserva `-Duser.timezone=UTC`; `PingApiKeycloakSecurityConfig` elimina incluso el `HashMap` mutable de campo al construir el mapa de `AuthenticationManager` localmente. |
| **Estilo Java y Angular (`convenciones.md` §1.2–1.3)** | Java 21 con indentación de 4 espacios, líneas `<= 160` caracteres, imports explícitos sin `*`, LF; cero cambios en código TS/HTML de `ping-web`. |
| **Flujo de submódulos (`convenciones.md` §5.4–5.5)** | Ramas sobre `release/v1.1.0` en `ping-web` y `ping-api`; commits de adentro hacia afuera; **cero `git push`**. |

---

## 5. Criterios de Aceptación Verificables

1. **CA-01 (`.agyignore` y raíz limpia):**
   - *Dado* el meta-repositorio en `C:\Users\meben\Documents\SHN\shnve_s124`,
   - *Cuando* se inspecciona `.agyignore` y el directorio raíz,
   - *Entonces* `.agyignore` contiene todas las exclusiones de `R1.1` (`logs_produccion/`, `scripts-locales/`, `*.pmtiles`, `*.dump`, `*.jks`, `*.p12`, `*.key`, `*.pem`, `*.csr`, `*.age`) y no existen `package.json`, `package-lock.json` ni `node_modules/` en la raíz.
2. **CA-02 (`ping-web` sin binarios ni scripts ad-hoc):**
   - *Dado* el submódulo `ping-web` sobre `release/v1.1.0`,
   - *Cuando* se ejecuta `git -C ping-web ls-files dist.zip replace_lang.js`,
   - *Entonces* la salida es vacía, `.gitignore` incluye `*.zip`, y tanto `npm run lint` como `npm run build:prod` terminan con código `0`.
3. **CA-03 (`ping-api` compilando en Java 21 estándar sin duplicados Maven):**
   - *Dado* el submódulo `ping-api` sobre `release/v1.1.0` con JDK `21.0.12+8` y Maven `3.9.9`,
   - *Cuando* se ejecuta `mvn clean test-compile`,
   - *Entonces* compila sin `--enable-preview`, sin advertencias de dependencias `querydsl` duplicadas y `git -C ping-api ls-files "generate_liquibase*"` devuelve vacío.
4. **CA-04 (Suite completa + nuevo arnés `@WebMvcTest` offline en verde):**
   - *Dado* `ping-api` sin contenedores Docker ni Keycloak activos,
   - *Cuando* se ejecuta `mvn test`,
   - *Entonces* pasan al 100 % las 7 clases de test previas y la nueva `SecuritySliceContractTest`, validando filtros HTTP, conversión de roles JWT `resource_access.ping-api.roles`, `@PreAuthorize` y respuestas XML/JSON.
5. **CA-05 (Trazabilidad Git intacta):**
   - *Dado* el historial de `ping-api` y `ping-web`,
   - *Entonces* `f40d24e` (`ping-api`) y `9b96d27` (`ping-web`) se mantienen como commits base de `release/v1.1.0` y no se ha ejecutado `git push`.
